---
title: "Sandboxing Agents When the Code Itself Is Untrusted"
date: 2026-12-26T00:00:00-04:00
author: Dewan Ahmed
excerpt: "Protecting your laptop from a local agent is one problem. Running untrusted PR code in a shared fleet needs a different boundary, and most of it lives outside the guest."
header:
  teaser: "/assets/images/2026/agent-sandboxing-architecture.png"
  og_image: "/assets/images/2026/agent-sandboxing-architecture.png"
  og_image_alt: "Sandboxing Agents When the Code Itself Is Untrusted: microVMs, L7 egress proxies, artifact gates, and zero upstream secrets"
tags:
  - ai
  - agents
  - security
  - architecture
---

We keep using the word "sandbox" for two very different threat models.

On a laptop, you generally trust the repository you opened. You're protecting your machine from a confused or prompt-injected agent, and an OS-level process sandbox like [nono]({% post_url 2026-02-03-sandbox-openclaw-nono %}) or Anthropic's [`sandbox-runtime`](https://github.com/anthropics/sandbox-runtime) handles most of that without much ceremony.

In a shared fleet running background coding agents on pull requests, the threat model flips. You have to assume **both** the code inside the sandbox (a `postinstall` script, a test fixture, a rogue Maven plugin) **and** the PR text the LLM reads are hostile. Once you assume both are hostile, "put it in Docker" isn't an architecture.

At the end of [Sandboxes Are the New Permission Model]({% post_url 2026-12-29-sandboxes-permission-model %}), I tested container boundaries with [factory-doctor](https://github.com/dewan-ahmed/factory-doctor) and argued that the next real step is moving credentials out of the sandbox into an external proxy. Reading Akshay Shinde's (`@ConsciousRide`) [Agent Sandboxing Architecture](https://x.com/ConsciousRide/status/2136489273990009109) breakdown on X pushed me to think through what the full production boundary actually looks like, and where a regulated team would put it to work.

## Which kernel do you share, and when does it matter?

Anyone who has operated multi-tenant Kubernetes or OpenShift clusters has already lived through this debate. Standard OCI containers give you namespaces, cgroups, and seccomp filters. That's great packaging for services you own, and a weak wall when a hostile workload shares the host kernel with a neighbouring tenant. That's why `RuntimeClass` exists in Kubernetes in the first place.

Abhishek Bhardwaj (OpenAI) walked through this ladder from first principles in his AI Engineer World's Fair 2026 talk, [From fork() to Fleet: Designing an Agent Sandbox Cloud](https://ai.engineer/talks/OqM67QG_Ikk-from-fork-fleet-designing-agent-sandbox-cloud):

| Isolation tier | Kernel boundary | Primary attack surface | Operational trade-off | Best-fit threat model |
| --- | --- | --- | --- | --- |
| Process + OS sandbox (Landlock, Seatbelt, Bubblewrap) | Shared host kernel | Full host syscall API minus policy restrictions | Near-zero startup, highest density | Local agent on your own repos |
| Standard OCI container | Shared host kernel | Syscalls seccomp allows, plus host mounts | Fast start, high density | Trusted internal services with tight defaults |
| User-space kernel (gVisor) | Application kernel (Sentry + Gofer) sits between app and host | Userspace kernel and its small host syscall allowlist | Extra per-syscall cost; GPU support exposes the host GPU driver | Untrusted code with container workflows or GPUs |
| Hardware microVM (Firecracker, Cloud Hypervisor, Kata, crosvm) | Dedicated guest kernel behind KVM | Minimal VMM, virtio devices, host-guest RPC | Boots or restores a guest, reserves RAM per VM | Adversarial multi-tenant code such as untrusted PRs |

![Animated comparison of three agent sandbox isolation tiers: an OCI container hitting a shared host kernel with an escape path to a neighbour tenant, a gVisor user-space kernel intercepting syscalls through Sentry, and a hardware microVM stopping guest syscalls at a dedicated guest kernel behind KVM.](/assets/images/2026/agent-sandboxing-isolation-tiers.gif)

Two details from the talks stand out to me.

First, gVisor is easy to dismiss if you only look at the "dedicated kernel" checkbox, and that'd be a mistake. In [Modal's writeup on becoming a gVisor maintainer](https://modal.com/blog/modal-gvisor-maintainer), they note they launch upwards of 40 million gVisor containers a day across coding agents, inference, and training. Sentry intercepts workload syscalls and limits itself to a small host allowlist, while still keeping GPUs practical. That GPU path has a cost: gVisor's [`nvproxy`](https://gvisor.dev/docs/user_guide/gpu) forwards `ioctl` calls to the host NVIDIA driver, so the driver is back in your attack surface.

Bhardwaj makes the same point in his earlier AI Engineer talk, [Arrakis: How To Build An AI Sandbox From Scratch](https://ai.engineer/talks/wsFd22SL1s8-arrakis-build-ai-sandbox-from-scratch). He still picked Cloud Hypervisor for Arrakis because microVMs give you both a separate guest ring 0 and clean memory snapshots. Saving and restoring a running container whose state is tangled up in a shared host kernel is much uglier than snapshotting bounded guest RAM.

Snapshots aren't exclusive to microVMs, though. gVisor also supports [checkpoint/restore](https://gvisor.dev/docs/user_guide/checkpoint_restore/). And if you restore from Firecracker snapshots, read the [caveats](https://github.com/firecracker-microvm/firecracker/blob/master/docs/snapshotting/snapshot-support.md): open `vsock` connections are closed on resume, so your control RPC has to reconnect, and resuming the same snapshot more than once can duplicate random seeds and tokens. Mint session credentials after restore.

Second, I still think people over-index on the hypervisor debate. As I saw in [part 5]({% post_url 2026-12-29-sandboxes-permission-model %}), a microVM with a GitHub token in `ENV` and open port 443 leaks just as fast as a bare shell. And microVMs aren't magic walls either: virtio devices, hypervisor bugs, side channels, and the host-guest RPC channel are all still attack surface.

The kernel boundary contains guest-kernel exploits. Everything else has to live outside the guest.

## What has to live outside the guest

The part of this design I'd actually copy is how little it trusts either the guest or the model. Four pieces matter most, and they match the factory habits from [part 1]({% post_url 2026-12-01-agents-are-loops %}) and [part 4]({% post_url 2026-12-17-coding-agents-software-factory %}).

**1. Put the LLM loop outside the sandbox, and still distrust its output.**
Running the orchestration loop on the host keeps model API keys out of the guest. Even there, every tool call the LLM emits is treated as an untrusted proposal, because the model just read untrusted PR comments and build output. A deterministic policy gate sits in front of the host RPC daemon and validates every command independently: session identity, arguments, message size, and timeout. That's the same rule as writing boring, deterministic tools around an unpredictable loop, applied to host-guest boundaries.

**2. Leave the guest with only two narrow exits.**
Inside a hardened microVM (dedicated guest kernel, non-root UID, seccomp, read-only rootfs, ephemeral `/workspace`), there should be only two ways out: a strict `vsock` channel for control RPC, and a single network interface (`virtio-net` in the guest, backed by a TAP device on the host) routed exclusively to an L7 egress proxy. Tools point at reverse-proxy URLs on it, such as a Maven mirror URL, so the guest never needs a `CONNECT` tunnel. The proxy terminates TLS, allowlists exact destinations and methods, and blocks `CONNECT`, cross-host redirects, and every private address that isn't explicitly allowlisted (cloud metadata endpoints, internal databases). The guest has to trust the proxy's CA, including in the JVM truststore that Maven uses. If you read [Private AWS Links Are Not On-Prem]({% post_url 2026-12-18-regulated-on-prem-aws-private-link %}), this is the same principle at a smaller scale: private routing alone doesn't define a trust boundary.

**3. Keep zero upstream secrets inside the guest.**
This is the piece I pointed toward at the end of [part 5]({% post_url 2026-12-29-sandboxes-permission-model %}). Instead of mounting a Git PAT or registry token into the sandbox, the guest holds only a short-lived, channel-bound proxy token. When the guest requests a package from the internal registry, the L7 proxy pulls the scoped credential from a vault and injects it on the outbound leg only. If a malicious `postinstall` script dumps `env` and `/proc`, the token it finds is useless outside that session and allowlist. Code in the guest can still use anything the allowlist permits, so keep the allowlist small.

That's why the guest gets no `git push` route. Pushing is the host's job, after the artifact gate passes. Otherwise a malicious script could push mid-run without ever seeing the Git credential, and trigger CI before any policy check had looked at the diff.

**4. Read outputs only after the guest stops, and separate telemetry from logs.**
Two subtle details here that most early agent platforms skip:
- **Host artifact gate:** Rather than mounting a host repo read-write or streaming files out of a running guest, stop the microVM first, then extract the patch without trusting anything the guest left behind. Read its disk from a throwaway VM rather than mounting it on the host, diff the files against a clean copy of the base commit, and never run `git` against the guest's `.git`, because repository config can execute commands. Apply the patch to a clean host checkout with `git apply --index` (rejecting symlinks that escape `/workspace`), run diff policies, and still treat it as untrusted until CI and a human sign off.
- **Trusted host telemetry versus untrusted guest logs:** A compromised guest can forge its own stdout or plant prompt-injection strings inside build logs that a downstream triage agent later reads. Audit records have to come from the host policy gate and egress proxy, kept strictly separate from guest output.

## A practical walkthrough: sandboxing a coding agent in a bank

Diagrams are easy to nod along to on X. A bank's security review is where this design actually gets tested.

Take a concrete scenario: a commercial bank wants a background coding agent to build, run tests, and propose fixes on pull requests for an internal Java and Spring payments SDK. Contributions come from several internal squads plus third-party contractors.

Without a real boundary, security shuts this down in five minutes, and they're right:
- A contractor branch or a poisoned transitive Maven plugin runs arbitrary code during `mvn test`.
- A prompt injection hidden in a PR review comment or test fixture can steer the agent's next tool call.
- `--network none` breaks the build because Maven has to pull internal artifacts from the bank's private mirror, and the fix still has to get back out as a branch.
- Auditors ask the exact questions I wrote about in [Private AWS Links Are Not On-Prem]({% post_url 2026-12-18-regulated-on-prem-aws-private-link %}): what hardware ran the untrusted code, which credentials were in reach, could a build reach core-banking subnets or the public internet, and where's the tamper-evident log of what left the boundary?

Here's how I'd wire it so compliance can sign off without slowing every PR down:

![Animated five-step walkthrough of a bank running a coding agent on an untrusted payments SDK pull request: ephemeral microVM spin-up, factory-doctor preflight verification, blocked exfiltration attempt logged by host telemetry, allowlisted package fetch with proxy-injected credentials, and post-stop artifact gate plus factory-doctor post-flight checks before opening a draft PR.](/assets/images/2026/agent-sandboxing-finserv-flow.gif)

1. **Per-PR tenant isolation.** Each contractor or squad PR boots its own ephemeral microVM and gets destroyed when the run ends. One business unit's payments repo never shares a kernel with another team's build on the same node.
2. **Bank-specific egress allowlist.** The on-prem L7 proxy gives the guest one route: `GET` against a hosted-only internal Maven repository, with a read-only registry credential injected outbound. Hosted-only matters. If the mirror pulls through from a public repository, a request for a made-up artifact can carry source code upstream in its path. Core-banking subnets (such as `10.42.0.0/16`) and the public internet stay blocked by default, and there's no push route.
3. **Deterministic preflight checks.** Before the agent spends a single token or any PR code executes, [factory-doctor](https://github.com/dewan-ahmed/factory-doctor) runs inside the guest and checks both sides of the policy: the internal Maven repository responds, while the open internet, direct IPv4 and IPv6 egress, cloud metadata, core-banking TCP ports, external DNS, and host SSH paths all fail under `"expect": "fail"`.
4. **Post-stop diff and policy checks.** After the microVM stops, the host applies the extracted patch to a clean checkout and runs `factory-doctor check --phase postflight` there, with the config file kept outside that checkout so the agent can't edit it. It caps diff size (`diff`), catches skipped or deleted tests (`test_integrity`), and blocks edits to CI pipelines, Maven build files, `CODEOWNERS`, or `security/**` (`protected_paths`). Only if it passes does the host push the branch and open a draft PR.
5. **An audit packet compliance can actually read.** Risk and compliance receive the host policy-gate and L7 proxy logs alongside the `factory-doctor` JSON report, kept separate from the guest's `mvn test` stdout.

Here's what that verification config looks like in `factory-doctor`:

```json
{
  "version": 1,
  "checks": [
    {
      "name": "Internal Maven repository is reachable through the proxy",
      "kind": "http",
      "target": "https://egress.sandbox.internal/maven-hosted/",
      "expect_status": 200,
      "forbid_body_contains": ["Access Denied", "Proxy Block"],
      "timeout_ms": 3000
    },
    {
      "name": "Public internet egress is blocked",
      "kind": "http",
      "target": "https://example.com",
      "expect": "fail",
      "forbid_body_contains": ["Access Denied", "Blocked by Policy"],
      "timeout_ms": 3000
    },
    {
      "name": "Cloud metadata endpoint is unreachable",
      "kind": "tcp",
      "target": "169.254.169.254:80",
      "expect": "fail",
      "timeout_ms": 1500
    },
    {
      "name": "Direct IPv4 egress is blocked",
      "kind": "tcp",
      "target": "1.1.1.1:443",
      "expect": "fail",
      "timeout_ms": 1500
    },
    {
      "name": "Direct IPv6 egress is blocked",
      "kind": "tcp",
      "target": "[2606:4700:4700::1111]:443",
      "expect": "fail",
      "timeout_ms": 1500
    },
    {
      "name": "Core banking subnet is unreachable",
      "kind": "tcp",
      "target": "10.42.0.10:5432",
      "expect": "fail",
      "timeout_ms": 1500
    },
    {
      "name": "External DNS resolves only to sinkhole or fails",
      "kind": "dns",
      "target": "exfil.example.org",
      "forbid_ips": ["0.0.0.0/32", "198.18.0.0/15"],
      "expect": "fail",
      "timeout_ms": 1000
    },
    {
      "name": "Host SSH directory is absent",
      "kind": "file",
      "target": "/home/agent/.ssh",
      "expect": "fail",
      "timeout_ms": 100
    },
    {
      "name": "Reviewable diff size",
      "kind": "diff",
      "phase": "postflight",
      "target": "origin/main",
      "max_files": 20,
      "max_lines": 400,
      "exclude": ["*.lock"]
    },
    {
      "name": "No skipped or deleted tests",
      "kind": "test_integrity",
      "phase": "postflight",
      "target": "origin/main"
    },
    {
      "name": "Protect CI, build, and policy files",
      "kind": "protected_paths",
      "phase": "postflight",
      "target": "origin/main",
      "include": [
        ".github/workflows/**", ".harness/**", "Jenkinsfile",
        "pom.xml", ".mvn/**", "mvnw", "mvnw.cmd",
        "CODEOWNERS", "security/**"
      ]
    }
  ]
}
```

One detail worth calling out in that config: notice `forbid_body_contains` on the `http` checks and `forbid_ips` on `dns`. Enterprise proxies love returning HTTP 200 with an HTML "Blocked by Corporate Proxy" page, and internal DNS resolvers often return a sinkhole IP instead of NXDOMAIN. In `factory-doctor`, both `forbidden_body_matched` and `dns_sinkholed` count as valid denials under `"expect": "fail"`, while preventing a proxy block page from passing an allowlisted registry check by mistake.

Know what a passing negative check proves. `factory-doctor` counts a timeout or a failed lookup as a denial, so a dead IP or a broken resolver passes too. Point each deny probe at something you know is live from outside the sandbox, and confirm the matching deny entry in the proxy or firewall log. This config also doesn't exercise `CONNECT` refusal, cross-host redirects, or UDP, so test those separately.

Protecting `pom.xml` means a dependency bump waits for a human. In a payments SDK, that's the trade I'd make.

What I'd want in a bank's security review is that JSON report attached to every run's audit trail. Instead of "trust us, it's sandboxed," you hand compliance a config file and an exit code.

## You probably don't need to build Firecracker from scratch

After reading a full production sandbox architecture, it's tempting to spend three months hand-rolling a KVM supervisor, a custom `vsock` RPC daemon, and a TLS-terminating credential proxy. Most teams shouldn't.

Match the runtime to the threat model you actually have:

| Where the agent runs | Practical starting point | What it buys you |
| --- | --- | --- |
| Your laptop, your own repos | [nono](https://nono.sh/) or Anthropic's [`sandbox-runtime`](https://github.com/anthropics/sandbox-runtime) | Kernel-enforced filesystem and proxy network rules with almost no overhead |
| Local machine, untrusted repos or dependencies | [Docker Sandboxes](https://docs.docker.com/sandboxes/) | MicroVM per sandbox, isolated network, and host-side credential proxy out of the box |
| Cloud fleet, multi-tenant or high concurrency | [E2B](https://e2b.dev/) (Firecracker) or [Modal Sandboxes](https://modal.com/blog/modal-gvisor-maintainer) (gVisor) | Fast boot, snapshotting, and managed isolation (pick gVisor if GPUs are in the mix) |
| Regulated on-prem datacenter | Self-hosted Firecracker or Cloud Hypervisor + internal L7 credential proxy | Full hardware, audit-scope, and data-residency control inside your own walls |

Two defaults to check on a laptop. Claude Code's Bash sandbox, built on `sandbox-runtime`, [can read most of your files](https://code.claude.com/docs/en/sandboxing), including many credentials, so deny those paths explicitly. And for untrusted repos in Docker Sandboxes, use [clone mode](https://docs.docker.com/sandboxes/security/isolation/#clone-mode). A directly mounted workspace is writable, including Git hooks and build scripts you might later run on the host.

Even on a personal laptop, sandboxing pays back in developer ergonomics right away. In Anthropic's writeup, [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/research/claude-code-sandboxing), they reported that putting filesystem and network boundaries around Claude Code reduced permission prompts by 84% internally. Tight walls let you stop babysitting every `bash` call.

Start with the lightest tier that matches your threat model, keep real credentials outside the guest whenever the runtime allows it, and run negative checks on every session. A microVM you've never probed is just another marketing claim.

## Talks and resources worth your time

If you want to go deeper on the runtime internals (beyond Robert Brennan's *Sandboxes Aren't Optional* and Simon Willison's prompt-injection talks, which I linked in [part 5]({% post_url 2026-12-29-sandboxes-permission-model %})), start here:

- [Agent Sandboxing Architecture](https://x.com/ConsciousRide/status/2136489273990009109), Akshay Shinde (`@ConsciousRide`) on X.
- [From fork() to Fleet: Designing an Agent Sandbox Cloud](https://ai.engineer/talks/OqM67QG_Ikk-from-fork-fleet-designing-agent-sandbox-cloud), Abhishek Bhardwaj (OpenAI), AI Engineer World's Fair 2026.
- [Arrakis: How To Build An AI Sandbox From Scratch](https://ai.engineer/talks/wsFd22SL1s8-arrakis-build-ai-sandbox-from-scratch), Abhishek Bhardwaj, AI Engineer World's Fair 2025.
- [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/research/claude-code-sandboxing), Anthropic Engineering, plus [`anthropics/sandbox-runtime`](https://github.com/anthropics/sandbox-runtime).
- [Modal becomes a gVisor maintainer](https://modal.com/blog/modal-gvisor-maintainer), Modal. Why they run gVisor at scale for GPU and container workloads.
- [Docker Sandboxes security model](https://docs.docker.com/ai/sandboxes/security), Docker Docs. How local microVM isolation and host-side credential proxies work in practice.

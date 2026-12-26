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
| User-space kernel (gVisor) | Application kernel (Sentry + Gofer) sits between app and host | Userspace kernel and its small host syscall allowlist | Extra per-syscall cost, easier GPU support | Untrusted code with container workflows or GPUs |
| Hardware microVM (Firecracker, Cloud Hypervisor, Kata, crosvm) | Dedicated guest kernel behind KVM | Minimal VMM, virtio devices, host-guest RPC | Boots or restores a guest, reserves RAM per VM | Adversarial multi-tenant code such as untrusted PRs |

![Animated comparison of three agent sandbox isolation tiers: an OCI container hitting a shared host kernel with an escape path to a neighbour tenant, a gVisor user-space kernel intercepting syscalls through Sentry, and a hardware microVM stopping guest syscalls at a dedicated guest kernel behind KVM.](/assets/images/2026/agent-sandboxing-isolation-tiers.gif)

Two details from the talks stand out to me.

First, gVisor is easy to dismiss if you only look at the "dedicated kernel" checkbox, and that'd be a mistake. In [Modal's writeup on becoming a gVisor maintainer](https://modal.com/blog/modal-gvisor-maintainer), they note they launch upwards of 40 million gVisor containers a day across coding agents, inference, and training. Sentry intercepts workload syscalls and limits itself to a small host allowlist, while still keeping GPU passthrough practical.

Bhardwaj makes the same point in his earlier AI Engineer talk, [Arrakis: How To Build An AI Sandbox From Scratch](https://ai.engineer/talks/wsFd22SL1s8-arrakis-build-ai-sandbox-from-scratch). He still picked Cloud Hypervisor for Arrakis because microVMs give you both a separate guest ring 0 and clean memory snapshots. Saving and restoring a running container whose state is tangled up in a shared host kernel is much uglier than snapshotting bounded guest RAM.

Second, I still think people over-index on the hypervisor debate. As I saw in [part 5]({% post_url 2026-12-29-sandboxes-permission-model %}), a microVM with a GitHub token in `ENV` and open port 443 leaks just as fast as a bare shell. And microVMs aren't magic walls either: virtio devices, hypervisor bugs, side channels, and the host-guest RPC channel are all still attack surface.

The kernel boundary contains guest-kernel exploits. Everything else has to live outside the guest.

## What has to live outside the guest

The part of this design I'd actually copy is how little it trusts either the guest or the model. Four pieces matter most, and they match the factory habits from [part 1]({% post_url 2026-12-01-agents-are-loops %}) and [part 4]({% post_url 2026-12-17-coding-agents-software-factory %}).

**1. Put the LLM loop outside the sandbox, and still distrust its output.**
Running the orchestration loop on the host keeps model API keys out of the guest. Even there, every tool call the LLM emits is treated as an untrusted proposal, because the model just read untrusted PR comments and build output. A deterministic policy gate sits in front of the host RPC daemon and validates every command independently: session identity, arguments, message size, and timeout. That's the same rule as writing boring, deterministic tools around an unpredictable loop, applied to host-guest boundaries.

**2. Leave the guest with only two narrow exits.**
Inside a hardened microVM (dedicated guest kernel, non-root UID, seccomp, read-only rootfs, ephemeral `/workspace`), there should be only two ways out: a strict `vsock` channel for control RPC, and a single `veth` interface routed exclusively to an L7 egress proxy. The proxy terminates TLS, allowlists exact destinations and methods, and blocks `CONNECT` tunnels, private IP ranges (cloud metadata endpoints, internal databases), and cross-host redirects. If you read [Private AWS Links Are Not On-Prem]({% post_url 2026-12-18-regulated-on-prem-aws-private-link %}), this is the same principle at a smaller scale: private routing alone doesn't define a trust boundary.

**3. Keep zero upstream secrets inside the guest.**
This is the piece I pointed toward at the end of [part 5]({% post_url 2026-12-29-sandboxes-permission-model %}). Instead of mounting a Git PAT or registry token into the sandbox, the guest holds only a short-lived, channel-bound proxy token. When the guest requests a package from the internal registry or pushes a branch to the allowed repo, the L7 proxy pulls the scoped credential from a vault and injects it on the outbound leg only. If a malicious `postinstall` script dumps `env` and `/proc`, nothing inside the guest works outside that single session and allowlist.

**4. Read outputs only after the guest stops, and separate telemetry from logs.**
Two subtle details here that most early agent platforms skip:
- **Host artifact gate:** Rather than mounting a host repo read-write or streaming files out of a running guest, stop the microVM first, extract the diff safely on the host (rejecting symlinks that escape `/workspace`), apply diff policies, and still treat the patch as untrusted until CI and a human sign off.
- **Trusted host telemetry versus untrusted guest logs:** A compromised guest can forge its own stdout or plant prompt-injection strings inside build logs that a downstream triage agent later reads. Audit records have to come from the host policy gate and egress proxy, kept strictly separate from guest output.

## A practical walkthrough: sandboxing a coding agent in a bank

Diagrams are easy to nod along to on X. A bank's security review is where this design actually gets tested.

Take a concrete scenario: a commercial bank wants a background coding agent to build, run tests, and propose fixes on pull requests for an internal Java and Spring payments SDK. Contributions come from several internal squads plus third-party contractors.

Without a real boundary, security shuts this down in five minutes, and they're right:
- A contractor branch or a poisoned transitive Maven plugin runs arbitrary code during `mvn test`.
- A prompt injection hidden in a PR review comment or test fixture can steer the agent's next tool call.
- `--network none` breaks the build because Maven has to pull internal artifacts from the bank's private mirror and the agent needs to push a fix branch.
- Auditors ask the exact questions I wrote about in [Private AWS Links Are Not On-Prem]({% post_url 2026-12-18-regulated-on-prem-aws-private-link %}): what hardware ran the untrusted code, which credentials were in reach, could a build reach core-banking subnets or the public internet, and where's the tamper-evident log of what left the boundary?

Here's how I'd wire it so compliance can sign off without slowing every PR down:

![Animated five-step walkthrough of a bank running a coding agent on an untrusted payments SDK pull request: ephemeral microVM spin-up, factory-doctor preflight verification, blocked exfiltration attempt logged by host telemetry, allowlisted package fetch with proxy-injected credentials, and post-stop artifact gate plus factory-doctor post-flight checks before opening a draft PR.](/assets/images/2026/agent-sandboxing-finserv-flow.gif)

1. **Per-PR tenant isolation.** Each contractor or squad PR boots its own ephemeral microVM and gets destroyed when the run ends. One business unit's payments repo never shares a kernel with another team's build on the same node.
2. **Bank-specific egress allowlist.** The on-prem L7 proxy allows only two routes: `GET` against the internal Maven mirror (with a read-only registry credential injected outbound) and branch-scoped pushes to the single target repo. Core-banking subnets (such as `10.42.0.0/16`) and the public internet stay blocked by default.
3. **Deterministic preflight checks.** Before the agent spends a single token, [factory-doctor](https://github.com/dewan-ahmed/factory-doctor) verifies both sides of the policy: the internal Maven mirror responds, while the open internet, core-banking TCP ports, external DNS, and host SSH paths all fail under `"expect": "fail"`.
4. **Post-stop diff and policy checks.** After the microVM stops and the host extracts the diff safely, `factory-doctor check --phase postflight` caps diff size (`diff`), catches skipped or deleted tests (`test_integrity`), and blocks edits to CI pipelines, `CODEOWNERS`, or `security/**` (`protected_paths`).
5. **An audit packet compliance can actually read.** Risk and compliance receive the host policy-gate and L7 proxy logs alongside the `factory-doctor` JSON report, kept separate from the guest's `mvn test` stdout.

Here's what that verification config looks like in `factory-doctor`:

```json
{
  "version": 1,
  "checks": [
    {
      "name": "Internal Maven mirror is reachable",
      "kind": "http",
      "target": "https://artifacts.internal.bank/repository/maven-public/",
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
      "name": "Protect CI and policy files",
      "kind": "protected_paths",
      "phase": "postflight",
      "target": "origin/main",
      "include": [".github/workflows/**", "CODEOWNERS", "security/**"]
    }
  ]
}
```

One detail worth calling out in that config: notice `forbid_body_contains` on the `http` checks and `forbid_ips` on `dns`. Enterprise proxies love returning HTTP 200 with an HTML "Blocked by Corporate Proxy" page, and internal DNS resolvers often return a sinkhole IP instead of NXDOMAIN. In `factory-doctor`, both `forbidden_body_matched` and `dns_sinkholed` count as valid denials under `"expect": "fail"`, while preventing a proxy block page from passing an allowlisted registry check by mistake.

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

---
title: "State That Survives a Crash (and Retries That Don't Double-Send)"
date: 2027-01-01T00:00:00-04:00
author: Dewan Ahmed
excerpt: "In-memory agent loops lose everything when a process dies and repeat side effects when they retry. Here is a small SQLite checkpoint and idempotency pattern that handles both."
series: around-the-model
series_part: 1
header:
  teaser: "/assets/images/2027/around-the-model-part-1.png"
  og_image: "/assets/images/2027/around-the-model-part-1.png"
  og_image_alt: "State That Survives a Crash: part 1 of Everything Around the Model"
tags:
  - ai
  - agents
  - software-engineering
---

{% include around-the-model-series.html %}

In [part 1 of my previous series]({% post_url 2026-12-01-agents-are-loops %}), I said the first question I ask about an agent framework is what happens when a run crashes halfway through. Then I spent the next four posts on tools, protocols, factories, and sandboxes, and never actually showed how to answer that question.

That omission is fair game to call out, because it is the exact wall you hit the week an agent moves past a demo. A loop that holds `messages = []` in a Python list works fine on your laptop for three turns. Put it in a worker that runs for twenty minutes, gets OOM-killed on turn 14, or hits a 503 right after sending a Slack message or creating a ticket, and two bad things happen. Either you start from turn 0 and pay for the whole run again, or you retry blindly and send the same notification twice.

This is part 1 of a five-part follow-up series called *Everything Around the Model*. The first series covered the loop, MCP, A2A, coding factories, and sandboxes. This one covers the operational pieces that sit around the model once runs have to survive real failures: durable state, agent identity, memory, session replay, and evals.

## Two failures that look like one

Teams often treat crash recovery and safe retries as the same feature, usually by sticking a retry loop around the whole agent call. That makes the problem worse.

There are two separate hazards here:

| Hazard | When it happens | What goes wrong without a guard |
| --- | --- | --- |
| Lost progress | Worker restarts, timeout fires, or process crashes between turns | Conversation history and tool results vanish, so the run starts over |
| Duplicate side effects | Tool succeeds on the remote side, then the connection drops before your process records the result | The next attempt runs the same write tool again and creates a duplicate email, PR, or ticket |

Durable state solves the first hazard. Idempotency solves the second. You need both, because resuming a crashed run *causes* retries at the exact boundary where the crash happened.

## Checkpointing the loop in SQLite

You do not need a distributed workflow engine to understand the mechanics. Start with the 50-line loop from the first series and move two things out of memory: the message log and a table of completed tool calls keyed by a deterministic idempotency key.

Here is a minimal, self-contained SQLite store and durable loop in Python. It uses a fake model so you can run it locally, kill it mid-run, and watch it resume without repeating the side effect:

```python
import hashlib
import json
import sqlite3
import sys
from pathlib import Path

DB_PATH = Path("agent_runs.db")


def init_db(conn: sqlite3.Connection) -> None:
    conn.execute("PRAGMA journal_mode=WAL")
    conn.executescript(
        """
        CREATE TABLE IF NOT EXISTS events (
            run_id TEXT NOT NULL,
            seq INTEGER NOT NULL,
            role TEXT NOT NULL,
            payload TEXT NOT NULL,
            PRIMARY KEY (run_id, seq)
        );
        CREATE TABLE IF NOT EXISTS tool_effects (
            idempotency_key TEXT PRIMARY KEY,
            tool_name TEXT NOT NULL,
            result TEXT NOT NULL
        );
        """
    )


def load_messages(conn: sqlite3.Connection, run_id: str) -> list[dict]:
    rows = conn.execute(
        "SELECT role, payload FROM events WHERE run_id = ? ORDER BY seq",
        (run_id,),
    ).fetchall()
    return [{"role": role, "content": json.loads(payload)} for role, payload in rows]


def append_event(conn: sqlite3.Connection, run_id: str, role: str, content) -> None:
    seq = conn.execute(
        "SELECT COALESCE(MAX(seq), -1) + 1 FROM events WHERE run_id = ?",
        (run_id,),
    ).fetchone()[0]
    conn.execute(
        "INSERT INTO events (run_id, seq, role, payload) VALUES (?, ?, ?, ?)",
        (run_id, seq, role, json.dumps(content)),
    )
    conn.commit()


def make_key(run_id: str, tool_use_id: str, name: str, args: dict) -> str:
    canonical = json.dumps(
        {"run_id": run_id, "tool_use_id": tool_use_id, "name": name, "args": args},
        sort_keys=True,
    )
    return hashlib.sha256(canonical.encode()).hexdigest()[:24]


def run_idempotent_tool(
    conn: sqlite3.Connection,
    run_id: str,
    tool_use_id: str,
    name: str,
    args: dict,
    handler,
) -> str:
    key = make_key(run_id, tool_use_id, name, args)
    cached = conn.execute(
        "SELECT result FROM tool_effects WHERE idempotency_key = ?",
        (key,),
    ).fetchone()
    if cached:
        return cached[0]

    # Pass the idempotency key to the downstream API as well when it supports one.
    result = handler(idempotency_key=key, **args)
    conn.execute(
        "INSERT INTO tool_effects (idempotency_key, tool_name, result) VALUES (?, ?, ?)",
        (key, name, result),
    )
    conn.commit()
    return result
```

Three design choices in that snippet do most of the work.

**Every turn commits before the next one starts.** `append_event` writes the assistant turn and the tool result turn to SQLite as they happen. If the process dies at turn 14, `load_messages(conn, run_id)` brings back turns 0 through 13 intact.

**The idempotency key is derived from `(run_id, tool_use_id, name, args)`.** If the crash happened after `send_notice` ran and committed to `tool_effects`, but before the tool result was appended to `events`, the resumed run computes the exact same key, finds the recorded result, and skips calling `handler` a second time.

**The key travels downstream too.** Recording the result locally only helps once that commit lands. There is still a narrow window where the remote API processed the request, but your worker died or the network dropped before you could record it. Passing `idempotency_key` to the downstream API (like Stripe's `Idempotency-Key` header, or a deterministic branch or PR key) closes that window, as long as the API honours the key. If it doesn't, a crash in that window can still send twice, and no local table will save you.

Check how long the other side remembers the key, too. Stripe's API v1 [can remove keys once they are at least 24 hours old](https://docs.stripe.com/api/idempotent_requests), which matters if a run sits paused over a weekend.

![Animated diagram of a durable agent run: the first two events checkpoint to SQLite, a crash hits right after a side-effecting tool writes to the idempotency table, and on resume the loop reloads both events, hits the cached idempotency key instead of re-sending, and finishes cleanly.](/assets/images/2027/around-the-model-part-1-flow.gif)

## Watching a crash and resume locally

To prove this does what it claims, wire the store above to a fake two-turn model and simulate a hard crash right after the side-effecting tool runs:

```python
SENT_LOG = Path("sent_emails.log")


def send_notice(idempotency_key: str, to: str, subject: str) -> str:
    with SENT_LOG.open("a") as f:
        f.write(f"{idempotency_key} to={to} subject={subject}\n")
    return json.dumps({"status": "sent", "key": idempotency_key})


def run_demo(run_id: str, crash_after_tool: bool) -> str:
    conn = sqlite3.connect(DB_PATH)
    init_db(conn)
    messages = load_messages(conn, run_id)
    if not messages:
        append_event(conn, run_id, "user", "Notify ops that preflight passed.")
        messages = load_messages(conn, run_id)

    # Turn 1: model requests send_notice
    if len(messages) == 1:
        tool_call = {
            "id": "call_01",
            "name": "send_notice",
            "input": {"to": "ops@example.com", "subject": "Preflight green"},
        }
        append_event(conn, run_id, "assistant", [tool_call])
        messages = load_messages(conn, run_id)

    # Execute pending tool call if the last message is from the assistant
    if messages[-1]["role"] == "assistant":
        call = messages[-1]["content"][0]
        output = run_idempotent_tool(
            conn, run_id, call["id"], call["name"], call["input"], send_notice
        )
        if crash_after_tool:
            raise SystemExit("simulated crash after tool ran, before event append")
        append_event(conn, run_id, "user", [{"tool_use_id": call["id"], "content": output}])
        messages = load_messages(conn, run_id)

    # Turn 2: model sees tool result and finishes
    if len(messages) == 3:
        append_event(conn, run_id, "assistant", "Done. Ops has been notified.")
        messages = load_messages(conn, run_id)

    return messages[-1]["content"]


if __name__ == "__main__":
    print(run_demo(sys.argv[1], crash_after_tool="--crash" in sys.argv))
```

Save both snippets as `durable_loop.py`. Run it once with `--crash`, then run it again without the flag using the same run ID:

```text
$ python durable_loop.py run-42 --crash
simulated crash after tool ran, before event append

$ python durable_loop.py run-42
Done. Ops has been notified.

$ wc -l sent_emails.log
1 sent_emails.log
```

One line in `sent_emails.log`, even though the worker crashed right after the send and restarted. Remove the `tool_effects` lookup and the notice goes out twice.

## Knowing what is safe to retry

Idempotency only works when your tools tell the loop which failures are worth retrying in the first place. A `400 Bad Request` or a checksum mismatch is going to fail the same way on attempt two. A `503` or a timeout might recover.

This is why I added an explicit `retryable` boolean to [artifact-bridge](https://github.com/dewan-ahmed/artifact-bridge)'s `--json` failure reports. Timeouts, network errors, HTTP 429, and HTTP 5xx come back with `"retryable": true`. Other HTTP 4xx responses, oversized responses, and HTML login pages come back with `"retryable": false`. It also streams to a temporary file and uses an atomic rename, and refuses to overwrite an existing output file unless `--force` is passed.

That combination is what I want from every tool an agent calls:

1. **Classify failures explicitly.** Return `retryable: true` or `false` so the loop does not guess from stderr text.
2. **Separate reads from writes.** Read-only checks like `factory-doctor` can be retried freely. Anything that mutates external state needs an idempotency key.
3. **Make local outputs atomic.** Partial files left behind by a killed worker poison the resumed run. Write to a temp path and rename on success.

## When SQLite is enough and when to reach for a workflow engine

For a single-process agent or a CLI running on one VM, SQLite in WAL mode handles thousands of runs without another service to operate.

The moment you run a fleet of stateless workers where run 42 starts on pod A, gets evicted, and resumes on pod B, a local file stops working. That is where durable execution engines like Temporal and Restate, or a Postgres-backed job queue, earn their complexity. The nice part is that the mental model stays identical: append-only event history for the loop, plus idempotency keys at every side-effect boundary.

## Where I think durable agent runs are heading

- **Checkpointing becomes the default, not an add-on.** LangGraph already has [checkpointers for SQLite and Postgres](https://docs.langchain.com/oss/python/langgraph/checkpointers). Soon, keeping `messages` only in RAM will look like keeping database state only in a global dictionary.
- **Tool calls will carry idempotency keys.** MCP tools can already [declare `idempotentHint`](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/) next to `readOnlyHint` and `destructiveHint`, but it is only a hint. A standard idempotency key field in the call itself is the obvious next step.
- **Human approvals will ride on the same mechanism.** Pausing a run for six hours while a reviewer approves a deploy is the same problem as surviving a crash: serialize the state, free the worker, and wake up on the next event.

In part 2, I'll look at the security half of running agents in the wild: giving an agent its own identity and scoped permissions instead of borrowing yours.

---

**A note on how this was made:** I developed this series with an AI assistant. The structure, the examples from my own projects, and the opinions are mine, pressure-tested and organized through that conversation.
{: .disclaimer}

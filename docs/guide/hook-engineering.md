# Native hook engineering

Root `hooks.json` contains one `oma-workflow` definition. It follows the
[Antigravity hook contract](https://antigravity.google/docs/hooks), with camelCase
stdin fields and JSON stdout. Timeout units are seconds.

| Event | Purpose | Output |
| --- | --- | --- |
| PreToolUse | Validate tool, owner, phase, path, locks, bounded review request, and native receipt sender | decision/reason; overwrite for controller/reviewer arguments |
| PreInvocation | Check the reported model and supply phase and controller context | injectSteps with an ephemeralMessage, or errorMessage and terminationBehavior on denial |
| Stop | End design, lock passed files, schedule <=3 repair units, or stop on blockers | decision/reason |

There is no BeforeModel override, AfterAgent learn nudge, custom hook profile,
undocumented model switch, or environment flag that silently disables the guard.
Node executes `hooks/scripts/guard.mjs` relative to the containing plugin directory.
The script resolves its libraries and controller relative to its own module.
The CLI can supply `PLUGIN_ROOT` and `PLUGIN_DATA`, but neither is required.

The guard expects exactly one workspace and a conversation ID from native payloads.
Only the owner can submit controller actions or edit scoped source. Read-only workers
have capability allowlists at the native agent level. Unknown tools, generic shell
calls, direct state/evidence writes, path escapes, and locked-file edits are denied.
Controller invocations are exact; root/owner and the Node executable are overwritten
from trusted metadata. Reviewer prompts are exact section IDs and are replaced with
one current source section plus evidence pointers.

`read_file` uses `Path`. Direct evidence reads, including file URIs, require the
Evidence Window. `write_file` supplies `Path` and `Content`. For `edit_file`, pass
one `Path` with either `Target` and `Replacement` or an `Edits` array of those pairs.
The guard checks all replacements before allowing the call. In files over 400
lines, target chunks must already exist and total at most 200 lines per call
unless the sealed plan permits a rewrite. The CLI applies the edits atomically.
Legacy file tools retain the same workflow restrictions.

State changes use atomic replace and an atomic directory mutex. A collision fails
closed rather than racing. If a process is killed while owning guard.lock, the
operator must inspect and remove the stale mutex. Do not remove a live mutex.

Stop processes only fully idle `NO_TOOL_CALL` or legacy `model_stop` events without
errors. It ignores duplicate execution numbers until relevant workflow progress
occurs. A new plan, start, verification or review receipt lets the next user turn
reuse execution zero. A true `continuationActive` or `continuation_active` still
allows completion and repair selection, but suppresses another automatic run.
Use `/oma-team-fix` to resume a pending batch. Missing reviews remain unknown.
Repairs retain the cycle limits, stagnation checks and two verification reminders.

Malformed safety-hook input yields a deny decision. Context errors inject a blocker;
Stop errors permit stopping with the error reported and cannot accept stale evidence.
These scripts cannot control whether an older CLI invokes a hook or ignores a field.
Use current clients and validate actual loaded hooks before relying on the harness.

See [the workflow contract](guarded-workflow.md) for schemas and honest-failure limits.
Development tests exercise native payloads and observable behavior, including bypass
attempts. They do not replace authenticated CLI testing.

The controller executes validators and writes immutable receipts directly. Replacing
tool output in PostToolUse cannot supply verification evidence. PreToolUse protects registered source snapshots,
large-file edits and clean reviewer packets. Research read coverage, narrow probes,
read-only dependency fingerprints, Python AST checks, grouped repairs and the central
judge are described in [the Part 1–7 runtime guide](series-runtime.md).

## Independent receipt capture

A review invocation creates a single-use ticket bound to a source hash or plan hash.
PreToolUse builds the packet and later captures the worker's native send_message.
The sender must differ from the owner and address that owner. When the CLI supplies
`rootConversationId`, it must match the owner. The hook records the child's own
`conversationId`. The parent cannot author a verdict or send steering messages.
Exact retries from the same actor are idempotent; changed or stale retries fail.
Current clients must invoke hooks in child conversations with truthful native metadata.
Missing runtime support leaves the verdict unknown, without a parent fallback.

## Continuity

PreInvocation injects a bounded context pack. Evidence Window uses integrity-checked
byte cursors. Session Trail records immutable handoffs and detects drift on resume.
See [schemas and care profiles](session-continuity.md). Checks and locks remain
mandatory even when care uses a smaller repair batch or review section.

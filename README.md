# Reusable metadata triage

Issue, PR, and backlog callers use
`bashrusakh/.github/.github/workflows/triage-<kind>.lock.yml@main`;
title/body compliance callers use
`bashrusakh/.github/.github/workflows/compliance.lock.yml@main`.
This intentionally trusts the central repository's `main`: later central model,
endpoint, and workflow changes take effect without editing callers. Unlike an
immutable revision, it does not freeze the reviewed workflow implementation.
Compiler, action, container, and shared prompt-import pins remain independent.
Central locks and validation CI use official gh-aw `v0.91.5`; the native MCP
gateway remains `v0.4.29`, with no container-pin override.

## Credential setup

Provision an Actions secret named `TRIAGE_API_KEY` in each calling repository
(or an organization secret explicitly available to that repository). Its value
must be a valid key for the provider configured by the central master. Callers
forward only that secret, not `secrets: inherit`:

```yaml
secrets:
  TRIAGE_API_KEY: ${{ secrets.TRIAGE_API_KEY }}
```

The masters consume it as `COPILOT_PROVIDER_API_KEY` for Copilot BYOK with provider
type `openai` (Ollama's OpenAI-compatible API). The configured model is
`gpt-oss:120b` at `https://ollama.com/v1`, with `ollama.com` as the provider
network allowance. Keep provider configuration central and the incoming secret
name neutral.

Before running provider inference, ensure each caller's `TRIAGE_API_KEY` secret
contains a valid Ollama API key, replacing keys from other providers as needed.
Unchanged wiring does not provision credentials; OpenCode keys and OpenAI OAuth
credentials do not
authenticate to this Ollama endpoint. GitHub does not expose stored secret
values for recovering an old `OLLAMA_API_KEY`; obtain a valid Ollama key instead.
Never place key values in workflow files.

Local validation and compilation do not verify authentication, model access,
or available Ollama quota. The previous deployment encountered a weekly quota
limit; restoring its configuration does not establish that quota is available
now. No operational canary or successful provider inference is asserted here.

Callers retain their own triggers, permissions, and `contract_files`. The
metadata-only tool and label restrictions and trusted caller-policy resolution
are unchanged. The compliance master is comment-only: it reports through a
single managed comment (plus `hide_comment` for the resolved state) and never
labels, assigns, closes, or renames items.

## Merge readiness

Callers use `bashrusakh/.github/.github/workflows/merge-readiness.yml@main`.
The workflow owns only `merge-ready`, `merge-conflict`, and `needs-update`.
It reads GitHub's current merge state, never merges or updates a branch,
and does not execute PR code or use an LLM.

Every eligible event requests a repository-wide reconciliation: discover and
clean stale managed labels on closed PRs (rechecking their current state),
then reconcile all open PRs, including drafts. Pending events are interchangeable
because no event-specific PR list is used.

The native repository-scoped concurrency group uses `queue: single` and
`cancel-in-progress: false`: one active writer, at most one pending sweep.
A new event replaces the pending sweep, not the active writer. Superseded
pending runs can appear as cancelled in Actions; this is intentional.
The next sweep reads current state and covers events for different PRs.
No per-PR runners, external queue, lock or credentials are required.

Keep readiness automation off PR heads: callers must not use
`pull_request`, `pull_request_target` or `pull_request_review`.
Use default-branch CI start/completion, external check-suite/status,
default-branch push, manual dispatch on the default branch and a scheduled
full sweep. CI start can invalidate a previous ready state; completion can
restore it. The scheduled sweep covers lifecycle/review changes without CI,
such as draft conversion, review dismissal or closing without merge, and
repairs missed events or failed runs. Use a 15-minute schedule unless a
repository intentionally accepts a longer delay. GitHub may delay schedules.

The central job rejects PR-event callers and non-default-branch refs before
the concurrency group, and ignores its own workflow_run events. During
migration an old caller may still create a skipped PR job. Already recorded
failed/cancelled PR checks are historical and are not rewritten; a new PR head
can avoid those old checks after the caller is migrated.

This separation matters for dependency bots that evaluate all branch checks,
not just mandatory ruleset checks. Do not change their test or merge policy
to accommodate cancellations of repository metadata automation.

This is eventual reconciliation, not a merge gate. Runner availability,
GitHub merge-state calculation and API failures can delay label updates.
Do not configure the metadata workflow as a required status check.

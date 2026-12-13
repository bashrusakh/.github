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

Reconcile all open PRs, including drafts, and discover and clean stale managed
labels on closed PRs (rechecking their current state). Every run reads current
state and does not depend on historical webhook payloads.

Run on a 15-minute schedule (or an intentionally longer repository-specific
interval) and allow manual dispatch on the default branch. Do not trigger on
PR, review, push, status, check-suite or workflow-run events. These can generate
a burst of redundant jobs, attach canceled jobs to PR heads, or feed back into
workflow events. The central job rejects legacy callers with these events
before entering concurrency.

The repository-scoped concurrency group uses `queue: max` and
`cancel-in-progress: false`. There is one writer at a time; waiting jobs are
not superseded by newer jobs. GitHub allows up to 100 pending jobs, but a
15-minute schedule produces only four per hour rather than one per webhook.
If runners are unavailable for a prolonged period or users manually flood
dispatches, the queue can still fill; GitHub also may delay/drop schedules.
No external queue, lock or credentials are required.

This is periodic, eventually consistent metadata, not a merge gate. Changes
to CI, reviews, drafts and PR lifecycle are reflected on the next successful
sweep. A manual default-branch dispatch is available when an earlier refresh
is needed. No immediate freshness or runner availability is guaranteed.

Dependency bots may evaluate all branch checks, not just required checks.
Keeping readiness off PR heads avoids interference without changing their test
or automerge policy. Historical failed/cancelled PR checks are not rewritten.
Do not configure the metadata workflow as a required status check.

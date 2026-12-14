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

PR lifecycle and trusted review events go directly to the individual PR
writer. Explicit caller CI workflow start/completion events, external check
suite completion and commit status events resolve affected PRs by verified
association or current head/test-merge SHA. Unrelated commits do not fan out.
A base-branch push discovers all open PRs targeting that branch and any
closed PRs with stale managed labels. All routes use the same per-PR
concurrency group; the writer reads current state only after obtaining it.
There are no manual or scheduled readiness sweeps.

Each PR has its own `queue: single` with `cancel-in-progress: false`:
one active writer and at most one waiting writer; a newer request replaces
an older waiter for that PR. No intermediate event needs replay because each
writer reads current GitHub state after acquiring the group. Active writers
are not interrupted between removing and adding labels. Distinct PRs keep
independent groups. Matrix fail-fast is disabled and at most eight jobs per
matrix run concurrently; the matrix limit is 256 affected PRs per event.
Runner shortages and failures can delay updates. A temporary UNKNOWN
mergeability is re-read with bounded backoff.

Caller workflow_run subscriptions must name actual CI workflows, never
wildcards or PR Merge Readiness itself. The central guard also rejects
unrecognized workflow names, self-originating GitHub Actions check suites,
and obsolete scheduled/manual callers. Update both the central allowlist
and caller list when adding a relevant CI workflow.

Direct fork/Dependabot review events are skipped when the token may be
read-only; a later trusted CI or lifecycle event reconciles those PRs.
Direct PR events may still create a non-required branch check. Do not
configure readiness as a required check; dependency-bot settings are
unchanged. This is eventual metadata, not a merge gate.

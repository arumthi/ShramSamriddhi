# Spec-driven development pack

`specs/` and `.specify/memory/constitution.md` are the source of truth for building. Where `docs/` disagrees (NPS-Lite, auto-enrolment, wallet, percentage deduction), the specs win.

| Order | Feature | Delivers |
| --- | --- | --- |
| 1 | `specs/001-work-attendance-pay` | Sign-up, jobs, offline attendance, payment through a mock partner |
| 2 | `specs/002-scheme-eligibility` | Rule-based scheme check and hand-off |
| later | not yet specified | Pension saving and contractor match, blocked on open questions |

## Use it
1. On a new branch, optionally set up [GitHub Spec Kit](https://github.com/github/spec-kit): `uv tool install specify-cli`, then `specify init --here --integration claude` (or your agent; check `specify init --help` for flags).
2. Copy this pack into the repository root **after** step 1, so its constitution replaces the blank template.
3. Ask your coding agent: "Read the constitution and specs/001-work-attendance-pay. Run a consistency analysis and list gaps. Do not write code yet."
4. Then: "Implement Phase 1 and Phase 2 of tasks.md, tests first. Stop at the checkpoint." Review, then continue one phase at a time.

If a Spec Kit command cannot find the feature, name the folder in your request.

## Before real users or money
Resolve every `[NEEDS CLARIFICATION]` item.

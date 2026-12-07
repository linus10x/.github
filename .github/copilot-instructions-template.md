# Copilot instructions — <REPO NAME> (template)

Copy this file to `.github/copilot-instructions.md` in a repository, replace
every `<PLACEHOLDER>`, and delete sections that do not apply. Keep it short;
instructions that are wrong or stale are worse than none.

## What this repository is

<One paragraph: purpose, who operates it (solo operator, linus10x), and what
must never break.>

## Stack and layout

- Language/runtime: <e.g. TypeScript on Node 20 / Python 3.12>
- Entry points: <paths>
- Tests live in: <paths>
- Build/run commands: <exact commands>

## Working rules

- Make the smallest change that satisfies the request; no unrelated edits.
- Follow the existing patterns in the file you are editing before introducing
  a new one.
- Never commit secrets, credentials, tokens, or personal data. If a change
  seems to need one, stop and say so instead.
- Do not edit generated files, lockfiles by hand, or anything under
  `.github/workflows/` unless the task is explicitly about them.
- Every behavior change needs a test that fails without it and passes with
  it. Name the test in the pull request.
- Pull requests follow the account PR template: summary, evidence, tests,
  risk, rollback. Claims must trace to a source a reviewer can open.

## Repository-specific notes

<Per-repo facts Copilot cannot infer: data sources of truth, deployment
target, freeze windows, files that are load-bearing, known traps.>

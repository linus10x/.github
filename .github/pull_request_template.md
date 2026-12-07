## Summary

<!-- What this changes and why, in two or three sentences. Link the issue or
     request it answers: Fixes #123 / desk-ops Request NNN. -->

## Evidence

<!-- What proves the change is needed and correct: links to the source data,
     the failing test or report it answers, measurements before/after.
     Claims must trace to a source a reviewer can open. -->

## Tests

<!-- Commands run and their results. Name the test that proves each
     acceptance criterion. If a check could not be run, say so and why;
     never claim a result that was not observed. -->

## Risk

<!-- What could break, who is affected, blast radius. Note anything touching
     money, credentials, production data, or a live site. -->

## Rollback

<!-- The exact step that undoes this change (revert commit, redeploy prior
     artifact, restore from backup). "Revert this PR" is acceptable only if
     the change is fully contained in this PR. -->

## Checklist

- [ ] One logical change; no unrelated edits
- [ ] Tests added or updated; CI green on this exact head
- [ ] No secrets, personal data, or files over 1 MB
- [ ] Docs or README updated if behavior changed
- [ ] Required reviews and approvals recorded for this exact head

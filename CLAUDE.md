# auto-test: one plan part per session

This repository tests a chain of Claude Code scheduled-task runs. Each run is a fresh session and builds exactly ONE part of `docs/plan.md`.

## Every run, in this order

1. Start from the latest `main` (`git fetch origin main && git checkout -B work origin/main`).
2. Safety check: if an open pull request already has the label `auto-next` or a title starting with `Part `, stop at once and say "Another part is still open."
3. Read `docs/handover.md`. It names the next part. If it says `Next: none`, say "The plan is finished." and stop.
4. Build only that part, exactly as `docs/plan.md` says. Never build two parts.
5. If the part needs an answer from the owner that is not in `docs/answers.md`, ask the question, wait for the answer, write it in `docs/answers.md`, then build. Never guess.
6. Update `docs/handover.md`: replace it with the state only (last part done, `Next: part N` or `Next: none`).
7. Commit on a branch named `claude/part-N`, push, and open a pull request titled `Part N` into `main`.
8. Add the label `auto-next` to the pull request ONLY if the next part exists and its text in `docs/plan.md` does not say it needs the owner. Create the label first if it does not exist. Otherwise add no label.
9. Merge the pull request (squash) and stop. Say in one line which part was built and whether the label was added.

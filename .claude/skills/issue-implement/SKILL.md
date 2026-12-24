---
name: issue-implement
description: 承認済みの要件定義と外部仕様に沿って実装し、人の承認後に develop 向け PR を作る(3段階の3番目)。
disable-model-invocation: true
---

# Phase 3: Implementation

Read `../issue-requirements/references/common.md` first and follow it.

## 1. Implement

Switch to the issue branch and check that both `requirements.md` and `spec.md` are approved. Implement the spec and nothing more. If the spec is wrong or incomplete, stop: go back to `/issue-spec <N>` instead of deciding here.

The Web app is on hold: if the spec needs Web changes, confirm first.

## 2. Verify

- iOS: the Stop hook builds Swift changes. Run the `ios-reviewer` subagent on the diff. Give copyable commands for the related test classes instead of running them (`ios-build-test` skill).
- Database or timetable data: use the `db-update-verify` skill, local only. Never write to production.
- Bus stop names: use the `regenerate-stops-json` skill.

## 3. Get approval

Present: changed files, how each acceptance item in `spec.md` is met, review findings, what was verified, and what the user still has to check by hand (tests, screens). Ask for approval to commit, push and open the PR, then stop and wait. Only an explicit yes counts; after further changes, ask again.

## 4. Commit and open the PR

After approval, stage only the files of this issue and commit (`git commit -F <message file>`, Japanese, `動詞: 変更内容`), ending the body with `Closes #<N>`. The issue closes when the commit reaches `main`.

```bash
git push -u origin HEAD
gh pr create --base develop --title "<Japanese title>" --body-file <scratchpad>/pr_body.md
```

PR body, in Japanese: the issue (`#<N>`), links to both documents, what changed, how it was verified, and unchecked manual items.

Do not merge the PR, close the issue, or comment on it unless the user asks.

---
name: issue-requirements
description: GitHub Issue の要件定義書を作り、人の承認を得る(3段階の1番目)。
disable-model-invocation: true
---

# Phase 1: Requirements

Read `references/common.md` in this skill's directory first and follow it.

1. Read the issue and create or switch to the issue branch.
2. Read the related design documents listed in the root `CLAUDE.md`, and the current behavior in the code.
3. Ask the user about anything the issue leaves open. Do not fill gaps by guessing.
4. Write `10_Document/09_Issue/<N>/requirements.md` in Japanese, with these headings:
   - 背景・目的
   - 要件 (numbered `R1`, `R2`, …)
   - 完了条件 (each tied to a requirement number)
   - 対象外
   - 未決事項 (must be empty before approval)

State what is needed and why. No screen design or implementation.

5. Get approval as described in the common rules, then point to `/issue-spec <N>`.

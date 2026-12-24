---
name: issue-spec
description: 承認済みの要件定義から外部仕様書を作り、人の承認を得る(3段階の2番目)。
disable-model-invocation: true
---

# Phase 2: External specification

Read `../issue-requirements/references/common.md` first and follow it.

1. Switch to the issue branch. Check that `requirements.md` is approved.
2. Read the issue, the requirements, `10_Document/02_基本設計/20_仕様書.md`, the UI design spec, and the current behavior in the code.
3. Write `10_Document/09_Issue/<N>/spec.md` in Japanese: behavior visible from outside only.
   - 画面・表示 (layout, text, states)
   - 操作と動き
   - 異常時の動き (empty, error, offline)
   - データ・外部連携 (what is read or stored, as the user observes it)
   - 受け入れ確認項目 (manual checks, each tied to a requirement number)
   - 未決事項 (must be empty before approval)

No class design, file names or code. Every requirement must be covered; add no behavior without a requirement.

4. Get approval as described in the common rules, then point to `/issue-implement <N>`.

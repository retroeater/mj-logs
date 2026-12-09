# CHAT-1209-WKP-44

- 着手日時: 2026-12-09
- 対象issue: #564
- ブランチ: work/1209-wkp
- 着手時HEAD: 6022a287e6

## 指示

【Claude作成】Claude Code 向け指示：朝の報告（actions/morning.md）に、開いている常設 issue の9節を足してマージする（#564） Chat-Ref: CHAT-1209-WKP-44 マージ: 承認済み（チャットで）。条件: (1) テスト（`python3 -m unittest discover -s scripts/tests`）が通る。足すテストは、9節の行の形（番号・題・最終更新日）・印の付き方（直近26時間に開いた・開き直した・コメントが付いた）・開いている常設 issue が0件のときの「なし」・issue を読めないときに9節が「取得できず」になり1〜8節が止まらないこと (2) 1〜8節の出力が変わらない（既存のテストが通る） (3) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が scripts/morning_report.py・（issue を引くなら）scripts/actions_status.py・それらのテスト・docs/notes/github-actions.md の朝の報告と `MJ_READ_TOKEN` の項・このログ・docs/decisions だけ (4) 自己レビューで直していない指摘が残らない。1つでも満たさなければマージせずに止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-wkp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
朝の報告に、開いている常設 issue（ラベル `種類: 常設`）を載せる節を足し、開いている常設 issue に確実に気付けるようにする。きっかけは AIC の系列（CHAT-1209-AIC-102〜104）が入れた常設 issue「「鳳凰」の鳳凰位の行と「タイトル」の不整合」（regenerate-page.yml の job `houou_seat_issue` が部品 `upsert-issue` で開き、不整合が無ければ閉じる）。名簿の不一致・画像のリンク切れなど、ほかの常設 issue にも効く。
決定（2026-12-09、平野さん）

* 朝の報告に、開いている常設 issue（ラベル `種類: 常設`）を載せる節を足す（載せずに issue の通知だけにする案は採らない。AIC のチャットで決めた）
* 開いている常設 issue をすべて毎朝載せ、直近26時間に開いた・開き直した・コメントが付いたものに印を付ける（変化のあったものだけを載せる案・印なしの案は採らない）
* 1件の行は番号・題・最終更新日。変化のあった行は行頭に印を付ける（開いた日は出さない）
* 節は末尾に9節として足す（1〜8節の番号は変えない）
* mj-logs の Secret `MJ_READ_TOKEN`（fine-grained のトークン「mj-read-for-mj-logs」）に Issues の Read-only を足して読ませる（run-daily に一覧を作らせて artifact で渡す案は採らない）。平野さんが 2026-12-09 に足した（チャットでスクリーンショットを確かめた。保存の済みは平野さんの申告）
* 上の「マージ:」の行の条件 (1)〜(4) をすべて満たしたら、Code が cloudflare へマージしてよい（ほかの問いと分けて聞いた）

前提（チャット側。平野さんの決定ではない）

* 朝の報告は mj-logs の `.github/workflows/sync-from-mj.yml` が、mj の scripts/actions_status.py（その中で scripts/morning_report.py）を `MJ_READ_TOKEN` で動かして書く（チャット側が 2026-12-09 に mj-logs のワークフローと docs/notes/github-actions.md で読んだ。要確認）。issue の読み取りは actions_status.py の `get()`（取り直しつき）を使えるか確かめ、使えれば使う
* 今の節は8つ（scripts/morning_report.py の冒頭の説明。8節は「mj-logs へ写さなかったファイル」）。AIC の伝言には7つとあったが、実物は8つ
* 2026-12-09 の時点で開いている常設 issue は10件（チャット側が REST で数えた: #713・#679・#572・#568・#545・#506・#481・#475・#426・#357）。どれも開いたままの知らせ用の型
* 行の形の案: `- 【新】[#番号 題](https://github.com/retroeater/mj/issues/<番号>)（最終更新 YYYY-MM-DD）`（印の無い行は `- [#番号 題](…)（最終更新 YYYY-MM-DD）`）。並びは番号の降順。最終更新日は issue の `updated_at` の JST の日付。印の語・並びは実物の他の節の形に合わせて変えてよい（変えたら報告に書く）
* 印の判定（決定の「開いた・開き直した・コメントが付いた」）は、`created_at`・直近のコメントの時刻・reopened のイベントで見る。`updated_at` だけで代えない（ラベルや本文の編集でも印が付いてしまうため）。窓の起点は1・3・4節の「見た範囲」と同じ考え方でよい（実物に合わせて Code が選び、選んだ形を報告に書く）。API の呼び出しが件数ぶん増えるので、取り直しと、取れなかったときの「取得できず（理由）」を入れる
* issue を読めない（権限の不足を含む）ときは、9節を「取得できず（理由）」にし、1〜8節は今までどおり書く（7節が `cyber_section()` の失敗で1〜6節を止めない形と同じ考え方）
* docs/notes/github-actions.md の朝の報告の節の説明と、`MJ_READ_TOKEN` の権限の記述（Contents・Actions の Read と書かれている箇所があれば）を、9節と Issues の Read に合わせて直す
* 朝のチャットの skill（ohayo-morning-report、アカウントの skill）は、チャット側が9節を読むように直す（この指示では触れない）
* 足すのは既存のスクリプトの処理だけで、mj のワークフロー・ジョブは増えない（mj-logs の Actions の分は public のリポジトリで割引 100%。docs/notes/github-actions.md「Actions の使用量」）

手順

1. 上の前提（朝の報告を書く経路、今の節の数、`get()` の使える形）を確かめ、食い違えば止まる。9節を足し、テストを足す（修正前のコードでは新しいテストが落ちることを先に確かめる）。docs を直し、決定を docs/decisions/automation.md に足す
2. 自己レビュー（docs/notes/self-review.md）。往復は2回まで。origin/cloudflare を取り込んで「マージ:」の行の条件を確かめ（確かめた一覧をログに書く）、`git push origin work/1209-wkp:cloudflare` でマージする
3. マージの push の後、mj-logs の actions/morning.md が書き直されるのを待ち（15分まで。待っても書き直されなければ「未確認の項目」に回す）、9節に開いている常設 issue が並ぶか・印の付き方を確かめてログに引用する。「取得できず」と出たら、マージは戻さず理由をログに書いて報告する（読み取りの権限が効いていない見込みなら「判断が必要なこと」に書く）。#564 にマージと確かめをコメントする（本文・状態・ラベルは変えない）

止まる条件

* 前提（朝の報告を書く経路・今の節の数）が実物と食い違う
* 「マージ:」の行の条件のどれかを満たさない（満たさなかった条件と中身を書く）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が scripts/morning_report.py か scripts/actions_status.py の同じ関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで docs/decisions・docs/logs の末尾の追記どうし以外の衝突が出た（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* #564 に他セッションの着手中コメントがある
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-WKP-44.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1209-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1209-wkp/docs/logs/CHAT-1209-WKP-44.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-wkp
- 確認用URL: なし
- マージ: 未
- issue: #564
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6022a287）: https://github.com/retroeater/mj-logs/tree/main/guide/6022a287

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6022a287/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6022a287/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6022a287/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6022a287/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6022a287/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6022a287/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a01e48e5.md

# CHAT-1207-FLT-14

- 着手日時: 2026-12-07
- 対象issue: #722（閉じたまま）
- ブランチ: work/1207-flt-deps（CHAT-1207-FLT-13 の続き）
- 着手時HEAD: 7da64c01f

## 指示

【Claude作成】Claude Code 向け指示：ask_data・ask_data_schedule の直接の依存を表に足し、条件を満たせば作り直しの判定の変更（CHAT-1207-FLT-13）を cloudflare へマージする
Chat-Ref: CHAT-1207-FLT-14
マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。2026-12-07 19:16 に平野さんが、この条件でのマージをほかの問いと分けて認めた）
貼る時機: いつでも（CHAT-1207-FLT-13 は判断待ちで止まっている。FLT-12・FLT-13 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-deps の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1207-flt-deps を続けて使う（CHAT-1207-FLT-13 の変更の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1207-FLT-13 の判断待ちへの回答。`ask_data`・`ask_data_schedule` が直接読んでいる元を `SHARED_GENERATORS` に足し、作り直しの判定の変更をまとめて cloudflare へマージする。

### 決定（2026-12-07、平野さん）
- FLT-13 の判断待ち1は (d): `ask_data`（houou_pages・live_pages）と `ask_data_schedule`（pro_pages・saikyo_pages）の直接の依存を両方足す。`generate_houou_pages.py` の変更で 30 ページ中 15 ページが選ばれるのは認める（19:13。FLT-13 の止まる条件「半分以上のページが選ばれる」はチャット側が置いた基準で、平野さんの決定ではなかった。この基準は外す）
- FLT-13 の判断待ち2は A: Code の形のまま（top_page の houou_pages は `generate_top_page.py` で直接 import しているので残し、ask_data_saikyo の間接の houou_pages は外す。表には直接 import している元だけを書く。FLT-13 の前提の例はチャット側の誤り）（19:14）
- 下の止まる条件をすべて満たせばマージしてよい（19:16）

### 前提（チャット側。平野さんの決定ではない）
- 作り直し（regenerate-page.yml・`scripts/regenerate.py`）は選んだページを順に作り直し、並走しないので、15 ページになっても Sheets API の1分あたりの読み取り上限（#662）に当たらない見込み（要確認。ワークフローの `concurrency`・スクリプトの実行の順序と、#662 で入れた待ちや再試行の仕組みを読んで確かめ、根拠の行を報告に引用する）
- FLT-13 のレビュー後のコメントの直し（d9c726b76）は未レビュー。今回の追加と合わせて、差分全体を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md）

## 手順
1. CHAT-1207-FLT-13 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1207-FLT-14` を足す。#722 に着手をコメントする。`ask_data`・`ask_data_schedule` の直接の依存を表に足し、検査を直す。docs/notes/static-generation.md の該当の記述を直す
2. 確かめ: テスト。変更の前（origin/cloudflare）と後の前後の表を作り直し、後が前を必ず含むことを見る（ログに載せる）。上の前提の「順に動く・#662 に当たらない」を確かめる。差分全体（d9c726b76 を含む）を自己レビューする
3. 止まる条件に当たらなければ、スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする（読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。マージ後、#722 に SHA と `Chat-Ref: CHAT-1207-FLT-14` をコメントする（閉じたまま）

## 止まる条件（1つでも当たればマージせずに止まる）
- 前後の表で、変更の後に選ばれなくなるページが1つでもある
- 作り直しが並走する、または 15 ページの作り直しで #662 の読み取り上限に当たる恐れがあると分かった（根拠と選択肢を報告に書く）
- 自己レビューで直す必要のある指摘が出て、2回の往復で解けない
- 差分に、`scripts/regenerate.py`・`scripts/tests/test_regenerate.py`・`scripts/generate_pro_pages.py` の `簡略化:` コメントの削除・docs・テスト以外が入る
- 決定に無い形を選ぶ必要が出た
- テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/regenerate.py` の同じ行・関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。取り込んだ後はテストと前後の表の確かめをやり直す
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1207-flt-deps
- ログ: https://github.com/retroeater/mj/blob/work/1207-flt-deps/docs/logs/CHAT-1207-FLT-14.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-flt-deps
- 確認用URL: なし
- マージ: 未
- issue: #722
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c1128f4b）: https://github.com/retroeater/mj-logs/tree/main/guide/c1128f4b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

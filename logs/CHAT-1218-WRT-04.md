# CHAT-1218-WRT-04

- 着手日時: 2026-12-18
- 対象issue: （起票する）
- ブランチ: work/1218-wrt-4
- 着手時HEAD: 8b47d0c77a

## 指示

【Claude作成】Claude Code 向け指示：JPMLリーグの成績ページ jpml/ を未公開で作る（jwrc/・wrcr/ と同じ作り） Chat-Ref: CHAT-1218-WRT-04 マージ: 判断待ちで止まる（プレビューを平野さんとチャット側が見てから決める） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1218-wrt-4 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
第1期JPMLリーグ（最終節 2027-01-21、成績とボーダーは 2/6 のトーナメントまでに発表）の成績を載せるページ jpml/ を、jwrc/・wrcr/ と同じ作りで未公開のまま作り、作業ブランチのプレビューで確かめられるところまで進める。公開は別の issue（2月、成績が入ってから）。
決定（2026-12-18、平野さん）

* JPMLリーグの成績ページを作る。URL は jpml/（「タイトル戦」タブの slug「jpml」に合わせる）
* シートは「JWRC」「WRCR」と同じブック（R_タイトル戦_成績）の「JPML」シート。項目は「JWRC」と同じ12列（名前・期・順位・結果・合計・第1〜5節・表示・備考）。今は見出しだけで行は空
* JPMLリーグは全30節の日程で、各選手はそのうち5節に出る（WRC・WRC-R と同じ）。よって第1〜5節の列は、その選手が出た5回分
* ランキングの部門は WRC・WRC-R と同じ（9部門）。規定（出場の下限）も同じ値にする。ただし、規定に届く人が0人の部門だけは規定を外して全員を並べ、部門に「規定なし（到達者がいないため）」の旨を添える。1人でも届いたら自動で規定ありに戻る（外す時期をあらかじめ決めない形。JPMLリーグだけに効かせ、ほかの大会の振る舞いは変えない）
* 公開は第1期の成績が入ってから（2月）。今回は未公開（noindex・メニューやサイトマップから辿れない）で作る。公開のときのメニューの位置は「女流桜花」と「WRC」の間（公開の issue に書く）

前提（チャット側。平野さんの決定ではない）

* 作りの手本は wrcr/（docs/notes/wrcr-top.md。`generate_houou_pages.py` を大会の設定 `Contest` で動かすだけ）。大会の差は docs/notes/league-pages-compare.md に列を足す（`scripts/tests/test_league_pages_compare.py`）。新しいページの確かめは docs/new-page-checklist.md「作る段の確かめ」（最上位のフォルダを足すときの navbar.js の分岐・AI 検索の系統の一覧〈`ASK_SECTION_DIRS`・`SECTIONS`・ask-worker.md の表〉、`_redirects`、`.assetsignore`、check-assets の許可リストなど）
* 「JPML」シートは今は行が無い。生成は行が0でも止まらず、「成績は第1期の終了後に載せる」旨の空の状態のページを出す形がよい（チャット側の案）。「表示」が Y の行の数の範囲（`rows`）の下限は0にする。範囲の上限と、行が入った後に下限を上げるかは、Code が案を「判断が必要なこと」に書く
* 画面の確かめは、作業ブランチの中だけで、WRCR シートの第1期など既存の大会の行を JPML として流した仮のデータ（コミットしない、テストの fixture など）で行い、規定なしの部門の表示も見る。本番のデータ・シートには書かない
* 最高到達・現タイトルホルダーは「タイトル」タブの「JPMLリーグ」の決勝を読む見込み（第1期の決勝はまだ無い。要確認）。公式の成績表の URL（`result_urls`）は、第1期の成績表が出てから足す（今は大会のページ `result_index` の URL を Code が公式サイトで確かめる。分からなければ空で、要確認として報告）
* OGP 画像は docs/notes/ogp.md の規則で `img/ogp/jpml/` を作る

手順

1. 同じ論点の open issue を検索し（クローズ済みも含めて確認。JPMLリーグ・jpml/ の語。#488・#497 は閉じている見込み）、同じ論点の open issue があれば止まって報告する。無ければ「作る」issue と「公開」issue を起票する（docs/new-page-checklist.md。公開の issue の本文には上の公開の決定〈時期は第1期の成績が入ってから・メニューは女流桜花と WRC の間〉を書く）。
2. 作る issue で、jpml/ を wrcr/ と同じ作りで作る（大会の設定・生成スクリプト・`regenerate.py` のページ・AI 検索の系統とデータ・league-pages-compare.md の列・docs/notes/jpml-top.md〈jwrc/ と違うことだけ〉・決定の記録）。規定なしの扱いは大会の設定の選択肢として足し、ほかの大会の生成物が変わらないことを `regenerate-page.yml` の `dry_run`・`compare_ref: origin/cloudflare` で確かめる（jwrc/・wrcr/・houou/・ouka/ の差分0）。作り終えたら docs/notes/self-review.md のとおり自己レビューする。
3. 作業ブランチのプレビューで、空の状態の jpml/ と、仮のデータで描いたトップ・個人成績・ランキング（規定なしの部門を含む）・順位変動を、スマホの幅と PC の幅で確かめ、画面の写しと気づいた点をログに書いて止まる（マージは判断待ち）。

止まる条件

* 同じ論点の open issue がある・他セッションの着手中コメントがある
* 未マージの work/ ブランチが、変えるファイル（`generate_houou_pages.py` の大会の設定・`lib/ranking.py`・`regenerate.py`・`assets/nav.js`・`workers/ask/src/ask.mjs`・league-pages-compare.md など）の同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* `compare_ref` の比べで、ほかの大会の生成物に差分が出た（直してから再び比べる。直せなければ止まる）
* テスト（check-assets.yml）が通らない
* 本番のデータ・シートに書く必要が出た（書かずに止まる）
* 決定に無い仕様（画面の文言・規定の値・範囲など）で迷ったら、仮置きして進め、仮置きの一覧を「判断が必要なこと」に書く
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（プレビューの確認待ちで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-WRT-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0.: 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致した
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- Chat-Ref の重複: `CHAT-1218-WRT-04` のコミットは0件。`WRT` は同じチャットの続き（01〜03 はこのセッションで実施）
- 0章ゲート: 指示文に決定（2026-12-18、平野さん）の節があり、実装はその決定の範囲
- 作業ブランチ: work/1218-wrt-4 を origin/cloudflare（8b47d0c77a）から作った
- 同じ論点の issue（`search/issues`、JPMLリーグ・jpml の語。クローズ済みを含む）:
  - open で同じ論点のものは無い。#615（open）は「連続通過」の数え方の論点で、JPMLリーグを例に挙げるだけ（別の論点）
  - #488・#497 は closed
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の件名とログ）: 同じ目的のものは無い。
  work/1217-prp が `_redirects`（選手の年カードの行）と `scripts/tests/test_trailing_slash_redirects.py` を変えているが、jpml/ で足す行とは別の箇所（止まらない）
- 実行中の run: 47899610594（候補の調べもの）が 2026-12-07 から queued のまま（ジョブ0件）。この指示とは関係しない

## 報告

- 状態: 対応中
- ブランチ: work/1218-wrt-4
- ログ: https://github.com/retroeater/mj/blob/work/1218-wrt-4/docs/logs/CHAT-1218-WRT-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-wrt-4
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3efe8b54）: https://github.com/retroeater/mj-logs/tree/main/guide/3efe8b54

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3efe8b54/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3efe8b54/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3efe8b54/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3efe8b54/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3efe8b54/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3efe8b54/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/19abde6d.md

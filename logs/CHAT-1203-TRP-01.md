# CHAT-1203-TRP-01

- 着手日時: 2026-12-03
- 対象issue: #236
- ブランチ: work/1203-trp
- 着手時HEAD: 00c214b7e

## 指示

【Claude作成】Claude Code 向け指示：title/ の入口の検索に「最近見た選手」（#236）を足し、プレビューで止まる
Chat-Ref: CHAT-1203-TRP-01
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1203-trp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-trp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
title/ の入口の検索（`assets/title.js`、#364）は選手を探す部品なのに、鳳凰戦・女流桜花・WRC・最強戦にある「最近見た選手」（#236）が無い。同じ考え方で足し、プレビューまで作って止まる。

### 決定（2026-12-03、平野さん）
- title/ の入口の検索に「最近見た選手」を入れる
- localStorage のキーは `mj:recent-players:title`（ページごと・大会ごとに分け、名前は `mj:recent-players:<ページの slug>` にそろえる。サイト共通の1つの一覧にはしない。PRP 系列のチャットでの決定）
- 履歴に入れるのは、検索結果で選手の写真カードを開き、出場した期の一覧を出したときだけ（検索の結果が1人になったとき・`?q=` で開いたときは入れない）
- 「最近見た選手」の名前を押したら title/ の中で、その名前で検索し、その選手の写真カードを開いて期の一覧まで出す（pro/ の個別ページへは移らない）
- 履歴が無いときに代わりの1件（現タイトルホルダーなど）は出さない（入口の現タイトルホルダーの写真カードと重なるため）
- マージはプレビューを見てから決める

### 前提（チャット側。平野さんの決定ではない）
- 出し方・上限・並び・消し方は最強戦の検索（`assets/saikyo.js`）の「最近見た選手」に合わせる案（検索欄が空のときに同じ場所へ出す、新しい順、同じ選手は先頭へ、上限・✕ で1件ずつ消す・「保存データを消す」を置かない、名前の後ろの所属・期の表記、別名〈改名〉の扱い）。title/ と最強戦の JS・CSS は共通化していない（docs/notes/title-pages.md「検索」）ので、今回も共通化しない案。どれも saikyo.js・docs/notes/saikyo-page-design.md の実物で確かめ、合わせられない所は理由をログに書く（要確認）
- localStorage の規約は docs/new-page-checklist.md「localStorage の規約」（接頭辞 `mj:`・値は JSON・同意の表示なし）。この節の書き直しは PRP 系列の次の指示が行うので、今回は触らない
- PRP 系列の次の指示が `assets/league.js` の既定のキー（`mj:recent-players`）を無くす予定。title/ は `league.js` を使わない作り（要確認）で、今回は `league.js` に触らない
- title/ の検索の対象には連盟の外の選手もいる（要確認）。名前の後ろの表記が付けられない選手の出し方は最強戦に合わせる

## 手順
1. 確かめてログの `## 経過` に書く（食い違えば止まる）: #236 の Open/Closed（Closed なら止まる）／`assets/title.js` の検索の作り（写真カードを開いて期の一覧を出す関数と行番号、`?q=`・`?name=` の初期値の処理）と、title/ が `league.js` を読んでいないこと／`assets/saikyo.js` の「最近見た選手」の関数と行番号・上限・表示の形／`git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変えるファイル（`assets/title.js`・title/ の CSS・title/ を生成するスクリプト・docs/notes/title-pages.md）の同じ関数・節を変えていないか
2. 上の決定と前提のとおり作り、作業ブランチに push してプレビューを用意する。テストの置き場所に既存の title/ の検索のテストがあれば足す。確かめの欄として、次の端のデータの見え方を `## 経過` に書く: いちばん長い名前の選手／出場した期がいちばん多い選手／連盟の外の選手／別名（改名）のある選手／履歴に今の検索データに無い名前が入っていたとき（壊れた JSON を含む）／履歴が5件を超えたとき（上限が最強戦と違えばその値）
3. docs を直す: docs/notes/title-pages.md「検索」に仕様を足す（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる。同じ趣旨の記述は置き換え・拡張してよい）。docs/decisions/title.md に上の決定を足す。#236 に着手中のコメント（本文・状態・ラベルは変えない）

## 止まる条件
- 手順1の前提が実物と食い違う、#236 が Closed、他セッションの着手中コメントがある
- 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分が次の範囲を超える: `assets/title.js`、title/ の CSS、title/ を生成するスクリプトとそのテスト、生成物の title/ のページ、docs/notes/title-pages.md、docs/decisions/title.md、ログ。生成物の差分は、入口の検索の部品と title/ の JS・CSS の読み込みの版の値で説明できるものだけ（ほかのページ・シートの変化による差分が出たら一覧を書いて止まる）。`assets/league.js`・`assets/saikyo.js`・docs/new-page-checklist.md は変えない
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない）
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-TRP-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `git fetch --unshallow`（既に浅くない）。`CHAT-1203-TRP-01` のコミット・`TRP` の識別子のコミットと `docs/logs/CHAT-*-TRP-*.md` はどのブランチにも無い。CLAUDE.md は起動時から変わっていない（`HEAD..origin/cloudflare -- CLAUDE.md` が0件）
- 作業ブランチ: ローカル・リモートとも `work/1203-trp` が無いため `git checkout -b work/1203-trp origin/cloudflare`
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- 0. 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致

### 手順1の確かめ（着手時 00c214b7e）

- #236: Open（ラベル「分野: UI/UX」）。コメントは3件: 2026-10-12 の着手中（HOU-30、houou/players/。済み）、2026-12-02 の pro/ の着手中と判断待ち（PRP-48、`work/1101-prp-pub`、pro/ の最近見た選手）。
  pro/ の分は判断待ちで、触るページ（pro/）も title/ と別なので、他セッションの着手中には当たらないと判断した（同じ issue の別ページ）
- `assets/title.js` の検索（`DOMContentLoaded` の2つ目の節）:
  - 写真カードを開いて期の一覧を出すのは `buildPlayer()`（227行）のボタンの click。開くときに `closeOthers()`（211行）で他を閉じる
  - `applyFilter()`（256行）が結果を作り直し、該当が1人なら `list.querySelector('.mj-title-result-toggle').click()` で開く（302行）
  - 初期値は `filterInput.value = params.get('q') || params.get('name') || ''`（309行。`QUERY_PARAM` 87行・`LEGACY_QUERY_PARAM` 89行）。URL は書き換えない
  - データは `title/search.json`（`build_search_data()`、約71KB・選手583名）を検索欄のフォーカス・入力のときに `load()`（144行）で読む
  - title/ のページは `assets/title.js` だけを読み、`league.js` を読んでいない（`title/index.html`・各ページに `league.js` の読み込みなし）
- `assets/saikyo.js` の「最近見た選手」は個人成績（`saikyo/players/`、末尾の節）にある。最強戦トップの検索（title.js が写した元）には無い。
  `RECENT_MAX = 5`（683行）、`readRecent()` 741行・`writeRecent()` 749行・`currentName()` 760行（「別名」で現在名に）・`recent()` 764行（新しい順、データにいる選手だけ、無ければ最新の最強位の1件）・`showRecent()` 810行・`remove()` 845行・入れるのは `show()` 1038行（同じ選手は先頭へ）。
  表示: 検索の候補と同じ枠（`role="listbox"`）の行に、左に時計の印・写真 32px（無ければ頭の1字の丸）・名前（連盟の在籍者は後ろに「（東京・30期）」）・右に最後の年度「2025年度」・「✕」（1件ずつ消す。「保存データを消す」は無い）。キーは `data-recent-key`（生成の `RECENT_KEY`）
- 未マージの `work/` で、この指示で変えるファイルに触るもの: `origin/work/1101-prp-pub`・`origin/work/1203-prp-yt`（同じ差分）が `scripts/generate_title_pages.py`（`member_link()`・`member_holder()`・`period_body()`・`pages()`、期ページの行き先）と
  `docs/notes/title-pages.md`（「期ページ」の項目と「データ源」の「連盟プロ以外」の項目）を変える。この指示が変える `build_search_data()`・`search_html()`・`prepare()`・「検索」の項目とは別の箇所なので止まらない。`assets/title.js`・`style.css` に触る未マージのブランチは無い

## 報告

- 状態: 対応中
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1203-TRP-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: なし
- マージ: 未
- issue: #236
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8e17f69e）: https://github.com/retroeater/mj-logs/tree/main/guide/8e17f69e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00c214b7.md

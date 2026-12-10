# CHAT-1210-SRV-21

- 着手日時: 2026-12-10
- 対象issue: #734（段3の下調べ）・#271
- ブランチ: work/1210-srv
- 着手時HEAD: 7cac5f53ef（origin/cloudflare と同じ）

## 指示

【Claude作成】Claude Code 向け指示：全体の直しの段3（Bootstrap を外す・`style.min.css`・`theme-color`）の下調べと進め方の案（調査だけ。変わるのはログだけ）
Chat-Ref: CHAT-1210-SRV-21
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
作業ブランチ: クラウドセッションで実行する。work/1210-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1210-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

## 目的

全体の直し（#734）の段3（Bootstrap を外す・`style.min.css`・`theme-color`〈#271〉）に入る前に、実物で手間と危うい所を洗い出し、指示を何本に分けてどの順で入れるかの案を出す。ファイル（ログのほか）は変えない。

### 決定（2026-12-10、平野さん）

- 段3に進む（「次に進む」。#101 の公開と books/ の廃止は済んでいる）

### 前提（チャット側。平野さんの決定ではない）

- 既決（docs/decisions/site-review.md の CHAT-1209-SRV-02 の節）: 決定2（`style.css` のコメントは配信物から落とし、再生成のときに `style.min.css` を書いてコミットし、ページはそちらを読む）、D6（押した手応えは Bootstrap を外す段の後）、D9（`theme-color` を系統ごとに明暗2色で入れ、iPhone でプレビューを見てからマージ。Bootstrap を外す段に同梱）
- 基準の計測（docs/notes/perf-baseline.md）: 全 3,791 ページが bootstrap.min.css と bootstrap.bundle.min.js を読む。JS は実行時に使う所が無いと静的に言える（`data-bs-*` は navbar.js が document.write で書く古いナビの中だけで、直後に新しいナビ `mjNavBand()` に置き換わる）。CSS で当たる規則は Reboot・`:root` の変数・`.visually-hidden(-focusable)`・`.navbar` だけ。これを今の実物で確かめ直す（食い違えば表に書く）
- チャット側の判断: 範囲の外に残った古い記述3つ（`style.css` のコメント「transitionを付けない方針を踏襲」、帰り道の生成スクリプト2本のコメントが退役した docs/new-site-design.md を指す、docs/notes/cloudflare.md の「現在の `cloudflare` / `gh-pages` の先頭には無い」）は、段3の実装の指示に入れて直す案にする（この指示では直さない。場所だけ表に書く）
- 段3の対象のうち、ほかの系列の受け持ち（TOP の `navbar.js`・`assets/nav.js`、AIC の `workers/ask/`、各ページの系列の生成スクリプト）に触る所は、どれが誰の受け持ちかを handover.md 4章の受け持ちの表（あれば）で確かめて表に書く（要確認）

## 手順

1. 洗い出す（表にしてログに書く）:
   (a) 古いナビ（黒い帯・`data-bs-*`・`.navbar`）が、今も見た目か動きに残るページと、その原因（生成スクリプト・テンプレートの名前）
   (b) Bootstrap の CSS に頼っている所: Reboot と `:root` の変数・`.visually-hidden(-focusable)`・`.navbar` のほか、生成された HTML と `style.css`・各ページの CSS・JS で使われている Bootstrap のクラスと変数（`--bs-*`）を全件。外したときに `style.css` へ移す規則の見込み（行数・バイト数）
   (c) Bootstrap の JS: `bootstrap.` の呼び出し・`data-bs-*` の全件と、外したときに動きが変わる所の有無
   (d) Bootstrap を読む箇所（テンプレート・生成スクリプト・手書きの HTML・`_headers`・`llms.txt`・サイトマップ・テスト）の全件と、受け持ちの系列
   (e) `style.min.css`: 再生成の流れ（regenerate-page.yml・Workers Builds）のどこで書き、どのテストで `style.css` との食い違いを止めるかの案。今のテストで `style.css` を名指ししているものの一覧
   (f) `theme-color`: 系統（新サイトの基本の形・番組の濃色の系統・そのほか）ごとの帯の色の今の値（明・暗）と、`<meta name="theme-color" media=...>` を入れる場所（テンプレートごと）の案
2. 進め方の案を書く: 指示を何本に分けるか（例: ①JS を外す ②CSS を外して `style.css` へ移す ③`style.min.css` ④`theme-color` と古い記述3つ）、各本の変わるページ数・受け持ちの系列への伝言の要否・確かめ方（スクリーンショットで見比べるページの代表）・止まる条件の見込み。順は、壊れたときに戻しやすいものから。
3. `## 報告` の「判断が必要なこと」に、平野さんに伺う必要があるもの（例: 古いナビが残るページの扱い・`theme-color` の色の選び方）を1件ずつ、選択肢と推奨を添えて書く。ログを CLAUDE.md「ブランチ運用」の手順で cloudflare へ入れる（決定を docs/decisions に足す決まりがあれば、それに従ってよい）。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない
- ログと docs/decisions のほかのファイルを変える必要が出た（変えずに報告する）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-SRV-21.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1210-srv はマージ済みで origin/cloudflare の祖先だったので `git merge --ff-only origin/cloudflare` で進めた

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7cac5f53）: https://github.com/retroeater/mj-logs/tree/main/guide/7cac5f53

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bb70698f.md

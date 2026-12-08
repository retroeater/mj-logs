# CHAT-1208-AIC-88

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-aic-nav
- 着手時HEAD: 1ec67248d9

## 指示

【Claude作成】Claude Code 向け指示：共通ナビが古い形（濃色の帯）のまま残っているページを洗い出す（調べだけ） Chat-Ref: CHAT-1208-AIC-88 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示。変えてよいのは docs/logs と docs/decisions だけ〉 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic-nav を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-nav の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic-nav を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
サイトの公開しているページのうち、共通ナビが新しい形（細い帯・≡ のメニュー・AI 検索のアイコン）になっていないページを洗い出し、統一するか・どこまでやるかを平野さんが数を見て決める材料を作る。コードは変えない。
決定（2026-12-08、平野さん）

* 共通ナビが古い形のまま残っているページを、調べだけの指示1本で洗い出す（チャット側の案 A。今は直さない）

前提（チャット側。平野さんの決定ではない）

* 新しい形にするページは `navbar.js` が決める（`newNavCurrent` が入るパス・ファイル名と、`<body>` の `mj-saikyo-n-page`・`mj-live-n-page`・`mj-title-n-page`。帯だけ新しい形にするページは `mj-nav-only-page`）。一覧と仕様は docs/notes/design.md「1」の冒頭と「共通ナビ（新しい形）」の行（guide dececea5 の写しでチャット側が読んだ）。それ以外のページは `navbar-dark bg-dark` の古い形（同じ節）。実物と食い違えば実物を正にしてログに書く
* log/ は新しい形で、AI 検索のアイコンも出ている（CHAT-1208-AIC-87 のログ `## 経過`「(d) 画面」）
* 牌効率・良栄の成績・成績詳細は帯だけ新しい形にした（#719、2026-12-07 に閉じた。docs/decisions/design-renewal.md）
* 共通ナビ（`navbar.js`・`assets/nav.js`）は TOP 系列の受け持ち。未マージの `work/1205-top` が `navbar.js` を変えている（CHAT-1208-AIC-87 のログ `## 経過`「(e)」の時点。要確認）

手順

1. 公開しているページ（`.html` と、`_redirects` で `index.html` を返すディレクトリ。`.assetsignore` で配信しないもの、転送だけのもの、docs・workers・テスト用のものは除く。除いた種類と数も書く）をすべて挙げ、各ページを次の4つに分ける: (a) 新しい形 (b) 帯だけ新しい形 (c) 古い形（濃色の帯） (d) 共通ナビを読み込まない。分け方は `navbar.js` の判定（関数名と行番号を添える）とページの `<body>` の class・`navbar.js` の読み込みで決める
2. ログの `## 経過` に、4つの区分ごとの数と、(c)・(d) のページの一覧を表で書く（列: パス・ページの名前〈`<title>`〉・生成するスクリプト〈手で置いたページは「手書き」〉・本文が新サイトの基本の形か古い形か）。同じ生成スクリプトのページが多いときは、スクリプトごとにまとめた数と代表のパス3つでよい（ただし (c)・(d) の合計の数は全件で数える）。(c) のうち、本番で開いて古い形を確かめたもの3ページ（`https://ryoei.pro/<パス>?v=<任意の値>`、UA は `mj-internal`）も書く
3. (c)・(d) を、統一するときの手間でまとめた案（例: 帯だけ替える〈#719 の形〉で済むもの・本文も作り直しが要るもの・ほかの系列が作り直し中のもの・載せたままでよいもの〈転送先が無い古いページなど〉）に分け、まとまりごとに得・損と変わるファイル・受け持ちの系列・指示の本数の見込みをログの「判断が必要なこと」に書く。チャット側の推奨は書かない。あわせて、未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で `navbar.js`・`assets/nav.js`・`style.css` の「新しいナビ」の節を変えているものを書く。上の「決定」を docs/decisions の分野のファイル（docs/decisions/README.md で決める）に記録する

止まる条件

* 前提の事実が実物と食い違い、どちらが正かでこの調べの範囲が変わる（範囲が変わらないものは止まらず、ログに書いて進める）
* 差分が docs/logs と docs/decisions の外に出る
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-88.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1ec67248）: https://github.com/retroeater/mj-logs/tree/main/guide/1ec67248

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fc74a414.md

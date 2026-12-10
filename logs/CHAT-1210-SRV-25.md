# CHAT-1210-SRV-25

- 着手日時: 2026-12-10
- 対象issue: #734（段3②の続き）
- ブランチ: work/1210-srv
- 着手時HEAD: e4bec08d5e（CHAT-1210-SRV-24 の判断待ちの最後。origin/cloudflare を含む）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1210-SRV-24 の続き（印刷では帯を出さない・辞書の CSS の `media` を外す）を直し、SRV-23・24 と合わせて cloudflare へマージする
Chat-Ref: CHAT-1210-SRV-25
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。未マージの work/1210-srv を続けて使う（CHAT-1210-SRV-23・24 の判断待ちの直しに続けてマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1210-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。work/1210-srv に CHAT-1210-SRV-23・24 の直しが入っていなければ止まる。

## 目的

CHAT-1210-SRV-24 の「判断が必要なこと」2件に平野さんが答えたので、その答えのとおりに直し、SRV-23（Bootstrap の CSS を外す）・SRV-24（印刷にも `style.css` を当てる・クレジットの行）と合わせて cloudflare へマージする。

### 決定（2026-12-10、平野さん）

- 印刷では、どのページでも帯（ナビ）を出さない（案B。`@media print` で帯を隠す。表のページだけ帯の固定を外す案A は採らない。紙ではナビが働かないため）
- `scripts/generate_resource_dictionary.py` が `resource_dictionary.css` を読む `<link>` の `media="screen"` を外す（案A。変えるのはその属性だけ。今回は触らない案B は採らない。印刷で画面と同じものが隠れるよう、`style.css` とそろえるため）
- マージは、CHAT-1210-SRV-23 と同じ「止まる条件」に当たらなければ承認済みとする（SRV-23 のマージを承認済みとした 2026-12-10 の答えと、上の2件の答えによる）

### 前提（チャット側。平野さんの決定ではない）

- チャット側の判断: 変えるのは、(1) `style.css` の `@media print` に帯を隠す規則を足す（対象は帯の `<nav>`。古いナビと帯の両方に当たる選び方にし、画面の規則には触れない） (2) `scripts/generate_resource_dictionary.py` の `media` の削除と、辞書のページの再生成 (3) それらを名指しするテストの直し (4) docs/decisions/site-review.md への記録。印刷で帯を隠したことで上の余白が不自然になるページがあれば、`@media print` の中で余白を直してよい（足した規則は報告に書く）
- 辞書のページの受け持ちの系列のファイルは、`media` の属性を消すことのほかは変えない

## 手順

1. 未マージの work/1210-srv を用意し、origin/cloudflare を取り込む（「作業ブランチ」の行のとおり）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）。生成物の衝突は、取り込んだ後に再生成して解く。
2. 「前提」の (1)〜(4) を行い、要るページを再生成する。`python3 -m unittest discover -s scripts/tests` を回す。docs/logs/CHAT-1210-SRV-24.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1210-SRV-25` を足す（`## 指示` 欄は変えない）。
3. CHAT-1210-SRV-23 と同じ代表13ページ・幅・配色・フォーカスで画面を撮り、SRV-24 の after と比べる（画面は変わらないはず。ノイズの扱いは SRV-23 と同じ）。印刷の表示で、SRV-24 の5ページに表の2ページ（`rh_results.html`・`rh_results_detail.html`）と辞書のページを足した8ページを撮り、どのページの印刷にも帯・隠し文字・スキップリンク・辞書の案内文が出ていないことを確かめて、画像の要点をログに書く。差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 印刷の崩れ・画面への影響・受け持ちの外の変更）。要修正が出たら、直さずに止まる。
4. 確かめる: (a) テストがすべて通る (b) 画面の撮り比べでノイズのほかに違いが無い (c) 8ページの印刷で、帯・隠し文字・スキップリンク・辞書の案内文が出ていない (d) コンソールに新しいエラーが無い (e) 差分が SRV-23・24 の範囲と「前提」の (1)〜(4)、再生成の生成物、docs/logs・docs/decisions だけ。すべて満たしたら、docs/decisions/site-review.md に `## 2026-12-10（CHAT-1210-SRV-25）` の節で「決定」を書き、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番の `/` と `/pro/` で bootstrap.min.css を読んでいないこと・そのファイルが 404 になること・`style.css` の `<link>` に `media` が無いことを確かめる。#734 に段3②の完了をコメントする。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1210-srv がリモートに無い、または SRV-23・24 の直しを含まない
- 手順3のレビューで要修正が出た。手順4の (a)〜(e) のどれかを満たさない
- ほかの系列の受け持ちのファイルを、`media` の属性を消すほかに変える必要が出た（変えずに止まる）
- 取り込みで、上の手順1で解き方を決めていない衝突が出た
- 再生成で、Sheets API の 429 などによりページが欠けた
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（画面と印刷の撮り比べの結果の表、`style.css` に足したバイト数、ページあたりの読み込みの減りを含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-SRV-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1210-srv はリモートにあり、SRV-23（b38b0c374e）・SRV-24（b6ef3f3815）の直しを含む。origin/cloudflare は HEAD の祖先で、取り込みは要らなかった
- 着手中のコメントを #734 に書いた（issuecomment-7586716913）
- 手順2:
  - `style.css` の末尾に `@media print` の節を足した（40bb4a92ae・cdbcd25f69）。中身: `nav.navbar { display: none !important; }`（古いナビも帯も `nav.navbar`）と、表のページの上の余白 `body.mj-table-page, body.mj-table-page.mj-nav-only-page { padding-top: 0; }`（固定の帯のために空けている `padding-top: var(--content-offset, …)` を印刷では外す）。画面の規則は変えていない
  - 最初は `display: none` だけにしたが、帯の `.navbar.mj-nav-band { display: flex }`（7335行目、詳細度 0,2,0）が `nav.navbar`（0,1,1）に勝ち、印刷に帯が残った（8ページとも帯が見えた）。印刷の中だけ `!important` にして直した（別のコミット）
  - `scripts/generate_resource_dictionary.py` の `resource_dictionary.css` の `<link>` から `media="screen"` を消した（変えたのはその属性だけ）。辞書のページは作業ブランチで regenerate-page.yml（target_page=resource_dictionary）を回して再生成した（run 48550833025、成功。コミット 1a1127a567。差分は `resource_dictionary.html` の `<link>` の1行だけ）
  - 名指しするテストの直しは無かった（`test_resource_dictionary.py` は `href="resource_dictionary.css"` を見るだけで、media を見ていない）。テスト OK
  - CHAT-1210-SRV-24 のログの状態の末尾に「 / 続き: CHAT-1210-SRV-25」を足した
- 手順3（画面）: 13ページ×明暗×2幅（画面・全体）とフォーカス3枚を撮り（a25）、SRV-24 の after（a24）と比べた。計算済みスタイル（カスタムプロパティを除く）は全要素で一致。画素の違いは live/ 明 390（1.491%・1.193%、SRV-22・23 で分かった同じ値・同じ範囲のノイズ）と pro/ayumu.shikata.39/ の全体の撮影（0.001%、x812〜815 の同じ所に同じコードでも出るノイズ）だけ。フォーカスは一致。コンソールは `net::ERR_FAILED` ×712 だけ
- 手順3（印刷）: 8ページ（index・pro/・pro/ayumu.shikata.39/・title/houou/42.html・about/・rh_results.html・rh_results_detail.html・resource_dictionary.html）を、幅 794px・`emulateMedia({ media: 'print' })` で、全体の画像と PDF で撮った
  - 8ページとも、帯（`nav.navbar`）0、`.visually-hidden`・`.visually-hidden-focusable` の見えている要素 0（221・3・3・10・7・4・304・3 個のうち）、辞書の案内文（`.mj-dic-after`、3つ）0。body の上の余白 0
  - 画像の要点: どのページも1ページ目の上端から本文（トップは「ryoei.pro」の見出し、辞書は「辞書」の見出しと3つのボタン）が始まる。帯のぶんの空きは無い。rh_results_detail.html は PDF の2ページ目の上端が表の見出しの行（ブラウザが印刷で繰り返すもの）で、1ページ目の最後の行（2025-09-06）の次の行（2025-08-25）から続き、行は欠けていない（PDF の文字を取り出して並びを確かめた）
- レビュー（新しい文脈のサブエージェント1回。観点: 印刷の崩れ・画面への影響・受け持ちの外の変更）: 要修正なし

| 指摘 | 扱い |
|---|---|
| 印刷（30ページ、各系統。index・404・live/・wayhome/・exam/・study/・mtsuku・saikyo/・houou/・calendar/・log/・r/・title/・rh_results*・辞書・about/・pro/・jwrc/・ouka/ など）: 見えている帯 0、body・html の上の余白 0、fixed の要素 0。sticky の見出し・動画の一覧の絞り込み欄は各ページに繰り返さない | 問題なし |
| 実際の Ctrl+P に近い条件（emulateMedia を使わず、画面の状態のまま page.pdf()）: `--content-offset` が 48px のままでも rh_results_detail は行 321 件が PDF に全部あり、2ページ目は見出し行から始まる | 問題なし |
| 提案: ≡ のメニューを開いたまま印刷すると、メニューのシート（`.mj-nav-sheet`・`#mj_nav_scrim`、`position: fixed`、nav.js が body の直下に置く）が全ページに出て本文を覆う。`@media print` に `.mj-nav-sheet, #mj_nav_scrim { display: none !important; }` を足す案 | 見送り（メニューを開いたまま印刷するときだけで、要修正ではない。#734 にコメントで残し、次の段の指示で扱う） |
| 参考: 動画のページ（黒地）を印刷すると、背景が刷られず淡い字が白地に残り読みにくい（SRV-24 の media の削除から。帯とは関係なし） | 見送り（範囲の外。#734 にコメントで残す） |
| 画面: 足した規則は `@media print` の中だけで、`!important` もその中の1か所。画面（390px）で帯・余白・辞書の出し分けは前のまま | 問題なし |
| 受け持ちの外: ほかの系列のファイルは `scripts/generate_resource_dictionary.py` の `media` の属性の削除だけ。リポジトリに `media="screen"` は残っていない | 問題なし |

- 手順4: (a) テスト OK (b) 画面はノイズのほかに違いなし (c) 8ページの印刷で帯・隠し文字・スキップリンク・辞書の案内文 0 (d) 新しいコンソールのエラーなし (e) origin/cloudflare との差分は、SRV-23（`style.css` の先頭の塊・page.py・404.html・`assets/vendor/bootstrap/` の削除・CLAUDE.md・design.md）、SRV-24（`media` の削除・about のクレジット）、この指示（`style.css` の末尾の `@media print`・辞書の `media`）、再生成の生成物、docs/logs・docs/decisions と docs/notes/cloudflare.md の1行（「Reduce unused CSS」の行を「採用」に直した。SRV-23 のレビューで出た、実態と合わなくなる記述）。`git grep "bootstrap.min.css\|assets/vendor/bootstrap"` は経緯の記録（docs/logs・docs/decisions・perf-baseline.md・退役した new-site-design.md・top-page.md の「直さなかった記述」の行）のほかで0件
- マージ: 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめ、`git push origin work/1210-srv:cloudflare`（d9a7f0e596..2bfe08a16f）。SRV-23・24・25 の直しが一緒に入った。check-runs は Workers Builds の mj・mj-ask・mj-pros-redirect・mj-scheduler が success、sync が success
- 本番（mj-internal の UA で1回ずつ）: `/`・`/pro/` の HTML に bootstrap の語は0件で、`style.css` の `<link>` は `<link rel="stylesheet" href="…style.css">`（media なし）。`/assets/vendor/bootstrap/css/bootstrap.min.css` は 404。`/style.css` の先頭は `/*! ==== Bootstrap から移した規則(#734) ====`。`/resource_dictionary.html` の `resource_dictionary.css` の `<link>` も media なし
- #734 に段3②の完了をコメントした（issuecomment-7587085529。見送った2件も書いた）

## 報告

- 状態: 完了
- ブランチ: work/1210-srv
- ログ: docs/logs/CHAT-1210-SRV-25.md
- 比較URL: https://github.com/retroeater/mj/compare/d9a7f0e596...2bfe08a16f
- 確認用URL: プレビューは見ていない（本番で確かめた: `/`・`/pro/` で bootstrap を読まず、`style.css` の `<link>` に media が無く、bootstrap.min.css は 404）。見た目の印: about/ のクレジットの行が「画面の基本の規則（一部）」
- マージ: 済み（2bfe08a16f。CHAT-1210-SRV-23・24 の直しを含む。Workers Builds の mj は success）
- issue: #734 に段3②の完了をコメントした（#734 は段3③以降が残るので開いたまま）
- 判断が必要なこと: なし（レビューの提案2件は #734 のコメントに移した: ≡ のメニューを開いたまま印刷するとシートが全ページに出る件、黒地の動画のページの印刷で淡い字が読みにくい件）
- 未確認の項目: なし
- エラー: なし

大きさ（SRV-23 で足した塊。この指示で末尾に `@media print` の節を足した）:

| 項目 | 値 |
|---|---|
| `style.css` に足したバイト数 | 先頭の Bootstrap の塊 9,313（SRV-23）＋末尾の `@media print` の節 573（この指示）＝ 9,886 |
| ページあたりの CSS（生 / gzip / brotli） | 前 449,406 / 89,190 / 69,592（bootstrap.min.css と style.css の2本）→ 後 227,228 / 61,477 / 49,010（style.css の1本。Node の zlib、gzip level 9・brotli） |
| 減り | 222,178 / 27,713 / 20,582（生で 49.4%）。要求が1本減る |

画面の撮り比べ（代表13ページ×明暗×390/1280、画面の高さ・全体、フォーカス3枚。SRV-24 の after と比べた）:

| 対象 | 結果 | 扱い |
|---|---|---|
| 計算済みスタイル（カスタムプロパティを除く、全要素） | 52組すべて一致 | 違いなし |
| live/ 明 390（画面・全体） | 1.491%・1.193%（x16〜374・y207〜834） | ノイズ（SRV-22・23 と同じ値・同じ範囲） |
| pro/ayumu.shikata.39/ 全体（明暗 1280） | 0.001%（x812〜815） | ノイズ（同じコードでも同じ所に出る） |
| ほか（フォーカス3枚を含む） | 0 | 違いなし |

印刷の撮り比べ（幅 794px、`emulateMedia print`、全体の画像と PDF）:

| ページ | 帯 | 隠し文字・スキップリンク | 辞書の案内文 | 要点 |
|---|---|---|---|---|
| index.html | 0 | 0 / 221 | — | 1ページ目の上端から「ryoei.pro」の見出し |
| pro/index.html | 0 | 0 / 3 | — | 上端から本文 |
| pro/ayumu.shikata.39/index.html | 0 | 0 / 3 | — | 上端から本文 |
| title/houou/42.html | 0 | 0 / 10 | — | 上端から本文 |
| about/index.html | 0 | 0 / 7 | — | 上端から本文 |
| rh_results.html | 0 | 0 / 4 | — | 上の余白 0 |
| rh_results_detail.html | 0 | 0 / 304 | — | PDF の2ページ目は見出し行から。行の欠け・重なりなし（レビューで 321 行がそろうことも確かめた） |
| resource_dictionary.html | 0 | 0 / 3 | 0 / 3 | 上端から「辞書」の見出しと3つのボタン |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed83a89b）: https://github.com/retroeater/mj-logs/tree/main/guide/ed83a89b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2abef613.md

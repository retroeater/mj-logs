# CHAT-1222-SRV-89

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-bootstrap
- 着手時HEAD: 201a56acc8

## 指示

【Claude作成】Claude Code 向け指示：Bootstrap への依存を完全に無くすための調べ（Bootstrap Icons を含む残りの全件と、書き直し・描き替えの案。コードは変えない）
Chat-Ref: CHAT-1222-SRV-89
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1222-srv-bootstrap を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Bootstrap から移した規則・変数・表示を無くす作業（#734）の前に、残りの全件と、1件ごとの扱いの案、指示の分け方を出す。この指示では何も直さない。CHAT-1222-SRV-87 は送る前に差し替えたため欠番。
決定（2026-12-22、平野さん）

* 確認用の画像の片付け（CHAT-1222-SRV-86 の「判断が必要なこと」の K5 への答え）: 今の文書のまま、続きの指示（マージ・取り下げ）で毎回消す。週次の片付けのスクリプト（cleanup_logs.py）は変えない。docs/decisions/operations.md「2026-12-22（CHAT-1222-SRV-86、#734）」の「遅くとも週次のログの片付けで消える形にする」を置き換える

記録済みの決定（この調べの前提。docs/decisions/site-review.md。重ねて書かない）:

* 「2026-12-22（CHAT-1222-SRV-86）」: Bootstrap への依存を完全に無くす作業を前倒しし、最初は調べの指示から始める
* 「2026-12-18（CHAT-1218-SRV-65。2026-12-11 の決定の記録）」: `--bs-*` を `--mj-*` に替え、Reboot から写した規則を自前の基本の規則に書き直し、クレジットの行と MIT の表示を消す
* 「2026-12-22（CHAT-1222-SRV-88）」: Bootstrap Icons の形とクレジットの行も残さない（X・YouTube は公式の素材、虫眼鏡・矢印は自前の形で見本を平野さんが決める、行は最後に消す）

前提（チャット側。平野さんの決定ではない）
チャット側が 2026-12-22 に mj の cloudflare で見たもの（`style.css` の行番号は 896e36c34c、アイコンの数は 201a56acd の時点）。食い違えば実物を正として報告に書く。

* 「TOP の古いナビの片付けの後」という条件は満たしている: `scripts/tests/test_navbar.py` の `test_style_has_no_old_nav_rules` が、`style.css` に `.navbar`・`nav-link`・`dropdown`・`#searchBoxes`・`--bs-navbar`・`data-bs-toggle` が無いことを確かめている（決定は docs/decisions/top.md の CHAT-1211-TOP-64・65）
* `style.css` の先頭（およそ 1〜274 行目）が Bootstrap v5.3.8 の表示（MIT）と写した規則: `:root` の変数7つ、Reboot、`.visually-hidden`・`.visually-hidden-focusable`
* `--bs-*` があるのは `style.css`・`style.min.css` と、テスト2本（`scripts/tests/test_navbar.py`・`scripts/tests/test_rh_results_detail.py`）。`style.css` では先頭のほか、リンクの色（298〜301 行目あたり）、`body.mj-nav-only-page` の暗い配色（521〜526 行目あたり）、`#rh_results_detail_table`（619 行目あたり）、404 などの暗い配色（5130〜5133 行目あたり）
* `body` の `text-align: var(--bs-body-text-align)` は、置く所が見つからない変数を読んでいる（要確認）
* `<!-- Bootstrap Navigation Bar -->` のコメントが `scripts/lib/page.py` のひな形2か所と `404.html` にあり、生成の HTML にも出ている。消すと全ページの再生成になる
* `scripts/generate_about_page.py` の `CREDITS` には、Bootstrap の行（「画面の基本の規則（一部）」）と Bootstrap Icons の行（「アイコンの一部」）がある
* Bootstrap Icons の形と見られるもの（数は、形の `d` の先頭の文字列で生成の HTML を数えた値）:
   * X: `scripts/lib/sns_icons.py`。882 ページ（pro/ 858・quiz/ 22・r/ 1・`rh_results_detail.html` 1）
   * YouTube: 同じファイル。85 ページ（pro/）。コメントは「旧 img/youtube.svg の形」で、Bootstrap Icons かは要確認
   * 「一覧に戻る」の矢印: `scripts/lib/wayhome.py` の `BACK_ICON_SVG`。161 ページ（exam/・mtsuku/・study/・wayhome/）
   * 虫眼鏡（`M11.742 10.344a6.5…`）: `generate_houou_pages.py`・`generate_log_pages.py`・`generate_saikyo_pages.py`・`lib/wayhome.py`・`style.css`（背景の data URI、明暗の2か所）。HTML は 16 ページ。出どころのコメントが無く、Bootstrap Icons かは要確認
* 自前の線のアイコンの部品は既にある（`scripts/lib/icons.py` の `line_icon`。24×24・線の太さ 2・`currentColor`）。虫眼鏡と矢印はここに足す形が候補
* 各社の決まりでチャット側が読めたもの（要約）: YouTube の API 向けの表示の決まり（https://developers.google.com/youtube/branding ）は、ロゴの要素を変えることを禁じ、最小の大きさを守るよう求めている。YouTube の素材のページは https://brand.youtube/ 、X の素材のページは https://about.x.com/en/who-we-are/brand-toolkit （どちらも、色・余白・大きさの中身はチャット側では読めていない）
* 未マージの work/1221-top・work/1221-eks が `style.css`・`style.min.css` を変えている（work/1221-top は `navbar.js` も）。直す指示を出す時機に関わる

手順

1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。残りの全件を、リポジトリ全体の検索（大文字・小文字を区別しない `bootstrap`・`reboot`、`--bs-`、`data-bs-`、`visually-hidden`）で洗い出し、「配信されるもの（CSS・JS・HTML・コメントとして HTML に出るもの）」「生成スクリプト・テスト」「ガイド文・docs/notes」に分けて全件の表にする（生成の HTML は、ひな形ごとにページ数だけでよい）。docs/logs・docs/decisions・handover-archive の過去の記録は除く。Bootstrap Icons の形を写した所は、上の前提の4つのほかに名前がコメントに無いものもあるかを見て（インラインの SVG・data URI・`img/`）、アイコンの名前・場所・出るページの種類と数・出どころを確かめた方法を書く。note の形の出どころも書く
2. `style.css` の先頭の規則を1件ずつ、次の列で表にする: セレクタと宣言／当たるページの種類（代表のページで確かめる）／後ろの規則がすべて上書きしているか／外したときブラウザの既定で見た目・動きが変わるか（代表のページを Chromium で、390px と 1280px・明暗。`button`・`input`・`[type=search]` など Safari で既定が違うものは、docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり WebKitGTK の 390px でも見る。無ければ入れて試し、入らなければ「WebKit は未確認」と書いて進む）／案（消す・自前の規則として書き直す・ほかの規則に合わせる）と理由。既に CHAT-1213-SRV-51〜CHAT-1216-SRV-64 で確かめた結果は使ってよい（どのログかを書く。ログが消えていれば mj の git の履歴から読む）。`--bs-*` の変数は、置き換え先の案（既にある `--mj-n-*` に寄せられるか、新しい `--mj-*` が要るか、値を直に書くか）を変数ごとに書く。明るい配色の本文の色 `#212529`・リンクの色 `#14459b` のように、寄せると見た目が変わるものは、変わるページの種類と前後の値を書く
3. アイコンの替え方の案を書く。X・YouTube は、公式の素材のページと決まりを開いて、使える色（今は字の色に合わせている）・最小の大きさ（今は 22px が多い）・余白・リンク先・配布の形式を、読んだ URL を添えて表にし、今の使い方で合わない所を挙げる（ダウンロードはしない。開けない・読めないものは「読めなかった」と書き、推測で埋めない。まとめて取るスクリプトは使わない）。虫眼鏡と矢印は、`line_icon` の形に合わせた自前の形の案を2つずつ、SVG の文字列でログに書く（写しでないこと、今の形との見た目の違い、使う所ごとの大きさ・色を添える。見本はチャット側が並べて平野さんに見せる）
4. 進め方の案を書く: 指示を何本に分けるか（全ページの再生成が要るものはまとめる）、本ごとの変わるファイル・確かめ方・止まる条件の見込み、`visually-hidden` のクラス名を残すか変えるか（変えるときに触る生成スクリプト・JS・テストの数）、work/1221-top・work/1221-eks と重なる `style.css` の節と、先に入れる順の案。平野さんが決めることは、選択肢・得失・おすすめを付けて「判断が必要なこと」に書く。最後に、上の「決定」の1件を docs/decisions/operations.md に記録する（置き換えられる行に注記を付ける。書き方は docs/decisions/README.md）

止まる条件

* #734 が閉じている、他セッションの着手中コメントがある（SRV の系列の、完了した指示のものは除く）
* 古いナビ向けの規則やコードが残っていて、TOP の片付け②が済んだと言えない（残りを列挙して報告する）
* docs/logs と docs/decisions のほかを変える必要が出た（コード・CSS・生成物・テスト・ワークフロー・ガイド文は変えない。確かめのための変更は手元だけで行い、コミットしない）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（表は全件を書き、「略」にしない）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-89.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし（欠番の CHAT-1222-SRV-87 も無い）。#734 は open、他セッションの着手中コメントなし（最後は SRV-88 の完了）。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている。work/1222-srv-bootstrap はリモートに無く、origin/cloudflare から切った
- 貼られた指示文は見出しが `##` の無い平の行（「目的」「決定」「前提」「手順」など）で、箇条は `* `。そのまま写した

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 201a56ac）: https://github.com/retroeater/mj-logs/tree/main/guide/201a56ac

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

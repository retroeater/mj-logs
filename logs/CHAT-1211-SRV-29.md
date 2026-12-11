# CHAT-1211-SRV-29

- 着手日時: 2026-12-11
- 対象issue: #734（段3④）、#271
- ブランチ: work/1211-srv
- 着手時HEAD: b1931a0ce2（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1211-SRV-28 の続き（段3④ `theme-color`。番組の濃色の系統は `#121212`、TOP-64 のマージの後にやり直し、プレビューで止まる） Chat-Ref: CHAT-1211-SRV-29 マージ: 判断待ちで止まる 作業ブランチ: クラウドセッションで実行する。work/1211-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1211-TOP-64 のマージの後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。CHAT-1211-TOP-64 の変更（`render_content()` の引数 `has_search_boxes` を消したもの）が origin/cloudflare に入っていなければ、何もせず止まる。

目的
CHAT-1211-SRV-28 が止まった2点に平野さんが答えたので、TOP-64 がマージされた後の形で、`<meta name="theme-color">` を系統ごとに入れる（#734 の段3④、#271）。作業ブランチのプレビューまで作って止まり、マージは平野さんがプレビューを見た後にする。
決定（2026-12-11、平野さん）

* 番組の濃色の系統（帰り道・プロテスト・Mつく・女流勉強会・放送対局の個別・最強戦の卓）の `theme-color` は `#121212` にする（案A。帯の色の元の `--mj-v-bg`）。既決の `#1e1e1e` にする案B、帯の地を `--mj-v-surface` に変える案C は採らない。docs/decisions/site-review.md 2026-12-10 の段3の節の「番組の系統 `#1e1e1e`」は、これで置き換わる
* TOP-64 と重なる件は、TOP-64 のマージを待ってからやり直す（案A）。先に進める案B は採らない
* 同じ日の決定（CHAT-1211-SRV-28 の「決定」）: `theme-color` は入れる。iOS 26 以降の Safari は使わないが、Android の Chrome などのために入れる。iPhone のプレビューは「何も崩れていないか」を見る確認にする
* 既決（docs/decisions/site-review.md 2026-12-10 の段3の節）: 新サイトは帯の地の色の 明 `#ffffff`／暗 `#1c1c1e`、r/ は `#15130f`

前提（チャット側。平野さんの決定ではない）

* 系統と値は CHAT-1211-SRV-28 の経過の測定のとおり。新サイト・帯だけ新しい形・live/ のトップ・最強戦のトップと年度・404 は明暗の2行。濃色の系統（`.mj-video-page` を持つ10本の生成スクリプト）は `#121212` の1行（media なし）。r/（generate_ryoei_pages）は `#15130f` の1行
* 入れる場所の案（実物に合わせて変えてよい）: `lib/page.py` の `HEAD_TEMPLATE` に足し、既定は新サイトの値にする。系統は `render_content()` の引数1つで選ぶ。ほかの系列の生成スクリプトに触るのは、その引数を渡す1行だけ。`404.html` には明暗の2行を直接書く
* 一致のテスト: 新サイトの値は `--mj-n-surface`（明と暗）、濃色の系統は `--mj-v-bg`、r/ は `assets/ryoei/world.css` の `--ryoei-bg` と比べる
* 古い記述の直し: docs/notes/site-findings.md の「見送った項目」の theme-color の行を、今の決定と iOS 26 の事情に書き直す。docs/notes/design.md の `theme-color` の行（「方針（未実装）…」）を、実装した値と出典に直す。iOS 26 の Safari の件は「確かめた範囲。Apple の公式の告知は無い」程度にとどめる（出どころ: WebKit Bugzilla 301756、Apple Developer Forums の thread 801239）
* PRP（`work/1204-prp-nenpyo`）と FCS（`work/1210-fcs`）は `style.css` を変えているが、この指示は `style.css` を変えない
* 全ページの再生成は CLAUDE.md「判断・作業の原則」のとおり

手順

1. work/1211-srv を用意する。docs/logs/CHAT-1211-SRV-28.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1211-SRV-29` を足す（`## 指示` の欄は変えない）。未マージの work/ ブランチのうち、`lib/page.py`・`404.html`・濃色の系統と r/ の生成スクリプトの同じ関数や行を変えているものを、改めて表にする。帯の地の色を SRV-28 と同じ方法で測り直し、前提の系統と値と食い違えば止まる。
2. 前提の案のとおりに入れ、一致のテストを足して `python3 -m unittest discover -s scripts/tests` を回す。全ページを再生成する。site-findings.md と design.md の記述を直す。
3. 確かめる: (a) 系統ごとの代表のページ（新サイト3・帯だけ新しい形1・live/ のトップ・最強戦のトップ・濃色の系統の各1・r/・404）で、meta の数・media・値を表にする (b) CHAT-1211-SRV-27 と同じ代表13ページ×明暗×390/1280 の画面と、印刷8ページを、直す前と撮り比べる (c) 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 値と変数のずれ・系統の振り分けの漏れ・受け持ちの外の変更・古い記述の直しの正確さ）。要修正が出たら、直さずに止まる。作業ブランチを push する。`## 報告` の「判断が必要なこと」に、平野さんに見てほしいプレビューのページ（新サイト・番組の濃色・404 を、明暗の両方で）を書いて止まる。マージはしない。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。TOP-64 の変更が origin/cloudflare に入っていない
* 帯の地の色の測り直しが、前提の系統と値と食い違う
* 未マージの work/ ブランチが、この指示で変える同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら、重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* ほかの系列の生成スクリプトを、系統の引数を渡す1行のほかに変える必要が出た（変えずに止まる）
* `style.css` を変える必要が出た（変えずに止まる）
* 撮り比べで、ノイズ（live/ 明390 の 1.491% など、SRV-27 のログの既知のもの）以外の違いが出た。レビューで要修正が出た
* 再生成で、Sheets API の 429 などによりページが欠けた

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（手順3 (a) の表、撮り比べの結果、プレビューで見てほしいページを含める）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-29.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b1931a0c）: https://github.com/retroeater/mj-logs/tree/main/guide/b1931a0c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/758a4759.md

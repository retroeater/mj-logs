# CHAT-1211-SRV-28

- 着手日時: 2026-12-11
- 対象issue: #734（段3④）、#271
- ブランチ: work/1211-srv
- 着手時HEAD: 19392a3c28（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：全体の直しの段3④ `theme-color` を系統ごとに入れ、プレビューで止まる Chat-Ref: CHAT-1211-SRV-28 マージ: 判断待ちで止まる 作業ブランチ: クラウドセッションで実行する。work/1211-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

目的
全体の直し（#734）の段3の最後として、`<meta name="theme-color">` を、ページの一番上の帯の地の色に合わせて系統ごとに入れる（#271）。作業ブランチのプレビューまで作って止まり、マージは平野さんがプレビューを見た後にする。
決定（2026-12-11、平野さん）

* `theme-color` は入れる（案A）。iOS 26 以降の Safari は `theme-color` を使わず、ページの背景の色から帯の色を決めることが分かった。それでも入れる。効くのは主に Android の Chrome など。見送る案B は採らない
* iPhone のプレビューは、色が合うかではなく「何も崩れていないか」を見る確認にする（D9 の「iPhone でプレビューを見てからマージ」は、この中身で続ける）
* 既決（docs/decisions/site-review.md 2026-12-10 の段3の節）: 色は帯の地の色に合わせる。新サイト 明 `#ffffff`／暗 `#1c1c1e`、番組の系統 `#1e1e1e`、r/ `#15130f`

前提（チャット側。平野さんの決定ではない）

* iOS 26 の Safari が `theme-color` を使わないことの出どころは、WebKit Bugzilla 301756 と Apple Developer Forums の thread 801239（チャット側の web 検索。Apple の公式の告知は見つけていない）。docs に書くときは「iOS 26 以降の Safari は使わない（確かめた範囲。Apple の公式の告知は無い）」の程度にとどめる
* 入れる場所の案（CHAT-1210-SRV-21 の報告の (f)。実物に合わせて変えてよい）:
   * `lib/page.py` の `HEAD_TEMPLATE` に、明暗の2行（`media="(prefers-color-scheme: light)"` と `dark`）を足す。既定は新サイトの値
   * 濃色固定の系統（帰り道・プロテスト・Mつく・女流勉強会・放送対局の個別・最強戦の卓）と r/ は、media の無い1行にする
   * 系統の値は、できるだけ `lib/page.py` の側で決める（引数1つで系統を選ぶ）。ほかの系列の生成スクリプトに触るのは、その引数を渡す1行だけにする
   * `404.html` は手書きなので、明暗の2行を直接書く
   * 値は `style.css` の変数（`--mj-n-surface` とその暗の値、`--mj-v-surface`、`assets/ryoei/world.css` の `--ryoei-bg`）と二重に持つことになるので、一致を確かめるテストを足す
* 古い記述: docs/notes/site-findings.md の「見送った項目」に「theme-color は … ページ別の出し分けは手間に見合わない」とある（D9 と食い違う）。今の決定と iOS 26 の事情に書き直す。docs/notes/design.md の `theme-color` の行（「方針（未実装）… 色は見本を並べてから決める」）は、実装済みの値と出典に直す
* 段3の古い記述3つ（CHAT-1210-SRV-21 の表）は SRV-26・27 で直した見込み。帰り道の生成スクリプト2本のコメントが、退役した docs/new-site-design.md を今も指していないかを grep で確かめ、残っていればこの指示で直す（要確認）
* 未マージの work/ ブランチとの重なり: PRP（`work/1204-prp-nenpyo`）と FCS（`work/1210-fcs`）は `style.css` を変えているが、この指示は `style.css` を変えない見込み。`lib/page.py`・`404.html`・濃色の系統の生成スクリプトとの重なりは要確認（手順1）
* 全ページの再生成は CLAUDE.md「判断・作業の原則」のとおり（`<head>` に meta が足されるので、全ページが変わる見込み）

手順

1. work/1211-srv を用意する。未マージの work/ ブランチのうち、`lib/page.py`・`404.html`・濃色の系統の生成スクリプトの同じ関数や行を変えているものを調べ、表にしてログに書く。前提の「入れる場所の案」が今の実物と食い違えば（帯の色の変数・値が違う、など）止まる。帰り道の生成スクリプトのコメントの古い参照を grep で確かめる。
2. 前提の案のとおりに入れる。一致のテストを足し、`python3 -m unittest discover -s scripts/tests` を回す。全ページを再生成する。docs/notes/design.md の行と docs/notes/site-findings.md の記述を直す（前提の「古い記述」）。残っていれば帰り道のスクリプトのコメントも直す。
3. 確かめる: (a) 系統ごとの代表のページ（新サイト3・帯だけ新しい形1・濃色の系統の各1・r/・404）で、`theme-color` の meta の数・media・値を表にする (b) CHAT-1211-SRV-27 と同じ代表13ページ×明暗×390/1280 の画面と印刷8ページを、直す前と撮り比べる（meta だけなので、ノイズ以外の違いは出ない見込み）(c) 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 値と変数のずれ・系統の振り分けの漏れ・受け持ちの外の変更・古い記述の直しの正確さ）。要修正が出たら、直さずに止まる。作業ブランチを push し、`## 報告` の「判断が必要なこと」に、平野さんに見てほしいプレビューのページ（新サイト・番組の濃色・404 を明暗で）を書いて、判断待ちで止まる。マージはしない。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない
* 前提の「入れる場所の案」が今の実物と食い違う（帯の色の変数・値、系統の分かれ方）
* 未マージの work/ ブランチが `lib/page.py`・`404.html`・生成スクリプトの、この指示で変える同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら、重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* ほかの系列の生成スクリプトを、系統の引数を渡す1行と古いコメントの直しのほかに変える必要が出た（変えずに止まる）
* `style.css` を変える必要が出た（PRP・FCS の未マージのブランチと衝突するため、変えずに止まる）
* 撮り比べで、ノイズ以外の違いが出た。レビューで要修正が出た
* 再生成で、Sheets API の 429 などによりページが欠けた

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（手順3 (a) の表、撮り比べの結果、プレビューで見てほしいページを含める）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-28.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 19392a3c）: https://github.com/retroeater/mj-logs/tree/main/guide/19392a3c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5188da3f.md

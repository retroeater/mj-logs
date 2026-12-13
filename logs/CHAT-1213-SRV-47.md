# CHAT-1213-SRV-47

- 着手日時: 2026-12-13
- 対象issue: #734・#528（#271 は閉じているので読むだけ）
- ブランチ: work/1213-srv
- 着手時HEAD: 928bd9f0d4（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：見送ったレビューの提案6件（theme-color のテスト・記述の3件、コントラストの記述と race/ の灰色の字の3件〈#528〉）を直す Chat-Ref: CHAT-1213-SRV-47 マージ: 判断待ちで止まる 作業ブランチ: クラウドセッションで実行する。work/1213-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 貼る時機: CHAT-1213-SRV-45 のマージの後（cloudflare に 335a729d3d が入っていること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
前のレビューで見送って issue に移した提案6件を直す。theme-color が帯の実際の色とずれたらテストで止まるようにし、文書の記述を実物に合わせる。race/ の灰色の字は、背景との比を測り、足りなければ直す。
決定（2026-12-13、平野さん）

* 記録とコメントの先: SRV-29 の提案3件は親の #734 に書く（#271 は theme-color を入れて閉じたので、開き直さない。#271 のコメントは読むだけ）。#528 の3件は #528 に書く
* マージ: プレビューで止める。報告（race/ の2色を測った表、色を変えたかどうか）を見てから、マージの指示を別に出す
* CHAT-1211-SRV-29 のレビューの提案3件（閉じた #271 にコメントで移したもの。経緯の参照）: 案A。3件とも直す
   * 提案1: 番組の濃色の系統の帯の色（`style.css` の `body:has(.mj-video-page) nav.mj-nav-band` の `rgba(18, 18, 18, .85)` の直書き）と、新サイトの帯（`.mj-nav-new` の `var(--mj-n-surface)`）を、テストが確かめるようにする。`THEME_COLORS` の注記と docs/notes/design.md の言い回しを実物に合わせる（レビューの言い方では「同じ値の rgba の直書きを、地 `--mj-v-bg` の上に重ねたもの」）
   * 提案2: テストの r/ の見分けがパスの決め打ちなので、r/ のページが増えても誤検出にならない見分け方にする
   * 提案3: docs の site-findings.md で、入れた theme-color の記述が「見送った項目」の Manifest の項目の中にあるので、正しい場所へ移す
* CHAT-1210-SRV-18 の自己レビューの提案3件（#528 のコメント issuecomment-7570485306）: 案A。3件とも直す。race/ の2色は測ってから決め、足りないときだけ色を変える
   * 提案1: design.md「コントラストの基準」の表の 4.5:1 の段の「ラベル」に「（面の上でも）」の一言を足す
   * 提案2: race/ の `--mj-race-muted`（`#5a6170`）と `#6a7180` が、置かれた背景（明・暗とも）で表の当たる段の比を満たすかを測る。満たさないものだけ色を変える
   * 提案3: 表の前の文の出典が 2026-12-09 だけなので、その後の測定（CHAT-1210-SRV-18 ほか、実物で確かめたもの）も出典に加える

前提（チャット側。平野さんの決定ではない）

* design.md の帯の色の言い回しは、SRV-29 のとき平野さんの決定の文面（案A）に合わせたもの。今回の決定で、実物に合わせて書き換えてよい
* 提案1 の直し方（テストが rgba の直書きを読んで `THEME_COLORS` と比べるか、直書きを変数に寄せるか）は、見た目を変えない方を選んでよい。選んだ理由をログに書く
* 提案2 の見分け方は、meta を入れる処理が r/ をどう見分けているかに合わせる（実物で確かめる。要確認）
* `#6a7180` がどこで使われているかは確かめていない（要確認）。race/ の外でも使われていれば、race/ の分だけを測って報告し、ほかの場所は直さずに #528 にコメントする
* 再生成は、生成物が変わるとき（race/ の色を変えたときなど）だけ、当たる系統を対象ページを指定して行う

手順

1. 作業ブランチを用意し、閉じた #271 のコメント（SRV-29 の提案。読むだけで、書き込まない）と #528 の issuecomment-7570485306 を読み、上の決定の対象が実物にあることを確かめる。未マージの work/ ブランチのうち、style.css の帯の規則・theme-color のテスト・design.md の表・site-findings.md・race/ の色を変えているものを確かめる。
2. SRV-29 の3件を直す。テストは、帯の色を変えたときに落ちることを確かめる（直す前のコードで落ちる・変えてみて落ちる、のどちらかで）。#528 の提案1・3 を直す。race/ の2色を測り、ページ・明暗・背景・比・当たる段を表で書く。足りない色があれば直す。`python3 -m unittest discover -s scripts/tests` と当たる JS のテストを回す。docs/decisions の分野のファイルに、この指示の決定を `## 2026-12-13（CHAT-1213-SRV-47）` の節で書く。
3. 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか・テストが本当に止めるか・見た目を変えていないか〈色を変えたときは変えた色だけか〉・受け持ちの外の変更）。要修正が出たら、直さずに止まる。作業ブランチを push し、#734・#528 に判断待ちのコメントを書く。race/ の色を変えたときは、変える前と後の race/ の画面（明暗×390/1280）と、平野さんに見てほしいページをログに付ける。`## 報告` の「判断が必要なこと」にマージの可否（直したものの一覧・race/ の色を変えたかどうか）を書いて止まる。マージはしない。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に 335a729d3d が入っていない。#734・#528 のどちらかが閉じている
* 決定の対象（帯の規則・テスト・記述・色）が実物に無い、または #271・#528 のコメントと食い違う
* 提案1・2 の直しで、帯の色・theme-color の値（見た目）を変える必要が出た
* 未マージの work/ ブランチが、この指示で変える同じ規則・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* レビューで要修正が出た
* 再生成で、Sheets API の 429 などによりページが欠けた
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（race/ の2色を測った表を全件で含める）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-47.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3683778d）: https://github.com/retroeater/mj-logs/tree/main/guide/3683778d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

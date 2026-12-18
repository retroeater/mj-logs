# CHAT-1219-SRV-69

- 着手日時: 2026-12-19
- 対象issue: #734・#754
- ブランチ: work/1219-srv-docs（origin/cloudflare から作った）
- 着手時HEAD: e1d02c2976（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：SRV-67・68 の判断への回答を記録し、#754 の記録の誤りと P4 のレビューの観点を直し、残る3件を調べる
Chat-Ref: CHAT-1219-SRV-69
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1219-SRV-70・71 と別のセッションに貼ってよい。作業ブランチは別）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-srv-docs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1219-SRV-67・68 の「判断が必要なこと」への平野さんの回答と、CHAT-1219-SNU-17 の調べで分かった #754 の前提の誤りを記録に入れる。P4 の基準をレビューの観点に足す（ガイド文の規則を足すので、差分を平野さんが見てからマージする）。あわせて、残る3件（log/ の描き直しの時間・scrollbar-gutter の要否・「地の色」の件）を調べて報告する。ページ・コードは変えない。
決定（2026-12-19、平野さん）

* #754（最強戦の卓の写真）: D。CHAT-1219-SNU-17 の案1（srcset に原寸の URL を 3x で足す。コードだけ）と案2（パソコンで足りない 26 件を、平野さんが X の今のアイコンを確かめて SNS ブック【4】に入れる）の両方を行う。作業は最強戦の系列（SNU）に伝言で頼む（チャット側が渡す）。2026-12-19 の同じ件の決定（CHAT-1219-SRV-67 で記録した案A〈SKD に調べてもらう〉）は、調べが済んだのでこの決定で置き換える
* `img/125_arr_hoso.png` をやめる直し方: SRV-67 の判断1 の案A（透明の 1×1 の GIF〈data URI〉にして枠の灰色の地を見せる）。CHAT-1219-SRV-70 で行う
* `img/avatar.svg` を代える直し方: SRV-67 の判断2 の案A（名前の頭の1字の丸 `.is-initial` にそろえる）。CHAT-1219-SRV-70 で行う
* `img/twitter.svg` を X のアイコンに代える直し方: SRV-67 の判断3 の案A（`scripts/lib/sns_icons.py` の X を使う）。CHAT-1219-SRV-70 で行う。出どころの記録は「フリー素材」から「Bootstrap Icons（MIT）」に直す
* `favicon.ico`・`apple-touch-icon.png` の見直し: SRV-67 の判断4 の A と B の両方（ICO には紺の丸の外周に明るい細い縁を足す。SVG のアイコンを足し、暗い配色では地と字の色を入れ替える）。字のフォントは今と同じ「Alfa Slab One」（Regular 400。平野さんが favicon の生成サイトで、文字 R・字の色 #FFFFFF・地の色 #001E62・地の形 Circle で作ったもの）。CHAT-1219-SRV-71 で行う
* 各話のページの代わりの絵の取りこぼし（SRV-67 の判断5）: A。9・10 の直しと一緒に CHAT-1219-SRV-70 で直す
* P4 の基準（入力欄に1字打つたびの描き直しは、CPU を6倍遅くした 390px の画面で 200ms 以下）を docs/notes/self-review.md の観点に1行足す（SRV-67 の判断6 は A。ガイド文の規則を足すので、差分を見てからマージ）
* log/ の描く量を P4 の数で見直す（SRV-67 の判断7 は A。まず測る）
* style.css 7行目の `/*!` のコメント（SRV-68 の判断1）: A。次に style.css の宣言を変える指示で一緒に直す
* scrollbar-gutter（SRV-68 の判断2）: A。今も要るかを見た目で確かめ、要らなければ消す（消すのは別の指示）
* 「地の色」→「面の色」（SRV-68 の判断3）: B。閉じずに、今の実物でもう一度調べる

前提（チャット側。平野さんの決定ではない）

* CHAT-1219-SNU-17 の調べ（mj-logs の `logs/CHAT-1219-SNU-17.md`、#754 の issuecomment-7845483405）: CHAT-1211-SRV-31 の「元が 110×110、0.22〜0.41」は、srcset の 2x で選ばれた画像の `naturalWidth` を読んだための測り違い。実寸は 400×400 が大半で、割合は 0.45〜0.81（幅 390・倍率3）、0.63〜1.15（幅 1280・倍率2）。パソコンで足りないのは X の写真 349 件中 26 件
* 直す記録: #754 の本文の表の「1. 最強戦の卓」の 110×110・0.22〜0.41、docs/decisions/site-review.md の 2026-12-11（CHAT-1211-SRV-34）の記録の「最強戦の卓の写真〈元 110px〉」、CHAT-1219-SRV-67 で記録した決定1 の同じ数。置き換えの形（→ 置き換え: の注記）は docs/decisions の書き方に従う
* 同じ測り方をした CHAT-1211-SRV-31 のほかの写真（srcset のある順位表・pro/ の一覧など）の割合も、半分に出ている見込み（SNU の Code の見込みで、測り直していない）。段4で写真の srcset を直す前に、実寸で測り直すことを #734 にコメントで残す（測り直しはこの指示ではしない）
* 「地の色」の件の調べ: CHAT-1213-SRV-55 の提案（3644 は「大きさ（使う場所ごと）と地の色は後ろの節」、既存のコメントの語は「面の色」）が、CHAT-1219-SRV-68 で「今の実物と合わない」とされた。今の style.css で、該当のコメントが何を指しているか・どの語が正しいかを調べ、直す案を出す（直すのは style.css のコメントで、配信物は変わらない見込み）
* scrollbar-gutter の調べ: `html:has(.mj-video-list, .mj-live) { scrollbar-gutter: stable }` を外した場合と外さない場合で、動画の一覧と live/ の画面（390px・1280px、明暗）を撮り比べ、横のずれ（スクロールバーが出入りするときの幅の変化）が出るかを書く
* log/ の測定: P4 の条件（CPU を6倍遅く、390px）で、log/ の検索欄に1字打ったときの描き直しの時間を、交互に測った中央値で書く（CHAT-1212-SRV-37 の判断3 の持ち越し）。200ms を超えるなら、描く量を減らす案を推奨つきで出す
* self-review.md の追記は、追記先の今の内容を読み、既存の観点に統合する。容量の上限・純増の検知があれば測って報告する

手順

1. #734・#754 に着手のコメントを書く（本文・状態・ラベルは変えない。ただし #754 の本文の表の数の直しはこの指示で行ってよい）。CHAT-1219-SRV-67・68 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1219-SRV-69` を足す。上の「決定」と、#754 の記録の直しを docs/decisions に入れる。#754 の本文の表を直し、#734 に srcset の測り直しのコメントを書く
2. docs/notes/self-review.md に P4 の1行を足す（追記先の今の内容を読んでから）
3. 上の「前提」の3件（「地の色」・scrollbar-gutter・log/ の測定）を調べ、結果と直し方の案（推奨つき）を「判断が必要なこと」に書く。self-review.md の差分の全文をログに引用して、判断待ちで止まる（記録・調べのログも入れずに、全部を止める）

止まる条件

* #734・#754 が閉じている、同じ論点の open issue・他セッションの着手中コメントがある
* 決定の記録の追記先に、矛盾する決定があり、どちらが正か判断が要る（同じ趣旨の記述があるだけなら置き換え・拡張してよい。処理を報告に書く）
* 調べで、ページ・コード・CSS の宣言を変える必要が出た（変えずに報告する）
* 未マージの work/ ブランチが docs/notes/self-review.md の同じ節を変えている

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SRV-69.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1adc08ee）: https://github.com/retroeater/mj-logs/tree/main/guide/1adc08ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eb30465d.md

# CHAT-1208-AIC-89

- 着手日時: 2026-12-08
- 対象issue: #692（コメントのみ）
- ブランチ: work/1208-aic-404
- 着手時HEAD: 3b157cd17e

## 指示

【Claude作成】Claude Code 向け指示：404 のページの共通ナビを新しい形にし、design.md の書き出しを直す（プレビューで止まる） Chat-Ref: CHAT-1208-AIC-89 マージ: 判断待ちで止まる（チャット側がプレビューの明・暗を見てから、マージの可否を平野さんに聞く） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic-404 を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-404 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic-404 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。 （CHAT-1208-AIC-88 の判断待ちへの回答の続き。手順の最初に、CHAT-1208-AIC-88 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1208-AIC-89` を足す）

目的
CHAT-1208-AIC-88 の洗い出しで、共通ナビが古い形（濃色の帯）のまま残っていたページのうち、404.html を新しい形（細い帯・≡ のメニュー・AI 検索のアイコン）にする。あわせて docs/notes/design.md の書き出しを実物に合わせ、books/ は #692 のリニューアルでそろえることを #692 に残す。
決定（2026-12-08、平野さん）

* 404.html の共通ナビは新しい形にする（帯だけ新しい形〈#719 の形〉や今のままにはしない）
* books/（191件、開発凍結・noindex）は今は変えず、#692 のリニューアルで本文ごと新しい形にする
* docs/notes/design.md の書き出し「共通ナビ（`navbar.js`）は全ページで `navbar-dark bg-dark`」は、404 の指示（この指示）で実物に合わせて直す
* マージはプレビューを見てから決める（この指示は判断待ちで止まる）

前提（チャット側。平野さんの決定ではない）

* 新しい形にするページは `navbar.js` の `newNavCurrent` の連鎖が決める（パスと `<body>` の class。CHAT-1208-AIC-88 のログ `## 経過`「手順1」の表、`navbar.js` 72〜114行〈1ec67248d9 の時点〉）。404 を足す形（パス `/404.html` か `<body class="mj-404">` か）は、実際の 404 が任意の URL で返ることを踏まえて Code が選び、理由をログに書く（要確認: どのパスの 404 でも新しい形になること）
* 404 は今も `/pro/` などの新しい形のパスの下の URL では新しい形の帯になり、`style.css` に 404 用の色の規則がある（docs/notes/design.md の部品の表「共通ナビの 404 とドロップダウンの配色」、2026-10-31）。新しい形に統一した後に要らなくなる規則があれば、消すかを判断が必要なことに書く（この指示では消さない）
* `newNavCurrent` の値（≡ のメニューで太字にする項目）は、どの項目にも当たらない値にする（top/ と同じ扱い。docs/notes/top-page.md の表「ナビ」）。印を付けたい項目があると判断したら、付けずに判断が必要なことに書く
* 本文が `.mj-race` の列でないので、帯の中身は左 16px・右 4px のままになる見込み（design.md「共通ナビ（新しい形）」の PC 幅の項）。要確認
* 未マージの `work/1205-top`（CHAT-1206-TOP-38、判断待ち）が `navbar.js` の `/top/` の分岐を変えている（CHAT-1208-AIC-88 のログ）。同じ行に触れない形で足す
* `navbar.js` は pro/ のページも読む。pro/ の告知の期間は X への投稿（2026-12-08 18時の予定）まで続くので、この指示ではマージしない（マージは後の指示で、期間の後に行う）
* books/ の凍結と #692 は docs/notes/books-freeze.md・docs/decisions/cloudflare.md と pros.md（要確認）

手順

1. CHAT-1208-AIC-88 のログの状態に `/ 続き: CHAT-1208-AIC-89` を足す。`navbar.js` に 404 のページを新しい形にする分岐を足し、`scripts/tests/` か `scripts/tests/js/` にある `navbar.js` の分岐の検査（無ければ作らずにログに書く）に 404 の場合を足す。`python3 -m unittest discover -s scripts/tests` と `node --test` の該当の検査を通す
2. docs/notes/design.md の「1」の書き出し（34行付近）を実物に合わせて直す（新しい形が基本で、古い形が残るのは books/ だけ〈#692 で作り直す〉、トップ `/` は自前のナビ、の形。文面は Code が決める）。同じ文書の「共通ナビ（新しい形）」の行の対象の一覧にも 404 を足す。#692 に「共通ナビも新しい形にする（books/ は 191件が古い形のまま。CHAT-1208-AIC-88 の洗い出し）」の1行をコメントする（本文・状態・ラベルは変えない）
3. 作業ブランチの別名 URL（docs/notes/cloudflare.md「work/ ブランチのプレビュー」）で、`/404.html` と、無いパス（例: `/no-such-page-aic89`）と、新しい形の下の無いパス（例: `/pro/no-such-page-aic89`）を、360px 相当と PC 幅、明るい配色と暗い配色で開き、帯・≡ のメニュー・AI 検索の欄が開くこと、本文の色との合わせ（帯の地・下の線・字のコントラスト比〈WCAG 2.x の相対輝度で計算〉）を表でログに書く。画面写真は撮ってよいが、ログ・issue に別名 URL を書かない

止まる条件

* 前提の事実が実物と食い違い、どちらが正かで変える範囲が変わる
* 差分が `navbar.js`・`style.css`（404 の帯に要る分だけ）・docs/notes/design.md・`navbar.js` の検査・docs/logs・docs/decisions の外に出る
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が `navbar.js` の同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* テストが通らない（今回の変更で落ちたテストは直してよい。無関係な失敗は原因をログに書いて進める）
* プレビューまで作ったら、マージせずに止まる（冒頭の「マージ:」の行のとおり）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（この指示ではマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-89.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3b157cd1）: https://github.com/retroeater/mj-logs/tree/main/guide/3b157cd1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3b157cd1.md

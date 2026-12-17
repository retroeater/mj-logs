# CHAT-1218-QIZ-06

- 着手日時: 2026-12-18
- 対象issue: #279
- ブランチ: work/1218-qiz-fix
- 着手時HEAD: f34c4edf08

## 指示

【Claude作成】Claude Code 向け指示：今日の一問の名前の欄がキーボードに隠れる不具合と、X のカード画像が出ない件を直す（#279、未公開のまま）
Chat-Ref: CHAT-1218-QIZ-06
マージ: 承認済み（チャットで。2026-12-18、下の「止まる条件」に当たらなければマージしてよい。変わるのは未公開のページ〈noindex・メニュー未掲載〉の /quiz/ の中だけ）。範囲は quiz/ の生成物・生成スクリプト・assets/quiz.js・assets/quiz.css・テスト（scripts/tests/）・docs（docs/decisions・docs/notes）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-qiz-fix の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-qiz-fix を使う（QIZ-05 の work/1218-qiz はマージ済みのため、新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1218-QIZ-05 でマージした /quiz/ を、平野さんが iPhone の Chrome で確かめた（2026-12-18 02:23〜02:24 JST の画面写真）。次の2つを直す。
1. 選手の名前を入れ始めるとキーボードがせり上がり、名前の欄（と候補）が見えなくなる（平野さんの指摘）
2. 共有の「X に投稿」で開いた X の投稿画面で、https://ryoei.pro/quiz/2026-12-18/ のカードの枠は出るが画像が空のまま（チャット側が画面写真から見つけた）

### 決定（2026-12-18、平野さん）
21. 上の2つを直す。2 は原因を調べ、/quiz/ の中で直せるものは直す

### 前提（チャット側。平野さんの決定ではない）
- 1 の直し方の案: 欄にフォーカスが入ったら欄が画面の上のほうに来るまでスクロールし、候補の一覧はキーボードを除いた見える高さ（`visualViewport`）に収める。キーボードで隠れても候補を選べる・変換中の Enter で答えにならないことを壊さない。形は実物に合わせて決めてよい
- 2 の原因の候補（要確認）: X が画像を取りに来る途中だった、未公開のため X のクローラ（Twitterbot）が `robots.txt`・WAF・noindex の扱いで入れない、`og:image`・`twitter:card`・`twitter:image` の書き方（絶対 URL・大きさ・`summary_large_image` の有無）、画像の配信のヘッダ。公開済みのほかのページ（例: pro/ の個別ページ）のカードと、どこが違うかを比べる
- QIZ-05 の報告の仮置き（文言・見た目・60日・OGP の形など）は変えない

## 手順
1. CHAT-1218-QIZ-05 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1218-QIZ-06` を足す。`git branch -r --no-merged origin/cloudflare` で重なりを見直す（work/1215-anl が quiz/ の head に hit.js の行を足す差分を持つ、QIZ-05 の報告）
2. 1 を直す: iPhone の幅（390×844 など）で、キーボードが出たときの見える高さを再現した画面（`visualViewport` の高さを縮めた状態）を作り、欄にフォーカスした・1文字打った・候補が出た の3つで、欄と候補の先頭が見えることを画面写真で確かめる。PC の幅（1920×1080 を含む）で見え方が変わらないことも確かめる。直しを外すと落ちる検査（JS の単体の検査か Playwright）を足す
3. 2 を調べる: /quiz/ の日ごとのページと公開済みのページの head（og・twitter の要素）、画像の URL の応答（状態・Content-Type・大きさ）、`robots.txt` と `_headers` の該当行を比べ、原因の見立てを表でログに書く。原因が /quiz/ の中（head の書き方・画像の形）にあれば直す。/quiz/ の外（`robots.txt`・WAF・`_headers`・noindex の扱いそのもの）にあれば直さずに止まる条件のとおりにする
4. 記録とマージ: docs/notes の /quiz/ の仕様に直した点を書き、決定21 を docs/decisions/quiz.md に足す。#279 に直した点をコメントする。self-review（docs/notes/self-review.md）の後、止まる条件に当たらなければマージし、本番の未公開の URL を確かめる

## 止まる条件
- テストのどれかが落ちる
- quiz/ 以外の生成物に差分が出る（変更前の origin/cloudflare と比べて、シートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
- 2 の原因が /quiz/ の外にあり、直すには `robots.txt`・WAF・`_headers`・既存のページ・共通の部品・ワークフローを変える必要がある（原因の見立てと直し方の案を報告して止まる。1 の直しはマージしてよい）
- self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、2 の原因の見立てと（直したなら）直した点、平野さんにもう一度見てもらう本番の未公開の URL と、スマホでの「正しいときに見える形」（欄にフォーカスしたとき・打ったとき・候補を選ぶとき）を書く。X のカードを平野さんが確かめる手順（投稿せずに投稿画面で見る、または X のカードの確かめ方）も書く
- マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-QIZ-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f34c4edf）: https://github.com/retroeater/mj-logs/tree/main/guide/f34c4edf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f34c4edf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f34c4edf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f34c4edf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f34c4edf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f34c4edf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f34c4edf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/702e871a.md

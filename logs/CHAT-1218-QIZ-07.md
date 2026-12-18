# CHAT-1218-QIZ-07

- 着手日時: 2026-12-18
- 対象issue: #279
- ブランチ: work/1218-qiz-fix
- 着手時HEAD: ebefd7c576

## 指示

【Claude作成】Claude Code 向け指示：今日の一問の名前の欄をヒント①の上へ移し、QIZ-06 の直しとあわせてマージする（#279、未公開のまま）
Chat-Ref: CHAT-1218-QIZ-07
マージ: 承認済み（チャットで。2026-12-18、下の「止まる条件」に当たらなければマージしてよい。変わるのは未公開のページ〈noindex・メニュー未掲載〉の /quiz/ の中だけ）。範囲は quiz/ の生成物・生成スクリプト・assets/quiz.js・assets/quiz.css・テスト（scripts/tests/）・docs（docs/decisions・docs/notes）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-qiz-fix の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1218-qiz-fix を続けて使う（QIZ-06 の直しを含めてマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1218-QIZ-06（判断待ち）の続き。平野さんが iPhone でプレビューと X のカードを確かめた（2026-12-18 23:07 JST）。

* キーボードが出ると名前の欄が見える範囲の上へ移るが、そうするとヒント①が見えなくなる → 欄をヒント①の上に置く
* X のカードは `https://ryoei.pro/quiz/2026-12-18/?x=1218a` では今日の一問の画像が出た。クエリの無い `https://ryoei.pro/quiz/2026-12-18/`（答えた後の投稿の URL）では、サイト全体のカード（題「日本プロ麻雀連盟の選手と大会のデータ | ryoei.pro」、画像なし）が出た

決定（2026-12-18、平野さん）

22. 名前の欄は「今日の選手は誰？」のすぐ下（ヒント①の上）に置く。その下にヒント①〜⑤、外れの札。候補の一覧はヒントの上に重なってよい（選び終えると消える）
23. QIZ-06 の f885a71012（2回目のレビューの要修正の直し）をレビューし、要修正が無ければ決定22 とあわせてマージする

前提（チャット側。平野さんの決定ではない）

* X のカードの差は、X がクエリ無しの URL を前に取ったときの結果を覚えているためと見ている（QIZ-06 の見立てと同じ）。ただ、覚えている中身がサイト全体の題・説明なので、そのときサーバーが /quiz/2026-12-18/ に別のページ（トップ・404 の代わりの中身など）を返していた疑いがある。Twitterbot の UA と通常の UA で、クエリ無しとクエリ付きの /quiz/2026-12-18/ と、まだ X が取っていない先の日（例 /quiz/2026-12-25/）を取り、状態・最終 URL・`<title>`・og:title・og:image を表でログに書く。今の応答が4つとも今日の一問の中身なら、X の覚えの問題として直さない
* キーボードの直し（QIZ-06）の「欄を見える範囲の上へ送る」動きは、欄が上に来たことで不要になるなら外してよい（技術的負債を残さない）。キーボードが出たときに欄と候補の先頭が見えることは保つ
* QIZ-05 の仮置き（文言・見た目・60日・OGP の形など）は変えない

手順

1. CHAT-1218-QIZ-06 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1218-QIZ-07` を足す。origin/cloudflare を取り込み、`git branch -r --no-merged origin/cloudflare` で重なりを見直す
2. f885a71012 の差分を self-review（docs/notes/self-review.md）にかける
3. 決定22 のとおり欄を移す。iPhone の幅（390×844 など）で、キーボードが出た状態（`visualViewport` の高さを縮めた状態）を再現し、欄にフォーカスした・1文字打った・候補を選んだ の3つで、欄と候補の先頭とヒント①が（候補が出ていない間は）見えることを画面写真で確かめる。PC の幅（1920×1080 を含む）でも確かめる。直しを外すと落ちる検査を直す・足す
4. 上の前提の X のカードの確かめを行い、表をログに書く
5. 記録とマージ: 決定22・23 を docs/decisions/quiz.md に、配置を docs/notes の /quiz/ の仕様に書く。#279 にコメントする。全体の self-review の後、止まる条件に当たらなければマージし、本番の未公開の URL を確かめる

止まる条件

* テストのどれかが落ちる、作業ブランチでの check-assets.yml の手動実行が success にならない
* quiz/ 以外の生成物に差分が出る（変更前の origin/cloudflare と比べて、シートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
* X のカードの確かめで、Twitterbot か通常の UA に /quiz/ の日ごとのページ以外の中身（トップ・404 の代わりなど）が返る（原因の見立てと直し方の案を報告して止まる。決定22・23 の直しはマージしてよい）
* 直しに、既存のページ・共通の部品・ワークフロー・配信の設定（_headers・_redirects・robots.txt）を変える必要が出る
* self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、X のカードの確かめの表と見立て、平野さんにもう一度見てもらう本番の未公開の URL と、スマホでの「正しいときに見える形」（欄にフォーカスしたとき・打ったとき・候補を選ぶとき・当てた/5回外れたとき）を書く
* マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-QIZ-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b74fb7af）: https://github.com/retroeater/mj-logs/tree/main/guide/b74fb7af

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e299f975.md

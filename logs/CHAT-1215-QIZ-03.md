# CHAT-1215-QIZ-03

- 着手日時: 2026-12-15
- 対象issue: #279、#220
- ブランチ: work/1215-qiz-build
- 着手時HEAD: 3fe148732b

## 指示

【Claude作成】Claude Code 向け指示：「今日の一問」/quiz/ を未公開で作る（#279、QIZ-02 の続き）
Chat-Ref: CHAT-1215-QIZ-03
マージ: 承認済み（チャットで。2026-12-15、下の「止まる条件」に当たらなければマージしてよい。変わるのが未公開のページ〈noindex・メニュー未掲載〉なので、プレビューの確認の前の承認）。範囲は quiz/ の生成物・生成スクリプト・OGP 画像・新しいファイル（assets/quiz.js・assets/quiz.css）・テスト（scripts/tests/）・docs（docs/decisions・docs/notes・docs/handover.md・docs/new-page-checklist.md）と、下の決定12の「quiz の行を足すだけ」の変更
貼る時機: いつでも（CHAT-1215-TOP-99 は 2026-12-15 にマージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-qiz-build の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-qiz-build を使う（QIZ-01・02 の作業ブランチはログと決定だけでマージ済みのため、新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1215-QIZ-02（判断待ち）の続き。止まった2つの理由に答え、「今日の一問」/quiz/ を未公開（段1）で作ってマージする。同じ形の理由でもう止まらないよう、新しい最上位のページに要る追加をまとめて認めた。

### 決定（2026-12-15、平野さん）
- docs/decisions/quiz.md の決定1〜11 はそのまま
12. 新しい最上位のページに要る追加は、既存の about/・calendar/・start/ と同じ形で `quiz` の行や新しいファイルを足すだけなら、まとめて認める。少なくとも次を含む: `_redirects` の3行（`/quiz  /quiz/  301`・`/quiz/  /quiz/index.html  200`・`/quiz/:slug/  /quiz/:slug/index.html  200`）とコメント1行、それを確かめるテスト（test_about_page.py の test_redirects に当たるもの）／ページの JS・CSS を新しいファイル `assets/quiz.js`・`assets/quiz.css` で足す／OGP 画像は `quiz/ogp/<日付>-<ハッシュ8桁>.png` に置く（ワークフローを変えない）／決定8・9 の共通の一覧と check-assets.yml への追加。既存の行を変える・消す必要が出たときだけ止まる

### 前提（チャット側。平野さんの決定ではない）
- QIZ-02 の止まった理由2（work/1215-top との重なり）は、CHAT-1215-TOP-99 のマージで解消した（チャット側が 2026-12-15 に cloudflare の check-assets.yml に `start) return 0 ;;` があること、work/1215-top が cloudflare より先に進んでいないことを REST で見た）。quiz の行は `start` の行の後ろなど、既存の行を変えない位置に足す
- 通し番号の初日は、未公開で本番に入れた日（JST）を #1（チャット側の仮置き。公開の issue で平野さんに伺う）
- 日ごとのページは「初日〜再生成の日の先14日」を作り、過去は消さない（QIZ-02 の案と決定11）
- QIZ-01・02 の指示文の前提（localStorage の規約の置き換え、共有は外部スクリプトを足さない形、制限時間なし、og:title、仮置きは報告に並べる、期の数はシートで数え直す、1日1組の容量の測り方）は、そのまま使う

## 手順
1. CHAT-1215-QIZ-02 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1215-QIZ-03` を足す。#279・#220 の状態と docs/decisions/quiz.md の今の内容を読み、決定12 を quiz.md に足す。`git branch -r --no-merged origin/cloudflare` で重なりを見直す
2. 作る: docs/decisions/quiz.md の決定2〜12 のとおり、/quiz/ と日ごとのページ・出題の JSON・OGP 画像を作り、docs/new-page-checklist.md の段1（noindex・navbar・サイトマップ・llms.txt に載せない・既存のページからリンクしない・static-generation.md の「ページの一覧」に書く）を満たす。並びが日付から毎回同じに決まること・JST の0時の切り替え・端の日（月末・年末・うるう日）・通し番号・localStorage の印・月の日数・過去の日のページを消さないこと・共有の投稿文の形・_redirects の3行をテストに入れる。スマホの幅と PC の幅（1920×1080 を含む）で見え方を確かめ、画面写真の要点をログに書く。作業ブランチで check-assets.yml を手動実行し success を確かめる
3. 記録とマージ: #279 に作ったページの説明と、#220 への依存を外したことをコメントし、「状況: 保留」のラベルを外す。#220 に、#279 が依存しなくなったことをコメントする（#220 の状態・ラベルは変えない）。公開の issue を起票する（本文は docs/new-page-checklist.md の段2を写し、公開の条件「平野さんの実機での確かめ」・トップの入口〈決定4〉・通し番号の初日の扱い・「#279 を待つ」を書く）。#279 と check-assets.yml・_redirects のコメントに公開の issue の番号を書く。self-review（docs/notes/self-review.md）の後、止まる条件に当たらなければマージする

## 止まる条件
- #279・#220 の状態が前提と食い違う、同じ論点の open issue がある、他セッションの着手中コメントがある
- テストのどれかが落ちる、作業ブランチでの check-assets.yml の手動実行が success にならない
- quiz/ 以外の生成物に差分が出る（変更前の origin/cloudflare と比べて、決定とシートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
- 決定12 の「quiz の行・新しいファイルを足すだけ」に収まらない変更（既存の行を変える・消す、ワークフローの手順を変える）が要る
- 出題できる期が 100 を下回る
- 未公開の印（noindex・サイトマップ・llms.txt・navbar に載らない・既存のページからのリンクが無い）のどれかが欠ける
- 1日1組の大きさから見た1年分の見込みが 50MB を超える（作らずに測った数を報告する）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、仮置きした点の一覧と、平野さんに見てもらう本番の未公開の URL（/quiz/ と今日の日ごとのページ）と、操作ごとの「正しいときに見える形」（答える前・正解・不正解・答え済みで開き直したとき・共有の投稿文・月の日数）を書く
- マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映（Workers Builds の mj-ask を含む）を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-QIZ-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-15）

- 0: ログの「指示」欄の末尾は指示文の最後の行と一致した。雛形の行: 欠けなし。同じ Chat-Ref のコミット: 0件。CLAUDE.md は起動時から変わっていない
- 続きの指示の本数: QIZ-01 → 02 → 03 の3本目
- 作業ブランチ: origin/work/1215-qiz-build は無し → `git checkout -b work/1215-qiz-build origin/cloudflare`（3fe148732b。work/1215-top の先頭と同じで、TOP-99 はマージ済み）
- QIZ-02 のログの状態に「 / 続き: CHAT-1215-QIZ-03」を足した
- #279: open・「状況: 保留」「分野: UI/UX」、他セッションの着手中コメントなし。#220: open・「状況: 保留」。前提どおり。#279 に着手中のコメントを書いた
- 未マージの work/（1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1209-aic-fail・1215-aic・1215-anl・1215-prp・1215-rsc・1215-rsc-en・1215-srv）のうち、変える予定のファイルに触れるのは work/1215-prp（CHAT-1215-PRP-184）の docs/new-page-checklist.md だけ。
  変えているのは「localStorage の規約」の「保存する項目」の行（`mj:ics-prompted` を足す）で、QIZ-01 の前提の「クイズの自己最高点 #279 の行を置き換える」と同じ行。
  **この行はこの指示では変えない**（止まる条件「同じ行」を避けるため。置き換えの中身は docs/decisions/quiz.md の決定6 にあり、規約の文の直しは PRP-184 のマージの後に回す。報告の「判断が必要なこと」）
- docs/decisions/quiz.md に決定12 を足した

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d6d18f65）: https://github.com/retroeater/mj-logs/tree/main/guide/d6d18f65

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/526bfa6e.md

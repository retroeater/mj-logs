# CHAT-1215-QIZ-02

- 着手日時: 2026-12-15
- 対象issue: #279、#220
- ブランチ: work/1215-qiz-impl
- 着手時HEAD: fc2abab682

## 指示

【Claude作成】Claude Code 向け指示：「今日の一問」/quiz/ を未公開で作る（#279、QIZ-01 の続き）
Chat-Ref: CHAT-1215-QIZ-02
マージ: 承認済み（チャットで。2026-12-15、下の「止まる条件」に当たらなければマージしてよい。変わるのが未公開のページ〈noindex・メニュー未掲載〉なので、プレビューの確認の前の承認）。範囲は quiz/ の生成物・生成スクリプト・OGP 画像・テスト（scripts/tests/）・docs（docs/decisions・docs/notes・docs/handover.md・docs/new-page-checklist.md）と、下の決定8・9の共通の一覧への quiz の追加だけ
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-qiz-impl の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-qiz-impl を使う（QIZ-01 の work/1215-qiz はログと決定だけでマージ済みのため、新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1215-QIZ-01（判断待ち）の続き。止まった理由（check-assets.yml の `allowed()` への quiz の追加が例外に入っていなかった）と判断が必要なことに答え、「今日の一問」/quiz/ を未公開（段1）で作ってマージする。

### 決定（2026-12-15、平野さん）
- QIZ-01 の決定1〜8（docs/decisions/quiz.md に記録済み）はそのまま。決定8の範囲の「決定6」は決定8の誤記（QIZ-01 の読みのとおり）
9. `.github/workflows/check-assets.yml` の `allowed()` に `quiz) return 0 ;;` とコメント1行（「今日の一問（#279、未公開。公開は #NNN）」）を足すことを、マージの条件の例外として認める。マージ前に作業ブランチで check-assets.yml を手動実行し、success を確かめる
10. 共有の投稿文は Wordle 式に寄せる。形は「ryoei.pro 今日の一問 #<通し番号>」／「🟩 正解 8秒 · 今月 9日目」（不正解は 🟥）／日ごとのページの URL。答えは出さない。通し番号は初日を #1 とする日の番号、「今月 N日目」は月の中で答えた日数（決定6の印から数える）。問題の型は決定2のまま（ヒント形式にしない）
11. 日ごとのページと OGP 画像は、過去の分を消さずに残す（先の分を作り足す。共有された URL とカードを生かすため）。容量の増え方を測って報告し、上限は実測を見て後で決める

### 前提（チャット側。平野さんの決定ではない）
- QIZ-01 の報告: 出題できる期は 345（title/search.json から。そろわない期 21）、一巡の後は並びを変えて繰り返す。quiz/ を必ず作り直すのは週次の `all`（fetch-youtube.yml、月曜 03:00 JST）。先の分の日数は QIZ-01 の案（先14日）を土台に、週次の間隔を下回らないように決めてよい。期の数はシートを読んだ数で確かめ直し、345 と食い違えばログに書く（止まらない）
- 「初日」は未公開で入れた日か公開の日かを決めていない（チャット側の仮置き: 未公開で本番に入れた日を #1）。仮置きとして報告に書く
- 過去の日のページの容量: 1日1組（HTML と OGP 画像）の大きさを測り、1年分の見込みを報告に書く
- QIZ-01 の指示文の前提（localStorage の規約の置き換え、共有は外部スクリプトを足さない形、制限時間なし、og:title、仮置きは報告に並べる）は、そのまま使う
- 未マージの work/ のうち変えるファイルと重なりうるのは、チャット側が見た時点で work/1215-top（scripts/tests/test_top_page.py・_headers・check-assets.yml）。着手時に `git branch -r --no-merged origin/cloudflare` で見直す

## 手順
1. CHAT-1215-QIZ-01 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1215-QIZ-02` を足す。#279・#220 の状態と docs/decisions/quiz.md の今の内容を読み、決定9〜11 を quiz.md に足す（決定8の「決定6」の誤記の注記も）
2. 作る: QIZ-01 の決定2〜8 と上の決定9〜11 のとおり、/quiz/ と日ごとのページ・出題の JSON・OGP 画像を作り、docs/new-page-checklist.md の段1（noindex・navbar・サイトマップ・llms.txt に載せない・既存のページからリンクしない・static-generation.md の「ページの一覧」に書く）を満たす。共通の一覧（決定8）と check-assets.yml（決定9）に quiz を足す。並びが日付から毎回同じに決まること・JST の0時の切り替え・端の日（月末・年末・うるう日）・通し番号・localStorage の印・月の日数・過去の日のページを消さないこと・共有の投稿文の形をテストに入れる。スマホの幅と PC の幅（1920×1080 を含む）で見え方を確かめ、画面写真の要点をログに書く。作業ブランチで check-assets.yml を手動実行し success を確かめる
3. 記録とマージ: #279 に作ったページの説明と、#220 への依存を外したことをコメントし、「状況: 保留」のラベルを外す。#220 に、#279 が依存しなくなったことをコメントする（#220 の状態・ラベルは変えない）。公開の issue を起票する（本文は docs/new-page-checklist.md の段2を写し、公開の条件「平野さんの実機での確かめ」・トップの入口〈QIZ-01 の決定4〉・通し番号の初日の扱い・「#279 を待つ」を書く）。#279 と check-assets.yml のコメントに公開の issue の番号を書く。self-review（docs/notes/self-review.md）の後、止まる条件に当たらなければマージする

## 止まる条件
- #279・#220 の状態が前提と食い違う、同じ論点の open issue がある、他セッションの着手中コメントがある
- テストのどれかが落ちる、作業ブランチでの check-assets.yml の手動実行が success にならない
- quiz/ 以外の生成物に差分が出る（変更前の origin/cloudflare と比べて、決定とシートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
- 決定8・9 の一覧への quiz の追加のほかに、既存のページ・共通の部品・ワークフロー・配信の設定（_headers・_redirects）を変える必要が出る
- 出題できる期が 100 を下回る
- 未公開の印（noindex・サイトマップ・llms.txt・navbar に載らない・既存のページからのリンクが無い）のどれかが欠ける
- 1日1組の大きさから見た1年分の見込みが 50MB を超える（作らずに測った数を報告する）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。work/1215-top が test_ask_section_from_the_page の dirs や check-assets.yml の allowed() を変えていたら止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、仮置きした点の一覧と、平野さんに見てもらう本番の未公開の URL（/quiz/ と今日の日ごとのページ）と、操作ごとの「正しいときに見える形」（答える前・正解・不正解・答え済みで開き直したとき・共有の投稿文・月の日数）を書く
- マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映（Workers Builds の mj-ask を含む）を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-QIZ-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-15）

- 0: ログの「指示」欄の末尾は指示文の最後の行と一致した
- 雛形の行: 欠けなし。同じ Chat-Ref のコミット: 0件。CLAUDE.md は起動時から変わっていない
- 続きの指示の本数: QIZ-01 → QIZ-02 の2本目（4本目以降ではない）
- 作業ブランチ: origin/work/1215-qiz-impl は無し → `git checkout -b work/1215-qiz-impl origin/cloudflare`（fc2abab682）
- QIZ-01 のログの状態に「 / 続き: CHAT-1215-QIZ-02」を足した（このブランチの最初のコミット）
- #279: open・「状況: 保留」「分野: UI/UX」、最後のコメントは QIZ-01 の止めた旨。#220: open・「状況: 保留」。前提どおり
- 未マージの work/: 1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1209-aic-fail・1215-anl・1215-prp・1215-rsc-en・1215-rsc-en-log・1215-srv・1215-top
- **work/1215-top（CHAT-1215-TOP-99、`start/` の「はじめての方へ」、14:27 UTC のコミット）が、test_ask_section_from_the_page の dirs・check-assets.yml の `allowed()`・navbar.js の分岐・assets/nav.js の ASK_SECTION_DIRS・workers/ask/src/ask.mjs の SECTIONS・docs/notes/ask-worker.md の表・static-generation.md「ページの一覧」に `start` を足している**（quiz を足すのと同じ行）。止まる条件に名指しで当たる
- TOP-99 のログ（work/1215-top）は「状態: 対応中」「マージ: 承認済み（チャットで）」。近くマージされる見込みなので、外部の状態を待つ上限（15分）の範囲で cloudflare へのマージを待つ。マージされれば未マージの重なりは無くなるので、取り込んでから進める。15分でマージされなければ止まる

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1c1e936f）: https://github.com/retroeater/mj-logs/tree/main/guide/1c1e936f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/526bfa6e.md

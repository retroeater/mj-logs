# CHAT-1215-TOP-93

- 着手日時: 2026-12-15
- 対象issue: #748
- ブランチ: work/1215-top
- 着手時HEAD: 473cd5f71f

## 指示

【Claude作成】Claude Code 向け指示：#748 の第2段 — トップに「新着」の印と「お知らせ」の面を出す（プレビューで止まる）
Chat-Ref: CHAT-1215-TOP-93
マージ: 判断待ちで止まる（トップの見た目が変わるため。チャット側がプレビューを見てから、マージの可否を平野さんに単独で伺う）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-top を新しく作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#748 の第2段。トップ（`/`）で、前回トップを見た後に足された書籍・番組・記事の行に「新着」の印を付け、手動の知らせを出す「お知らせ」の面を作る。元は `/top/updates.json`（第1段、CHAT-1213-TOP-89・CHAT-1214-TOP-91・92 でマージ済み）。

### 決定（平野さん）
- 2026-12-13: 未読・既読はトップだけで管理する（トップを見た時点で既読）。既読は「最後にトップを見た日時」を端末に持つ（localStorage）。記録の無い端末には直近7日の行にだけ印を出す（7日は定数）
- 2026-12-13: 今の書籍・番組・記事の面の行に「新着」の印を付ける。新しい「お知らせ」の面は、手動の知らせ（と後で入れる成績）だけを出す
- 2026-12-14: 「R_更新情報」に自動で足す行は表示 N。平野さんが Y に替えた行だけがトップに出る（`top/updates.json` は表示 Y の行だけ）
- 2026-12-15: 「お知らせ」の面はページの一番上（AI 検索のすぐ下）に置き、出す行が無い期間は面ごと出さない
- 2026-12-15: 「新着」の印は案A（文字の札「新着」。今のトップのピル〈「次回」など〉と同じ作り。行の頭に置く）。色・大きさはプレビューで直す

### 前提（チャット側。平野さんの決定ではない）
- 未マージの work/ との重なり（2026-12-15 07:05、チャット側が未マージの各ブランチの親が1つのコミットの変更ファイルを REST で確かめた）: `assets/top.*`・`scripts/generate_top_page.py`・`scripts/tests/test_top_page.py`・`scripts/tests/js/top_*.test.js`・`docs/notes/top-page.md`・`index.html` を変えている未マージのブランチは無い。着手時に確かめ直す
- `/top/updates.json` の形（CHAT-1214-TOP-92 のログ。要確認）: `{"updates":[[ID, 日時, 種類, 題, URL, 更新者], …]}`、直近90日・表示 Y。2026-12-15 の時点で7件（書籍2・記事3・番組2）。種類は 記事・番組・書籍・ページ・成績（手動の行は平野さんが種類を書く）
- 作り方の案（Code が実物に合わせて選び、理由をログに書く）: top.js が `/top/updates.json` を同じオリジンから読む（毎朝 JSON だけが替わってもトップの再生成が要らない。CSP の許可を足さない）。印は、書籍・番組・記事の面の行の URL と JSON の行の URL が一致し、その日時が既読の日時より新しい行に付ける（URL の比べ方は、相対・絶対・末尾の `/` の違いを吸収する）。「お知らせ」の面は、種類が 記事・番組・書籍 以外の行（ページ・成績など）を新しい順に出す（件数の上限と「もっと見る」は今のトップの面の形に合わせる）。お知らせの行にも、新しければ印を付ける
- 既読の更新: トップを開いたときに、印を決めた後で「最後に見た日時」を今にする（同じ開いた画面では印は消えない。次に開いたときに消える）。localStorage が使えないときは印を出さない（害の無い側に倒す）。キーの名前は既存の localStorage のキー（お気に入りなど）の付け方に合わせる
- JSON が読めない・空のときは、印も「お知らせ」の面も出さず、トップの残りはいつもどおり出す
- 印の読み上げ: 札の文字「新着」がそのまま読まれる形にする（`aria-hidden` にしない）
- 「R_更新情報」に今あるのは自動の行（書籍・番組・記事）だけで、「お知らせ」に出る行はまだ無い見込み。プレビューでは、検査用のデータで面が出る形と、出ない形（本番の JSON）の両方を見られるようにする（例: クエリで検査用の JSON を読む、など。本番に残す仕掛けにするなら、ログに理由を書く。残さない形を優先）
- チャット側の判断（CHAT-1214-TOP-92 の「判断が必要なこと」への答え）: (1) bot の `top/updates.json` をマージに入れなかったのはよい（12/15 の朝の運行で7件に替わった） (2) 一番上に入れる作りで順が崩れる `簡略化:` はそのままでよい（崩れたら平野さんが手で並べ替える） (3) 手書きの行の JSON の ID が行番号で変わる件は、既読の判定を日時で行うので第2段では影響しない。RSS（#275）を作るときに手の行に ID を書く運用を決める (4) `scripts/lib/sheets_write.py` の古いコメントは共有のファイルなので、次にそのファイルを触る指示で直す
- 12/15 の朝の確かめ（チャット側）: run-daily 49367127716 の sns / updates・updates_json は success、足した行0件、本番の `/top/updates.json` は7件。実物のシートへの一番上の挿入はまだ動いていない（新しい行が無かった）

## 手順
1. #748 に着手中のコメントを書く。CHAT-1214-TOP-92 のログ（`docs/logs/CHAT-1214-TOP-92.md`）の `## 報告` の「判断が必要なこと」を「なし（回答: …）」に直す（回答は前提の (1)〜(4) を短く）。前提を実物（`assets/top.js`・`scripts/generate_top_page.py`・本番の `/top/updates.json`・docs/notes/top-page.md・docs/notes/updates-feed.md）で確かめ、食い違えば止まる
2. 「新着」の印と「お知らせ」の面を作る。検査を足す（`scripts/tests/js/` の fake_dom.js で: 既読の日時より新しい行にだけ印、記録の無い端末は直近7日だけ、既読の日時の更新、URL の比べ方、お知らせの面が出る・出ない、JSON が読めないとき、localStorage が使えないとき）。足した検査が、対象を外すと落ちることを確かめる。docs/notes/top-page.md に面と印の仕様を書く
3. テストを回し、全ページの再生成で中身が変わるのがトップ（と CSS・JS）だけであることを確かめる。差分のレビュー（docs/notes/self-review.md）の後、判断待ちで止まる。プレビュー（Workers Builds の別名 URL）で、チャット側が見る URL（記録の無い状態・既読の後・お知らせの面が出る検査用の形）と、この版で見えるはずの印をターミナルへの最終報告に書く。docs/decisions/top.md にこの指示の「決定」節を足す

## 止まる条件
- 前提が食い違う（JSON の形・トップの面の作りが見込みと違う、#748 が Open でない、他セッションの着手中コメントがある 等）
- CSP（`_headers`）の許可や新しい依存（パッケージ・外部の通信）が要る
- 全ページの再生成で、中身が変わるのがトップ・CSS（`style.css`・`style.min.css` か `assets/top.css`）・JS のほかに及ぶ
- `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない。または足した検査が、対象を外しても落ちない
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突〈生成物など〉はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-TOP-93.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a076c240）: https://github.com/retroeater/mj-logs/tree/main/guide/a076c240

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md

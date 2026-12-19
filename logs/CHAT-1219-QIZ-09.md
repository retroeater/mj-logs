# CHAT-1219-QIZ-09

- 着手日時: 2026-12-19
- 対象issue: #279、#772
- ブランチ: work/1219-qiz-pre
- 着手時HEAD: 06a865247d

## 指示

【Claude作成】Claude Code 向け指示：今日の一問を公開の直前まで仕上げる（公開の日は日付と切り替えを1か所変えるだけにする。#279・#772、未公開のまま）

Chat-Ref: CHAT-1219-QIZ-09

マージ: 承認済み（チャットで。2026-12-19、下の「止まる条件」に当たらなければマージしてよい。公開〈noindex を外す・トップの入口を見せる・お知らせ・サイトマップ等〉はこの指示ではしない）。範囲は quiz/ の生成物・scripts/generate_quiz_pages.py・assets/quiz.js・assets/quiz.css・トップの生成（今日の一問の節を足す部分だけ）と assets のトップの JS・CSS の該当部分・about/ の生成元（決定33 の2か所だけ）・_redirects（quiz の区画だけ）・計測の送る側（assets/hit.js 等に今日の一問の名前を足す部分だけ）と workers/hit/ の名前の許可の一覧（あれば）・テスト（scripts/tests/）・docs（docs/decisions・docs/notes・docs/new-page-checklist.md の quiz に関わる行）

貼る時機: いつでも（CHAT-1219-QIZ-08 は完了・マージ済み）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-qiz-pre の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-qiz-pre を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
今日の一問（/quiz/）の作り込みは CHAT-1219-QIZ-08 で終わり、平野さんの実機の確認も済んだ（2026-12-19）。公開（#772）に要る作業をこの指示で全部済ませ、公開の日の指示（QIZ-10 の予定）は「公開日を1か所に書く・公開の切り替えを1か所変える・生成する・お知らせ等の公開の手順」だけで済む形にする。

### 決定（2026-12-19、平野さん）
29. 公開の直前まで進める。公開そのもの（noindex を外す、トップの入口を見せる等）は、公開日を #304 に並べてから別の短い指示で入れる
30. 通し番号は公開の日を #1 にする。公開前の日（2026-12-16〜）のページ・OGP 画像・days.json の出題は公開のときに消す（過去の日のページを消さない決まり〈決定11〉は、公開前の試しの分には当てはめない）
31. トップに今日の一問の入口を置く。「お気に入りの予定」の節の下（「道場部ゲスト」の上）に見出し「今日の一問」の節を足し、カードを1枚置く。答える前は「#N 今日の選手は誰？」とヒント①、答えた後は「#N」と答えのマス（🟩🟥 の並び）。押すと /quiz/。公開の日には、これに加えてお知らせにも1回載せる
32. 計測（#550、docs/notes/hit-worker.md）に名前を足す: ①「答えた」（区分: 当てた・外れた）を1端末1日1回、② 答えたときに「前の日も答えた（はい・いいえ）」を一緒に送る。誰がどの選手を答えたか、何個目のヒントで当てたかは送らない
33. /about/ に2か所足す（文面はこのまま。句読点も変えない）
    - 端末に保存するものの項（お気に入り・最近見た選手の段落の後）に新しい項: 「今日の一問: 答えた日と結果（何個目のヒントで当てたか、または外れたか）を、この端末のブラウザにだけ保存し、月ごとに答えた日数を出すのに使います。ほかの端末には引き継がれません。ブラウザでこのサイトのデータを消すと消えます。」
    - 「アクセスの計測」の文の「（★の登録・カレンダーの登録を含む）、」の後に: 「今日の一問に答えたかどうかと結果の区分（当てた・外れた）、前の日も答えたかどうか、」
34. 末尾に `/` の無い日ごとのページの URL（例 `/quiz/2026-12-18`）を `/` 付きへ 301 で送る。`_redirects` に動的な1行（`/quiz/:slug  /quiz/:slug/  301` の形）を足す。この行に当たらないよう、quiz/ 直下の JSON（days.json・players.json）は1段下（例 quiz/data/）へ移し、読み込み先（assets/quiz.js とトップのカード）も直す。サイト全体の末尾 `/` の検査（scripts/tests/test_trailing_slash_redirects.py 等）の除外の一覧から quiz/ を外す
35. 答える前のカードの下の余白をそろえる（ヒントの一覧の下の余白を 0 にし、上下を 16px に。札や結果が出たときの間隔は、それぞれの上の余白で取る）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 4択の頃（QIZ-03〜04）の OGP 画像（チャット側の数えで17枚、どのページも指さない）は、この指示で消す（技術的負債を残さない方針。平野さんに伝えただけ）
- チャット側の判断: 公開の4週間後の「連続来訪日数（案5）の再検討」の予定は、公開の日の指示でチャット側がカレンダーに入れる。この指示ではしない
- 公開の切り替えの形（チャット側の案。実物に合わせて変えてよい）: 生成スクリプトに「公開日」（None なら未公開）を1つ置く。None の間は今の FIRST_DAY（2026-12-16）のまま・noindex あり・トップの節は出さない（生成しないか hidden）。公開日を書いて生成すると、#1 がその日になり、公開日より前の日の days.json の値・日ごとのページ・OGP 画像が消え、noindex が外れ、トップの節が出る。この切り替えはテストで確かめる（公開日を仮に入れた生成と、None の生成の両方）。ただし、サイトマップ・llms.txt・navbar・お知らせ・#304 への記入など、docs/new-page-checklist.md の公開の手順にある作業は、この指示ではせず、公開の日の手順として docs/notes の /quiz/ の仕様に並べておく
- 決定32 の名前の足し方は docs/notes/hit-worker.md「名前の足し方」に従う。「前の日も答えた」は端末の今の記録（localStorage の mj:quiz-days）から出し、新しく保存するものを作らない。未公開の間に平野さんが答えた分が数えられるのはかまわない
- 計測が本番で動いていること（本番のページに assets/hit.js があり、Worker mj-hit が応答する）を、数を汚さない方法で確かめる（docs/notes/hit-worker.md に確かめ方があればそれに従う。無ければ、送らずに応答の有無だけを見る）
- トップのカードの写真・見た目は、トップの既存のカード（.mj-houou-card）に合わせる。答えたかどうかは端末の記録で決める（サーバーには送らない）。未公開の間は出さない
- 公開前の日を消すときに、日ごとのページの URL が 404 になるのは受け入れる（共有したのは平野さんの試しだけ）
- 決定12（新しい最上位のページに要る、quiz の行を足すだけの追加はまとめて認める）と、QIZ-05 以降の仮置き（ヒントの文言・見た目・60日・OGP の形）は変えない

## 手順
1. 前提の確かめ: origin/cloudflare に scripts/generate_quiz_pages.py の FIRST_DAY・NOINDEX_TAG、quiz/days.json・quiz/players.json、_redirects の quiz の区画（`/quiz/:slug/` の 200 の行）、assets/hit.js・workers/hit/・docs/notes/hit-worker.md「名前の足し方」、about/ の「アクセスの計測」の文（決定33 の「（★の登録・カレンダーの登録を含む）、」がそのままある）、トップの「お気に入りの予定」「道場部ゲスト」の節があることを確かめ、食い違えば止まる。未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）と、変えるファイルの重なりを見る。4択の頃の OGP 画像の数を数え、17枚と違えばログに書く
2. 決定30〜35 と前提の片付けを入れる。テストを直す・足す（決定ごとに、直しを外すと落ちる検査を1本以上。公開日を入れた生成と None の生成、`/quiz/2026-12-18` の 301、JSON の新しい置き場所、トップの節が未公開の間は出ないこと、計測の名前、/about/ の2か所の文面が決定と一字一句同じこと、余白）。画面は Playwright で、/quiz/（答える前・当てた・外れた）とトップ（公開日を仮に入れた生成で、答える前・答えた後）を、iPhone の幅（390×844）と PC（1920×1080）、ライトとダークで画面写真に撮って見る
3. 記録とマージ: 決定29〜35 を docs/decisions/quiz.md に、公開の切り替えの仕組みと公開の日の手順（公開日を書く場所・生成のコマンド・new-page-checklist.md の公開の手順のうち quiz で要るもの・効果を何で見るか〈決定32〉）を docs/notes の /quiz/ の仕様に書く。#772 に「効果を何で見るか」と公開の日の手順の要約をコメントする（new-page-checklist.md の行のとおり）。#279 にもコメントする。self-review（docs/notes/self-review.md）の後、止まる条件に当たらなければマージし、本番の未公開の URL で /quiz/ と、トップに節が出ていないこと、`/quiz/2026-12-18` の 301 を確かめる

## 止まる条件
- 手順1の前提が食い違う。#279・#772 にほかのセッションの着手中コメントがある
- 計測が本番で動いていない（hit.js が本番のページに無い、mj-hit が応答しない）。決定32 の名前を足す前に止まる
- 未公開の間の生成で、トップ・/about/ の見た目が変わる（about/ の2か所の文字の追加と、トップに hidden の要素が入るのは除く）
- 公開日を None にした生成で、今の days.json の再生成の日（JST）までの値が変わる（JSON の置き場所が変わるのは除く）
- `/quiz/:slug` の動的な行が、quiz/ の中のほかのファイル（ogp/ の画像・assets など）に当たる。または Cloudflare の _redirects の行数・動的な行の上限に触れる（上限は実物で確かめてログに書く）
- テストのどれかが落ちる、作業ブランチでの check-assets.yml の手動実行が success にならない
- quiz/・トップの今日の一問の節・about/ の2か所以外の生成物に差分が出る（変更前の origin/cloudflare と比べて、シートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
- 直しに、上の「マージ:」の行の範囲の外（ほかのページ・共通の部品・ワークフロー・_headers・robots.txt・サイトマップ・llms.txt・navbar）を変える必要が出る
- self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、公開の日の指示で変える箇所（ファイルと行）と、公開の日の手順の一覧、トップのカードの画面写真で見た形（答える前・答えた後）の説明、Code が決めた仮置き（JSON の置き場所の名前・トップのカードの文言など）を書く
- マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-QIZ-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- Chat-Ref の重複: CHAT-1219-QIZ-09 のコミット・work/1219-qiz-pre なし。QIZ は既存の続き
- 0章: ログの指示欄の末尾が指示文の最後の行と一致
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #279・#772: どちらも open。ほかのセッションの着手中コメントなし（直前は自分の QIZ-08 の完了コメント・QIZ-05 のコメント）。両方に着手中コメントを書いた
- 手順1の前提（origin/cloudflare 06a865247d）: generate_quiz_pages.py の `FIRST_DAY`（2026-12-16）・`NOINDEX_TAG`、quiz/days.json・quiz/players.json、_redirects の quiz の区画と `/quiz/:slug/  /quiz/:slug/index.html  200`、assets/hit.js・workers/hit/・docs/notes/hit-worker.md「名前の足し方」、about/ の「アクセスの計測」の文の「（★の登録・カレンダーの登録を含む）、」（scripts/generate_about_page.py）、トップの「お気に入りの予定」（top_favorites）・「道場部ゲスト」（top_dojo）の面: すべてある
- 計測が本番で動いているか（docs/notes/hit-worker.md「プレビューと本番での確かめ」の記録を書かない要求。UA に mj-internal）: トップに `<script defer src="assets/hit.js">`、/assets/hit.js 200、`Origin` なしの POST /hit → 403（本文 0 バイト）、`Origin: https://ryoei.pro` で一覧に無い名前 → 400、GET → 405（`allow: POST`）。動いている
- 未マージの work/ ブランチとの重なり（変えるファイルと quiz/）:
  - work/1219-srv-icon: 生成物の `<head>` のアイコンの行（about/index.html・index.html・quiz/ の各ページ）。こちらが変えるのは quiz の noindex の行・本文・トップの本文で、同じ行ではない。ログに書いて進める
  - work/1204-prp-nenpyo・work/1219-lgs・work/1219-srv-img: style.css。こちらは style.css を変えない
- 4択の頃の OGP 画像: 17枚（9323afd1d4 の15枚・0dea176a25 の 2026-12-31・2c212c7a67 の 2027-01-01。中身を開いて4択の意匠〈「…の優勝者は？」〉と確かめた）。チャット側の数と同じ。ほかに QIZ-05 の頃の先の日の画像 14枚（QIZ-08 の選び直しで、どのページも指さなくなった）がある
- _redirects の上限（Cloudflare の文書 developers.cloudflare.com/workers/static-assets/redirects/ と /workers/platform/limits/、2026-12-19 に読んだ）: 静的 2,000・動的 100（合わせて 2,100）・1行 1,000字。今の _redirects は静的 1,336・動的 17・最長 70字。scripts/check_asset_limits.py も同じ上限で数える
- 同じ文書: 「Redirects are always followed, regardless of whether or not an asset matches the incoming request」。`/quiz/:slug  /quiz/:slug/  301` は `/quiz/index.html` にも当たる（→ `/quiz/index.html/`）。200 の書き換えの行き先は読み直さない（「Only the first redirect in your file will apply」）ので `/quiz/` の 200 は壊れない。`/quiz/index.html` は静的な行 `/quiz/index.html  /quiz/  301` を先に置いて受ける。ogp/・data/ の中のファイルは2段なので動的な行に当たらない

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6cbd18f2）: https://github.com/retroeater/mj-logs/tree/main/guide/6cbd18f2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6cbd18f2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6cbd18f2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6cbd18f2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6cbd18f2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6cbd18f2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6cbd18f2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md

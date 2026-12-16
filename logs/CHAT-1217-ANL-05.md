# CHAT-1217-ANL-05

- 着手日時: 2026-12-17（JST）
- 対象issue: #550
- ブランチ: work/1215-anl（CHAT-1215-ANL-01〜03 の続き）
- 着手時HEAD: fad9f1d949

## 指示

【Claude作成】Claude Code 向け指示：計測（#550）の作りを見直す（1件ずつの記録とブックへの書き出しをやめ、月次の集計を #304 へのコメントにする。区分と名前を足す）
Chat-Ref: CHAT-1217-ANL-05
マージ: 判断待ちで止まる
作業ブランチ: クラウドセッションで実行する。未マージの work/1215-anl を続けて使う（CHAT-1215-ANL-03 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
貼る時機: いつでも（CHAT-1215-ANL-03 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-anl の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
マージと平野さんの手作業の前に、計測の作りを小さく・読みやすくする。Worker は受け口だけにし、数字は月次で #304 に自動で届く形にする。あわせて、数字の読み違いを防ぐ区分と名前を足す。平野さんの手作業（H1・H2・H4 と、トークンの権限）の手前で止まる。

### 決定（2026-12-16・17、平野さん）
- CHAT-1215-ANL-03 の判断待ちへの回答（2026-12-16）: ★の有無の区分は Code の形のまま（`yes`・`no`・`unknown`、その日に最初に開いたページの時点の値）。/start/ でも数える（1行を足すのは #771 の公開か ANL のマージの、後になった側。TOP へ伝言済み）。再生成で出た範囲の外の差分（`pro/*/plans.ics` など）はそのままにし、マージの前の再生成で最新に揃える
- 1件ずつの記録（`events` の表）をやめ、日ごとの件数だけを残す（2026-12-16。2026-12-15 の「1件ずつの記録は90日、日ごとの件数は無期限」を置き換える）
- ブックへの週次の書き出しをやめる。月次の GitHub Actions が D1 を読み、CSV をリポジトリに置き、要約を #304 にコメントする（2026-12-16。2026-12-15 の「週次でブックに書き出す」「専用のサービスアカウント `mj-hit` と新しいブック」を置き換える。転送の件数の集計〈`fetch-redirect-counts.yml`〉と同じ形）
- 送る側で、クローラーらしい UA の端末は送らない。UA は送らず、保存もしない（2026-12-16）
- 来訪の区分 `first` の呼び方を、文書と月次のコメントで「初回、または保存が消えた端末」にする（2026-12-16。Safari は7日操作が無いと localStorage を消すことがあるため）
- 「トップを開いた」を、1端末につき1日1回数える名前を足す（2026-12-16。面のクリックの分母にする）
- 来訪のときに「ホーム画面から開いたか（はい・いいえ）」も送る（2026-12-17）
- /about/ の「アクセスの計測」の項を次の文にする（2026-12-17。お気に入りの項は 2026-12-15 の決定のまま）:
  「Cloudflare Web Analytics でページの閲覧の数などを数えています。Cookie は使いません。あわせてこのサイトの中で、どの種類のページが開かれ、どの欄・ボタンが押されたか（★の登録・カレンダーの登録を含む）、画面の幅のおおよその区分、前回の来訪からの日数の区分（初回・7日以内・30日以内・それ以上）、お気に入り（★）が1件以上あるかどうか、ホーム画面から開いたかどうかを数えています。前回の来訪日はこの端末のブラウザにだけ保存し、サーバーへ送るのは区分と有無だけです。記録には IP アドレスを書かず、個人を見分ける値も持ちません。1件ずつの記録は残さず、日ごとの件数だけを残します。」（1文目と2文目の間の改行は今の形に合わせる）
- 公開のチェックリスト（docs/new-page-checklist.md）に「効果を何で見るか（計測の名前を足すか、足さないなら理由）」の1行を足し、名前の足し方を計測の文書に書く（2026-12-17）
- この指示のマージは判断待ちで止まる（D1 の ID が無いとデプロイできないため）

### 前提（チャット側。平野さんの決定ではない）
- 前の指示の結果は https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-ANL-03.md の「## 報告」。チャット側は 2026-12-16 に作業ブランチの `workers/hit/schema.sql` と docs/notes/hit-worker.md を REST で読んだ（`events` は時刻を時の単位に丸めて持つだけで、日ごとの件数より多い情報は「何時台か」だけ。クローラーが `first` を送る見込みは文書に記載あり）
- チャット側の判断: Worker `mj-hit` から、週次の cron（`src/weekly.mjs`）・Sheets への書き出し・`GOOGLE_SA_KEY`・`HIT_SHEET_ID`・90日の削除を外す。残すのは受け口と `daily_counts`・`day_totals` への書き込みだけ。平野さんの手作業の H3（サービスアカウントとブック）と、H5 の Secret の登録は不要になる
- チャット側の判断: 月次の集計の置き方は転送の件数の集計に寄せる（`run-monthly.yml` に job を1つ足し、前月分を読む。CSV は `docs/` の下で公開しない。`ENABLED` と `dry_run` の形）。`fetch-redirect-counts.yml`・`scripts/fetch_redirect_counts.py` は RDR の系列の持ち物なので変えない（別のスクリプトとワークフローにする）
- D1 を読む API（`POST /accounts/{account_id}/d1/database/{database_id}/query`）は、読み取りだけの権限（D1 Read）のトークンで呼べる（Cloudflare の API の文書。2026-12-16 にチャット側が検索で確かめた）。どのトークンに権限を足すか（`CF_ANALYTICS_TOKEN` に D1 Read を足すか、別のトークンにするか）と、D1 の ID・アカウントの ID の渡し方（リポジトリの変数など。指示文・ログには ID を書かない）は Code が案を出し、平野さんの手作業として「判断が必要なこと」に書く（docs/notes/cloudflare.md のトークンの方針に合わせる。`CLOUDFLARE_API_TOKEN` は使わない）
- 月次のコメントの中身の案（実物に合わせて変えてよい）: 来訪の数（端末・日）、7日以内の再訪の割合（主な指標）、「初回、または保存が消えた端末」の割合、★あり・なし別の7日以内の再訪の割合、ホーム画面から開いた割合、画面幅の分布（360px 未満・360〜375px 未満が読める形）、トップの面ごとの「押した数 ÷ トップを開いた数」、★の登録・カレンダー登録の件数、`dropped`、前月との差。#304 の本文・項目・ラベルは変えない（#304 の担当は MCK。項目の追加はチャット側が MCK へ伝言で頼む）
- クローラーの語の一覧は、`scripts/fetch_redirect_counts.py` の `userAgent_notlike` で除いている語（要確認）と同じ考え方にする。判定は端末の中だけで行い、該当したら何も送らない
- ホーム画面から開いたかの判定は `display-mode: standalone`（iOS は `navigator.standalone`）の見込み（要確認）
- 「トップを開いた」の重複を防ぐためにこの端末に保存するのは日付だけにし、/about/ の「前回の来訪日はこの端末のブラウザにだけ保存し」の文と食い違わない形にする（キーを足すなら docs/new-page-checklist.md の保存項目の一覧にも足す）
- 画面幅の区分は来訪（`visit`）のためのもの。ほかの名前にも付けるかは今のままでよい

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認。検索語の例: 計測・チェックリスト・効果・月次）、あれば止まって報告する。CHAT-1215-ANL-03 のログの「## 報告」の状態の末尾に ` / 続き: CHAT-1217-ANL-05` を足す。#550 に着手中のコメントを書き、上の「決定」を短く書く（本文・状態・ラベルは変えない）。docs/decisions の ANL の節に決定を記録し、置き換えた決定（1件ずつの記録・週次の書き出し・専用のサービスアカウントとブック）には置き換えた旨を書く
2. Worker・送る側・表・/about/・文書を決定の形に直す: `events` と週次の cron・Sheets の書き出しを外す。クローラーの除外・「トップを開いた」・ホーム画面の区分を足す（受け口の一覧・送る側・`names.test.mjs`・`schema.sql` を食い違わないようにそろえる）。/about/ を決定の文にする。docs/notes/hit-worker.md を今の形に書き直し、「名前の足し方」（一覧・テスト・/about/ の文に収まるかの確かめ）と「初回、または保存が消えた端末」の説明を足す。docs/new-page-checklist.md に決定の1行を足す（追記先の今の内容を読み、同じ趣旨の記述があれば置き換え・拡張する）。テストを通し、全ページの生成物を作業ブランチで作り直す（途中の確かめは対象ページを指定した dry_run、all は1回）
3. 月次の集計（スクリプトと `run-monthly.yml` の job、`ENABLED` は偽・dry-run の形）を作り、作り物の D1 の応答でテストする。docs/notes/github-actions.md のワークフローの一覧など、ワークフローを足したときに直す文書を直す。平野さんの手作業（H1 D1 の作成、H2 新しい `schema.sql` の実行、H4 WAF の例外、トークンの権限と ID の登録、マージの後の H5 Worker の作成）の手順を今の形に書き直し、各画面の直接のリンク（分かるもの）と正しく済んだときに見えるものを添えて「判断が必要なこと」に書く。マージの指示に書くべき確かめも今の形に直して書き、止まる

## 止まる条件
- `workers/ask/`・`fetch-redirect-counts.yml`・`scripts/fetch_redirect_counts.py` を変える必要が出た
- 新しい外部ドメイン（`script-src`・`connect-src` など）を足す必要が出た
- /about/ の今の「アクセスの計測」の項が、CHAT-1215-ANL-03 の報告の形と違う
- 追記先（docs/new-page-checklist.md・docs/notes/github-actions.md）と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張して処理を報告に書く）
- 未マージの work/ ブランチが〈/about/ の元・`assets/hit.js`・`run-monthly.yml`〉の同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。docs/new-page-checklist.md の「保存する項目」の行は、2026-12-15 の決定のとおり両方の項目を残して進める）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- テストが通らない（今回の変更で落ちると分かっているテストは直してよい）
- 差分に入れてよいのは、CHAT-1215-ANL-03 までの範囲（`workers/hit/`・`assets/hit.js` と読み込むページ・生成の元・/about/ の元と生成物・sitemap・`scripts/tests/`・docs/notes/hit-worker.md・docs/new-page-checklist.md・docs/handover.md・docs/decisions・docs/logs）に、月次の集計のスクリプトとワークフロー（`run-monthly.yml` を含む）・docs/notes/github-actions.md を加えたもの。CLAUDE.md・docs/instruction-template.md・ほかの docs/notes に食い違いを見つけたら、直さずに報告に書く
- トークン・Secret・リポジトリの変数は作らない・変えない（手作業として書くだけ）。cloudflare への push はしない（マージは判断待ち）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-ANL-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

（作業中）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 73442110）: https://github.com/retroeater/mj-logs/tree/main/guide/73442110

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/73442110/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/73442110/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/73442110/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/73442110/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/73442110/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/73442110/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/73442110.md

# CHAT-1219-SNR-01

- 着手日時: 2026-12-19
- 対象issue: なし（起票する。参照: #741・#275・#514）
- ブランチ: work/1219-snr
- 着手時HEAD: 2765e9c8a9

## 指示

【Claude作成】Claude Code 向け指示：選手「SNS」ページ（X・YouTube・note）の取得方法・規約・費用を調べ、記録の設計案を出して issue を起票する（調査だけ。X API は呼ばない）

Chat-Ref: CHAT-1219-SNR-01

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1219-snr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-snr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
連盟プロの SNS を宣伝する選手「SNS」ページを作る前に、X・YouTube・note の数値と新着を公式の手段で取れるか、規約と費用の制約は何かを確かめ、数値の履歴を記録する仕組みの設計案を出す。この指示ではコード・ワークフロー・生成物を変えず、ページも作らない。

### 決定（2026-12-19、平野さん）
- 連盟プロの SNS を宣伝する目的で、選手「SNS」ページを作る
- 進め方: YouTube を先に出す。X は記録を始めて後から足す。note は順位を作らない
- YouTube: 「SNS」のトップに「急上昇（または注目）」「新着」「ランキング」を置く
- X: 取得は月1回で仮置きし、「x月x日時点」と示す。対象は連盟プロだけ（「連盟プロ以外」は不要）
- X・YouTube とも、派生の値（アカウントの継続期間、1日あたり投稿数〈総ポスト数 ÷ 継続期間〉など）のランキングも出す
- note: 「新規開設（仮称）」と「新着記事（RSS）」だけにする
- どのランキングも上位だけを載せる。総数のランキングは上位50位、派生のランキングは上位20位まで
- 最初の指示は調査と記録の開始までとし、ページはまだ作らない。X の費用が発生する手前まで先に進める

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 決定の「記録の開始」のうち、この指示は調査と設計案までにする。記録の実装はコードとワークフローを変えるので、調査の結果を見て次の指示にする（マージの可否を平野さんに単独で伺うため）
- チャット側の判断: この指示では X API を新しく呼ばない。理由は費用（従量課金で、単価と規約を確かめる前に呼ばないため）。毎日の `update-sns-book.yml` の既存の呼び出しには触れない
- チャット側の案（未決定。平野さんはまだ選んでいない）: 載せるランキングの組み合わせは、X がフォロワー数・同期（入会期）内のフォロワー数・1日あたり投稿数・継続期間（2回目の取得から月間の増加）、YouTube が登録者数・総再生数・1本あたり再生数（記録がたまったら再生数の増加で「急上昇」）。note の「新規開設」は、SNS ブック【2】に note の ID が初めて入った日で代える
- 2026-12-19 にチャット側が cloudflare の実物で確かめたこと:
  - X の user lookup の URL は `scripts/collect_saikyo_images.py` の `X_API_URL`（55行目、`users/by/username/{handle}?user.fields={fields}`。1人ずつ呼ぶ形）
  - YouTube は `scripts/fetch_youtube_channels.py` が `API_PART = "snippet"`（43行目）で channels.list を呼び、`CHUNK_SIZE = 50`（44行目）。`data/youtube_channels.json` の `channels` は 78件で、各チャンネルのキーは `thumbnails`・`title` だけ（統計値は持っていない）。呼ぶワークフローは `.github/workflows/fetch-youtube.yml`
  - note は連盟公式（jpml）の RSS を `scripts/feed_note_articles.py` が毎朝読んでいる（常設 issue #741 は open。docs/notes/pro-pages.md の記事の節）。robots.txt の `/*/rss` の禁止は 2026-12-09 にはあり、2026-12-12 には無かった（docs/decisions/pros.md の CHAT-1212-PRP-173 の節の決定）
  - REST の `search/issues` で「SNS ランキング」「フォロワー数」「登録者数」「note RSS」を検索し、同じ目的（選手の SNS のランキング）の issue は見つからなかった。関係しそうなのは #741（open）・#275（open、RSS/Atom フィード）・#514（open）
- チャット側が検索で読んだこと（要確認。公式の文書で確かめる）:
  - X API は前払いのクレジットの従量課金で、エンドポイントごとの単価は Developer Console に出る。第三者の料金表には user lookup が1件 $0.010 とあった
  - X の user lookup は `user.fields=public_metrics,created_at` でフォロワー数・フォロー数・ポスト数・開設日を返す（チャット側の記憶。文書は未確認）
  - YouTube の channels.list は1回1ユニット、既定の割り当ては1日 10,000 ユニット。`statistics.subscriberCount` は有効数字3桁に切り捨てられ、非公開（`hiddenSubscriberCount`）のチャンネルがある
  - note のヘルプ（https://www.help-note.com/hc/ja/articles/4402395202841 ）は、RSS が最新25件（見出し画像・投稿日・題・冒頭の一部）で、サーバ側で取り込んで使う形だと書いている（取得の道具が返した要約。原文は未確認）

## 手順
1. 既存の確かめ（食い違えば止まる）
   - 上の「実物で確かめたこと」を今の `origin/cloudflare` で確かめる
   - 選手の SNS の数値・ランキング・選手の note の新着に関係する issue を、クローズ済みとコメントの決定まで含めて REST の `search/issues` で洗い出す（検索語に「SNS」「フォロワー」「登録者」「ランキング」「note」「RSS」「YouTube」を入れる）。#741・#275・#514 は本文とコメントを読む
   - `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、`scripts/fetch_youtube_channels.py`・`scripts/update_sns_book.py`・`scripts/collect_saikyo_images.py`・`scripts/feed_note_articles.py`・`.github/workflows/fetch-youtube.yml`・`.github/workflows/update-sns-book.yml` があるかを確かめ、あればブランチ名と Chat-Ref を報告に書く（この指示は変えないので止まらない）
   - docs/decisions/ を「SNS」「ランキング」「フォロワー」「登録者」「note」「RSS」で検索し、上の決定と食い違う既決があれば止まる
2. 公式の文書で調べ、出典の URL と確かめた日を添えてログに書く（文書の原文を読めず要約しか得られないものは「要約」と明記する。セッションから届かないサイトは docs/notes/session-network.md に従い、届かなかったことを書く）
   - X: (a) user lookup で `public_metrics`（返る項目の名前をすべて）と `created_at` が取れるか (b) 複数人を1回で取るエンドポイントの有無と1回の上限、課金の単位（リクエストごとか、返ったユーザーごとか） (c) 公式に公開されている単価。公開の文書に無ければ「Developer Console でしか見られない」と書き、平野さんに見てもらう画面の URL を「判断が必要なこと」に書く (d) 開発者規約・表示の要件で、フォロワー数などを順位の表として公開のページに載せること、月1回の値を保存し続けること、前回との差（増加数）を出すことが許されるか。条文の場所を添える (e) レート制限
   - YouTube: (a) channels.list の `part=statistics` と `snippet.publishedAt`（開設日）で登録者数・総再生数・動画本数・開設日が取れるか、1回の割り当ての消費 (b) 新着の動画を取る方法（uploads の再生リストなど）と1チャンネルあたりの消費 (c) YouTube API Services の規約・Developer Policies で、統計値を保存し続けること・履歴から増加を出すこと・順位の表として載せること・表示の要件（更新の間隔、出典の表示など）がどう定められているか。条文の場所を添える
   - note: (a) 今の robots.txt で、選手のアカウントの RSS（`/<ID>/rss`）と記事ページの取得が `User-agent: *` に許されているか（`scripts/feed_note_articles.py` の確かめ方と同じ読み方で） (b) ヘルプの原文で、RSS の件数・項目・利用の条件 (c) RSS から開設日・記事の総数が分かるか。選手の RSS そのものは、(a) が許していれば1件だけ取って形を確かめてよい（禁じられていれば取らない）
   - 対象の数: SNS ブック【2】のうち「プロ」の行で、X・YouTube・note の ID が入っている人数を、生成と同じ経路（`scripts/lib/sns.py`）で数える。ログには数だけを書き、名前の一覧は書かない。読めなければ読めなかった理由を書く
3. 設計案をログの `## 報告` に書き、issue を起票する
   - 設計案（コードは書かない）: (a) 数値の履歴の置き場の候補（リポジトリの `data/` の JSON、スプレッドシートなど）を、規約の保存の制約・公開されるか・容量・既存の仕組みとの重なりで比べ、推奨を1つ (b) X の月1回の取得の入口（既存の `update-sns-book.yml` に足すか、別のワークフローにするか）と、1回の費用の見積もり（対象の数 × 単価。単価が不明なら式だけ） (c) YouTube の履歴を残す頻度（今の週1の取得に足すか）と割り当ての消費 (d) 選手の note の RSS を読む頻度と1回の要求数、robots.txt が禁じた日の扱い (e) 次の実装の指示に要る Secret・変数・共有・権限の一覧 (f) 規約上できないこと・条件が付くことの一覧 (g) 上の「チャット側の案」のランキングのうち、取れる値では作れないもの
   - issue を1件起票する: 題は「選手『SNS』ページ（X・YouTube・note のランキングと新着）を作る」（実物に合わせて直してよい）。本文に上の「決定」と、この指示の調査の結果の要点・設計案へのログの参照を書く。ラベルは既存のものから合うものだけを付け、合うものが無ければ付けずに報告に書く。コメント末尾に `Chat-Ref:` の行を書く

## 止まる条件
- 手順1で前提が食い違う（コードの形・issue の状態・既決）
- 同じ目的（選手の SNS の数値・ランキングのページ）の open issue がある、または他セッションの着手中コメントがある（起票せず止まる）
- 調査に X API の呼び出しが要ると分かった（呼ばずに、何を確かめたいかを「判断が必要なこと」に書いて止まる）
- コード・ワークフロー・生成物・シートを変える必要が出た（変えずに報告する。変わるのは docs/logs と docs/decisions だけ）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SNR-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-19）

- 0.: ログの `## 指示` 欄の末尾の行は、指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 4行ともある
- 同じ Chat-Ref・`SNR` の重複: `git log --all -E --grep 'CHAT-[0-9]{4}-SNR-'` と `docs/logs/CHAT-*-SNR-*.md` の追加の履歴はともに0件
- 作業ブランチ: `work/1219-snr` はローカル・リモートとも無く、`git checkout -b work/1219-snr origin/cloudflare`（着手時 HEAD 2765e9c8a9）
- 指示文の issue の state: 着手・コメント・クローズの対象にする既存 issue は無い（#741・#275・#514 は読む対象）。0章ゲートは実装を含まないので対象外
- 「決定」の欄: 平野さんの判断と読めない行は無い（チャット側の判断・案は「前提」に分けてある）
- 続きの指示の本数: 新しい系列の1本目
- 「マージ:」の行は「ドキュメントのみ（ログ）」で、条件つきの承認ではない

### 手順1: 既存の確かめ（2026-12-19、origin/cloudflare 2765e9c8a9）

チャット側が確かめたことは、今の cloudflare の実物とすべて一致した（止まらない）。

- `scripts/collect_saikyo_images.py` 55行目 `X_API_URL = "https://api.x.com/2/users/by/username/{handle}?user.fields={fields}"`（1人ずつ。`X_API_FIELDS = "profile_image_url"`、58行目の注記「1件 $0.010 の従量課金」、`API_CALL_LIMIT = 30`）
- `scripts/fetch_youtube_channels.py` 43行目 `API_PART = "snippet"`、44行目 `CHUNK_SIZE = 50`。`data/youtube_channels.json` の `channels` は 78件（dict）、キーは78件とも `thumbnails`・`title` だけ。最上位のキーは `channel_count_fetched`・`channel_count_requested`・`channels`・`missing_channel_ids`。呼ぶのは `.github/workflows/fetch-youtube.yml`（75行目）
- `scripts/feed_note_articles.py` は `https://note.com/jpml/rss` を読み、`robots.txt` の `User-agent: *` の Disallow を自前の `disallowed()` で読む（`*` と行末 `$` を扱う。Allow は見ない）。docs/decisions/pros.md の PRP-173 の節（1439行目付近）に「今の robots.txt では `/*/rss` の禁止が User-agent: * の組に無い（2026-12-12 に PRP-172 で確かめた）」
- X API を使う既存のワークフロー（参考）: update-sns-book（user lookup、画像）・check-image-links（手動の確かめだけ）・research-candidates（kind G）・fetch-x-posts（全期間検索）・fetch-cyber-forecast（全期間検索）。Secret はどれも `X_BEARER_TOKEN`。docs/notes/github-actions.md の fetch-x-posts の行に「expansions で返る写真なども数える〈1件 $0.005、2026-11-22 からの請求〉」の実績の記述がある

issue の洗い出し（REST `search/issues`、`repo:retroeater/mj is:issue` に「SNS」「フォロワー」「登録者」「ランキング」「note RSS」「YouTube」「RSS」「note」「SNS ランキング」「フォロワー数」「登録者数」「X API」「public_metrics」「statistics」。open・closed とも、本文とコメントが検索の対象。重複を除いて218件）:

- 同じ目的（選手の SNS の数値・ランキング・選手の note の新着のページ）の issue は open・closed とも無い。「フォロワー」「登録者」「public_metrics」で当たる issue の題にも SNS の数値の掲載は無い
- 関係するもの: #741（open、常設。連盟公式 note〈jpml〉の新着を毎朝「記事」シートへ足す。選手個人の note は対象外）・#275（open、`/feed.xml`〈Atom、R_更新情報から〉。12-15 に本番へ入り、閉じるのは最初の朝の運行の確かめの後。選手の SNS とは別）・#514（open、状況: 待ち。最強戦の選手写真の X からの自動解決。X 公式 API〈user lookup、従量課金〉を画像の解決に使うまでの経緯。平野さんの手作業として「X の開発者コンソールで…X API v2（従量課金）が使えるかを確かめる」がある）・#724（closed、SNS ブックの空欄を候補の調べもので埋める）・#703（closed、pro/ の個別ページに選手の記事）・#192（closed、動画のメタデータを YouTube Data API で）・#234（open、ランキングページの前回比。大会のランキングで SNS とは別）
- 他セッションの着手中コメント: 同じ目的の issue が無いので該当なし

未マージのブランチ（`git branch -r --no-merged origin/cloudflare`、13本）と cloudflare の差（三点）に、`scripts/fetch_youtube_channels.py`・`scripts/update_sns_book.py`・`scripts/collect_saikyo_images.py`・`scripts/feed_note_articles.py`・`.github/workflows/fetch-youtube.yml`・`.github/workflows/update-sns-book.yml` を変えるものは無い。各ブランチのコミットの件名にも SNS の数値・ランキングの作業は無い。

docs/decisions/ の検索（「SNS」「ランキング」「フォロワー」「登録者」「note」「RSS」、YouTube の統計の語）:

- 上の決定と食い違う既決は無い（止まらない）
- 知らせておく既決: docs/decisions/wayhome.md の 2026-10-10（CHAT-1010-WHS-02）「`data/youtube_meta.json` に閲覧数（viewCount）と取得日時を保存しない。JSON は中身が変わったときだけコミットする」と、docs/notes/video-wayhome.md の「閲覧数は掲載しない（平野さん判断）。選手への配慮と更新頻度の低減のため」。対象は帰り道の各話（動画）の閲覧数で、選手のチャンネルの統計ではないので食い違いとは読まなかった。ただし「選手への配慮」の理由は SNS の数値の順位にも当てはまりうるので、報告の「判断が必要なこと」に挙げる。設計案 (a) で、毎回変わる数値を `data/` に置くと「中身が変わったときだけコミット」の意図（毎回の差分を作らない）と当たる点も比べに入れる
- docs/decisions/automation.md 1343行目「連盟プロ以外の note・YouTube の空欄…に『-』を入れる」: 数えるときに `-` を ID として数えないことに使う

### 手順2: note（2026-12-19 に確かめた）

- (a) robots.txt（https://note.com/robots.txt 、200、68行）: `User-agent: *` の組の Disallow は `/embed/*`・`/intent/*`・`/preview/*`・`/api/*`・`/pdf/*`・`/wrap_up/*`・`/search$`・`/search?*`・`/login?*`・`/signup?*`・`/m/*/archive`・`/tag/vm/investment_money/*?`・`/*/archives`・`/*/archives/*`・`/*/followers`・`/*/followings`・`/*/likes`・`/*/magazines`・`/*/menu/*`・`/*/message`・`/*/n/*/comments`・`/*/terms/specified`。`/*/rss` の禁止は `User-agent: Googlebot`・`bingbot`・`Yeti` の組（40行目）にだけある。`scripts/feed_note_articles.py` の `disallowed()` を取った robots.txt に当てた結果: `/<ID>/rss`・`/<ID>`・`/<ID>/n/<key>`（記事ページ）・`/jpml/rss` は許され、`/<ID>/followers`・`/<ID>/archives`・`/<ID>/n/<key>/comments`・`/api/...` は禁じられる。フォロワー数を読む経路（`/followers`・`/api/*`）は禁じられている
- (b) ヘルプの原文（https://www.help-note.com/hc/ja/articles/4402395202841 、題「iframe、RSSで、自分のサイトにnoteを表示する」、記事の更新 2026-12-13）: 最初は WebFetch が `getaddrinfo ENOTFOUND www.help-note.com`（許可の一覧に無い）。許可の後も記事のページは Cloudflare のチャレンジ（403「Just a moment...」）で本文が返らず、同じホストのヘルプセンターの記事の API（`/api/v2/help_center/ja/articles/4402395202841.json`、200）で本文の原文を読んだ。原文の要点（「更新情報を自動で表示したい -「RSS」」の節）: 「見出し画像、投稿日、記事タイトル、記事の冒頭の一部分が配信されます」「最新の25件が投稿日付順に配信されます」（note pro の独自ドメインは50件）、「RSSをご自身のWebサイトに埋め込みたい場合は、一度サーバ上で取り込んでからご利用いただく必要があります。直接RSSを埋め込むことはできません。その仕組みはご自身にてご用意ください。この場合も動作保証対象外となります」。ほかに「マガジンRSS」（25件）がある。利用の用途を限る文や禁止の文はこの記事に無い。実物でも: 連盟公式（jpml）の RSS は25件、選手の RSS（1件だけ取った、200、`application/xml`、約18KB）は14件で、最も古い記事は 2021-04（その人の記事が14件だけで、上限に届いていない見込み。件数の上限は jpml の25件と合う）
- (c) RSS の形（RSS 2.0）: channel は `title`・`link`・`description`・`language`・`lastBuildDate`・`copyright`・`atom:link`・webfeeds の `icon`・`logo` など。item は `title`・`link`・`guid`・`pubDate`・`description`（HTML を含む冒頭の数百字）・`media:thumbnail`・`note:creatorName`・`note:creatorImage`。**開設日・記事の総数・フォロワー数の項目は無い**。記事が25件より多い人は、RSS から総数を数えられない（最も古い記事の日付も開設日の代わりにならない）。選手の名前・ID はログに書かない

### 手順2: 対象の数（2026-12-19）

- SNS ブックを `scripts/lib/sns.py` で直接は読めない: セッションに Sheets API の鍵（`sheets-reader`）が無い（docs/notes/session-network.md「シートの行番号を取る手順」）。ワークフローを動かすのは X API を呼ぶ道筋（update-sns-book）に当たりうるので行わなかった
- 代わりに、`sns.fetch_pros()` を通して生成した `pro/index.html`（最後の再生成 4e20136170、2026-12-18 19:11 UTC）の各行の `data-sns`（`generate_pro_pages.py` の `top_row()`、個別ページの `sns_links()` と同じ値）で数えた。範囲は「プロ」の行のうち「表示」が Y で名簿にある在籍者（1,097人、`fetch_pros()` は「表示」が Y でない人の SNS を空にする）。【2】の「プロ」の全行（退会者・表示しない人を含む）より狭い
  - X: 858人（X の ID はすべて別々。個別ページの `https://x.com/<ID>` の数も858）
  - note: 205人（ID はすべて別々）
  - YouTube: 83人、チャンネルは78（2人で1つのチャンネルが5つ）。`data/youtube_channels.json` の `channel_count_requested` 78 と合う
  - どれか1つ: 863人、3つとも: 37人

### 手順2: X（2026-12-19 に確かめた）

最初は docs.x.com・developer.x.com がセッションの許可の一覧に無く、WebFetch（`getaddrinfo ENOTFOUND`）・curl（proxy の `connect_rejected`、HTTP 403）とも届かなかった。x.com の `/en/developer-terms` は JS で描くページで本文が HTML に無い。環境に docs.x.com・developer.x.com・www.help-note.com を足す変更を update_environment で出し、平野さんが承認のカードで許可した（環境「Claude-iPhone」）。以降は docs.x.com の各ページの原文の Markdown（URL の末尾に `.md`。docs.x.com/llms.txt の案内）を curl で読んだ。X API は呼んでいない。

- (a) user lookup（https://docs.x.com/x-api/users/get-user-by-username 、https://docs.x.com/x-api/users/lookup/introduction ）: `user.fields` に `public_metrics`・`created_at` を指定できる。OpenAPI の `UserPublicMetrics` の項目（必須は先頭の4つ）: `followers_count`・`following_count`・`post_count`（"Number of Posts (including Reposts) created by this User."）・`listed_count`、任意（nullable）で `like_count`・`media_count`。ただし同じ文書の応答の例（lookup の introduction・data dictionary の reference）は `tweet_count` の名前で返している。実装では両方の名前を受けるか、最初の1回で実物の名前を確かめる。`created_at` は "Creation time of this User."、`format: date-time`（例 `"2013-12-14T04:35:55.000Z"`）。ほかに `subscriber_count`・`verified_followers_count` の項目もある
- (b) 複数人: `GET /2/users/by?usernames=…`（https://docs.x.com/x-api/users/get-users-by-usernames 、`maxItems: 100`、username は `^[A-Za-z0-9_]{1,20}$`）と `GET /2/users?ids=…`（100件まで）がある。課金は返ったリソースごと: https://docs.x.com/x-api/getting-started/pricing 「Credit consumption details」に "All prices are per resource fetched (reads) or per request (writes/actions)."、「Read operations」に "Charged per resource returned in the response."。まとめて呼んでも1人分ずつかかる。「Deduplication」: "All resources are deduplicated within a 24-hour UTC day window."（同じ日〈UTC〉に同じユーザーを取り直しても重ねてかからない。"soft guarantee"）
- (c) 単価は公開されている（同じページ「Read operations」の表）: **User: Read $0.010 per resource**（Posts: Read $0.005、Following/Followers: Read $0.010）。注記 "Prices are subject to change. Current rates are always available in the Developer Console and on the developer.x.com pricing page." 今の単価は https://console.x.com で見られる。コードの注記（1件 $0.010）と合う
- (d) 規約（原文は英語、要点）:
  - Developer Agreement（https://docs.x.com/developer-terms/agreement ）I.12: "X Content" は Posts と "X end user profile information, and any other data and information made available to you through the X API … and any copies and derivative works thereof"。フォロワー数などの公開指標も派生の値（増加数・1日あたり投稿数）も X Content に入る
  - 同 II.A: 使ってよいのは "Use the X API to integrate X Content into your Services or conduct analysis of the X Content, as explicitly approved by X" と "Copy a reasonable amount of and display the X Content on and through your Services"。順位の表としての公開ページへの掲載を名指しで禁じる条文は無い
  - 同 IV.B Removals／Developer Policy（https://docs.x.com/developer-terms/policy ）「Content compliance」: "If you store X Content offline, you must keep it up to date with the current state of that content on X. Specifically, you must delete or modify any content you have if it is deleted or modified on X."（24時間以内、要請があれば）。アカウントが消えた・非公開（protected）になった人の値は消す。**月1回の値を履歴として持ち続けることが「最新の状態に保つ」に当たるかは、条文からは決まらない**（過去の時点の値は「その時点の値」と示すとしても、更新されたら古い値を消せという読み方がありうる）
  - Developer Policy「Public display of Posts」: "If you don't use X for Websites to display content, then you must use the X API to retrieve the most current version available for display."（Posts の節だが X Content 一般に読める書き方）。月1回の値を「x月x日時点」と出す形がこれに当たるかは条文からは決まらない
  - Developer Policy「Set yourself up for success」: "Your use case description is binding on you … You must notify us of any substantive modification to your use case and receive approval before you may begin using X Content for that new purpose." 今のアプリの用途（写真の取得）に「連盟プロのフォロワー数などを月1回取ってランキングとして公開する」を足すには、Developer Console で用途の説明を直して承認を受ける必要がある
  - 同 / Agreement III.L・M「Self-Serve Use」: Pay-Per-Use は "hobbyists, commercial prototyping, … supporting applications with a limited number of end-users" 向けで、超えるなら Enterprise
  - Developer Policy「X performance benchmarking」・Restricted uses（https://docs.x.com/developer-terms/restricted-use-cases ）「Measuring the X service」: 禁止は X 全体の集計（"aggregate X user metrics, such as the total number of active users"、"total number of Posts per day"）。個々のアカウントの値の順位はこれに当たらないと読める。同「Surveillance, privacy, and user protection」は "investigating or tracking X users" を禁じ、"Individual profiling" も挙げる。月ごとに特定の人の集まりの値を記録する形がこれに当たらないことは、用途の説明（宣伝のための公開の指標の表示）で示す必要がある
  - Developer Policy「Content redistribution」: 第三者への配布（データセット・API）は ID だけ。ページに表として出すのは配布ではないが、`data/` の JSON を公開すると配布に当たりうる（設計案 (a)）
  - 表示: Developer Guidelines（https://docs.x.com/developer-guidelines ）「Displaying X content」"Attribution: Use proper X branding. Follow Brand Guidelines."。Display requirements（https://docs.x.com/developer-terms/display-requirements ）は Posts の表示の要件で、ユーザーの指標の表の要件は無い。Agreement III.F（X Marks）: X のロゴを自分のサービス名などに使わない
- (e) レート制限（https://docs.x.com/x-api/fundamentals/rate-limits 「Users lookup」）: `GET /2/users/by`・`GET /2/users/by/username/:username`・`GET /2/users` はアプリ単位 300/15min、ユーザー単位 900/15min。連盟プロの X 858人は `/2/users/by` で9回に収まる

### 手順2: YouTube（2026-12-19 に確かめた）

developers.google.com の各ページ（`?hl=en`）を curl で取り、本文を読んだ（`*.google.com` は許可済み）。YouTube Data API は呼んでいない。

- (a) channels（https://developers.google.com/youtube/v3/docs/channels 、最終更新 2026-12-03）: `statistics.viewCount`（"The sum of the number of times all the videos in all formats have been viewed for a channel."）・`statistics.subscriberCount`（"This value is rounded down to three significant figures … If hiddenSubscriberCount is true, this value is returned only to the channel owner."）・`statistics.hiddenSubscriberCount`・`statistics.videoCount`（"The number of public videos uploaded to the channel."）・`snippet.publishedAt`（"The date and time that the channel was created. … ISO 8601"）が取れる。値は文字列。channels.list（https://developers.google.com/youtube/v3/docs/channels/list ）の `id` は "A single request can specify up to 50 channel IDs."。Quota Calculator（https://developers.google.com/youtube/v3/determine_quota_cost 、最終更新 2026-12-03）で channels.list は1回1ユニット（part を足しても同じ表の値）。既定の割り当ては "100 search.list calls, 100 videos.insert calls, and 10,000 units per day combined for all other endpoints"、日付の切り替えは太平洋時間の0時。78チャンネルは2回（2ユニット）
- (b) 新着: channels の `contentDetails.relatedPlaylists.uploads`（"The ID of the playlist that contains the channel's uploaded videos."）を playlistItems.list（https://developers.google.com/youtube/v3/docs/playlistItems/list 、`playlistId`、`maxResults` は 0〜50）で読む。1チャンネル1回1ユニット（最新50本まで）。search.list は別枠で1日100回（1回1）なので78チャンネルには足りない。毎回 78 + 2 = 80 ユニット
- (c) 規約: Developer Policies（https://developers.google.com/youtube/terms/developer-policies 、最終更新 2026-11-06）。番号は HTML の入れ子のリストから数えた
  - III.E.4.b（保存）: 30日を超えて統計値を持てるのは Authorized Data（チャンネルの持ち主が OAuth で認めたもの）だけ。同じ項の注に "To be clear, an API Client must not store statistics retrieved as Non-Authorized Data for more than 30 days. For example, an API Client must not store the subscriber count for a YouTube channel for more than 30 days without authorization from the channel owner." API キーで取る今の形は Non-Authorized Data
  - III.E.4.d: "API Clients may temporarily store limited amounts of Non-Authorized Data … but not longer than 30 calendar days … after 30 calendar days, the API Client must either delete or refresh the stored data."
  - III.E.4.e・f: 保存した値は今の値とそろえる努力をし、"API Clients must display the most updated API Data available …, although API Clients may display historical API Data provided that it is presented accurately in context of time."
  - III.E.4.h（派生の値）: "Your API Clients must not (i) replace API Data with similar, independently calculated data, or (ii) access or use API Data to create new or derived data or metrics."（例として、いいね数から "a score that factors in likes, total views, or any other API Data" を作るのも不可）
  - III.E.2.a・b（集計）: "Do not aggregate API Data except that you may only aggregate API Data relating to YouTube channels that are under the same content owner …"、"Do not aggregate API Data … to gain insights into YouTube's usage, revenue, …"
  - III.L と「Additional policies for derived metrics and data storage」（https://developers.google.com/youtube/terms/derived-metrics-policy 、最終更新 2026-09-14）: 2026-06-01 から、監査を受けて「Analytics & Reporting」の用途で修正条項を受け入れた開発者だけに、派生の値と長期の保存を許す。許される例に「5. Gamification and Leaderboards」"You may rank channel performance or track views between different channels for the purpose of comparison or historical analysis."（例 "A website displaying a daily or weekly "Top YouTuber by View Growth" leaderboard."、禁止は "a "war," "battle," or real-time rivalry"）と「1. Custom Channel Scores and Ratios」（平均・比率のスコア。生の値を別名で出すのは不可）。「Data Storage」で III.E.4.b〜d を改め、統計値と派生の値を最長36か月保存できる（題名などは30日のまま）。申請は quota extension の API Compliance Audit（III.D.8、フォーム https://support.google.com/youtube/contact/yt_api_form ）
  - 表示: III.F.2.a "Any API Client page or feature that displays YouTube content – including … channels … – must make clear to the viewer that YouTube is the source of the relevant content by displaying YouTube Brand Features in accordance with … the YouTube Branding Guidelines"。III.A.1 YouTube の利用規約へのリンクと、自分の利用規約に YouTube の規約に従う旨。III.A.2 プライバシーポリシー（YouTube API Services を使うこと・Google のプライバシーポリシーへのリンク）。ToS（https://developers.google.com/youtube/terms/api-services-terms-of-service 、最終更新 2026-11-06）も公開のプライバシーポリシーを求める
  - まとめ: 監査を受けない今の形では、(1) 統計値は30日を超えて持てない（履歴・前回との差・「急上昇」は作れない）、(2) 1本あたり再生数・継続期間からの値など派生の値は作れない、(3) 複数の持ち主のチャンネルを並べた順位は「aggregate」と leaderboard の扱いから、監査の受け入れの側にあると読むのが安全。今の値をそのまま「x月x日時点」として並べる表が (3) に当たるかは条文から決まらない

### 手順3: 起票・決定（2026-12-19）

- #792「選手「SNS」ページ（X・YouTube・note のランキングと新着）を作る」を起票した（題は指示のまま）。ラベルは既存の「分野: データ」「分野: 自動化」「状況: 待ち」（判断待ちのため）。ページの種類の「対象:」のラベルは合うものが無いので付けていない。本文の末尾に `Chat-Ref:` の行
- 決定は docs/decisions/sns.md を新しく作って書き、README の分野の一覧に1行足した（SNS ページの分野のファイルが無かったため）
- コード・ワークフロー・生成物・シートは変えていない。変えたのは docs/logs と docs/decisions だけなので、サブエージェントのレビューの対象外

### cloudflare へ入れた（2026-12-19）

- 差は docs/logs と docs/decisions だけ（`git diff --no-renames --name-only origin/cloudflare...HEAD` が `docs/decisions/README.md`・`docs/decisions/sns.md`・`docs/logs/CHAT-1219-SNR-01.md`）なので、check-assets の手動実行は要らない形
- 最初の祖先の確かめは偽（ほかのセッションの push があった）。`git merge --no-edit origin/cloudflare` で取り込み（衝突なし）、作業ブランチへ push して確かめ直し、真
- `git push origin work/1219-snr:cloudflare` の範囲: `7ab9338f26..fbc48c3339`
- #792 に判断待ちのコメントを書いた（Chat-Ref の行つき）

## 報告

- 状態: 判断待ち / 続き: CHAT-1219-SNR-02
- ブランチ: work/1219-snr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1219-SNR-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-snr
- 確認用URL: なし
- マージ: ログと決定のみ（fbc48c3339。ドキュメントのみの指示で、ログと決定を cloudflare へ入れた）
- issue: #792（起票）
- 判断が必要なこと:
  - YouTube の監査を申請するか（いちばん大きい）: Developer Policies III.E.4.b・d で、API キーで取った統計値は30日を超えて保存できず、III.E.4.h で派生の値（1本あたり再生数・増加・「急上昇」）は作れない。ランキング・増加の追跡・36か月の保存は、API Compliance Audit（フォーム https://support.google.com/youtube/contact/yt_api_form ）で「Analytics & Reporting」の用途の修正条項を受け入れられた場合だけ許される（III.L、https://developers.google.com/youtube/terms/derived-metrics-policy ）。決定の「YouTube のトップに急上昇・ランキング」「派生の値のランキング」は監査なしでは作れない。申請しないなら、YouTube は「新着」と今の値（登録者数・総再生数・動画本数を「x月x日時点」）だけにするか、今の値の順位も見送るか（生の値の順位が III.E.2.a の「aggregate」に当たるかは条文から決まらない）
  - X の用途の説明を直すか: Developer Policy「Set yourself up for success」で用途の説明は拘束力があり、変えるときは承認が要る。「連盟プロのフォロワー数などを月1回取り、上位を公開のランキングに出す」を Developer Console（https://console.x.com ）の今のアプリの用途に足して承認を受けるか。単価は公開されている（User: Read $0.010）ので、単価のために Console を見てもらう必要は無い
  - X の履歴の扱い: Developer Policy「Content compliance」は保存した X Content を X の今の状態にそろえることを求め、月1回の値を履歴として持ち続けてよいかは条文から決まらない。(i) 前回の値は「月間の増加」の計算にだけ使い、表示は最新の時点だけにする、(ii) 履歴を持たず増加の順位を作らない、のどちらにするか（設計案は (i) を前提に書いた）
  - 帰り道の「閲覧数は掲載しない（平野さん判断。選手への配慮と更新頻度の低減のため）」（docs/notes/video-wayhome.md、docs/decisions/wayhome.md 2026-10-10）と同じ配慮を、SNS の数値の順位に当てるか。対象が帰り道の各話の閲覧数なので食い違いとは読まず止まらなかったが、理由は順位にも当てはまりうる
- 未確認の項目:
  - X の投稿数の項目名: 公式の OpenAPI は `post_count`、同じ文書の応答の例は `tweet_count`。X API を呼ばないと実物は分からない（次の実装の最初の1回で確かめる。両方の名前を受ける形にする）
  - 対象の数は pro/ の生成物（「表示」が Y の在籍者）で数えた。SNS ブック【2】の「プロ」の全行で数えた数は、セッションに Sheets API の鍵が無く数えていない（次の実装の指示で update-sns-book の check の出力などに出せる）
  - X の「tracking X users」の禁止（Restricted uses「Surveillance, privacy, and user protection」）に月次の記録が当たらないことは、用途の説明が承認されるかで決まる（X の審査の結果は平野さんの申請の後でしか分からない）
- エラー: なし

### 設計案（コードは書いていない）

- (a) 数値の履歴の置き場（推奨: スプレッドシート）
  | 候補 | 規約の保存の制約 | 公開されるか | 容量 | 既存との重なり |
  |---|---|---|---|---|
  | リポジトリの `data/` の JSON | git の履歴に古い値が残り、YouTube の30日の削除（III.E.4.d）・X の24時間以内の削除（Agreement IV.B）を履歴の側で満たせない | `data/` は `.assetsignore` で配信しない。リポジトリは private（mj-logs へは写らない） | X 858人×月1回は小さい。YouTube を毎日にすると毎回の差分のコミットになり、wayhome の「中身が変わったときだけコミット」の意図と当たる | `data/youtube_channels.json` と同じ形にできる |
  | スプレッドシート（SNS ブックに記録のシートを1つ足す。「【本番環境】」の制限付きのフォルダ） | 行を消せるので、30日を超えた YouTube の値の削除・消えた X アカウントの値の削除を満たせる | 公開されない | X 858行×12か月 ≒ 1万行/年で上限に遠い | 書き込みは update-sns-book と同じ `LIVE_SHEETS_SA_KEY`、読み取りは `scripts/lib/sns.py` の経路に足せる。Sheets API の読み取りの上限（#662）は月1回なら当たらない |
  | Cloudflare D1（`mj-hit` と同じ形） | 行を消せる | 公開されない | 十分 | 新しいデータベースと Worker の結合が要り、生成からの読み取りの仕組みが増える |
  - 推奨はスプレッドシート。ページには上位50位・20位だけを生成のときに焼き込み、全員の値の JSON は公開しない（X の Developer Policy「Content redistribution」で、第三者への配布はユーザー ID などに限られるため）
- (b) X の月1回の取得: 新しいワークフローを足さず（CLAUDE.md「コード規約」の新しい依存）、`update-sns-book.yml` に mode（例 `metrics`）を足し、毎月1日02:00 JST の `run-monthly.yml` から呼ぶのを推奨（日次の `run-daily` の job `sns` に足すと月1回の分岐が要る）。`GET /2/users/by?usernames=`（1回100人、`user.fields=public_metrics,created_at`）で 858人は9回。1回の費用の見積もり: 対象の人数 × $0.010 = 858 × $0.010 = **$8.58**（年 約 $103。対象が増えれば比例）。同じ UTC の日に日次の画像の取得で同じ人を引いていれば重ねてかからない。`fetch-x-posts.yml` と同じく費用の上限の定数と dry_run の既定真を持たせる
- (c) YouTube: 統計値は今の週1の `fetch-youtube.yml`（`run-weekly`）の channels.list の `part` に `statistics` を足す（78チャンネルで2ユニットのまま、追加の消費なし）。監査なしでは、記録は最新の値だけを上書きで持つ（30日以内に取り直すので III.E.4.d を満たす）。監査が通れば同じ記録のシートに週1（「急上昇」を日ごとにするなら毎日2ユニット）で残し、36か月で消す。新着は uploads の再生リストを playlistItems.list で読み、毎回78ユニット（毎日でも1日 80 ユニットで割り当ての 0.8%）
- (d) 選手の note の RSS: 毎朝の `update-sns-book.yml` の job `note` に足し、robots.txt は1回だけ読んで連盟公式と同じ `disallowed()` で `/<ID>/rss` を確かめる。1回の要求は robots.txt 1 + RSS 205（note の ID の数）。間を1〜2秒あけて約4〜7分。robots.txt が禁じた日は選手の RSS を1件も取らず、#741 と同じ形で「書かずに止めた」を知らせる（連盟公式の新着とは別に止める）。「新規開設」は RSS に開設日が無いので、記録のシートに note の ID を初めて見た日を残す（過去の分は pro/ の生成物の `data-sns` の git の履歴から初めて現れた日を一度だけ引ける）
- (e) 次の実装の指示に要るもの:
  - Secret: `X_BEARER_TOKEN`・`YOUTUBE_API_KEY`・`LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`（どれも既存。新しい Secret は要らない）
  - X Developer Console（平野さん）: 用途の説明の更新と承認、クレジットの残高と使用の上限（月 $8.58 が増える）
  - YouTube（平野さん）: ランキング・急上昇を作るなら API Compliance Audit の申請（Google Cloud のプロジェクトの持ち主として）
  - シート: SNS ブックに記録のシートを足す（平野さんが作るか、書き込みの許可の一覧〈`WRITABLE`〉に足すか）。サービスアカウントの共有は今の SNS ブックのまま
  - 権限: `run-monthly.yml` から `update-sns-book.yml` を呼ぶ job に `contents: write`（再生成の push）と `X_BEARER_TOKEN` の受け渡し
  - ページ: 未公開で入れる（docs/new-page-checklist.md）。about/ の「出典」の表に YouTube の利用規約（https://www.youtube.com/t/terms ）・Google のプライバシーポリシーへのリンクと「YouTube API Services を使う」旨（III.A.1・2）、X は X を出典として示す（Developer Guidelines「Displaying X content」）
- (f) 規約上できないこと・条件が付くこと:
  - YouTube（監査なし）: 統計値の30日を超える保存（III.E.4.b・d）、派生の値（1本あたり再生数・増加・継続期間からの値、III.E.4.h）、増加の順位・「急上昇」（derived-metrics-policy の Leaderboards は監査の受け入れが条件）。登録者数は3桁に切り捨てなので同じ値が並ぶ。`hiddenSubscriberCount` が真のチャンネルは登録者数が返らない。YouTube を出典として示す（III.F.2.a）。表示は最新の値、過去の値は時点を添えて（III.E.4.f）
  - X: 用途の説明の承認（Developer Policy）、消えた・非公開になったアカウントの値の削除（Agreement IV.B、Policy「Content compliance」）、全員の値の JSON の公開は配布に当たる（Policy「Content redistribution」）、Pay-Per-Use は「limited number of end-users」向け（Agreement III.L・M）、X のロゴの使い方（Agreement III.F）
  - note: フォロワー数・スキ数の取得は robots.txt（`/*/followers`・`/api/*`）が禁じるので取らない。RSS はサーバで取り込んで使う形（ヘルプ「RSSをご自身のWebサイトに埋め込みたい場合は、一度サーバ上で取り込んでから」）
- (g) チャット側の案のうち、取れる値では作れないもの:
  - YouTube の「1本あたり再生数」と「再生数の増加による急上昇」: 値は取れるが規約（III.E.4.h・III.E.4.d）で監査なしには作れない。YouTube の継続期間・1日あたり投稿数（動画本数 ÷ 継続期間）も派生の値で同じ
  - X の「1日あたり投稿数」: 作れるが、`post_count` は "including Reposts" なので本人の投稿だけの数にはならない
  - X の「月間の増加」: 2回目の取得から作れるが、履歴の扱いの判断（上の「判断が必要なこと」）による
  - note の「新規開設」: RSS に開設日が無い。チャット側の案のとおり「SNS ブックに ID が初めて入った日」で代えるには、その日を記録する仕組みが要る（SNS ブックに日付の列は無い）
  - 作れるもの: X のフォロワー数・同期（入会期）内のフォロワー数・継続期間（`created_at`）、YouTube の登録者数・総再生数（監査なしでは今の値の表まで）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 57c0de6c）: https://github.com/retroeater/mj-logs/tree/main/guide/57c0de6c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md

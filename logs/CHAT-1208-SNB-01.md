# CHAT-1208-SNB-01

- 着手日時: 2026-12-07
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: 00e556636

## 指示

【Claude作成】Claude Code 向け指示：SNS ブックの空欄（X・note・YouTube）を、候補の調べもの（Claude API）で出典付きの候補にする種別を足し、空欄を数えて20人で試す
Chat-Ref: CHAT-1208-SNB-01
マージ: 判断待ちで止まる（試しの結果を見て、続け方とマージを平野さんが決める）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-snb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SNS ブックの【2】ID で空欄（未調査）の X・note・YouTube を、平野さんが手で調べる代わりに「出典付きの候補」を R_候補 の「候補」タブに出す。候補の調べもの（docs/notes/research-candidates.md）に種別を1つ足し、対象の空欄を数え、20人で試して1人あたりの費用と当たりの割合を測る。【2】への転記は今どおり平野さんが行う。

### 決定（2026-12-08、平野さん）
- Claude API のクレジットを使って、SNS ブックの空欄（連盟プロと連盟プロ以外の X・note・YouTube）を調べる。必要なら X API も使ってよい
- 対象は「ページに出る人」を先にする（在籍の連盟プロと、ページに出る連盟プロ以外）。【2】の空欄すべてを一度に回すことはしない

### 前提（チャット側。平野さんの決定ではない）
- SNS ブックの決まり（docs/notes/sns-book.md「タブ」、docs/decisions/saikyo.md の 2026-10-10 の節）: 【2】の SNS の列の「-」は確認済みのアカウントなし、空欄は未調査。機械が【2】に書いてよいのはシート・名前・名前かな・状態だけ。**この指示では SNS ブックに何も書かない**（候補は R_候補 の「候補」タブにだけ書く）。「見つからない」を【2】の「-」にしない（無いと決めるのは平野さん）
- 対象の区分（チャット側の案。実物に合わせてよく、どう判定したかをログに書く）:
  - 区分1: 「プロ」で在籍（「表示」が Y）の人＝【1】の「プロ」の行（docs/notes/sns-book.md「タブ」の【1】）
  - 区分2: 「連盟プロ以外」のうち、生成されるページ（saikyo/・title/・live/ など、`sns.others()`・`sns.lookup()` を通る生成。docs/notes/sns-book.md「生成の読み方」の「通るもの」）のどれかに名前が出る人（要確認。判定の仕方は Code が決め、ログに書く）
  - 【2】の状態「一覧に無い」の行は対象にしない
- 種別は既存の A〜F の次の G（「連盟プロ以外」の名前かな A と同じ形で、1人ずつ調べる）。対象キーは「名前 SNS」（例「山田太郎 X」）の形を案とする。1人1回の調べで、その人の空欄の SNS をまとめて探させ、SNS ごとに候補の行を書く（要確認。今の候補タブの「同じ（種別, 対象キー, モデル）の行は飛ばす」〈docs/notes/research-candidates.md「候補タブ」〉と食い違わない形にする）
- 調べ方は A と同じ部品（`scripts/research_candidates.py` の `KINDS`・`web_tools()`・`verify_source()`・費用の上限）を使い、ryoei.pro は `blocked_domains` で外す（A と同じ理由）
- 照合（確度）のチャット側の案。照合済みは、アカウントの側の情報で本人と確かめられたものだけにする（同姓同名の取り違えがいちばんの危険）:
  - X: 候補のハンドルを X API の user lookup（`scripts/collect_saikyo_images.py` の `fetch_user()`、Secret `X_BEARER_TOKEN`）で引き、アカウントがあり、表示名か自己紹介に名前（A の `name_in()` の比べ方）があり、自己紹介に麻雀の語（「麻雀」「雀」「連盟」、所属団体名など。語の一覧は Code が決めて書く）があるとき照合済み。user lookup の `user.fields` に `name,description` を足す必要がある（要確認）
  - YouTube: チャンネルを YouTube Data API（`scripts/fetch_youtube_channels.py` と同じキー。ハンドルなら `forHandle=`）で引き、題か説明に名前があり、麻雀の語があるとき照合済み
  - note: 公式の API が無いので、同じ会話の `web_fetch` で開いた note のページの本文に名前と麻雀の語があるとき照合済み
  - ほかの行の【2】に同じ ID が既にある候補は、照合の結果によらず未照合（備考に「【2】の◯◯と同じ ID」と書く。名前はログに書かない）
  - 合わないものは未照合にして理由を備考に書く。見つからなければ「見つからない」
- 費用: 上限は今の仕組み（入力 `max_cost`、定数 `MAX_COST_LIMIT`、キーは `ANTHROPIC_API_KEY_ONEOFF`。docs/notes/research-candidates.md「費用」）。X API の user lookup は1候補1回まで（クレジットの自動チャージはオン〈docs/decisions/saikyo.md の 2026-10-10 の節〉なので、件数を絞る）。X API・YouTube Data API の呼び出しの回数も実行サマリに出す
- 試しはチャット側の案: 区分1・2から合わせて20人（両方の区分から入れる。3つの SNS がすべて空欄の人と、一部だけ空欄の人を混ぜる）を Haiku 5.5 で、そのうち5人を Sonnet 5.5 でも調べる。1回の上限 $2。R_候補 に書く
- ワークフロー（`.github/workflows/research-candidates.yml`）に種別 G と、要る Secret（`X_BEARER_TOKEN`・YouTube のキー）を足す。今は渡していない（要確認）。ワークフローの変更は docs/notes/github-actions.md「ワークフローを変更したとき」のとおり、作業ブランチで手動実行して確かめる（試しの実行がこれを兼ねる）

## 手順
1. 同じ目的の issue（クローズ済みも含む。検索語に「SNS ブック」「空欄」「候補」、関係しうる #514・#628）と、未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が `scripts/research_candidates.py`・`research-candidates.yml`・`docs/notes/research-candidates.md`・`scripts/lib/sns*.py` を変えていないかを確かめる。同じ目的の issue が無ければ起票し（題の案「SNS ブックの空欄（X・note・YouTube）を候補の調べもので埋める」）、着手中のコメントを書く。続けて、区分1・2の数と、【2】の空欄を SNS ごとに数える（読むだけ。SNS ブックに書かない）
2. 種別 G を実装し、照合の検査を `scripts/tests/` に残す（X・YouTube・note の照合済み・未照合の分かれ目、ほかの行と同じ ID）。docs/notes/research-candidates.md の「種別」の表と照合の節、`docs/notes/github-actions.md` の該当の項を直す
3. 作業ブランチで research-candidates.yml を dry-run で手動実行し（対象・見込みを見る）、続けて試し（上の前提の20人と5人）を実行して R_候補 に書く。結果を数える

## 止まる条件
- 同じ目的の open issue か、上の4つのファイルを変えている未マージの work/ ブランチがある（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 前提に書いた関数・Secret・決まり（【2】の「-」と空欄の意味、候補タブの見出し）が実物と食い違う
- 区分2を判定する方法が決まらない（ページに出るかを生成のコードから引けない）。そのときは区分1だけで手順2・3を進め、区分2の判定の案を「判断が必要なこと」に書く
- X API が認証の失敗・クレジット切れ・レート制限を返した（その後は呼ばない。ここまでの結果で報告する）
- 候補タブの見出しが今の形と違う
- 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- SNS ブックか、R_候補 の「候補」以外のタブへの書き込みが差分・実行に出た

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には次を表で書く（**名前・アカウントはログに書かず数だけ**。名前と候補は R_候補 にだけある）:
  - 区分1・2の人数と、SNS ごと（X・note・YouTube）の空欄の数・「-」の数・入力ありの数。区分2の判定の仕方
  - 試しのモデルごと・SNS ごとの確度（照合済み・未照合・見つからない）の数と、未照合の理由ごとの数
  - 実額（Claude API）と1人あたり、検索・取得の回数、X API・YouTube Data API の呼び出しの数
  - 空欄すべて（区分1・2）を回したときの費用の見込み（Haiku 5.5・Sonnet 5.5 それぞれ。1人あたりの実額 × 対象の人数）
- マージはしない（冒頭の「マージ:」の行のとおり）。止めた状態を「判断待ち」とし、続け方（モデル・対象の広げ方）とマージの可否を「判断が必要なこと」に書く
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-07）

- 識別子 SNB: 全ブランチのコミット・`docs/logs/` の履歴とも 0件。同じ Chat-Ref のコミットも 0件。CLAUDE.md は origin/cloudflare と同じ
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。0. 指示欄の末尾は指示文の最後の行と一致
- 作業ブランチ: work/1208-snb はローカル・リモートとも無く、`git checkout -b work/1208-snb origin/cloudflare` で作った（拒否なし）
- 同じ目的の issue: 「SNS ブック 空欄」「SNS 候補」「空欄 X note」「SNS 未調査」「SNS ブック」「X note YouTube」で検索（クローズ済みを含む）。無し。
  #514（写真の自動解決）・#628（種別 A の名前かな）は目的が違う。#396・#397 は 2026-11-04 の決定で X ID を扱わない範囲になっている。→ #724 を起票し、着手中のコメントを書いた
- 未マージの work/ ブランチ: 4つのファイル（`scripts/research_candidates.py`・`research-candidates.yml`・`docs/notes/research-candidates.md`・`scripts/lib/sns*.py`）を変えているのは
  `origin/work/1115-rsc-autowrite`（CHAT-1115-RSC-31）だけ。変えているのは種別 D の「最強戦」への書き込み（`sokuho_rows` の分割・入力 `saikyo`・issues 権限）で、G とは別の箇所。
  止まる条件の「同じファイルの別の箇所の変更」に当たるので止まらない。マージの順によっては両方の `research-candidates.yml` の入力の並び・`research_candidates.py` の import の行で衝突しうる
- 前提の実物: `KINDS`・`web_tools()`・`verify_source()`・`MAX_COST_LIMIT`（$5）・入力 `max_cost`・Secret `ANTHROPIC_API_KEY_ONEOFF` はある。
  `collect_saikyo_images.fetch_user()` は `user.fields=profile_image_url` だけ（指示文の「要確認」のとおり `name,description` が要る）。
  Secret `X_BEARER_TOKEN`（update-sns-book など）・`YOUTUBE_API_KEY`（run-daily など）はあり、research-candidates.yml には渡していない（指示文のとおり）。
  【2】の SNS の列の「-」と空欄の意味（docs/notes/sns-book.md「タブ」・`sns_book.NONE_MARK`）、候補タブの見出し（`candidates_book.HEADER`）は前提と同じ
- 【2】の ID の形（ページの生成から）: X はハンドル（`https://x.com/{ID}`）、note は note の ID（`https://note.com/{ID}`）、YouTube はチャンネル ID（`https://www.youtube.com/channel/{ID}`、UC で始まる）

### 区分の判定（決めたこと）

- 区分1: 【2】のシートが「プロ」で、状態が「一覧に無い」でない行。【1】の「プロ」は `pro_sheet.fetch_pros()`（既定で「表示」が Y だけ）から作るので、在籍の全員と同じ
- 区分2: 【2】のシートが「連盟プロ以外」で状態が「一覧に無い」でない行のうち、`sns.others()`・`sns.lookup()` を通る生成のページ（saikyo/・live/・title/・houou/・books/）の HTML の要素の文字（`>名前<`）に名前がそのまま出る人。
  生成のコードの読み方（最強戦・放送対局・タイトル・鳳凰の各シートの表示の判定）を写すと読むシートが増え、判定がページとずれうるので、作業ブランチにある生成物を読む。
  名前はカード・表では要素の文字そのもの（`<span class="mj-saikyo-name">名前</span>` など）で出る。「A・B」のように1つの要素に並べた書き方は拾わない（コードの `簡略化:` の行）

### 実装（53afcbce1c）

- `scripts/research_candidates.py` に種別 G。1人1回の調べ（`submit_candidate` は SNS ごとの `accounts` の配列）で、SNS ごとに候補タブの行を書く。対象キーは「名前 SNS」、入力 `targets` は名前。
  同じ（G, 「名前 SNS」, モデル）の行がある SNS は調べず、残らない人は飛ばす（候補タブの「同じ行は飛ばす」の規則を SNS ごとに当てる）
- 照合: X は `fetch_user()`（`user.fields=name,description`）の表示名・自己紹介、YouTube は channels.list（ハンドルは `forHandle=`）の題・説明、note は同じ会話の `web_fetch` の本文に、名前（`name_in()`）と麻雀の語があれば照合済み。
  麻雀の語は「雀」「麻将」「最高位戦」「RMU」「Mリーグ」「Mリーガー」「mahjong」（「連盟」だけは日本将棋連盟などに当たるので入れなかった。指示文の例との違い）。X は表示名に所属を書く人が多いので、麻雀の語は表示名か自己紹介のどちらかにあればよいとした（指示文の案は自己紹介だけ）
- 【2】のほかの行（「一覧に無い」を含む）と同じ ID は未照合。X API は1候補1回、止める状態（認証・クレジット・レート制限）でその人の行を書いて実行を止める
- `collect_saikyo_images.fetch_user()` に引数 `fields`（既定は今の `profile_image_url`）を足した。`X_API_URL` の参照は同じファイルだけで、`update_sns_book.py` の呼び出しは引数2つのまま（既定のまま）。ページの生成には関わらない
- ワークフロー: 入力 kind に G、`workflow_call` の secrets に `X_BEARER_TOKEN`・`YOUTUBE_API_KEY`（required: false）、実行の env に kind が G のときだけ渡す。run-daily の sokuho（D）の呼び出しは変えていない
- 検査: `scripts/tests/test_research_candidates.py` に21件（ID の形・麻雀の語・X/YouTube/note の照合済み・未照合・止める状態・ほかの行と同じ ID・区分と数え上げ・SNS ごとの飛ばし・行の作り）。
  全体 `python3 -m unittest discover -s scripts/tests` は 2,764件 OK。新しい関数を足した検査なので、修正前のコードでは関数が無く通らない
- 文書: docs/notes/research-candidates.md（種別の表・「G の照合」）、docs/notes/github-actions.md（research-candidates の行と sokuho の Secret）

### dry-run（run 47859120725、作業ブランチ、success）

入力 kind G・limit 2000・dry_run。SNS ブック・候補タブには書いていない（dry-run は読むだけ）。候補タブは 797行・見出しは一致。

| 区分 | 人数 | SNS | 空欄 | - | 入力あり |
|---|---|---|---|---|---|
| 区分1（プロ） | 1,098 | X | 235 | 6 | 857 |
| 区分1（プロ） | 1,098 | note | 893 | 0 | 205 |
| 区分1（プロ） | 1,098 | YouTube | 1,016 | 0 | 82 |
| 区分2（連盟プロ以外） | 663 | X | 453 | 2 | 208 |
| 区分2（連盟プロ以外） | 663 | note | 663 | 0 | 0 |
| 区分2（連盟プロ以外） | 663 | YouTube | 663 | 0 | 0 |

- 対象（空欄が1つ以上）: 1,724人・空欄 3,923件（区分1 1,060人・区分2 663人。表の行は 1,723行を読めた）
- 空欄の組み合わせ: 区分1 は X・note・YouTube 232人、note・YouTube 615人、YouTube 166人、note 44人、X・YouTube 2人、X・note 1人。区分2 は X・note・YouTube 453人、note・YouTube 210人
- 区分2 の 663人は note・YouTube の入力が0（「連盟プロ以外」は旧列に note・YouTube を持っていなかった）

### 試しの選び方

- 20人: 区分1 10人（X・note・YouTube 4、note・YouTube 3、YouTube 2、note 1）、区分2 10人（X・note・YouTube 6、note・YouTube 4）。組み合わせごとに dry-run の表から乱数（種 1208）で選んだ。名前は入力 targets と R_候補 にだけある
- そのうち Sonnet 5.5 でも5人: 区分1 の X・note・YouTube 1・note・YouTube 1、区分2 の X・note・YouTube 2・note・YouTube 1
- 入力 `max_uses` は 3（1人で最大3つの SNS を探すので、既定の 2 から上げた）。1回の上限 $2

### 試し（Haiku 5.5: run 47859554639、Sonnet 5.5: run 47860498879、作業ブランチ、どちらも success）

入力: kind G・targets（上の20人／5人）・model・max_cost 2・max_uses 3・dry_run 外し。照合は 53afcbce1c の規則（下のレビューの直しの前）。
書いたのは R_候補 の「候補」タブだけ（47行＋13行、候補タブは 797行 → 857行）。SNS ブックへの書き込みはコードに無く（書き込みは `cb.SPREADSHEET_ID`・`cb.TAB` だけ）、run のログにも出ていない。X API・YouTube Data API はエラーを返していない。

| モデル | 人 | SNS | 照合済み | 未照合 | 見つからない |
|---|---|---|---|---|---|
| Haiku 5.5 | 20 | X | 1 | 0 | 9 |
| Haiku 5.5 | 20 | note | 2 | 0 | 16 |
| Haiku 5.5 | 20 | YouTube | 1 | 0 | 18 |
| Sonnet 5.5 | 5 | X | 1 | 0 | 2 |
| Sonnet 5.5 | 5 | note | 0 | 0 | 5 |
| Sonnet 5.5 | 5 | YouTube | 0 | 0 | 5 |

- 未照合の理由: 両方とも0件（候補を出したものはすべて照合済み、ほかは「見つからない」）
- 照合済み: Haiku は3人（4件、すべて区分2）。Sonnet は1人（1件、区分2の X）。Sonnet の5人を Haiku は同じ1件だけ照合済みにした（5人の13件で、2つのモデルの確度の数は同じ）
- 照合済みの出典: X 2件は X の URL と Wikipedia、note 2件は `note.com/<ID>`（プロフィールのページ）、YouTube 1件は `youtube.com/@…`
- 「見つからない」の備考の多くは「本人のアカウントは検索に出なかった・出たのは同姓・団体・番組のアカウント」。同姓同名・団体のアカウントを候補にしない規則は守られていた

| モデル | 実額（Claude API） | 1人あたり | 要求 | 入力・出力トークン | 検索 | 取得 | X API | YouTube Data API |
|---|---|---|---|---|---|---|---|---|
| Haiku 5.5 | $0.7532 | $0.0377 | 20 | 1,182,385・24,293 | 57 | 19 | 1回（$0.01） | 1回 |
| Sonnet 5.5 | $0.6680 | $0.1336 | 5 | 258,803・3,037 | 12 | 7 | 1回（$0.01） | 0回 |

- 空欄すべて（区分1・2 の 1,724人）の見込み（1人あたりの実額 × 人数）: Haiku 5.5 約 $65、Sonnet 5.5 約 $230。X API は候補の数だけ（Haiku の試しの割合なら約90回、約 $1）。
  専用のワークスペースの月の支出上限 $30（docs/notes/research-candidates.md「費用」）を Haiku でも超える。区分2（663人）だけなら Haiku 約 $25

### 差分のレビュー（サブエージェント、2回）

1回目（53afcbce1c まで）:

| 指摘 | 扱い |
|---|---|
| note の照合が `note.com/<ID>` の下のどのページ（記事・ハッシュタグ・検索）でも通る（要修正） | 直した（78af9e6fd7。プロフィールのページだけ、予約語のパスを ID として読まない） |
| 名前が説明にだけあるファン・切り抜きのアカウントも照合済みになる | 直した（78af9e6fd7。X の表示名・YouTube の題に名前を必須） |
| キーが無い・YouTube の 403 で照らせない未照合の行が残り、recheck でも調べ直さない | 直した（78af9e6fd7。本実行はキーが無ければ Claude を呼ぶ前に止め、YouTube の 403 で止める） |
| YouTube のエラーで値が @ハンドルのまま | 直した（備考に「チャンネル ID に直せていない」） |
| 麻雀の語の部分一致（rmu・孔雀） | 直した（`MAHJONG_RE`） |
| X の予約語のパス（i・search など）をハンドルとして読む | 直した（`X_RESERVED`） |
| main の G の流れの検査が無い | 直した（`SnsMainTest` 2件） |
| X API の費用が「費用」の列・max_cost に入らない | 意図どおり（文書に明記。報告では Claude の実額と分けて書いた） |
| targets の名前が全 SNS 済みで外れても「対象の一覧に無い」と出る | 見送り（表示だけ。判断が必要なことに書いた） |

直しの検査: `python3 -m unittest discover -s scripts/tests` 2,766件 OK。修正前（53afcbce1c）の `research_candidates.py` で新しい検査を回すと FAIL 10・ERROR 1（直しで結果が分かれる）。

2回目（53afcbce1c..78af9e6fd7 の差分だけ）: 規則の往復の上限（2回）に達したので、指摘は直さずに「判断が必要なこと」へ移した。

| 指摘 | 扱い |
|---|---|
| YouTube の止める状態が HTTP 403 だけ。キーの値の誤りは 400 のことが多いはず（実測なし）（要修正） | 見送り（判断が必要なこと） |
| note は本文の全体を名前の欄として見るので、自己紹介に名前を書いたファンの note は照合済みになりうる | 見送り（判断が必要なこと） |
| キーの確かめが候補タブの見出しの書き込みより後 | 見送り（判断が必要なこと） |
| `MAHJONG_RE` の `簡略化:` に次の一手が無い・続け書き（MahjongSoul）を外す | 見送り（判断が必要なこと） |
| `X_RESERVED` に compose・login などが無い（損は1回 $0.01） | 見送り（判断が必要なこと） |
| かな・ローマ字の表示名は未照合に落ちる | 見送り（未照合として残るので候補は失われない） |

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-SNB-02
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/work/1208-snb/docs/logs/CHAT-1208-SNB-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし（ページ・生成物は変えていない。Actions の実行で確かめた）
- マージ: 未（平野さんの判断待ち）
- issue: #724（起票）
- 判断が必要なこと:
  - 続け方。試しの結果（数は `## 経過`「試し」の表）: 当たりは Haiku 5.5 で 20人中3人・47件中4件（8.5%）、どれも区分2。Sonnet 5.5 は同じ5人で Haiku と同じ1件だけで、1人あたりは Haiku $0.038・Sonnet $0.134。未照合は0件で、候補を出したものはすべて照合済み。
    案A（推奨）: Haiku 5.5 で区分2（663人、約 $25）を先に回し、当たりの割合を見て区分1（1,060人、約 $40）を決める。案B: Haiku 5.5 で区分1・2 の全員（約 $65）。案C: ここでやめる（当たりが少ないため）。
    A・B とも、専用のワークスペースの月の支出上限 $30 を超えるので、上限を上げるか月をまたいで分ける。1回の実行の上限は $5（`MAX_COST_LIMIT`）で、Haiku なら約130人ずつになる
  - モデル: Sonnet 5.5 は費用が約3.5倍で、5人では当たりが増えなかった。Haiku 5.5 を勧める
  - 照合の規則を試しの後に厳しくした（78af9e6fd7）: 名前は X の表示名・YouTube の題に必須、note はプロフィールのページだけ。試しの照合済み5件は前の規則（53afcbce1c）で判定した。候補タブで5件を見て採用か却下を決めてほしい
  - 指示文の案との違い: 麻雀の語に「連盟」だけを入れなかった（日本将棋連盟などに当たるため）。X の麻雀の語は表示名か自己紹介のどちらかでよいとし、名前は表示名に必須にした（案は自己紹介）。この形でよいか
  - 2回目のレビューの残り（直していない）: (1) YouTube の止める状態を HTTP 400 にも広げるか（キーの値の誤りで全員が未照合になりうる） (2) note のファンのプロフィールを区別するか（ページの題だけで名前を見る案） (3) キーの確かめを候補タブの見出しの書き込みより前へ (4) `MAHJONG_RE` の `簡略化:` に次の一手を足す (5) `X_RESERVED` に compose・login などを足す (6) targets の名前が全 SNS 済みで外れたときの表示。続ける指示で直すなら (1)〜(5) を一緒に直し、レビューを受けてからマージする形を勧める
  - マージの可否: G は手動実行だけで、run-daily の D には新しい Secret を渡していない。マージは上の (1) を直してからを勧める。未マージの `work/1115-rsc-autowrite` が同じ `research_candidates.py`・`research-candidates.yml` の別の箇所を変えていて、後からマージする方で import の行・入力の並びが衝突しうる
- 未確認の項目:
  - 試しの照合済み5件が直した後の規則（78af9e6fd7）でも照合済みになるか。再実行は費用がかかるので行っていない。平野さんが R_候補 の候補タブで5件（種別 G・確度 照合済み）を見れば済む
  - 区分2 は作業ブランチの生成物（2026-12-07 の時点）で判定した。生成のページに名前があるのに要素の文字が「A・B」の形だけの人は数えていない（コードの `簡略化:`）。漏れの数は数えていない
  - dry-run の対象の表から読めた行は 1,723行で、実行サマリの 1,724人と1人合わない（区分の組み合わせの内訳はこの 1,723行の数）。原因は調べていない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e33465ba）: https://github.com/retroeater/mj-logs/tree/main/guide/e33465ba

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00e55663.md

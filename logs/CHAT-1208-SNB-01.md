# CHAT-1208-SNB-01

- 着手日時: 2026-12-07
- 対象issue: （起票予定）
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

## 報告

- 状態: 対応中
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/work/1208-snb/docs/logs/CHAT-1208-SNB-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 00e55663）: https://github.com/retroeater/mj-logs/tree/main/guide/00e55663

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00e55663.md

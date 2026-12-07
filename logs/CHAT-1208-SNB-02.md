# CHAT-1208-SNB-02

- 着手日時: 2026-12-08
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: 9630e7c0d1

## 指示

【Claude作成】Claude Code 向け指示：種別 G の直しの残りを直してマージし、連盟プロ以外（区分2）の663人を Haiku 5.5 で回す Chat-Ref: CHAT-1208-SNB-02 マージ: 承認済み（チャットで。条件つき: 下の「止まる条件」の4条件をすべて満たすときだけ。1つでも外れたらマージせずに止まる） 貼る時機: いつでも（CHAT-1208-SNB-01 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1208-snb を続けて使う（CHAT-1208-SNB-01 の実装の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-SNB-01（#724）の判断待ちへの回答。2回目のレビューの残りを直してマージし、区分2（ページに出る連盟プロ以外）の663人を Haiku 5.5 で回して、候補を R_候補 の「候補」タブに書く。
決定（2026-12-08、平野さん）

* 続け方は案A: Haiku 5.5 で区分2（663人、見込み約 $25）を先に回し、当たりの割合を見てから区分1（1,060人）を決める。区分1はこの指示では回さない
* 照合の規則は、試しの後に直した今の形（78af9e6fd7）で確定する: 名前は X の表示名・YouTube のチャンネルの題に必須、麻雀の語は X の表示名か自己紹介のどちらかにあればよい、「連盟」だけは麻雀の語に入れない、note はプロフィールのページだけで照らす
* マージは条件つきで承認する（下の「止まる条件」の4条件をすべて満たすとき）。マージの後、同じ指示で区分2の実行まで進めてよい

前提（チャット側。平野さんの決定ではない）

* 直すのは CHAT-1208-SNB-01 の `## 報告`「判断が必要なこと」の2回目のレビューの残りの (1)〜(5): (1) YouTube の止める状態を HTTP 400 にも広げる (2) note のファンのプロフィールを区別する（ページの題だけで名前を見る案） (3) キーの確かめを候補タブの見出しの書き込みより前へ (4) `MAHJONG_RE` の `簡略化:` に次の一手を足す (5) `X_RESERVED` に compose・login などを足す。(6)（targets の名前が全 SNS 済みで外れたときの表示）は直してもよい。直し方は Code が決める
* 区分2だけを回す手段が今のワークフローの入力に無い（`research-candidates.yml` の入力は kind・targets・limit・model・max_cost など。work/1208-snb の版で確かめた）。区分で絞る入力を足すか、ほかの形にするかは Code が決める（663人の名前を targets に並べる形は避ける）
* 1回の実行の上限は `MAX_COST_LIMIT`（$5）で、Haiku 5.5 の試しの単価（1人 $0.038）なら1回約130人。専用のワークスペースの月の支出上限は $30（docs/notes/research-candidates.md「費用」）。試しで今月すでに使った分を含めて上限に当たりうる
* CHAT-1208-SNB-01 の報告では、未マージの `work/1115-rsc-autowrite`（CHAT-1115-RSC-31）が同じ2ファイルの別の箇所を変えている。こちらを先にマージすれば、衝突は後からマージする側で起きる（この指示では `work/1115-rsc-autowrite` に触らない）
* 試しで照合済みになった5件は、前の規則（53afcbce1c）で判定したもの。採否は平野さんが候補タブで決める（この指示では調べ直さない）

手順

1. CHAT-1208-SNB-01 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1208-SNB-02` を足す。(1)〜(5)（と、直すなら (6)）を直し、区分2だけを回せるようにし、検査を `scripts/tests/` に足す。docs（docs/notes/research-candidates.md・github-actions.md の該当の項）を合わせ、新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は2回まで）
2. 作業ブランチで区分2の dry-run を手動実行し（対象が663人前後か、見込みの費用を見る）、止まる条件の4条件がそろえばマージする
3. マージの後、`cloudflare` で区分2を Haiku 5.5・1回の上限 $5 で、終わるまで続けて実行する（実行済みの人は飛ばす形にする）。1つの run の待機は15分まで。超えたら、その run の番号と、終わっていない人数を記録して止める（チャット側が続きを予約する）。月の支出上限や `MAX_COST_LIMIT` で止まったときも、そこまでで止める

止まる条件

* マージの4条件（1つでも外れたらマージせずに止まり、外れた条件を報告に書く）:
   1. `python3 -m unittest discover -s scripts/tests` がすべて通る
   2. 2回目までのレビューで、直していない指摘が残らない（直さない判断をした指摘は理由を書く。直さずに残すものがあれば止まる）
   3. 作業ブランチでの dry-run の手動実行が success で、対象の人数が 663人 ±10人
   4. `origin/cloudflare` の取り込みで衝突が出ない（docs/decisions・docs/logs の末尾の追記どうしは既定どおり解いてよい）
* SNS ブック、または R_候補 の「候補」以外のタブへの書き込みが差分・実行に出た
* X API・YouTube Data API が認証の失敗・クレジット切れ・レート制限を返した（その後は呼ばず、ここまでの結果で報告する）
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が、変えるファイルの同じ関数・節を変えている（`work/1115-rsc-autowrite` の別の箇所の変更では止まらず、ログに書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には次を表で書く（名前・アカウントはログに書かず数だけ）:
   * 区分2で回した人数・残りの人数、run の番号
   * SNS ごと（X・note・YouTube）の確度（照合済み・未照合・見つからない）の数と、未照合の理由ごとの数
   * 実額と1人あたり、X API・YouTube Data API の呼び出しの数、今月のワークスペースでの実額の合計（分かる範囲で）
   * 区分1（1,060人）を回したときの見込み（区分2の実測の単価から）
* 決定を docs/decisions/ の分野のファイルに足す
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認と作業ブランチ（2026-12-08）

- 同じ Chat-Ref のコミット 0件。0. 指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。CLAUDE.md は origin/cloudflare と同じ
- work/1208-snb: ローカルとリモートが同じ 9630e7c0d1（未マージの作業を続ける指示）。ログを push した後、`origin/cloudflare` が祖先でなかったので `git merge origin/cloudflare`（cde25e3fbc）。
  衝突は docs/decisions/automation.md の末尾の追記どうし（SNB-01 の節と FLT-15〜17 の節）だけで、日付の順に両方を残して解いた（マージの条件4の「既定どおり解いてよい」に当たる）
- CHAT-1208-SNB-01 の状態の末尾に「/ 続き: CHAT-1208-SNB-02」を足した
- 未マージの work/ ブランチ: 変えるファイルを変えているのは `work/1115-rsc-autowrite`（`research_candidates.py` の import・D の関数・`parse_args()`、`research-candidates.yml` の入力の節・D のステップ、検査）と `work/1103-ryo5`（github-actions.md の fetch-x-posts の行。research-candidates の行は変えていない）。
  `parse_args()` とワークフローの入力の節は 1115 と同じ関数・節なので、区分で絞る新しい引数・入力は足さず、既存の入力 `targets` に「区分1」「区分2」と書く形にした（止まる条件「同じ関数・節」を避けるため）。G の部品と `main()` は 1115 が変えていない

### 直し（5aa87991ad）

| 項目 | 直し方 |
|---|---|
| (1) YouTube の止める状態 | HTTP 400 も止める（`YOUTUBE_STOP_ERRORS`）。id・forHandle は形を確かめてから渡すので、400 はキーの問題とみなす |
| (2) note のファンのプロフィール | 名前はページの題（web_fetch の結果の document の title、無ければ本文の最初の行）に必須、麻雀の語は題か本文。自己紹介にだけ名前があるプロフィールは未照合「名前が無い(説明にだけある)」 |
| (3) キーの確かめの位置 | X・YouTube のキーの確かめを、候補タブの見出しの書き込み・Claude の準備より前へ |
| (4) `MAHJONG_RE` | `簡略化:` に次の一手（却下・未照合に出た語を足す・外す）を足した。mahjong は前に英字が無ければ当てる（MahjongSoul）、rmu は前後とも |
| (5) `X_RESERVED` | compose・login・logout・signup・tos・privacy・account・about・download・jobs を足した |
| (6) targets の表示 | 名前の人が全 SNS 済みなら「調べる SNS が残っていない（候補タブに行がある）ので飛ばす」と出し、「対象の一覧に無い」と分けた（`sns_narrow()`） |
| 区分2だけを回す | `targets` に「区分1」「区分2」と書くと、その区分の調べる SNS が残る全員（`SNS_SEGMENTS`）。663人の名前は並べない |

- 検査: `scripts/tests/test_research_candidates.py` に足した（YouTube 400・500、note の題とファン、mahjong の続け書き、X の予約語、空の候補タブでキーが無いとき何も書かないこと、`sns_narrow()` 2件）。
  `python3 -m unittest discover -s scripts/tests` は全件 OK。直す前の `research_candidates.py`（78af9e6fd7 の版）で新しい検査を回すと FAIL 6・ERROR 2
- 文書: docs/notes/research-candidates.md（種別の表の targets、G の照合の note・麻雀の語・予約語・キー・止める状態・dry-run）、docs/notes/github-actions.md（research-candidates の行の G）。ワークフローは、このコミットでは変えていない（targets の説明は下のレビュー (5) で 8c55126973 に直した）

### 作業ブランチの dry-run（run 47869179168、success）

入力: kind G・targets「区分2」・limit 1000・max_cost 5・max_uses 3・dry_run。

- 対象の一覧 1,724人（区分1 1,061人・区分2 663人。SNB-01 の「区分1 1,060人」は表の1行の読み落としで、1,061人が正しい）。候補タブ 857行・見出し一致
- 候補タブの行を除いた対象: 1,704人・3,876件（区分2 653人。試しの区分2 の10人が除かれた）→ 区分2に絞って 653人。マージの条件3（663人 ±10人）: 区分2 663人・調べる 653人で満たす
- 1要求の最大の見込み $0.2050（Haiku 5.5、max_uses 3）


### レビュー（新しい文脈のサブエージェント、2回）

1回目（対象 5aa87991ad の差分。観点: 照合規則が決定の形どおりか・区分2の絞り込み・止める状態・書き込みの順・検査）:

| # | 重さ | 指摘 | 対応 |
|---|---|---|---|
| 1 | 要修正 | targets の名前が全員調べ済みだと `sns_narrow()` が空の名前を返し、`choose()` が全員を選ぶ（費用の危険） | 直した（5cdb85d45f。名前が1つも残らなければ誰も選ばない） |
| 2 | 要修正 | 区分と名前を混ぜると区分全体が選ばれ、表示も誤る | 直した（5cdb85d45f。混ぜたら誰も選ばず、その旨を出す） |
| 3 | 任意 | `AccountCheck` の説明が 403 だけ | 直した（400・403） |
| 4 | 任意 | 400 を一律キーの誤りとみなす | `簡略化:` に上限と次の一手（理由 error.errors[].reason を読む）を書いた |
| 5 | 任意 | ワークフローの targets の説明が区分に触れていない | 直した（8c55126973。説明の1行だけ。1115 が変える saikyo の入力とは別の箇所で、試しのマージで説明の行は衝突しない） |
| 6 | 任意 | note の題に名前を入れたファンのプロフィールが照合済みになる | `簡略化:` に上限（X の表示名と同じ。採用の前に人が見る）を書いた |

- 検査: `SnsNarrowTest` に1件（全員調べ済みの名前・区分と名前の混在で誰も選ばない）。直す前の版で回すと FAIL 2、直した版で全件 OK

2回目（対象 5cdb85d45f の差分。観点: 1回目の直しが正しいか、空の targets・区分だけ・名前が一部残る場合の挙動が変わらないか、検査が直す前に落ちるか）: 指摘なし。
サブエージェントは全件 OK（2,771件）と、直す前の版で FAIL 2 を確かめた。(5) は2回目が「差分の外」として挙げたもので、その後に直した（往復の上限のため、この1行の変更はレビューに出していない）

### マージの前の確かめ

- `origin/cloudflare` を取り込んだ（254e9d0f92）。衝突なし。取り込んだ後も `python3 -m unittest discover -s scripts/tests` は全件 OK
- 未マージの work/ ブランチ: 前と同じく `work/1115-rsc-autowrite` と `work/1103-ryo5`。1115 とこちらの試しのマージ（`git merge-tree`）では、`research-candidates.yml` の冒頭のコメントの行と `research_candidates.py` の import の行が衝突する（どちらも SNB-01 の変更。後からマージする 1115 の側で解く）。1115 は `origin/cloudflare` とも run-daily.yml・check_unused_names.py・docs/decisions/automation.md で衝突している
- 作業ブランチの dry-run（run 47872645712、success、HEAD 254e9d0f92。ワークフローを変えたので、その手動実行も兼ねる）: 対象の一覧 1,723人（前回 1,724人。差は区分1 の側）、区分2 663人、候補タブの行を除いた区分2 653人、候補タブ 857行・見出し一致、1要求の最大の見込み $0.2050


### マージ（dbc0886d81）と区分2の実行（`cloudflare`、Haiku 5.5）

- マージの4条件（テスト全件 OK・レビューで直していない指摘なし・dry-run で区分2 663人・取り込みで衝突なし）を満たしたので、再 fetch と `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめて `git push origin work/1208-snb:cloudflare`（bb17cf32c4..dbc0886d81）
- 入力: kind G・targets「区分2」・model claude-haiku-5-5・max_cost 5・max_uses 3・dry_run 外し。1回目は limit 60 で 14分かかった（1人 約14秒）ので、待ちの上限15分に収めるため2回目から limit 50
- 1回ずつの結果は下の「区分2の実行の結果」

### 区分2の実行の結果

1回ずつ（人 = 調べた人、行 = 候補タブに書いた行。止めた = X API・YouTube Data API・Claude API で止めたか）:

| run | 人 | 行 | 実額 | X API | YouTube API | 止めた |
|---|---|---|---|---|---|---|
| 47872921657 | 60 | 143 | $2.7626 | 14 | 18 | なし |
| 47876032720 | 50 | 120 | $2.4632 | 13 | 12 | なし |
| 47878560062 | 50 | 119 | $2.0157 | 11 | 15 | なし |
| 47880874474 | 50 | 119 | $2.2576 | 9 | 16 | なし |
| 47883265813 | 50 | 124 | $2.5936 | 10 | 10 | なし |
| 47885630675 | 50 | 115 | $2.2811 | 8 | 24 | なし |
| 47888171249 | 50 | 139 | $2.0177 | 5 | 5 | なし |
| 47890224783 | 50 | 149 | $1.9900 | 6 | 4 | なし |
| 47892243024 | 50 | 150 | $1.8138 | 11 | 2 | なし |
| 47894280965 | 50 | 148 | $1.8128 | 8 | 0 | なし |
| 47895976537 | 50 | 149 | $1.8000 | 15 | 5 | なし |
| 47898027715 | 50 | 150 | $1.8263 | 11 | 1 | なし |

- 1回の時間（起動から終わりまで）は 10〜14分。どの回も conclusion success で、X API・YouTube Data API・Claude API の止める状態（認証・クレジット・レート制限・月の上限）は出なかった
- 12回目の run 47899610594（19:13 UTC 起動、limit 50）は、15分たっても queued のままでジョブが作られなかった（その間に動いていた run は無く、直前の毎朝の運行も success で終わっていた）。指示の「1回の待ちが15分を超えたら止まる」に当たるので、ここで止めた。
  取り消しは `HTTP 409 Cannot cancel a workflow run that has not been queued yet` で効かなかった（GitHub の側の滞り。原因はここからは確かめられない）。後で動き出せば、残りの43人を調べて書く（limit 50・上限 $5）
- 合計: 610人・1,625行・実額 $25.6344（1人 $0.0420・1行 $0.0158）。要求 610回、入力 39,750,898・出力 879,401 トークン、Web 検索 1,757回・Web 取得 662回。X API の user lookup 121回（見込み $1.21）、YouTube Data API の channels.list 112回
- 12月の `research-candidates.yml` の手動実行は 17回で、すべてこの指示と CHAT-1208-SNB-01 の G（dry-run 3回を含む）。実額の合計は $27.0556（SNB-01 の試し $1.4212 + この指示 $25.6344）。ANTHROPIC_API_KEY_ONEOFF を使うワークフローは research-candidates.yml だけ（毎朝の D は API を呼ばない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-SNB-03
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-SNB-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし（ページ・生成物は変えていない。Actions の実行で確かめた）
- マージ: 済（dbc0886d81。直し 5cdb85d45f・8c55126973 を含む。4条件は `## 経過`「マージの前の確かめ」）
- issue: #724
- 判断が必要なこと:
  - 区分2 の残り43人: 12回目（run 47899610594）が queued のまま15分を超えたので止めた。この run が後で動けば残りを調べる。動かなければ、もう1回（limit 50、約 $1.8）回すか。12月の残りは月の上限 $30 に対して約 $2.9
  - 区分1 の続け方。区分1 は 1,060人（最新の dry-run。うち試しの10人は候補タブに行がある）、空欄は X 235・note 893・YouTube 1,016 件。区分2 の単価からの見込み: 1人 $0.0420 なら約 $44、1行 $0.0158 なら約 $34（区分1 は1人あたりの空欄が 2.0件で、区分2 の 2.7件より少ない）。時間は 50人ずつ約22回（1回 10〜14分）。
    12月の残りでは足りないので、1月に回すか、月の上限を上げるか
  - 候補タブの見直し: 照合済み 146行・未照合 167行（下の表）。採用・却下と【2】への転記は平野さん
- 区分2 の結果（610人・1,625行）:

| SNS | 照合済み | 未照合 | 見つからない |
|---|---|---|---|
| X | 66 | 58 | 281 |
| note | 38 | 36 | 536 |
| YouTube | 42 | 73 | 495 |

  照合済みの割合: X 16.3%・note 6.2%・YouTube 6.9%（全体 9.0%）

| 未照合の理由 | 件数 |
|---|---|
| YouTube Data API(題・説明): 名前が無い(説明にだけある) | 32 |
| X API(表示名・自己紹介): 麻雀の語が無い | 28 |
| note: プロフィールのページを開いていない(同じ会話の web_fetch に無い) | 27 |
| YouTube Data API(題・説明): 麻雀の語が無い | 25 |
| X API(表示名・自己紹介): 名前が無い | 16 |
| X API: アカウントが無い | 9 |
| YouTube Data API(題・説明): 名前が無い | 8 |
| note(開いたプロフィールの題・本文): 名前が無い(説明にだけある) | 7 |
| YouTube Data API: チャンネルが無い | 5 |
| 【2】のほかの行と同じ ID | 3 |
| ID の形が読めない | 3 |
| note(開いたプロフィールの題・本文): 麻雀の語が無い | 2 |
| X API(表示名・自己紹介): 名前が無い(説明にだけある) | 2 |

- 費用: 実額 $25.6344（1人 $0.0420）、X API 121回（見込み $1.21）、YouTube Data API 112回。12月のワークスペースの合計（Actions の実行のログから）$27.0556。1回ずつの表は `## 経過`「区分2の実行の結果」
- 未確認の項目:
  - run 47899610594 が後で動いて残りの43人を書くか。取り消せなかった（HTTP 409）。平野さんか次のセッションが、この run の状態（Actions の画面）を見れば済む。動けば実額は約 $1.8 で、12月の合計は約 $28.9 になる
  - 12月のワークスペースの支出のうち、Actions の外（コンソールなど）の分。このセッションからは見えない。Anthropic のコンソールの使用量で確かめられる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7ee18d97）: https://github.com/retroeater/mj-logs/tree/main/guide/7ee18d97

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dbc0886d.md

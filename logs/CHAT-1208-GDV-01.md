# CHAT-1208-GDV-01

- 着手日時: 2026-12-08
- 対象issue: #492
- ブランチ: work/1208-gdv
- 着手時HEAD: dbc0886

## 指示

【Claude作成】Claude Code 向け指示：ガイド文書4本（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）を整理し、整理後の全文をログに貼って止まる
Chat-Ref: CHAT-1208-GDV-01
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-gdv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-gdv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
docs/notes/chat-routines.md「レビュー」のとおり、容量制限のある4文書を見直す（古い事実・文書間の重複・冗長・不整合）。規則は変えず、足さない。サイズを減らし、整理後の全文をログに貼って判断待ちで止まる（チャット側が読み比べてからマージの指示を出す）。

### 決定（2026-12-08、平野さん）
- 「文書レビュー」を行う（chat-routines.md「レビュー」）
- docs/handover.md は、未マージの work/1205-top（#101）が同じ文書を変えていても、今回の整理に含めて全部直す（案C）。衝突はトップの公開のマージの側で解く（handover を今回は外す案A、work/1205-top が触らない節だけ直す案B は採らない）

### 決定（過去の決定。docs/decisions/operations.md の CHAT-1115-GDR-03 の節に記録済み）
- handover.md の4章・6章の直し（閉じた #591・#599・#611 の記述、4章の経緯の括弧）は、pro/ の公開（#641）のマージの後に1本の指示で行う → この指示で行う
- CLAUDE.md「作業ログ」節の「ログの節を書き換えるとき」の項は、今のまま CLAUDE.md に残す（`docs/logs/_template.md` への参照だけにしない）

### 前提（チャット側。平野さんの決定ではない）
- サイズ（2026-12-08、mj dbc0886d で `wc -c`）と今回の目安（チャット側の案。届かなくても止まらず、届かなかった理由を報告に書く）:

  | 文書 | 今 | 警告域 / 上限（check-assets.yml） | 目安 |
  | --- | --- | --- | --- |
  | CLAUDE.md | 24,060 | 25,600 / 27,648 | 22,000 以下 |
  | docs/handover.md | 24,078 | 25,600 / 27,648 | 23,000 以下 |
  | docs/notes/chat-side-operations.md | 22,113 | 25,600 / 27,648 | 21,000 以下 |
  | docs/instruction-template.md | 12,214 | 12,288 / 14,336 | 11,000 以下 |

- 人間向けの読みやすさは下がってよい。Claude（チャット側・Code）が読んで同じ動きになるなら、表現を圧縮してよい
- 消してはならないもの: 規則そのもの、issue 番号、止まる条件、決定の内容。括弧内の事例・経緯は `docs/notes/handover-archive-2026.md` に「2026-12-08 の整理で4文書から外した記述（#492）」の節を作って移す。場面限定の手順は `docs/notes/` の当たる文書へ移す（「最終更新」の外した行は移さず消してよい）
- 外した規則を足し戻さない。行を足す・戻す必要が出たら、先に archive の「〜から外した記述」の各節を確かめる
- issue の状態はチャット側が 2026-12-08 に REST で確かめた（閉じた日は UTC の日付で、JST では翌日のことがある。文書に閉じた日を書くなら実物で確かめる）:
  - closed: #13・#20・#82・#219・#367・#378・#454・#591・#599・#611・#613・#570・#575・#530・#549・#536・#542・#557
  - open: #21・#101・#176・#186・#292・#296・#301・#304・#365・#388・#389・#390・#394・#408・#426・#475・#486・#490・#492・#550・#560・#568・#576・#601・#619・#641・#656・#657・#677・#713
- 候補（チャット側が読んで挙げたもの。実物と食い違えば実物に従い、対応表に書く）:
  - docs/handover.md
    - H1 4章「現行サイトに作り込みすぎない」の「構造化データ（#13）」の行: 「#13 は pro/ の公開〈#641〉で閉じる」は古い（#13 は closed）。今の状態だけにし、日付つきの経緯は archive へ
    - H2 同じ節の「選手個別ページ（#219）」「共有ボタン」の行: #219・#82・#530 は closed。結論と参照だけにし、経緯の括弧は archive へ
    - H3 6章の表: `ouka-top.md`「公開は #591」・`jwrc-top.md`「公開は #599」・`wrcr-top.md`「公開は #611」は3件とも closed。`pro-pages.md`「公開は #641」は公開済み（#641 は open のまま。理由は #641 で確かめる〈要確認〉）。`pros-redirect-worker.md` の「平野さんのダッシュボードの作業 P1」が済んだか（要確認）。ほかの行も、済んだことの日付・括弧を外して「開く場面」だけにする
    - H4 5章: 「#378（log/ で実装）・#367 は済」（どちらも closed）、#486 の行の「title の長さは #5 で済んだ」を外す。表の issue は全件 Open/Closed を確かめる
    - H5 2章・3章で CLAUDE.md・docs/notes と重なる記述は参照にする
    - H6 「最終更新」を今回の日付と3行以内にする
    - work/1205-top が書き換える行（「最終更新」の #101 の行、2章「ページ構成」の系統の行、4章の「新サイトの第一弾は index.html（#101）」の段落、6章の `top-page.md` の行）は、トップの切り替えの記述なので中身を変えない（H6 の「最終更新」の更新と、隣の行の直しは行う）
  - CLAUDE.md
    - C1 「Chat-Ref」節の受け取る側の細目のうち、docs/notes/branch-operations.md「Chat-Ref の着手前の確認」と重なる分は参照にする（規則の1行は残す）
    - C2 「作業ログ」節で `docs/logs/_template.md`・branch-operations.md「作業ログの寿命」「マージするとき」と重なる分は参照にする（上の決定の「ログの節を書き換えるとき」の項は残す）
    - C3 括弧内の理由・経緯のうち、規則を守るのに要らないものを archive へ。節をまたいで同じ規則が2回出るもの（テストの行、UA、待機の上限など）は片方を参照にする
    - C4 「CLAUDE.md / handover.md の更新ルール」の最終目標の行（#292・#301 は open）は残す
  - docs/notes/chat-side-operations.md
    - S1 docs/instruction-template.md・docs/notes/chat-routines.md と同じ規則が両方にあるものは、正を1つにして他方を参照にする
    - S2 括弧内の事例・経緯を archive の「docs/notes/chat-side-operations.md から」へ
    - S3 場面限定の手順が残っていれば、「場面ごとに読む文書」の表の文書へ移す
  - docs/instruction-template.md
    - T1 各行の括弧内の理由・事例を archive へ（行の文面と書き方は残す）
    - T2 chat-side-operations.md・chat-routines.md・CLAUDE.md と重なる行は、正を1つにして参照にする
    - T3 コードブロックの雛形（【Claude作成】〜最後の行）の行は消さない。括弧内の注を短くするのはよい
- 変える範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/decisions/・docs/logs/ だけ

## 手順
1. #492 に着手中のコメントを書く（本文・状態・ラベルは変えない）。同じ論点（ガイド文書の整理・容量）の open issue を検索し（クローズ済みも含めて確認）、#492 のほかに進行中のものがあれば止まって報告する。`git branch -r --no-merged origin/cloudflare` で未マージの work/ を確かめ、4文書と `docs/notes/handover-archive-2026.md` を変えているブランチを経過に書く（チャット側が REST で見た限りでは work/1205-top の docs/handover.md だけ〈要確認〉）。
2. 上の候補と、観点 (a) 古い事実 (b) 文書間の重複 (c) 冗長 で自分で見つけたものを直す。経過に対応表（候補 → 確かめた事実 → 処理〈直した・移した先・残した理由〉）を書く。issue の Open/Closed は実物で確かめる。移した記述は移した先で読めることを確かめる。4文書の前後のサイズ（`wc -c`、作業ブランチの上で）を表にする。
3. 整理後の4文書の全文をログの `## 経過` に貼り（文書ごとに見出しを付ける）、判断待ちで止まる。`docs/notes/handover-archive-2026.md` に足した節も全文を貼る。

## 止まる条件
- 0章の確認が一致しない、#492 にほかのセッションの着手中のコメントがある、同じ論点の進行中の issue がある
- 規則そのもの・issue 番号・止まる条件・決定の内容を消さないと目安に届かない（消さずに、届いたところまでで手順3へ進み、報告に書く。これは止まらない）
- 候補を直すのに、規則の意味を変える・新しい規則を足す必要がある（その候補だけ外して進め、「判断が必要なこと」に書く）
- 文書どうしが矛盾していて、どちらが正か判断が要る（その箇所は直さず「判断が必要なこと」に書き、ほかは進める）
- 範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告に書く
- 未マージの work/ ブランチとの重なり: work/1205-top の docs/handover.md は決定のとおり止まらない。ほかの未マージの work/ ブランチが4文書か archive の同じ行・節を変えているときは、重なる文書だけ外して進め（外したものと理由を報告に書く）、全部が重なるときだけ止まる
- check-assets.yml の検査で4文書のどれかが上限を超えた

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（「判断が必要なこと」に、外した候補・残した矛盾・目安に届かなかった文書を書く）
- マージは冒頭の「マージ:」の行のとおり（マージしない。チャット側が全文を読み比べ、別の指示でマージする）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-GDV-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-08）

- 0章: ログの「指示」欄の最後の行は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 同じ Chat-Ref のコミット: なし。`GDV` の重複（全ブランチのコミット・`docs/logs/CHAT-*-GDV-*.md` の追加履歴、unshallow の後）: なし
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0章ゲート: 指示はドキュメントのみ（実装を含まない）
- 指示文の issue: #492 は open
- 作業ブランチ: `origin/work/1208-gdv` もローカルも無かったので `git checkout -b work/1208-gdv origin/cloudflare`（着手時 HEAD dbc0886。指示文のサイズの基準の dbc0886d と同じ）
- 起動時に読み込んだ CLAUDE.md は origin/cloudflare の版と一致

### 手順1（2026-12-08）

- #492 に着手中のコメントを書いた（本文・状態・ラベルは変えていない）。それまでの最後の着手中（work/1115-gdr）は完了のコメントが続いており、ほかのセッションの着手中は無い
- 同じ論点の issue の検索（REST の search/issues、「ガイド文書」「容量」「CLAUDE.md サイズ」「handover.md 整理」「chat-side-operations」、クローズ済みも含む）:
  - open: #492（この指示）・#301（Skill への切り出しの検討。コメント無し）・#292（規約の集約。コメント無し）・#565（文書参照の検査のテスト。最後のコメントは 2026-11-13）・#433（cloudflare.md の整理。最後のコメントは 2026-09-29）・#419（ブランチの運用の提案）。いずれも着手中のコメントが無く、4文書の整理を進めているものではない → 止まらない
  - closed: #297・#336・#421・#187・#200（過去の整理・上限の issue）
- 未マージの work/（`git branch -r --no-merged origin/cloudflare`）が4文書と `docs/notes/handover-archive-2026.md` を変えているか（三点の diff）:

  | ブランチ | 4文書・archive | 最後のコミット |
  | --- | --- | --- |
  | work/1103-ryo5 | なし | 2026-11-03 |
  | work/1115-rsc-autowrite | なし | 2026-12-01 |
  | work/1130-prp-pre | なし（ログと決定だけ） | 2026-11-30 |
  | work/1204-prp-nenpyo | なし | 2026-12-04 |
  | work/1205-top | **docs/handover.md**（「最終更新」に #101 の行を足し 2章の canonical の行を外す・2章「ページ構成」の系統の行・4章「新サイトの第一弾」の段落・6章 `top-page.md` の行） | 2026-12-06 |
  | work/1208-map | なし | 2026-12-07 |
  | work/1208-snb | なし（ログと決定だけ） | 2026-12-07 |
  | work/1208-top | なし | 2026-12-07 |

  チャット側の見立て（work/1205-top の docs/handover.md だけ）と一致。work/1205-top は決定（案C）のとおり止まらない
- 移す先の候補の docs/notes で未マージのブランチが変えているもの: work/1103-ryo5・work/1208-map（github-actions.md）、work/1204-prp-nenpyo・work/1205-top（pro-pages.md ほか）、work/1208-top（design.md・top-page.md）。移す先はこれらを避ける
- 4文書が持つ issue 番号の Open/Closed は REST で全件引いた（下の対応表で使う）。チャット側の一覧と食い違いなし。追加で確かめたもの: #5・#84・#97・#103・#298・#366・#409・#502・#504・#519・#594・#598・#639・#640 は closed、#170・#289・#419・#506・#514・#628 は open
- #641 が open のままの理由: 公開（2026-12-05）の後の告知の期間が続いている（2026-12-07 の CHAT-1208-PRP-125 のコメント: X への投稿は 2026-12-08 の予定、投稿の URL の記録と後片付けは投稿の後に別の指示）
- `pros-redirect-worker.md` の P1: 「P1 の結果（2026-12-05）」の節があり、済んでいる

### 手順2: 整理（2026-12-08）

コミット 75664c9c1b（docs: ガイド4文書の古い事実・重複・冗長を整理する）。外した記述は `docs/notes/handover-archive-2026.md`「2026-12-08 の整理で4文書から外した記述（#492）」（「docs/notes/chat-side-operations.md から」の下、前回の 2026-11-13 の節の次）に置き、移した先で読めることを確かめた。
場面限定の手順1件（未完了の一覧の日付つきの行の書き方）を `docs/notes/chat-routines.md`「期日とカレンダー」の末尾に移した（chat-routines.md は未マージの work/ のどれも変えていない）。
archive の「〜から外した記述」の各節（2026-10-10・10-12・10-14・10-16・10-20・11-13）を読み、前に外した行を足し戻していないことを確かめた（今回は行を足していない。chat-routines.md への1項は移しただけ）。

#### 対応表

| 候補 | 確かめた事実 | 処理 |
| --- | --- | --- |
| H1 構造化データ（#13） | #13 は closed（2026-12-04 UTC）。本文は「#13 は pro/ の公開〈#641〉で閉じる」のまま | 今の状態だけにした（BreadcrumbList と WebSite は現行サイト、Person は pro/ の個別ページ、ItemList は足さない）。ページの列挙・日付・「閉じる」は archive |
| H2 選手個別ページ（#219）・共有ボタン | #219（2026-12-04 UTC）・#82（2026-12-04 UTC）・#530（2026-12-05 UTC）は closed。#409・#549 も closed | 結論と参照だけにした（作って公開した〈#641〉、共有はどこにも置かない、共通の部品も消した〈#409・#82・#530〉、books/ は旧実装のまま）。日付・部品のファイル名・#549 の経緯は archive |
| H3 6章の表 | #591・#599・#611 は closed。#641 は open（公開は 2026-12-05、告知の期間が続く。2026-12-07 のコメントで X への投稿は 12-08、投稿の URL の記録と後片付けは別の指示）。P1 は済（`pros-redirect-worker.md`「P1 の結果（2026-12-05）」） | `ouka-top`・`jwrc-top`・`wrcr-top`・`pro-pages` の「公開は #NNN」を番号の並びにした（「#519・#591」など）。`pros-redirect-worker` の「平野さんのダッシュボードの作業 P1」を外した。`video-mtsuku`・`video-exam` の公開日、`session-network`・`branch-operations` の「Codespace の旧記録は…へ移した」を外した。`video-study`（#576 は open）と `ryoei-world`（#656 は open）の「公開は」は未公開なので残した。`top-page.md` の行は work/1205-top が変えるので変えていない |
| H4 5章 | 表の issue は全件 open（#486・#550・#390・#426・#186・#408・#490・#475・#388・#389・#365）。#378（2026-11-04 UTC）・#367（2026-11-01 UTC）・#5（2026-10-30 UTC）は closed | 「#378（log/ で実装）・#367 は済」と #486 の行の「（title の長さは #5 で済んだ）」を外した。同じ行の「決定は `docs/decisions/features.md`」は5章の冒頭（次の会話の順番）と重なるので外した |
| H5 2章・3章の重なり | `assets.directory` は CLAUDE.md「構成」、`regenerate.py` の生成は CLAUDE.md「メンテナンス用スクリプト（scripts/）」、新サイト送りの手順は CLAUDE.md「新サイト送りの issue（親 #296）」、skill と hook は CLAUDE.md「構成」と `docs/notes/skills.md` にある。`_redirects`・`html_handling`・canonical・`_headers` は同じ cloudflare.md の節を2回指していた | 参照にまとめた（2章「配信」の2段落を1行に、「データの流れ」の `regenerate.py` の文を削除、3章「skill と hook」を1行に、新サイト送りの手順を CLAUDE.md への参照に） |
| H6 最終更新 | — | 2026-12-08 と3行にした（前の3行は archive の節に1行で残した。消してもよい行） |
| work/1205-top の行 | 2章「ページ構成」の系統の行・4章「新サイトの第一弾は index.html（#101）」の段落・6章 `top-page.md` の行 | 中身を変えていない。「最終更新」は H6 のとおり書き換えた（work/1205-top の「最終更新」の追加の行とは、トップの公開のマージの側で衝突を解く。決定の案C） |
| C1 Chat-Ref の着手前の確認 | CLAUDE.md の行はすでに「5点＋細目は branch-operations.md」の参照の形。5点目「洗い出させる対象と差分の範囲（止まる条件）の食い違い」は branch-operations.md に無く、CLAUDE.md が正 | 着手前の確認の行は残した。同じ節の理由の括弧（規則を足す指示の表の理由、実行しない判断の理由）を archive へ |
| C2 作業ログ | `_template.md` は「規則〈1指示1ファイル・先行push・報告を末尾・項目を省かない〉は CLAUDE.md が正」とし、最終報告の例外は `_template.md`「ターミナルへ返す最終報告」が正。マージしない指示のログの細目と「承認の行が無いドキュメントのみの変更」の扱いは branch-operations.md「マージするとき」 | 正が CLAUDE.md のもの（先行push・報告を末尾・項目を省かない）は残し、理由と `_template.md`・branch-operations.md にある細目（最終報告の例外の括弧、「10項目」の数、〈docs/logs と…〉、〈承認の行が無い…〉）を外して参照にした。「ログの節を書き換えるとき」の項は決定どおりそのまま |
| C3 理由・経緯、節をまたぐ重複 | テストの行（「判断・作業の原則」）はコード規約から参照済み。UA・待機の上限は CLAUDE.md に1回だけ（chat-side-operations.md は参照）。`llms.txt` の手書きは「構成」と「更新ルール」の2回 | 理由の括弧を archive へ（UA・check-runs・ガイド文とコード・issue の着手中・中断・抽象化・センサー化・Chat-Ref の出典）。「更新ルール」の `llms.txt` の「（手書き、#161）」を外した（#161 は「構成」に残る） |
| C4 最終目標の行 | #292・#301 は open | 残した |
| S1 chat-routines.md・instruction-template.md との重複 | instruction-template.md の冒頭が chat-side-operations.md の節の名前を並べて正を指していた。chat-side-operations.md の UA の行は CLAUDE.md の参照。chat-routines.md「指示の種類ごとの確かめ」の「決定を含む指示は範囲に docs/decisions を入れる」と instruction-template.md の範囲の行は同じ趣旨 | instruction-template.md の冒頭を短い列挙にした。UA の行を縮めた。docs/decisions の範囲は、chat-routines.md 側が「マージ:」の行に範囲を書く場面の手順、instruction-template.md 側が範囲の書き方の行で、どちらも消すと場面の文書か雛形の一方から読めなくなるため残した（instruction-template.md の理由の括弧だけ縮めた） |
| S2 括弧内の事例・経緯 | — | 14か所の理由の括弧を archive へ（archive の節の chat-side-operations.md の項） |
| S3 場面限定の手順 | 「Claude Code とのやり取り」の未完了の一覧の日付つきの行の書き方（カレンダーの件名で書く・その日に前後の月まで読む）は、予定の読み方で「期日とカレンダー」の場面 | `docs/notes/chat-routines.md`「期日とカレンダー」へ移し、元の場所は参照にした。「確認用 URL」の節はプレビューの場面だが、移す先の cloudflare.md を未マージの work/1205-top が変えているので移していない |
| T1 括弧内の理由・事例 | — | 15か所の理由の括弧を archive へ。行の文面と書き方は残した |
| T2 重複 | 「作業ブランチ」の行の `<識別子>` の作り方は CLAUDE.md「ブランチ運用」と同じ。チャット側は CLAUDE.md を毎回は読まない | 1文に縮めて残した（`work/SNU` にしないの注は archive）。0章の注の「前の指示を待つ…」は冒頭の「貼る時機」の箇条と重なるので縮めた |
| T3 雛形のコードブロック | — | 行は消していない。0章の注と「前提」の欄の注を短くした |
| 自分で見つけた (a) | handover 1章「経緯」の「50件以上の改善」と日付の書き方、2章の旧環境の無効化の日付、6章冒頭の「完了済み作業の実装記録…」（冒頭と CLAUDE.md にある） | 縮めた・外した（archive） |
| 自分で見つけた (b) | handover 6章の「`ls docs/notes/` にあって載っていないものは、開く場面を1行で足す」は `scripts/tests/test_handover_notes_table.py` が確かめる（CLAUDE.md「テスト・hook・ワークフローで確かめるようにした規則は…参照だけ残す」） | テストへの参照にした（「足すときは開く場面を1行で」は残した） |
| 自分で見つけた (c) | handover 0章の CLAUDE.md を読み直す理由、3章「タスク管理」の close して残す理由 | archive へ |

#### サイズ（`wc -c`、work/1208-gdv の上で）

| 文書 | 前（dbc0886） | 後（75664c9c1b） | 増減 | 目安 | 警告域 / 上限 |
| --- | --- | --- | --- | --- | --- |
| CLAUDE.md | 24,060 | 22,672 | −1,388 | 22,000 以下（届かず） | 25,600 / 27,648 |
| docs/handover.md | 24,078 | 22,360 | −1,718 | 23,000 以下 | 25,600 / 27,648 |
| docs/notes/chat-side-operations.md | 22,113 | 20,988 | −1,125 | 21,000 以下 | 25,600 / 27,648 |
| docs/instruction-template.md | 12,214 | 10,545 | −1,669 | 11,000 以下 | 12,288 / 14,336 |

ほかに変えた文書: `docs/notes/chat-routines.md`（+1項、35,455 → 35,891。上限なし）、`docs/notes/handover-archive-2026.md`（節を1つ追加。上限なし）。

CLAUDE.md が目安に届かなかった理由: 残りは規則の本文と参照先の文書名・節名、issue 番号で、理由・経緯の括弧はほぼ外した。さらに減らすには規則の文（禁止事項・ブランチ運用・作業ログ）を docs/notes/ への参照だけにする必要があり、「規則そのものを消さない」「CLAUDE.md を入口にする」に当たるため止めた。

#### 検証

- `python3 -m unittest discover -s scripts/tests`: 2771 件 OK（`test_handover_notes_table.py` を含む）
- 75664c9c1b の check-run: `check`（check-assets.yml、run 47881489476）success。ガイド文書のサイズの段の出力は CLAUDE.md 22672・docs/handover.md 22360・docs/notes/chat-side-operations.md 20988・docs/instruction-template.md 10545 bytes で、警告・失敗なし（chat-side-operations.md の純増の段も警告なし）。`Workers Builds: mj` も success（作業ブランチのビルド）
- 移した記述: archive の新しい節（1041 行目から）と chat-routines.md「期日とカレンダー」の末尾の項で読めることを `grep` で確かめた
- 参照先の見出しが実在すること: CLAUDE.md「構成」「方針」「メンテナンス用スクリプト（scripts/）」「新サイト送りの issue（親 #296）」、chat-routines.md「期日とカレンダー」、chat-side-operations.md「Claude Code とのやり取り」、`scripts/tests/test_handover_notes_table.py`
- 見出しは4文書とも変えていない（スクリプト・hook・ワークフローが CLAUDE.md「禁止事項」「ブランチ運用」「コミットのルール」「作業ログ」などを名指ししている）

#### 範囲の外の食い違い（直していない）

- `scripts/cleanup_logs.py` の 17 行目（docstring）と 393 行目（#357 の通知に書く文）、`.github/workflows/cleanup-logs.yml` の 11 行目（コメント）が「CLAUDE.md「作業ログ」節「ログの寿命」」を指すが、CLAUDE.md「作業ログ」節に「ログの寿命」の項は無い（寿命は docs/notes/branch-operations.md「作業ログの寿命」。今回の整理より前から）

#### 文書どうしの食い違い（直していない）

- CLAUDE.md「作業ログ」の「ログの push が済むまで他の作業（読み込み・計測・編集・ブランチ操作）を始めない」と、雛形の共通手順（instruction-template.md・CLAUDE.md の指示文）の「識別子確認 → work/<識別子> を用意 → ログ先行push」の順（ログを push する前に作業ブランチを用意する）。実際は後者の順で進めた

### 手順3: 整理後の全文（75664c9c1b）

各文書をそのまま4つ以上のバッククォートの囲みに入れた（文書中のコードブロックを壊さないため）。

#### CLAUDE.md

````markdown
# CLAUDE.md

# ryoei.pro

## 概要

日本プロ麻雀連盟の選手データベースを含む個人サイト。

### 引き継ぎ

経緯・現状・次にやることは docs/handover.md（文脈が要るときはまず読む）。
**起動時に読み込んだこのファイルは古いことがある**（確かめ方: docs/notes/cloud-sessions.md「起動時に読み込んだ CLAUDE.md が古くないか確かめる」）。

### 構成
- 静的HTML。ビルド工程なし。ページの一覧はdocs/notes/static-generation.md「ページの一覧」（件数の正は`python3 scripts/regenerate.py --list`）
- `llms.txt`（AIクローラー向けのページ索引）は手書き（生成スクリプトなし、#161）
- Cloudflare Workersの静的アセットとして配信（`wrangler.jsonc`、assets.directory は `./`）
- **本番反映は Cloudflare Workers Builds（ダッシュボードのGit連携）が `cloudflare` への push を検知して行う**（`chore: regenerate ...` も。
  Actionsにデプロイのジョブは無い、#169。docs/notes/cloudflare.md「本番反映（デプロイ）の仕組み」）
- Bootstrap 5.3.8 をローカル配信（assets/vendor）。CDNは使わない
- ページ本体（例: `resource_dictionary.html`）とロジック（同名の `.js`）は分ける。ページ末尾で navbar.js を読み込んで共通ナビを描画する
- **手書きHTMLを新規に追加する前に**docs/notes/static-generation.md「navbar.js と検索欄」を読む（hrefはルート相対〈#162〉、`data-search="off"`〈#163〉）
- skill（`.claude/skills/`）と git の hook（`.claude/hooks/`）の導入・入れ直し、claude.ai のアカウントの plugin の扱いはdocs/notes/skills.md

### データの流れ
- 選手データ・成績データはすべてGoogleスプレッドシートが正本。ビルド時生成のページは`scripts/generate_<ページ名>.py`が読んで焼き込む
  （型ごとのページと仕組みはdocs/notes/static-generation.md「ページの一覧」「現行の仕組み」）
- 選手のプロフィール画像はX(pbs.twimg.com)など外部ドメインに依存し、リンク切れしやすい

### メンテナンス用スクリプト（scripts/）
- `scripts/`は`.assetsignore`で公開対象外。説明・使い方はdocs/notes/static-generation.md「メンテナンス用スクリプトの詳細」
- ページの再生成は`python3 scripts/regenerate.py <ページ名>`（`all`で全ページ、`--list`で対象一覧、`--changed`で変更ファイルから判定）

## 方針

### 応答について
- 日本語で応答すること

### 判断・作業の原則
- **セッションから到達できない領域（Cloudflareダッシュボード、ブラウザでの本番の見え方など）の状態を、到達できないことを根拠に「無い」と結論づけない。**
  確かめられる手段（check-runs、issueの検索など）を試し、残りは平野さんに確認する（#169）。平野さんの目視申告値は
  「申告値ではこうなっている。ここからは検証できない」と書く（#312）。文書の「できない」を実測の代わりにしない
- **ガイド文（CLAUDE.md・docs/handover.md・docs/notes/）と既存のコードが食い違ったら、既存のコードの形に従う**（動いているコードを記述に合わせて書き換えない）。
  見つけた食い違いは、同じ指示で直せる記述（docs のみ）は成果物と別のコミットで直し、残りは `## 報告` の「判断が必要なこと」に列挙する。指示文の前提との食い違いは「Chat-Ref」節のとおり止まる
- **check-runsの成功だけで「本番反映を確認した」と報告しない**（確認できる範囲は docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」）
- **修正の検証は、先に「修正前のコードでも通らないか」を確かめる**（#310）。実データに依存する検証は、実施時点で前提を確かめる
- **コード・生成物・ワークフロー・配信設定を変えた指示では、最終報告の前に新しい文脈のサブエージェントに差分をレビューさせる**（往復は2回まで。対象・観点・結果と検証の証跡の書き方は docs/notes/self-review.md）
- 外部ドメインへの依存を増やさない（CSP〈`_headers`〉の許可を足すことになるため）
- 本番へまとめて要求を送るとき（一括取得・HEAD の確かめ・Playwright での巡回）は UA に `mj-internal` を含める（#568）
- `.assetsignore` に開発用ファイルを列挙。公開対象を増やさない。新しいディレクトリ・ファイルは公開してよいか確認し、公開しないものは追加する（#133）
- 外部の状態を待つ待機は上限15分（超えたら状態を書き「未確認の項目」に回して進む。自分のコマンドの実行は対象外）。共有の定数・関数を変えるときは参照を洗い出し、
  マージ前に全ページを再生成して差分を確かめる（docs/notes/github-actions.md「ワークフローを手動実行するとき」、docs/notes/static-generation.md「生成スクリプトの構成」）
- ビルド・lint の自動化コマンドはなし（HTML/JS はブラウザで確かめる）。テストは`scripts/tests/`（標準ライブラリと requests）を`python3 -m unittest discover -s scripts/tests`で回す（CI は docs/notes/github-actions.md「共通の部品」）。
  `workers/<名前>/test/`は check-assets（`workers/`を変えた作業ブランチへの push）と毎朝の run-daily が回す（#713）

### 禁止事項（理由は参照先）
- `gh-pages` ブランチに触らない（docs/handover.md「gh-pages ブランチは触らない」）
- `CLOUDFLARE_API_TOKEN` をGitHub Secretに登録しない。到達できても `wrangler deploy` しない（二重デプロイ。docs/notes/cloudflare.md「本番反映（デプロイ）の仕組み」）
- `_redirects` 先頭の `/  /index.html  200` を消さない（トップページが404になる。docs/notes/cloudflare.md「配信設定: html_handling・_redirects・canonical・_headers」）
- `wrangler dev` は必ず `npx wrangler dev --port 8789 --ip 127.0.0.1 --persist-to /tmp/wrangler-state` で起動する（素だと無限リロード。docs/notes/cloudflare.md「ローカル確認（wrangler dev）」）
- assets/vendor 配下に `sourceMappingURL` コメントを残さない（#99）。更新時はファイルのパスを変える（30日キャッシュ、#92）
- sitemap の lastmod を手で書き換えない（`scripts/update_sitemap_lastmod.py --from-git`が導出する。docs/notes/sitemap-lastmod.md、#265）
- `git stash`・`reset --hard`・`clean`・`checkout .` は mj-git-guard が止める（docs/notes/skills.md「git の hook」。戻し方は docs/notes/branch-operations.md「未コミットの変更を戻すとき」）

## ブランチ運用

複数セッションが並行編集するため、セッションごとに作業ブランチを分ける（#198）。場面ごとの手順はdocs/notes/branch-operations.md。
**チャット側の指示文がこの節と食い違う（`cloudflare`上での直接作業など古い前提を含む）ときは、指示文には従わずこの節に従うこと**（#205）。

- **`cloudflare`: 統合・デプロイ専用。セッションはここへ直接pushしない**（マージ＝本番反映）
- **`work/<識別子>`: セッションの作業ブランチ。** 識別子は Chat-Ref から取る（`CHAT-0913-QMX-02`なら`work/0913-qmx`）。指示文に指定が無くても切る。
  複数issueを1ブランチで扱ってよいが、作業に関係しない独立した変更（ルール追記・ドキュメントのみの修正等）は別ブランチに分ける
- **Code はクラウドセッションで実行する。ブランチの用意・`gh` の代わり（GitHub MCP）などの手順はdocs/notes/cloud-sessions.md**
- **成果物の`cloudflare`へのマージは、指示文に「マージ: 承認済み（チャットで）」があるときだけ行う。** 無ければ完了を報告し、判断待ちで止まる。
  承認は処理中に求めない。ドキュメントのみの変更は承認の行が無くてもマージしてよい。承認済みでも、確認が1つでも通らない・止まる条件に当たった・
  前提が崩れたときはマージせずに報告する（細目は docs/notes/branch-operations.md「マージするとき」）
- **マージは`git push origin <作業ブランチ>:cloudflare`で行い、push直前に再fetchして`git merge-base --is-ancestor origin/cloudflare HEAD`を確かめる**（docs/notes/branch-operations.md「マージするとき」）
- **`.github/workflows/`を追加・変更する作業では、着手時にdocs/notes/github-actions.md「ワークフローを変更したとき」を読み、マージ前に作業ブランチで手動実行して確かめる。実行できなければ報告して判断を仰ぐ**
- 長期間マージされないブランチは、定期的に`cloudflare`を取り込んで乖離を小さく保つ
- **`origin/cloudflare`の取り込みで衝突したら、docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」に従う**（そこに挙げた衝突のほかは止まる）
- リモートのブランチは削除しない（消す push は mj-git-guard が止める。マージ済みの `work/*` は `cleanup-branches.yml` が消す。docs/notes/branch-operations.md「ブランチを削除するとき」）
- **このブランチ運用ルールに反した作業（自他を問わない）は#176にコメントで記録する**（記録対象と書式は#176の「スコープ変更」節）

## Chat-Ref

チャット（claude.ai）で作った指示文に付く識別子（`CHAT-MMDD-XXX-nn`: 発行日・チャットセッション識別子・連番）。新しい識別子は英大文字3文字。
既存の2文字の識別子も有効で、重ねない（#474）。チャット側の規則はdocs/notes/chat-side-operations.md。

受け取る側（Claude Code）:

- **着手前の確認**: 同じ Chat-Ref のコミット／`XXX` の重複（最初の指示）／0章ゲート（実装を含む指示、#265・#336）／指示文の issue の state／洗い出させる対象と差分の範囲（止まる条件）の食い違いの5点。当たれば着手せず報告して止まる（細目は docs/notes/branch-operations.md「Chat-Ref の着手前の確認」）
- **指示文に書かれた事実はチャット側が会話の記憶から書いたもので、誤っていることがある**（#319）。前提と実物が食い違ったら、指示に合わせて手を入れず、中断して報告する
- **指示文の記述同士が食い違ったときは、個別の指定より前提・ルールの側を優先し、その旨を報告する**
- **ガイド文（CLAUDE.md・handover.md・docs/notes/ のチャット側の文書）に規則を足す指示に「知見 → 選んだ層 → 理由」の表が無ければ、着手せず報告して止まる**（#492）
- **着手時に、指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順、docs/instruction-template.md）の欠けを確かめ、欠けた行の名前を止まらずにログの経過と `## 報告` の「判断が必要なこと」に書く**
- **実行しない判断をした指示も、その旨を平野さんに伝える**
- **コミットメッセージの末尾にはトレーラをこの並びで入れる**（`Chat-Ref`はChat-Refを含む指示のときだけ。`Claude-Session`は常に付ける。
  **モデル名は例を写さず、実際に動作しているもの**）:

  ```
  Chat-Ref: CHAT-MMDD-XXX-nn
  Co-Authored-By: <モデル名> <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_<ID>
  ```
- **コミットを伴わない指示（issueの起票・編集のみ、確認のみ）では、関係するissueのコメント末尾に`Chat-Ref:`行を書く**
- 撤回されたChat-Refの番号は欠番とし、再利用しない

## 作業ログ

指示1件ごとの経過と報告を残す。書き方・最終報告の形は`docs/logs/_template.md`、寿命はdocs/notes/branch-operations.md「作業ログの寿命」。
`docs/logs/`は公開されないが、push したログとガイド文書は public の`retroeater/mj-logs`に写る（仕組みは docs/notes/scheduler-worker.md、#440・#298）。
**ログに人の個人情報（氏名と結びついた属性など）・鍵やトークンの値・非公開の URL（Claude Code のセッション URL は可）を書かない。**
プレビューの URL（Workers Builds の別名 URL など）も非公開として扱い、ターミナルへの最終報告にだけ書く。

- **1指示につき1ファイル。パスは`docs/logs/<Chat-Ref>.md`**
- **ログのpushは、調査・計測・実装より先に行う最初の手順とする。** Chat-Refの重複確認の直後に、ヘッダと`## 指示`だけのログを
  単独でコミットしてpushし、それが済むまで他の作業（読み込み・計測・編集・ブランチ操作）を始めない（issueの着手コメントだけは同時でよい）。
  以降は節目ごとに追記してpushし、完了時に仕上げてpushする
- 構成は ヘッダ・`## 指示`〈貼られた指示文をそのまま〉・`## 経過`〈詳細はすべてここ〉・`## 報告`（`_template.md`をコピー）。
  **`## 報告`はログの末尾に置き、作業の最後に更新してpushする。項目を省かず、該当が無ければ「なし」と書く**（チャット側はこの節だけを読む。書き方は`_template.md`）
- **ログの節を書き換えるときは、`## 指示`欄より後ろの見出しを相手にし（`## 報告`はファイルの最後の一致）、push 前に`## 指示`欄が変わっていないことを確かめる**（理由は`_template.md`）
- ログは作業ブランチにpushし、成果物と別のコミットにする。`cloudflare`へは指示の最後のマージで成果物と一緒に入れ、**マージの結果を書いた最終ログも docs/logs のみの追いのpushで入れる。マージしない指示も、差がログと決定だけなら状態に関わらず最後のログ（と決定）を同じ手順で入れる**（手順は docs/notes/branch-operations.md「マージするとき」）
- 後の指示で使うスクリプト・中間データの置き場所は docs/notes/cloud-sessions.md「作業ファイルの置き場所」（scratchpad とコンテナは消える）
- **ターミナルへ返す最終報告は`_template.md`「ターミナルへ返す最終報告」の形**（例外もそこ）
- **指示の完了時（完了・判断待ち・中断の最後の push）に、その指示の「決定」節と作業中の平野さんの回答（grill を含む）を
  `docs/decisions/<分野>.md` に足す**（ログと同じコミットでよい。マージする指示ではマージより前のコミットに入れる。書き方は`docs/decisions/README.md`）

## issueの着手ルール
- **issueに着手したら、コードを触る前にそのissueへ「着手中」のコメントを残す**。
  セッションのURL（`Claude-Session` と同じ。取得できなければ Chat-Ref の `XXX`）を含める
- **着手する前に、そのissueに他セッションの着手中コメントが無いか確認する。** あれば着手せず、ユーザーに確認する（#157）
- **issueを新規作成する前に、同じ主題のissueをクローズ済みも含めて検索する**（`gh issue list --state all --search "<キーワード>"`）。
  **issue の起票やページ・機能を作る指示では、着手の前に同じ目的の issue と未マージの `work/` ブランチ（`git branch -r --no-merged origin/cloudflare` の各ブランチの
  コミットの件名とログ。ログと決定だけが未マージのものは除く）を確かめ、見つかったら作る前に止まって報告する**（除くものは docs/notes/branch-operations.md「ログと決定だけが未マージのブランチ」）
- **作業を中断・放棄したときも、その旨をコメントに残す**
- **issueをクローズするときは「状況:」ラベル（待ち/対応中/保留）を外す**（#112）
- タスク管理は docs/handover.md「タスク管理」（期日はカレンダー「ryoei.pro」）

## 新サイト送りの issue（親 #296）
- **issue を新サイト送りにする・取り消す前に #296 の本文「新サイト送りにするとき・やめるとき」を読む。**
  コメント「親: #296」と sub-issue の登録は片方だけにしない

## コード規約
- 着手中のissueと無関係なコードは触らない。自分が書いた・変更した箇所以外にコメントを足さない。変更行数は最小にする
- 書く前に、既存の形（同じ型のページ・`scripts/`の共通関数・定数・生成の仕組み）で足りるか確かめ、あれば使う。
  実装が1つだけの抽象化・「後のため」の雛形・変わらない値の設定化は作らない
- 新しい依存（npm・pipのパッケージ、CDN、外部API、新しいワークフロー）は足さない。要るときは足さずに止まって報告する（判断は平野さん）
- 上限を分かって選んだ簡略化（素朴な走査・固定値・一部の場合だけの対応など）には、`簡略化:`のコメントで上限と次の一手を1行残す
  （`grep 簡略化:`で台帳にするため語を変えない）
- 分岐・ループ・解析（文字列・日付・HTMLの読み取り）・金銭・セキュリティに関わるロジックを足す・変えるときは、検査を1本残す
  （置き場所と実行は「判断・作業の原則」のテストの行）。自明な一行には要らない
- 繰り返し使う値・意味のある値（列番号、画像サイズ、URL、閾値）は定数にする。一度きりで自明な値はインラインでよい
- ネストを深くしない。早期return / continueを使う
- JSのif文は1行でも必ず`{}`を付ける
- コメントは「何を・なぜ」を短く。「どうやって」はコードに語らせる
- 人が読む文章（コメント、コミットメッセージ、応答）は最小限の語数で。賞賛・相槌は不要
- スプレッドシートのファイルは「スプレッドシート」、タブは「シート」と書く。ほかの語（ワークフロー・定期実行・本実行など）も docs/notes/glossary.md に従う（新しく書く文から）

## コミットのルール
- コミット前に `git status` / `git diff --stat` を確認し、**着手中のissueと無関係なファイル・ハンクを含めない。**
  複数の変更が混ざっていたらissueごとに分けてコミットする（#157）
- コミットメッセージ: 件名は50字目安（72字上限）・命令形・末尾ピリオドなし、空行を挟んで本文に「何を・なぜ」。
  既存の`chore:`等の接頭辞形式を維持し、トレーラは「Chat-Ref」節のとおり入れる
- 閉じるキーワード＋`#番号`は、hook が見ない経路（GitHub MCP のコミット・PR の本文）でも書かない（Bash の git は mj-git-guard が止める。docs/notes/skills.md「git の hook（mj-git-guard）」、#556）。issue を閉じるのは `gh issue close`
- **文章（ログ・issue本文・コメント・コミットメッセージ）をシェル経由で書かない**（`$`・バッククォートが展開される）。ファイルは Write / Edit、
  コミットメッセージは `git commit -F - <<'EOF'`（引用符付き）。渡し方の細目は docs/notes/branch-operations.md「文章をコマンドに渡すとき」

## CLAUDE.md / handover.md の更新ルール
- ページの移行・追加・削除を行ったときは、同じコミットで docs/notes/static-generation.md「ページの一覧」の件数・ページ列挙と`llms.txt`を更新する。
  **新しいページは未公開で入れ、`llms.txt`・navbar・サイトマップには公開の issue で載せる**（docs/new-page-checklist.md、#243）。
  CLAUDE.md にはページを列挙しない。型が増えたときだけ「データの流れ」を直す（#136）
- **docs/handover.md は「現状・ルール・次にやること」のみを書く。** 期日（日付）は書かない（カレンダー「ryoei.pro」が正。チャット側が作る）。 実装の詳細は issue のコメントか `docs/notes/<topic>.md` へ、handover には結論1〜2行と参照だけ
- 記述を更新するときは古い記述を消して置き換える（追記型にしない）。同じ内容を2箇所に書かず、片方は参照にする
- **テスト・hook・ワークフローで確かめるようにした規則は、同じコミットでガイド文から消し、参照だけ残す**（#492）
- handover.md / CLAUDE.md をissueやコメントから参照するときは、行番号ではなく節・項目の見出しで書く
- 「最終更新」は日付＋直近の変更3行以内。外した行は archive へ移さず消してよい
- 4文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）の上限と警告域は `check-assets.yml` が検査する（値の正はそこ。**作業ブランチの上で測る**）。
  警告域に近づいたら、足す前に `docs/notes/` へ移す。**警告が出たら、上限を上げずに4文書とも整理する**（同じ趣旨の記述をまとめ、
  事例は `docs/notes/handover-archive-2026.md` へ、場面限定の手順は `docs/notes/` へ。退避先には上限を置かない、#421）。
  上限は下げる方向にだけ動かし、上げるのは平野さんの判断。最終目標は CLAUDE.md 20KB・handover.md 24KB 前後（#292・#301 が進んだ時点で見直す、#492）
- **CLAUDE.md・handover.md・chat-side-operations.md には出典としてのChat-Refを書かない**（ログは定期削除で消える。issue番号は書いてよい）
````

#### docs/handover.md

````markdown
# 引継ぎメモ

新しい会話でこのプロジェクトを再開するときに、最初に読む文書。
**このファイルを読めば、それまでの経緯を知らなくても作業を再開できる**ことを目的にしている。

**この文書は現状・ルール・次にやることだけを書く。** 実装記録は `docs/notes/`、issue単位の経緯は GitHub Issues、過去の履歴は
`docs/notes/handover-archive-2026.md`。書き方・容量は CLAUDE.md「CLAUDE.md / handover.md の更新ルール」。

最終更新: 2026-12-08

- **4章・6章の閉じた issue（#13・#82・#219・#530・#591・#599・#611）と済んだこと（pro/ の公開・P1）の経緯を外した**
- **5章の表の issue の状態を確かめ、済んだことの記述を外した**
- **2章・3章で CLAUDE.md・docs/notes と重なる記述を参照にした**

---

## 0. 新しい会話の始め方

会話開始時に読むのは `docs/handover.md` のみ（平野さんが毎回定型文を貼る前提にしない）。
**マージ・ブランチ操作・ルール追記を行う（指示する）前と会話が長くなったときは、CLAUDE.md の該当節（「ブランチ運用」「Chat-Ref」「CLAUDE.md / handover.md の更新ルール」）も読み直す**（#313）。

**チャット側（claude.ai）は `docs/notes/chat-side-operations.md` を読む**（#294）。

**大きな作業の区切りごとに新しい会話を始める**とよい（長い会話は1回あたりのコストが上がる）。

---

## 1. このプロジェクトは何か

平野良栄（日本プロ麻雀連盟のプロ雀士・理事）の個人サイト `ryoei.pro` の改善。

中心となるコンテンツは**日本プロ麻雀連盟のプロ雀士1,100名超のデータベース**と、
鳳凰戦・女流桜花などの成績記録。

### 経緯

GitHub Pages から Cloudflare へ移行し、2026-09-09 にドメインを切り替えた。**現在は Cloudflare Workers で配信中**。

---

## 2. いまの構成

### 配信

| 項目 | 内容 |
|---|---|
| リポジトリ | `retroeater/mj`。**private**（#211） |
| 本番 | Cloudflare Workers（静的アセット配信）。`cloudflare` ブランチ |
| ドメイン | `ryoei.pro` / `www.ryoei.pro`。DNS・レジストラともCloudflare |
| 旧環境 | GitHub Pages。**無効化済み**（#84）。`gh-pages` ブランチは4章 |
| ビルド | **なし**。静的ファイルをそのまま配信する |
| プラン | **Cloudflare Pro**（2026年9月9日〜）。$25/月 |

公開しないファイルは `.assetsignore`（CLAUDE.md「構成」「方針」、#133）。
`_redirects`（先頭行は CLAUDE.md「禁止事項」）・`html_handling`・canonical の基準（#560）・`_headers`（CSP とキャッシュ制御、#92）は `docs/notes/cloudflare.md`「配信設定: html_handling・_redirects・canonical・_headers」。

**本番反映**は CLAUDE.md「構成」（ゲートは #170）。設定値・確認範囲は `docs/notes/cloudflare.md`「本番反映（デプロイ）の仕組み」、セッションからの到達は `docs/notes/cloud-sessions.md`「ネットワーク」（#328）。

### ページ構成

系統は `index.html`（テンプレート由来）・ビルド時生成（型A/A'/D とサブディレクトリ）・静的なページ の3つ。**件数の正は `python3 scripts/regenerate.py --list`。**
ページの一覧（ページ数・生成スクリプト・公開状態）は `docs/notes/static-generation.md`「ページの一覧」。
**`books/`は2026-09-22開発凍結（自動生成・自動取得を停止、本番はそのまま残す）。`docs/notes/books-freeze.md`。**

### データの流れ

選手データや成績はすべて**Googleスプレッドシート**にある（生成スクリプトが読むブックは7つ。ほかに連盟員名簿のブック1つを houou/・pro/ ほかの生成〈`lib/meibo.py`。英字の姓名・所属、#536〉・`check_meibo.py`・`sync_birthday_calendar.py` が読む）。

- ビルド時生成のページの仕組みは CLAUDE.md「データの流れ」。出力がディレクトリになるページの出力先の正は `scripts/regenerate.py` の `OUTPUT_OVERRIDES`
- `saikyo_pages`は生成する環境で選手写真の結果が揺らぐ。**本番はActionsの生成が正**（`docs/notes/saikyo-page-design.md`「7. 選手写真の更新」）

**スプレッドシートを直しただけでは、ビルド時生成のページには反映されない。** 即時に反映したいときは
`regenerate-page.yml` を`workflow_dispatch`で手動実行する（`target_page`にページ名、または`all`）。
週次の `all`（#103）・最強戦の毎朝の再生成（#537）の契機は `docs/notes/github-actions.md`「ワークフローの一覧」。

### 自動化

ワークフローの一覧（実行の契機と内容）は `docs/notes/github-actions.md`「ワークフローの一覧」。正は `.github/workflows/`。
**手動実行の前に同「ワークフローを手動実行するとき」を読む**（古い作業ブランチから実行すると、そのブランチの状態で生成物や常設issueが上書きされる）。

---

## 3. 作業の進め方

### 役割分担

| 場所 | 担当する作業 |
|---|---|
| **Claudeとのチャット** | 設計の相談、調査、原因の切り分け、実装案・指示文の作成 |
| **Claude Code** | ファイルの編集、issue操作、コミット・push。コミットの到達確認・差分・マージ判定も行い、結果をログで報告する |

Claude Code の実行環境はクラウドセッション（`docs/notes/cloud-sessions.md`）。
Chat-Ref・並行作業の規則は CLAUDE.md「Chat-Ref」「ブランチ運用」、決まるまでの経緯は archive。

### skill と hook

skill は `.claude/skills/`、git の危険な操作を止める hook は `.claude/hooks/mj-git-guard.py`（判定は deny だけで、ask は出さない）。入れ方・判定一覧は `docs/notes/skills.md`。

### タスク管理

**GitHub Issues** で管理する（優先順位と状況は本文・ラベル。Projects のボードは使わない。期日はカレンダー「ryoei.pro」〈5章〉。着手中コメントなどの規則は CLAUDE.md「issueの着手ルール」、#157）。

- ラベルは3系統。コロンの後に半角空白が入る（例: `分野: 整理・保守`。正は`gh label list`）:
  `状況:`（対応中、保留、待ち。未着手はラベルなし）、
  `分野:`（SEO/AIO、パフォーマンス、自動化、セキュリティ、整理・保守、インフラ、UI/UX）、
  `対象:`（ページ名。pro、index、全ページ など）
- 完了分も close して残す。エクスポートファイルは廃止（#210）
- **新サイト全体の親 issue は #296（sub-issue の一覧も #296）。** #101 はトップページの作り直しに限る。新サイト送りの手順は CLAUDE.md「新サイト送りの issue（親 #296）」
- ユーザ登録（サーバ側のアカウント）が前提の機能は #394（保留）に blocked by で依存させる
- 月次の手作業（Search Console・Cloudflare・Bing Webmaster Tools の画面の確認など。項目は #304 の本文が正）は
  #304 に集約し、実施ごとにコメントを残す

---

## 4. 押さえておくべき方針

### 現行サイトに作り込みすぎない

**新サイトを別途新規構築する方針**が決まっている（`docs/new-site-design.md`）。
現行サイトはいずれ役目を終えるため、大きな投資は避ける。これまでの判断:

- 構造化データ（#13）: パンくずと同じ並びの `BreadcrumbList`（`lib/page.py` の `PageMeta.breadcrumb`）とトップの `WebSite` は現行サイトに入れ、選手の `Person` は pro/ の個別ページに入れた。トップに `ItemList` は足さない
- 選手個別ページ（#219）: 新サイト送りを取り消し、現行サイトの pro/ で作って公開した（#641）
- 共有ボタン: pro/ の個別ページには置かず、title/・wayhome/・saikyo/・live/ からも外し、共通の部品（#409）も消した（#82・#530）。books/ は凍結中で旧実装のまま残す
- Astroへの移行（#20/#21）は新サイト構築時に判断。現行サイトの残作業はPythonで進める

**新サイトの第一弾は index.html（#101）。** 他ページと構造が独立し依存が最も少ないため（Astro の試作対象も index.html に変え、#20 はクローズ）。

ボトルネックは #21（Astroへの移行を検討する）の判断。
ここが保留のままだと新サイトの着手ができない。

### 外部ドメインへの依存を増やさない

方針は CLAUDE.md「判断・作業の原則」。許可の正は `_headers` の CSP（外部の `script-src` は Cloudflare Web Analytics の `static.cloudflareinsights.com` だけで、送信先は自ドメインの `/cdn-cgi/rum`。`img-src` は `https:`。iframe は r/ の動画の埋め込みの `https://www.youtube-nocookie.com` だけ、#657）。
残る外部依存は画像12ドメインと `image.p-c2-x.abema-tv.com`（最強戦の ABEMA のサムネイル・og:image、#502・#549）。詳細は `docs/notes/handover-archive-2026.md`「外部ドメイン依存の詳細」と
`docs/notes/site-findings.md`（画像ドメインの実測）。

### 表の色とアクセシビリティ

`.mj-table` の文字は WCAG AAA（7:1）、並べ替えボタンのフォーカス枠は 1.4.11（3:1）。縞と見出しの背景は `#f2f2f2`（#345。AAA の上限は `#e4e4e4`、境界はリンク色 `#14459b`）。
新サイトでも引き継ぐ。値と理由は `style.css` のコメント、経緯は `docs/notes/site-findings.md`「リンクの配色」。

### gh-pages ブランチは触らない

移行前の GitHub Pages の内容を、移行前の実装の記録として凍結したまま残す（更新しない）。GitHub Pages は無効化済みで配信されていない（#84）。

---

## 5. 次にやること

**次の会話の順番:** (1) 待ち: #388（平野さんが「映画」のタブを作ってから）・#389（平野さんの校正した書籍の一覧の整備）。
(2) 期日待ちはカレンダーの順。決定は `docs/decisions/features.md`・`operations.md`。

**期日のあるタスクはカレンダー「ryoei.pro」が正（件名【R#番号】…、作るのはチャット側）。handover に日付は書かない。**

GitHub Issues（Open）に全件あるが、着手可能な主なものは以下。

| # | 内容 | 備考 |
|---|---|---|
| #486 | Bing の Recommendations | 残りは #486 の本文 |
| #550 | アクセス解析の導入の検討（利用者の画面幅・Cloudflare Pro の要否） | `docs/notes/design.md` の最小の画面幅（360px、2026-10-18）を見直す材料。外部ドメインへの依存（4章）に注意 |
| #390 | 道場部ゲストの書き込み済みの月の自動更新（本番で未稼働。サービスアカウントの削除の権限も未確認） | 随時: 差し替えで #426 に「自動で更新しました」か「自動では更新していません」が出たら、カレンダーの当日以降が画像と合っているかを確かめる |
| #186 | アクセシビリティの実機での通し確認 | 静的レビュー（#178〜#185）の残り。チェックリストは `docs/notes/a11y-manual-check.md`。**Lighthouse のスコアを到達点として扱わない**（根拠は #186） |
| #408 | タイトル戦の対局日を確定させる | `YYYY-XX-XX` の大半は決勝ライブが無く【2】【3】から直せない（外の資料が要る）。書式は `docs/notes/title-pages.md`「日付列の書式」 |
| #490 | /live 層2の残りの規則と掲載範囲 | 残り（U1〜U4・複数卓・達人戦／昇龍戦／鳳匠戦など）と件数は #490 の本文 |
| #475 | /live の未登録の名前 | 常設（増減の日だけコメント。`docs/notes/live-channel-write.md`「7. 毎日の取り込み」）。実在の人は「連盟プロ以外」、誤記は「別名」に `訂正` で平野さんが登録し、読み違いは層2の規則で直す（#490） |
| — | 現行サイトで小さく作れるもの | 次は #388・#389（上の「待ち」）。#365 の入力の分担は `docs/decisions/operations.md` |

---

## 6. 関連文書

`docs/notes/` 以下は下の一覧が正（足すときは開く場面を1行で。載せ漏れは `scripts/tests/test_handover_notes_table.py` が検出する）。

| ファイル | 開く場面 |
|---|---|
| `CLAUDE.md` | 作業のルール（ブランチ運用・Chat-Ref・作業ログ）。Claude Code がセッション開始時に読む |
| `docs/instruction-template.md` | チャット側が指示文を書くときの雛形 |
| `docs/new-page-checklist.md` | 新しいページを作る・公開する前（未公開で入れ、公開は別 issue、#243） |
| `docs/decisions/` | 平野さんの決定の記録（分野ごと。書き方は `README.md`） |
| `docs/new-site-design.md` | 新サイト（#296）の設計。中断中で再開手順まである |
| `docs/astro-migration-study.md` | 新サイトのスタック（#21）の判断 |
| `docs/lighthouse-baseline.md` | パフォーマンスの改善前後の比較（ページ別スコアの基準値） |
| `docs/gsc/` | Search Console の数値（#142） |
| `docs/notes/cloudflare.md` | Cloudflare の設定・配信（`_headers`・`_redirects`・`wrangler dev`）・本番反映と確認範囲（チャット側の check-run の確かめ方を含む）・設定の照合（Chrome） |
| `docs/notes/search-for-agents.md` | Cloudflare の Search for Agents（2026-11-27 に見送り）の調べた事実。見直すきっかけ（AI Crawl Control の月1回の確認）に当たったとき |
| `docs/notes/google-cloud.md` | Google Cloud（Places を含む）の公開してよい設定: コードが呼ぶ API・割り当て・請求の形・無料の枠と単価・変えたときの手順（認証情報は #601 の台帳） |
| `docs/notes/redirects.md` | 転送（リダイレクト）の一覧と四半期の棚卸しの手順・流入の測り方（#568）。旧 URL の 301 やダッシュボードのルールを足す・消すとき |
| `docs/notes/session-network.md` | シートの行番号の取り方、`ryoei.pro` の User-Agent |
| `docs/notes/cloud-sessions.md` | クラウドセッション（Claude Code の実行環境）の手順（起動時の CLAUDE.md の確かめ・作業ファイルの置き場所・ブランチの用意・GitHub MCP・ネットワーク・プレビュー） |
| `docs/notes/chat-side-operations.md` | チャット側が指示文を書く前（ログの読み方・場面ごとに読む文書の表もここ） |
| `docs/notes/glossary.md` | 用語集（チャット側・Claude Code・docs で使う語。ワークフロー・定期実行・本実行・スプレッドシートなど） |
| `docs/notes/chat-routines.md` | チャット側が「レビュー」「振り返り」「申送り」を行う前。指示の種類ごとの確かめ・期日とカレンダー・外部サービスの設定を頼むとき・ほかのセッションへの共有 |
| `docs/notes/chrome-reading.md` | チャット側が PC で Claude for Chrome を使い mj を直接読む前 |
| `docs/notes/skills.md` | skill の追加・更新、git の hook の判定を変える・確かめる前（`.claude/` を変える指示を書く前も） |
| `docs/notes/branch-operations.md` | ブランチの削除・マージを戻すとき・作業ログの寿命・Chat-Ref の着手前の確認（入口の規則は CLAUDE.md） |
| `docs/notes/self-review.md` | コード・生成物・ワークフロー・配信設定を変えた指示の最終報告の前（サブエージェントに差分をレビューさせる。往復は2回まで） |
| `docs/notes/static-generation.md` | ページの一覧・生成スクリプト・ページ側のJS・メンテナンス用スクリプト |
| `docs/notes/github-actions.md` | GitHub Actions のワークフローの一覧・`regenerate-page.yml`・手動実行と変更の前・チャット側の扱い（実行結果の確かめ方・失敗通知） |
| `docs/notes/sitemap-lastmod.md` | sitemap の lastmod（#265） |
| `docs/notes/scheduler-worker.md` | 予約実行を起動する Worker（`mj-scheduler`、#504）。起動の表の直し方・通知（#506）・トークンの期限と差し替え・ダッシュボードの設定と作り直す手順・未確認の点 |
| `docs/notes/dojo-guest-calendar.md` | 道場部ゲストの告知画像の取り込みと平野さん側の設定（#390） |
| `docs/notes/ogp.md` | OGP 画像・`og:title`・SNS のカード表示 |
| `docs/notes/page-announcement.md` | 新しいページの X での告知の型（投稿文・告知動画・進め方） |
| `docs/notes/video-wayhome.md` | 「帰り道」の一覧・個別ページ、新しい回の追加 |
| `docs/notes/video-mtsuku.md` | 「Mつく」の一覧 `/mtsuku/`・各話（帰り道と同じ形、#570） |
| `docs/notes/video-study.md` | 「女流勉強会」の一覧 `/study/`・各話（帰り道・Mつくと同じ形、未公開、#575・公開は #576） |
| `docs/notes/video-exam.md` | 「プロテスト」の一覧 `/exam/`・各話（女流勉強会と同じ形、#613） |
| `docs/notes/site-findings.md` | 現行サイトの実測値（パフォーマンス・画像ドメイン・SEO・配色） |
| `docs/notes/design.md` | 見た目の既決の値（色・文字・寸法・部品・濃色の例外）。ページや部品を作る・直す前。チャット側の決め方（比較ページ・見本・コントラスト比） |
| `docs/notes/a11y-manual-check.md` | アクセシビリティの実機確認（#186） |
| `docs/notes/mj-lead.md` | 表・グラフのあるページの説明文（`.mj-lead`、#312） |
| `docs/notes/saikyo-page-design.md` | 最強戦（`saikyo/`）と選手写真の更新 |
| `docs/notes/abema-book.md` | ABEMA ブック（最強戦の卓ごとの ABEMA の回、#425）。サムネイル・「▶ 再生」の元データを直す・確かめる前 |
| `docs/notes/research-candidates.md` | Claude API の Web 検索で出典付きの候補を作る（R_候補、名前かな #628 など）。種別を足す・試し実行の前 |
| `docs/notes/title-pages.md` | タイトル戦の新構成（`title/`、#222） |
| `docs/notes/houou-race.md` | 順位変動（`houou/race/`・`ouka/race/`・`jwrc/race/` の土台、#507） |
| `docs/notes/houou-top.md` | 鳳凰戦の新ページ `houou/` の仕様（トップ＋検索・ランキング・リーグ推移・順位変動、#518） |
| `docs/notes/log-page.md` | 「ログ」のページ `log/` の仕様（検索の候補とタグ・現在地から探す〈駅の点で〉・カテゴリの行・過去メシの外し方・帰属の表記、#639・#640。旧 `resource_logs.html` は 301） |
| `docs/notes/ouka-top.md` | 女流桜花の新ページ `ouka/` の houou/ との違い（#519・#591） |
| `docs/notes/pro-pages.md` | 連盟プロの新ページ `pro/`（トップ・選手の個別ページ、#219・#641） |
| `docs/notes/pros-redirect-worker.md` | 旧 `jpml_pros.html` を pro/ へ 301 する Worker `mj-pros-redirect`（ルートだけで動く、#641） |
| `docs/notes/ryoei-world.md` | 「良栄」のトップ `r/` の一覧と「記憶の中を歩く空間」（Three.js・音・場面の足し方、#657。公開は #656） |
| `docs/notes/top-page.md` | サイトのトップの新しい形 `top/`（#101。切り替えの後に `index.html`） |
| `docs/notes/jwrc-top.md` | WRC リーグの新ページ `jwrc/` の houou/・ouka/ との違い（#594・#599） |
| `docs/notes/wrcr-top.md` | WRC-R リーグの新ページ `wrcr/` の jwrc/ との違い（#366・#611） |
| `docs/notes/league-pages-compare.md` | houou/・ouka/・jwrc/・wrcr/ の大会の差（意図した差と、公開でそろえる差）。大会の設定や共通の部品を変える前 |
| `docs/notes/ask-worker.md` | データ・コンシェルジュの Worker（`mj-ask`、#542） |
| `docs/notes/live-page-design.md` | 放送対局ページ（`live/`、#346）。掲載範囲の拡大は「3-5」（残りは #490） |
| `docs/notes/birthday-calendar.md` | 誕生日カレンダーの同期（#379） |
| `docs/notes/yotei-sheet.md` | 連盟の予定表の取り込みと放送対局の公開カレンダーへの同期（#448） |
| `docs/notes/live-channel-write.md` | /live の3層（【1】【2】【3】）の書き込み・毎日の取り込み・平野さんの入力の手順（#438）。チャット側が /live の指示を書く前 |
| `docs/notes/sns-book.md` | SNS ブック（選手の SNS の ID・画像の URL、#514）。ID の直し・写真の検知 |
| `docs/notes/log-stations.md` | 「ログ」の駅の一覧（国土数値情報、#367・#639）。取り直し・駅の決め方・出典の表記 |
| `docs/notes/books-freeze.md` | **書籍ページの開発凍結（2026-09-22、#97）。決定・凍結時点の状態・楽天データの期限・再開手順** |
| `docs/notes/books-calendar.md` | 書籍の発売日のカレンダー同期の仕組み（#97、凍結時点の記録） |
| `docs/notes/books-covers.md` | 書籍の書影（楽天ブックス書籍検索API）の仕組みと規約（#97、凍結時点の記録） |
| `docs/notes/decisions-2026-09-13-review.md` | #219〜#289 の重複・統合の判断 |
| `docs/notes/handover-archive-2026.md` | 過去の事故・経緯（作業の前提にはしない） |
| `docs/notes/security.md` | セキュリティ点検の観点・道具・手順（結果は #598〈closed〉、残りは #619） |
| `docs/notes/sheets-reader.md` | スプレッドシートを非公開にするための読み取り用サービスアカウントの用意（#557） |
| `docs/notes/sheet-instructions.md` | チャット側がスプレッドシートを読み書きする指示・平野さんにシートの手作業を頼む場面 |
````

#### docs/notes/chat-side-operations.md

````markdown
# チャット側（claude.ai）の運用

チャット側がログ・ガイド文書を読む手順と、Claude Code へ渡す指示文を書くときの注意。受け手側（Claude Code）の規則は CLAUDE.md が正。
**上限あり**（CLAUDE.md「CLAUDE.md / handover.md の更新ルール」）。ここには毎回の指示に効く規則だけを置き、場面限定の手順は下の「場面ごとに読む文書」の表の文書へ。
足すときは既存項目への統合・置き換えで、規則と理由の一句だけを書く。**純増したら、足した分と同じ量を docs/notes/ の各文書へ移す**（`check-assets.yml` が警告する、#492）。事例は `docs/notes/handover-archive-2026.md`「docs/notes/chat-side-operations.md から」へ。

## 読み方

**主な読み方は mj-logs（public、スマホ・PC 共通）。** mj は private（#211）。チャットのセッションに読み取りでつなげば `git clone` と REST（`gh api`、GraphQL は不可）で読める（セッションごと。書き込みは Code）。
会話の始めに、プロジェクトのメモリーの preferences も読む（文書に無い個人の指定はそこにある）。

| 確認したいこと | 手段 |
| --- | --- |
| 作業ログ（`docs/logs/`）・ガイド文書 | mj-logs（下の「作業ログの読み方」） |
| Actions の実行結果 | `docs/notes/github-actions.md`「チャット側」 |
| Workers Builds の成否 | `docs/notes/cloudflare.md`「ビルド成否と本番の確認範囲（check-runs）」の「チャット側が成否を確かめるとき」 |
| issue・コミット・ブランチ | つないだチャットは REST、ほかは Claude Code に `gh`（クラウドは GitHub MCP）/ `git` で確かめさせ、ログに書かせる。PC では Chrome でも読める。コミット履歴を独立に検証するときは `docs/notes/handover-archive-2026.md`「コミット履歴の bundle による検証」（#211） |
| 本番の見え方 | 平野さんの目視か、Claude Code の headless Chrome。Code 側で確認できる範囲は `docs/notes/cloudflare.md`「ビルド成否と本番の確認範囲（check-runs）」。**チャット側が本番（ryoei.pro）のページ・ファイルを読むときは URL に `?v=<未使用の値>` を付ける（変更の直後の確かめでは必ず）**。チャット側から本番を読む手段は WebFetch と Chrome（`curl` は通らない）。**「届かない・読めない」と書く前に両方を試す** |

### 作業ログの読み方

- **サンドボックスに `git clone --depth 1 https://github.com/retroeater/mj-logs.git` で取得して読める（読む前に毎回 `git pull`）。**
  最新のガイドは `guide/HISTORY` の最後の行の SHA の `guide/<SHA>/`、使用済みの識別子の一覧は `chat-ids/HISTORY` の最後の行の版。取得できるかはチャットごとに違う
- **平野さんが送るのは指示の完了報告（最終報告2行目の公開ログの URL）だけ**。単発の確認でも作業ログに書かせる。
  **新しい会話の始めには送らない**: 取得できたチャットは `logs/`・`chat-ids/`・`guide/HISTORY` の最新を自分で読む（話題の前のログは Chat-Ref 系列〈メモリー等の控え〉か `logs/` の新しい順で探す）
- **取得できないチャットでは `docs/notes/chat-routines.md`「mj-logs を取得できないとき」に従う。ログ・ガイドを読めないまま指示文を書かない**
- **ログは push のたびに数分以内に写る**（`docs/notes/cloud-sessions.md`「作業ログ」、#298）。
  **最終報告が出ているはずなのに `## 報告` が仕上がっていない・404 なら、再開の指示を作る前に、Claude Code の画面の最後に最終報告が出ているかを平野さんに確かめてもらう**（#454）。
  出ていれば写しの漏れ（`## 報告` を貼ってもらう）、出ていなければセッションが止まっている
- **申告をそのまま信じない。** ログ・ブランチ・issue に実行の痕跡があるかを先に確かめる
- **ガイド文書は、ログを読んだその場で必要なもの（マージを伴う指示なら CLAUDE.md「ブランチ運用」）を読む**。
  **ガイドの版（`guide/<SHA>`）が前に読んだ版と違えば、指示文を作る前に `docs/instruction-template.md` を読み直す**
- **ブランチ名は `## 報告` の「ブランチ:」か比較 URL から取り、推測で組み立てない（指示文でも）。** mj-logs に無いログ（写し漏れ）は mj の
  `blob/<作業ブランチ、マージ後は cloudflare>/docs/logs/<Chat-Ref>.md`。開けなければ Code に `git log --all --grep=<Chat-Ref> --oneline` で確かめさせる
- 貼られた `## 報告` は「ログ:」の URL の Chat-Ref で見分け、見分けられなければ読む前に平野さんに確かめる
- **ログは `## 報告` だけで足りる。** 全体を貼ってもらうのは「報告だけでは判断できない」と明示して頼んだときに限る
- ログの「指示」欄の末尾が、送った指示文の末尾と一致しているかを確かめる

### 確認用 URL

**プレビュー URL はログに無く、最終報告の「確認用:」の行にだけある**（非公開扱い）。チャット側はブランチ名の別名 URL（`docs/notes/cloudflare.md`「work/ ブランチのプレビュー」、#363）を自分で開く。別名は古い版を返すことがあるので `?v=<作業ブランチの HEAD の SHA>` を付け、ログの「確認用URL」の印が出ていることを確かめる。

## セッション識別子の確認

- 識別子の形は CLAUDE.md「Chat-Ref」
- **最初の識別子は、読んだログの末尾の「使用済みの Chat-Ref 識別子」の一覧に無いものを選ぶ**（`MMDD` を問わない）。
  一覧は写した時点のもので、以後に始まったセッションは載らないことがある。**本命は受け手側の確認**（CLAUDE.md「Chat-Ref」節）

## Claude Code とのやり取り

- **返答の最後に、「未完了の指示」（貼った・実行中・判断待ちで、完了報告をまだ受けていない Chat-Ref の全件。判断待ちの指示は、その判断に答えをもらい、答えを入れた続きの指示が完了したら外す）と、平野さんの手作業の残り・「後で伺う」と言った問いを一覧で出す（言ったまま落とさない）。未完了が1件以上あるときだけ書き、0件なら書かない**。日付つきの行の書き方は `docs/notes/chat-routines.md`「期日とカレンダー」

## 指示文を書くときの注意

雛形は `docs/instruction-template.md`。
**Claude が作成した下書き（Claude Code に貼る文面など）には、先頭行を「【Claude作成】…」にするなど Claude 作成と分かる見出しを付ける**。

### 場面ごとに読む文書

指示文を書く前に、当たる場面の文書を読む（場面限定の手順はここに書かず、表の文書に置く）。

| 場面 | 読む文書 |
| --- | --- |
| PC で Claude for Chrome を使う | `docs/notes/chrome-reading.md`（先に読む） |
| 平野さんが「レビュー」「振り返り」「申送り」と言った | `docs/notes/chat-routines.md` の同名の節 |
| 最初の指示・マージ・クローズ・複数の指示にまたがる作業・起票や方針や文書整理・インフラ・他のセッションが変えている領域・一覧の行の形を決める・計測・試運転・本番へ書き込むワークフローの試し・データ更新後の生成・同じ値の洗い直し・見た目の直し・見込みの確かめ・check-run の失敗で止める・長い待機 | `docs/notes/chat-routines.md`「指示の種類ごとの確かめ」 |
| マージ・ブランチ操作を含む指示 | CLAUDE.md「ブランチ運用」（**必ず読む**、#313） |
| ワークフローを変える指示、Actions の実行結果・失敗通知 | `docs/notes/github-actions.md`「チャット側」 |
| /live の【3】・`update-live-channel.yml` に触れる | `docs/notes/live-channel-write.md`「チャット側の指示」 |
| `.claude/` の hook・settings を変える | `docs/notes/skills.md`「git の hook（mj-git-guard）」 |
| 告知の期間に、告知に挙げるページ・機能を変える | `docs/notes/page-announcement.md`「進め方」 |
| 見た目を決める（比較ページ・見本・コントラスト比） | `docs/notes/design.md`「7. チャット側の決め方」 |
| スプレッドシートを読み書きする指示・シートの手作業を頼む・シートを用意した・移した・消したと言われた・シートの行や予定を指す | `docs/notes/sheet-instructions.md` |
| 期日・カレンダー・確認の予約 | `docs/notes/chat-routines.md`「期日とカレンダー」 |
| 外部サービスの設定を頼む・外部の API を使う実装 | `docs/notes/chat-routines.md`「外部サービスの設定を頼むとき」 |
| ほかのチャットへの共有、共有文を受け取った | `docs/notes/chat-routines.md`「ほかのセッションへの共有」 |
| Code に環境に依存する操作（`gh`・ネットワーク・ブランチの削除など）をさせる | `docs/notes/cloud-sessions.md` |
| Claude Code が分類器に拒否されて止まった | `docs/notes/cloud-sessions.md`「作業ブランチの用意」 |

### 書く前に実物で確かめる

- **事実は実物で確かめたものだけを断定する**（会話の記憶・前回の報告・推測から書かない）。「目的」「前提」の事実は、そのチャットで実物を読んだもの以外に「（要確認）」を付けて Claude Code に確かめさせ、
  怪しいものは「〜を確かめ、食い違えば止まる」の形にする。コードの振る舞いは開いた関数名と行番号を添えて書く（無ければ「（要確認）」）。issue 番号・ページ数は洗い出しのログにあるものだけ使う（#486）。確かめた場所を正しく書き、見ていない出典を書かない。解釈を事実として書かせない。
  **issue の状態（Open/Closed・本文・コメント）を確かめられないまま、その issue の作業の指示を書かない**（読めなければ Code に確かめさせてログに書かせてから書く）
- **触れる領域の資料を読んでから書く**（CLAUDE.md・handover.md に追記・変更するときは追記先の節の今の内容、ある領域に触れるときはその領域の `docs/notes/` の最近の変更。場面ごとの文書は上の表）
- **仮説を確かめるときは、当たり外れを一発で分ける確認を先に行い、仮説が正しい前提での準備はその後にする**
- **平野さんの手作業（画面を見るだけ等）が安価で結論を左右するなら、記録・文書の指示より先に頼む**（外部のデータ〈X のアイコン・連盟サイトなど〉が「変わっていない」という報告で判断を出す前も同じ。今の正〈プロフィールのページ・API〉を見ていなければ、それを頼むか確かめる手順を先に指示する）。
  **頼む・手順を答えるときは、各手順にその操作をするページへの直接リンクを付ける**（ワークフローなら `https://github.com/retroeater/mj/actions/workflows/<ファイル名>`。パスは実物で確かめ、推測で組み立てない）
- **平野さんに判断を求める前提（「A を直せば B も不要になる」等）や、シートの値を変えるよう頼む前の今の値は、先に Claude Code に照合させるか「未確認」と明記する**

### 平野さんの判断とマージの許可

**平野さんは指示文を読まずに貼る**（添え書きの確認は読み落とされる）。次はこの前提による。

- **「平野さんの決定」の欄には、実際に判断をもらった内容だけを書く。** 現状維持も明示が無ければ「前提」の欄へ（欄は `docs/instruction-template.md`）。
  **チャット本文にも同じ内容を書き、日付は判断した日にする**（Chat-Ref の日付ではない）
- **平野さんの決定は、ログの末尾のリンク「docs/decisions/README.md」から分野のファイルを読んで確かめ、**指示文の「決定」節はそれと食い違わないように書く（置き換えるときはその旨を書く）
- **平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み、選択肢の説明に平野さんが言っていない仕様を足さない。** 足すなら「チャット側の案」と分けて書く
- **指示文を作る前にマージの可否を平野さんに確かめ、「マージ:」の行に「承認済み（チャットで）」か「判断待ちで止まる」を書く**。
  **マージの可否は、ほかの問いと分けて単独で聞く。別の問いの答え（「進む」など）から承認を推さない**。
  プレビューを見て決める変更は「判断待ちで止まる」。「承認済み」はプレビューの確認が済んだことをチャットで確かめてから書く（「貼った＝見た」とみなさない）。承認済みでも、マージを止める確認の基準は「止まる条件」に書く。
  例外（#372）: 直しの合否を機械的に確かめられる（件数・寸法・はみ出しの件数・テストの成否など）ときは、その条件を止まる条件に書き、平野さんがその条件でのマージをほかの問いと分けて認めたら「承認済み（チャットで）」としてよい。条件を1つでも満たさなければ Code は止まる。
  例外（2026-12-05、平野さんの決定）: pro/ の中だけの文言・見た目の直しは、マージの可否を毎回聞かずに「承認済み（条件つき）」としてよい。そのかわり止まる条件に「決定に無い形を選ぶ必要が出たら、マージせずに止まる」を必ず入れる。
  **調査だけの指示（変わるのがログだけ）は「ドキュメントのみ（ログ）なので cloudflare へ入れてよい」にする**（行の値によらずログは入る）。コードごと取り下げる指示には `work/<識別子>-log` の作成と push の許可も書く（共通手順には足さない）。判断の要る点は「判断が必要なこと」に書かせ、続きは雛形の「新しく作る」の行で指示する。
  **どの指示でも、完了条件にログの状態（完了・判断待ち）を書かない**（Code が CLAUDE.md「作業ログ」節で決める）
- **「判断待ち」で止めた報告を確認した返答に、マージ用の指示文を添える**（口頭の「マージしてよい」を前提にしない）。同じ作業ブランチ・マージで動く自動処理の見込み・止めた指示のログの状態の直し・作業ブランチの片付けの行（文面は `docs/instruction-template.md`）を含める。
  「承認済み（チャットで。この指示文を貼ることが承認）」は、(1) 止めた報告のマージだけで新しい変更を含まない (2) 何がどう変わるか（件数だけでなく中身、コードなら影響の範囲）をチャットに示した (3) origin/cloudflare を取り込んだ後の再検証（テスト・模擬など）を条件に書いた、のすべてを満たすときだけ。満たさなければチャットで「よい」をもらってから書く。
  **「マージしてよい」にスクリーンショットが添付されているときは、マージの指示文を書く前に全部見て、見つけた崩れは指示文の「決定」に書く**
- **クローズの時点で残る作業は別の issue に起票する**（平野さんの決定。クローズの指示に書く）
- **公開など取り消しにくい段階の指示は、作る前に実施の時期を平野さんに確かめる**
- **報告の「〜は読み取れない」「〜は不明」を平野さんに伝える前に、handover と突き合わせる**

### 指示文の書き方・渡し方

- **語は docs/notes/glossary.md に従う**（新しく書く文から）
- **作業ブランチ名は書く**（文面は `docs/instruction-template.md`「作業ブランチ」の行。既存も）。**書き始める前に** REST で未マージの work/ と
  変えるファイルの重なりを見る。指示文では名指しせず `git branch -r --no-merged origin/cloudflare` で確かめさせる（後で増えた分も拾う）
- **コミットSHAを固定して書かない。** 土台や比較対象は「その時点の`origin/cloudflare`」と書く。既存の特定コミットの参照は書いてよい
- 未マージの試作ブランチを Code に消させない（docs/notes/branch-operations.md「ブランチを削除するとき」）
- **貼った指示文が途中で切れて届くことがある。** 0章に途中切れの確認の一文を入れ、最後に確認文を置く（文面は `docs/instruction-template.md`）
- **指示文はログの「指示」欄にそのまま写り、public の mj-logs に出る。** CLAUDE.md「作業ログ」節がログに書かないとするもの（非公開の URL、シートの ID・URL など）は指示文にも書かず、ブックは `scripts/` の定数名などで呼ぶ
- UA の `mj-internal`（#568）・待機の上限15分・共有の定数を変えるときの全ページ再生成は CLAUDE.md「判断・作業の原則」が Code に課す（指示文には例外だけ書く）
- **1本の指示は3項目程度まで**（途中で止まったときに何が済んだか分かるように）
- **配った後の指示を直すときは、先に平野さんがもう貼ったかを確かめる。** 貼った後なら新しい番号で出し直す。送る前に直したときも番号を進めて直す前の番号を欠番にし、次の指示文の目的欄に「〜は送る前に差し替えたため欠番」と、渡すチャットの本文に欠番の番号と貼る順を書く
- **並行する指示の中で、ほかの実行中の指示の進み具合に触れない。** 結果が要るなら「`<Chat-Ref>` のログの `## 報告` を読み、完了していなければ止まる」の形にする
- **後の実行の結果（毎朝の実行・別の指示）を見込みに使う指示は、その結果が出てから作る。** 前もって作るときは「貼る時機」に前提を書き、
  見込みは「`<Chat-Ref>` のログの `## 報告` に従う」の形にして数を写さない
- **同じチャットから、前の指示の完了を待たずに次の指示を出すときは、作業ブランチを分ける**（`work/<識別子>-<短い名前>`）。
  平野さんには「1つのセッションに貼る指示は1つ」と伝える
- **既定モデルは Opus 5.5、effort は既定のまま。別のモデル・effort は指示文の手前のチャット本文で伝える**（指示文に欄は入れない）。
  **モデルを上げる前に effort を1段上げる**: レビューが2回で収束しない続き・同じ論点で指示が3本を超えた・難しい移行は、`/effort high` を平野さんに提案し、足りなければ Fable 5.2 を提案する。
  **チャットの途中で下位のモデルへ下げない**（引継ぎ文を書いて新しいチャットに移る）。Sonnet 5.5・advisor tool・`opusplan` は保留（#677）

### 止まる条件と検証の指定

- **「差分が N 行ならマージ」のような止める条件は、先に変更対象の参照箇所を調べさせてから決める**（容量の増減も実測を報告させる）
- **マージ・止まる条件は、見込みで説明できる差分の範囲として書く。** 生成物を含む変更は `docs/notes/chat-routines.md`「指示の種類ごとの確かめ」の「生成物を含む変更の止まる条件」
- **止まる条件で数値の増減を見るときは、別名の寄せなど正しい理由で動く場合を想定して書く。** 外の通信（HEAD・API）で動く数は、同じ実行をもう1回行い、それでも外れたら止まる、の形にする
- **ログの計測値や事実を issue に書かせるときは、要約を渡さず「どのログのどの節から引用するか」を指定する。** 逆に issue の本文などをログに引用させるときは、置き場所を `## 経過` と指定する
````

#### docs/instruction-template.md

````markdown
# 指示文テンプレート（チャット側 → Claude Code）

チャット側（claude.ai）が Claude Code へ渡す指示文の骨組み（#294）。受け手側のルールは CLAUDE.md、指示文を書く規則（作業ブランチ名・SHA・「決定」と「前提」の欄・0章・止まる条件）は `docs/notes/chat-side-operations.md` が正。ここには行の文面と書き方だけを置く。

- 「作業ブランチ」の行の文面（そのまま写す。`<識別子>` は Chat-Ref の `MMDD` と `XXX` の小文字: `CHAT-1127-SNU-01` なら `work/1127-snu`）:
  - クラウドセッションで新しく作る: 「作業ブランチ: クラウドセッションで実行する。work/<識別子> を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）」
  - クラウドセッションで未マージの作業を続ける: 「作業ブランチ: クラウドセッションで実行する。未マージの work/<識別子> を続けて使う（〜のため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）」。`git checkout -b work/<識別子> origin/work/<識別子>` は書かない（同じセッションではローカルに同名のブランチがある）
- 「作業ブランチの片付け」の行の文面（マージを含む指示で「作業ブランチ」の行の次に置く。削除の手順は書かない）: 「作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）」
- 未マージの作業ブランチを続ける指示とマージの指示には、取り込みで生成物でない文書が衝突したときの扱いを書く。別のセッションが同じ文書を変えていそうなとき（一覧の表・追記の続く文書）は「両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）」と書く。「また衝突したら止まる」とは書かない
- 定型部分は「共通手順」1行にまとめ、個々の手順を文章で書き直さない
- **共通手順の行の手前に「貼る時機:」の行を置く。** 前提があれば、時刻でなく Code が確かめられる結果（run の成功・コミット・マージ済み）で書いて0章で確かめさせ（満たされなければ何もせず止まる）、無ければ「いつでも」。前の指示を待つ前提は、その結果を使うときだけ書き、「完了または判断待ちの後」と書く。ただし、前の指示と同じ作業ブランチを使い、前の指示がマージを含むときは「前の指示のマージの後」と書く。別のセッション（並行）に貼らせるのは、同時に動かすときだけ書く
- 運用ルールの変更を含む指示は、手順1を「同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する」に固定する
- 既存の文書への追記を含む指示は、追記先の今の内容を必ず読ませる。止まる条件は次のとおり書き分ける
  - **止まるのは、追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要るとき**
  - **同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい**（処理を報告に書かせる）
- issue を変えない読むだけの指示でも着手中のコメントは書かせ、「本文・状態・ラベルは変えない」と書き分ける
- 「変更は docs のみ」「docs/logs のみ」と範囲を書くときは、`docs/decisions/` も含めて書く（受け手は完了時に決定を足す）。**ガイド文書の規則を変える・足す指示と、古い記述をリポジトリ全体で洗い出させる指示では、範囲を CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md のすべてにし、止まる条件に「範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しはマージしてよい」と書く**。**洗い出し（grep）の対象にした場所は、差分の範囲（止まる条件）にも全部入れる。仕組みを外す指示は、範囲をファイル名で並べず「外す仕組みを参照する箇所すべて（ワークフロー・部品・スクリプト・文書）」と書く**
- 依存（blocked by）は「A は B を待つ」の文で書き、矢印（→）は使わない
- 報告の項目は数で書かず「CLAUDE.md『作業ログ』節のとおり」と指す
- **数を報告させるときは、名前の一覧も書かせる。後で照合の基準にする数は「略」にさせない（表を全件で書かせる）。後で使いうる副産物の事実（名前・点・日付など）も、有無（「あり」「全員と点あり」）だけにさせず値を表に書かせる**。ただし、在籍・記録の有無・誕生日・出身地など氏名と結びつく属性の一覧は書かせず数だけにする。答えの全文を書かせるときも、その値は伏せさせる（ログは公開の mj-logs に写る。CLAUDE.md「作業ログ」）
- 完了条件の最終報告は、`docs/logs/_template.md`「ターミナルへ返す最終報告」の2行（状態と公開ログの URL）を指す。Chat-Ref の行は書かせない（#419 (b)）
- 新しいページ・メニューを作る指示に公開を含めない（`docs/new-page-checklist.md`、#243）
- **続きの指示（前の指示の判断待ち・中断への回答、再開）には、前のログの `## 報告` の状態の末尾に ` / 続き: <この指示の Chat-Ref>` を足す手順を入れる。** 続き先が完了・取り下げになると前のログが自動で削除される（`docs/notes/branch-operations.md`「作業ログの寿命」）。判断待ちに答えて作業が残らないとき（続きの指示が要らないとき）は、次にその系列へ送る指示に、前のログの状態を「完了」に・「判断が必要なこと」を「なし（回答: …）」に直す手順を入れる（#631）

```
【Claude作成】Claude Code 向け指示：（題。何をするかを1行で）
Chat-Ref: CHAT-MMDD-XXX-nn
マージ: 承認済み（チャットで）／判断待ちで止まる／ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示〉（どれかを残す。docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」）
貼る時機: いつでも／<前提>の後（例: CHAT-MMDD-XXX-nn の完了または判断待ちの後、同じ作業ブランチでマージを含む指示なら CHAT-MMDD-XXX-nn のマージの後、毎朝の取り込み〈update-live-channel〉の run の成功の後）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。
（「貼る時機」は結果〈マージ済み・run の成功等〉で書き、「完了または判断待ち」「マージの後」のほかはログの状態で書かない。プレビューで止まる指示は「完了」にならない）

## 目的
（何のために何を変えるか。1〜2行）

### 決定（YYYY-MM-DD、平野さん）
- （チャットで平野さんが明示したことだけ。現状維持を含め、明示が無ければ下の「前提」へ）

### 前提（チャット側。平野さんの決定ではない）
- （チャット側の提案、書き場所・文面の案、背景。実物に合わせて変えてよいものはここに書く。実物で確かめていない事実には「（要確認）」を付ける）

## 手順
1. （前提は「〜を確かめ、食い違えば止まる」の形で書く）
2.
3. （3項目程度まで）

## 止まる条件
- （前提が食い違う、同じ論点の issue がある、他セッションの着手中コメントがある 等）
- （見込みと比べるときは許すずれを数で。例: 直すは見込み ±3件まで、作る・消すは見込みと同じ）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが〈変えるファイル〉の〈同じ行・関数・節〉を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- （マージを伴う指示では）cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-MMDD-XXX-nn.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。
```
````

#### docs/notes/handover-archive-2026.md に足した節

````markdown
### 2026-12-08 の整理で4文書から外した記述（#492）

規則は各文書に残すか移した先に置き、括弧内の理由・事例・経緯と済んだことだけを外した。場面限定の手順の移し先は `docs/notes/chat-routines.md`「期日とカレンダー」。

CLAUDE.md:

- 「構成」の `llms.txt` の「手書きの静的ファイル1枚で、生成スクリプトは持たない」を「手書き（生成スクリプトなし）」に、本番反映の「`chore: regenerate ...` も含む」を「も」にした。「CLAUDE.md / handover.md の更新ルール」の `llms.txt` の「（手書き、#161）」（「構成」にある）
- 「判断・作業の原則」: 到達できない領域の項の「（環境は変わる）」、ガイド文とコードの食い違いの項の「記述が古いと気づいたときも同じ」、check-runs の項の理由「「本番のHTML」と「ブラウザでの見え方」は確認できる範囲が違う」（参照先の `docs/notes/cloudflare.md`「ビルド成否と本番の確認範囲（check-runs）」にある）、UA の項の理由「#568 の集計で人として数えないため」
- 「ブランチ運用」: マージの項の「完了したら」「（最終報告は追いの push の後）」（`docs/notes/branch-operations.md`「マージするとき」にある）、取り込みの衝突の項の列挙「生成ページ・`docs/decisions`/`docs/logs` の末尾の追記どうし・寿命の片付けに消されたログとの modify/delete・指示文が解き方を書いた衝突のほかは止まる」（同「生成物を含む作業ブランチを取り込む・マージするとき」にある。「そこに挙げた衝突のほかは止まる」とした）
- 「Chat-Ref」: 規則を足す指示の表の項の理由「センサーを先に検討させるため」、実行しない判断の項の理由「（黙って落とすと「貼り忘れ」と区別がつかない）」、トレーラの項の「そのセッションで」
- 「作業ログ」: 冒頭の「（全セッション共通）」、ログの push の項の理由「（セッションが失われても記録が残るように）」、構成の項の「10項目」の数と「項目・状態の書き方は…branch-operations.md「作業ログの寿命」」（`docs/logs/_template.md` が branch-operations.md を指す）、マージしない指示のログの「〈docs/logs と完了時の docs/decisions の追記〉」、最終報告の項の括弧「質問して止まるとき・pushに失敗したときだけ、内容をターミナルに書く」（`docs/logs/_template.md`「ターミナルへ返す最終報告」の例外にある。「例外もそこ」とした）、決定の項の「〈承認の行が無いドキュメントのみの変更を含む〉」（branch-operations.md「マージするとき」にある）
- 「issueの着手ルール」: 着手中コメントの理由「（並行するセッションから着手状況を知る唯一の手段）」、同じ目的の確認の理由「0章ゲートは触るファイルの重なりを見るもので、目的の重なりは拾えない」、中断・放棄の理由「（着手中のまま放置されると、他セッションが着手を見送り続ける）」
- 「コード規約」: 抽象化の項の理由「（増えた形が次の作業の読む量になる）」
- 「CLAUDE.md / handover.md の更新ルール」: センサー化した規則の項の理由「二重に持つと片方が古くなる」、出典の Chat-Ref の項の「行き先の無い参照になる」。上限の項の4文書の名前を「4文書（…）」にまとめた

docs/handover.md（未マージの work/1205-top が変える行〈2章「ページ構成」の系統の行・4章「新サイトの第一弾」の段落・6章 `top-page.md` の行〉は中身を変えていない）:

- 「最終更新: 2026-12-05」の3行（pro/ の公開〈#641〉と選手個別ページ・共有ボタンの行の直し、5章の閉じた issue〈#5・#367・#378〉の直し、2章のサブディレクトリの列挙・canonical・再生成の契機の細目の参照化）
- 冒頭の「容量の上限と退避方法は」を「書き方・容量は」にした
- 0章の CLAUDE.md を読み直す項の理由「並行セッションが途中でも更新する」
- 1章「経緯」の「GitHub Pages からの移行の相談に始まり、Cloudflare への移行の中で50件以上の改善を行った」「2026年9月9日にドメイン切替が完了し」（「2026-09-09 にドメインを切り替えた」とした）
- 2章「配信」の旧環境の「2026-09-21 に無効化済み」の日付と「`gh-pages` ブランチは履歴として残す」（4章「gh-pages ブランチは触らない」にある）。
  「`wrangler.jsonc` の `assets.directory` がリポジトリ全体（`./`）を指すため」（CLAUDE.md「構成」にある）。`_redirects`・`html_handling`・canonical・`_headers` の2行は、同じ参照先（`docs/notes/cloudflare.md`「配信設定: html_handling・_redirects・canonical・_headers」）への1行にまとめた（「`_headers` はセキュリティヘッダ（CSP を含む）とキャッシュ制御」「設定値と経緯は」）
- 2章「データの流れ」の「セッション内でも `python3 scripts/regenerate.py <ページ名>` で生成できる」（CLAUDE.md「メンテナンス用スクリプト（scripts/）」にある）
- 3章「skill と hook」の skill の例「`/grill-me`・`/grill-with-docs` など」、「hook の判定は deny（実行させない）だけで、確認（ask）は出さない」の括弧、「入れ方・更新・判定一覧」の「更新」。「タスク管理」の理由「（判断の経緯を後から追えるように）」、新サイト送りの手順の参照「#296 の本文「新サイト送りにするとき・やめるとき」」（CLAUDE.md「新サイト送りの issue（親 #296）」が同じ本文を指す。そちらへの参照にした）
- 4章「現行サイトに作り込みすぎない」:
  - 構造化データ（#13 は 2026-12-04 UTC に closed）: `BreadcrumbList` を入れたページ「（title/・saikyo/・houou/ ほか4大会・動画の各話・live/）」、「見えている」「前倒しした（2026-10-29、…）」、「#13 は pro/ の公開〈#641〉で閉じる」
  - 選手個別ページ（#219 は 2026-12-04 UTC に closed）: 「（2026-10-31。2026-12-05 に公開、#641）」の日付
  - 共有ボタン（#82 は 2026-12-04 UTC、#530 は 2026-12-05 UTC に closed）: 「（2026-10-31。#82 は pro/ の公開〈2026-12-05〉で閉じた）」、「（saikyo/ の対局ごとの共有は #549、live/ は 2026-11-02 の作り直しで廃止）」、共通の部品の中身「`scripts/lib/share.py`・`assets/share.js`・`style.css`」と「どこからも使わなくなった」「2026-12-05 に消した」
- 5章: #486 の行の「（title の長さは #5 で済んだ）」（#5 は 2026-10-30 UTC に closed）。「現行サイトで小さく作れるもの」の「#378（log/ で実装）・#367 は済」（#378 は 2026-11-04 UTC、#367 は 2026-11-01 UTC に closed）と「決定は `docs/decisions/features.md`」（5章の冒頭の「次の会話の順番」にある）
- 6章: 冒頭の「完了済み作業の実装記録・調査結果は `docs/notes/` にある（handover には結論と参照先だけ）」（冒頭の「この文書は…」と CLAUDE.md「CLAUDE.md / handover.md の更新ルール」にある）と「`ls docs/notes/` にあって載っていないものは」（`scripts/tests/test_handover_notes_table.py` が確かめる。参照にした）。
  表の済んだことの括弧: `session-network.md`・`branch-operations.md` の「Codespace の旧記録は `docs/notes/handover-archive-2026.md` へ移した」、`video-mtsuku.md` の「2026-10-15 に公開」、`video-exam.md` の「2026-10-19 に公開」、`ouka-top.md` の「公開は #591」・`jwrc-top.md` の「公開は #599」・`wrcr-top.md` の「公開は #611」・`pro-pages.md` の「公開は #641」（番号だけ残した）、`pros-redirect-worker.md` の「平野さんのダッシュボードの作業 P1」（P1 は 2026-12-05 に済。`docs/notes/pros-redirect-worker.md`「P1 の結果（2026-12-05）」）

docs/notes/chat-side-operations.md:

- 「読み方」の表の本番の見え方の理由「（クエリ無しでは古い版が返ることがある）」。「作業ログの読み方」のガイド文書を読む項の理由「（後の手番では同じ URL を開けなくなることがある）」
- 「セッション識別子の確認」の「#440 より前も載る」
- 「Claude Code とのやり取り」の未完了の一覧の理由「〈残すと残る作業が埋もれる〉」。日付つきの行の書き方「日付つきの行は、カレンダーの予定の件名（【R#番号】…）のまま書く。その日が来たら、前後の月まで範囲を広げて予定を読んでから答える（予定は移されていることがある）」は `docs/notes/chat-routines.md`「期日とカレンダー」へ移した
- 「指示文を書くときの注意」の【Claude作成】の理由「（平野さんの発言と区別するため）」
- 「書く前に実物で確かめる」の直接リンクの理由「探す手間と別画面での操作を防ぐ」、判断の前提の照合の理由「（誤った前提で判断をもらうと決定が誤る）」
- 「平野さんの判断とマージの許可」: 冒頭の「、未決のことが判断として記録される」、選択肢の項の理由「（選択肢に混ぜると、選んだだけで決定として記録される）」、マージの可否の項の「（Code は処理中に承認を求めない）」「（承認されていない変更までマージされる）」、pro/ の例外の理由「（仮置きの形を本番に出さない。止まる条件なら Code が守る）」
- 「指示文の書き方・渡し方」: 試作ブランチの項の「Code はブランチを削除しない。」、UA の項の「本番へまとめて要求を送るときの」「共有の」「が Code に課している」を縮めた、配った後の直しの理由「（直す前の版が渡っても番号の違いで分かる）」、モデルの項の「上位モデルの推論は引き継がれない」
- 「止まる条件と検証の指定」の引用の置き場所の理由「（最終報告は状態の行だけで、そこにだけ書かせるとログに残らない）」

docs/instruction-template.md:

- 冒頭の正の文書の列挙「作業ブランチ名を書くこと・SHA を固定しないこと・「決定」と「前提」の欄の分け方・0章の途中切れの確認・見込みと比べる止まる条件の規則は…「指示文の書き方・渡し方」「平野さんの判断とマージの許可」「止まる条件と検証の指定」が正」（括弧の短い列挙にした）
- 「作業ブランチ」の行の注「`work/SNU` にしない」、`-b` を書かない理由「同じセッションを続けるとローカルに同名のブランチがあり `-b` が失敗する」（「同じセッションではローカルに同名のブランチがある」とした）。「作業ブランチの片付け」の行の注「Code はブランチを削除しない」
- 理由の括弧: 衝突の行「（同じ形の衝突のたびに1往復かかる）」、共通手順「（写し間違いと途中切れを減らす）」、貼る時機「（前提の指示より先に貼られると番号を1つ使う）」「（未マージのコードが載ったブランチで止まる）」「（前の指示の完了後に貼るなら同じセッションでよい）」、手順1の固定「（チャット側が検索できないことがあるため）」、追記先を読ませる「（読ませないと古い記述と新しい記述が両方残る）」、着手中のコメント「（「issue を変えない」だけだと CLAUDE.md の着手中コメントと食い違う）」、範囲の行「、範囲から外れると指示とルールが食い違う」「（見つかっても直せず往復が増える）」「（範囲の外で見つかった箇所が残り、続きの指示が増える）」、依存の矢印「（向きが読み手によって逆になる）」、報告の項目「（項目が増えたとき、引き写した指示文が古い数を運ぶ）」、数の報告「（残りを後で探し、読み直すことになる）」、最終報告「どの指示の報告かは URL のファイル名で見分ける。ログの `## 報告` にも無い、」、続きの指示「判断待ちのまま残ると、続きの列の全部が自動で消えない、」
- 雛形の0章の注を「「貼る時機」は結果〈…〉で書き、「完了または判断待ち」「マージの後」のほかはログの状態で書かない」に縮めた（前の注「前の指示を待つ「完了または判断待ち」〈同じ作業ブランチでマージを含む前の指示なら「マージの後」〉」は冒頭の「貼る時機」の箇条にある）。「前提」の欄の注の例「例: 鍵の要るスクリプトの確かめはワークフローの dry-run で〈cloud-sessions.md「鍵」〉」
````

#### docs/notes/chat-routines.md「期日とカレンダー」に移した項

````markdown
- **返答の最後の「未完了の指示」の一覧（`docs/notes/chat-side-operations.md`「Claude Code とのやり取り」）の日付つきの行は、カレンダーの予定の件名（【R#番号】…）のまま書く。** その日が来たら、前後の月まで範囲を広げて予定を読んでから答える（予定は移されていることがある。2026-12-08 に chat-side-operations.md から移した）
````

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-GDV-02
- ブランチ: work/1208-gdv
- ログ: https://github.com/retroeater/mj/blob/work/1208-gdv/docs/logs/CHAT-1208-GDV-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-gdv
- 確認用URL: なし
- マージ: 未（平野さんの判断待ち。チャット側が整理後の全文を読み比べてからマージの指示）
- issue: #492
- 判断が必要なこと:
  - 整理後の4文書の全文（`## 経過`「手順3」）と archive に足した節を読み比べ、マージの可否を決める。サイズは CLAUDE.md 22,672・handover.md 22,360・chat-side-operations.md 20,988・instruction-template.md 10,545（いずれも警告域の下）
  - 目安に届かなかった文書: CLAUDE.md（22,672、目安 22,000）。残りは規則の本文と参照で、さらに減らすには規則の文を docs/notes/ への参照だけにする必要がある（`## 経過`「サイズ」）
  - 外した候補: なし。残した重複: chat-routines.md「指示の種類ごとの確かめ」の「決定を含む指示は範囲に docs/decisions を入れる」と instruction-template.md の範囲の行（場面の文書と雛形の両方から読めるように残した）。「確認用 URL」の節（場面限定）は、移す先の docs/notes/cloudflare.md を未マージの work/1205-top が変えているので移していない
  - 残した文書どうしの食い違い: CLAUDE.md「作業ログ」の「ログの push が済むまで…ブランチ操作を始めない」と、共通手順の「work/<識別子> を用意 → ログ先行push」の順。どちらを正にするか
  - 範囲の外の食い違い: `scripts/cleanup_logs.py`（17・393 行目）と `.github/workflows/cleanup-logs.yml`（11 行目）が、無い項「CLAUDE.md「作業ログ」節「ログの寿命」」を指す（正は docs/notes/branch-operations.md「作業ログの寿命」）。393 行目は #357 の通知の文に出る
  - work/1205-top との衝突: docs/handover.md の「最終更新」の3行を両方が書き換えた。決定（案C）のとおりトップの公開のマージの側で解く
- 未確認の項目: なし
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
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ee18d97.md

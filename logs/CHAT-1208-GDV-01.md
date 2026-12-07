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

## 報告

- 状態: 対応中
- ブランチ: work/1208-gdv
- ログ: https://github.com/retroeater/mj/blob/work/1208-gdv/docs/logs/CHAT-1208-GDV-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-gdv
- 確認用URL: なし
- マージ: 未（平野さんの判断待ち）
- issue: #492
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dbc0886d）: https://github.com/retroeater/mj-logs/tree/main/guide/dbc0886d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dbc0886d.md

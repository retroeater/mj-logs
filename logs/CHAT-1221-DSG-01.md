# CHAT-1221-DSG-01

- 着手日時: 2026-12-21
- 対象issue: なし
- ブランチ: work/1221-dsg
- 着手時HEAD: c60c300d

## 指示

【Claude作成】Claude Code 向け指示：DS-930 から2件を docs に取り入れる（鍵の漏えい・意図しない操作の初動の節、レビューの観点1行）

Chat-Ref: CHAT-1221-DSG-01

マージ: 承認済み（チャットで）。下の「止まる条件」に1つも当たらないときだけ cloudflare へマージする

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-dsg を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
デジタル庁「AI 駆動開発実践ガイドブック」（DS-930、2026-12-17 初版）から、ryoei.pro にまだ無い2件を docs に取り入れる。変えるのは docs だけ（`docs/notes/`・`docs/decisions/`・`docs/logs/`）。

### 決定（2026-12-21、平野さん）
- 鍵（API キー・トークン・サービスアカウントの鍵）の漏えいと、エージェントの意図しない操作（本番の更新・外部への送信・ファイルの削除など）が起きたときの初動を、docs の1か所にまとめる。順は「止める → ログやセッションを消さない → 消すだけでなく失効して再発行 → 記録」
- 差分の自己レビューの観点に次を足す: テストを通すために期待値を変えない。変えたら理由を報告する。期待値は実装の出力から取らない
- マージ: 下の「止まる条件」に1つも当たらなければ、この指示の変更（docs だけ）を cloudflare へマージしてよい
- DS-930 の候補のうち「同じ方針で2回失敗したら3回目を試さず止まる」規則は取り入れない（近い決まりが既にあるため）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 初動の節の置き場所は `docs/notes/security.md` の新しい節（見出しの案「鍵が漏れた・意図しない操作が起きたとき」。「次回の手順」の節より前）。実物に合わせて、置き場所・見出し・文面は変えてよい
- チャット側の判断: レビューの観点の置き場所は `docs/notes/self-review.md`「渡すもの」の「観点:」の箇条書きに1行
- チャット側の判断: CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md は変えない（上限があるため）
- 2026-12-21 にチャット側が cloudflare の実物で確かめたこと: `docs/notes/security.md` の `##` の見出しは「点検の観点」「ダッシュボード側の確認（年1回か大きな変更の後）」「道具と入れ方」「届いた外部 API」「本番に送ってよい要求」「Security Guidance プラグイン」「Claude Security プラグイン」「次回の手順」で、漏えい時・意図しない操作の初動の節は無い。`docs/notes/sheets-reader.md` の手順5に「貼ってしまったら、その鍵を消して作り直し、Secret を入れ替える（消すだけでは足りない）」がある。`docs/notes/self-review.md` の観点に、テストの期待値を変えた差分を見る行は無い
- 初動の節の中身の案（実物・既存の文書に合わせて直してよい。合計10行程度まで）:
  - 当たる場面: 鍵・トークンの値がリポジトリ・ログ（public の mj-logs に写る）・issue・チャットに出た／エージェントが意図しない本番の更新・外部への送信・削除をした、またはその疑いがある
  - 止める: Code は自分で直そうとせず、進めている操作を止めて平野さんに報告する（関係するワークフローの停止は平野さんの判断）
  - 消さない: セッション・ログ・コミットを消さない・書き換えない（force push をしない）。原因を調べる材料になる。public に写った値を消すのは失効の後
  - 失効して再発行: 値を消すだけでは足りない（履歴・写しに残る）。その鍵を失効させて作り直し、Secret を入れ替える。画面の操作は平野さん。鍵ごとの手順は各文書（例: `docs/notes/sheets-reader.md` の手順5）、鍵の一覧は #601 の台帳を指す
  - 記録: 何が・いつ・どこに出たか、止めたもの、失効と再発行の済みを private の issue に書く（値は書かない）。再開は平野さんの判断
- この文書は public の mj-logs に写る。鍵の名前の一覧・値・権限の詳細は書かず、#601 を指す（`docs/notes/security.md`「ダッシュボード側の確認」の書き方と同じ）
- 同じ内容を2か所に書かない。`sheets-reader.md` の手順5 と重なる文は、新しい節からの参照にするか、手順5 を新しい節への参照に置き換える（どちらでもよい。処理を報告に書く）
- レビューの観点の文面の案: 「テスト・期待値を変えた差分があれば、通すための書き換えでないか（変えた理由が指示文の目的・決定か仕様の変更で説明できるか、期待値が実装の出力を写しただけでないか）。変えた件と理由を経過に書いたか」
- 出典（DS-930）: 1.4.5（インシデント発生時の対応手順）、1.6.1（認証情報の管理）、1.6.3（品質保証の方法）、2.1.3（設定ファイルの例の「してはならないこと」）。チャット側は PDF の本文を読んだ。docs に出典を書くなら文書名と節の番号だけにし、本文を長く写さない

知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 鍵の漏えい・意図しない操作の初動（止める → 消さない → 失効して再発行 → 記録） | 文書（`docs/notes/security.md` の節。場面限定の手順） | 起きた後に人と Code が読む手順で、テスト・hook では確かめられない。毎回の指示に効く規則ではないので CLAUDE.md には置かない |
| テストを通すために期待値を変えない・変えたら理由を報告・期待値を実装の出力から取らない | 推論的センサー（`docs/notes/self-review.md` のレビューの観点） | 期待値の変更が正当かどうかは機械的に判定できない（仕様の変更による正当な直しがある）。作業の文脈を持たないレビューが差分で見るのが合う |

## 手順
1. 同じ論点（鍵の漏えい時の初動・インシデントの手順、テストの期待値の書き換え）の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。追記先（`docs/notes/security.md`・`docs/notes/self-review.md`）と `docs/notes/sheets-reader.md` の手順5 の今の内容を読み、上の「前提」と食い違えば止まる
2. `docs/notes/security.md` に初動の節を足す（置き場所・文面は「前提」の案を実物に合わせる）。`sheets-reader.md` の手順5 との重なりを参照に直す
3. `docs/notes/self-review.md`「渡すもの」の観点に1行足す

## 止まる条件
- 「前提」が実物と食い違う、同じ論点の issue がある、他セッションの着手中コメントがある
- 追記先の記述と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- docs（`docs/notes/`・`docs/decisions/`・`docs/logs/`）のほかを変える必要が出た、または CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md を変える必要が出た
- テスト（`scripts/tests/`。docs を読むテストを含む）が落ちる
- 未マージの work/ ブランチが `docs/notes/security.md`・`docs/notes/self-review.md`・`docs/notes/sheets-reader.md` の同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足した節と観点の文面を経過に引用する）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-DSG-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾: 「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 同じ Chat-Ref・`DSG` の重複: `git log --all -E --grep 'CHAT-[0-9]{4}-DSG-' --oneline` と `git log --all --diff-filter=A --format= --name-only -- 'docs/logs/CHAT-*-DSG-*.md'` はどちらも0件（`git fetch --unshallow origin` の後）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0章ゲート: docs のみの指示で実装を含まないため対象外。指示文の issue: 着手・クローズの対象の issue は無い（#601 は参照だけ）
- 作業ブランチ: `origin/work/1221-dsg`・ローカルとも無し → `git checkout -b work/1221-dsg origin/cloudflare`（着手時 HEAD c60c300d）

### 手順1: 同じ論点の issue・前提の照合

- `search/issues`（`repo:retroeater/mj is:issue`、open・closed とも）で「漏えい」「漏洩」「インシデント」「失効」「期待値」「漏れた」「意図しない」「再発行」を本文込みで、「漏」「インシデント」「失効」「期待値」「初動」「意図しない操作」「鍵」を題で引いた。題で当たったのは #757・#609・#722・#331・#167（いずれも登録・再生成の「漏れ」）、#439、#430（鍵の ID 連携の検討）で、鍵の漏えい時の初動・テストの期待値の書き換えを主題にする issue は無い。#601 は認証情報の台帳と棚卸しで、初動の手順は持たない
- `docs/notes/security.md` の `##` の見出しは前提の8つと一致し、初動の節は無い。`docs/notes/sheets-reader.md` の「### 5. ダウンロードした鍵のファイルを消す」の2に前提の文がある。`docs/notes/self-review.md`「渡すもの」の観点に期待値の行は無い。前提と食い違いなし
- 未マージの `work/` ブランチ（`git branch -r --no-merged origin/cloudflare`）で3つのファイルを変えているものは無い（`git diff --no-renames --name-only origin/cloudflare...<ブランチ> -- <3ファイル>` が全件空）

### 手順2・3: 編集（7548d029ee）

`docs/notes/security.md` の「Claude Security プラグイン」と「次回の手順」の間に足した節:

> ## 鍵が漏れた・意図しない操作が起きたとき
>
> 当たる場面: 鍵（API キー・トークン・サービスアカウントの鍵）の値がリポジトリ・ログ（public の mj-logs に写る）・issue・チャットに出た。または、エージェントが意図しない本番の更新・外部への送信・ファイルの削除をした（疑いを含む）。次の順に進める（出典: デジタル庁「AI 駆動開発実践ガイドブック」〈DS-930〉1.4.5・1.6.1）。
>
> 1. 止める: Claude Code は自分で直そうとせず、進めている操作を止めて平野さんに報告する。関係するワークフローを止めるかは平野さんが決める
> 2. 消さない: セッション・ログ・コミットを消さず、書き換えない（force push をしない）。原因を調べる材料になる。public に写った値を消すのは失効の後
> 3. 失効して再発行: 値を消すだけでは足りない（履歴・写しに残る）。その鍵を失効させて作り直し、Secret を入れ替える（画面の操作は平野さん）。鍵ごとの手順は各文書（サービスアカウントの鍵は `docs/notes/sheets-reader.md` の手順3・4）、鍵の一覧は #601
> 4. 記録: 何が・いつ・どこに出たか、止めたもの、失効と再発行が済んだことを private の issue に書く（値は書かない）。再開は平野さんが決める

- 見出しと置き場所は前提の案のまま。鍵の名前・値・権限は書かず #601 を指した
- `sheets-reader.md` の重なり: 手順5の2の後半「貼ってしまったら、手順3の画面でその鍵を消して作り直し、Secret を入れ替える（消すだけでは足りない）」を「貼ってしまったら `docs/notes/security.md`「鍵が漏れた・意図しない操作が起きたとき」の順に進める（鍵の作り直しは手順3の画面、Secret の入れ替えは手順4）」に置き換えた。「消すだけでは足りない」は新しい節の3だけに残し、sheets-reader には鍵ごとの画面の位置だけを残した
- `docs/notes/self-review.md`「渡すもの」の観点に、`簡略化:` の行の次に足した行（前提の案のまま）:

> - テスト・期待値を変えた差分があれば、通すための書き換えでないか（変えた理由が指示文の目的・決定か仕様の変更で説明できるか、期待値が実装の出力を写しただけでないか）。変えた件と理由を経過に書いたか

- 追記先の既存の記述との矛盾は無い（security.md の (f) の「見つけたら値は書かず SHA とファイル名だけ」・「ダッシュボード側の確認」の #601 の扱いと同じ向き）
- 決定を `docs/decisions/security.md` に「2026-12-21（CHAT-1221-DSG-01）」として足した（4つとも、自己レビューの観点を含めて同じ節にまとめた）

### テスト

- `python3 -m unittest discover -s scripts/tests`: Ran 3637 tests, OK (skipped=1)
- `node --test scripts/tests/js/*.test.js`: pass 354, fail 0
- 自己レビューのサブエージェント: docs のみの指示のため対象外（`docs/notes/self-review.md`「対象」）

### マージ前の検査（check-assets.yml）

- `docs/notes/` は検査の要らないパスに入らない（docs/notes/skills.md「git の hook（mj-git-guard）」の (c)）ため、作業ブランチを push（`8f90468a72..3d81f1151c`）して `gh workflow run check-assets.yml --ref work/1221-dsg` で起動した（run 50700440966、head 3d81f1151c、作成 00:22:48Z）
- 00:38:50Z（16分後）まで `status: queued`・ジョブ0件のまま。concurrency の指定は無い。同じ時点で queued の run はほかに「候補の調べもの」（cloudflare、2026-12-07 作成）だけで、in_progress は0件。直前の run（「SNS ブックの更新」00:05Z）は success、「本番ビルド失敗の検知」（00:09Z）は skipped
- 待機の上限（15分）を超えたので、マージせずに止めた。検査の success が無いので cloudflare へは push していない（成果物が未マージのため、ログの追いの push もしない）

### 続き（CHAT-1221-DSG-03）

- 止まった後の run 50700440966 は 2026-12-21T01:05:39Z に completed・success になっていた（作成から42分51秒。queued が長かった原因は確かめていない）
- CHAT-1221-DSG-03 で、cloudflare を取り込んだ先頭 c25ef7fd3d で検査をやり直し（run 50708136175、約1分20秒で success）、cloudflare へマージした（`ae246f70ec..97b7eca0a5`）。経過は docs/logs/CHAT-1221-DSG-03.md


## 報告

- 状態: 完了 / 続き: CHAT-1221-DSG-03
- ブランチ: work/1221-dsg
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-DSG-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-dsg
- 確認用URL: なし
- マージ: 済（97b7eca0a5。CHAT-1221-DSG-03 でマージした）
- issue: なし
- 判断が必要なこと: なし（回答: 検査をやり直してマージした）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97b7eca0）: https://github.com/retroeater/mj-logs/tree/main/guide/97b7eca0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/619e9013.md

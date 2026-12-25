# CHAT-1225-SIM-10

- 着手日時: 2026-12-25（JST）
- 対象issue: なし
- ブランチ: work/1225-sim
- 着手時HEAD: 07b0752731

## 指示

【Claude作成】Claude Code 向け指示：公開の mj-logs へ作業ログとガイド文書を写すのをやめる（朝の報告の元データと識別子の一覧は残す）

Chat-Ref: CHAT-1225-SIM-10

マージ: 判断待ちで止まる（ガイド文の規則の変更と、mj-logs のファイルの削除を含むため）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-sim を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-sim の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1225-sim を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
チャットは mj のログとガイド文書を直接読めるので、公開の mj-logs への写しをやめ、指示文と作業ログが新しく外に出ないようにする。写しを待つ手間もなくす。

### 決定（2026-12-25、平野さん）
- mj-logs へのログとガイド文書の写しを止める（2026-12-23 に docs/decisions/operations.md の CHAT-1223-SIM-02 の節で「その後に決める」としていたもの）
- mj-logs は公開のままにする（非公開にする案は採らない）

### 前提（チャット側。平野さんの決定ではない）
- 平野さんに伝えて「止める」の答えをもらったときの説明: mj-logs に残すのは `actions/` と `chat-ids/` だけ。失うものは、mj をつなげないチャットの予備の読み先（ログの報告は貼ってもらう）。Code の最終報告の2行目は mj のログの URL に替える。過去の写しは mj-logs の git の履歴に残り、履歴は書き換えない
- 公開のままにする理由: 非公開にすると、同期の Actions の分が有料の枠に入る（docs/notes/github-actions.md「Actions の使用量」の 2026-10 の実測）
- 実物で見たこと（2026-12-25、cloudflare）: mj-logs の `sync-from-mj.yml` は、mj のクローンの `scripts/sync_all_logs.py` と `scripts/actions_status.py` を続けて動かす。`scripts/morning_report.py` の5節・13節・14節は、mj-logs の `logs/` を読む（`unreported_logs`・`read_logs`）。`scripts/check_instruction.py` は、mj-logs の raw の URL から `logs/` と `chat-ids/` を読む
- 同じとき、mj-logs の `logs/` にあって mj の cloudflare に無いログが14件あった。未マージの作業ブランチのログと見る（要確認）
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| ログとガイド文書を公開側に写す必要がなくなった（チャットは mj を直接読む） | コード（写す処理を外す）と、ガイド文の今の記述の置き換え・削除 | 写しの有無はコードで決まる。読み先と最終報告の形は人とチャットが従う文なので、ガイド文の今の行を直す。規則は足さない |

- チャット側の判断:
  - 「ログに個人情報・鍵の値・非公開の URL・シートの ID などを書かない」という規則は緩めない（ログは月次の外部保存にも入り、朝の報告にログの一部が載るため）。直すのは「公開の mj-logs に写るから」という理由の部分だけ
  - morning.md の節の番号は変えない（朝の報告の skill が番号で読むため）。5節・13節の URL は mj のログの URL にする。13節の「判断が必要なこと」の1行目は今のまま載せる
  - morning.md の8節は「写さなかったファイル」でなく、鍵の形を含む作業ログの知らせとして残す（写す直前の検査が無くなっても、気づけるようにするため。値は出さない）
  - Worker `mj-scheduler` からの同期の起動は変えない（`actions/` と `chat-ids/` の更新に要る）

## 手順
1. 確かめる: 同じ論点の open issue を検索し（クローズ済みも含めて確認。#298・#440・#454・#474・#512 は経緯として読む）、あれば止まって報告する。続けて、mj-logs の `logs/`・`guide/` を読む・書く・リンクする箇所を、リポジトリ全体（ワークフロー・Worker・スクリプト・テスト・skill・hook・文書。docs/decisions・docs/logs・handover-archive の過去の行は除く）から洗い出し、ファイルごとの表を経過に書く。mj-logs の `logs/` にだけあり、mj のどのブランチにも無いログの有無も調べ、あれば名前を書く
2. 直す:
   - 写しと、写したログの末尾に付けるリンクをやめ、使わなくなったコードとテストを消す（残骸を残さない）。`actions/` と `chat-ids/` の書き出しは今と同じに保つ
   - 朝の報告の5節・13節・14節を、mj の作業ログ（cloudflare と未マージの `work/**`。同じログが複数にあれば新しい版）から作る。`check_instruction.py` の重複の確かめは、mj のログ（未マージの作業ブランチを含む）と `chat-ids/` を見る形にする
   - 文書を実態に合わせる。範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・`.claude/rules/`。mj-logs の写しの説明を消し、最終報告の2行目を mj のログの URL（マージ済みかログを cloudflare に入れたなら `blob/cloudflare/`、ほかは作業ブランチ。末尾の `?v=<SHA>` は残す）に替える。写しを待つ手順は消す。mj をつなげないチャットには「つなぎ直す。だめなら `## 報告` を貼ってもらう。ガイドを読めないまま指示文は書かない」だけを残す
   - すでに配られた古い形の指示文（最終報告に mj-logs の URL を書かせるもの）が残っているので、「mj のログの URL と読み替える」の1行を docs/logs/_template.md に置き、外す時機（2027-01-11 の棚卸しの指示）を添える
3. 確かめて止まる: mj と mj-logs のクローンで、同期の2つのスクリプトを直す前と後で動かす（mj-logs へは push しない）。`logs/`・`guide/` に新しい写しができないこと、`chat-ids/` が同じこと、morning.md の5節・13節・14節の項目が前後で同じこと（違えば1件ずつ理由）を経過に書く。テスト・検査・自己レビューを通し、判断待ちで止まる
4. 平野さんの「マージ可 CHAT-1225-SIM-10」を受けたら: マージし、次の同期が成功して `actions/` が更新されたことを確かめてから、mj-logs の `logs/` と `guide/` を今の版から消す（履歴は書き換えない）。mj-logs の README.md が写しの説明をしていれば直す。消し方は Code が選んでよい（mj-logs への書き込みは docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」のとおり）。消すためだけのコードを mj に入れたなら、消えたのを確かめた後に外す。最後に、もう1回の同期で `logs/`・`guide/` が戻らないことを確かめる

## 止まる条件
- 同じ論点の open issue か、他セッションの着手中コメントがある
- 前提の「実物で見たこと」が今のコードと食い違い、直し方が変わる
- mj-logs の `logs/` にだけあり、mj のどのブランチにも無いログがある（手順3までは進めてよい。手順4の削除の前に、報告の「判断が必要なこと」に名前と扱いの案を書く）
- 手順3で、`actions/` か `chat-ids/` の中身が、写しをやめたことと時刻の違いで説明できない変わり方をする
- 範囲の外の食い違いは直さずに報告に書き、範囲の内の直しは「マージ:」の行のとおり進める（手順1で洗い出した、写しを参照する箇所は範囲の内）
- 直す文書に、どちらが正か平野さんかチャット側の判断が要る矛盾がある（同じ趣旨の記述があるだけなら、置き換えて進む）
- 未マージの work/ ブランチが、直すファイルの同じ行・関数・節を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare か mj-logs への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。直した文書の行の前後（最終報告の形・mj をつなげないとき・チャットの読み先）を経過に引用する
- 上の「決定」2件を docs/decisions/operations.md に足し、CHAT-1223-SIM-02 と CHAT-1223-SIM-05 の節の置き換わる行に印を付ける。docs/decisions/security.md の CHAT-1225-SIM-09 の節の案17 にも、決まったことの印を付ける
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形で書く。手順3で止まるときは今の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-SIM-10.md?v=<SHA> だけ）、手順4の後は直した後の形（2行目は mj のログの URL）にする

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは0件。雛形の行の欠けは無し。`work/1225-sim` は前の指示の分がマージ済みで、着手時の `origin/cloudflare`（07b0752731）まで早送りした
- issue の検索（「mj-logs 写し」「mj-logs guide」「mj-logs 公開 ログ」と、題に mj-logs のあるもの）: 写しを止める論点の open の issue は無い。#742・#704・#512・#454・#474・#298・#440・#211 は closed。#357（作業ログの自動削除の条件）は open だが別の論点
- 前提の「実物で見たこと」（ワークフローが2つのスクリプトを続けて動かす・morning.md の5・13・14節が `logs/` を読む・`check_instruction.py` が raw を読む）は今のコードと一致した

### 手順1: 洗い出し

mj-logs の `logs/`（752件）と mj の比べ: **mj のどのブランチにも無いログは0件**。cloudflare に無く未マージの作業ブランチにだけあるものは10件（指示文の「14件」とは数えた時点が違う）。

| ファイル | mj-logs の `logs/`・`guide/` との関わり | 扱い |
|---|---|---|
| `scripts/sync_all_logs.py` | 書く（写し・削除・リンク） | 識別子の一覧の書き出しだけに縮めた。名前と引数は mj-logs のワークフローが呼ぶので残した |
| `scripts/sync_logs.py`・`scripts/sync_guides.py` | 書く | 消した。`chat-ids/` の定数と履歴の読み取りは `chat_ids.py` へ移した |
| `scripts/chat_ids.py` | `sync_guides.py` の定数を使うだけ | 依存を外した（出力は同じ） |
| `scripts/morning_report.py` | 読む・リンクする（5・13・14節）、8節 | mj の作業ログから作る形に直した |
| `scripts/work_logs.py` | （新しいファイル） | cloudflare と未マージの作業ブランチのログの、新しい版を集める |
| `scripts/actions_status.py` | `morning_report.write()` を呼ぶ | 作業ログの読み手を渡す1行だけ |
| `scripts/check_instruction.py` | 読む（同じ Chat-Ref のログ） | mj を REST で見る形に直した |
| `scripts/scan_secret_history.py` | コメントだけ | コメントを直した |
| `scripts/tests/` | `test_sync_logs.py`・`test_sync_guides.py`・`test_sync_all_logs.py`・`test_chat_ids.py`・`test_morning_report.py`・`test_check_instruction.py` | 前の2つを消し、残りを直した。`test_work_logs.py` を足した |
| `.github/workflows/`・`workers/scheduler/` | 同期の起動だけ | 変えない |
| `CLAUDE.md`・`docs/instruction-template.md`・`docs/logs/_template.md` | 写しの説明、最終報告の2行目 | 直した（下の「文書の前後」） |
| `docs/notes/` の chat-side-operations・chat-routines | チャットの読み先・予備の読み方 | 直した（同上） |
| `docs/notes/` の cloud-sessions・github-actions・scheduler-worker・security・skills・branch-operations | 写しの仕組みの説明 | 直した |
| `docs/notes/` の cloudflare・google-cloud・credentials・recovery・abema-book、`docs/decisions/README.md` | 「写るから／写さないが」という理由の一言 | 理由だけ直した。書かない規則は残した |
| `docs/handover.md`・`.claude/`（rules・skills・hooks） | 当たり無し | 変えない |
| claude.ai の skill `shijibun-kata`・`ohayo-morning-report` | `logs/`・`guide/` を読む・リンクする記述と、8節の古い題 | mj に無く、ここからは直せない（報告の「判断が必要なこと」） |

### 手順2: 直した形

- 朝の報告の5・8・13・14節は、1回だけ集めた作業ログ（`work_logs.collect()`）から作る。読めなかった日は「なし」でなく「取得できず」と書く
- 8節: 前は「鍵の形があれば写さない」ことで、そのログの文が公開側に出なかった。写しをやめると、13節の題・判断の1行から値が出うるので、**鍵の形を含むログの題・判断・着手日時の文は5・13節に載せない**形にした（テストあり）
- 8節の受け渡しに使っていた `actions/secret-scan.tsv`（当たったときだけできる中間のファイル）はやめ、`morning_report.py` が直接数える。今の mj-logs にこのファイルは無い
- 5・13節の URL には作業ブランチの名前が入る。morning.md・status.md・index.html には前から作業ブランチの名前が出ているので、新しく公開になる種類の情報は無い
- `check_instruction.py`: チャット側の浅いクローンにはほかのブランチが無いので、手元の git でなく REST で見る。作業ブランチは名前に識別子を含むものだけを見る（作業ブランチは268本。未マージの全ログ19件で、名前に識別子が入っていることを確かめた）。実物で、cloudflare・作業ブランチのログは「ある」、無い番号は「無い」になった（1〜3秒）

### 手順3: 直す前と後の比べ

mj のクローンと mj-logs の複製で、同じ時刻に2つのスクリプトを両方の版で動かした（mj-logs へは push していない）。

- `logs/`・`guide/`: 前の版は `logs/` に2件の新しいファイルと1件の変更、後の版は**変更なし**
- `chat-ids/`: `diff -r` で差なし
- `actions/`: 違うのは morning.md だけ（status.md・index.html・usage.json・控えの3つは同じ）
- morning.md: URL の部分をそろえて比べると、違うのは8節の見出しの1行だけ。**5節（3件）・13節（24件）・14節は前後で同じ**
- 5・13節の URL のファイルが、そのブランチに実在することを全件で確かめた

### 検証

- テスト（最後の版）: Python 4678件 OK（skipped 1）・JS 726件 OK
- check-assets（作業ブランチの手動実行）: 5288faa10a で success（実行 51797549678）。その前の版 ee0136b609 も success（51796897406）
- 未マージの `work/` との `git merge-tree`: 衝突の一覧を `origin/cloudflare` と今のブランチで比べ、**今回の変更で増えた衝突は0件**（12本。今ある衝突はどれも前からのもの）。取り込みの衝突も無し
- 別のサブエージェントのレビュー（1回目は全体、2回目は直した差分だけ。どちらも要修正なし）。1回目のレビューは、mj-logs のワークフローと同じ blobless のクローンでも比べ、ログ754件の過不足なし・中身の一致・5・13・14節の一致を別に確かめた

| 指摘（どれも提案） | 扱い |
|---|---|
| `check_instruction.py`: 権限の無いトークンでは全部 404 になり「ログ無し」と読む | 直した（5288faa10a）。直す前のコードでは足したテストが落ちる |
| `morning_report.py`: 鍵の形を含むログは題を伏せるので、14節の「マージだけ」と13節の「続きらしい指示」に当たらない | 意図どおり（今は当たるログ0件）。docstring に書いた |
| 5・13節の URL に作業ブランチの名前が出る | 意図どおり（指示文のとおり。morning.md などに前から出ている） |
| 2回目: 上の docstring の「数えない」は、指示・判断待ちの本数にも入らないと読める | 見送り（書き方だけ。集計は正しい） |

- 途中の失敗: 直しのコマンドに不要な `git stash` の一覧の行が混ざり、hook がコマンド全体を止めた（何も実行されず、変更も無し）。その行を外してやり直した
- テストの期待値を変えた理由: 入力が mj-logs の `logs/` から mj の作業ログに変わったことと、URL の行き先・8節の作り方の変更（どれも指示文の手順2）

### 文書の前後（最終報告の形・mj をつなげないとき・チャットの読み先）

`git diff -U0` の行（`-` が前、`+` が後）。

````diff
+++ b/CLAUDE.md
-`docs/logs/`は公開されないが、push したログと、ガイド文書の一部（`scripts/sync_guides.py`の`ALLOWED_PATHS`）は public の`retroeater/mj-logs`に写る（仕組みは docs/notes/scheduler-worker.md、#440・#298）。
+`docs/logs/`は公開されないが、ログは月次の外部保存に入り、題と「判断が必要なこと」の1行目は公開の朝の報告（mj-logs の`actions/morning.md`）に載る（docs/notes/cloud-sessions.md「作業ログ」）。
+++ b/docs/instruction-template.md
-- 完了条件の最終報告は、`docs/logs/_template.md`「ターミナルへ返す最終報告」の2行（状態と公開ログの URL）を指す。Chat-Ref の行は書かせない（#419 (b)）
+- 完了条件の最終報告は、`docs/logs/_template.md`「ターミナルへ返す最終報告」の2行（状態と mj のログの URL）を指す。Chat-Ref の行は書かせない（#419 (b)）
-共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
+共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と mj のログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
-- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-MMDD-XXX-nn.md?v=<SHA> だけ）で書く
+- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に mj のログの URL〈https://github.com/retroeater/mj/blob/<ブランチ>/docs/logs/CHAT-MMDD-XXX-nn.md?v=<SHA>〉だけ）で書く
+++ b/docs/logs/_template.md
-- 最終報告は2行: 1行目に状態（`## 報告` の「状態」と同じ語）、2行目に公開ログ（mj-logs）の URL だけ（ラベルは付けない）。
-  mj のログの URL・「ブランチ:」・「Chat-Ref:」の行は書かない（どの指示の報告かは URL のファイル名で分かる）。平野さんがチャットへ送るのはこの2行目
+- 最終報告は2行: 1行目に状態（`## 報告` の「状態」と同じ語）、2行目に mj のログの URL だけ（ラベルは付けない）。
+  「ブランチ:」・「Chat-Ref:」の行は書かない（どの指示の報告かは URL のファイル名で分かる）。平野さんがチャットへ送るのはこの2行目
+- URL のブランチは、最後のログを cloudflare に入れていれば（マージした指示と、ログだけを cloudflare へ入れた指示）`cloudflare`、ほかは作業ブランチ
-- **公開ログの URL の末尾には`?v=<最後に push したログを含む mj のコミットの短い SHA>`を付け**（`git log -1 --format=%h`。mj-logs は `?v=` を無視して同じ内容を返すが、URL が版ごとに変わるので、チャット側が前に読んだ古い版を受け取らない）、
-  **mj-logs の raw の URL（`https://raw.githubusercontent.com/retroeater/mj-logs/main/logs/<Chat-Ref>.md`）で今回の版が返ることを確かめてから書く。**
-  15分待っても写らなければ、2行目を URL の代わりに「写し待ち: <Chat-Ref>（理由）」にする（どの指示の報告かを残すため）
+- **URL の末尾には`?v=<最後に push したログを含むコミットの短い SHA>`を付ける**（`git log -1 --format=%h`。URL が版ごとに変わるので、チャット側が前に読んだ古い版を受け取らない）
-- 複数の指示に答えるときは、公開ログの URL を1行ずつ並べる
+- 複数の指示に答えるときは、ログの URL を1行ずつ並べる
+- 2行目を公開ログ（mj-logs）の URL と書いた古い形の指示文は、mj のログの URL と読み替える（配布済みの指示文のため。2027-01-11 の棚卸しの指示でこの行を外す）
-https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-MMDD-XXX-nn.md?v=<SHA>
+https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-MMDD-XXX-nn.md?v=<SHA>
+++ b/docs/notes/chat-routines.md
-- どの種類の指示でも、データや過去の指示の経緯を、前提・手順・issue に書かせるコメントの文面など指示文のどこに書くときも: mj（clone か `gh api`）か mj-logs で開いて確かめ、ログ・決定は節の名前を添える。開けなかったものは（要確認）を付ける。コミット・実行・行の選び方や数え方（履歴のたどり方、API の絞り込み）は書かず、知りたいことだけを書いて Code に決めさせる（試さずに方法を書き、Code の着手前の確かめで止まった。事例は handover-archive-2026.md の 2026-12-05 の申送り〈WKP〉の節）。動きを変える指示で「いつから・どう見えるか」を書くときは断定せず、Code に判定のコードを読ませて書かせる（記憶で書いた事実の誤りで Code が止まり、往復が増えた。データ・コンシェルジュの系列、#586）
+- どの種類の指示でも、データや過去の指示の経緯を、前提・手順・issue に書かせるコメントの文面など指示文のどこに書くときも: mj（clone か `gh api`。Actions の結果は mj-logs の `actions/`）で開いて確かめ、ログ・決定は節の名前を添える。開けなかったものは（要確認）を付ける。コミット・実行・行の選び方や数え方（履歴のたどり方、API の絞り込み）は書かず、知りたいことだけを書いて Code に決めさせる（試さずに方法を書き、Code の着手前の確かめで止まった。事例は handover-archive-2026.md の 2026-12-05 の申送り〈WKP〉の節）。動きを変える指示で「いつから・どう見えるか」を書くときは断定せず、Code に判定のコードを読ませて書かせる（記憶で書いた事実の誤りで Code が止まり、往復が増えた。データ・コンシェルジュの系列、#586）
-  調べの指示（失敗の原因・run 番号が分かっているもの）は、書く前にチャット側で mj-logs の `logs/` を run 番号と issue 番号で grep する（別のチャットが調べ済みなら指示を出さず、そのログを使う）
+  調べの指示（失敗の原因・run 番号が分かっているもの）は、書く前にチャット側で mj の `docs/logs/` を run 番号と issue 番号で grep する（別のチャットが調べ済みなら指示を出さず、そのログを使う）
-- **数を報告させるときは、名前の一覧も書かせる。後で照合の基準にする数は「略」にさせない（表を全件で書かせる）。後で使いうる副産物の事実（名前・点・日付など）も、有無（「あり」「全員と点あり」）だけにさせず値を表に書かせる**。ただし、在籍・記録の有無・誕生日・出身地など氏名と結びつく属性の一覧は書かせず数だけにする。答えの全文を書かせるときも、その値は伏せさせる（ログは公開の mj-logs に写る。CLAUDE.md「作業ログ」）（2026-12-23 に docs/instruction-template.md から移した）
+- **数を報告させるときは、名前の一覧も書かせる。後で照合の基準にする数は「略」にさせない（表を全件で書かせる）。後で使いうる副産物の事実（名前・点・日付など）も、有無（「あり」「全員と点あり」）だけにさせず値を表に書かせる**。ただし、在籍・記録の有無・誕生日・出身地など氏名と結びつく属性の一覧は書かせず数だけにする。答えの全文を書かせるときも、その値は伏せさせる（CLAUDE.md「作業ログ」）（2026-12-23 に docs/instruction-template.md から移した）
-## mj・mj-logs を取得できないとき
+## mj を取得できないとき
-主な読み方（mj）は `docs/notes/chat-side-operations.md`「読み方」。次の順に試す。
-
-1. **mj**: `add_repo` でつなぎ直す（読み取り）
-2. **mj-logs**（mj をつなげないチャットの予備。public）: `git clone --depth 1 https://github.com/retroeater/mj-logs.git`（読む前に毎回 `git pull`）。
-   ログは `logs/<Chat-Ref>.md`、最新のガイド文書は `guide/HISTORY` の最後の行の SHA の `guide/<SHA>/`（写すのは一部だけで、そのフォルダにあるものが全部。決定〈docs/decisions/〉とほかの docs/notes・rule は読めない。`guide/<SHA>` が前に読んだ版と違えば、指示文を作る前に雛形を読み直す）。
-   写しなので push から数分遅れ、写し漏れもある（`docs/notes/cloud-sessions.md`「作業ログ」、#298・#454）。最終報告が出ているのに `## 報告` が仕上がっていない・無いときは、10分ほど置いて `git pull` し直し、それでも同じなら `## 報告` を貼ってもらう
-3. **平野さんに URL を頼む**: 下のとおり
-
-- **mj も mj-logs も取得できないチャットでだけ、読める最新の最終報告の2行目（公開ログの URL）を頼み、その URL をそのまま使う**（組み立てた URL は開けず、一度読んだ URL は古い版が返る。末尾の `?v=<SHA>` を変えない）。
-  ガイド文書はそのログの末尾のリンク（`guide/<SHA>/`）から読む。読めない・途中の版に見えるときは `## 報告` 節だけを貼ってもらう。
-  **末尾のリンク（`guide/<SHA>/`・`chat-ids/`）が読めないときは、指示文を書く前にその URL を送ってもらう**（読まずに書くと雛形や handover と食い違う）
+主な読み方（mj）は `docs/notes/chat-side-operations.md`「読み方」。`add_repo` でつなぎ直す（読み取り）。だめなら `## 報告` を平野さんに貼ってもらう。**ガイドを読めないまま指示文は書かない。**
-- 指示文の .md を書いたら、mj のクローンで `python3 scripts/check_instruction.py <指示文.md>` を動かす（読むだけ。`gh api` と、公開の mj-logs の raw を読む。CHAT-1223-YKW-02）
+- 指示文の .md を書いたら、mj のクローンで `python3 scripts/check_instruction.py <指示文.md>` を動かす（読むだけ。同じ Chat-Ref のログ・issue は `gh api`、識別子の一覧は公開の mj-logs の raw を読む。CHAT-1223-YKW-02）
+++ b/docs/notes/chat-side-operations.md
-mj-logs（public の写し。数分遅れる）で読むのは、mj に無いもの（`actions/`・`chat-ids/`）と、mj をつなげないチャットの予備（`docs/notes/chat-routines.md`「mj・mj-logs を取得できないとき」）だけ。
+mj-logs（public。`git clone --depth 1 https://github.com/retroeater/mj-logs`、読む前に毎回 `git pull`）で読むのは、mj に無い `actions/`・`chat-ids/` だけ（ログとガイドは無い）。
-- **平野さんは、指示を貼ったら「開始済み」と伝える**（チャット側が予約で読みに行く: `docs/notes/chat-routines.md`「期日とカレンダー」）。指示の完了報告（最終報告2行目の公開ログの URL）を送ることもある。その URL の Chat-Ref のログを mj で読む。単発の確認でも作業ログに書かせる。
+- **平野さんは、指示を貼ったら「開始済み」と伝える**（チャット側が予約で読みに行く: `docs/notes/chat-routines.md`「期日とカレンダー」）。指示の完了報告（最終報告2行目の mj のログの URL）を送ることもある。その URL の Chat-Ref のログを mj で読む。単発の確認でも作業ログに書かせる。
-- **mj をつなげない・読めないチャットでは `docs/notes/chat-routines.md`「mj・mj-logs を取得できないとき」に従う。ログ・ガイドを読めないまま指示文を書かない**
+- **mj をつなげない・読めないチャットでは `docs/notes/chat-routines.md`「mj を取得できないとき」に従う。ガイドを読めないまま指示文を書かない**
-- **最初の識別子は、mj-logs（clone の仕方は `docs/notes/chat-routines.md`「mj・mj-logs を取得できないとき」の2）の `chat-ids/HISTORY` の最後の行の版（`chat-ids/<SHA>.md`）の一覧に無いものを選ぶ**（`MMDD` を問わない。mj の浅い clone では全履歴の一覧を作れない）。
-  一覧は写した時点のもので、以後に始まったセッションは載らないことがある。**本命は受け手側の確認**（CLAUDE.md「Chat-Ref」節）
+- **最初の識別子は、mj-logs（clone の仕方は上の「読み方」）の `chat-ids/HISTORY` の最後の行の版（`chat-ids/<SHA>.md`）の一覧に無いものを選ぶ**（`MMDD` を問わない。mj の浅い clone では全履歴の一覧を作れない）。
+  一覧は書き出した時点のもので、以後に始まったセッションは載らないことがある。**本命は受け手側の確認**（CLAUDE.md「Chat-Ref」節）
-- **指示文はログの「指示」欄にそのまま写り、public の mj-logs に出る。** CLAUDE.md「作業ログ」節がログに書かないとするもの（非公開の URL、シートの ID・URL など）は指示文にも書かず、ブックは `scripts/` の定数名などで呼ぶ
+- **指示文はログの「指示」欄にそのまま写り、題は公開の朝の報告に載る。** CLAUDE.md「作業ログ」節がログに書かないとするもの（非公開の URL、シートの ID・URL など）は指示文にも書かず、ブックは `scripts/` の定数名などで呼ぶ
````

### 手順4: マージ

- 2026-12-25 23:34 JST ごろ、平野さんから「マージ可 CHAT-1225-SIM-10」を受けた。`origin/cloudflare` に新しいコミットは無く、取り込みは不要
- 「判断が必要なこと」の2（claude.ai の skill の直し）は、リポジトリの外の作業の知らせで、マージを左右する問いではないので、指示文の手順4のとおり進めた

## 報告

- 状態: 判断待ち
- ブランチ: work/1225-sim
- ログ: https://github.com/retroeater/mj/blob/work/1225-sim/docs/logs/CHAT-1225-SIM-10.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1225-sim
- 確認用URL: なし（画面は変わらない）
- マージ: 未（手順3まで済み。マージと mj-logs の `logs/`・`guide/` の削除は手順4）
- issue: なし
- 判断が必要なこと:
  1. マージしてよいか。よければ `マージ可 CHAT-1225-SIM-10`。公開の mj-logs に新しいログとガイドが写らなくなり、続けて今ある `logs/`・`guide/` を今の版から消す（過去の版は履歴に残り、公開のまま見られる）。`actions/`・`chat-ids/` は残り、朝の報告の5・13・14節の項目は前と同じ
  2. claude.ai の skill `shijibun-kata` と `ohayo-morning-report` が、mj-logs の `logs/`・`guide/` を読む・リンクする書き方のまま。リポジトリの外なので Code からは直せない。推奨は、マージの前後にチャット側で直すこと（mj をつなげないチャットの予備の読み方、識別子を選ぶときの `logs/` の確かめ、朝の報告のログのリンクと8節の題）
- 未確認の項目:
  - 仮置き: 鍵の形を含むログの題・判断・着手日時の文は、公開の朝の報告の5・13節に載せない（写しをやめると、伏せる仕組みが無くなるため足した）
  - 仮置き: 8節の受け渡しの中間のファイル `actions/secret-scan.tsv`（当たったときだけできる）をやめた。今は無いファイル
  - mj-logs の実際のワークフローでの動き（手順4で、マージの後の同期で確かめる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 390b77bc）: https://github.com/retroeater/mj-logs/tree/main/guide/390b77bc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/390b77bc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/390b77bc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/390b77bc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/390b77bc/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5ac3c648.md

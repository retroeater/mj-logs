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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 390b77bc）: https://github.com/retroeater/mj-logs/tree/main/guide/390b77bc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/390b77bc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/390b77bc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/390b77bc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/390b77bc/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5ac3c648.md

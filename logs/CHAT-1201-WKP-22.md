# CHAT-1201-WKP-22

- 着手日時: 2026-12-01
- 対象issue: なし
- ブランチ: work/1201-wkp
- 着手時HEAD: 21e9d872a

## 指示

【Claude作成】Claude Code 向け指示：WKP 系列（CHAT-1201-WKP-17〜21）の振り返りの申送りを、雛形と定型作業の文書に書く
Chat-Ref: CHAT-1201-WKP-22
マージ: 承認済み（チャットで。2026-12-01、平野さん。docs だけの変更。条件は「止まる条件」のとおり）
貼る時機: いつでも（CHAT-1201-WKP-21 の完了の後）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
2026-12-01 の WKP 系列（CHAT-1201-WKP-17〜21）の振り返り（Fable 5.2 のレビュー済み）の知見のうち、手順に落とせる2点を、指示文の雛形とチャット側の定型作業の文書に書く。振り返りの記録を docs/decisions/operations.md に残す。

### 決定（平野さん、2026-12-01）
- WKP 系列の振り返りの申送りを行う（中身はチャット側の案）
- この指示は docs だけの変更なので、完了報告のうえ cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| (1) 洗い出しの対象と差分の範囲がずれ、見つかったのに直せない箇所が残った。WKP-17 は範囲を月次の2本に絞り、ほかのワークフローの働かない分岐が残って WKP-18 が増えた。WKP-18 は洗い出しに scripts/ を入れたのに差分の範囲から外し、scripts/sync_live_calendar.py の `SCHEDULE_EVENT` が #564 に残った | 推論的センサー（Code の着手前の確認）＋ガイド文（雛形の1行） | 指示文ごとに範囲が違い、テスト・hook では判定できない。Code は0章の後に「洗い出しの対象」と「差分の範囲」を突き合わせられる |
| (2) 指示文の手順の括弧の中に、コードを開かずに書いた事実（「効くのは 2027-01-02 の朝の報告から」）が入った。「前提に開いた場所を添える」の決まり（chat-routines.md「指示の種類ごとの確かめ」）は、対象が「前提」だけで、手順・コメントの文面は漏れていた。Code の自己レビューが見つけたが、先にコードを読ませていれば WKP-20 と WKP-21 は1本で済んだ | ガイド文（既存の行の対象を広げる。新しい行は足さない） | 書くのはチャット側で、機械では事実かどうかを判定できない。既存の決まりの書き方（対象）の不足なので、行を増やさず直す |

- (1) の書く場所の案: docs/instruction-template.md の、範囲を書く行（「変更は docs のみ」…「古い記述をリポジトリ全体で洗い出させる指示では、CLAUDE.md・docs/handover.md も範囲に含める」の行）に続けて、「洗い出し（grep）の対象にした場所は、差分の範囲（止まる条件）にも全部入れる。仕組みを外す指示は、範囲をファイル名で並べず『外す仕組みを参照する箇所すべて（ワークフロー・部品・スクリプト・文書）』と書く」の趣旨を、規則と理由の一句で足す。あわせて CLAUDE.md の着手前の確認に、Code が洗い出しの対象と差分の範囲を突き合わせ、食い違えば着手前に報告する手順を足せるか、残り容量を測って決める（入らなければ雛形の行だけにし、理由をログに書く）
- (2) の書く場所の案: docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「どの種類の指示でも、前提にデータ・コード・過去の指示の経緯を書くとき」の行の対象を、「前提・手順・issue に書かせるコメントの文面など、指示文のどこに書くときも」に広げる。動きを変える指示で「いつから・どう見えるか」を書くときは、チャット側が断定せず、Code に判定のコードを読ませて書かせる、の一句を添える
- 事例（WKP-17〜21 の経緯）は規則の行に書かず、docs/decisions/operations.md の今日の節（と、必要なら docs/notes/handover-archive-2026.md）に書く
- 振り返りで確かめた、前回の約束（CHAT-1102-WKP-12 の節・CHAT-1102-AIC-15 の節）の結果:
  - 守れた: 予定に未来の指示の番号を書かない。リポジトリ全体の洗い出しに CLAUDE.md・docs/handover.md を含める（WKP-17 だけ。WKP-18 の範囲には入れていない。該当は無かった）
  - 半分: 担当の issue（#564）の当日のコメントを先に読む（12/1 の確かめでは #568・CSV・#506 の後に読んだ。報告の前には読んだ）
  - 守れなかった: 前提に開いた場所を添える（上の (2)）
- 振り返りのほかの点（operations.md の節に事実として書く）:
  - WKP-19 で run-monthly の終わりが 02:07 ごろから 05:30 ごろに延びたが、1/1 02:30 JST に予約を置いていたほかの系列（MCK の月次運用チェック、PRP の 301 の集計）に知らせなかった（振り返りの後に伝言を渡した）。所要や時刻を変える指示では、その実行の後に置かれた予約・予定をカレンダーで探して担当に知らせる
  - 12/1 の【R#564】の予定を、指示文を渡した時点で【済】にした（「schedule を外す」が済む前。同日中に済み、後から追記した）
  - 新しいチャットへ引き継ぐ（プロジェクトの文書「申送り-WKP-2026-12-01」）。1/1・1/2 の確かめの予約は引継ぎ先で入れ直す
- 約束（次の WKP の振り返りで確かめる）: (a) 洗い出しの対象と差分の範囲が一致していたか (b) 指示文に書いた事実に、開いた場所か（要確認）が付いていたか (c) 所要・時刻を変えた指示で、ほかの系列の予約を探して知らせたか

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。追記先（docs/instruction-template.md・docs/notes/chat-routines.md・CLAUDE.md の着手前の確認の箇所）の今の内容を読み、容量制限のある文書は残り容量（上限・警告域との差）を測ってログに書く
2. 前提の (1)(2) を書く（規則と理由の一句だけ。事例は書かない）。同じ趣旨の記述があれば置き換え・拡張し、処理をログに書く。docs/decisions/operations.md に今日の節（CHAT-1201-WKP-22）を足し、前提の「前回の約束の結果」「ほかの点」「約束」を書く
3. テストと容量の検査（check-assets.yml が見る上限。作業ブランチの push で動く）が通ることを確かめ、origin/cloudflare をマージしてから cloudflare へマージする

## 止まる条件
- 同じ論点の issue がある、または他のセッションの着手中コメントがある
- 追記先の記述と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい）
- 容量制限のある文書が、足すと上限を超える（警告域に入るだけなら進め、ログに書く。超えるなら足さずに止まり、削る候補を書く）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- 差分が、docs/instruction-template.md・docs/notes/chat-routines.md・CLAUDE.md（着手前の確認の1か所）・docs/decisions/operations.md・docs/notes/handover-archive-2026.md・docs/logs/ のこのログのほかに及ぶ
- テストか容量の検査が失敗する
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-22.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾は指示文の最後の行と一致
- 同じ Chat-Ref のコミット 0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。ガイド文に規則を足す指示で、「知見 → 選んだ層 → 理由」の表がある（CLAUDE.md「Chat-Ref」）
- 作業ブランチ: ローカル・リモートとも origin/cloudflare に入っている → `git merge --ff-only origin/cloudflare`（Already up to date、21e9d872a）
- 同じ論点の issue の検索（「洗い出し 範囲」「振り返り WKP」「指示文 範囲 ずれ」）: 該当なし（#528・#565・#601・#298・#176・#419 は別の論点）
- 未マージの work/ ブランチで、docs/instruction-template.md・docs/notes/chat-routines.md・CLAUDE.md・docs/decisions/operations.md を変えているものは無い

### 手順1（追記先と残り容量）

- docs/instruction-template.md 18行（範囲を書く行）: 「変更は docs のみ」…「古い記述をリポジトリ全体で洗い出させる指示では、CLAUDE.md・docs/handover.md も範囲に含める（見つかっても直せず往復が増える）」。容量は 11,719 bytes（警告域 12,288・上限 14,336、check-assets.yml の「ガイド文書のサイズを確認」）
- CLAUDE.md「Chat-Ref」の着手前の確認（91行）: 4点（同じ Chat-Ref・XXX の重複・0章ゲート・issue の state）。容量は 23,298 bytes（警告域 25,600・上限 27,648）
- docs/notes/chat-routines.md 80行（「どの種類の指示でも、前提にデータ・コード・過去の指示の経緯を書くとき」）。容量の上限は無い
- 同じ趣旨の記述: docs/notes/chat-side-operations.md「書く前に実物で確かめる」（81〜82行）にも「目的」「前提」の事実に（要確認）を付ける決まりがあり、対象が「目的」「前提」だけで同じ漏れがある。差分の範囲（止まる条件）に chat-side-operations.md が無いので触っていない（chat-routines.md の行を広げたので、チャット側の定型作業の側では足りる。chat-side-operations.md の対象も広げるかは次の WKP の振り返りか別の指示で）

### 手順2

- docs/instruction-template.md: 18行の末尾に「洗い出し（grep）の対象にした場所は、差分の範囲（止まる条件）にも全部入れる。仕組みを外す指示は、範囲をファイル名で並べず『外す仕組みを参照する箇所すべて（ワークフロー・部品・スクリプト・文書）』と書く（範囲の外で見つかった箇所が残り、続きの指示が増える）」を足した。11,719 → 12,105 bytes（警告域の内）
- CLAUDE.md: 着手前の確認を「4点」から「5点」にし、「洗い出させる対象と差分の範囲（止まる条件）の食い違い」を足した（当たれば着手せず報告して止まる、の既存の扱いに乗る）。23,298 → 23,378 bytes（警告域の内）。容量に余裕があったので、雛形の行だけにせず両方に足した
- docs/notes/chat-routines.md 80行: 対象を「データ・コード・過去の指示の経緯を、前提・手順・issue に書かせるコメントの文面など指示文のどこに書くときも」に広げ、「動きを変える指示で『いつから・どう見えるか』を書くときは断定せず、Code に判定のコードを読ませて書かせる」を足した。新しい行は足していない（既存の行の置き換え）
- docs/decisions/operations.md: 今日の節（CHAT-1201-WKP-22）に、足したもの・前回の約束の結果・ほかの点・約束を書いた。事例（WKP-17〜21 の経緯）は規則の行に書かず、この節に書いた。docs/notes/handover-archive-2026.md は使っていない（operations.md の節で足りる）

### 手順3

- `python3 -m unittest discover -s scripts/tests` → OK
- 作業ブランチの push（dfb40a641）で check-assets.yml の run 46653024163 が success（ジョブ check の全ステップ success。「ガイド文書のサイズを確認」を含む）

### マージ

- push 直前に再 fetch（cloudflare に新しいコミット無し、取り込みは不要）、テスト `OK`、`git merge-base --is-ancestor origin/cloudflare HEAD` 真
- `git push origin work/1201-wkp:cloudflare` → `21e9d872a..76726321b`
- docs だけの変更なので、サブエージェントの差分レビューは行っていない（docs/notes/self-review.md「対象」）

## 報告

- 状態: 完了
- ブランチ: work/1201-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-WKP-22.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-wkp
- 確認用URL: なし
- マージ: 済（76726321b）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 76726321）: https://github.com/retroeater/mj-logs/tree/main/guide/76726321

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/76726321/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/76726321/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/76726321/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/76726321/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/76726321/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/76726321/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

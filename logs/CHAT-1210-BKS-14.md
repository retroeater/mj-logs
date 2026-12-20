# CHAT-1210-BKS-14

- 着手日時: 2026-12-10
- 対象issue: なし（手順3で起票）
- ブランチ: work/1210-bks
- 着手時HEAD: 635f0eaa50（origin/cloudflare。work/1210-bks を fast-forward）

## 指示

【Claude作成】Claude Code 向け指示：BKS の振り返りの申送り（止まる条件の書き方を1行拡張し、同期の件数を status.md に出す件を issue にする）
Chat-Ref: CHAT-1210-BKS-14
マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たさなければマージせず止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-bks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1210-bks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

書籍の系列（BKS、CHAT-1127-BKS-01〜CHAT-1210-BKS-13）の振り返りの知見のうち、機械的に確かめられる手順に落とせる2つを、ガイド文と issue に残す。実装はこの指示に含めない。

### 決定（2026-12-10、平野さん）

- この申送りは、下の「止まる条件」を満たせばプレビュー・文面の確認なしでマージしてよい

### 前提（チャット側。平野さんの決定ではない）

- チャット側の判断: 知見と落とす先は次の表のとおり。

| 知見 | 選んだ層 | 理由 |
| --- | --- | --- |
| 同期のジョブ（mj_書籍など）の件数（追加・更新・削除・警告）は run のサマリにしか出ず、チャット側は mj-logs の `actions/status.md` で成否しか読めない。件数を確かめるだけの調べの指示が要った（CHAT-1210-BKS-12） | 計算的センサー（issue に起票。実装は担当の系列） | `scripts/actions_status.py`（要確認）が書き出す表に件数を足せば、仕組みで読める。実装はワークフロー・スクリプトの変更で、申送りの範囲を超えるので issue にする |
| 止まる条件を「同期の dry-run の更新が 0」と絶対値で書き、ほかの系列の楽天データの取り直し（CHAT-1209-PRP-133）による更新1件で止まった（CHAT-1209-BKS-08）。Code が自分で、変更前の cloudflare で同じ dry-run を回して同じ結果になることを確かめ、差分と無関係と切り分けた | ガイド文（docs/notes/chat-side-operations.md「止まる条件と検証の指定」） | 指示文の書き方の規則で、テスト・hook では確かめられない。受け手の手順（推論的センサー）にすると、指示文に書かれた絶対値の条件が先に当たって止まるので、書く側の規則にする |

- チャット側の案（文面は実物に合わせて変えてよい）: 「止まる条件と検証の指定」の3つめの行「止まる条件で数値の増減を見るときは、別名の寄せなど正しい理由で動く場合を想定して書く。外の通信（HEAD・API）で動く数は、同じ実行をもう1回行い、それでも外れたら止まる、の形にする」（ガイド 77e3198b の docs/notes/chat-side-operations.md:139 の2行下あたり。要確認）に、次の趣旨の一句を足す: 「シート・外部のデータに依る件数（同期の dry-run の追加・更新・削除など）は、絶対値（0件）でなく、変更前の `origin/cloudflare` で同じ実行をした結果と同じか、で書く」
- 事例（BKS-08 の経緯）はガイド文に書かず、`docs/notes/handover-archive-2026.md` に「2026-12-10 の申送り〈BKS〉」の節として1〜2行で置く
- 振り返りのほかの知見（指示の前に issue の状態・未マージの work/ との重なり・参照している文書を確かめる）は、既存の規則（chat-side-operations.md「書く前に実物で確かめる」「指示文の書き方・渡し方」）と同じなので、規則は足さない

## 手順

1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。論点は2つ: (a) ワークフローの件数・サマリを mj-logs の `actions/status.md`・運行表に出す (b) 止まる条件を変更前のブランチの結果との一致で書く。あわせて追記先（chat-side-operations.md「止まる条件と検証の指定」の節の全文）と、`handover-archive-2026.md` の「〜から外した記述」の節を読み、前に意図して外した行を足し戻すことにならないかを確かめる。
2. ガイド文を直す。chat-side-operations.md の残り容量（上限・警告域との差。上限の定めは CLAUDE.md のガイド4文書の規則が指す文書）を、直す前と後で測ってログに書く。上の案の一句を既存の行の拡張として足し（行を増やさない）、事例は handover-archive-2026.md に置く。ガイド文書を直すときの決まり（「最終更新」など）は CLAUDE.md のとおり。
3. (a) を issue に起票する。本文に書くこと: 目的（同期のジョブの件数をチャット側が mj-logs で読めるようにする）、対象の候補（件数をサマリに出しているワークフローを洗い出して名前の一覧で書く。sync-books-calendar.yml・sync-dojo-calendar.yml など、要確認）、出す先の案（`actions/status.md` の表の列か、ワークフローごとの節の下の1行）、氏名と結びつく属性を出さないこと（件数だけ）、経緯は CHAT-1210-BKS-12 のログの `## 報告` から引用。担当の系列は決めずに書く。決定（この指示の「決定」と、足した規則）を docs/decisions の該当の分野のファイルに書く。

## 止まる条件

- 手順1で同じ論点の open issue が見つかった（(a) だけ見つかったときは、起票せずその issue にコメントで足し、(b) は進めてよい。処理を報告に書く）
- 追記先の今の内容と案が矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- 足した後の chat-side-operations.md が容量の警告域に入る、または上限を超える（足す前から警告域なら、足した増分をバイト数で報告に書いて止まる）
- 作業ブランチの差分に、CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/・docs/decisions/ 以外のファイルの変更が入る（取り込みで入るものを除く）。範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しはマージしてよい
- 未マージの work/ ブランチが chat-side-operations.md の「止まる条件と検証の指定」の節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足した一句の直す前と後の全文、容量の前後、起票した issue の番号と題を書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-BKS-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし。指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。手順0: 「指示」欄の末尾は指示文の最後の行と一致
- work/1210-bks はリモートにあり、BKS-13 でマージ済み。ローカルは origin/cloudflare の祖先なので `git merge --ff-only origin/cloudflare` で進めた（635f0eaa50）
- ガイドに規則を足す指示の「知見 → 選んだ層 → 理由」の表: 指示文の前提にある

### 手順1: 同じ論点の issue・追記先・外した記述

- issue の検索（REST の `search/issues`、`is:issue`、open とクローズ済み）: 「status.md 件数」「actions_status」「サマリ 件数」「同期 件数」「status.md 列」「止まる条件 dry-run」「止まる条件 変更前」「止まる条件 絶対値」
  - (a) と同じ論点の issue は無い。近いのは #564（GitHub Actions の整理、open）の「⑤ ダッシュボードの生成（mj-logs の `actions/index.html`。`scripts/actions_status.py` と同じデータから）」だが、実行の成否の一覧で、ジョブの件数は書いていない（本文とコメントに「件数」の語が無い）。別の論点として起票し、本文の「関係」に #564 を書いた
  - (b) と同じ論点の issue は無い
- 追記先（docs/notes/chat-side-operations.md「止まる条件と検証の指定」、137行目からの4行）の全文を読んだ。案と矛盾する記述は無い。3つめの行が「数値の増減」「外の通信で動く数」を扱っているので、その行の拡張にした
- docs/notes/handover-archive-2026.md の「〜から外した記述」の節（2026-09-28・10-06・10-09・10-10・10-12・10-16・10-20）に、外部のデータに依る件数の書き方を外した記録は無い。近いのは 729 行目の「通信の揺れで動く数」（CHAT-1013-ACF-12 の事例。今の3つめの行の前半の出どころ）で、足し戻しにはならない
- 未マージの work/ ブランチで chat-side-operations.md を変えているもの: なし

### 手順2: ガイド文

容量（`check-assets.yml` の値: 警告域 25600・上限 27648。純増の検知は比較元より大きく、かつ FLOOR 23552 を超えたとき）:

| | バイト | 警告域との差 | 上限との差 | FLOOR との差 |
|---|---|---|---|---|
| 直す前 | 23454 | 2146 | 4194 | 98 |
| 直した後 | 23548 | 2052 | 4100 | 4（超えない） |

- 案の文面のまま足すと 23614（純増の検知のしきい値を 62 超え、文書の冒頭の「足した分と同じ量を docs/notes/ へ移す」が効く）だったので、一句を詰めた。「シート・外部のデータ」を「外部のデータ」に、「同期の dry-run など」の例と「での同じ実行と同じか、で書く」を「との一致で書く」にした（同期の dry-run の例は handover-archive-2026.md の事例に書いた）
- 行は増やしていない（既存の3つめの行の拡張）

直す前（3つめの行）:

> - **止まる条件で数値の増減を見るときは、別名の寄せなど正しい理由で動く場合を想定して書く。** 外の通信（HEAD・API）で動く数は、同じ実行をもう1回行い、それでも外れたら止まる、の形にする

直した後:

> - **止まる条件で数値の増減を見るときは、別名の寄せなど正しい理由で動く場合を想定して書く。** 外の通信（HEAD・API）で動く数は、同じ実行をもう1回行い、それでも外れたら止まる形に、外部のデータに依る件数は0件でなく変更前の `origin/cloudflare` との一致で書く

- 事例は docs/notes/handover-archive-2026.md の末尾に「## 2026-12-10 の申送り〈BKS〉」の節（2行）として置いた
- chat-side-operations.md に「最終更新」は無い。Chat-Ref は書いていない（.claude/rules/guide-docs.md）
- コミット: 06d19c4754

### 手順3: issue と決定

- 起票: #742「同期のジョブの件数（追加・更新・削除・警告）を mj-logs の actions/status.md に出す」（ラベル「分野: 自動化」）。本文: 目的・経緯（CHAT-1210-BKS-12 のログの `## 報告` の状態と未確認の項目を引用）・対象の候補・出す先の案（A: 表の列、B: 節の下の1行）・件数だけを出すこと・担当の系列は決めない・関係（#564・#498）
- 対象の候補はコードで確かめた: sync-books-calendar.yml（`sync_books_calendar.py`）・sync-birthday-calendar.yml（`sync_birthday_calendar.py`）・sync-dojo-calendar.yml（`sync_dojo_calendar.py`）・sync-yotei.yml（`sync_live_calendar.py`）
- 決定: docs/decisions/operations.md（運用〈指示文の書き方〉の分野）に、この指示の決定と知見の表を書いた

### マージ

- 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真を確かめ、`git push origin work/1210-bks:cloudflare`（635f0eaa50..6667d7a338）。差分は docs/notes/chat-side-operations.md・docs/notes/handover-archive-2026.md・docs/decisions/operations.md・docs/logs/ だけ
- マージした時点の chat-side-operations.md は 23548 バイト

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  1. 足した一句は、案の文面のままだと純増の検知のしきい値を 62 バイト超えるため詰めた。直す前は「外の通信（HEAD・API）で動く数は、同じ実行をもう1回行い、それでも外れたら止まる、の形にする」、直した後は「外の通信（HEAD・API）で動く数は、同じ実行をもう1回行い、それでも外れたら止まる形に、外部のデータに依る件数は0件でなく変更前の `origin/cloudflare` との一致で書く」。「シート」「同期の dry-run」の例は事例（archive）の側にしかない。例を行に戻すなら、同じ量を docs/notes/ へ移す整理が要る
  2. 容量は 23454 → 23548 バイト（警告域 25600 まで 2052、上限 27648 まで 4100、純増の検知のしきい値 23552 まで 4）。次に足すと純増の検知が警告する

## 報告

- 状態: 完了（chat-side-operations.md「止まる条件と検証の指定」の3つめの行を拡張し、事例を handover-archive-2026.md に置いた。同期の件数を status.md に出す件を #742 に起票した）
- ブランチ: work/1210-bks
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1210-BKS-14.md
- 比較URL: https://github.com/retroeater/mj/compare/635f0eaa50...work/1210-bks
- 確認用URL: なし
- マージ: 済（6667d7a338）
- issue: #742「同期のジョブの件数（追加・更新・削除・警告）を mj-logs の actions/status.md に出す」（起票）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md

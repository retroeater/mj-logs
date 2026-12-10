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

## 報告

- 状態: 対応中
- ブランチ: work/1210-bks
- ログ: https://github.com/retroeater/mj/blob/work/1210-bks/docs/logs/CHAT-1210-BKS-14.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1210-bks
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 635f0eaa）: https://github.com/retroeater/mj-logs/tree/main/guide/635f0eaa

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/635f0eaa/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/635f0eaa/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/635f0eaa/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/635f0eaa/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/635f0eaa/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/635f0eaa/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bb70698f.md

# CHAT-1223-OPS-10

- 着手日時: 2026-12-23
- 対象issue: #426（コメントだけ）・#677（題・本文・コメント）
- ブランチ: work/1223-ops
- 着手時HEAD: d05af98a63

## 指示

【Claude作成】Claude Code 向け指示：道場部ゲストの 12/28 の作り直しを同期と同じ読み方で確かめ、#677 を Sonnet 5.6 に読み替える
Chat-Ref: CHAT-1223-OPS-10
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-ops を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-ops の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-ops を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
(1) 平野さんがカレンダー「mj_道場部ゲスト」で作り直した 2026-12-28 の予定が、同期から見て「手で入れた予定」になっているか（画像が差し替わっても書き戻されないか）を、同期と同じ読み方で確かめて証跡を残す。(2) #677（open）を Sonnet 5.6 に読み替える。変わるファイルは docs/logs と docs/decisions だけ（コード・ワークフロー・カレンダーは変えない。#426 はコメントだけ、#677 は題・本文・コメント）。
決定（2026-12-23、平野さん）

* 道場部ゲストの 12/28 の予定は、消して新しく作り直した（平野さんの申告。CHAT-1222-OPS-09 の決定「作り直しで守る」の実施）
* #677（Sonnet 5.5 の採用・advisor tool・`opusplan` の保留）は、Sonnet 5.6 を対象に読み替えて保留を続ける。Opus 5.6 での使用量を1〜2週間見てから決め直す（今 Sonnet 5.6 を定型の系列で試す案・#677 を閉じる案は採らない）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 12/28 の確かめは、sync-dojo-calendar.yml の `apply` なしの手動実行（カレンダーには書かない）で行う。手で入れた予定なら、12月の画像（12/28 は別の名前）との食い違いとして結果に出るはずで、12/28 への書き換え・削除・追加の予定は出ないはず（scripts/sync_dojo_calendar.py の `plan_changes()` の、手で入れた予定のある日の扱いから）
* チャット側が確かめたこと（2026-12-23）: 2026-12-23 04:00 JST の run-daily の X の投稿の変換は `claude-sonnet-5-6` で成功した（新しい投稿1件を変換。CHAT-1222-OPS-07 の「未確認の項目」の1つ目は済み）。朝の報告のタスクは `claude-opus-5-6` での初回が成功した
* #677 の題は「使用量の節約案（保留）: Sonnet 5.5 の採用・advisor tool・opusplan」（2026-12-22 に REST で確かめた）。docs/notes/chat-side-operations.md「指示文の書き方・渡し方」にも #677 と Sonnet 5.5 を指す記述があるが、ガイド文書はこの指示では変えない（次にその文書を直す指示に入れる）

手順

1. #426・#677 に着手中のコメントを残す（他セッションの着手中コメントがあれば止まる）。sync-dojo-calendar.yml を `apply` なしで手動実行し（cloudflare の上でよい）、結果から 12/28 について次を確かめて `## 報告` に書く: その日の予定の件数と題／同期の目印（`_is_ours()` が真になる印）の有無／結果に 12/28 への書き換え・削除・追加の予定が無いこと／画像との食い違いとして挙がっているか。あわせて、12/28 のほかの日に、書き換え・削除・追加の予定や保留が出ていないかも書く。
2. 手順1の結果を #426 にコメントで足す（12/28 は「桜川姫子」が正しく、平野さんが 2026-12-23 に作り直した。同期はこの日を変えない／変えうる、のどちらだったか）。同期の目印が残っていた・複数の予定があった・12/28 への変更の予定が出たときは、直さずに `## 報告` の「判断が必要なこと」に、平野さんの手順（何を消し、何を作るか）を添えて書く。
3. #677 の題と本文の「Sonnet 5.5」を「Sonnet 5.6」に読み替え（本文の経緯の記録として要る 5.5 の記述は残し、今の対象が 5.6 であることが分かるようにする）、決定（上の2つ目）をコメントで足す。状態・ラベルは変えない。

止まる条件

* 他セッションの着手中コメントがある
* sync-dojo-calendar.yml の手動実行が失敗した（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）・セッションのトークンで起動できない（平野さんの画面の操作として「判断が必要なこと」に書いて、手順3は進める）
* `apply` を付けた実行・カレンダーへの書き込みが要ることになった（行わずに止まる）
* 差分が docs/logs・docs/decisions のほかに及ぶ（マージせずに止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-OPS-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d05af98a.md

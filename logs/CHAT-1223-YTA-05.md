# CHAT-1223-YTA-05

- 着手日時: 2026-12-23
- 対象issue: #802
- ブランチ: work/1223-yta-recheck
- 着手時HEAD: 7b85ae0089

## 指示

【Claude作成】Claude Code 向け指示：層1の全件確認で、取れなかった動画をもう一度確かめてから「取得不可」にする（#802）
Chat-Ref: CHAT-1223-YTA-05
マージ: 条件つき承認
貼る時機: いつでも（CHAT-1223-YTA-04 はマージ済み。12/29 までに貼る。最初に効かせたいのは 2026-12-30〈水〉04:00 の全件確認）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-yta-recheck を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-yta-recheck の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-yta-recheck を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
YouTube API が一時的に一部の動画を返さなかったときに、見られる動画を「取得不可」と誤って判定し、放送対局の公開カレンダーから予定が消えるのを防ぐ（#802）。
決定（2026-12-23、平野さん）

* 週1の全件確認で取れなかった動画だけをもう一度確かめ、2回とも取れなければ「取得不可」にする

前提（チャット側。平野さんの決定ではない）

* 事実: 書き込みなしの実行で20本が誤って「取得不可」と判定され、約7分後の実行では0本だった（docs/logs/CHAT-1223-YTA-04.md「見つけたこと」）
* チャット側の判断: 2回目の前に置く待ち時間は、実行時間を大きく延ばさない範囲で Code が決め、理由をログに書く。すでに「取得不可」の動画は、もう一度確かめる対象に入れなくてよい（1回目で取れれば、今までどおり戻る）
* 平野さんには、YouTube の不調が2回目まで続けば防げないことを伝えてある

範囲

* 変えるのは全件確認（`--mode verify`）だけ。毎日の新着・配信終了日時の取り直し・古い行の削除の動きは変えない

手順

1. #802 に着手中を残し、確かめ直しを足す。サマリに「1回目で取れなかった本数」「2回目で取れた本数」を出す。テストを足す（1回目だけ欠けた動画は取得不可にならない、2回とも欠けた動画は取得不可になる、確かめ直しを外すと落ちる）
2. 書き込みなし（`apply` 無し・`verify` あり）の手動実行を作業ブランチで行い、成功と本数を読む（シートを読むので 03:45〜05:00 JST は避ける）。関係する説明（docs/notes・コメント）を今の動きに直す
3. 自己レビューと検査の後にマージし、#802 に結果を書いて閉じる（「状況:」のラベルを外す）

止まる条件

* 確かめ直しが `docs/notes` の API の使用量の前提を大きく超える（追加が100ユニットを超える見込み）
* 試しの実行で、2回とも取れなかった新しい動画が10本を超える（YouTube 側の不調か、作りの誤りを疑う）
* #802 に他セッションの着手中コメントがある
* 未マージの work/ ブランチが `fetch_live_channel_raw.py` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-YTA-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c2ac3526.md

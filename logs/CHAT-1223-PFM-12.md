# CHAT-1223-PFM-12

- 着手日時: 2026-12-23
- 対象issue: #593・#798
- ブランチ: work/1223-pfm-shift
- 着手時HEAD: f44bc73b22

## 指示

【Claude作成】Claude Code 向け指示：成績詳細の表のずれ（#593、#798 の案20）を今の本番で測り直し、出なければ閉じる
Chat-Ref: CHAT-1223-PFM-12
マージ: 条件つき承認
貼る時機: いつでも（ほかの PFM の指示と同時に動かすときは別のセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-pfm-shift を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm-shift の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-pfm-shift を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
10月に 1100px の幅で3回だけ出た、表の行が大きく動くずれ（0.3816）が、読み込みの作りが変わった今の本番でも起きるかを確かめる。起きなければ #593 を閉じ、起きて原因が分かれば直す。
決定（2026-12-23、平野さん）

* #798 の案20（#593）は、今の本番で測り直し、出なければ終わりにする（閉じる）。再び出たときは、原因が分かれば直し、分からなければ報告して伺う
* #798 の案19（CSS をページの種類ごとに分ける）はやらない（2026-12-22 の採用を置き換える）

前提（チャット側。平野さんの決定ではない）

* 案19 で平野さんに示した見積もり（2026-12-23 の cloudflare、gzip -9。クラス名と ID の有無で数えた概算）: `style.min.css` は 18,872 バイトで、代表の11ページが使う分は約6,200〜10,200。使わない分は 200KB/s の回線で約0.05秒。種類をまたぐたびに別の CSS を読むことになる
* ずれの記録と調べ方の案は #593 の本文とコメントにある。10月の後に、Bootstrap を外す・JS の圧縮・共通ナビの作り直しなどが本番に入った
* チャット側の判断: 測る回数は 1100px で60回、390px で20回。時刻帯を2つ以上に分ける（外部の写真の応答の差を見るため。#593 の 2026-10-17 の決定）。遅い写真・遅い JS を手元で再現した条件も足す

手順

1. 本番の `/rh_results_detail.html` を前提の回数だけ測る（毎回新しい context、UA に `mj-internal`、回数制限〈docs/notes/cloudflare.md の Rate limiting〉に当たらない間隔）。ずれの合計、動いた要素、動く前後の矩形、その直前に届いた読み込みを、出た回はすべて、出なかった回は件数でログに書く。あわせて手元で、外部の写真・`navbar`・ページの JS を1つずつ遅らせて、表の行が動くかを見る。
2. 結果で分ける:
   * 本番でも手元でも、表の行の 0.1 を超えるずれが出ない: 直さずに #593 に結果をコメントして閉じる（「状況:」ラベルがあれば外す）
   * 出て、原因が分かった: 見た目を変えない最小の直しを入れ、直す前は出て直した後は出ないことを同じ条件で確かめる。テストを足し、全件を流し、自己レビューを受けてマージする。本番で確かめて #593 を閉じる
   * 出て、原因が分からない・見た目が変わる直しになる: 直さずに報告して止まる
3. #798 の表の案19（やらない）・案20（結果）を直し、結果をコメントする（#798 は閉じない）。

止まる条件

* 直しが `rh_results_detail.html` と、その生成・JS・CSS の外に及ぶ
* 本番の要求が回数制限に当たった: 測るのをやめ、30分以上あけて残りを1回だけ続ける。また当たれば、そこまでの回数で判断できるかを報告に書いて止まる
* 未マージの work/ ブランチが、直す関数・規則と同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 511a12ee）: https://github.com/retroeater/mj-logs/tree/main/guide/511a12ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/78274806.md

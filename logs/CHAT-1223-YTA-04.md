# CHAT-1223-YTA-04

- 着手日時: 2026-12-23
- 対象issue: 着手前に探し、無ければ起票する
- ブランチ: work/1223-yta-prune
- 着手時HEAD: 7a5f74f20d

## 指示

【Claude作成】Claude Code 向け指示：YouTube の取り込みデータ（層1）の古い行を、週1回の全件確認のときに自動で消す

Chat-Ref: CHAT-1223-YTA-04

マージ: 承認済み（チャットで）

貼る時機: CHAT-1223-YTA-03 の完了または判断待ちの後（別のセッションに貼るなら、いつでも）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-yta-prune を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-yta-prune の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-yta-prune を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
YouTube API の規約（API キーで取った情報は30日以内に更新するか消す）に近づけるため、層1（`data/live_channel_raw.jsonl`）に残っている、同じ動画の古い行を週1回消す。

### 決定（2026-12-23、平野さん）
- 層1の古い行は、週1の全件確認のときに自動で消す（層1を「末尾への追記だけ」にしていた形を置き換える）
- 次の条件をすべて満たせば、Code がマージしてよい（リポジトリのデータの削除に当たることを伝えたうえでの承認）:
  - 消す前と後で、動画の本数と、動画ごとの最新の行が完全に同じである
  - 1本でも違えば、何も消さずに止まる作りになっている
  - テスト・検査・レビューがすべて通る

### 前提（チャット側。平野さんの決定ではない）
- 事実（2026-12-23 朝の cloudflare で数えた）: 19,115行・14,631本で、古い行は 4,484行。層1を読む処理は、見た範囲ではどれも動画ごとの最後の行だけを使っている
- 平野さんには、Git の過去の履歴には残ること、最初に消えるのは 12/30（水）04:00 の自動実行であることを伝えてある。Git の履歴は書き換えない
- チャット側の判断: 消すのは全件確認（verify）が成功した後だけ。毎日の新着の取り込みは今までどおり追記だけにする。残す行の並びは「各動画が最初に現れた順」（`load_latest_videos()` の並び）を案とする
- 見えなくなった動画（状態: 取得不可）の最新の行は、この指示では消さない（扱いは後で平野さんに伺う）

## 手順
1. 同じ目的の issue を探し（クローズ済みも含む）、無ければ起票して着手中を残す。層1を読む処理をすべて洗い出し、古い行・行の順番・行数を使うものが無いことを確かめる。そのうえで、古い行を消す処理と、消す前後の照合（決定の条件。合わなければファイルを変えずに失敗）、テストを作る
2. `update-live-channel.yml` に組み込む。「追記のみ」の確かめは、消さない日は今までどおり、消す日は照合に置き換える。push の再試行（「追記のため衝突しない」の前提）が、消す日も壊れないかを確かめる。書き込みなし（`apply` 無し・`verify` あり）の手動実行を作業ブランチで行い、消す行数と照合の結果を読む（シートを読むので 03:45〜05:00 JST は避ける）
3. 層1を「追記だけ」と書いている説明（スクリプト・ワークフローのコメント、docs/notes）を今の仕組みに直す。自己レビューと検査の後にマージする。この指示では `apply` を付けた手動実行はせず、issue は「状況: 待ち」で残す（最初の削除の結果はチャット側が 12/30 に確かめる）

## 止まる条件
- 層1の古い行・行の順番・行数を使っている処理がある（動画ごとの最新の行だけでは結果が変わる）
- 試しの実行で、消す前後の動画の本数か最新の行が1本でも違う、または消す行数が「全行数 − 動画の本数」と一致しない
- 同じ目的の issue か未マージの work/ ブランチ、他セッションの着手中コメントがある
- 未マージの work/ ブランチが `fetch_live_channel_raw.py`・`update-live-channel.yml` の同じ関数・同じ段を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 公開ページの生成物（HTML）や、シートに書く値が変わる
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-YTA-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

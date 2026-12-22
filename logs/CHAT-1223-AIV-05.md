# CHAT-1223-AIV-05

- 着手日時: 2026-12-23
- 対象issue: #230
- ブランチ: work/1223-aiv-utm
- 着手時HEAD: c1cf37b3c5

## 指示

【Claude作成】Claude Code 向け指示：AI からの流入の月次コメントに、ChatGPT の印（utm_source=chatgpt.com）が付いた要求の件数を足す

Chat-Ref: CHAT-1223-AIV-05

マージ: 条件つき承認

貼る時機: CHAT-1223-AIV-04 のマージの後（同じセッションに続けて貼ってよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aiv-utm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aiv-utm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aiv-utm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、次の2つを確かめ、満たさなければ作業せず報告する。
   - このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致している
   - origin/cloudflare に `scripts/fetch_ai_referrals.py` がある（CHAT-1223-AIV-04 がマージ済み）

## 目的
Web Analytics のリファラだけでは AI からの流入が毎月0件で、少ない流入を見落としている可能性がある。サーバー側の記録で数えられる ChatGPT の印の件数を同じコメントに並べ、来ているかどうかを見えるようにする。

### 決定（2026-12-23、平野さん）
- CHAT-1223-AIV-04 はマージし、続けて `utm_source=chatgpt.com` の付いた要求の件数を毎月のコメントに足す

### 前提（チャット側。平野さんの決定ではない）
- CHAT-1223-AIV-04 の実測: ゾーンの `httpRequestsAdaptiveGroups` の `clientRequestQuery_like` で数えられ、直近7日で12件（抜き取りの間隔 1、別々の12ページ、すべて選手の個別ページで 200）。人の閲覧か自動の巡回かは分かっていない。保持期間は32日の見込み
- 作り方の案: `scripts/fetch_ai_referrals.py` に足す。問い合わせ・UA の種類分け（`ua_kind`）・HEAD の除外・自分たちの UA の扱いは `scripts/fetch_redirect_counts.py` のものを使う。ワークフローの段・Secret は増やさない
- 数え方の案: UA の種類（ブラウザ・ボット・その他）ごとの件数と、ブラウザの件数の多いページの上位10件。リファラの件数とは数え方が違い重なりうるので、足し合わせない（別の表にする）。UA の生の文字列、IP、URL のクエリの全体は CSV・コメント・ログに書かない
- CSV は、今の `docs/ai-referrals/<YYYY-MM>.csv` の列と前月との比較を壊さない形にする（別ファイルが無難）
- ほかの AI の印（`utm_source=perplexity` など）が実データにあるかも1回だけ見て、あれば同じ表に足す案を、理由つきの仮置きにして報告する

## 手順
1. 読むだけの問い合わせで、保持期間の中（最大32日）の印の件数を、UA の種類・状態コード・日ごとに見る。12件が人の閲覧らしいか巡回らしいか（UA の種類、日や時間の偏り、同じページの繰り返しの有無）を、分かる範囲と分からない範囲に分けてログに書く
2. 集計・CSV・コメントの表・検査を足す。印の取得だけが失敗しても、リファラの分の CSV とコメントは止めず、コメントに取れなかったことを1行出す。保持期間のため月の始まりが欠けるときは、その旨をコメントに出す。マージ前に作業ブランチで手動実行（dry run）し、出る予定のコメントの全文をログに書く
3. docs/notes/github-actions.md「AI からの流入の集計（#230）」と docs/decisions/aio.md を直す。マージの後、手順1の件数を #230 に1件コメントし、#230 の本文の「手順」1 に印の件数も数えることを足す

## 止まる条件
- 前提の項目・関数・保持期間が実物と違い、月の件数を取れない（代わりの案を書いて止まる）
- 新しいワークフロー・Secret・依存・費用が要ると分かった
- #230 に他セッションの着手中コメントがある
- リファラの表の数、転送の集計（#568）・フィードの集計（#304）の出力が、直す前と変わる
- 差分が次のほかに出る: `scripts/fetch_ai_referrals.py`（と、共通の部品として要る最小の変更）とその検査、`docs/ai-referrals/`、要れば `fetch-redirect-counts.yml` の AI の段、docs
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じスクリプト・同じ段を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（トークン・アカウントとゾーンの ID は書かない）
- マージは冒頭の「マージ:」の行のとおり。最初の予約の起動は 2027-01-01 02:00 JST（2026-12 分）なので、間に合わない見込みになったら、その時点で判断待ちにして報告する
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AIV-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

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

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。origin/cloudflare に `scripts/fetch_ai_referrals.py` あり（AIV-04 は ef98c3363d でマージ済み）
- 同じ Chat-Ref のコミットなし。#230 は open で、ほかのセッションの進行中の着手コメントなし。未マージの `work/` で同じスクリプト・同じ段を変えているものなし
- 着手中のコメントは、コードを触る前に #230 へ書いた

### 手順1: 読むだけの問い合わせ（`dry_run: true` の手動実行に使い捨ての段を足した。後で消した）

run 51199684838（32日を1回で）・51200213050（区切りを細かく）。最初の run 51199290302 は、使い捨ての段の `continue-on-error` を検査 `test_workflow_failures` が止めたため失敗（外して動かし直した。どこにも書き込んでいない）。

**区切りの幅で、抜き取りの割合が変わる**（印2つの合計）:

| 1回の幅 | 答えの行 | 件数 | 抜き取りの間隔 |
|---|---|---|---|
| 32日 | 12 | 120 | すべて 10 |
| 7日 | 80 | 95 | 1 が79行、10 が1行 |
| 3日 | 74 | 98 | 1 が72行、10 が2行 |
| 1日 | 80 | 95 | 1 が79行、10 が1行 |
| 6時間 | 80 | 95 | 1 が79行、10 が1行 |

1日ごとに区切る形にした（間隔 10 の1行は 11-29 の `openai`。それより細かくしても変わらない）。

**件数**（2026-11-21 08:53 〜 2026-12-23 08:43 JST、1日ごと。`utm_source` の値は次の2つだけで、`perplexity` などは無かった）:

| 印 | 件数 | UA の種類 | 状態コード | ページの種類 |
|---|---|---|---|---|
| `chatgpt.com` | 69 | すべてブラウザ | 200 が38・304 が30・499 が1 | 30 |
| `openai` | 26 | すべてブラウザ | 200 が25・304 が1 | 8 |

**日ごと**（JST）:

- `chatgpt.com`: 12-05 1、12-06 6、12-08 1、12-09 1、12-10 5、12-11 2、12-12 20、12-13 12、12-14 4、12-16 1、12-17 2、12-18 2、12-19 2、12-20 1、12-21 3、12-22 1、12-23（途中） 5。12-04 より前は 0
- `openai`: 11-29 10（抜き取りの1行）、12-05 1、12-12 2、12-13 3、12-15 2、12-18 4、12-19 1、12-20 3

**人の閲覧か巡回か（`chatgpt.com`）**

- 分かったこと: 人の閲覧とみてよい
  - UA はすべてブラウザで、Cloudflare の判定もすべて `likely_human`、確認済みのボットは 0
  - 印の付いたページから CSS・JS の要求が続いている（リファラに印のあるもの 512件）。HTML だけを取る巡回ではない
  - 回線は国内の携帯・家庭用が中心で、時刻は1日に散っている
  - 304 は、前に読んだページをブラウザが読み直したときの答え
- 偏り: 12-12〜12-13 に 32件が集まり、`/live/nihon-series/2015/q.html` の16件（うち 304 が多い）は同じ人の読み直しらしい。60秒以内に続く要求が 64の間のうち25。人の数は件数よりかなり少ない
- 分からないこと: 何人か。AI の画面から直接押したのか、印の付いた URL を後で開き直した・人に送ったのか
- リファラが `chatgpt.com` だったのは69件のうち4件だけ（ほとんどはリファラが空）。Web Analytics のリファラで 0 件だったのは、抜き取りとリファラの欠けのためとみられる

**`openai`**: 26件のうち22件のリファラが `search.yahoo.co.jp`。Yahoo! 検索の AI の回答のリンクとみられる（推測。ChatGPT のものかは分からない）

### 手順2: 実装

- `scripts/fetch_ai_referrals.py`: 印ごと・1日ごとに問い合わせ、`docs/ai-referrals/<YYYY-MM>-utm.csv` と、コメントの別の表に出す。`ua_kind`・HEAD の除外・ゾーンの ID の引き方は `fetch_redirect_counts.py` のもの（無変更）。リファラの CSV の列と前月との差は変えていない
- 自分たちの UA（`mj-internal`）は `ua_kind` で「ボットらしい UA」に入り、ブラウザに数えない
- 印の取得が失敗したら「取れなかった」の1行と実行の警告だけで、リファラの分は書く。段は増やしていない（AI の段の env に `CF_ZONE_ID` を足し、時間の上限を 4分から 6分にした）
- 問い合わせで取るのは UA・状態コード・パスだけ。クエリの全体・IP は取らず、UA は種類に直してから書く

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

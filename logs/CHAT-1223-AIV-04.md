# CHAT-1223-AIV-04

- 着手日時: 2026-12-23
- 対象issue: #230、#304（本文の追記）
- ブランチ: work/1223-aiv-ref
- 着手時HEAD: c7c4f6c2d4

## 指示

【Claude作成】Claude Code 向け指示：AI からの流入（閲覧数）を毎月自動で集計して #230 にコメントする

Chat-Ref: CHAT-1223-AIV-04

マージ: 条件つき承認

貼る時機: いつでも（CHAT-1223-AIV-03 と作業ブランチを分けてあるので、並行してよい。AIV-03 が動いているセッションには貼らず、別のセッションに貼る）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aiv-ref を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aiv-ref の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aiv-ref を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
ChatGPT や Perplexity などの AI から ryoei.pro に来た閲覧の数を毎月自動で残し、AIO の直しの効き目を数字で見られるようにする（#230 の再開）。

### 決定（2026-12-23、平野さん）
- #230 は、まず流入だけを自動で集計する形で再開する（毎月1日に #230 へ記録する）
- 5つの質問を各社の AI に投げて言及を調べる自動化（docs/decisions/aio.md「2026-10-12（CHAT-1012-ACF-02）」）は今は作らない。流入が増えてきたら足すかを考える

### 前提（チャット側。平野さんの決定ではない）
- 10月の決定から変えるもの（チャット側の判断）: 記録先はブックでなく、リポジトリの CSV と #230 の月次のコメントにする。転送の集計（#568）・自ドメインの計測（#550）と同じ形で、ブックへの書き込みと新しい鍵が要らないため。期間（前月の暦月、JST）・5つのリファラを 0 件でも書くことは、10月の決定のまま
- 使えるもの: `scripts/check_web_analytics.py` が `rumPageloadEventsAdaptiveGroups` を Secret `CF_ANALYTICS_TOKEN`（Account Analytics Read を 2026-12-01 に追加済み）で読んでいる。月の計算・問い合わせ・CSV は `scripts/fetch_redirect_counts.py`・`scripts/fetch_hit_counts.py` に型がある
- 作り方の案: 新しいスクリプトを1つ足し、既存の `fetch-redirect-counts.yml`（同じ Secret を使い、run-monthly の `redirects` で毎月1日に動く）の中の段として動かして、コメントの job に #230 への1段を足す。新しいワークフローと新しい Secret は足さない。片方の集計が失敗しても、もう片方のコミットとコメントは止めない形にする
- リファラの一覧の案: `chatgpt.com`・`perplexity.ai`・`gemini.google.com`・`claude.ai`・`copilot.microsoft.com`（10月の決定の5つ。`www.` 付きなどのサブドメインはまとめる）。ほかに実データにあった AI らしいホスト名（`chat.openai.com` など）は、足す案を理由つきで仮置きにして報告する。Google と Bing の検索の中の AI の回答は、リファラでは普通の検索と区別できないため入れない（Google は Search Console の「生成 AI」レポート、Bing は AI Performance で見る）
- 確かめること（要確認）: リファラのホスト名の次元の名前、数の単位（ページの読み込みと訪問）、サンプリングの間隔、さかのぼれる期間。2026-10-19〜11-01 は計測が止まっていた（#653）
- 限界としてコメントに毎回書くもの: リファラを送らないアプリからの閲覧は数えられない／引用されても押されなければ出ない／サンプリングした推定の数

## 手順
1. 作業ブランチで、読むだけの問い合わせを試す（既存のワークフローの dry run の道筋か、CHAT-1221-BTS-01 と同じ使い捨ての形）。上の「確かめること」と、取れる過去の月の件数を表にしてログに書く。あわせて、ゾーンの `httpRequestsAdaptiveGroups` で URL のクエリ `utm_source=chatgpt.com` を数えられるかを1回だけ見て、取れるなら使う案を報告する（この指示では入れない）
2. スクリプト・検査・ワークフローの段を作る。CSV は `docs/` の下の新しいフォルダに月ごとに置き（`.assetsignore` で公開されないことを確かめる）、コメントは リファラごとの件数・合計・全体の閲覧に占める割合・前月との差・よく着地したページの上位10件・限界の3行にする。#230 へのコメントは予約の起動のときだけ書き、手動の実行は dry run にする。マージ前に作業ブランチで手動実行し、出る予定のコメントの全文をログに書く
3. docs/notes/github-actions.md の表（権限と Secret の表を含む）、docs/notes/cloudflare.md のトークンの使い道、docs/decisions/aio.md を直す。マージの後、取れる過去の月をまとめた1件のコメントを #230 に書き、本文の「手順」「分担」「期日」「保留」の行を今の形に直して「状況: 保留」のラベルを外す（言及の自動化の設計は、後で使えるようにコメントへの参照を残す）。#304 の (1) に「流入は毎月1日に #230 へ自動でコメントが付く」を足す。最初の予約の起動は 2027-01-01（2026-12 分）

## 止まる条件
- 前提の関数・Secret の権限・データの項目が実物に無い、またはリファラごとに数えられない（取れた項目の一覧と、代わりの案を書いて止まる）
- 新しいワークフロー・Secret・依存・費用が要ると分かった
- #230・#304 に他セッションの着手中コメントがある
- 転送の集計（#568）・フィードの集計（#304）の出力が、直す前と変わる
- 差分が次のほかに出る: 新しいスクリプトとその検査、`fetch-redirect-counts.yml`（と、要れば run-monthly.yml の渡し方）、CSV、docs
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `fetch-redirect-counts.yml`・`run-monthly.yml` の同じ job・段を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。表示速度の実測値を毎月記録する #262 の作業が同じ API を使う見込みなので、着手済みなら共通にできる部品を報告する）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（トークン・アカウントとゾーンの ID は書かない）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AIV-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミットなし、`XXX` は同じセッションの続き。#230・#304 は open、ほかのセッションの進行中の着手コメントなし。#262 は未着手
- 未マージの `work/` で `fetch-redirect-counts.yml`・`run-monthly.yml` を変えているものなし（`work/1221-top` が `scripts/fetch_hit_counts.py` を変えているだけ）
- 手順の誤り: 着手中のコメントを、コードを触った後（最初の本体のコミットの直前）に書いた。先に書く規則（CLAUDE.md「issueの着手ルール」）に反した。重なりは起きていない

### 手順1: 読むだけの問い合わせ（run 51140372427、`dry_run: true`）

CHAT-1221-BTS-01 と同じ使い捨ての形（`scripts/probe_rum_referers.py` と1段）。コミット 946e9fa95e で入れ、fbda04ba5b で消した。

| 確かめること | 実物 |
|---|---|
| リファラのホスト名の次元 | `refererHost`（ほかに `refererPath`・`refererScheme`） |
| 数の単位 | `count` = ページの読み込み。`sum.visits` = サイトの外から来た読み込み（リファラが ryoei.pro の行は 0、ほかの行は `count` と同じ） |
| 抜き取りの間隔 | 平均 10.1〜11.6（約10件に1件。数は10の倍数で出る） |
| さかのぼれる期間 | 184日（`notOlderThan` 15,897,600秒）。1回の幅は 93日まで。実際に数があるのは 2026-09 の途中から |

| 月（JST） | 閲覧（全体） | 訪問（全体） | 5つの AI のリファラ | 備考 |
|---|---|---|---|---|
| 2026-06〜08 | 0 | 0 | 0 | 計測の前 |
| 2026-09 | 3,650 | 1,980 | 0 | 月の途中から |
| 2026-10 | 16,450 | 5,660 | 0 | 10-19 から停止（#653） |
| 2026-11 | 28,580 | 7,660 | 0 | 11-01 まで停止（#653） |
| 2026-12（12-23 03:49 まで） | 149,810 | 36,030 | 0 | 月の途中 |

- リファラのホスト名は月に 8〜17 種類で、全部を見た。AI らしいもの（`chat.openai.com` など）は無い。足す案は無し（5つのまま）
- `utm_source=chatgpt.com`: ゾーンの `httpRequestsAdaptiveGroups` の `clientRequestQuery_like` で数えられた。直近7日で12件（抜き取りの間隔 1、すべて選手個別ページ・200、別々の12ページ）

### 手順2: スクリプトと段

- `scripts/fetch_ai_referrals.py`（月の計算・問い合わせは `fetch_redirect_counts.py`、アカウントの引き方は `check_web_analytics.py` の関数を使う）、検査10本。ワークフローの検査は直す前の yml で落ちることを確かめた
- 全体が0件のときは、計測の停止か一時的な空の答えなので、0 件と書かずに失敗にする
- 互いに止めない形: AI の段は転送の失敗後も動く。成功した側のパスだけをコミットし、成功した側のコメントだけを渡す。job `comment` は `!cancelled()`
- 過去の3か月（2026-09〜11）の CSV は上の表の実測から、スクリプトの `csv_rows`・`write_csv` で作った（2027-01-01 の回の比べ先）
- `docs/ai-referrals/` は `.assetsignore` の `docs` で公開されない。`run-monthly.yml` は変えていない
- 手動実行（`dry_run: true`）: 2026-11 = run 51141400234、2026-09 = run 51141436205、どちらも success。check-assets は run 51141404962 が success
- 転送（#568）・フィード（#304）の出力: 直す前の yml の「取得」（run 51140372427）と直した後（run 51141400234）の147行を比べ、違いは保持期間の境目の時刻（18:59:29Z と 19:03:49Z）の3行だけ
- テスト: `scripts/tests` 3,989件・`scripts/tests/js` 426件、すべて通過

出る予定のコメントの全文（2026-11、dry run）:

> ## AI からの流入（閲覧数）2026-11
>
> Web Analytics の計測（UTC 2026-10-31T15:00:00Z 〜 2026-11-30T15:00:00Z）。CSV は `docs/ai-referrals/2026-11.csv`。
>
> | リファラ | 閲覧 | 全体に占める割合 | 前月との差 |
> |---|---|---|---|
> | `chatgpt.com` | 0 | 0.00% | +0 |
> | `perplexity.ai` | 0 | 0.00% | +0 |
> | `gemini.google.com` | 0 | 0.00% | +0 |
> | `claude.ai` | 0 | 0.00% | +0 |
> | `copilot.microsoft.com` | 0 | 0.00% | +0 |
> | **AI の合計** | 0 | 0.00% | +0 |
> | サイト全体 | 28,580 | 100.00% | +12,130 |
>
> よく着地したページ（上位 10 件）:
>
> （なし）
>
> - リファラを送らないアプリからの閲覧は数えられない
> - 引用されても、押されなければ出ない
> - 抜き取り（約 10 件に1件）から推した数。0 件でも、来ていないとは限らない
>
>
> ---
> _[実行ログ](https://github.com/retroeater/mj/actions/runs/51141400234)_

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a72c328b）: https://github.com/retroeater/mj-logs/tree/main/guide/a72c328b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

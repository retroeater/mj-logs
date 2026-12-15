# CHAT-1215-ANL-04

- 着手日時: 2026-12-15
- 対象issue: #550・#568
- ブランチ: work/1215-anl-404
- 着手時HEAD: f238d32506

## 指示

【Claude作成】Claude Code 向け指示：404 が出たパスを Cloudflare の GraphQL Analytics API で数えられるかを調べる（調べだけ）
Chat-Ref: CHAT-1215-ANL-04
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
作業ブランチ: クラウドセッションで実行する。work/1215-anl-404 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
貼る時機: いつでも（CHAT-1215-ANL-03 とは別のセッションに貼る。並行して動いてよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-anl-404 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
壊れたリンク・古い URL を運営側で見つけるために、「どのパスで 404 が出たか」を、新しく計測を足さずに Cloudflare の側のデータで取れるかを確かめる。取れれば、四半期の転送の棚卸し（#568、系列 RDR）で使う。この指示は調べだけで、仕組みは作らない（作るかと置き場所は結果を見て決める）。

### 決定（2026-12-15、平野さん）
- 404 のページの工夫の1つとして「どの URL で 404 が出たかを数える」を入れる（ねらいは壊れたリンク・古い URL を見つけること）
- まず Cloudflare の側のデータで取れるかを確かめ、取れれば新しく計測を足さない（自ドメインの計測 `mj-hit` には足さない）
- 確かめ方は、Claude Code に API で試させる（調べだけの指示）
- クエリ文字列は扱わない（パスだけ）

### 前提（チャット側。平野さんの決定ではない）
- 同じデータセットを既に使っている仕組みがある: `fetch-redirect-counts.yml`・`scripts/fetch_redirect_counts.py`（docs/notes/redirects.md「流入の測り方」。2026-12-15 にチャット側が mj-logs のガイドの写しで読んだ）。GraphQL Analytics API の `httpRequestsAdaptiveGroups`（ゾーン単位）を `clientRequestPath`・`edgeResponseStatus` でまとめ、`userAgent_notlike` でボットらしい UA を除いた件数も出している。保持は31日、1回の期間は30日まで、件数は抜き取りからの推定値
- トークンは Secret `CF_ANALYTICS_TOKEN`（読み取りだけ。ゾーンの Analytics Read とアカウントの Account Analytics Read）。セッションからは Secret を読めないので、試すときはワークフローの手動実行（dry-run）で動かす見込み（要確認。docs/notes/github-actions.md「チャット側」・cloud-sessions.md で確かめる）
- この仕組みの持ち主は RDR の系列（#568）。この指示では `fetch-redirect-counts.yml`・`scripts/fetch_redirect_counts.py` を cloudflare に入れない（作業ブランチで試すだけ）
- ログは public の mj-logs に写る。出てきたパスのうち、個人の名前・メールアドレス・トークンらしい文字列を含むものは伏せる（「伏せた1件」と書く）

## 手順
1. 着手前の確かめ: 同じ論点の issue（クローズ済みを含む。検索語の例: 404・壊れたリンク・not found）と、#568 の直近のコメントを読む。`git branch -r --no-merged origin/cloudflare` で `scripts/fetch_redirect_counts.py`・`fetch-redirect-counts.yml` を変えているブランチを見る（あれば変えずに、そのブランチを避けて試す方法を考え、無理なら止まる）。#550 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 作業ブランチで、直近30日（取れる範囲）の `edgeResponseStatus` が 404 のリクエストを `clientRequestPath` ごとに数える問い合わせを、既存のスクリプトの作り（`settings` の読み・期間の詰め・`userAgent_notlike` の除外）を使って試す。全体の件数と「ボット以外」の件数を両方出す。dry-run の手動実行で動かし、コミットはしない形にする（既存のスクリプトに入力を足すか、別の小さなスクリプトにするかは Code が決め、理由を書く）
3. 結果をログに書く: 期間・全体の404の件数・ボット以外の404の件数・パスの種類の数、上位30件のパス（全体の件数とボット以外の件数）を表で。表の各パスに、`_redirects` の転送元・今あるページ・どれでもない、の区分を付ける。あわせて、四半期の棚卸しで使う形（`fetch-redirect-counts.yml` に足すか、別にするか、保持31日で四半期の分をどう貯めるか）の案を「判断が必要なこと」に書く

## 止まる条件
- `CF_ANALYTICS_TOKEN` で `httpRequestsAdaptiveGroups` が読めない（権限の不足）。トークンに足す権限を、画面の名前とともに「判断が必要なこと」に書いて止まる（トークンは変えない）
- 同じ論点の open issue があり、主題が重なる
- 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 外の API の呼び出しは、この問い合わせ（と `settings` の読み）だけにする。cloudflare への push はログのほかはしない
- 差分に入れてよいのは docs/logs と docs/decisions だけ（試しのコードは作業ブランチに残し、cloudflare に入れない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ログと決定の記録だけを cloudflare に入れる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-ANL-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

（作業中）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 310e7726）: https://github.com/retroeater/mj-logs/tree/main/guide/310e7726

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f238d325.md

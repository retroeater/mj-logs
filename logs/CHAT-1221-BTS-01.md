# CHAT-1221-BTS-01

- 着手日時: 2026-12-21
- 対象issue: #91
- ブランチ: work/1221-bts
- 着手時HEAD: df44186e

## 指示

【Claude作成】Claude Code 向け指示：2026-12-17 の自動化された通信の急増の出どころを Cloudflare の GraphQL Analytics API で調べる（調べだけ）
Chat-Ref: CHAT-1221-BTS-01
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-bts の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-bts を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Cloudflare から「Unexpected increase in bot traffic for ryoei.pro」のメール（2026-12-19 着）が届いた。2026-12-17 に自動化された通信の割合が 65.0% になり、平常（直近30日）の 42.0% から 55.0% 増えたという内容。設定を変えるかどうかを決める材料にするため、12/17 の増加の出どころ（UA・ASN・パス・応答のコード）を Cloudflare の側のデータで確かめる。この指示は調べだけで、設定・コード・ワークフローは変えない。
決定（2026-12-21、平野さん）

* 12/17 の急増の中身を、Claude Code に GraphQL Analytics API で確かめさせる（調べだけ）

前提（チャット側。平野さんの決定ではない）

* 前例: 2026-10-11 に同じ種類のメールが届いたときは、設定を変えないと決めた（Super Bot Fight Mode は #91 で却下したまま。docs/decisions/cloudflare.md「2026-10-12（CHAT-1012-BOT-01）」の節。docs/notes/cloudflare.md の見送った技術の表の Super Bot Fight Mode の行）。この指示の結果を見て、同じ判断でよいかを平野さんに伺う
* 問い合わせの作りは、既存の `scripts/fetch_redirect_counts.py`（GraphQL の `httpRequestsAdaptiveGroups`、ゾーン単位、`settings` の読み、期間の詰め、`userAgent_notlike` によるボットらしい UA の除外）と CHAT-1215-ANL-04 の試し方に倣う見込み。トークンは Secret `CF_ANALYTICS_TOKEN`（読み取りだけ）。セッションからは Secret を読めないため、作業ブランチの dry-run の手動実行で動かす見込み（要確認。docs/notes/github-actions.md「チャット側」・docs/notes/cloud-sessions.md で確かめる）
* Pro プランでは bot score・Bot Analytics は使えない（docs/notes/redirects.md「流入の測り方」）。使える次元（`userAgent`・`clientASNDescription`・`clientCountryName`・`clientRequestPath`・`edgeResponseStatus`・`botManagementDecision`・`verifiedBotCategory`・`requestSource` など）のどれが `availableFields` に出るかは要確認
* メールの日付が UTC か JST かは書かれていない。比べる日は UTC の日で区切る
* 12/17 の mj-logs のログを見た範囲（チャット側）では、自分たちの作業でサイトを大量に取った痕跡は見当たらなかった。ただし CI・Claude Code の取得（UA に `mj-internal` を含むもの）は区分して数える
* ログは public の mj-logs に写る。出てきたパス・UA のうち、個人の名前・メールアドレス・トークンらしい文字列を含むものは伏せる（「伏せた1件」と書く）。IP アドレスは書かない（ASN と国までにする）

手順

1. 着手前の確かめ: 同じ論点の issue（クローズ済みを含む。検索語の例: bot・ボット・Super Bot Fight Mode・automated）を検索し、#91 の本文と直近のコメントを読む。`git branch -r --no-merged origin/cloudflare` で `scripts/fetch_redirect_counts.py`・`fetch-redirect-counts.yml` を変えているブランチを見る（あれば変えずに避けて試す）。#91 に着手中のコメントを書く（本文・状態・ラベルは変えない。クローズのまま）
2. 作業ブランチで、2026-12-10〜2026-12-20（UTC の日ごと）のリクエストを問い合わせる。日ごとの全体の件数と「ボットらしい UA を除いた件数」に加え、12/17 と、比べる日（12/10〜12/16 と 12/18〜12/20 の平均）について、次の上位20件を件数つきで出す: UA・ASN（名前）・国・パス・`edgeResponseStatus`。`mj-internal` を含む UA は別の行に分ける。403・429 の件数と、その主な送信元（ASN）も出す。Security Events の Rate limiting rules の当たりを同じ API で取れれば、12/17 の件数も出す（取れなければ「取れない」と書く）
3. 結果をログに書く（表は全件。「略」にしない）。そのうえで、12/17 の増加の主な出どころ（何が何件増えたか）、実害の兆し（Workers の要求の急増・429/403 の急増・特定のパスへの集中）の有無を「## 報告」にまとめ、10月の判断（設定を変えない）を見直す材料があるかを「判断が必要なこと」に書く。最後に、ログの「## 報告」の要約の段落を引用して #91 にコメントする（本文・状態・ラベルは変えない）

止まる条件

* `CF_ANALYTICS_TOKEN` で `httpRequestsAdaptiveGroups` が読めない（権限の不足）。足す権限を画面の名前とともに「判断が必要なこと」に書いて止まる（トークンは変えない）
* 同じ論点の open issue があり、主題が重なる
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 外の API の呼び出しは、この問い合わせ（と `settings` の読み・issue のコメント）だけにする。Cloudflare の設定は変えない
* 差分に入れてよいのは docs/logs だけ（試しのコードは作業ブランチに残し、cloudflare に入れない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/fetch_redirect_counts.py`・`fetch-redirect-counts.yml` の同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ログだけを cloudflare に入れる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-BTS-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1221-bts
- ログ: https://github.com/retroeater/mj/blob/work/1221-bts/docs/logs/CHAT-1221-BTS-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-bts
- 確認用URL: なし
- マージ: 未
- issue: #91
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 559e40eb）: https://github.com/retroeater/mj-logs/tree/main/guide/559e40eb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/559e40eb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/559e40eb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/559e40eb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/559e40eb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/559e40eb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/559e40eb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/559e40eb.md

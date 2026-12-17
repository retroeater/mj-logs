# CHAT-1217-OWB-01

- 着手日時: 2026-12-17
- 対象issue: #601
- ブランチ: work/1217-owb
- 着手時HEAD: ef96a6d

## 指示

【Claude作成】Claude Code 向け指示：Cloudflare Workers の OIDC の binding（open beta）の見送りを記録し、#601 の次の棚卸しの項目に足す
Chat-Ref: CHAT-1217-OWB-01
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1217-owb を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-owb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1217-owb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Cloudflare のブログ記事「OIDC の Workers binding」（https://blog.cloudflare.com/oidc-workers-bindings ）の採否の決定を docs/decisions に記録し、再検討の条件を #601（認証情報の棚卸し）に足す。コード・設定・ワークフローは変えない。

### 決定（2026-12-17、平野さん）
- Cloudflare Workers の `federated_credentials`・`oidc_tokens` の binding（open beta）は、今は採らない（見送り）
- #601 の次の四半期の棚卸しで判断する項目に、条件付きで足す

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 再検討の条件は次の3つをすべて満たしたとき、とする（平野さんには案として示し、「よい」をもらった案の中身）
  - この機能が GA になった
  - `wrangler.jsonc` だけで binding を宣言できる（記事の設定例はすべて `cloudflare.config.ts`）
  - Anthropic 側でワークスペース（`mj-ask` が使うもの）の月の支出上限がそのまま効く
- チャット側の判断: 置き換えの候補は Worker `mj-ask` の Secret `ANTHROPIC_API_KEY`・`GOOGLE_SA_KEY` の2つ（docs/notes/ask-worker.md の Secret の行で確かめた。ほかの Worker に当たる Secret があるかは（要確認））
- GitHub Actions 側の鍵（JSON のサービスアカウントの鍵・Claude API のキー）は、この機能の対象外。docs/decisions/security.md「2026-11-30（CHAT-1130-SCG-01）」の E（Actions から Google への Workload Identity Federation）とは別の項目として並べる（E は置き換えない）
- 記事から読み取れなかった点（チャット側は取得の道具の要約で読んだ。原文は未確認）: Anthropic 側で作るもの、Google 側で Sheets API に使えるか・scope、Cron Trigger から使えるか、料金。#601 のコメントに「未確認」として書く
- #601 は open、コメント11件（2026-12-17、REST で確かめた）。2026-11-30 のコメントに E、2026-12-09 のコメントに「`ANTHROPIC_API_KEY` を棚卸しの対象に含めるかが曖昧」がある
- 決定の置き場は docs/decisions/security.md の案（分野が合わなければ cloudflare.md でもよい。E の節と同じファイルにそろえる）
- 対象の数: 当たるのは `mj-ask` の Secret 2つ（上の（要確認）のとおり、ほかの Worker は未確認）

## 手順
1. `workers/` の下の各 Worker の設定とコードで、Anthropic・Google の長期の鍵（Secret）を使うものを洗い出し、前提の「`mj-ask` の2つ」と食い違えば、実物に合わせて書く（食い違いは報告に名前の一覧で書く）。#601 に着手中のコメントを書く（本文・状態・ラベルは変えない）。
2. docs/decisions の追記先の今の内容を読み、上の決定と再検討の条件を記録する。
3. #601 に、次の四半期の棚卸しで判断する項目としてコメントを1つ足す（記事の URL、置き換えの候補の Secret の名前〈値は書かない〉、再検討の条件3つ、未確認の点、E とは別の項目であること）。

## 止まる条件
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- 同じ論点（Workers の OIDC・federated credentials）の issue が既にあり、#601 に足すのと食い違う
- #601 に他セッションの着手中コメントがある
- docs（docs/decisions/ を含む）とログ以外を変える必要が出た
- 未マージの work/ ブランチが追記先のファイルの同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-OWB-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: CLAUDE.md は origin/cloudflare と差なし。`CHAT-*-OWB-*` のコミット・ログは全ブランチで0件（重複なし）。#601 は open（ラベル「分野: セキュリティ」、コメント11件）。指示はドキュメントのみ（実装なし）なので0章ゲートは対象外。「マージ:」は条件つきの承認ではない
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠け: なし
- 手順0: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 作業ブランチ: origin/work/1217-owb は無かったので `git checkout -b work/1217-owb origin/cloudflare`（着手時 HEAD ef96a6d）
- #601 の既存コメントに他セッションの着手中は無い。着手中のコメントを書いた（issuecomment-7792025406）
- 同じ論点の issue: REST の search/issues（`is:issue` で federated・OIDC・oidc_tokens・federated_credentials・Workers binding）は0件。関係する #430（open、Actions の鍵の Workload Identity Federation）は Actions 側だけが対象で、Workers の OIDC とは別。食い違いなし
- 手順1（`workers/` の洗い出し）: Worker は3つ
  - `mj-ask`（workers/ask）: `env.` で読む Secret は `ANTHROPIC_API_KEY`（ask.mjs）・`GOOGLE_SA_KEY`（weekly.mjs、シートへの書き出し）・`IP_HASH_SALT`・`ASK_WEEKLY_TOKEN`。Anthropic・Google の長期の鍵は前の2つ
  - `mj-scheduler`（workers/scheduler）: Secret は `GITHUB_TOKEN`（GitHub の PAT。Anthropic・Google ではない）
  - `mj-pros-redirect`（workers/pros-redirect）: `env.` の参照なし
  - 前提の「`mj-ask` の2つ」と一致。食い違いなし
  - 参考（この指示では直さない）: #601 の 2026-10-18 の表の `mj-ask` の Secret に `ASK_WEEKLY_TOKEN`（2026-11-16 登録、docs/notes/ask-worker.md）が無い。台帳の更新は次の棚卸しで
- 手順2: 追記先は docs/decisions/security.md（E の節と同じファイル）。OIDC・federated の既存の記述は docs/decisions・docs/notes に無く、矛盾なし。末尾に「2026-12-17（CHAT-1217-OWB-01、#601）」の節を足した。指示文の「決定（平野さん）」の2行を決定として写し、再検討の条件は「チャット側の案。平野さんが案として「よい」とした」、置き換えの候補は「事実。決定ではない」と分けて書いた
- 未マージの work/ ブランチで docs/decisions/security.md を変えているものは無い（`git branch -r --no-merged origin/cloudflare` の各ブランチの三点の diff）
- 手順3: #601 にコメントを足した（issuecomment-7792033794。記事の URL・候補の Secret の名前・条件3つ・未確認の点4つ・E とは別の項目であること）
- マージ: `git push origin work/1217-owb:cloudflare`（push 直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真、送る分は docs/decisions/security.md と このログだけ）。範囲 ef96a6dc69..26e5ca1d2e。docs だけなので Workers Builds は走らない
- #601 に完了のコメントを書いた（issuecomment-7792044374）

## 報告

- 状態: 完了
- ブランチ: work/1217-owb
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1217-OWB-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-owb
- 確認用URL: なし
- マージ: 済（26e5ca1）
- issue: #601（コメント3件: 着手中・棚卸しの項目の追加・完了）
- 判断が必要なこと: なし
- 未確認の項目: 記事の原文の4点（Anthropic 側で作るもの・Google 側の Sheets API の可否と scope・Cron Trigger からの利用・料金）は #601 のコメントに未確認として書いた。次の四半期の棚卸しで確かめる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a4b2878d）: https://github.com/retroeater/mj-logs/tree/main/guide/a4b2878d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ef96a6dc.md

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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ef96a6dc）: https://github.com/retroeater/mj-logs/tree/main/guide/ef96a6dc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ef96a6dc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ef96a6dc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ef96a6dc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ef96a6dc/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ef96a6dc/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ef96a6dc/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ef96a6dc.md

# AI 検索・AIO（#230 系）

AI 検索での言及の計測（#230）など。書き方は [README.md](README.md)。

## 2026-10-12（CHAT-1012-ACF-02）

指示文の決定:

- 「言及」の計測（月40回）は自動化する。10月分も自動化ができてから取る（#230）
- 記録先は 2026-10-12 に平野さんが作ったブック（タブ「言及」「流入」、見出しは #230 の 2026-10-10 のコメントの列定義どおり）。サービスアカウント `live-channel-writer` に編集権限を付与済み
- issue の更新は平野さんが直接行わず、Claude Code が書く

grill の決定（未実装。実装は次の指示）:

- 仕組み: Actions のワークフロー（Python）を Worker mj-scheduler（#504）が `workflow_dispatch` で起動する。ブックへの書き込みは `live-channel-writer` と `scripts/lib/sheets_write.py`（grill Q1）
- 実行日: 毎月1日 05:30 JST に固定。手動実行も残す（06:00 より前なので朝の確かめの対象に入る）（grill Q2）
- 知らせ先: 起動・ジョブの失敗は #506。結果のまとめ（ツール別の言及の回数・引用 URL）は #230 に毎月コメントする。一部のツールだけ失敗したら、残りを書いて #230 にその旨を書く（grill Q3）
- ブック: 「言及」「流入」とも毎月追記し、その月の行があれば書かずに止まる。`WRITABLE` に（このブック・「言及」「流入」）を足す。10月のひな形の40行は、手動実行の前に平野さんが消す（grill Q4・Q11・Q12）
- 列: 「言及」の I 列に「経路」を足す（API の答えはアプリと同じではないため。見出しは平野さんが入れる）。回答の全文と出典の一覧はジョブの成果物（artifact、90日）に残す（grill Q5）
- 判定: 出典の URL か本文に ryoei.pro（www. を含む）が出たら言及 `Y`。順位は出典の一覧（重複 URL を除いた API の順）で最初に出た位置、本文だけなら `本文`。URL もドメインも無いサイト名だけの言及は数えない（grill Q6）
- 10月分: 実装のマージ後すぐに手動実行する（日付は実行日。流入の期間は直近30日）（grill Q7・Q12）
- ツール: ChatGPT は OpenAI の Responses API の `web_search`（gpt-5.4-mini）、Perplexity は Agent API（sonar・fast）、Claude は Claude API の `web_search`（Haiku 5.5、Web 検索に非対応なら Haiku 4.5。`max_uses` 3）。Gemini は平野さんの手作業に残す（規約〈preview 版〉が検索結果の保存・分析を原則禁じるため。現行の規約を確かめてから API に移すかを決める）（grill Q8）
- キーと上限: Secret は `OPENAI_API_KEY`（Project の月の上限 $2）・`PERPLEXITY_API_KEY`（前払い $5、自動チャージはオフ）・`AIO_ANTHROPIC_API_KEY`（Console の専用 Workspace、上限 $2。既存の `ANTHROPIC_API_KEY` と分ける）。アカウント・課金・Secret の登録は平野さんの手作業（grill Q9）
- 流入: 自動にする。Cloudflare の GraphQL（`rumPageloadEventsAdaptiveGroups`）を権限「Account Analytics: Read」だけのトークン（Secret `CF_ANALYTICS_TOKEN`）で読む。`CLOUDFLARE_API_TOKEN` の禁止（二重デプロイの防止）には当たらないことを docs/notes/cloudflare.md に書く。期間は前月の暦月、5つのリファラを 0 件でも毎月書く（grill Q10・Q12）
- #230 の本文の「分担」「手順」を上に合わせて直す（grill Q13）
- 作業中の回答: 貼る時機の「ACF-01 とは別のセッション」と食い違い、同じセッションに貼られたことについて「このセッションで進める」

## 2026-10-12（CHAT-1012-ACF-03）

- #230 の自動化は後日再開する。それまで #230 は「状況: 保留」にする
- ここまでの検討・決定と、再開するときの手順を #230 に書き留める
- このチャットでは、ほかの Actions のエラーのフォローアップを先にする
- 作業中の回答: なし

## 2026-11-27（CHAT-1127-SEO-39）

- Cloudflare の Search for Agents を有効にするかを決める前に、読むだけの調査を SEO 系列で行う（この指示では何も有効にしない）
- 作業中の回答: なし

## 2026-11-27（CHAT-1127-SEO-40）

- Cloudflare の Search for Agents は見送る（CHAT-1127-SEO-39 の案3。有効にしない）。調べた事実は `docs/notes/search-for-agents.md`
- 見直すきっかけを #304 の (9)（AI Crawl Control を見る項目）に足す: AI Crawl Control で Agent の区分の要求が目に見えて増えていないか／Cloudflare の公式に、AI Search の使用量の上限と、Search for Agents のやめ方（インスタンス・メタタグ・課金の扱い）が載ったか
- 作業中の回答: なし

## 2026-12-08（CHAT-1208-EXV-03）

- `llms.txt` には、データの追加でずれる正確な件数を載せない。朝の運行で件数を更新する仕組みは作らない（17:22。llms.txt は検索・AI の回答にほぼ使われず、件数はページ本体と構造化データで出す方が届く、というチャット側の提案を採った）
- 今回外すのは Mつく（「動画61本」）とログ（「飲食店1,740店（2,436件）」）の2行。概数の行（連盟所属プロ・連盟プロの「約1,100名」、放送対局の「約3,700本（約960対局）」）は残す（17:22）
- サイトのファイルの差分が `llms.txt` のその2行だけなら、確認なしで cloudflare へマージしてよい（17:23）

## 2026-12-18（CHAT-1218-WRT-05）

- AI 検索のテスト `workers/ask/test/tie.test.mjs` の直し（CHAT-1218-WRT-04 のコミット 6aa821b16e。WRC 第20期の反映で崩れた実データの期待を直す）を、jpml/（#787）とは別に単独で cloudflare へマージしてよい
- 作業中の回答: なし

## 2026-12-19（CHAT-1219-SRV-67）

- 決定（平野さん）: AI 検索の Worker（mj-ask）は、Workers Logs の呼び出しごとの記録（invocation logs）だけを止め、自前の console のログは残す（`observability.logs.invocation_logs: false`、案A）。`workers/ask/` は AIC の受け持ちなので、チャット側が AIC へ伝言で頼む。ほかの6件と一緒の記録は docs/decisions/site-review.md の同じ日付の節
- 作業中の回答: なし

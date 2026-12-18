# CHAT-1218-GWS-01

- 着手日時: 2026-12-18
- 対象issue: なし（新規起票）
- ブランチ: work/1218-gws
- 着手時HEAD: bf85b0a23a

## 指示

【Claude作成】Claude Code 向け指示：Google Workspace の AI ツール追加条項・割り当ての階層（2027-02-01・04-01）への影響を調べ、issue を起票する
Chat-Ref: CHAT-1218-GWS-01
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-gws を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-gws の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-gws を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Google が Workspace の API に「AI ツールの追加条項」と「割り当ての階層（Standard・Scaled）」を入れる。ryoei.pro（mj）のどの処理が当たるかを実物で洗い出し、期日つきの issue を1件起票する。コード・ワークフロー・ガイド文書は変えない（変わるのはこのログと新しい issue だけ）。

### 決定（2026-12-18、平野さん）
- 次の3つを、issue の起票とカレンダー登録にまとめて進める: (1) Google Cloud の Workspace のダッシュボードで Calendar・Drive の使用量を見る（平野さんの手作業） (2) Claude API を挟むジョブが追加条項の MCP の義務に当たるかを、条文の原文で確かめる (3) 期日（2027-02-01・2027-04-01、確かめは 2027-01 中）をカレンダー「ryoei.pro」に入れる（カレンダーの登録はチャット側が行う。Code は行わない）

### 前提（チャット側。平野さんの決定ではない）
- 出典の3ページ（2026-12-16・18 にチャット側が取得の道具の要約で読んだ。原文は読めていない。下の事実はすべて要約で、「（要確認）」）:
  - https://workspace.google.com/terms/ai-tools/ （Workspace AI Tools Addendum、最終更新 2026-11-24）
  - https://developers.google.com/workspace/guides/configure-mcp-servers?hl=ja
  - https://developers.google.com/workspace/guides/quota-usage-tiers?hl=ja
- 要約で読んだ内容（要確認）:
  - AI エージェント・AI ハーネス・AI モデル・AI モデルを使うサービスが Workspace のデータに触るときは、Google の MCP（Google Workspace CLI を含む）を使う義務がある。自動処理（スクリプト・サービスアカウント・cron）向けの除外の記述は見当たらない
  - 追加条項の発効は 2027-02-01、割り当てと課金の適用は 2027-04-01
  - REST の階層の対象は Gmail API・Calendar API・Drive API だけで、Sheets API の REST は挙がっていない。MCP サーバーは Sheets を含めて対象（Standard は1日・1プロジェクト・1プロダクトあたり 5,000 リクエスト）
  - Standard は無料で請求先アカウントが要らない。Scaled はプロジェクト単位の従量課金。内部使用の例外は Workspace 組織の特権管理者が有効にする
  - 2027-02-01 以降、MCP を使わず REST を直接呼ぶ外部の AI エージェントは、階層によらず Standard の割り当てに制限される。組織内部の用途は REST・MCP・CLI のどれでもよい
  - Standard の REST の具体的な上限値は quota-usage-tiers のページに無く、別のページ（quota-overview・quota-pricing）にある
- チャット側の見立て（確かめてほしい仮説）: Google の API を呼ぶ処理は docs/notes/google-cloud.md「コードが呼ぶ API」の表のとおり。そのうち Claude API も呼ぶジョブ（docs/notes/github-actions.md「権限と Secret の渡し方」の表で、Google の鍵の Secret と `ANTHROPIC_API_KEY` 系の Secret を両方受け取るジョブ。チャット側がガイドで見たのは `dojo`・`xconvert`・`research-candidates`、ほかに質問欄の Worker）は、Google を呼ぶのがスクリプトで、モデルが Google の API を道具として操作していない（要確認）
- チャット側の判断: Scaled への登録と、Code・チャットへの Workspace の MCP の接続は、今は勧めない（平野さんには伝えただけ。未決）。この指示では決めず、issue の「判断が要ること」に並べる
- チャット側が REST で検索した範囲（2026-12-18、語は Workspace・MCP Google）では、同じ論点の open issue は見つからなかった。近いのは #96（closed、Google Workspace API でカレンダーの参照・更新を自動化する）と #651（open、selflessness.jp を Google Workspace から外す）で、どちらも別の論点と見た（要確認）
- サービスアカウントのメールアドレス・Google Cloud のプロジェクトの ID と番号・スプレッドシートの ID・鍵の名前以外の値は、ログにも issue にも書かない（docs/notes/google-cloud.md の冒頭、#601）

## 手順
1. 同じ論点の issue を検索する（open とクローズ済み、本文とコメントの決定まで。語の例: Workspace、MCP、追加条項、ai-tools、割り当て、quota、Scaled）。同じ論点の open issue があれば止まって報告する。クローズ済みに同じ論点の決定があれば、番号と決定の要点を `## 経過` に引用して進める。
2. 洗い出す（読むだけ。実行・変更はしない）。結果は `## 報告` に表を全件で書く。
   - (a) Google Workspace の API（Sheets・Drive・Calendar・Gmail。Places・Maps・YouTube Data・Search Console は対象外として1行だけ書く）を呼ぶ箇所: スクリプト・部品・Worker のファイル名、呼ぶ API、読むか書くか、呼ぶ主体（GitHub Actions のどのワークフロー・ジョブか、Worker か）、認証の種類（サービスアカウントか OAuth か。名前・アドレスは書かない）。docs/notes/google-cloud.md「コードが呼ぶ API」の表と食い違えば、食い違いを書く（文書は直さない）
   - (b) (a) のうち、同じジョブ・同じ Worker の中で Claude API（ほかの AI モデルの API を含む）も呼ぶもの。それぞれについて、モデルが Google の API を道具（tool use・MCP）として呼ぶのか、スクリプトがモデルの出力を受けて決まった呼び出しをするだけなのかを、開いた関数名と行番号を添えて書く
   - (c) Claude Code のセッション・hook・skill・`.claude/` の設定・`.mcp.json` に、Google Workspace の API・MCP・CLI を呼ぶものがあるか
   - (d) Calendar API・Drive API の1日の呼び出しの回数の見積もり（毎朝の運行と週次・月次で、どのジョブが何回ぐらい呼ぶか。コードとワークフローから数え、実測でないことを明記する）
   - (e) 出典の3ページと、割り当ての値のページ（quota-usage-tiers からリンクされている quota-overview・quota-pricing）を WebFetch で読み、上の「要約で読んだ内容」と照らす。とくに、MCP の義務が当たる条件の文言（AI モデルを使うサービスが、決まった呼び出しだけをするスクリプトを含むと読めるか）、発効日、自動処理の除外の有無、Standard の Calendar API・Drive API の上限値、個人の Google アカウントが持つプロジェクトの扱い。読めたページと読めなかったページを分けて書き、読めなかった項目は「未確認」のままにする（推測で埋めない）。条文の解釈は事実と分けて「チャット側・Code の読み」と明記する
3. issue を1件起票する。題の案:「Google Workspace の AI ツール追加条項と割り当ての階層への対応（2027-02-01 発効・2027-04-01 適用）」。本文に入れるもの: 出典の3つの URL、期日（2027-01 中に再確認、2027-02-01、2027-04-01）、手順2 の (a)〜(e) の要点（表は「CHAT-1218-GWS-01 のログの `## 報告` から引用」と指定して写す）、平野さんの手作業（https://console.cloud.google.com/workspace-api のダッシュボードで Calendar・Drive の使用量と、絞り込みの予測を見る。プロジェクトの持ち主が Workspace の組織か個人のアカウントかも見る）、判断が要ること（(b) のジョブを MCP・CLI に替えるか、Scaled に登録するか、内部使用の例外を使えるか）。ラベルは既存の issue の付け方に合うものが明らかなら付け、迷うなら付けずに報告に書く（新しいラベルは作らない）。起票した番号と URL を報告に書く。

## 止まる条件
- 同じ論点の open issue がある（起票せず報告する）
- 洗い出しのためにコード・ワークフロー・ガイド文書を変える必要が出た（変えずに報告する。この指示で変えてよいのはログと新しい issue だけ）
- 鍵・Secret の値、サービスアカウントのアドレス、プロジェクトの ID、シートの ID をログか issue に書かないと説明できない箇所がある（伏せて書き、伏せたことを報告する。止まらない）
- 出典のページが1つも読めない（手順2 の (a)〜(d) までを報告に書き、issue は起票して (e) を「未確認」とする。止まらない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-GWS-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1218-gws
- ログ: https://github.com/retroeater/mj/blob/work/1218-gws/docs/logs/CHAT-1218-GWS-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-gws
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bf85b0a2）: https://github.com/retroeater/mj-logs/tree/main/guide/bf85b0a2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf85b0a2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf85b0a2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf85b0a2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf85b0a2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf85b0a2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf85b0a2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bf85b0a2.md

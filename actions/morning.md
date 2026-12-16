# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-17 00:37 JST（見た範囲: 2026-12-15 22:37 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-16 15:30 research-candidates.yml failure（workflow_dispatch・work/1216-rsc-74）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/49735470377
- 2026-12-16 16:30 research-candidates.yml failure（workflow_dispatch・work/1216-rsc-72）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/49744370359
- 2026-12-16 16:37 research-candidates.yml failure（workflow_dispatch・work/1216-rsc-72）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/49745437568
- 2026-12-16 16:40 research-candidates.yml failure（workflow_dispatch・work/1216-rsc-72）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/49745871547
- 2026-12-16 16:45 research-candidates.yml failure（workflow_dispatch・work/1216-rsc-72）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/49746611386
- 2026-12-16 17:26 research-candidates.yml failure（workflow_dispatch・work/1216-rsc-74）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/49753335967
- 2026-12-16 17:29 research-candidates.yml failure（workflow_dispatch・work/1216-rsc-74）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/49753812240
- 2026-12-16 17:32 research-candidates.yml failure（workflow_dispatch・work/1216-rsc-74）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/49754294377

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1216-PRP-185.md（着手 2026-12-16） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-PRP-185.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/16）: 318分（240分以上）
- 12月の累計（12/1〜12/16）: 6,929分（含まれる 3,000分の 230%。75% を超えた）
- 前日の作業ブランチの上位: work/1216-rsc-74 147分・work/1216-rsc-72 22分・work/1215-qiz-build 16分
- 前日の作業ブランチのページの再生成（手動）の all: なし

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-16） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-11-03） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

- 2026-12-16 02:34 JST @claudedevs（投稿） https://x.com/claudedevs/status/2132891939620225367
  > Claude Code can help you build evals and hill climb on them.
  >
  > Learn how both techniques work and how to fix five common problems. https://t.co/kHvhEMMbAY
  - リンク: https://x.com/ClaudeDevs/status/2132891939620225367/video/1
- 2026-12-16 02:34 JST @claudedevs（返信） https://x.com/claudedevs/status/2132891940001849471
  > If your app uses the Claude API, start with /claude-api build-eval in Claude Code, then run /claude-api hillclimb.
  >
  > Read the article: https://t.co/PgKFC2DWth
  - リンク: https://claude.dev/blog/automating-eval-design-and-hillclimbing/
- 2026-12-16 03:00 JST @claudedevs（引用） https://x.com/claudedevs/status/2132898547737796963
  > we got a legendary pebble named Brenda 🥹 what did everyone else get? https://t.co/ZDrVoBO2gr
  - リンク: https://twitter.com/alistaiir/status/2132898005913346269
- 2026-12-16 03:51 JST @claudedevs（投稿） https://x.com/claudedevs/status/2132911536733602047
  > Broadcast mode is now in beta in the Claude desktop app.
  >
  > It hides sensitive details on screen, like emails, IPs, billing, recent logins, and API keys, including ones pasted into chat. It may not catch everything.
  >
  > Turn it on in Settings under Desktop app. https://t.co/eXxRl0ufsW
  - リンク: https://x.com/ClaudeDevs/status/2132911536733602047/video/1

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-15（読めた総数 339件）
- 2026-12-13 VS Code のターミナルについて質問 https://claude.com/ja/changelog/vs-code-reads-terminal-and-tabs
  - 分類: 製品 Claude Code／使う場所 IDE／部門 エンジニアリング
  > VS Code で、ターミナルの出力をプロンプトにコピーしなくても、ビルドが失敗した理由を Claude に質問できるようになりました。
- 2026-12-14 モデルルーターのベータ版を提供開始 https://claude.com/ja/changelog/auto-model-router-beta
  - 分類: 段階 ベータ版／製品 Claude／機能 管理者コントロール・使用量と請求／部門 IT および管理者
  > 対象となる Claude Enterprise 組織の管理者は、ベータ版のモデルルーター「Auto」を有効にできるようになりました。Auto は、統合された Claude のエクスペリエンスにおいて、新しいチャットごとにモデルとエフォートレベルを選択します。
- 2026-12-14 Claude にホーム画面ウィジェットを依頼 https://claude.com/ja/changelog/home-screen-widgets-from-claude
  - 分類: 段階 ベータ版／製品 Claude／使う場所 モバイル／プラン Individual
  > iPhone、iPad、Android 向けの Claude アプリで、自分専用のホーム画面ウィジェットを Claude に依頼して作成できるようになりました。Pro、Max、Ultra プランでベータ版として提供しています。
- 2026-12-14 チャットをプロジェクトに移動 https://claude.com/ja/changelog/move-chats-into-projects
  - 分類: 段階 ベータ版／製品 Claude／機能 プロジェクト／プラン Individual
  > 自分のチャットを非公開のプロジェクトに移動できるようになりました。Pro、Max、Ultra プランでベータ版として提供しています。
- 2026-12-14 プラグイン API の一般提供を開始しました https://claude.com/ja/changelog/plugins-api-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 管理者コントロール・プラグイン／部門 IT および管理者
  > Claude Enterprise の管理者は、一般提供が開始された Plugins API を使用して、組織のプラグインを自社のツールやリリースパイプラインから管理できるようになりました。
- 2026-12-14 組織設定で「ホーム」が利用可能になりました https://claude.com/ja/changelog/home-in-organization-settings
  - 分類: 製品 Claude／機能 管理者コントロール／プラン Team・Enterprise
  > 「ホーム」では、組織の次のステップを 1 つのページにまとめて表示します。
- 2026-12-14 Claude Design が Claude に組み込まれました https://claude.com/ja/changelog/claude-design-built-into-claude
  - 分類: 製品 Claude／機能 Artifacts・デザイン／プラン Individual・Team・Enterprise
  > 同じ Claude の会話内でアイデアからデザインまで進められるようになったため、独立したサイト claude.ai/design は 2026年12月14日に終了しました。
- 2026-12-15 MCP events are now in beta in Claude Code https://claude.com/ja/changelog/mcp-event-subscriptions-in-claude-code
  - 分類: 段階 ベータ版／製品 Claude Code／機能 プラグイン／部門 エンジニアリング／プラン Individual
  > We’re testing a way for Claude Code to react to events from MCP servers, and we’d like your feedback.
- 2026-12-15 SSH sessions in Claude Desktop are now generally available https://claude.com/ja/changelog/ssh-sessions-in-claude-desktop-are-generally-available
  - 分類: 段階 一般提供中／製品 Claude Code／使う場所 デスクトップ／部門 エンジニアリング／プラン Individual・Team・Enterprise
  > SSH sessions in Claude Desktop's Code tab are now generally available, so you can run Claude Code on a remote machine you manage.
- 2026-12-15 Salesforce in Claude is now generally available https://claude.com/ja/changelog/salesforce-in-claude-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 プラグイン／部門 営業／プラン Team・Enterprise
  > Salesforce in Claude is now generally available on Team and Enterprise plans, with new skills for Marketing, Revenue Cloud, and B2B Commerce.

# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-17 13:56 JST（見た範囲: 2026-12-16 11:56 JST から。1・3・4節は開始か終了がこの後の実行）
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
- 2026-12-17 04:00 run-daily.yml failure（workflow_dispatch・cloudflare）ジョブ「live / regenerate / regenerate」：生成に失敗したページを飛ばしました: pro_pages（理由はジョブのサマリ、#533）「sns / regenerate / regenerate」：生成に失敗したページを飛ばしました: houou_pages, jwrc_pages, ouka_pages, wrcr_pages, pro_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/49878866081
- 2026-12-17 07:35 regenerate-page.yml failure（workflow_dispatch・work/1215-anl）ジョブ「regenerate」：生成に失敗したページを飛ばしました: houou_pages, jwrc_pages, ouka_pages, wrcr_pages, pro_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/49922327970
- 2026-12-17 07:49 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」：生成に失敗したページを飛ばしました: houou_pages, jwrc_pages, ouka_pages, wrcr_pages, pro_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/49924953425
- 2026-12-17 13:55 fetch-redirect-counts.yml in_progress（workflow_dispatch・work/1217-rdr） https://github.com/retroeater/mj/actions/runs/49979450977

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1217-EKS-01.md（着手 2026-12-17） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-EKS-01.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/16）: 318分（240分以上）
- 12月の累計（12/1〜12/16）: 6,929分（含まれる 3,000分の 230%。75% を超えた）
- 前日の作業ブランチの上位: work/1216-rsc-74 147分・work/1216-rsc-72 22分・work/1215-qiz-build 16分
- 前日の作業ブランチのページの再生成（手動）の all: なし

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-16 11:08 JST https://x.com/cyber_forecast/status/2133021538769416250
  > 【更新情報】
  > 米国時間2026年12月15日、デスクトップ向けChromeの更新情報が公開されました。
  > 本件更新(Windows/Mac:159.0.8154.107/.108、Linux:159.0.8154.107)にはセキュリティ修正が含まれています。配信されましたら忘れずにアップデートしてください。
  > https://t.co/ijQOReoIZ1
  - リンク: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_0515809033.html
- 2026-12-16 11:09 JST https://x.com/cyber_forecast/status/2133021586399936716
  > 【更新情報】
  > 米国時間2026年12月15日、Android向けChromeの更新プログラムが公開されました。
  > 本件更新(159.0.8154.107)には、セキュリティ修正が含まれています。更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/YVjjv072jO
  - リンク: https://chromereleases.googleblog.com/2026/12/chrome-for-android-update_01932218289.html
- 2026-12-16 11:09 JST https://x.com/cyber_forecast/status/2133021627021729951
  > 【更新情報】
  > 米国時間2026年12月15日、Firefoxの更新プログラムが公開されました。
  > 本件更新（162.0.1）には、セキュリティ修正が含まれています。忘れずにアップデートしてください。
  > https://t.co/VlCPHi7PD5
  - リンク: https://www.firefox.com/en-US/firefox/162.0.1/releasenotes/

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- 【新】#691 /live の掲載の保留（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/691
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/572
- 【新】#568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/568
- 【新】#545 帰り道の新しい回（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/545
- 【新】#506 予約実行の起動（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/506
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
- 2026-12-16 04:07 JST @claudeai（投稿） https://x.com/claudeai/status/2132915468659052919
  > Access to Claude Science is moving into Claude, so researchers can do their scientific work alongside their other projects and tools. The core features are staying the same, including running jobs on your own clusters, iterative analysis, and reproducible results.
  >
  > Access to the standalone app ends tomorrow for Pro, Max, Ultra, and Team plans (January 8 for Enterprise). You can bring your projects, chats, files, and project memory into Claude at any time, even after that.
  >
  > Learn more: https://t.co/fMjcCZwzQE
  - リンク: https://claude.com/resources/articles/claude-science-easier-to-use-and-share
- 2026-12-16 05:21 JST @claudeai（引用） https://x.com/claudeai/status/2132933995763511721
  > Max users can now claim a Claude username and profile in supported regions. Share the artifacts you make and see what others are building. https://t.co/nDcNC3aH1Q
  - リンク: https://twitter.com/claudeai/status/2130738235211129256
- 2026-12-16 06:31 JST @claudedevs（投稿） https://x.com/claudedevs/status/2132951643415367772
  > You can now have a voice conversation with Claude Code!
  >
  > Press the sound wave button and talk through what you want to build or change. Claude answers out loud and passes it to your session.
  >
  > In beta for Pro, Max, Ultra, and Team plans, on desktop and web. https://t.co/iy4NADAg7E
  - リンク: https://x.com/ClaudeDevs/status/2132951643415367772/video/1
- 2026-12-16 06:31 JST @claudedevs（返信） https://x.com/claudedevs/status/2132951645374091364
  > This works in the latest Claude desktop app and on https://t.co/scIJefCE5h in Chrome, Safari, Edge, and Opera. It's not available in the terminal, VS Code, or the mobile apps yet.
  >
  > You still approve permission prompts and plans on screen.
  - リンク: https://claude.ai/code
- 2026-12-16 07:13 JST @claudeai（引用） https://x.com/claudeai/status/2132962348159676551
  > Salesforce in Claude is now generally available, with new skills for Marketing, Revenue Cloud, and B2B Commerce alongside Sales.
  >
  > Available on Team and Enterprise plans.  https://t.co/LEt0hkp1kU https://t.co/pqYAq9IwAi
  - リンク: https://claude.ai/plugins/id/a8c81f06-e5b9-4327-a57a-11c5fdf89b47%40anthropic-plugin-directory?via=directory
  - リンク: https://twitter.com/claudeai/status/2099876514330206578
- 2026-12-17 01:47 JST @claudedevs（投稿） https://x.com/claudedevs/status/2133242571098869865
  > Plugins can now offer Claude as a sign up option.
  >
  > If you're building plugins, add support to turn more in-chat suggestions into new users. https://t.co/qIhLuJ0rr4
  - リンク: https://x.com/ClaudeDevs/status/2133242571098869865/photo/1
- 2026-12-17 01:47 JST @claudedevs（返信） https://x.com/claudedevs/status/2133242574492008643
  > Available today in beta for supported plugins on Free, Pro, Max, Ultra and Team plans.
  >
  > To add support or learn more: https://t.co/30QKlgvl7G https://t.co/2qwAJ3dgaA
  - リンク: https://claude.com/resources/articles/connect-plugins-with-claude-account
  - リンク: https://x.com/ClaudeDevs/status/2133242574492008643/photo/1
- 2026-12-17 02:14 JST @claudeai（投稿） https://x.com/claudeai/status/2133249367868092649
  > Claude for Outlook is now generally available, joining Claude for Excel, PowerPoint, and Word on all paid plans.
  >
  > We've also added new redlining capabilities in Word, and faster deck building in PowerPoint.
  >
  > Read more: https://t.co/999PMASk8V https://t.co/ImLAd00tmA
  - リンク: https://claude.com/resources/articles/claude-for-microsoft-365-enterprise
  - リンク: https://x.com/claudeai/status/2133249367868092649/video/1
- 2026-12-17 02:59 JST @claudedevs（引用） https://x.com/claudedevs/status/2133260745257234890
  > OpenTelemetry tracing is now generally available on the Claude Platform, including Claude Platform on AWS and Claude Models on Google Cloud (Anthropic Managed).
  >
  > Send traces from the Messages API, Claude Managed Agents, and Claude Code to monitoring tools you already use and love.
  >
  > Docs: https://t.co/5hcJjBj7Je
  - リンク: https://platform.claude.com/docs/en/manage-claude/opentelemetry
- 2026-12-17 02:59 JST @claudedevs（返信） https://x.com/claudedevs/status/2133260746968723818
  > New since beta:
  > - Trace tool use into your MCP servers
  > - Track token usage and errors
  > - See which requests in a batch failed
  > - Connect to more tools, with 20+ setup guides now available
  >
  > Blog: https://t.co/xKXwbVFrX8
  - リンク: https://claude.com/resources/articles/agent-observability-on-the-claude-platform
- 2026-12-17 04:00 JST @claudedevs（投稿） https://x.com/claudedevs/status/2133275978743087178
  > The Anthropic Rust SDK is now in public beta 🦀
  >
  >  Use the full Messages API and Claude Managed Agents from Rust.
  >
  >  To install: `cargo add anthropic` https://t.co/0GuA79p2fb
  - リンク: https://x.com/ClaudeDevs/status/2133275978743087178/video/1
- 2026-12-17 04:00 JST @claudedevs（返信） https://x.com/claudedevs/status/2133275979447750746
  > Share your feedback with us on GitHub: https://t.co/VmDTjX6X2Q
  >
  > Read more in the docs: https://t.co/XdZYEQ6eYr
  - リンク: https://github.com/anthropics/anthropic-sdk-rust
  - リンク: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-16（読めた総数 353件）
- 2026-12-14 Claude Docs のリンクをアカウントなしで開けるようになりました https://claude.com/ja/changelog/claude-docs-links-open-without-an-account
  - 分類: 製品 Claude／機能 Artifacts／プラン Enterprise・Individual・Team
  > リンクで共有する新しい Claude Docs のほとんどは、Claude アカウントをお持ちでない方も開けるようになりました。
- 2026-12-14 モデルルーターのベータ版を提供開始 https://claude.com/ja/changelog/auto-model-router-beta
  - 分類: 段階 ベータ版／製品 Claude／機能 管理者コントロール・使用量と請求／部門 IT および管理者／プラン Enterprise
  > 対象となる Claude Enterprise 組織の管理者は、ベータ版のモデルルーター「Auto」を有効にできるようになりました。Auto は、統合された Claude のエクスペリエンスにおいて、新しいチャットごとにモデルとエフォートレベルを選択します。
- 2026-12-14 Claude にホーム画面ウィジェットを依頼 https://claude.com/ja/changelog/home-screen-widgets-from-claude
  - 分類: 段階 ベータ版／製品 Claude／使う場所 モバイル／プラン Individual
  > iPhone、iPad、Android 向けの Claude アプリで、自分専用のホーム画面ウィジェットを Claude に依頼して作成できるようになりました。Pro、Max、Ultra プランでベータ版として提供しています。
- 2026-12-14 チャットをプロジェクトに移動 https://claude.com/ja/changelog/move-chats-into-projects
  - 分類: 段階 ベータ版／製品 Claude／機能 プロジェクト／プラン Individual
  > 自分のチャットを非公開のプロジェクトに移動できるようになりました。Pro、Max、Ultra プランでベータ版として提供しています。
- 2026-12-14 プラグイン API の一般提供を開始しました https://claude.com/ja/changelog/plugins-api-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 管理者コントロール・プラグイン／部門 IT および管理者／プラン Enterprise
  > Claude Enterprise の管理者は、一般提供が開始された Plugins API を使用して、組織のプラグインを自社のツールやリリースパイプラインから管理できるようになりました。
- 2026-12-14 組織設定で「ホーム」が利用可能になりました https://claude.com/ja/changelog/home-in-organization-settings
  - 分類: 製品 Claude／機能 管理者コントロール／プラン Team・Enterprise
  > 「ホーム」では、組織の次のステップを 1 つのページにまとめて表示します。
- 2026-12-14 Claude Design が Claude に組み込まれました https://claude.com/ja/changelog/claude-design-built-into-claude
  - 分類: 製品 Claude／機能 Artifacts・デザイン／プラン Individual・Team・Enterprise
  > 同じ Claude の会話内でアイデアからデザインまで進められるようになったため、独立したサイト claude.ai/design は 2026年12月14日に終了しました。
- 2026-12-15 Claude Code で MCP イベントがベータ版として利用可能になりました https://claude.com/ja/changelog/mcp-event-subscriptions-in-claude-code
  - 分類: 段階 ベータ版／製品 Claude Code／機能 プラグイン／部門 エンジニアリング／プラン Individual
  > Claude Code が MCP サーバーからのイベントに反応できるようにする仕組みをテスト中です。ぜひフィードバックをお寄せください。
- 2026-12-15 Claude Desktop の SSH セッションの一般提供を開始しました https://claude.com/ja/changelog/ssh-sessions-in-claude-desktop-are-generally-available
  - 分類: 段階 一般提供中／製品 Claude Code／使う場所 デスクトップ／部門 エンジニアリング／プラン Individual・Team・Enterprise
  > Claude Desktop の Code タブでの SSH セッションの一般提供を開始しました。ご自身で管理しているリモートマシン上で Claude Code を実行できます。
- 2026-12-15 Claude で Salesforce が一般提供開始 https://claude.com/ja/changelog/salesforce-in-claude-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 プラグイン／部門 営業／プラン Team・Enterprise
  > Salesforce in Claude が Team プランと Enterprise プランで一般提供となりました。Marketing、Revenue Cloud、B2B Commerce 向けの新しい Skills も利用できます。
- 2026-12-15 /buddy が復活しました https://claude.com/ja/changelog/buddy-is-now-available-in-claude-code
  - 分類: 段階 一般提供中／製品 Claude Code／使う場所 デスクトップ・CLI・ウェブ／部門 エンジニアリング／プラン Individual
  > 現在、Pro、Max、Ultra の各アカウントで 01月03日まで孵化中です。
- 2026-12-15 Max プランで Claude プロフィールが利用可能になりました https://claude.com/ja/changelog/claude-profiles-on-max-plans
  - 分類: 段階 ベータ版／製品 Claude／機能 Artifacts／プラン Individual
  > Claude のプロフィールとユーザー名（ベータ版）が、Ultra プランに加えて Max プランでも利用できるようになりました。これにより、Max プランの加入者も自分のプロフィールを設定できます。
- 2026-12-15 Claude Code での音声会話 https://claude.com/ja/changelog/voice-conversations-in-claude-code
  - 分類: 段階 ベータ版／製品 Claude Code／機能 音声／プラン Individual・Team
  > ウェブ版とデスクトップ版の Claude Code で、Claude と音声で会話できるようになりました。Pro、Max、Ultra、Team プランでベータ版として提供しています。
- 2026-12-15 3P 環境の Claude Desktop で Design と Slides の一般提供を開始 https://claude.com/ja/changelog/design-and-slides-desktop-3p-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 デザイン／使う場所 デスクトップ／部門 IT および管理者
  > Claude でデザインやスライド資料を作成できる Design と Slides が、サードパーティ（3P）環境の Claude Desktop で一般提供されるようになりました。
- 2026-12-16 マネージド MCP サーバーでファイルの送信と保存ができるようになりました https://claude.com/ja/changelog/desktop-3p-mcp-file-transfers
  - 分類: 製品 Claude／使う場所 デスクトップ／部門 IT および管理者
  > サードパーティ（3P）環境の Claude Desktop で、管理対象の Model Context Protocol（MCP）サーバーのうち HTTP サーバーにファイルを送信し、サーバーから返されたファイルを保存できるようになりました。
- 2026-12-16 Claude for Word now lists its redlines in one place https://claude.com/ja/changelog/claude-for-word-redlining
  - 分類: 製品 Claude／使う場所 Claude for Microsoft 365／部門 法務／プラン Individual・Team・Enterprise
  > Claude for Word now lists its edits to a counterparty's markup as tracked changes in one place, so you can accept or reject each one.
- 2026-12-16 MCP tunnels are now generally available on Claude Enterprise https://claude.com/ja/changelog/mcp-tunnels-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 プラグイン・セキュリティとコンプライアンス／部門 エンジニアリング・セキュリティ／プラン Enterprise
  > Connect Claude to MCP servers inside your private network with MCP tunnels, now generally available on Claude Enterprise.
- 2026-12-16 Security center now covers Claude for Microsoft 365 https://claude.com/ja/changelog/security-center-covers-microsoft-365
  - 分類: 製品 Claude／機能 管理者コントロール・セキュリティとコンプライアンス／部門 IT および管理者・セキュリティ／プラン Enterprise
  > Claude Enterprise admins can now review the security controls for Claude in Excel, Word, PowerPoint, and Outlook in the security center.
- 2026-12-16 Claude for PowerPoint now builds slides in parallel https://claude.com/ja/changelog/claude-for-powerpoint-parallel-slides
  - 分類: 段階 一般提供中／製品 Claude／使う場所 Claude for Microsoft 365／プラン Individual・Team・Enterprise
  > Claude for PowerPoint now builds several slides at once, so you can get a full deck back sooner.
- 2026-12-16 Rust SDK for the Claude API is now available https://claude.com/ja/changelog/rust-sdk-for-claude-api
  - 分類: 段階 ベータ版／製品 Claude Platform／部門 エンジニアリング／プラン API
  > The Rust SDK for the Claude API is now available in public beta, so you can build with Claude in Rust using typed requests and responses.
- 2026-12-16 OpenTelemetry for the Claude Platform is generally available https://claude.com/ja/changelog/opentelemetry-for-claude-platform-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude Platform・Claude Managed Agents／部門 エンジニアリング
  > OpenTelemetry for the Claude Platform is now generally available, so you can trace Claude requests in the observability platform you already use.
- 2026-12-16 Sign in to plugins with your Claude account https://claude.com/ja/changelog/sign-in-with-claude-is-now-available
  - 分類: 段階 ベータ版／製品 Claude・Claude Platform／機能 プラグイン／プラン Individual・Team
  > Now in beta: sign up for or sign in to supported plugins with your Claude account, so you have one less login to manage.

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- 取得できず（取得のジョブのログに結果の行が無い）

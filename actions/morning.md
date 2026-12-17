# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-18 04:06 JST（見た範囲: 2026-12-17 02:06 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-17 04:00 run-daily.yml failure（workflow_dispatch・cloudflare）ジョブ「live / regenerate / regenerate」：生成に失敗したページを飛ばしました: pro_pages（理由はジョブのサマリ、#533）「sns / regenerate / regenerate」：生成に失敗したページを飛ばしました: houou_pages, jwrc_pages, ouka_pages, wrcr_pages, pro_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/49878866081
- 2026-12-17 07:35 regenerate-page.yml failure（workflow_dispatch・work/1215-anl）ジョブ「regenerate」：生成に失敗したページを飛ばしました: houou_pages, jwrc_pages, ouka_pages, wrcr_pages, pro_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/49922327970
- 2026-12-17 07:49 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」：生成に失敗したページを飛ばしました: houou_pages, jwrc_pages, ouka_pages, wrcr_pages, pro_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/49924953425
- 2026-12-17 19:16 check-assets.yml failure（workflow_dispatch・work/1217-rdr）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/50029590269
- 2026-12-18 02:07 fetch-redirect-counts.yml cancelled（workflow_dispatch・work/1217-rdr） https://github.com/retroeater/mj/actions/runs/50109715055
- 2026-12-18 02:08 regenerate-page.yml failure（workflow_dispatch・work/1217-lvp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/50109904543
- 2026-12-18 04:00 run-daily.yml in_progress（workflow_dispatch・cloudflare） https://github.com/retroeater/mj/actions/runs/50132789019

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

なし

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/17）: 107分
- 12月の累計（12/1〜12/17）: 7,036分（含まれる 3,000分の 234%。75% を超えた）
- 前日の作業ブランチの上位: work/1217-rdr 13分・work/1216-itj 11分・work/1215-anl 8分
- 前日の作業ブランチのページの再生成（手動）の all: work/1215-anl 1回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-17 14:01 JST https://x.com/cyber_forecast/status/2133427221301961125
  > 【事業者向け】12月17日23時（日本時間）にPHPがセキュリティリリースを予定しております。本脆弱性の影響を受けるのは一般的ではない構成に限定される等の内容が告知されています。以下のリンクを確認のうえ、必要に応じて修正パッチを適用できるよう準備をお願いいたします
  > https://t.co/h1VJujyZTd
  - リンク: https://www.php.net/
- 2026-12-17 18:28 JST https://x.com/cyber_forecast/status/2133494584080744557
  > 【事業者向け】国家サイバー統括室は、年末年始におけるセキュリティに関する注意喚起を情報処理推進機構と連名で発出しました。長期休暇期間においても引き続き警戒いただくとともに、セキュリティ対策や脆弱性への対応等について、今一度確認いただくようお願いいたします。 https://t.co/cCXZCf5lnk
  - リンク: https://www.cyber.go.jp/pdf/press/261217_nenmatsunenshi.pdf
- 2026-12-17 23:32 JST https://x.com/cyber_forecast/status/2133570931343999067
  > 【事業者向け】2026年12月17日23時過ぎ（日本時間）、PHPにおいて、深刻度「重大」を含む複数の脆弱性情報及び修正パッチが公開されました。対象環境の管理者は、影響の有無を確認の上、アップデートの適用など必要な対策をお願いします。
  > https://t.co/XbnNZSViUl
  - リンク: https://www.php.net/archive/2026.php

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- 【新】#691 /live の掲載の保留（最終更新 2026-12-18） https://github.com/retroeater/mj/issues/691
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-18） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/572
- 【新】#568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-18） https://github.com/retroeater/mj/issues/568
- 【新】#545 帰り道の新しい回（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/545
- 【新】#506 予約実行の起動（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/506
- 【新】#481 予定表の変化（最終更新 2026-12-18） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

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
- 2026-12-17 05:12 JST @claudedevs（投稿） https://x.com/claudedevs/status/2133294172589232285
  > Our engineers who migrated the Messages API from Python to Rust barely knew the language.
  >
  > @arvin and @bharat discuss how the team gave Claude a goal, the logs, and telemetry to check its work.
  >
  > Watch the full conversation: https://t.co/lLP1mbSlBd https://t.co/FqOA4dGWJR
  - リンク: https://www.youtube.com/watch?v=fTWF6Z_CdyA
  - リンク: https://x.com/ClaudeDevs/status/2133294172589232285/video/1
- 2026-12-17 05:12 JST @claudedevs（返信） https://x.com/claudedevs/status/2133294174309073168
  > We also published this blog post detailing our approach to the Rust migration:
  > https://t.co/RUy2ULUxGm
  - リンク: https://www.anthropic.com/research/migrating-api-to-rust
- 2026-12-17 05:32 JST @claudeai（投稿） https://x.com/claudeai/status/2133299265791316265
  > Radical Health gives cancer patients anywhere in the US an expert opinion on what their treatment would look like with the world’s top oncologists, plus 24/7 nursing support.
  >
  > Founder and CEO Simone Korsgaard Jensen on building it with Claude. https://t.co/Lz9dQJYUGR
  - リンク: https://x.com/claudeai/status/2133299265791316265/video/1
- 2026-12-18 02:23 JST @claudeai（リポスト） https://x.com/claudeai/status/2133614049317257431
  > RT @AnthropicAI: We’ve worked with Claude to produce tens of thousands of candidate discoveries in molecular biology.
  >
  > We’re now sharing th…
- 2026-12-18 03:03 JST @claudeai（投稿） https://x.com/claudeai/status/2133624240683589660
  > You can now talk rather than type in almost any app on your computer with quick write.
  >
  > Hold a shortcut and speak, or ask Claude to draft a reply for you.
  >
  > Turn it on in the Claude desktop app. In beta on Free, Pro, Max, and Ultra. https://t.co/Lu0I632kfY
  - リンク: https://x.com/claudeai/status/2133624240683589660/video/1
- 2026-12-18 03:03 JST @claudeai（返信） https://x.com/claudeai/status/2133624242889687348
  > Claude can now translate out loud between you and someone who speaks another language when you share your phone.
  >
  > Live translation is in beta on iPhone and Android, for Pro, Max, and Ultra plans. https://t.co/SJyKvIUwhK
  - リンク: https://x.com/claudeai/status/2133624242889687348/photo/1
- 2026-12-18 03:03 JST @claudeai（返信） https://x.com/claudeai/status/2133624245741580689
  > You can also dictate to Claude in 60 languages and use voice mode in 50, including Arabic, Tagalog, Tamil, Thai, Urdu, and more.
  >
  > Available on all plans. Languages other than English are in beta.
  >
  > Read more: https://t.co/uSnHqQ7a97
  - リンク: https://claude.com/resources/articles/talk-instead-of-type

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-17（読めた総数 355件）
- 2026-12-15 Claude Code で MCP イベントがベータ版として利用可能になりました https://claude.com/ja/changelog/mcp-event-subscriptions-in-claude-code
  - 分類: 段階 ベータ版／製品 Claude Code／機能 プラグイン／部門 エンジニアリング／プラン 個人
  > Claude Code が MCP サーバーからのイベントに反応できるようにする仕組みをテスト中です。ぜひフィードバックをお寄せください。
- 2026-12-15 Claude Desktop の SSH セッションの一般提供を開始しました https://claude.com/ja/changelog/ssh-sessions-in-claude-desktop-are-generally-available
  - 分類: 段階 一般提供中／製品 Claude Code／使う場所 デスクトップ／部門 エンジニアリング／プラン 個人・Team・Enterprise
  > Claude Desktop の Code タブでの SSH セッションの一般提供を開始しました。ご自身で管理しているリモートマシン上で Claude Code を実行できます。
- 2026-12-15 Claude で Salesforce が一般提供開始 https://claude.com/ja/changelog/salesforce-in-claude-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 プラグイン／部門 営業／プラン Team・Enterprise
  > Salesforce in Claude が Team プランと Enterprise プランで一般提供となりました。Marketing、Revenue Cloud、B2B Commerce 向けの新しい Skills も利用できます。
- 2026-12-15 /buddy が復活しました https://claude.com/ja/changelog/buddy-is-now-available-in-claude-code
  - 分類: 段階 一般提供中／製品 Claude Code／使う場所 デスクトップ・CLI・ウェブ／部門 エンジニアリング／プラン 個人
  > 現在、Pro、Max、Ultra の各アカウントで 01月03日まで孵化中です。
- 2026-12-15 Max プランで Claude プロフィールが利用可能になりました https://claude.com/ja/changelog/claude-profiles-on-max-plans
  - 分類: 段階 ベータ版／製品 Claude／機能 Artifacts／プラン 個人
  > Claude のプロフィールとユーザー名（ベータ版）が、Ultra プランに加えて Max プランでも利用できるようになりました。これにより、Max プランの加入者も自分のプロフィールを設定できます。
- 2026-12-15 Claude Code での音声会話 https://claude.com/ja/changelog/voice-conversations-in-claude-code
  - 分類: 段階 ベータ版／製品 Claude Code／機能 音声／プラン 個人・Team
  > ウェブ版とデスクトップ版の Claude Code で、Claude と音声で会話できるようになりました。Pro、Max、Ultra、Team プランでベータ版として提供しています。
- 2026-12-15 3P 環境の Claude Desktop で Design と Slides の一般提供を開始 https://claude.com/ja/changelog/design-and-slides-desktop-3p-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 デザイン／使う場所 デスクトップ／部門 IT および管理者
  > Claude でデザインやスライド資料を作成できる Design と Slides が、サードパーティ（3P）環境の Claude Desktop で一般提供されるようになりました。
- 2026-12-16 マネージド MCP サーバーでファイルの送信と保存ができるようになりました https://claude.com/ja/changelog/desktop-3p-mcp-file-transfers
  - 分類: 製品 Claude／使う場所 デスクトップ／部門 IT および管理者
  > サードパーティ（3P）環境の Claude Desktop で、管理対象の Model Context Protocol（MCP）サーバーのうち HTTP サーバーにファイルを送信し、サーバーから返されたファイルを保存できるようになりました。
- 2026-12-16 Claude for Word の赤入れを 1 か所で一覧表示できるようになりました https://claude.com/ja/changelog/claude-for-word-redlining
  - 分類: 製品 Claude／使う場所 Claude for Microsoft 365／部門 法務／プラン 個人・Team・Enterprise
  > Claude for Word は、相手方のマークアップに対して行った編集を変更履歴として 1 か所にまとめて表示するようになりました。各変更を個別に承諾または却下できます。
- 2026-12-16 Claude Enterprise で MCP トンネルの一般提供を開始しました https://claude.com/ja/changelog/mcp-tunnels-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 プラグイン・セキュリティとコンプライアンス／部門 エンジニアリング・セキュリティ／プラン Enterprise
  > MCP トンネルを使用して、プライベートネットワーク内の MCP サーバーに Claude を接続できます。MCP トンネルは Claude Enterprise で一般提供を開始しました。
- 2026-12-16 セキュリティセンターの対象に Claude for Microsoft 365 が追加されました https://claude.com/ja/changelog/security-center-covers-microsoft-365
  - 分類: 製品 Claude／機能 管理者コントロール・セキュリティとコンプライアンス／部門 IT および管理者・セキュリティ／プラン Enterprise
  > Claude Enterprise の管理者は、セキュリティセンターで Claude in Excel、Word、PowerPoint、Outlook のセキュリティ管理機能を確認できるようになりました。
- 2026-12-16 Claude for PowerPoint がスライドを並行して作成できるようになりました https://claude.com/ja/changelog/claude-for-powerpoint-parallel-slides
  - 分類: 段階 一般提供中／製品 Claude／使う場所 Claude for Microsoft 365／プラン 個人・Team・Enterprise
  > Claude for PowerPoint が複数のスライドを同時に作成するようになったため、プレゼン資料全体をより早く受け取れます。
- 2026-12-16 Claude API 向け Rust SDK の提供を開始しました https://claude.com/ja/changelog/rust-sdk-for-claude-api
  - 分類: 段階 ベータ版／製品 Claude Platform／部門 エンジニアリング／プラン API
  > Claude API 向けの Rust SDK がパブリックベータ版として利用可能になりました。型付きのリクエストとレスポンスを使用して、Rust で Claude を活用した開発を行えます。
- 2026-12-16 Claude Platform 向け OpenTelemetry の一般提供を開始 https://claude.com/ja/changelog/opentelemetry-for-claude-platform-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude Platform・Claude Managed Agents／部門 エンジニアリング
  > Claude Platform 向けの OpenTelemetry の一般提供を開始しました。すでに使用しているオブザーバビリティプラットフォームで Claude へのリクエストをトレースできます。
- 2026-12-16 Claude アカウントでプラグインにサインイン https://claude.com/ja/changelog/sign-in-with-claude-is-now-available
  - 分類: 段階 ベータ版／製品 Claude・Claude Platform／機能 プラグイン／プラン 個人・Team
  > ベータ版で提供開始：対応プラグインに Claude アカウントで新規登録またはサインインできるようになりました。管理するログイン情報が 1 つ減ります。
- 2026-12-17 Dictate with quick write https://claude.com/ja/changelog/dictate-with-quick-write
  - 分類: 段階 ベータ版／製品 Claude／機能 音声／使う場所 デスクトップ／プラン 個人
  > Quick write, now rolling out in beta, lets you dictate with Claude in other apps on macOS, Windows, and Linux (X11), and what you say is typed where your cursor is.

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-16（読めた総数 24件）
- 2026-12-16 Rethinking Claude Code best practices https://claude.dev/blog/rethinking-claude-code-best-practices/
  > Our best practices moved from the prompt to your setup. Here’s how to set up long-running sessions that are more secure, stay on task, and end up with code that passes your checks.

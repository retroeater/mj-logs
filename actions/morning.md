# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-19 09:30 JST（見た範囲: 2026-12-18 07:30 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-18 09:34 regenerate-page.yml failure（workflow_dispatch・work/1218-eks）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/50193597813
- 2026-12-18 10:03 regenerate-page.yml failure（workflow_dispatch・work/1218-zti）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/50197802317
- 2026-12-18 16:33 check-assets.yml failure（workflow_dispatch・work/1218-wrt-4）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/50249115270
- 2026-12-19 09:29 check-assets.yml in_progress（workflow_dispatch・work/1219-wkp） https://github.com/retroeater/mj/actions/runs/50418403685
- 2026-12-19 09:29 update-live-channel.yml in_progress（workflow_dispatch・work/1219-wkp） https://github.com/retroeater/mj/actions/runs/50418406115
- 2026-12-19 09:29 check-image-links.yml in_progress（workflow_dispatch・work/1219-wkp） https://github.com/retroeater/mj/actions/runs/50418411191
- 2026-12-19 09:29 regenerate-page.yml in_progress（workflow_dispatch・work/1219-wkp） https://github.com/retroeater/mj/actions/runs/50418413332
- 2026-12-19 09:29 check-sheets-reader.yml in_progress（workflow_dispatch・work/1219-wkp） https://github.com/retroeater/mj/actions/runs/50418415534

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-12-18 23:56 regenerate-page.yml success（workflow_dispatch・cloudflare）所要 8分19秒（直近20回の中央値 2分37秒） https://github.com/retroeater/mj/actions/runs/50320747349
- 2026-12-18 23:57 regenerate-page.yml success（push・cloudflare）所要 8分31秒（直近20回の中央値 2分37秒） https://github.com/retroeater/mj/actions/runs/50320922976

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

- 2026-12-18 14:06 check-assets.yml success（workflow_dispatch・cloudflare）それ以前の cloudflare の実行 0 件に success なし https://github.com/retroeater/mj/actions/runs/50229697782

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1218-BPR-05.md（着手 2026-12-18） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-05.md
- CHAT-1218-BPR-06.md（着手 2026-12-18） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-06.md
- CHAT-1219-TOP-111.md（着手 2026-12-19） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-TOP-111.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/18）: 333分（240分以上）
- 12月の累計（12/1〜12/18）: 7,369分（含まれる 3,000分の 245%。75% を超えた）
- 前日の作業ブランチの上位: work/1218-wrt-4 35分・work/1217-rdr 23分・work/1218-eks 22分
- 前日の作業ブランチのページの再生成（手動）の all: work/1218-eks 1回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-17 23:32 JST https://x.com/cyber_forecast/status/2133570931343999067
  > 【事業者向け】2026年12月17日23時過ぎ（日本時間）、PHPにおいて、深刻度「重大」を含む複数の脆弱性情報及び修正パッチが公開されました。対象環境の管理者は、影響の有無を確認の上、アップデートの適用など必要な対策をお願いします。
  > https://t.co/XbnNZSViUl
  - リンク: https://www.php.net/archive/2026.php
- 2026-12-18 11:38 JST https://x.com/cyber_forecast/status/2133753633770758351
  > 【更新情報】
  > 米国時間2026年12月17日、Microsoft Edgeの更新プログラムが公開されました。
  > 本件更新（159.0.4402.70）にはセキュリティ修正が含まれています。更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/rnSFlgax8X
  - リンク: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security
- 2026-12-18 11:38 JST https://x.com/cyber_forecast/status/2133753685666869722
  > 【更新情報】
  > 米国時間2026年12月17日、GoogleからChromeOSのセキュリティアップデート情報が公開されました（バージョン名:150.0.7871.323）。
  > 更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/MQ28NOM7Ov
  - リンク: https://chromereleases.googleblog.com/2026/12/long-term-support-channel-update-for.html
- 2026-12-18 11:38 JST https://x.com/cyber_forecast/status/2133753716406927691
  > 【更新情報】
  > 米国時間2026年12月17日、Android向けChromeの更新プログラムが公開されました。
  > 本件更新(159.0.8154.112)には、セキュリティ修正が含まれています。更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/2TILcsrmz3
  - リンク: https://chromereleases.googleblog.com/2026/12/chrome-for-android-update_01616861603.html
- 2026-12-18 11:38 JST https://x.com/cyber_forecast/status/2133753815291830501
  > 【更新情報】
  > 米国時間2026年12月17日、デスクトップ向けChromeの更新情報が公開されました。
  > 本件更新(Windows/Mac:159.0.8154.112/.113、Linux:159.0.8154.112)にはセキュリティ修正が含まれています。配信されましたら忘れずにアップデートしてください。
  > https://t.co/I1xAMzNrUq
  - リンク: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01147941507.html
- 2026-12-18 11:39 JST（リポスト） https://x.com/cyber_forecast/status/2133753885017972853
  > RT @IPAjp: 「2026年度 年末年始におけるセキュリティ対策について」を公開⚠️
  > 国内の企業・組織の皆さまが年末年始の長期休暇を迎えるにあたり、長期休暇期間中に必要となる情報セキュリティ対策をご案内します。
  >
  > 詳細はこちら👇
  > https://t.co/NZ7HjKrS…
- 2026-12-18 11:39 JST（リポスト） https://x.com/cyber_forecast/status/2133753937610359082
  > RT @kinki_bt: 【報道資料】
  > 「サイバーセキュリティセミナーin滋賀」を開催
  >
  > 🔐 サイバー攻撃への備えはできていますか？
  > セキュリティ対策や、SCS評価制度、サイバーセキュリティお助け隊サービスを解説！
  > ぜひご参加ください📢
  >
  > 📅 2027年1月26日（火）
  > 📍コ…
- 2026-12-18 16:54 JST（リポスト） https://x.com/cyber_forecast/status/2133833297444966578
  > RT @gov_online: 📱SNSの投稿から個人が特定されることも⚠️
  >
  > SNSに投稿するとき、どれくらい個人情報を意識していますか？
  >
  > 「これくらいなら大丈夫」と思っていても、ほかの情報と組み合わせることで、個人が特定されるおそれがあります。… https://t.co…

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- 【新】#691 /live の掲載の保留（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/691
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/679
- 【新】#572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-18） https://github.com/retroeater/mj/issues/568
- 【新】#545 帰り道の新しい回（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/506
- 【新】#481 予定表の変化（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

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
- 2026-12-18 04:07 JST @claudedevs（投稿） https://x.com/claudedevs/status/2133640119160598638
  > The Claude Code team uses artifacts to test hypotheses, settle design decisions, track live KPIs, and run a review queue that updates itself.
  >
  > We wrote up examples, and how we decide which artifacts to keep:
  >
  > https://t.co/He32hFS4xi
  - リンク: https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts
- 2026-12-18 04:07 JST @claudeai（投稿） https://x.com/claudeai/status/2133640163351777650
  > Companies building products on the Claude Platform can now offer their eligible customers zero data retention (ZDR) with Enterprise Frontier Safeguards, available today in public beta.
  >
  > Read more: https://t.co/O0o1v1Z88H
  - リンク: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards
- 2026-12-18 05:13 JST @claudedevs（投稿） https://x.com/claudedevs/status/2133656801111679125
  > Claude Code on desktop can now answer your messages while it's still working.
  >
  > Ask how it's going or add a request, and Claude replies quickly without interrupting the task.
  >
  > Rolling out now, make sure to update the app. https://t.co/XxuaRN7kf3
  - リンク: https://x.com/ClaudeDevs/status/2133656801111679125/video/1
- 2026-12-18 06:36 JST @claudedevs（投稿） https://x.com/claudedevs/status/2133677663692947473
  > As the models get better and sessions run much longer, the way we work with them in Claude Code changes too.
  >
  > We've written a deep dive on what that looks like in practice, and how to set up your repo so you can trust the work you get back.
  >
  > https://t.co/uaAnftDy8d
  - リンク: https://claude.dev/blog/rethinking-claude-code-best-practices/
- 2026-12-19 00:34 JST @claudeai（投稿） https://x.com/claudeai/status/2133949120301912506
  > EINDER is Boris Acket’s ongoing series about the pull between control and surrender. For this edition, Boris used Claude Code to build a 3D simulation, so he could sketch how the fabric might move before it was ever hung. https://t.co/69VvARK85O
  - リンク: https://x.com/claudeai/status/2133949120301912506/video/1

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-18（読めた総数 371件）
- 【新】2026-12-14 Your library is now available https://claude.com/ja/changelog/your-library
  - 分類: 製品 Claude／機能 Artifacts／プラン 個人
  > Your library now keeps chats and artifacts together on Free, Pro, Max, and Ultra plans, on the web and Claude Desktop.
- 【新】2026-12-16 Web search turns on by default https://claude.com/ja/changelog/web-search-on-by-default
  - 分類: 製品 Claude／機能 ウェブ検索・管理者コントロール／部門 IT および管理者／プラン Enterprise
  > On January 15, 2027, web search turns on for existing Enterprise organizations that haven't saved a setting for it.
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
- 【新】2026-12-16 複数の Google アカウントを接続 https://claude.com/ja/changelog/connect-multiple-google-accounts
  - 分類: 段階 ベータ版／製品 Claude／プラン 個人
  > Gmail、Google カレンダー、Google ドライブのアカウントを複数接続できるようになりました。1 つのチャットで、すべての受信トレイを検索したり、複数のカレンダーをまたいで都合のよい時間を見つけたりできます。
- 2026-12-16 Claude Platform 向け OpenTelemetry の一般提供を開始 https://claude.com/ja/changelog/opentelemetry-for-claude-platform-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude Platform・Claude Managed Agents／部門 エンジニアリング
  > Claude Platform 向けの OpenTelemetry の一般提供を開始しました。すでに使用しているオブザーバビリティプラットフォームで Claude へのリクエストをトレースできます。
- 2026-12-16 Claude アカウントでプラグインにサインイン https://claude.com/ja/changelog/sign-in-with-claude-is-now-available
  - 分類: 段階 ベータ版／製品 Claude・Claude Platform／機能 プラグイン／プラン 個人・Team
  > ベータ版で提供開始：対応プラグインに Claude アカウントで新規登録またはサインインできるようになりました。管理するログイン情報が 1 つ減ります。
- 【新】2026-12-17 More voice and dictation languages https://claude.com/ja/changelog/more-voice-and-dictation-languages
  - 分類: 段階 ベータ版／製品 Claude／機能 音声／プラン Enterprise・個人・Team
  > Voice mode and dictation now work in more languages, in beta on all plans.
- 【新】2026-12-17 Usage and estimated spend views are now available in Claude for Government https://claude.com/ja/changelog/government-usage-and-spend-views
  - 分類: 段階 ベータ版／製品 Claude
  > Organization Owners in Claude for Government can now see usage and estimated spend, and pull the same figures through the Analytics API, both in beta.
- 【新】2026-12-17 Claude can now translate conversations out loud https://claude.com/ja/changelog/claude-translates-face-to-face-conversations
  - 分類: 段階 ベータ版／製品 Claude／機能 音声／プラン 個人
  > With live translation, now in beta, you and someone who speaks another language can share one phone, and Claude translates out loud for both of you.
- 2026-12-17 クイックライトで音声入力 https://claude.com/ja/changelog/dictate-with-quick-write
  - 分類: 段階 ベータ版／製品 Claude／機能 音声／使う場所 デスクトップ／プラン 個人
  > 現在ベータ版として順次提供中の Quick write を使うと、macOS、Windows、Linux（X11）の他のアプリでも Claude で音声入力ができ、話した内容がカーソルの位置に入力されます。
- 【新】2026-12-17 対象となる顧客に Enterprise Frontier Safeguards によるゼロデータ保持を提供 https://claude.com/ja/changelog/enterprise-frontier-safeguards-for-platforms-beta
  - 分類: 段階 ベータ版／製品 Claude Platform／機能 セキュリティとコンプライアンス・保護措置／部門 セキュリティ／プラン API
  > Claude を基盤に製品を構築している企業は、現在ベータ版として提供中の Enterprise Frontier Safeguards により、対象となる顧客にゼロデータ保持を提供できるようになりました。
- 【新】2026-12-17 スマートレポート MCP がベータ版で利用可能になりました https://claude.com/ja/changelog/smart-reports-mcp
  - 分類: 段階 ベータ版／製品 Claude／機能 管理者コントロール・セキュリティとコンプライアンス／部門 IT および管理者・セキュリティ／プラン Enterprise
  > スマートレポート MCP を使うと、Claude Enterprise の管理者は、組織で Claude がどのように利用されているかをチャットで Claude に質問できます。
- 【新】2026-12-17 Claude Data の認定クエリとライブ共有の一般提供を開始 https://claude.com/ja/changelog/claude-data-certified-queries-live-sharing-ga
  - 分類: 段階 一般提供中／製品 Claude／機能 Artifacts／部門 データサイエンス／プラン Team・Enterprise
  > Claude Data の認定クエリとライブ共有は、ベータ版を終了しました。
- 【新】2026-12-17 Claude Motion の一般提供を開始しました https://claude.com/ja/changelog/claude-motion-is-now-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 Artifacts／プラン Enterprise・Team
  > Claude Motion が Team プランと Enterprise プランで一般提供になりました。グラフ、テキスト、図形、画像にアニメーションを付け、その後で単語、数値、タイミングをどれでも変更できます。
- 【新】2026-12-17 Claude Whiteboards の一般提供を開始しました https://claude.com/ja/changelog/claude-whiteboards-is-now-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 Artifacts／プラン Enterprise・個人・Team
  > 共有ボード上でチームが Claude とブレインストーミングできる Claude Whiteboards の一般提供を開始しました。
- 【新】2026-12-17 Claude Sheets の一般提供を開始しました https://claude.com/ja/changelog/claude-sheets-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 Artifacts／プラン Enterprise・個人・Team
  > トラッカー、予算表、財務モデルなどを依頼すると、Claude は実際に使えるシートを作成します。そのシートは、ご自身、チームのメンバー、そして Claude が一緒に編集できます。
- 【新】2026-12-18 Project tags is now generally available https://claude.com/ja/changelog/project-tags-is-now-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 管理者コントロール・使用量と請求・プロジェクト／部門 IT および管理者・財務／プラン Enterprise
  > Project tags is now generally available for eligible Claude Enterprise organizations, so you can tag projects, chats, and sessions with codes your organization already uses and see most of their spend by tag.
- 【新】2026-12-18 Have Claude find verification codes on Team plans https://claude.com/ja/changelog/claude-finds-verification-codes
  - 分類: 製品 Claude／機能 ブラウザとコンピューターの使用／プラン 個人・Team
  > On Team plans, Claude can now find a two-step verification code during a browser task and fill it once you give your OK.
- 【新】2026-12-18 You can now enter PINs and API keys in a secure form https://claude.com/ja/changelog/secure-form-pins-and-api-keys
  - 分類: 製品 Claude／機能 ブラウザとコンピューターの使用／プラン Enterprise・個人・Team
  > During a browser task, you can now enter PINs and API keys in a secure form instead of the chat.
- 【新】2026-12-18 Auto mode changes on February 16, 2027 https://claude.com/ja/changelog/auto-mode-changes-february-16
  - 分類: 段階 非推奨／製品 Claude Code／部門 エンジニアリング・IT および管理者
  > Update your Claude products and check any gateway you use before February 16, 2027, to keep using auto mode.

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-16（読めた総数 24件）
- 2026-12-16 Rethinking Claude Code best practices https://claude.dev/blog/rethinking-claude-code-best-practices/
  > Our best practices moved from the prompt to your setup. Here’s how to set up long-running sessions that are more secure, stay on task, and end up with code that passes your checks.

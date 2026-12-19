# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-20 04:04 JST（見た範囲: 2026-12-19 02:04 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-19 09:29 check-sheets-reader.yml failure（workflow_dispatch・work/1219-wkp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/50418415534
- 2026-12-19 20:52 regenerate-page.yml failure（workflow_dispatch・work/1219-snr）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/50484028846
- 2026-12-20 04:00 run-daily.yml in_progress（workflow_dispatch・cloudflare） https://github.com/retroeater/mj/actions/runs/50526978246

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1218-BPR-05.md（着手 2026-12-18） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-05.md
- CHAT-1218-BPR-06.md（着手 2026-12-18） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-06.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/19）: 264分（240分以上）
- 12月の累計（12/1〜12/19）: 7,633分（含まれる 3,000分の 254%。75% を超えた）
- 前日の作業ブランチの上位: work/1219-wkp 48分・work/1215-anl 25分・work/1219-srv-icon 22分
- 前日の作業ブランチのページの再生成（手動）の all: work/1215-anl 2回・work/1219-snr 2回・work/1219-srv-icon 2回・work/1219-wkp 1回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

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
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-20） https://github.com/retroeater/mj/issues/679
- 【新】#572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-18） https://github.com/retroeater/mj/issues/568
- 【新】#545 帰り道の新しい回（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/506
- 【新】#481 予定表の変化（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/481
- 【新】#475 /live の未登録の名前（最終更新 2026-12-20） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

- 2026-12-19 00:34 JST @claudeai（投稿） https://x.com/claudeai/status/2133949120301912506
  > EINDER is Boris Acket’s ongoing series about the pull between control and surrender. For this edition, Boris used Claude Code to build a 3D simulation, so he could sketch how the fabric might move before it was ever hung. https://t.co/69VvARK85O
  - リンク: https://x.com/claudeai/status/2133949120301912506/video/1
- 2026-12-19 04:26 JST @claudedevs（投稿） https://x.com/claudedevs/status/2134007389573517371
  > Self-hosted Claude Managed Agents lets you run autonomous agents in your own cloud or on-prem:
  >
  > - Session history stays on your infra
  > - Tools run in your sandboxes
  > - Model calls go to the Claude API or your cloud provider
  >
  > Watch the Agents Forum talks: https://t.co/g7CRq0lmyu
  - リンク: https://www.youtube.com/playlist?list=PLG2nl3g6Nmxw
- 2026-12-19 04:26 JST @claudedevs（返信） https://x.com/claudedevs/status/2134007390915776638
  > The keynote covers how to build agents that own a job end to end, like the one that fixes our broken builds.
  >
  > You can watch the live security deep dive demo showing how to control what your agents can access.
- 2026-12-19 04:26 JST @claudedevs（返信） https://x.com/claudedevs/status/2134007392220352717
  > Self-hosted Managed Agents is in private beta for eligible orgs. Reach out to your Anthropic account team to request access.
  >
  > Docs: https://t.co/V2BdBiVyJ8
  - リンク: https://platform.claude.com/docs/en/managed-agents/self-hosted
- 2026-12-19 05:34 JST @claudedevs（投稿） https://x.com/claudedevs/status/2134024457635373324
  > We’ve been shipping lots of updates to Claude Code Projects over the past few weeks!
  >
  > Here are some of our favorites: https://t.co/0r7PIgcCTa
  - リンク: https://x.com/ClaudeDevs/status/2134024457635373324/video/1
- 2026-12-19 05:34 JST @claudedevs（返信） https://x.com/claudedevs/status/2134024459103388134
  > Auto mode in Projects now blocks less often than in early December, while still checking for risky steps.
  >
  > When a thread needs your permission, you can approve it right in the coordinator.
  >
  > We have more to do here. Please send /feedback when Claude asks and shouldn’t. https://t.co/Dcg4JmajBn
  - リンク: https://x.com/ClaudeDevs/status/2134024459103388134/video/1
- 2026-12-19 05:34 JST @claudedevs（返信） https://x.com/claudedevs/status/2134024460596638018
  > You can now talk to your projects!
  >
  > Start a call and ask for anything you’d type. Claude does the work while you keep talking and tells you what came back. https://t.co/00VOh8PhGE
  - リンク: https://x.com/ClaudeDevs/status/2134024460596638018/video/1
- 2026-12-19 05:34 JST @claudedevs（返信） https://x.com/claudedevs/status/2134024462140101030
  > Projects now have 5x the storage on Max, Ultra, Team, and Enterprise, up from 10 GB to 50 GB each.
  >
  > We’ve also made threads running on your computer more reliable. https://t.co/EHqkeaHzJS
  - リンク: https://x.com/ClaudeDevs/status/2134024462140101030/video/1
- 2026-12-19 05:34 JST @claudedevs（返信） https://x.com/claudedevs/status/2134024463645888513
  > Notifications now tell you which thread they’re from and what it’s asking.
  >
  > You can also get around with keyboard shortcuts and open a project from your iPhone home screen.
  >
  > Please keep sending us your ideas about how Projects can work even better for you! https://t.co/Co4bJsYBpC
  - リンク: https://x.com/ClaudeDevs/status/2134024463645888513/video/1
- 2026-12-19 07:23 JST @claudedevs（投稿） https://x.com/claudedevs/status/2134051927558324657
  > If you’re building a few features in parallel, reviewing it all yourself gets slow. It helps to have Claude review its own changes and fix what it finds before you take a look.
  >
  > Here’s how Amy, an engineer at @DecagonAI, does this with a skill that runs for up to three rounds: https://t.co/6OdUp2zMMO
  - リンク: https://x.com/ClaudeDevs/status/2134051927558324657/video/1

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-18（読めた総数 378件）
- 【新】2026-12-11 音声モードで Claude にタスクを依頼 https://claude.com/ja/changelog/request-work-in-voice-mode
  - 分類: 段階 ベータ版／製品 Claude／機能 音声／プラン 個人・Team
  > 音声モードで、Claude にドキュメント、プレゼンテーション、スプレッドシートの作成や更新を依頼できるようになりました。Claude の作業中も会話を続けられます。
- 2026-12-17 音声モードと音声入力の対応言語を追加 https://claude.com/ja/changelog/more-voice-and-dictation-languages
  - 分類: 段階 ベータ版／製品 Claude／機能 音声／プラン Enterprise・個人・Team
  > 音声モードと音声入力がより多くの言語に対応しました。すべてのプランでベータ版としてご利用いただけます。
- 2026-12-17 Claude for Government で使用量と推定支出額のビューが利用可能になりました https://claude.com/ja/changelog/government-usage-and-spend-views
  - 分類: 段階 ベータ版／製品 Claude
  > Claude for Government の組織オーナーは、使用量と推定支出額を確認できるようになりました。また、同じ数値を Analytics API から取得することもできます。いずれもベータ版です。
- 2026-12-17 Claude が会話を音声で翻訳できるようになりました https://claude.com/ja/changelog/claude-translates-face-to-face-conversations
  - 分類: 段階 ベータ版／製品 Claude／機能 音声／プラン 個人
  > 現在ベータ版で提供中のリアルタイム翻訳を使うと、別の言語を話す相手と 1 台のスマートフォンを共有でき、Claude がお互いの言葉を声に出して翻訳します。
- 2026-12-17 クイックライトで音声入力 https://claude.com/ja/changelog/dictate-with-quick-write
  - 分類: 段階 ベータ版／製品 Claude／機能 音声／使う場所 デスクトップ／プラン 個人
  > 現在ベータ版として順次提供中の Quick write を使うと、macOS、Windows、Linux（X11）の他のアプリでも Claude で音声入力ができ、話した内容がカーソルの位置に入力されます。
- 2026-12-17 対象となる顧客に Enterprise Frontier Safeguards によるゼロデータ保持を提供 https://claude.com/ja/changelog/enterprise-frontier-safeguards-for-platforms-beta
  - 分類: 段階 ベータ版／製品 Claude Platform／機能 セキュリティとコンプライアンス・保護措置／部門 セキュリティ／プラン API
  > Claude を基盤に製品を構築している企業は、現在ベータ版として提供中の Enterprise Frontier Safeguards により、対象となる顧客にゼロデータ保持を提供できるようになりました。
- 2026-12-17 スマートレポート MCP がベータ版で利用可能になりました https://claude.com/ja/changelog/smart-reports-mcp
  - 分類: 段階 ベータ版／製品 Claude／機能 管理者コントロール・セキュリティとコンプライアンス／部門 IT および管理者・セキュリティ／プラン Enterprise
  > スマートレポート MCP を使うと、Claude Enterprise の管理者は、組織で Claude がどのように利用されているかをチャットで Claude に質問できます。
- 2026-12-17 Claude Data の認定クエリとライブ共有の一般提供を開始 https://claude.com/ja/changelog/claude-data-certified-queries-live-sharing-ga
  - 分類: 段階 一般提供中／製品 Claude／機能 Artifacts／部門 データサイエンス／プラン Team・Enterprise
  > Claude Data の認定クエリとライブ共有は、ベータ版を終了しました。
- 2026-12-17 Claude Motion の一般提供を開始しました https://claude.com/ja/changelog/claude-motion-is-now-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 Artifacts／プラン Enterprise・Team
  > Claude Motion が Team プランと Enterprise プランで一般提供になりました。グラフ、テキスト、図形、画像にアニメーションを付け、その後で単語、数値、タイミングをどれでも変更できます。
- 2026-12-17 Claude Whiteboards の一般提供を開始しました https://claude.com/ja/changelog/claude-whiteboards-is-now-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 Artifacts／プラン Enterprise・個人・Team
  > 共有ボード上でチームが Claude とブレインストーミングできる Claude Whiteboards の一般提供を開始しました。
- 2026-12-17 Claude Sheets の一般提供を開始しました https://claude.com/ja/changelog/claude-sheets-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 Artifacts／プラン Enterprise・個人・Team
  > トラッカー、予算表、財務モデルなどを依頼すると、Claude は実際に使えるシートを作成します。そのシートは、ご自身、チームのメンバー、そして Claude が一緒に編集できます。
- 【新】2026-12-18 Skills from MCP servers are now generally available https://claude.com/ja/changelog/skills-from-mcp-servers-are-generally-available
  - 分類: 段階 一般提供中／製品 Claude・Claude Code／機能 プラグイン／部門 エンジニアリング／プラン Enterprise・個人・Team
  > Skills that MCP servers deliver alongside their tools are now generally available, on by default for Pro, Max, and Ultra plans.
- 2026-12-18 プロジェクトタグの一般提供を開始しました https://claude.com/ja/changelog/project-tags-is-now-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 管理者コントロール・使用量と請求・プロジェクト／部門 IT および管理者・財務／プラン Enterprise
  > 対象となる Claude Enterprise の組織で、プロジェクトタグの一般提供が開始されました。これにより、組織ですでに使用しているコードでプロジェクト、チャット、セッションにタグを付け、それらの支出の大部分をタグ別に確認できます。
- 2026-12-18 Team プランで Claude に認証コードを探してもらう https://claude.com/ja/changelog/claude-finds-verification-codes
  - 分類: 製品 Claude／機能 ブラウザとコンピューターの使用／プラン 個人・Team
  > Team プランでは、Claude がブラウザでのタスク中に 2 段階認証コードを見つけ、ユーザーが承認するとそのコードを入力できるようになりました。
- 2026-12-18 PIN や API キーを安全なフォームで入力できるようになりました https://claude.com/ja/changelog/secure-form-pins-and-api-keys
  - 分類: 製品 Claude／機能 ブラウザとコンピューターの使用／プラン Enterprise・個人・Team
  > ブラウザでのタスク中に、PIN や API キーをチャットではなく安全なフォームで入力できるようになりました。
- 2026-12-18 2027年02月16日の自動モードの変更 https://claude.com/ja/changelog/auto-mode-changes-february-16
  - 分類: 段階 非推奨／製品 Claude Code／部門 エンジニアリング・IT および管理者
  > 自動モードを引き続き使用するには、2027年02月16日より前に Claude 製品を更新し、ご利用中のゲートウェイを確認してください。
- 【新】2026-12-18 Claude のブラウザタスク用の保存済みログイン情報 https://claude.com/ja/changelog/saved-logins-for-browser-tasks
  - 分類: 段階 ベータ版／製品 Claude／機能 ブラウザとコンピューターの使用／プラン 個人
  > ログイン情報を一度保存しておくと、次回以降のアクセス時には Claude のクラウドブラウザが代わりにそのサイトへサインインできるようになりました。
- 【新】2026-12-18 Claude Code 用のセルフホスト型 Agent Proxy がベータ版で利用可能になりました https://claude.com/ja/changelog/proxy-for-self-hosted-claude-code
  - 分類: 段階 ベータ版／製品 Claude Code／機能 管理者コントロール／部門 エンジニアリング・IT および管理者／プラン Team・Enterprise
  > Claude Code 向けのセルフホスト型 Agent Proxy がベータ版として公開されました。これにより、セルフホスト型ランナー上のセッションから、サービスの認証情報を渡すことなく社内の API やツールを利用できます。
- 【新】2026-12-18 Claude が MCP connector 経由で返された画像を認識できるようになりました https://claude.com/ja/changelog/mcp-tool-images-on-the-messages-api
  - 分類: 段階 ベータ版／製品 Claude Platform／部門 エンジニアリング／プラン API
  > Messages API のベータ版で、リモート MCP サーバー上のツールが画像を返した場合に、Claude は 1 行のテキストではなく実際の画像を受け取るようになりました。
- 【新】2026-12-18 コネクタでファイルを転送 https://claude.com/ja/changelog/files-now-work-with-connectors
  - 分類: 段階 一般提供中／製品 Claude・Claude Code／機能 プラグイン／プラン 個人・Team・Enterprise
  > 一般提供が開始されました。Claude に依頼して、ファイルを対応する接続済みアプリに送信したり、それらのアプリからファイルを保存したりできます。
- 【新】2026-12-18 「家計」のプライバシーモードが利用可能になりました https://claude.com/ja/changelog/personal-finance-privacy-mode
  - 分類: 段階 ベータ版／製品 Claude／プラン 個人
  > ベータ版の「家計」を、周囲の人に残高を見られることなく開けるようになりました。

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-16（読めた総数 24件）
- なし

# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-21 03:30 JST（見た範囲: 2026-12-20 01:30 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-21 00:35 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」：生成に失敗したページを飛ばしました: mtsuku, mtsuku_episodes（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50644696178
- 2026-12-21 00:57 regenerate-page.yml failure（workflow_dispatch・work/1221-srv）ジョブ「regenerate」：生成に失敗したページを飛ばしました: mtsuku, mtsuku_episodes（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50647074094
- 2026-12-21 01:09 regenerate-page.yml failure（workflow_dispatch・work/1221-eks）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/50648309534
- 2026-12-21 03:00 run-weekly.yml failure（workflow_dispatch・cloudflare）ジョブ「youtube / regenerate / regenerate」：生成に失敗したページを飛ばしました: mtsuku, mtsuku_episodes（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50660191347

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-12-21 03:00 run-weekly.yml failure（workflow_dispatch・cloudflare）所要 12分01秒（直近20回の中央値 10分14秒） https://github.com/retroeater/mj/actions/runs/50660191347

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

- 2026-12-20 14:00 fetch-hit-counts.yml success（workflow_dispatch・cloudflare）それ以前の cloudflare の実行 0 件に success なし https://github.com/retroeater/mj/actions/runs/50583643043

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1218-BPR-05.md（着手 2026-12-18） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-05.md
- CHAT-1218-BPR-06.md（着手 2026-12-18） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-06.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/20）: 98分
- 12月の累計（12/1〜12/20）: 7,731分（含まれる 3,000分の 257%。75% を超えた）
- 前日の作業ブランチの上位: work/1220-wkp 25分・work/1219-qiz-pre 7分・work/1220-anl 6分
- 前日の作業ブランチのページの再生成（手動）の all: work/1220-wkp 1回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- 【新】#691 /live の掲載の保留（最終更新 2026-12-20） https://github.com/retroeater/mj/issues/691
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-20） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-18） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-17） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/481
- 【新】#475 /live の未登録の名前（最終更新 2026-12-20） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- 【新】#357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

なし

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

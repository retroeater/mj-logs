# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-22 02:35 JST（見た範囲: 2026-12-21 00:35 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-21 00:35 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」：生成に失敗したページを飛ばしました: mtsuku, mtsuku_episodes（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50644696178
- 2026-12-21 00:57 regenerate-page.yml failure（workflow_dispatch・work/1221-srv）ジョブ「regenerate」：生成に失敗したページを飛ばしました: mtsuku, mtsuku_episodes（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50647074094
- 2026-12-21 01:09 regenerate-page.yml failure（workflow_dispatch・work/1221-eks）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/50648309534
- 2026-12-21 03:00 run-weekly.yml failure（workflow_dispatch・cloudflare）ジョブ「youtube / regenerate / regenerate」：生成に失敗したページを飛ばしました: mtsuku, mtsuku_episodes（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50660191347
- 2026-12-21 08:51 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」：生成に失敗したページを飛ばしました: wayhome_episodes, mtsuku, mtsuku_episodes, exam, exam_episodes（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50697149288
- 2026-12-21 08:52 regenerate-page.yml failure（workflow_dispatch・work/1221-srv）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/50697225357
- 2026-12-22 00:08 check-assets.yml failure（workflow_dispatch・work/1219-srv-icon）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/50830274223
- 2026-12-22 02:24 regenerate-page.yml in_progress（workflow_dispatch・cloudflare） https://github.com/retroeater/mj/actions/runs/50857468927

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-09-07 21:10 check-image-links.yml success（workflow_dispatch・cloudflare）所要 151522分17秒（直近20回の中央値 3分12秒） https://github.com/retroeater/mj/actions/runs/34120434179
- 2026-12-21 03:00 run-weekly.yml failure（workflow_dispatch・cloudflare）所要 12分01秒（直近20回の中央値 10分14秒） https://github.com/retroeater/mj/actions/runs/50660191347
- 2026-12-22 01:39 regenerate-page.yml success（workflow_dispatch・cloudflare）所要 10分00秒（直近20回の中央値 3分56秒） https://github.com/retroeater/mj/actions/runs/50848574442

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

- 2026-09-07 21:10 check-image-links.yml success（workflow_dispatch・cloudflare）それ以前の cloudflare の実行 0 件に success なし https://github.com/retroeater/mj/actions/runs/34120434179

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1218-BPR-05.md（着手 2026-12-18） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-05.md
- CHAT-1218-BPR-06.md（着手 2026-12-18） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-06.md
- CHAT-1222-SNR-15.md（着手 2026-12-22） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-15.md
- CHAT-1222-SRV-84.md（着手 2026-12-22） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-84.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/21）: 462分（240分以上）
- 12月の累計（12/1〜12/21）: 8,193分（含まれる 3,000分の 273%。75% を超えた）
- 前日の作業ブランチの上位: work/1221-snr 118分・work/1221-snr-xcols 31分・work/1221-snr-history 26分
- 前日の作業ブランチのページの再生成（手動）の all: work/1219-srv-icon 1回・work/1221-lvp 2回・work/1221-snr 7回・work/1221-snr-history 2回・work/1221-snr-xcols 2回・work/1221-srv 1回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- 【新】#691 /live の掲載の保留（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/691
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-18） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/545
- 【新】#506 予約実行の起動（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/481
- 【新】#475 /live の未登録の名前（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- 【新】#357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

なし

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-19（読めた総数 379件）
- 2026-12-18 MCP サーバーからの Skills が一般提供になりました https://claude.com/ja/changelog/skills-from-mcp-servers-are-generally-available
  - 分類: 段階 一般提供中／製品 Claude・Claude Code／機能 プラグイン／部門 エンジニアリング／プラン Enterprise・個人・Team
  > MCP サーバーがツールと併せて提供する Skills の一般提供を開始しました。Pro、Max、Ultra プランではデフォルトで有効になっています。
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
- 2026-12-18 Claude のブラウザタスク用の保存済みログイン情報 https://claude.com/ja/changelog/saved-logins-for-browser-tasks
  - 分類: 段階 ベータ版／製品 Claude／機能 ブラウザとコンピューターの使用／プラン 個人
  > ログイン情報を一度保存しておくと、次回以降のアクセス時には Claude のクラウドブラウザが代わりにそのサイトへサインインできるようになりました。
- 2026-12-18 Claude Code 用のセルフホスト型 Agent Proxy がベータ版で利用可能になりました https://claude.com/ja/changelog/proxy-for-self-hosted-claude-code
  - 分類: 段階 ベータ版／製品 Claude Code／機能 管理者コントロール／部門 エンジニアリング・IT および管理者／プラン Team・Enterprise
  > Claude Code 向けのセルフホスト型 Agent Proxy がベータ版として公開されました。これにより、セルフホスト型ランナー上のセッションから、サービスの認証情報を渡すことなく社内の API やツールを利用できます。
- 2026-12-18 Claude が MCP connector 経由で返された画像を認識できるようになりました https://claude.com/ja/changelog/mcp-tool-images-on-the-messages-api
  - 分類: 段階 ベータ版／製品 Claude Platform／部門 エンジニアリング／プラン API
  > Messages API のベータ版で、リモート MCP サーバー上のツールが画像を返した場合に、Claude は 1 行のテキストではなく実際の画像を受け取るようになりました。
- 2026-12-18 コネクタでファイルを転送 https://claude.com/ja/changelog/files-now-work-with-connectors
  - 分類: 段階 一般提供中／製品 Claude・Claude Code／機能 プラグイン／プラン 個人・Team・Enterprise
  > 一般提供が開始されました。Claude に依頼して、ファイルを対応する接続済みアプリに送信したり、それらのアプリからファイルを保存したりできます。
- 2026-12-18 「家計」のプライバシーモードが利用可能になりました https://claude.com/ja/changelog/personal-finance-privacy-mode
  - 分類: 段階 ベータ版／製品 Claude／プラン 個人
  > ベータ版の「家計」を、周囲の人に残高を見られることなく開けるようになりました。
- 【新】2026-12-19 今週のその他のリリース：12月14日〜18日 https://claude.com/ja/changelog/also-shipped-december-14-2026
  - 分類: 製品 Claude
  > 開発者は、Claude Code のフルスクリーンモードでキーボードを使ってテキストを選択したりリンクを開いたりできるようになり、VS Code では古いメッセージを再表示できるようになりました。また、管理者は LLM ゲートウェイを通じて Claude Code の企業向けサインインを設定できるようになりました。

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-16（読めた総数 24件）
- なし

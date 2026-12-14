# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-15 07:18 JST（見た範囲: 2026-12-14 05:18 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-14 08:39 regenerate-page.yml failure（workflow_dispatch・work/1213-sug）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/49180062364
- 2026-12-14 10:13 regenerate-page.yml failure（workflow_dispatch・work/1214-prp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/49190230367
- 2026-12-14 10:21 check-assets.yml failure（workflow_dispatch・work/1214-aic-route）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/49191132085
- 2026-12-14 10:56 check-assets.yml failure（workflow_dispatch・work/1214-aic-route）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/49195059942
- 2026-12-15 02:03 check-assets.yml failure（workflow_dispatch・work/1215-fcs-eval）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/49342833861
- 2026-12-15 07:10 research-candidates.yml in_progress（workflow_dispatch・work/1214-rsc-prof） https://github.com/retroeater/mj/actions/runs/49405466590
- 2026-12-15 07:17 regenerate-page.yml in_progress（workflow_dispatch・work/1215-top） https://github.com/retroeater/mj/actions/runs/49406856722

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1215-RSC-68.md（着手 2026-12-15） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-RSC-68.md
- CHAT-1215-SRV-59.md（着手 2026-12-15） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-SRV-59.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/14）: 305分（240分以上）
- 12月の累計（12/1〜12/14）: 6,222分（含まれる 3,000分の 207%。75% を超えた）
- 前日の作業ブランチの上位: work/1214-sug 27分・work/1214-rsc-o 25分・work/1214-rsc-prof 16分
- 前日の作業ブランチのページの再生成（手動）の all: work/1213-sug 1回・work/1213-top 1回・work/1214-itj 1回・work/1214-sug 2回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-15） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/572
- 【新】#568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/545
- 【新】#534 最強戦の選手写真のリンク切れ検知結果（最終更新 2026-12-15） https://github.com/retroeater/mj/issues/534
- #506 予約実行の起動（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-11-03） https://github.com/retroeater/mj/issues/481
- 【新】#475 /live の未登録の名前（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- 【新】#357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-14） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

- 2026-12-15 01:29 JST @claudedevs（投稿） https://x.com/claudedevs/status/2132513194094846332
  > Auto-compact now starts in the background in local Claude Code sessions, so you wait a lot less.
  >
  > Claude writes the summary before your context fills up, so it's usually ready when you need it. This can use slightly more of your plan, and you can turn it off in /config. https://t.co/dSr6Hra8S0
  - リンク: https://x.com/ClaudeDevs/status/2132513194094846332/photo/1
- 2026-12-15 01:29 JST @claudedevs（返信） https://x.com/claudedevs/status/2132513196275884514
  > You can still see the usual wait if one very large turn fills up the context.
  >
  > It's on by default for Pro, Max, Ultra and Team in the terminal and desktop app, but not in cloud sessions yet. On desktop, set precomputeCompactionEnabled to false in settings.json to turn it off.
- 2026-12-15 02:52 JST @claudeai（投稿） https://x.com/claudeai/status/2132534213522149429
  > Make your own Home Screen widgets with Claude.
  >
  > Describe what you want to see, like notes for your next meeting or a pickleball scoreboard, and Claude builds it. Widgets can pull from an app you connect and stay up to date.
  >
  > Now in beta on iOS and Android. https://t.co/4WcUa8cwRC
  - リンク: https://x.com/claudeai/status/2132534213522149429/video/1
- 2026-12-15 02:52 JST @claudeai（返信） https://x.com/claudeai/status/2132534216324006208
  > On Android, you can also scroll through and type into the widgets you make with Claude. For example, scroll through your upcoming meetings, or type in your groceries and have them sorted by aisle. https://t.co/9TGiyy4JWA
  - リンク: https://x.com/claudeai/status/2132534216324006208/video/1
- 2026-12-15 02:52 JST @claudeai（返信） https://x.com/claudeai/status/2132534218920202273
  > Widgets are in beta on Pro, Max, and Ultra plans, for iOS 26.4 or later and Android 12 or later.
  >
  > Update the Claude app and ask for a Home Screen widget to get started: https://t.co/mTkBzw4rqE
  - リンク: https://claude.com/resources/articles/make-widgets

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-14（読めた総数 326件）
- 2026-12-12 今週のその他のリリース：12月7日〜11日 https://claude.com/ja/changelog/also-shipped-december-7-2026
  - 分類: 製品 Claude
  > 開発者は Claude Code で中断したところから作業を再開できるようになりました。また、管理者はサードパーティ（3P）環境の Claude Code と Claude Desktop 向けの新しい管理機能を利用できます。
- 2026-12-13 VS Code のターミナルについて質問 https://claude.com/ja/changelog/vs-code-reads-terminal-and-tabs
  - 分類: 製品 Claude Code／使う場所 IDE／部門 エンジニアリング
  > VS Code で、ターミナルの出力をプロンプトにコピーしなくても、ビルドが失敗した理由を Claude に質問できるようになりました。
- 2026-12-14 Model router now available in beta https://claude.com/ja/changelog/auto-model-router-beta
  - 分類: 段階 ベータ版／製品 Claude／機能 管理者コントロール・使用量と請求／部門 IT および管理者
  > Admins at eligible Claude Enterprise organizations can now turn on Auto, a model router in beta that picks the model and effort level for each new chat in the unified Claude experience.
- 2026-12-14 Ask Claude for a Home Screen widget https://claude.com/ja/changelog/home-screen-widgets-from-claude
  - 分類: 段階 ベータ版／製品 Claude／使う場所 モバイル／プラン Individual
  > In the Claude app for iPhone, iPad, and Android, you can now ask Claude for a personal Home Screen widget, in beta on Pro, Max, and Ultra plans.

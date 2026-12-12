# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-13 01:49 JST（見た範囲: 2026-12-11 23:49 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-12 07:52 regenerate-page.yml failure（workflow_dispatch・work/1211-prp-6）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/48892915742
- 2026-12-12 21:35 regenerate-page.yml failure（workflow_dispatch・work/1212-tsf）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/48974890691
- 2026-12-12 23:56 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/48988397365
- 2026-12-13 00:12 research-candidates.yml cancelled（workflow_dispatch・work/1213-rsc）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/48989974080
- 2026-12-13 00:50 research-candidates.yml failure（workflow_dispatch・work/1213-rsc）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/48993853198
- 2026-12-13 00:52 research-candidates.yml failure（workflow_dispatch・work/1213-rsc）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/48994000526
- 2026-12-13 01:33 research-candidates.yml failure（workflow_dispatch・work/1213-rsc）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/48998291171
- 2026-12-13 01:42 research-candidates.yml cancelled（workflow_dispatch・work/1213-rsc）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/48999200527
- 2026-12-13 01:43 research-candidates.yml in_progress（workflow_dispatch・work/1213-rsc） https://github.com/retroeater/mj/actions/runs/48999295249
- 2026-12-13 01:49 regenerate-page.yml in_progress（push・cloudflare） https://github.com/retroeater/mj/actions/runs/48999865390
- 2026-12-13 01:49 regenerate-sitemap.yml in_progress（push・cloudflare） https://github.com/retroeater/mj/actions/runs/48999865372

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1209-SRV-03.md（着手 2026-12-09） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-03.md
- CHAT-1213-LVP-125.md（着手 2026-12-13） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-LVP-125.md
- CHAT-1213-RSC-53.md（着手 2026-12-13） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-RSC-53.md
- CHAT-1213-TOP-76.md（着手 2026-12-13） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-76.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/12）: 248分（240分以上）
- 12月の累計（12/1〜12/12）: 5,360分（含まれる 3,000分の 178%。75% を超えた）
- 前日の作業ブランチの上位: work/1212-wkp-cycle 59分・work/1211-srv 12分・work/1212-fcs-pub 12分
- 前日の作業ブランチのページの再生成（手動）の all: work/1211-srv 1回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-11 15:07 JST https://x.com/cyber_forecast/status/2131269701229826498
  > 【事業者向け】2026年12月10日、Microsoft社から「IIS」の深刻な脆弱性（CVE-2026-105519）が公開されました。この脆弱性は実際に悪用されていることが確認されています。対象環境の管理者は影響の有無を確認の上、アップデートの適用など必要な対策をお願いします。
  > https://t.co/N1wdM0wLRb
  - リンク: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-12） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-12） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-09） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-11-03） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-11-26） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-07） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

- 2026-12-12 01:27 JST @claudedevs（投稿） https://x.com/claudedevs/status/2131425756920304017
  > We're rolling out a new way of sharing the data on the Claude status page. It's now based on the share of requests that succeed, rather than the incidents we post. You can see it on https://t.co/qyWQ7n1PUo https://t.co/uhYyJeuC0b
  - リンク: https://status.claude.com/
  - リンク: https://x.com/ClaudeDevs/status/2131425756920304017/photo/1
- 2026-12-12 01:27 JST @claudedevs（返信） https://x.com/claudedevs/status/2131425758921040021
  > The old way of measuring uptime was to look at the start and end times of every incident, which meant it missed smaller failures. It also assumed that in a partial outage, the product was 30% unavailable, often an overestimate. All of that meant the page didn't truly match the user experience.
- 2026-12-12 01:27 JST @claudedevs（返信） https://x.com/claudedevs/status/2131425760670064870
  > We now take buckets of five minutes, and in them we divide the number of successful requests by the total. We then average the buckets. Server errors count as failures, including capacity errors (HTTP 529), whereas we leave out client errors (HTTP 4xx) from the total.
- 2026-12-12 01:27 JST @claudedevs（返信） https://x.com/claudedevs/status/2131425761982861679
  > We've also separated the uptime numbers into the Claude API, https://t.co/bX4ujCRPZK, and Claude Code, which you can see at https://t.co/rWS0FhSjlK. The data behind the page goes back up to 12 months and is public at https://t.co/NBwLy3FoVK
  - リンク: https://claude.ai/login
  - リンク: https://status.claude.com
  - リンク: https://assets.claude.ai/statuspage/availability.json

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-11（読めた総数 318件）
- 2026-12-09 Microsoft 365 コネクタの書き込みツールがデフォルトで有効化 https://claude.com/ja/changelog/microsoft-365-write-tools-turning-on
  - 分類: 段階 一般提供中／製品 Claude／機能 プラグイン・管理者コントロール／部門 IT および管理者／プラン Team・Enterprise
  > 12月9日より、デフォルトでオフになっている Microsoft 365 の書き込みツールが、11月9日より前にコネクタを初めて追加した組織で「常に確認する」設定とともに段階的に有効化されます。
- 2026-12-09 Compliance API でベータ版として Microsoft Purview 秘密度ラベルを表示 https://claude.com/ja/changelog/compliance-api-sensitivity-labels-beta
  - 分類: 段階 ベータ版／製品 Claude／機能 セキュリティとコンプライアンス／部門 セキュリティ・IT および管理者／プラン Enterprise
  > ベータ版として、対象の Claude Enterprise 組織は Compliance API を通じてアップロードされたファイルの Microsoft Purview 秘密度ラベルを取得できるようになりました。
- 2026-12-09 Security Center が一般提供開始 https://claude.com/ja/changelog/security-center-is-generally-available
  - 分類: 段階 一般提供中／製品 Claude／機能 セキュリティとコンプライアンス・管理者コントロール／部門 IT および管理者・セキュリティ／プラン Enterprise
  > Security Center が一般提供開始となり、Claude Enterprise のオーナーおよびオーナーが指定したメンバーが、チャット、Cowork、Claude Code のセキュリティ設定を確認できるようになりました。
- 2026-12-09 API を通じてコネクタリクエストを管理する https://claude.com/ja/changelog/admins-can-now-audit-connectors
  - 分類: 段階 ベータ版／製品 Claude／機能 プラグイン・管理者コントロール・セキュリティとコンプライアンス／部門 IT および管理者・セキュリティ／プラン Enterprise
  > ベータ版として、Enterprise plan の管理者は Admin API を使用してコネクタリクエストの管理と組織のコネクタ一覧の取得が可能になりました。
- 2026-12-09 Explore のベータ版が公開されました https://claude.com/ja/changelog/explore-is-now-in-beta
  - 分類: 段階 ベータ版／製品 Claude／機能 Artifacts／プラン Team・Enterprise
  > 新しい Explore ページで、同僚が共有したアーティファクトを見つけて活用できます。ウェブおよびデスクトップでベータ版として公開されました。
- 2026-12-09 IP Allowlist API のベータ版が利用可能になりました https://claude.com/ja/changelog/ip-allowlist-api-beta
  - 分類: 段階 ベータ版／製品 Claude・Claude Platform／機能 管理者コントロール・セキュリティとコンプライアンス／部門 IT および管理者・セキュリティ／プラン Enterprise・API
  > Claude Enterprise および Claude Console の組織は、Admin API を使用して IP 許可リストをベータ版で管理できるようになりました。
- 2026-12-09 Claude Managed Agents のカスタムツールに対する自動モード https://claude.com/ja/changelog/auto-mode-for-custom-tools
  - 分類: 段階 ベータ版／製品 Claude Platform・Claude Managed Agents／機能 セキュリティとコンプライアンス／部門 エンジニアリング・セキュリティ／プラン API
  > Claude Managed Agents のカスタムツールで、ベータ版として auto を含む任意の権限ポリシーを設定できるようになりました。
- 2026-12-09 非同期ツールにより、ツール実行中も Claude が作業を継続 https://claude.com/ja/changelog/async-tools-keep-claude-working
  - 分類: 段階 一般提供中／製品 Claude Platform・Claude Managed Agents／部門 エンジニアリング／プラン API
  > アプリからツールがまだ実行中であることを Claude に通知し、後から結果を送信できるようになりました。これにより、Claude は待機中も作業を継続できます。
- 2026-12-09 統合 Claude がカスタマー独自の暗号化キーに対応 https://claude.com/ja/changelog/unified-claude-works-with-cmek
  - 分類: 段階 一般提供中／製品 Claude／機能 セキュリティとコンプライアンス／部門 IT および管理者・法務／プラン Enterprise
  > 統合 Claude がカスタマー管理暗号化キー（CMEK）に対応しました。
- 2026-12-10 プロジェクトタグ用 Admin API が利用可能になりました https://claude.com/ja/changelog/project-tags-admin-api-beta
  - 分類: 段階 ベータ版／製品 Claude／機能 管理者コントロール／部門 IT および管理者／プラン Enterprise
  > Claude Enterprise の組織は、ベータ版として自社システムからプロジェクトタグを設定できるようになりました。これにより、使用状況およびコストレポートを既存のコードでグループ化できます。
- 2026-12-10 Claude Duet が研究プレビューを終了 https://claude.com/ja/changelog/claude-duet-out-of-research-preview
  - 分類: 製品 Claude・Claude Duet／プラン Individual・Team
  > Claude Duet は、メールやカレンダーなどの接続済みツールを確認し、指示を待たずにタスクを開始するプロアクティブなエージェントです。研究プレビューを終了しました。Pro、Max、Ultra、Team plan でご利用いただけます。
- 2026-12-10 既存の Claude アカウントで artifact の招待を承認する https://claude.com/ja/changelog/accept-artifact-invites-existing-account
  - 分類: 製品 Claude／機能 Artifacts／プラン Individual
  > Claude で使用していないメールアドレスに送られた招待でも、既存の Claude アカウントで artifact の招待を承認できるようになりました。
- 2026-12-11 Claude status page uptime now measured by successful requests https://claude.com/ja/changelog/status-page-uptime-from-requests
  - 分類: 製品 Claude・Claude Platform・Claude Code
  > Uptime on the Claude status page is now calculated from the share of requests that succeed, reported separately for each Claude API model class, claude.ai, and Claude Code.
- 2026-12-11 Dispatch in Claude Cowork is now retired https://claude.com/ja/changelog/dispatch-is-now-retired
  - 分類: 段階 非推奨／製品 Claude／使う場所 デスクトップ／プラン Individual・Team・Enterprise
  > Dispatch in Claude Cowork is now retired, and you can still save your Dispatch data from the Claude Desktop app for a limited time.

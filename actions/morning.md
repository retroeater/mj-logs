# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-11 13:50 JST（見た範囲: 2026-12-10 11:50 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-10 16:07 regenerate-page.yml failure（workflow_dispatch・work/1210-fcs）ジョブ「houou_import」 https://github.com/retroeater/mj/actions/runs/48492939768
- 2026-12-11 08:49 check-assets.yml failure（push・work/1210-fcs）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48676013628
- 2026-12-11 10:20 check-assets.yml failure（push・work/1210-fcs）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48689322684
- 2026-12-11 10:32 check-assets.yml failure（push・work/1211-srv）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48690928657
- 2026-12-11 10:32 check-assets.yml failure（push・work/1211-srv）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48690975968
- 2026-12-11 10:51 check-assets.yml failure（push・work/1211-wkp-ci）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48693587935
- 2026-12-11 13:48 check-assets.yml in_progress（push・work/1211-srv） https://github.com/retroeater/mj/actions/runs/48716035311
- 2026-12-11 13:49 check-assets.yml in_progress（push・work/1211-prp-3） https://github.com/retroeater/mj/actions/runs/48716086868
- 2026-12-11 13:49 regenerate-page.yml in_progress（workflow_dispatch・work/1211-prp-3） https://github.com/retroeater/mj/actions/runs/48716091182
- 2026-12-11 13:49 check-build-failure.yml queued（check_run・cloudflare） https://github.com/retroeater/mj/actions/runs/48716123292

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1209-SRV-03.md（着手 2026-12-09） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-03.md
- CHAT-1211-FCS-08.md（着手 2026-12-11） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-FCS-08.md
- CHAT-1211-PRP-164.md（着手 2026-12-11） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-PRP-164.md
- CHAT-1211-SRV-30.md（着手 2026-12-11） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-30.md
- CHAT-1211-WKP-51.md（着手 2026-12-11） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-51.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/10）: 171分
- 12月の累計（12/1〜12/10）: 4,639分（含まれる 3,000分の 154%。75% を超えた）

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-10 11:10 JST https://x.com/cyber_forecast/status/2130847577734324299
  > 【更新情報】
  > 米国時間2026年12月9日、GoogleからChromeOS のセキュリティアップデート情報が公開されました（バージョン名:16868.39.0)。
  > 更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/iTp6Wawm2M
  - リンク: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-chromeos_01698210247.html
- 2026-12-10 18:00 JST（引用） https://x.com/cyber_forecast/status/2130950659579236466
  > 【事業者向け】2026年12月9日、Microsoft社から月例セキュリティ更新プログラムが公開されています。「.NET Framework」の重大な脆弱性（CVE-2026-142748）の悪用が新たに確認されています。対象環境の管理者は、影響の有無を確認の上、アップデートの適用など必要な対策をお願いします。 https://t.co/ctcETp8Rr3
  - リンク: https://twitter.com/cyber_forecast/status/2130487762344370637

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-09） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-11） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-09） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-11-03） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-11-26） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-07） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

- 2026-12-10 02:58 JST @claudedevs（投稿） https://x.com/claudedevs/status/2130723893526552608
  > We're expanding agent governance in self-hosted Claude Managed Agents with risk detection.
  >
  > You can already keep credentials in vaults and pause an agent. Now Claude can review sessions daily and flag risky behavior, like an agent misusing a credential or sending data outside your company.
- 2026-12-10 02:58 JST @claudedevs（返信） https://x.com/claudedevs/status/2130723895657512983
  > When risk detection flags a session, it shows you what the agent did, the evidence, and a recommended fix.
  >
  > For high-risk sessions, it can email you and pause agents automatically, if enabled. Pausing interrupts sessions and refuses new work until you resume the agents.
- 2026-12-10 02:58 JST @claudedevs（返信） https://x.com/claudedevs/status/2130723897767272814
  > Risk detection is only available in self-hosted Claude Managed Agents, which is in private beta for eligible orgs. You can request access through your Anthropic account team.
  >
  > Docs: https://t.co/XtX2TmhAFM
  - リンク: https://platform.claude.com/docs/en/managed-agents/self-hosted/risk-detection
- 2026-12-10 03:55 JST @claudeai（投稿） https://x.com/claudeai/status/2130738235211129256
  > Introducing Explore, a new page in Claude for finding artifacts people share and making your own version.
  >
  > Companies on Team and Enterprise plans get their own Explore page, and anyone can browse a public one.
  >
  > In beta on web and desktop. https://t.co/ZNYEEDOqr5
  - リンク: https://x.com/claudeai/status/2130738235211129256/video/1
- 2026-12-10 03:55 JST @claudeai（返信） https://x.com/claudeai/status/2130738238063354047
  > The public page has ideas from Anthropic and other creators, like a card your whole team can sign, or a garden that grows when a teammate gets a shout-out in Slack.
  >
  > Browse without logging in: https://t.co/UoKcfWFLRA
  >
  > The public page isn't available in the EU or UK. https://t.co/7Kn5v4oDRe
  - リンク: https://claude.ai/explore
  - リンク: https://x.com/claudeai/status/2130738238063354047/photo/1
- 2026-12-10 03:55 JST @claudeai（返信） https://x.com/claudeai/status/2130738241930481735
  > To show an artifact on your company's Explore page, make sure "Show on Explore" is on. On Enterprise plans, Explore is off until an owner turns it on.
  >
  > On the Ultra plan, claim a username and make your profile public in supported regions.
  >
  > Read more: https://t.co/snpc3V58Zg
  - リンク: https://claude.com/resources/articles/explore-artifacts
- 2026-12-10 05:38 JST @claudedevs（投稿） https://x.com/claudedevs/status/2130763921577726006
  > We're launching async tools on the Messages API and Claude Managed Agents.
  >
  > Claude can now keep working instead of waiting for tools to finish. Use async tools for work that takes minutes, like test suites, data ingestion jobs, and complex searches. https://t.co/6DV92Zy4gH
  - リンク: https://x.com/ClaudeDevs/status/2130763921577726006/video/1
- 2026-12-10 05:38 JST @claudedevs（返信） https://x.com/claudedevs/status/2130763924232679832
  > On the Messages API, custom tools you define can run async.
  >
  > Add the wait tool, answer a long-running tool call with `status: "running"`, and send the real result for the same call later. You can send a message to steer Claude while the call runs.
  >
  > Docs: https://t.co/Rdh3qzCb3C
  - リンク: https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
- 2026-12-10 05:38 JST @claudedevs（返信） https://x.com/claudedevs/status/2130763926438822031
  > Async tools are in public beta for Claude Managed Agents.
  >
  > Enable `async_tools` when you create a session, and the agent can respond to your messages while built-in, MCP, and custom tools run.
  >
  > Docs: https://t.co/kZ91VpLMvY
  - リンク: https://platform.claude.com/docs/en/managed-agents/async-tools
- 2026-12-10 08:14 JST @claudedevs（投稿） https://x.com/claudedevs/status/2130803209757458886
  > From June to October we merged 7x as many changes across Claude Code and our apps, while our revert rate fell by two thirds.
  >
  > We wrote up how we decide which PRs still need a human review, and how we test that against a year of real incidents and reverts.
  >
  > https://t.co/Pef0sZqXXj
  - リンク: https://claude.dev/blog/our-prs-doubled-every-45-days/
- 2026-12-10 09:17 JST @claudedevs（投稿） https://x.com/claudedevs/status/2130819221160431840
  > Auto mode in Claude Managed Agents reviews built-in and MCP tool calls before they run, so you don't have to approve each one.
  >
  > Today we're launching auto mode support for custom tools. Your app gets the result in `evaluated_permission`, so it knows whether to run the call. https://t.co/EZqgBAhQaM
  - リンク: https://x.com/ClaudeDevs/status/2130819221160431840/photo/1
- 2026-12-10 09:17 JST @claudedevs（返信） https://x.com/claudedevs/status/2130819224440553700
  > Set a custom tool's `permission_policy` to `auto`, and only run calls that come back as `allow` or that you approve.
  >
  > In public beta. Update your SDK first, since older tool runners can run every custom tool call.
  >
  > Docs: https://t.co/giZ6IDlyHs
  - リンク: https://platform.claude.com/docs/en/managed-agents/permission-policies#custom-tools
- 2026-12-11 01:23 JST @claudeai（投稿） https://x.com/claudeai/status/2131062331207569431
  > Claude now has a changelog.
  >
  > See what's new across the Claude apps, Claude Code, and the Claude Platform in one place. Filter by product or launch stage, or subscribe by RSS.
  >
  > https://t.co/mszNoSTRMi https://t.co/Y8OzOIV4nS
  - リンク: https://claude.com/changelog
  - リンク: https://x.com/claudeai/status/2131062331207569431/photo/1
- 2026-12-11 03:17 JST @claudeai（投稿） https://x.com/claudeai/status/2131090969177334183
  > Claude Duet is out of research preview.
  >
  > It's a proactive agent for work that checks connected tools like your email and calendar and picks up tasks without waiting to be asked.
  >
  > Available in more than 150 countries for Pro, Max, Ultra, and Team plans, with no waitlist. https://t.co/1CfLNeXXvl
  - リンク: https://x.com/claudeai/status/2131090969177334183/video/1
- 2026-12-11 03:17 JST @claudeai（返信） https://x.com/claudeai/status/2131090972218196100
  > We worked on making Claude Duet more proactive and thorough. Instead of sending you a list of steps, it completes more of them itself using its own computer, then hands the work back to you for review.
  >
  > You can take over its browser at any time to finish a step yourself. https://t.co/eWvpihVT9f
  - リンク: https://x.com/claudeai/status/2131090972218196100/photo/1
- 2026-12-11 03:17 JST @claudeai（返信） https://x.com/claudeai/status/2131090975585914994
  > Claude Duet now asks about a third less often before starting email, calendar, and document-related work. You can also tell it once which steps it can take without asking.
  >
  > It's still designed to ask for your approval before higher-risk actions like payments and deletions. https://t.co/SCvqsFdNpy
  - リンク: https://x.com/claudeai/status/2131090975585914994/photo/1
- 2026-12-11 03:17 JST @claudeai（返信） https://x.com/claudeai/status/2131090978971033981
  > Many early users enjoy having a separate app that's built for coordinating their work across Claude.
  >
  > You can start a project or Claude Code session from Claude Duet, and choose what it can read and act on.
- 2026-12-11 03:17 JST @claudeai（返信） https://x.com/claudeai/status/2131090980371575010
  > Claude Duet is on iOS, Android, Mac, and web. Enterprise plans can request private beta access through our sales team, and we're working to bring it to the EEA, the UK, and Switzerland next.
  >
  > Get the app: https://t.co/kNwzHHeqCg
  > Read more: https://t.co/Y2v5T3fI9o
  - リンク: https://claude.com/product/claude-duet
  - リンク: https://claude.com/resources/articles/claude-duet-waitlist-lifted
- 2026-12-11 03:23 JST @claudedevs（引用） https://x.com/claudedevs/status/2131092474659541373
  > If you're trying Claude Duet today, it also works with Claude Code!
  >
  > It can start new sessions and message the ones already running, in the cloud or locally through Remote Control. Just tell it to hand a bug report over to Claude Code, or check how your refactor is going. https://t.co/5H2qJqbuit
  - リンク: https://twitter.com/claudeai/status/2131090969177334183

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- 取得できず（取得のジョブのログに結果の行が無い）

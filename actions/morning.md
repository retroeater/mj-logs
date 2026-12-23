# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-23 12:46 JST（見た範囲: 2026-12-22 10:46 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-22 13:32 regenerate-page.yml failure（workflow_dispatch・work/1222-snr-page）ジョブ「regenerate」：生成に失敗したページを飛ばしました: pro_sns（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50972862841
- 2026-12-22 13:41 regenerate-page.yml failure（workflow_dispatch・work/1222-snr-page）ジョブ「regenerate」：生成に失敗したページを飛ばしました: pro_sns（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50974180634
- 2026-12-22 14:22 regenerate-page.yml cancelled（workflow_dispatch・work/1222-snr-page）ジョブ「regenerate」「houou_seat_issue」「wayhome_notice」 https://github.com/retroeater/mj/actions/runs/50980390130
- 2026-12-22 14:26 regenerate-page.yml cancelled（workflow_dispatch・work/1222-snr-page）ジョブ「regenerate」「wayhome_notice」「houou_seat_issue」 https://github.com/retroeater/mj/actions/runs/50980891798
- 2026-12-23 00:38 regenerate-page.yml failure（workflow_dispatch・work/1222-uix）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51098307003
- 2026-12-23 00:55 security-check.yml failure（workflow_dispatch・work/1222-sim）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51102275450
- 2026-12-23 03:11 run-daily.yml failure（workflow_dispatch・work/1223-aut-wait）ジョブ「birthday / sync」 https://github.com/retroeater/mj/actions/runs/51132557896
- 2026-12-23 03:11 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」：生成に失敗したページを飛ばしました: ask_data（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/51132657339
- 2026-12-23 03:14 regenerate-page.yml cancelled（workflow_dispatch・work/1223-wkp-checkout）ジョブ「regenerate」「houou_seat_issue」「wayhome_notice」 https://github.com/retroeater/mj/actions/runs/51133210574
- 2026-12-23 03:21 regenerate-page.yml failure（workflow_dispatch・work/1223-cfu-redir）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51134862214
- 2026-12-23 03:24 check-assets.yml failure（workflow_dispatch・work/1223-uix-pro）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51135400538
- 2026-12-23 03:37 regenerate-page.yml failure（workflow_dispatch・work/1221-eks）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51138355663
- 2026-12-23 03:39 regenerate-page.yml failure（workflow_dispatch・work/1221-eks）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51138738428
- 2026-12-23 03:39 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51138742400
- 2026-12-23 08:36 fetch-redirect-counts.yml failure（workflow_dispatch・work/1223-aiv-utm）ジョブ「fetch」 https://github.com/retroeater/mj/actions/runs/51199290302
- 2026-12-23 08:58 fetch-redirect-counts.yml failure（workflow_dispatch・work/1223-aiv-utm）ジョブ「fetch」 https://github.com/retroeater/mj/actions/runs/51203096628
- 2026-12-23 09:45 research-candidates.yml cancelled（workflow_dispatch・work/1223-slm） https://github.com/retroeater/mj/actions/runs/51211412300
- 2026-12-23 10:25 fetch-gsc.yml failure（workflow_dispatch・work/1223-gsi）ジョブ「fetch」 https://github.com/retroeater/mj/actions/runs/51218263938
- 2026-12-23 10:25 check-assets.yml failure（workflow_dispatch・work/1223-gsi）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51218267997
- 2026-12-23 10:29 check-assets.yml failure（workflow_dispatch・work/1223-aut-result）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51218859457
- 2026-12-23 11:47 dependabot-updates failure（dynamic・cloudflare）ジョブ「Dependabot」 https://github.com/retroeater/mj/actions/runs/51231465826
- 2026-12-23 11:49 check-assets.yml failure（workflow_dispatch・work/1223-uix-totop）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51231727436
- 2026-12-23 12:01 regenerate-page.yml failure（workflow_dispatch・work/1223-aut-sheets）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51233633023
- 2026-12-23 12:12 research-candidates.yml cancelled（workflow_dispatch・work/1223-cap-batch） https://github.com/retroeater/mj/actions/runs/51235314789
- 2026-12-23 12:19 research-candidates.yml cancelled（workflow_dispatch・work/1223-cap-batch） https://github.com/retroeater/mj/actions/runs/51236434615
- 2026-12-23 12:34 regenerate-page.yml failure（workflow_dispatch・work/1223-prp）ジョブ「regenerate」：生成に失敗したページを飛ばしました: pro_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/51238872846
- 2026-12-23 12:41 regenerate-page.yml in_progress（workflow_dispatch・work/1223-prp） https://github.com/retroeater/mj/actions/runs/51240052717
- 2026-12-23 12:42 regenerate-page.yml in_progress（push・cloudflare） https://github.com/retroeater/mj/actions/runs/51240183593

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-12-23 03:11 regenerate-page.yml failure（push・cloudflare）所要 10分24秒（直近20回の中央値 3分22秒） https://github.com/retroeater/mj/actions/runs/51132657339

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

- 2026-12-23 08:26 check-site-down.yml success（workflow_dispatch・cloudflare）それ以前の cloudflare の実行 0 件に success なし https://github.com/retroeater/mj/actions/runs/51197428574
- 2026-12-23 11:49 check-build-failure.yml success（check_run・cloudflare）それ以前の cloudflare の実行 13 件に success なし https://github.com/retroeater/mj/actions/runs/51231769719
- 2026-12-23 11:58 research-candidates.yml success（workflow_dispatch・cloudflare）それ以前の cloudflare の実行 0 件に success なし https://github.com/retroeater/mj/actions/runs/51233083542

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1223-CAP-03.md（着手 2026-12-23 12:42 JST） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-CAP-03.md
- CHAT-1223-PFM-07.md（着手 2026-12-23） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-07.md
- CHAT-1223-PRP-197.md（着手 2026-12-23） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PRP-197.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり〈ubuntu-slim は単価の比で3分の1〉、日付は JST。前日が240分以上、月の累計が含まれる3,000分の50%・75%を超えた、または請求の見込みが目標 $30 を超えるとき。請求の見込みは月の累計＋直近7日の1日平均×残りの日数から、含まれる $18 を引いた額）

- 前日（12/22）: 316分（240分以上）
- 12月の累計（12/1〜12/22）: 8,509分（含まれる 3,000分の 283%。75% を超えた）
- 前日の作業ブランチの上位: work/1222-snr-page 33分・work/1221-snr-fix 25分・work/1222-lvp 23分
- 前日の作業ブランチのページの再生成（手動）の all: work/1221-snr-fix 2回・work/1222-lvp 3回・work/1222-snr 1回・work/1222-snr-check 1回・work/1222-snr-layout 1回・work/1222-snr-page 4回・work/1222-snr-postdate 1回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-22 11:42 JST https://x.com/cyber_forecast/status/2135204346010943846
  > 【更新情報】
  > 米国時間2026年12月21日、Microsoft Edgeの更新プログラムが公開されました。
  > 本件更新（159.0.4402.70）にはセキュリティ修正が含まれています。更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/rnSFlgax8X
  - リンク: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security
- 2026-12-22 11:42 JST https://x.com/cyber_forecast/status/2135204375886991459
  > 【更新情報】
  > 米国時間2026年12月21日、AppleからiOSおよびiPadOSのセキュリティアップデートが公開されました（iOS 27.3.1 and iPadOS 27.3.1）。
  > 忘れずにアップデートしてください。https://t.co/Uyo2F7IyHA
  - リンク: https://support.apple.com/en-us/150281
- 2026-12-22 11:43 JST https://x.com/cyber_forecast/status/2135204545638858865
  > 【更新情報】
  > 米国時間2026年12月21日、AppleからiOSおよびiPadOSのセキュリティアップデートが公開されました（iPadOS 26.7.5）。
  > 忘れずにアップデートしてください。https://t.co/XFISOJzhiW
  - リンク: https://support.apple.com/en-us/150282
- 2026-12-22 11:43 JST https://x.com/cyber_forecast/status/2135204577129689524
  > 【更新情報】
  > 米国時間2026年12月21日、AppleからiOSおよびiPadOSのセキュリティアップデートが公開されました（iOS 18.7.13 and iPadOS 18.7.13）。
  > 忘れずにアップデートしてください。https://t.co/5pw5qcjgcA
  - リンク: https://support.apple.com/en-us/150283
- 2026-12-22 11:43 JST https://x.com/cyber_forecast/status/2135204604157854046
  > 【更新情報】
  > 米国時間2026年12月21日、AppleからiOSおよびiPadOSのセキュリティアップデートが公開されました（iPadOS 17.7.12）。
  > 忘れずにアップデートしてください。https://t.co/TcEUEd1yNx
  - リンク: https://support.apple.com/en-us/150284
- 2026-12-22 11:43 JST https://x.com/cyber_forecast/status/2135204630573596857
  > 【更新情報】
  > 米国時間2026年12月21日、AppleからmacOSのセキュリティアップデートが公開されました（macOS Golden Gate27.3.1）。
  > 忘れずにアップデートしてください。https://t.co/B0Fkn8bi8j
  - リンク: https://support.apple.com/en-us/150285
- 2026-12-22 11:43 JST https://x.com/cyber_forecast/status/2135204656695611518
  > 【更新情報】
  > 米国時間2026年12月21日、AppleからmacOSのセキュリティアップデートが公開されました（macOS Tahoe 26.7.5）。
  > 忘れずにアップデートしてください。https://t.co/pz9Eo6qwYX
  - リンク: https://support.apple.com/en-us/150286
- 2026-12-22 11:44 JST https://x.com/cyber_forecast/status/2135204685481128078
  > 【更新情報】
  > 米国時間2026年12月21日、AppleからmacOSのセキュリティアップデートが公開されました（macOS Sequoia 15.8.5）。
  > 忘れずにアップデートしてください。https://t.co/doHbi2tAZU
  - リンク: https://support.apple.com/en-us/150287
- 2026-12-22 11:44 JST https://x.com/cyber_forecast/status/2135204717718597957
  > 【更新情報】
  > 米国時間2026年12月21日、AppleからmacOSのセキュリティアップデートが公開されました（macOS Sonoma 14.8.10）。
  > 忘れずにアップデートしてください。https://t.co/E7yXY2V54K
  - リンク: https://support.apple.com/en-us/150288
- 2026-12-22 11:44 JST https://x.com/cyber_forecast/status/2135204758474633422
  > 【更新情報】
  > 米国時間2026年12月21日、Apple Safariの更新プログラムが公開されました。
  > 本件更新（Safari27.3.1）には、セキュリティ修正が含まれています。忘れずにアップデートしてください。
  > https://t.co/lSWqFa8a0w
  - リンク: https://support.apple.com/en-us/150293

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- 【新】#691 /live の掲載の保留（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/691
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-22） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/506
- 【新】#481 予定表の変化（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/481
- 【新】#475 /live の未登録の名前（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/475
- 【新】#426 道場部ゲストの取り込み（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/357
- ラベル（分野）の無い issue: 7件 #778・#776・#693 ほか4件

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

- 2026-12-22 04:36 JST @claudeai（投稿） https://x.com/claudeai/status/2135097185549070631
  > Introducing Claude Opus 5.6 and Claude Sonnet 5.6, two much more intelligent models for coding, analysis, and design, with strong safeguards in high-risk areas. https://t.co/tNNnjtIR6m
  - リンク: https://x.com/claudeai/status/2135097185549070631/video/1
- 2026-12-22 04:36 JST @claudeai（返信） https://x.com/claudeai/status/2135097186740224220
  > Opus 5.6 is a substantial improvement on Opus 5.5, particularly in vision and spatial awareness.
  >
  > Sonnet 5.6 also shows greatly improved intelligence compared to Sonnet 5.5, and is more dependable for high-volume work. https://t.co/OcOKawSIRs
  - リンク: https://x.com/claudeai/status/2135097186740224220/photo/1
- 2026-12-22 04:36 JST @claudeai（返信） https://x.com/claudeai/status/2135097188522901882
  > At default effort, Opus 5.6 outperforms Opus 5.5 at a similar or lower cost per task.
  >
  > Sonnet 5.6 provides substantially better results than Sonnet 5.5. For cost-sensitive use cases, setting effort to Low reduces costs while still producing stronger results than Sonnet 5.5. https://t.co/fdMQLUbpBi
  - リンク: https://x.com/claudeai/status/2135097188522901882/photo/1
  - リンク: https://x.com/claudeai/status/2135097188522901882/photo/2
  - リンク: https://x.com/claudeai/status/2135097188522901882/photo/3
- 2026-12-22 04:36 JST @claudeai（返信） https://x.com/claudeai/status/2135097190540304471
  > At present the models’ safeguards are conservative, and we know they might prevent some users from doing valuable work.
  >
  > We’d rather start too strict, and narrow the safeguards as we reduce false positives over time, than risk harm. https://t.co/5IHAE17agv
  - リンク: https://x.com/claudeai/status/2135097190540304471/photo/1
- 2026-12-22 04:36 JST @claudeai（返信） https://x.com/claudeai/status/2135097194029949001
  > Opus 5.6 is much better than Opus 5.5 at building simulations and visualizations.
  >
  > Here, it used code to build one continuous zoom from a redwood forest down to the atoms, with a scale bar showing the zoom level. https://t.co/YEJS7F7eEh
  - リンク: https://x.com/claudeai/status/2135097194029949001/video/1
- 2026-12-22 04:36 JST @claudeai（返信） https://x.com/claudeai/status/2135097195284324682
  > Opus 5.6’s improvements in vision and spatial awareness also apply to computer use.
  >
  > We asked Opus 5.6 and Opus 5.5 to solve the same jigsaw puzzle with the same time limit. Opus 5.6 finished in all five runs in 13 to 17 minutes. Opus 5.5 did not finish any. https://t.co/rYZAea8o38
  - リンク: https://x.com/claudeai/status/2135097195284324682/video/1
- 2026-12-22 04:36 JST @claudeai（返信） https://x.com/claudeai/status/2135097197054034363
  > Early testers have found Sonnet 5.6’s responses clearer and easier to read than those of Sonnet 5.5.
  >
  > It also spots design bugs and corrects the underlying code. Of the subsample of mismatches in this video, it fixed 10 of 11, some as small as two pixels. https://t.co/lTXciC8MEb
  - リンク: https://x.com/claudeai/status/2135097197054034363/video/1
- 2026-12-22 04:36 JST @claudeai（返信） https://x.com/claudeai/status/2135097198140395998
  > In our automated behavioral audit, Opus 5.6 and Sonnet 5.6 matched or improved upon our recent models on most measures of misaligned behavior.
  >
  > Our full range of pre-release safety and alignment tests is reported in the system card.
- 2026-12-22 04:36 JST @claudeai（返信） https://x.com/claudeai/status/2135097199315087613
  > We’ve also updated Claude’s constitution, the document that describes our vision for the models’ behavior.
  >
  > The updates don’t imply significant changes to Claude’s everyday behavior.
- 2026-12-22 04:36 JST @claudeai（返信） https://x.com/claudeai/status/2135097200468177302
  > Claude Opus 5.6 and Claude Sonnet 5.6 are available today, at the same price per token as Opus 5.5 and Sonnet 5.5.
  >
  > Sonnet 5.6 is the new default model on the Free plan, bringing near-frontier intelligence to all Claude accounts.
  >
  > Read more: https://t.co/JJhC8oLpl6
  - リンク: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- 2026-12-22 04:45 JST @claudedevs（投稿） https://x.com/claudedevs/status/2135099285721289000
  > Happy holidays! We’re giving you up to 2x usage until Jan 3, 4pm PT ❄️
  >
  > You get it automatically if you’re on an eligible Pro, Max, Ultra or Team plan and your account was created before Dec 21, 10am PT. Have fun with Opus 5.6!
  >
  > Terms apply https://t.co/xUvbHC5Y9I https://t.co/4kcW8Cnlfs
  - リンク: https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion
  - リンク: https://x.com/ClaudeDevs/status/2135099285721289000/video/1
- 2026-12-22 04:52 JST @claudeai（引用・返信） https://x.com/claudeai/status/2135101202266481127
  > One last thing: for the holidays, we’re increasing usage limits up to 2x on eligible paid plans until Jan 3, 4pm PT. Details and terms below.
  >
  > https://t.co/00Q7xyVupB
  - リンク: https://x.com/ClaudeDevs/status/2135099285721289000?a=6Za1y3EQqGqleUfpr3w&s=20
- 2026-12-22 05:13 JST @claudedevs（引用） https://x.com/claudedevs/status/2135106428486791660
  > Claude 3D Builds is now in beta on Pro, Max, and Ultra. It works great with Opus 5.6 and Sonnet 5.6, thanks to their improved spatial skills. https://t.co/J8V1Im4lg2
  - リンク: https://twitter.com/i/status/2135098026037571710
- 2026-12-22 05:53 JST @claudedevs（投稿） https://x.com/claudedevs/status/2135116570699657491
  > You can hand Opus 5.6 bigger jobs once you give it the full problem and a way to check its own work.
  >
  > We wrote a guide that runs the same prompts on Opus 5.5 and 5.6 side by side, with what we learned about getting the most out of it.
  >
  > https://t.co/9F1I1HM9NF
  - リンク: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
- 2026-12-22 05:53 JST @claudedevs（返信） https://x.com/claudedevs/status/2135116572239057194
  > We also updated "/doctor prompt-audit" in the latest version of Claude Code! Run it on Opus 5.6 or Sonnet 5.6 to find instructions in your CLAUDE.md and skills that the new models don't need anymore.
  >
  > If you're building on the API, you can run:
  >
  > • /claude-api migrate to update your code for the new models
  > • /claude-api prompt-audit to find outdated instructions in your prompts
  > • /claude-api harness-audit to find workarounds your agent doesn't need anymore
- 2026-12-22 06:59 JST @claudedevs（投稿） https://x.com/claudedevs/status/2135133028045173113
  > If you're building on the API with Opus 5.6 or Sonnet 5.6, thinking summaries now arrive when each thinking block finishes instead of streaming. Response text still streams.
  >
  > You can show titles or token counts (beta) so users see that Claude is working.
  >
  > https://t.co/d1EfFQWNF4
  - リンク: https://platform.claude.com/docs/en/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream
- 2026-12-22 07:47 JST @claudeai（投稿） https://x.com/claudeai/status/2135145195868155910
  > Some early experiments with Claude Opus 5.6 and Claude Sonnet 5.6: 
  >
  > 26 letters teach themselves to cross a room in a physics simulation, then they race. Built by @TylerNishida with Opus 5.6. https://t.co/3kDjhn3xAv
  - リンク: https://x.com/claudeai/status/2135145195868155910/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145197570859121
  > Claude Opus 5.6 takes on Opus 5.5 at dots and boxes, using a robot arm on a whiteboard at @Adom_Industries' electronics-prototyping lab. Opus 5.6 won 24 of 30 games. https://t.co/ZHlc6mBaqz
  - リンク: https://x.com/claudeai/status/2135145197570859121/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145199773073510
  > Claude Opus 5.5 and Claude Opus 5.6 got the same prompt for a dinosaur in a forest, made in 3D software. https://t.co/P92SepzcSJ
  - リンク: https://x.com/claudeai/status/2135145199773073510/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145201278599414
  > Opus 5.6 and Opus 5.5 each build the Golden Gate Bridge from dawn to night in 3D software with computer use, working only with a mouse and keyboard. https://t.co/0Aepzw1nYq
  - リンク: https://x.com/claudeai/status/2135145201278599414/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145202864337094
  > Opus 5.6 turned a whiteboard sketch of a community garden into an app prototype for planning and sharing the watering. (Claude generated the whiteboard too.) https://t.co/B6BTBeUFL2
  - リンク: https://x.com/claudeai/status/2135145202864337094/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145204839497902
  > Opus 5.6 checks whether a real circuit board works at @Adom_Industries' electronics-prototyping lab. It takes readings at 21 spots, double-checks one that looks off, then tunes the board's motor to three set speeds. https://t.co/zJFjdACCWQ
  - リンク: https://x.com/claudeai/status/2135145204839497902/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145206483726410
  > Get deep inside an animal cell with this 3D course, built by @kevin_t_ngo with Sonnet 5.6. https://t.co/bh3EZfQuCM
  - リンク: https://x.com/claudeai/status/2135145206483726410/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145207641317587
  > A fictional neighborhood bakery gets five different website designs (with a menu and pre-orders) by Opus 5.6. https://t.co/erAXDxcwJS
  - リンク: https://x.com/claudeai/status/2135145207641317587/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145209017118991
  > A circuit board that doubles as a motor. Opus 5.6 designed it in simulation against our checks and feedback, then reworked it when the casing changed. https://t.co/Mgl0Xcr8GD
  - リンク: https://x.com/claudeai/status/2135145209017118991/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145210166251836
  > A mechanical watch, built in 3D with Opus 5.6 to show how its parts work together. https://t.co/AA75q7dSh8
  - リンク: https://x.com/claudeai/status/2135145210166251836/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145212263690320
  > Claude Sonnet 5.6 and Sonnet 5.5 work through handwritten red-pen edits on the same 60 mock slides. Sonnet 5.6 got all 1,048 right, and Sonnet 5.5 missed 44. Five selected runs shown. https://t.co/1lw0tz9usX
  - リンク: https://x.com/claudeai/status/2135145212263690320/video/1
- 2026-12-22 07:47 JST @claudeai（返信） https://x.com/claudeai/status/2135145214217965960
  > Claude Opus 5.6 and Claude Sonnet 5.6 are available today. What will you make?
- 2026-12-23 01:10 JST @claudeai（投稿） https://x.com/claudeai/status/2135407515081064800
  > You can now save logins for the sites you use with Claude.
  >
  > When a task needs one, Claude can sign in and keep going. By default, you approve each sign-in.
  >
  > Rolling out in beta on Pro, Max, and Ultra plans in the US. Works on Mac and iOS, in Claude and Claude Duet. https://t.co/IsNd93kNpi
  - リンク: https://x.com/claudeai/status/2135407515081064800/video/1
- 2026-12-23 01:10 JST @claudeai（返信） https://x.com/claudeai/status/2135407517861822973
  > By default, you approve each sign-in with your passkey. Your password goes to the site’s sign-in page, not into your chat, and you can remove a login anytime in Settings.
  >
  > Learn more: https://t.co/3SepzAdqIO
  - リンク: https://support.claude.com/en/articles/19073289-save-logins-so-claude-can-sign-in-for-you
- 2026-12-23 03:08 JST @claudedevs（投稿） https://x.com/claudedevs/status/2135437432845750523
  > Two months ago we launched OSS Scanner—free security scans and suggested patches for critical open source projects. 
  >
  > Maintainers of nearly 600 projects have since patched over 21,000 issues, including more than 4,000 we rated high or critical.
  >
  > Here’s what we’ve learned: https://t.co/A2nQDHHYac
  - リンク: http://anthropic.com/research/oss-scanner-dec-2026
- 2026-12-23 03:08 JST @claudedevs（返信） https://x.com/claudedevs/status/2135437434242613342
  > Based on maintainers' feedback, we’ve also made some improvements to OSS Scanner. Maintainers can now get findings as private GitHub Security Advisories, set a minimum severity for reports, and customize how their reports and patches are written.
- 2026-12-23 03:08 JST @claudedevs（返信） https://x.com/claudedevs/status/2135437435559678000
  > Thank you to all the maintainers who have engaged, reviewed, and patched vulnerabilities over the last two months. 
  >
  > If you maintain a critical open source project, you can sign up for free here: https://t.co/aonfpNG3WO
  - リンク: https://red.anthropic.com/oss-scanner/

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-22（読めた総数 392件）
- 【新】2026-12-14 /eval-builder でコードレビューを調整 https://claude.com/ja/changelog/eval-builder-for-code-review-beta
  - 分類: 段階 ベータ版／製品 Claude Code／部門 エンジニアリング／プラン 個人・Team・Enterprise
  > Claude Code でベータ版として利用可能になった /eval-builder は、過去のバグのうち /code-review で検出できていたものを示します。これをもとに /code-review のルールを調整できます。
- 【新】2026-12-16 Console API keys can now only view and test telemetry destinations https://claude.com/ja/changelog/api-keys-view-telemetry-destinations
  - 分類: 製品 Claude Platform／部門 IT および管理者／プラン API
  > To add, change, or delete a telemetry destination, you now use the Console, an admin sign-in to the ant CLI, or a service account's admin token instead of a Console API key.
- 【新】2026-12-21 The experimental advisor in Claude Code turns off in January https://claude.com/ja/changelog/claude-code-advisor-turns-off-by-default
  - 分類: 段階 非推奨／製品 Claude Code／プラン 個人・Team・Enterprise・API
  > Starting January 5, 2027, the experimental advisor feature turns off when you use Claude Code through Anthropic's own API and apps, and for now you can turn it back on with an environment variable.
- 2026-12-21 Admin API が Claude Academy の受講登録情報を返すようになりました https://claude.com/ja/changelog/academy-enrollments-in-the-admin-api
  - 分類: 段階 一般提供中／製品 Claude／機能 管理者コントロール／部門 IT および管理者／プラン Enterprise
  > Admin API を通じて、対象となる Claude Enterprise 組織は、組織にカウントされるコースについて、現在のメンバーの Claude Academy の受講登録、ステータス、修了日を読み取れるようになりました。
- 【新】2026-12-21 Claude Opus 5.6 と Claude Sonnet 5.6 https://claude.com/ja/changelog/claude-opus-5-6-and-sonnet-5-6
  - 分類: 段階 一般提供中／製品 Claude・Claude Platform・Claude Code／モデル Claude Opus・Claude Sonnet／プラン 個人・Team・Enterprise・API
  > 日常的なコーディングや専門的な業務に向けた、より賢いモデルである Claude Opus 5.6 と Claude Sonnet 5.6 が利用可能になりました。
- 【新】2026-12-21 Claude 3D Builds を発表、ベータ版で提供開始 https://claude.com/ja/changelog/design-3d-parts-in-claude
  - 分類: 段階 ベータ版／製品 Claude／プラン 個人
  > 作りたいものを説明すると、Claude が 3D モデルを設計します。そのモデルを調整・テストして、実際に製作できます。
- 【新】2026-12-21 Claude Opus 5.6 と Claude Sonnet 5.6 で思考の要約がストリーミングされなくなりました https://claude.com/ja/changelog/thinking-summaries-no-longer-stream
  - 分類: 製品 Claude Platform／モデル Claude Opus・Claude Sonnet／部門 エンジニアリング／プラン API
  > Claude Opus 5.6 と Claude Sonnet 5.6 では、Claude の思考の要約がそれぞれ一度にまとめて届くようになりました。
- 【新】2026-12-21 Claude Opus 5.6 と Claude Sonnet 5.6 における構造化出力の変更 https://claude.com/ja/changelog/structured-outputs-v2
  - 分類: 製品 Claude Platform／モデル Claude Opus・Claude Sonnet／部門 エンジニアリング／プラン API
  > Claude Opus 5.6 および Claude Sonnet 5.6 では、構造化出力によるスキーマとの一致が保証されなくなったため、モデルを切り替える前にアプリを更新してください。
- 【新】2026-12-21 Claude Sonnet 5.6 では思考が常にオンになります https://claude.com/ja/changelog/claude-sonnet-5-6-thinking-always-on
  - 分類: 製品 Claude Platform／モデル Claude Sonnet／部門 エンジニアリング／プラン API
  > Claude Sonnet 5.6 では思考が常にオンになっているため、切り替える前に、事前の思考をスキップするリクエストをすべて更新してください。
- 【新】2026-12-21 Claude Opus 5.6 ではデフォルトでデータ保持が必須に https://claude.com/ja/changelog/claude-opus-5-6-data-retention
  - 分類: 製品 Claude Platform／モデル Claude Opus／部門 エンジニアリング／プラン API
  > ゼロデータ保持（ZDR）をご利用の場合は、切り替える前に、ZDR を引き続き利用できる対象かどうかをご確認ください。
- 【新】2026-12-21 Claude Opus 5.6 と Claude Sonnet 5.6 で時間の見積もりが向上 https://claude.com/ja/changelog/better-time-estimates
  - 分類: 製品 Claude Platform／モデル Claude Opus・Claude Sonnet／部門 エンジニアリング／プラン API
  > Claude Opus 5.6 と Claude Sonnet 5.6 は、自身の作業にかかる時間をより現実的に見積もるようになりました。
- 【新】2026-12-21 Claude Duet でモデルとエフォートレベルを選択できるようになりました https://claude.com/ja/changelog/choose-claude-duet-model-on-more-plans
  - 分類: 製品 Claude・Claude Duet／プラン 個人・Team
  > Pro、Max、Ultra プラン、および組織で許可されている場合は Team プランで、Claude Duet のモデルとエフォートレベルを選択できます。
- 【新】2026-12-22 プロジェクト同士でメッセージをやり取りできるようになりました https://claude.com/ja/changelog/projects-can-message-each-other
  - 分類: 段階 ベータ版／製品 Claude・Claude Code／機能 プロジェクト／プラン 個人
  > あるプロジェクトから他のプロジェクトにメッセージを送信できるようになりました。Pro、Max、Ultra プランでベータ版として提供しています。

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-21（読めた総数 25件）
- 【新】2026-12-21 Getting the most out of Opus 5.6 https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
  > How to hand Opus 5.6 bigger jobs, work from drawings and screenshots, and keep long runs in check.

## 13. 続きの無い判断待ち（状態が「判断待ち」で続きの指示の無い作業ログ。全系列。系列ごとに新しい順。「判断」は「判断が必要なこと」の1行目。題・判断は80字まで）

- CHAT-1223-XPI-02（着手 2026-12-23） ryoei.pro・@retroeater・「平野良栄」に触れた X の投稿を毎朝取る（件数を測って作り、マージの前で止まる）／判断: work/1223-xpi-ego を cloudflare にマージし、翌朝から毎朝取ってよいか（推奨: マージする。月の費用の見込みは約 $0.5。毎日上… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-XPI-02.md
- CHAT-1223-UIX-11（着手 2026-12-23） 「先頭へ戻る」のボタンを連盟プロからサイト全体に広げ、プレビューで止まる／判断: cloudflare へマージしてよいか（推奨: マージする。止まる条件に当たるものは無い）。見るとよいページ: `/pro/`: 1画面分送ると右下にボタン… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-UIX-11.md
- CHAT-1223-TDS-01（着手 2026-12-23） 個人成績の説明文を選手ごとに変え、`view=` 違いを1つの URL にまとめ、鳳凰戦「順位変動」と最強戦トップの title・説明文を変える／判断: マージの可否。公開済みの2ページ（鳳凰戦「順位変動」・最強戦トップ）の末尾の説明文が変わる。よければ、このセッションに「マージ可 CHAT-1223-TDS-… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-TDS-01.md
- CHAT-1223-SEO-49（着手 2026-12-23） 題（title）の段の規則と、タイトル戦の前後の期へのリンクの決定を記録する（docs のみ）／判断: docs/notes/ogp.md に足した「`<title>` の段の規則」を cloudflare へ入れてよいか（ガイド文の規則の追加で、「止めるもの」… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SEO-49.md
- CHAT-1223-PFM-06（着手 2026-12-23） 連盟プロの一覧と選手のページの間で、選手の写真がつながって動く形を試作する（案16、プレビューで止まる）／判断: 案16 をどうするか。 遅い端末の測定で止まる条件に当たった（CPU 6倍・遅い回線で、押してから最初の表示までの中央値が 1,490ms → 2,332ms… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-06.md
- CHAT-1223-OPS-11（着手 2026-12-23） OPS の申送り（道場部ゲストの注意2点・モデルを替える指示の確かめ1句・古い「Sonnet 5.5」の行・振り返りの記録）／判断: マージしてよいか（おすすめ: してよい）。変更は文書だけで、テストと検査は通っている。docs/notes/ の規則を足す変更は、「条件つき承認」でもマージせ… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-OPS-11.md
- CHAT-1223-MBF-02（着手 2026-12-23） 連盟プロの絞り込みで、「戻る」を押すと開いたシートだけが閉じるようにする（試し）／判断: iPhone の Safari で次の操作を試し、問題が無ければ cloudflare へマージしてよいか（推奨: 試して問題が無ければマージ）。準備: プレ… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-MBF-02.md
- CHAT-1223-GMF-01（着手 2026-12-23） 番組4つ（帰り道・Mつく・プロテスト・女流勉強会）に「見た」の印と「N回見た」を足す／判断: cloudflare へマージしてよいか（公開済みの帰り道・Mつく・プロテストの見た目が変わる。女流勉強会は未公開のまま） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GMF-01.md
- CHAT-1223-GHF-03（着手 2026-12-23） 動きの無い issue の棚卸し・ラベルの付け忘れの直し・Priority 欄の下調べ／判断: 1: 閉じる候補11件を閉じてよいか。推奨は11件すべて。残したいものがあれば番号だけで答えられる（例「#465 は残す」）。閉じる作業は次の指示で行う https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GHF-03.md
- CHAT-1223-EKS-17（着手 2026-12-23） 番組の見出しの丸い写真が Safari で名前の次の行に回るのを、改行を禁じる字（U+2060）で直し、WebKit でも測ってプレビューで止まる（#785、…／判断: work/1221-eks を cloudflare にマージしてよいか。A（推奨）: 実機で下の「実機で見るページ」を見て、丸が名前の右にあればマージする。… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-17.md
- CHAT-1223-AUT-06（着手 2026-12-23） シートから、作り直すページを機械的に引けるようにする（#337）／判断: 全ページの再生成（作業ブランチ、書き込みあり）を動かして続けてよいか。15分待ってもシートを使う実行が空かず、対応表がまだ作れていない。推奨は続ける。所要が … https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AUT-06.md
- CHAT-1223-ALY-02（着手 2026-12-23） アクセシビリティの小さな直し その2（検索の候補の件数の読み上げ・書籍の行のリンク・成績詳細の X のアイコンの押せる範囲）／判断: 案17（成績詳細の X のアイコンの押せる範囲）を入れるか。通常は全300個がスマホ 44×44px 以上・PC 44×24.6px、重なり0になる。届かない… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ALY-02.md
- CHAT-1223-AIV-07（着手 2026-12-23） 選手の個別ページの説明文の最後を、案内の一文から出場数・決勝進出の件数に替える／判断: この説明文をマージしてよいか。変わるのは811人の説明文だけで、数字は全員でページの面と一致した https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AIV-07.md
- CHAT-1223-ABT-03（着手 2026-12-23） /about/ の文面を最小限に縮め、共通ナビの ⓘ を戻してプレビューで止まる（#740・#746、CHAT-1223-ABT-02 の続き）／判断: 「ほかの出典は各ページに載せています。」を直すか。X の写真と note の画像は、使うページに出典の表記が見つからない。勧め: 「楽天・ABEMA・地図など… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ABT-03.md
- CHAT-1221-TOP-116（着手 2026-12-21） 「はじめての方へ」/start/ の公開の準備を続ける（TOP-115 の続き。SRV のアイコンの直しとの重なりを受け入れる。プレビューで止まる）（#771）／判断: マージしてよいか（平野さんがプレビューで5ステップの文言と端末ごとの手順を確かめた後に、別の指示で）。あわせてプレビューで見てほしいもの: 帯の文言「はじめて… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-TOP-116.md
- CHAT-1214-ITJ-04（着手 2026-12-14） AI 検索の「見つからない名前」の問いが遅くなった件（117ms → 957ms）を、名前の索引を一度だけ作る形に直してマージする（#415、答えは変えない）／判断: 2回目のレビューの後に直した bcf3947e98 の差分（テストだけ）をレビューし、マージするか〈続きらしい指示: CHAT-1214-ITJ-05〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-ITJ-04.md
- CHAT-1213-LVP-127（着手 2026-12-13） issue を閉じたら、カレンダー「ryoei.pro」のその番号の予定（閉じた日まで）を自動で【済】にする（#496）／判断: カレンダー「ryoei.pro」の ID の渡し方。変数（vars）のままだと、Actions のジョブのログの段の見出しに、ID が伏せられずに出る（1回の…〈続きらしい指示: CHAT-1213-LVP-130〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-LVP-127.md
- CHAT-1127-LVP-50（着手 2026-11-27） LVP 系列の振り返りの申送り（作業ブランチの push で Python のテストを回す・雛形の規則3つ・振り返りの記録・#362 と #688 の着手中コ…／判断: 「タイトル」シートの世界選手権の決勝日がまだ古い値: 第1回（行1416〜1419）2014-07-29、第2回（行1066〜1069）2017-08-24。… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1127-LVP-50.md
- CHAT-1211-WKP-52（着手 2026-12-11） check-assets を「マージ前の1回」に替えられるかと、毎朝・毎週・毎月の運行の本ごとの内訳・削減の余地を調べる（調査だけ、#564・#298）／判断: 案A: check-assets を「マージ前の1回」（作業ブランチでの手動実行）にし、mj-git-guard で「success の実行が無ければ clo… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-52.md
- CHAT-1209-PRP-157（着手 2026-12-09） 連盟公式 note のアカウントのトップ（RSS は使わない）から新着記事を拾って「記事」シートに足す（表示は空）仕組みを作業ブランチで作り、試しの実行で止ま…／判断: 最初の分（今トップにありシートに無い16件）の扱い。試しの実行では上限（一度に10件）を超えて書かずに止まった。このままマージすると、毎朝「書かずに止めた」が… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-PRP-157.md
- CHAT-1209-PRP-156（着手 2026-12-09） (1) 書き込み用の鍵が「R_その他」の編集者になった経緯を調べる (2) note のアカウントのトップの HTML に記事のリンクが出るかを確かめる（どち…／判断: 書き込み用の鍵の R_その他 への共有を残すか外すか。見立て: 平野さんが手でブックに直接付けた共有（フォルダの共有ではない）か、写しで引き継いだもの。コード… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-PRP-156.md
- CHAT-1209-PRP-151（着手 2026-12-09） 画像が NO IMAGE の楽天の本に「リンクだけ」の形を足し、作業ブランチ work/1209-prp で生成してプレビューで止まる（CHAT-1209-P…／判断: 「リンクだけ」の見た目（仮置き）: 表紙のある本と同じ行の形で、左の表紙の枠は灰色の空の枠（楽天に無い本と同じ）、書名・発売日の行全体が楽天の商品ページへのリ…〈続きらしい指示: CHAT-1209-PRP-153〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-PRP-151.md
- CHAT-1209-PRP-150（着手 2026-12-09） 「CD」シートに足した中田花奈・灘麻太郎の6枚を本番に反映し（楽天の取り直しを含む再生成）、ジャケットが引けるかを確かめる／判断: 当たらなかった3枚（中田花奈 4547366657449・灘麻太郎 4988007182843・4988007167086）は品切れで除かれた（CHAT-12… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-PRP-150.md
- CHAT-1209-PRP-135（着手 2026-12-09） 楽天の取り直しで品切れ・販売終了の書籍・CD も取るように直し、作業ブランチで生成してプレビューで止まる／判断: 原因と効き目: 照会に `outOfStockFlag` を渡していなかった。付けると書籍の found が 71 → 107（照会 108）。CD も受け付…〈続きらしい指示: CHAT-1209-PRP-153〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-PRP-135.md
- CHAT-1208-PRP-127（着手 2026-12-08） pro/ の個別ページに「記事」の面（連盟公式 note など、#703）を作業ブランチで作り、シートの見出しの案とプレビューを出して止まる／判断: (1) シートの見出し `登録名｜題｜媒体名｜URL｜掲載日｜表示`: 案のまま（推奨）か、媒体名を URL から決めて列を減らすか。列を減らす得は入力が1列… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-PRP-127.md
- CHAT-1204-PRP-72（着手 2026-12-04） pro/ の個別ページの年表を見本1の形に直し、プレビューで止める／判断: 年表を今回の公開に乗せるか（プレビューで「経過」の確認用の選手の表の人を見て決める）〈続きらしい指示: CHAT-1204-PRP-73〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-72.md
- CHAT-1203-PRP-50（着手 2026-12-03） PRP-49 の判断待ちへの回答と 2026-12-03 の決定を、公開のブランチの docs/decisions に記録する（docs のみ）／判断: 平野さんに聞いていない仮置き（チャット側の見立てで「仮置きのまま」としたもの。docs/decisions には書いていない）: 予定の .ics の入口の置… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-50.md
- CHAT-1203-PRP-48（着手 2026-12-02） pro/ の公開に乗せる棚卸しの決定を、公開のブランチに自律開発で入れる（不明点は仮置き、プレビューまで）／判断: プレビューで見るところ（すべて pro/ の中）〈続きらしい指示: CHAT-1203-PRP-49〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-48.md
- CHAT-1202-PRP-46（着手 2026-12-02） 公開のブランチで、AI 検索の綴りが重なる別人の答えを直し、選手のカードを「ほか N件」と写真にする（PRP-45 の続き）／判断: 同姓同名の添え書き: 決定の「同じ名前の在籍者がほかにもいる」に対し、実物の相手（「山口哲也（17期）」）は在籍者ではない（5大会のデータの退会者の記録）。文… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1202-PRP-46.md
- CHAT-1130-PRP-22（着手 2026-11-30） CHAT-1130-PRP-21 のレビューへの平野さんの回答を記録し、別の課題5件を起票し、#641 の本文を今の計画に直す（docs と issue だけ）／判断: 伝言はチャット側から渡す: T19（r/ から pro/ の個別ページへの道が無い）を r/ のチャット（RYO）へ、K1 を AIC へ（#654 にもコメ… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-22.md
- CHAT-1103-RYO-05（着手 2026-11-03） r/ の空間に置く場面と写真の候補を、retroeater の X の写真付きの投稿（約15年分）から集めて提案する（調べと提案だけ。r/ は変えない）／判断: 場面の案（`## 経過`「場面の案」）: ニューヨーク駐在（高層階の部屋・公園と水辺の散歩道・街角と地下鉄）／帰国後〜専業前（荷ほどきの部屋・朝の通勤路・大会… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1103-RYO-05.md

## 14. 指示の週の集計（着手日〈JST〉で昨日までの7日ごと。判断待ちは、続きの有無に関わらず状態が「判断待ち」のもの。「マージだけ」は、判断待ちの続きで題に「マージ」がある指示の数で、直しを兼ねるものも含む目安）

- 直近7日（12/16〜12/22）: 指示 275本・判断待ち 108本（39%）・マージだけ 50本
- その前の7日（12/9〜12/15）: 7日そろわない（控えの無い日がある）

## 15. 平野さんの入力待ち（毎朝の運行の後の件数。シートは run-daily.yml のジョブ waiting が数え、/live・ログは常設 issue の本文の件数。「取得できず」は読めなかった項目）

- 候補タブの採否（「状態」が空。「見つからない」を除く）: 933件（A 10・B 28・C 74・D 10・E 183・G 278・H 324・I 2・Q 4・Z 20）
- 「記事」シートの確かめ（「表示」が空）: 0件
- /live の掲載の保留: 5件 https://github.com/retroeater/mj/issues/691
- ログの毎日確かめる投稿: 11件 https://github.com/retroeater/mj/issues/679
- 予定表の「掲載」が空: 1,322件（うち今日以降 454件）
- 最強戦の【3】手動補正で、卓に当たらない行: 取得できず（件数が無い）
- 結果の反映待ち（決勝・決定戦の翌朝から）: 取得できず（件数が無い）

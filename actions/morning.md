# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-24 12:26 JST（見た範囲: 2026-12-23 10:26 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-23 10:25 fetch-gsc.yml failure（workflow_dispatch・work/1223-gsi）ジョブ「fetch」 https://github.com/retroeater/mj/actions/runs/51218263938
- 2026-12-23 11:47 dependabot-updates failure（dynamic・cloudflare）ジョブ「Dependabot」 https://github.com/retroeater/mj/actions/runs/51231465826
- 2026-12-23 12:01 regenerate-page.yml failure（workflow_dispatch・work/1223-aut-sheets）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51233633023
- 2026-12-23 12:12 research-candidates.yml cancelled（workflow_dispatch・work/1223-cap-batch） https://github.com/retroeater/mj/actions/runs/51235314789
- 2026-12-23 12:19 research-candidates.yml cancelled（workflow_dispatch・work/1223-cap-batch） https://github.com/retroeater/mj/actions/runs/51236434615
- 2026-12-23 12:34 regenerate-page.yml failure（workflow_dispatch・work/1223-prp）ジョブ「regenerate」：生成に失敗したページを飛ばしました: pro_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/51238872846
- 2026-12-23 22:10 regenerate-page.yml failure（workflow_dispatch・work/1223-snu）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51340338009
- 2026-12-23 22:31 fetch-redirect-counts.yml failure（workflow_dispatch・work/1223-pfm-vitals）ジョブ「fetch」 https://github.com/retroeater/mj/actions/runs/51344567439
- 2026-12-23 22:40 fetch-redirect-counts.yml cancelled（workflow_dispatch・work/1223-pfm-vitals） https://github.com/retroeater/mj/actions/runs/51346276411
- 2026-12-23 22:43 fetch-redirect-counts.yml cancelled（workflow_dispatch・work/1223-pfm-vitals）ジョブ「fetch」「comment」 https://github.com/retroeater/mj/actions/runs/51346894912
- 2026-12-24 01:16 check-assets.yml failure（workflow_dispatch・work/1224-srv）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51379281336
- 2026-12-24 01:18 check-assets.yml failure（workflow_dispatch・work/1224-srv）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51379822677
- 2026-12-24 01:23 check-assets.yml failure（workflow_dispatch・work/1224-srv）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51380929602
- 2026-12-24 01:25 check-assets.yml failure（workflow_dispatch・work/1224-srv）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51381214275
- 2026-12-24 02:04 check-assets.yml failure（workflow_dispatch・work/1223-aut-daily）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51389552533
- 2026-12-24 02:57 regenerate-page.yml failure（workflow_dispatch・work/1224-prp-top）ジョブ「regenerate」：生成に失敗したページを飛ばしました: pro_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/51400610140
- 2026-12-24 04:00 run-daily.yml failure（workflow_dispatch・cloudflare）ジョブ「xcyber / fetch」「builds / patrol」 https://github.com/retroeater/mj/actions/runs/51413361502
- 2026-12-24 08:58 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51468482956
- 2026-12-24 10:04 check-assets.yml failure（workflow_dispatch・work/1224-srv）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51478982431
- 2026-12-24 10:08 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51479595707
- 2026-12-24 10:13 update-live-channel.yml failure（workflow_dispatch・work/1224-aut-rows）ジョブ「update」 https://github.com/retroeater/mj/actions/runs/51480417512
- 2026-12-24 10:22 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51481840231
- 2026-12-24 10:36 check-assets.yml failure（workflow_dispatch・work/1224-mbf）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51483855052
- 2026-12-24 10:41 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51484642102
- 2026-12-24 10:44 check-site-down.yml failure（workflow_dispatch・cloudflare）ジョブ「本番のページが開けない」 https://github.com/retroeater/mj/actions/runs/51485081646
- 2026-12-24 11:21 regenerate-page.yml failure（workflow_dispatch・work/1224-srv）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51490747479
- 2026-12-24 11:42 regenerate-page.yml failure（workflow_dispatch・work/1224-srv）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51493781291
- 2026-12-24 11:55 check-assets.yml failure（workflow_dispatch・work/1224-mbf-menu）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51495815191
- 2026-12-24 12:25 check-assets.yml in_progress（workflow_dispatch・work/1224-snr） https://github.com/retroeater/mj/actions/runs/51500158842
- 2026-12-24 12:25 check-assets.yml in_progress（workflow_dispatch・work/1224-gdi-iphone） https://github.com/retroeater/mj/actions/runs/51500170008
- 2026-12-24 12:25 research-candidates.yml in_progress（workflow_dispatch・work/1224-cap-profile） https://github.com/retroeater/mj/actions/runs/51500208333

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-12-24 09:56 regenerate-page.yml success（workflow_dispatch・cloudflare）所要 7分37秒（直近20回の中央値 1分31秒） https://github.com/retroeater/mj/actions/runs/51477747761

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

- 2026-12-23 11:58 research-candidates.yml success（workflow_dispatch・cloudflare）それ以前の cloudflare の実行 0 件に success なし https://github.com/retroeater/mj/actions/runs/51233083542

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1224-CAP-05.md（着手 2026-12-24 12:20 JST） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-CAP-05.md
- CHAT-1224-GDI-16.md（着手 2026-12-24） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-GDI-16.md
- CHAT-1224-SNR-26.md（着手 2026-12-24） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-SNR-26.md
- CHAT-1224-SNU-30.md（着手 2026-12-24） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-SNU-30.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり〈ubuntu-slim は単価の比で3分の1〉、日付は JST。前日が240分以上、月の累計が含まれる3,000分の50%・75%を超えた、または請求の見込みが目標 $30 を超えるとき。請求の見込みは月の累計＋直近7日の1日平均×残りの日数から、含まれる $18 を引いた額）

- 前日（12/23）: 1,433分（240分以上）
- 12月の累計（12/1〜12/23）: 9,942分（含まれる 3,000分の 331%。75% を超えた）
- 前日の作業ブランチの上位: work/1223-aut-wait 99分・work/1223-aut-threat 60分・work/1223-wkp-timeout 60分
- 前日の作業ブランチのページの再生成（手動）の all: work/1221-eks 1回・work/1223-aiv 2回・work/1223-aly 1回・work/1223-aut 1回・work/1223-aut-sheets 3回・work/1223-cfu-redir 1回・work/1223-prp 2回・work/1223-prp-asof-off 1回・work/1223-srv-bundle 1回・work/1223-srv-suggest 1回・work/1223-wkp-checkout 2回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- 【新】#713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-24） https://github.com/retroeater/mj/issues/713
- 【新】#691 /live の掲載の保留（最終更新 2026-12-24） https://github.com/retroeater/mj/issues/691
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-24） https://github.com/retroeater/mj/issues/679
- 【新】#572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-22） https://github.com/retroeater/mj/issues/568
- 【新】#545 帰り道の新しい回（最終更新 2026-12-24） https://github.com/retroeater/mj/issues/545
- 【新】#506 予約実行の起動（最終更新 2026-12-24） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/475
- 【新】#426 道場部ゲストの取り込み（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/357
- ラベル（分野）の無い issue: 1件 #824

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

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
- 2026-12-23 05:00 JST @claudedevs（投稿） https://x.com/claudedevs/status/2135465622318596371
  > On the Messages API, Claude can now keep working on problems that are too big for one response.
  >
  > With resumable messages, when a response pauses because it hit its output or time limit, Claude can pick up where it stopped.
- 2026-12-23 05:00 JST @claudedevs（返信） https://x.com/claudedevs/status/2135465623669162198
  > Use it for your hardest problems, like deep research and analysis, where output may not fit in one response.
  >
  > Each resume is a new request, so your prompt and the earlier output are billed as input.
- 2026-12-23 05:00 JST @claudedevs（返信） https://x.com/claudedevs/status/2135465625787195509
  > To get started, turn on resumable messages in your request, then send back the token from each paused response until the turn ends. Our latest SDKs can do this for you.
  >
  > It’s in public beta on the Messages API. Docs: https://t.co/F4vgJDGtA0
  - リンク: https://platform.claude.com/docs/en/build-with-claude/resumption
- 2026-12-23 06:08 JST @claudedevs（投稿） https://x.com/claudedevs/status/2135482569533657371
  > You can now use your camera and microphone in artifacts! 
  >
  > Build apps that follow your movement, respond to your voice, react to music, and more.
  >
  > Each artifact asks for access first. Available on web and desktop for all plans (opt-in for Enterprise).
- 2026-12-23 06:08 JST @claudedevs（返信） https://x.com/claudedevs/status/2135482570972250416
  > .@maxleiter built this snowboarding game with Claude Opus 5.6, using code and 3D software. You don’t need 5.6 to use the camera or mic in your own artifacts. https://t.co/pnEdkg6Cx1
  - リンク: https://x.com/ClaudeDevs/status/2135482570972250416/video/1
- 2026-12-23 07:08 JST @claudeai（投稿） https://x.com/claudeai/status/2135497794446372898
  > Claude 3D Builds is now in beta. Describe an object, try it out in a simulation, then print it or build it yourself. Here’s what people are already making:
  >
  > A winged unicorn toy. Push it along, and the gears make its legs trot and its wings flap. https://t.co/gtSOl9xmiN
  - リンク: https://x.com/claudeai/status/2135497794446372898/video/1
  - リンク: https://x.com/claudeai/status/2135497794446372898/video/2
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497796354556313
  > A design for a pop-up Christmas card, with a tree and a little house inside. https://t.co/g7Sh5Y0c2h
  - リンク: https://x.com/claudeai/status/2135497796354556313/video/1
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497798241992825
  > A shy octopus. When your hand gets close, it hides in its shell. https://t.co/8PKmTn8LVT
  - リンク: https://x.com/claudeai/status/2135497798241992825/video/1
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497799705993541
  > A design for an aquarium where digital fish look like they're floating in midair, by @_re_pete. Based on OpenGhost by Xander Chin. https://t.co/8vk3XyB5mX
  - リンク: https://x.com/claudeai/status/2135497799705993541/video/1
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497801761173695
  > A dragon made with printer paper, scissors and tape. https://t.co/jO4DD6P6Sx
  - リンク: https://x.com/claudeai/status/2135497801761173695/photo/1
  - リンク: https://x.com/claudeai/status/2135497801761173695/photo/2
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497804424622165
  > A design for a mechanical lotus. Twist the ring on the base, and three layers of petals open in a spiral. https://t.co/h1pohcPkaQ
  - リンク: https://x.com/claudeai/status/2135497804424622165/video/1
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497806341165130
  > A set of tiny ornaments by @0xaneri, hung on a virtual tree to see how they look. https://t.co/OBK0QcZoHi
  - リンク: https://x.com/claudeai/status/2135497806341165130/video/1
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497807557697743
  > A design for a cat climbing wall by @TylerNishida, mocked up in his own home. https://t.co/M2mCJB4b6C
  - リンク: https://x.com/claudeai/status/2135497807557697743/video/1
  - リンク: https://x.com/claudeai/status/2135497807557697743/video/2
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497810346922182
  > A design for a chess set hidden inside The Odyssey, by @0xaneri. The knights are Trojan horses, and the pieces have Greek details like fluted columns. https://t.co/PKdN5G5pul
  - リンク: https://x.com/claudeai/status/2135497810346922182/video/1
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497812338995303
  > A design for a wall-mounted LED display case. Pull it apart to see how the pieces fit. https://t.co/dyWX3tTu24
  - リンク: https://x.com/claudeai/status/2135497812338995303/photo/1
  - リンク: https://x.com/claudeai/status/2135497812338995303/photo/2
  - リンク: https://x.com/claudeai/status/2135497812338995303/photo/3
  - リンク: https://x.com/claudeai/status/2135497812338995303/photo/4
- 2026-12-23 07:08 JST @claudeai（返信） https://x.com/claudeai/status/2135497814029594905
  > Claude 3D Builds is in beta on Pro, Max, and Ultra: https://t.co/Wk4ItJgoO3
  >
  > What are you going to build?
  - リンク: https://claude.ai/new/3d-builds
- 2026-12-23 08:00 JST @claudedevs（投稿） https://x.com/claudedevs/status/2135510706996854821
  > it's snowing on Claude FM ❄️
  >
  > grab a blanket and get cozy with Clawd
  >
  > https://t.co/XIy3hskN9i https://t.co/JWUumXthdW
  - リンク: https://www.youtube.com/watch?v=tRsQsTMvPNg
  - リンク: https://x.com/ClaudeDevs/status/2135510706996854821/video/1

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- 取得できず（接続できず（gaierror））

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-21（読めた総数 25件）
- 2026-12-21 Getting the most out of Opus 5.6 https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
  > How to hand Opus 5.6 bigger jobs, work from drawings and screenshots, and keep long runs in check.

## 13. 続きの無い判断待ち（状態が「判断待ち」で続きの指示の無い作業ログ。全系列。系列ごとに新しい順。「判断」は「判断が必要なこと」の1行目。題・判断は80字まで）

- CHAT-1224-YTA-09（着手 2026-12-24） 番組「役満」/yakuman/ の題と検索欄の文言を直してマージし、公開（#823）の変更を作業ブランチに用意して、公開のマージの手前で止まる／判断: `/yakuman/` を公開してよいか。2026-12-25 の朝の運行の後に、次の2つを見てから `マージ可 CHAT-1224-YTA-09` と書けば… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-YTA-09.md
- CHAT-1224-WKP-87（着手 2026-12-24） 毎朝の見回り（builds / patrol）が、本番ビルドの動かないコミットを10分待つのを直す（#564）／判断: この指示を取り下げてよいか。推奨は取り下げ。同じ直しが、この指示より前に CHAT-1224-AUT-12 で cloudflare に入っていて、することが… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-WKP-87.md
- CHAT-1211-WKP-52（着手 2026-12-11） check-assets を「マージ前の1回」に替えられるかと、毎朝・毎週・毎月の運行の本ごとの内訳・削減の余地を調べる（調査だけ、#564・#298）／判断: 案A: check-assets を「マージ前の1回」（作業ブランチでの手動実行）にし、mj-git-guard で「success の実行が無ければ clo… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-52.md
- CHAT-1224-TDS-03（着手 2026-12-24） 個人成績の説明文の「現鳳凰位」「現女流桜花」を、「タイトル」シートの最新の優勝者から取る形に直す（CHAT-1224-TDS-02 の続き）／判断: マージの可否。CHAT-1223-TDS-01・CHAT-1224-TDS-02 の分も一緒に入る。よければ、このセッションに「マージ可 CHAT-1224-… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-TDS-03.md
- CHAT-1224-SRV-101（着手 2026-12-24） 番組のページをほかのページと同じ明暗の配色にし、押した反応をサイト全体で1つの規則にそろえる（#642・#734 の D6）／判断: `cloudflare` へのマージの可否（下のページをプレビューで見て） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-SRV-101.md
- CHAT-1224-MBF-09（着手 2026-12-24） 「戻る」でシートだけを閉じる動きを、≡ のメニュー（全ページ）と最強戦の年度のシートにも入れる／判断: マージしてよいか。推奨: 下の2つを iPhone の Safari で試して問題がなければマージする。≡（全ページ）と最強戦の年度のシートの両方に入り、MB… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-MBF-09.md
- CHAT-1224-GHF-07（着手 2026-12-24） issue の優先順位のラベルを作って付け、古いブランチ work/1130-prp-pre を取り込む／判断: 次の8件に「優先: 高」を付けてよいか。推奨は8件すべて。外すものだけ番号で答えられる（例「#396 は中」） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-GHF-07.md
- CHAT-1224-CAP-04（着手 2026-12-24） AI 検索の「質問の読み取り」を Sonnet 5.6 にする2通りを、決まった100問で試して比べる／判断: 本番に入れるか、入れるならどちらの形か（反映は 12/28 の週次の確認の後）。推奨は (ア)「答えられません」のときだけ Sonnet 5.6 で読み直す。… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-CAP-04.md
- CHAT-1223-SNU-29（着手 2026-12-23） 最強戦のページの直し4件（トップに現最強位と直近の結果・ファイナルの「関連動画」・前後の対局へのリンク・対局前の出場者）を作り、プレビューで止まる／判断: 4（関連動画）・6（前後の対局）・7（対局前の出場者）を cloudflare へマージしてよいか https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SNU-29.md
- CHAT-1223-GMF-01（着手 2026-12-23） 番組4つ（帰り道・Mつく・プロテスト・女流勉強会）に「見た」の印と「N回見た」を足す／判断: cloudflare へマージしてよいか（公開済みの帰り道・Mつく・プロテストの見た目が変わる。女流勉強会は未公開のまま） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GMF-01.md
- CHAT-1223-EKS-19（着手 2026-12-23） Safari に当たる WebKit で全種類のページを撮り、Chromium と違う崩れを洗い出して一覧にする（調べだけ。直さない）／判断: 下の一覧のどれを直すか。推奨は、表1の A（共通の CSS の1か所で 153 ページに効く）と、表4の1（目盛りの「+」が切れる。両方のブラウザで出る）の2…〈続きらしい指示: CHAT-1223-EKS-20〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-19.md
- CHAT-1221-TOP-116（着手 2026-12-21） 「はじめての方へ」/start/ の公開の準備を続ける（TOP-115 の続き。SRV のアイコンの直しとの重なりを受け入れる。プレビューで止まる）（#771）／判断: マージしてよいか（平野さんがプレビューで5ステップの文言と端末ごとの手順を確かめた後に、別の指示で）。あわせてプレビューで見てほしいもの: 帯の文言「はじめて… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-TOP-116.md
- CHAT-1214-ITJ-04（着手 2026-12-14） AI 検索の「見つからない名前」の問いが遅くなった件（117ms → 957ms）を、名前の索引を一度だけ作る形に直してマージする（#415、答えは変えない）／判断: 2回目のレビューの後に直した bcf3947e98 の差分（テストだけ）をレビューし、マージするか〈続きらしい指示: CHAT-1214-ITJ-05〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-ITJ-04.md
- CHAT-1213-LVP-127（着手 2026-12-13） issue を閉じたら、カレンダー「ryoei.pro」のその番号の予定（閉じた日まで）を自動で【済】にする（#496）／判断: カレンダー「ryoei.pro」の ID の渡し方。変数（vars）のままだと、Actions のジョブのログの段の見出しに、ID が伏せられずに出る（1回の…〈続きらしい指示: CHAT-1213-LVP-130〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-LVP-127.md
- CHAT-1127-LVP-50（着手 2026-11-27） LVP 系列の振り返りの申送り（作業ブランチの push で Python のテストを回す・雛形の規則3つ・振り返りの記録・#362 と #688 の着手中コ…／判断: 「タイトル」シートの世界選手権の決勝日がまだ古い値: 第1回（行1416〜1419）2014-07-29、第2回（行1066〜1069）2017-08-24。… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1127-LVP-50.md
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

- 直近7日（12/17〜12/23）: 指示 388本・判断待ち 133本（34%）・マージだけ 63本
- その前の7日（12/10〜12/16）: 7日そろわない（控えの無い日がある）

## 15. 平野さんの入力待ち（毎朝の運行の後の件数。シートは run-daily.yml のジョブ waiting が数え、/live・ログは常設 issue の本文の件数。「取得できず」は読めなかった項目）

- 候補タブの採否（「状態」が空。「見つからない」を除く）: 941件（A 10・B 28・C 74・D 10・E 183・G 286・H 324・I 2・Q 4・Z 20）
- 「記事」シートの確かめ（「表示」が空）: 0件
- /live の掲載の保留: 6件 https://github.com/retroeater/mj/issues/691
- ログの毎日確かめる投稿: 11件 https://github.com/retroeater/mj/issues/679
- 予定表の「掲載」が空: 1,322件（うち今日以降 454件）
- 帰り道の新しい回（「掲載」が空）: 取得できず（件数が無い）
- 女流勉強会の新しい回（「掲載」が空）: 取得できず（件数が無い）
- 最強戦の【3】手動補正で、卓に当たらない行: 0件
- 結果の反映待ち（決勝・決定戦の翌朝から）: 1件（第21期女流桜花〈決定戦 12/23、リーグの成績も未反映〉）

## 16. ryoei.pro・@retroeater・平野良栄に触れた X の投稿（本人の投稿とリポストを除く直近48時間の件数。取得は run-daily.yml のジョブ xcyber。投稿の中身はここに書かない。「取得できず」は取れなかった日）

- 11件（うち直近24時間 11件、本文・リンクに語が見つからない 0件）
- 中身（mj の権限が要る）: https://github.com/retroeater/mj/actions/runs/51413361502

## 17. 脅威情報（直近72時間に公開・更新された項目の件数。情報源は番号で書き、中身はここに書かない。取得は run-daily.yml のジョブ xcyber。「取得できず」は取れなかった日で、0件とは別）

- 情報源1: 直近72時間 1件・一番新しい項目 2026-12-22（全269件）
- 情報源2: 直近72時間 1件・一番新しい項目 2026-12-22（全30件）
- 情報源3: 直近72時間 0件・一番新しい項目 2026-12-09（全10件）
- 情報源4: 直近72時間 0件・一番新しい項目 2026-12-18（全20件）
- 情報源5: 直近72時間 0件・一番新しい項目 2026-12-18（全100件）
- 中身（mj の権限が要る）: https://github.com/retroeater/mj/actions/runs/51413361502

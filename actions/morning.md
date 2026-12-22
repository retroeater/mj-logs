# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-23 02:44 JST（見た範囲: 2026-12-22 00:44 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-22 08:52 regenerate-page.yml failure（workflow_dispatch・work/1222-lvp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/50929452463
- 2026-12-22 13:32 regenerate-page.yml failure（workflow_dispatch・work/1222-snr-page）ジョブ「regenerate」：生成に失敗したページを飛ばしました: pro_sns（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50972862841
- 2026-12-22 13:41 regenerate-page.yml failure（workflow_dispatch・work/1222-snr-page）ジョブ「regenerate」：生成に失敗したページを飛ばしました: pro_sns（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/50974180634
- 2026-12-22 14:22 regenerate-page.yml cancelled（workflow_dispatch・work/1222-snr-page）ジョブ「regenerate」「houou_seat_issue」「wayhome_notice」 https://github.com/retroeater/mj/actions/runs/50980390130
- 2026-12-22 14:26 regenerate-page.yml cancelled（workflow_dispatch・work/1222-snr-page）ジョブ「regenerate」「wayhome_notice」「houou_seat_issue」 https://github.com/retroeater/mj/actions/runs/50980891798
- 2026-12-23 00:38 regenerate-page.yml failure（workflow_dispatch・work/1222-uix）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51098307003
- 2026-12-23 00:55 security-check.yml failure（workflow_dispatch・work/1222-sim）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51102275450
- 2026-12-23 01:45 check-assets.yml cancelled（workflow_dispatch・work/1223-wkp-photo）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51113673154
- 2026-12-23 01:48 check-assets.yml failure（workflow_dispatch・work/1223-ykw-morning）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51114321722
- 2026-12-23 02:43 check-assets.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126496111
- 2026-12-23 02:43 check-meibo.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126501653
- 2026-12-23 02:43 cleanup-logs.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126513197
- 2026-12-23 02:43 fetch-gsc.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126517039
- 2026-12-23 02:43 fetch-hit-counts.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126521921
- 2026-12-23 02:43 fetch-redirect-counts.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126527684
- 2026-12-23 02:43 sync-birthday-calendar.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126533907
- 2026-12-23 02:43 sync-books-calendar.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126540384
- 2026-12-23 02:43 update-live-channel.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126547814
- 2026-12-23 02:43 research-candidates.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126563519
- 2026-12-23 02:43 regenerate-page.yml in_progress（workflow_dispatch・work/1223-uix-band） https://github.com/retroeater/mj/actions/runs/51126579260
- 2026-12-23 02:43 check-saikyo-unregistered.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126588625
- 2026-12-23 02:43 check-image-links.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126595387
- 2026-12-23 02:43 sync-yotei.yml in_progress（workflow_dispatch・work/1223-wkp-timeout） https://github.com/retroeater/mj/actions/runs/51126601464

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-12-22 01:39 regenerate-page.yml success（workflow_dispatch・cloudflare）所要 10分00秒（直近20回の中央値 3分49秒） https://github.com/retroeater/mj/actions/runs/50848574442
- 2026-12-22 02:24 regenerate-page.yml success（workflow_dispatch・cloudflare）所要 12分35秒（直近20回の中央値 3分49秒） https://github.com/retroeater/mj/actions/runs/50857468927

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1223-SIM-05.md（着手 2026-12-23（JST）） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SIM-05.md
- CHAT-1223-UIX-08.md（着手 2026-12-23） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-UIX-08.md
- CHAT-1223-WKP-83.md（着手 2026-12-23） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-83.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり〈ubuntu-slim は単価の比で3分の1〉、日付は JST。前日が240分以上、月の累計が含まれる3,000分の50%・75%を超えた、または請求の見込みが目標 $30 を超えるとき。請求の見込みは月の累計＋直近7日の1日平均×残りの日数から、含まれる $18 を引いた額）

- 前日（12/22）: 316分（240分以上）
- 12月の累計（12/1〜12/22）: 8,509分（含まれる 3,000分の 283%。75% を超えた）
- 前日の作業ブランチの上位: work/1222-snr-page 33分・work/1221-snr-fix 25分・work/1222-lvp 23分
- 前日の作業ブランチのページの再生成（手動）の all: work/1221-snr-fix 2回・work/1222-lvp 3回・work/1222-snr 1回・work/1222-snr-check 1回・work/1222-snr-layout 1回・work/1222-snr-page 4回・work/1222-snr-postdate 1回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- 【新】#691 /live の掲載の保留（最終更新 2026-12-22） https://github.com/retroeater/mj/issues/691
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-22） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/572
- 【新】#568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-22） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-12-19） https://github.com/retroeater/mj/issues/481
- 【新】#475 /live の未登録の名前（最終更新 2026-12-22） https://github.com/retroeater/mj/issues/475
- 【新】#426 道場部ゲストの取り込み（最終更新 2026-12-22） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/357

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

なし

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-21（読めた総数 380件）
- 2026-12-19 今週のその他のリリース：12月14日〜18日 https://claude.com/ja/changelog/also-shipped-december-14-2026
  - 分類: 製品 Claude
  > 開発者は、Claude Code のフルスクリーンモードでキーボードを使ってテキストを選択したりリンクを開いたりできるようになり、VS Code では古いメッセージを再表示できるようになりました。また、管理者は LLM ゲートウェイを通じて Claude Code の企業向けサインインを設定できるようになりました。
- 【新】2026-12-21 Admin API now returns Claude Academy enrollments https://claude.com/ja/changelog/academy-enrollments-in-the-admin-api
  - 分類: 段階 一般提供中／製品 Claude／機能 管理者コントロール／部門 IT および管理者／プラン Enterprise
  > Through the Admin API, eligible Claude Enterprise organizations can now read their current members' Claude Academy enrollments, status, and completion dates for courses that count toward the organization.

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-16（読めた総数 24件）
- なし

# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-25 10:19 JST（見た範囲: 2026-12-24 08:19 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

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
- 2026-12-24 12:42 check-assets.yml failure（workflow_dispatch・work/1224-snu）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51502766561
- 2026-12-24 12:58 fetch-redirect-counts.yml failure（workflow_dispatch・work/1224-aiv）ジョブ「fetch」 https://github.com/retroeater/mj/actions/runs/51505012840
- 2026-12-24 13:02 fetch-redirect-counts.yml failure（workflow_dispatch・work/1224-aiv）ジョブ「fetch」 https://github.com/retroeater/mj/actions/runs/51505594973
- 2026-12-24 14:00 check-assets.yml failure（workflow_dispatch・work/1224-snu）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51513819660
- 2026-12-24 14:06 check-assets.yml failure（workflow_dispatch・work/1224-cap-weekly）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51514669598
- 2026-12-24 14:58 check-assets.yml failure（workflow_dispatch・work/1224-srv）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51522250412
- 2026-12-24 16:52 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51539935774
- 2026-12-25 00:27 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51614666391
- 2026-12-25 00:34 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51615964252
- 2026-12-25 00:43 check-assets.yml failure（workflow_dispatch・work/1224-lgk）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51617371796
- 2026-12-25 00:47 check-assets.yml cancelled（workflow_dispatch・work/1224-ttk）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51618013726
- 2026-12-25 04:00 run-daily.yml failure（workflow_dispatch・cloudflare）ジョブ「live / regenerate / regenerate」 https://github.com/retroeater/mj/actions/runs/51648749576
- 2026-12-25 08:59 regenerate-page.yml failure（workflow_dispatch・work/1225-okk）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51690258081
- 2026-12-25 09:00 regenerate-page.yml failure（workflow_dispatch・work/1225-wkp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51690457455
- 2026-12-25 09:02 check-assets.yml failure（workflow_dispatch・work/1225-wkp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51690780870
- 2026-12-25 09:15 regenerate-page.yml cancelled（workflow_dispatch・work/1225-lgk）ジョブ「regenerate」「wayhome_notice」「houou_seat_issue」 https://github.com/retroeater/mj/actions/runs/51692454245
- 2026-12-25 09:56 regenerate-page.yml failure（workflow_dispatch・work/1225-ttk）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51697733691
- 2026-12-25 10:15 regenerate-page.yml in_progress（workflow_dispatch・work/1225-jwi） https://github.com/retroeater/mj/actions/runs/51700145145
- 2026-12-25 10:16 regenerate-page.yml in_progress（workflow_dispatch・work/1225-jwi）ジョブ「regenerate」：生成に失敗したページを飛ばしました: jwrc_pages, wrcr_pages（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/51700353096
- 2026-12-25 10:19 regenerate-page.yml in_progress（workflow_dispatch・work/1225-okk-rank） https://github.com/retroeater/mj/actions/runs/51700681444
- 2026-12-25 10:19 regenerate-page.yml pending（workflow_dispatch・work/1225-okk-rank） https://github.com/retroeater/mj/actions/runs/51700683815
- 2026-12-25 10:19 regenerate-page.yml queued（push・cloudflare） https://github.com/retroeater/mj/actions/runs/51700710747

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

- 2026-12-25 00:23 sync-yotei.yml success（workflow_dispatch・cloudflare）それ以前の cloudflare の実行 0 件に success なし https://github.com/retroeater/mj/actions/runs/51613974150

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1225-JWI-07.md（着手 2026-12-25） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-JWI-07.md
- CHAT-1225-OKK-02.md（着手 2026-12-25） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-OKK-02.md
- CHAT-1225-SRV-105.md（着手 2026-12-25） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-SRV-105.md
- CHAT-1225-TTK-04.md（着手 2026-12-25） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-TTK-04.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり〈ubuntu-slim は単価の比で3分の1〉、日付は JST。前日が240分以上、月の累計が含まれる3,000分の50%・75%を超えた、または請求の見込みが目標 $30 を超えるとき。請求の見込みは月の累計＋直近7日の1日平均×残りの日数から、含まれる $18 を引いた額）

- 前日（12/24）: 639分（240分以上）
- 12月の累計（12/1〜12/24）: 10,581分（含まれる 3,000分の 352%。75% を超えた）
- 前日の作業ブランチの上位: work/1224-srv 76分・work/1223-aut-daily 49分・work/1224-cap-weekly 41分
- 前日の作業ブランチのページの再生成（手動）の all: work/1224-aut-rows 1回・work/1224-srv 3回

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- 【新】#829 役満の在籍者以外の動画（最終更新 2026-12-25） https://github.com/retroeater/mj/issues/829
- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-24） https://github.com/retroeater/mj/issues/713
- 【新】#691 /live の掲載の保留（最終更新 2026-12-25） https://github.com/retroeater/mj/issues/691
- 【新】#679 ログ: 毎日確かめる投稿（最終更新 2026-12-25） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/572
- #568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-22） https://github.com/retroeater/mj/issues/568
- 【新】#545 帰り道の新しい回（最終更新 2026-12-24） https://github.com/retroeater/mj/issues/545
- 【新】#506 予約実行の起動（最終更新 2026-12-25） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-21） https://github.com/retroeater/mj/issues/357
- ラベル（分野）の無い issue: 1件 #828

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

- 2026-12-24 05:02 JST @claudedevs（投稿） https://x.com/claudedevs/status/2135828462955081861
  > Claude Code Projects can now message each other.
  >
  > Each project has its own context, so when you need something from another one, just ask Claude. It’ll message that project and bring the answer back to your chat.
  >
  > Available on Pro, Max and Ultra. https://t.co/JJjXGmjXYz
  - リンク: https://x.com/ClaudeDevs/status/2135828462955081861/video/1
- 2026-12-24 05:02 JST @claudedevs（返信） https://x.com/claudedevs/status/2135828464267915491
  > Claude shows you the first message before it’s sent, and you can turn messaging off for any project in its settings.
- 2026-12-24 05:03 JST @claudeai（引用） https://x.com/claudeai/status/2135828725987987575
  > New in Claude widgets on iPhone and Android:
  >
  > • Ask Claude Opus 5.6 for a style, and get a widget to match
  > • Add them to your Lock Screen, Control Center, or the Action button on iPhone
  > • Change their settings, like city or °F/°C
  >
  > Update the Claude app to try them. https://t.co/NMjuTSkEhH
  - リンク: https://twitter.com/i/status/2132534213522149429

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-22（読めた総数 392件）
- 2026-12-22 プロジェクト同士でメッセージをやり取りできるようになりました https://claude.com/ja/changelog/projects-can-message-each-other
  - 分類: 段階 ベータ版／製品 Claude・Claude Code／機能 プロジェクト／プラン 個人
  > あるプロジェクトから他のプロジェクトにメッセージを送信できるようになりました。Pro、Max、Ultra プランでベータ版として提供しています。

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-21（読めた総数 25件）
- なし

## 13. 続きの無い判断待ち（状態が「判断待ち」で続きの指示の無い作業ログ。全系列。系列ごとに新しい順。「判断」は「判断が必要なこと」の1行目。題・判断は80字まで）

- CHAT-1225-SRV-104（着手 2026-12-25） 全体の直し（#734）の仕上げ。個人成績のタブの題・説明文の置き場所・残った片付けを済ませ、#734・#528・#529 を閉じる／判断: 選手が0人のときの文が、ページによって「該当する選手はいません」と「該当する選手がいません」に分かれている。そろえるか（段8 の残り。#734 を閉じられない… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-SRV-104.md
- CHAT-1225-JWI-04（着手 2026-12-25） WRC・WRC-R の順位変動の通過ラインに得点を出し、通過ラインの推移のページを未公開で作る／判断: WRC 第20期の30位（南ていか、+75.8）は通過か敗退か。12/18 の決定は「敗退（通過は29位まで）」だが、「JWRC」シートの「結果」が今日「通過…〈続きらしい指示: CHAT-1225-JWI-07〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-JWI-04.md
- CHAT-1224-YTA-09（着手 2026-12-24） 番組「役満」/yakuman/ の題と検索欄の文言を直してマージし、公開（#823）の変更を作業ブランチに用意して、公開のマージの手前で止まる／判断: `/yakuman/` を公開してよいか。2026-12-25 の朝の運行の後に、次の2つを見てから `マージ可 CHAT-1224-YTA-09` と書けば… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-YTA-09.md
- CHAT-1224-TOP-118（着手 2026-12-24） /start/ の公開の準備（work/1221-top）に今の cloudflare を取り込み、プレビューを作り直して止める（#771）／判断: 1. マージしてよいか。実機での確かめと、正しいときに見える形: トップを開く（★の無い端末・プライベートブラウズでない窓）: ロゴのすぐ下に白い帯、その下に… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-TOP-118.md
- CHAT-1224-JSY-01（着手 2026-12-24） 辞書シートの更新を本番に入れ、辞書のダウンロードを形式ごとに数え、`llms.txt` に Gboard を足す／判断: 「辞書」シートに64行がまだ入っていない（一般用語 583・連盟用語 137。見込みは 644・140）。平野さんが貼って2行の読みを直した後に、続きの指示（… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-JSY-01.md
- CHAT-1224-GHF-07（着手 2026-12-24） issue の優先順位のラベルを作って付け、古いブランチ work/1130-prp-pre を取り込む／判断: 次の8件に「優先: 高」を付けてよいか。推奨は8件すべて。外すものだけ番号で答えられる（例「#396 は中」） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-GHF-07.md
- CHAT-1224-CAP-06（着手 2026-12-24） AI 検索の先週の質問を毎週 Claude に判定させ、直す候補を #654 にコメントする／判断: マージしてよいか。推奨はマージ。マージすると、次の月曜 3:00 JST の週次の運行から、先週の質問の判定が #654 にコメントされる（12/28 の 3… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-CAP-06.md
- CHAT-1224-CAP-04（着手 2026-12-24） AI 検索の「質問の読み取り」を Sonnet 5.6 にする2通りを、決まった100問で試して比べる／判断: 本番に入れるか、入れるならどちらの形か（反映は 12/28 の週次の確認の後）。推奨は (ア)「答えられません」のときだけ Sonnet 5.6 で読み直す。… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-CAP-04.md
- CHAT-1223-GMF-01（着手 2026-12-23） 番組4つ（帰り道・Mつく・プロテスト・女流勉強会）に「見た」の印と「N回見た」を足す／判断: cloudflare へマージしてよいか（公開済みの帰り道・Mつく・プロテストの見た目が変わる。女流勉強会は未公開のまま） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GMF-01.md
- CHAT-1223-EKS-19（着手 2026-12-23） Safari に当たる WebKit で全種類のページを撮り、Chromium と違う崩れを洗い出して一覧にする（調べだけ。直さない）／判断: 下の一覧のどれを直すか。推奨は、表1の A（共通の CSS の1か所で 153 ページに効く）と、表4の1（目盛りの「+」が切れる。両方のブラウザで出る）の2…〈続きらしい指示: CHAT-1223-EKS-20〉 https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-19.md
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

- 直近7日（12/18〜12/24）: 指示 425本・判断待ち 133本（31%）・マージだけ 64本
- その前の7日（12/11〜12/17）: 7日そろわない（控えの無い日がある）

## 15. 平野さんの入力待ち（毎朝の運行の後の件数。シートと公開カレンダーは run-daily.yml のジョブ waiting が数え、/live・ログは常設 issue の本文の件数。「取得できず」は読めなかった項目）

- 候補タブの採否（「状態」が空。「見つからない」を除く）: 941件（A 10・B 28・C 74・D 10・E 183・G 286・H 324・I 2・Q 4・Z 20）
- 「記事」シートの確かめ（「表示」が空）: 0件
- /live の掲載の保留: 7件 https://github.com/retroeater/mj/issues/691
- ログの毎日確かめる投稿: 11件 https://github.com/retroeater/mj/issues/679
- 予定表の「掲載」が空: 1,322件（うち今日以降 454件）
- 帰り道の新しい回（「掲載」が空）: 0件
- 女流勉強会の新しい回（「掲載」が空）: 0件
- 最強戦の【3】手動補正で、卓に当たらない行: 0件
- 結果の反映待ち（決勝・決定戦の翌朝から）: 2件（第8期WRC-Rリーグ〈決勝 12/24〉・第21期女流桜花〈決定戦 12/23、リーグの成績も未反映〉）
- 登録用の URL で読めないカレンダー: 取得できず（件数が無い）
- 今日以降の予定が0件のカレンダー: 取得できず（件数が無い）

## 16. ryoei.pro・@retroeater・平野良栄に触れた X の投稿（本人の投稿とリポストを除く直近48時間の件数。取得は run-daily.yml のジョブ xcyber。投稿の中身はここに書かない。「取得できず」は取れなかった日）

- 11件（うち直近24時間 0件、本文・リンクに語が見つからない 0件）
- 中身（mj の権限が要る）: https://github.com/retroeater/mj/actions/runs/51648749576

## 17. 脅威情報（直近72時間に公開・更新された項目の件数。情報源は番号で書き、中身はここに書かない。取得は run-daily.yml のジョブ xcyber。「取得できず」は取れなかった日で、0件とは別）

- 情報源1: 直近72時間 1件・一番新しい項目 2026-12-24（全269件）
- 情報源2: 直近72時間 1件・一番新しい項目 2026-12-22（全30件）
- 情報源3: 直近72時間 0件・一番新しい項目 2026-12-09（全10件）
- 情報源4: 直近72時間 0件・一番新しい項目 2026-12-18（全20件）
- 情報源5: 直近72時間 0件・一番新しい項目 2026-12-18（全100件）
- 中身（mj の権限が要る）: https://github.com/retroeater/mj/actions/runs/51648749576

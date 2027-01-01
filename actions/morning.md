# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2027-01-01 11:50 JST（見た範囲: 2026-12-31 09:50 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から60分未満の実行中を除く）

- 2027-01-01 03:19 fetch-redirect-counts.yml failure（workflow_dispatch・work/0101-xpi）ジョブ「fetch」 https://github.com/retroeater/mj/actions/runs/53015848798
- 2027-01-01 03:22 regenerate-page.yml failure（workflow_dispatch・work/0101-snr）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/53016287381
- 2027-01-01 03:25 check-assets.yml failure（workflow_dispatch・work/0101-xpi）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/53016704505
- 2027-01-01 10:30 research-candidates.yml failure（workflow_dispatch・work/0101-cap）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/53069448999
- 2027-01-01 10:36 research-candidates.yml failure（workflow_dispatch・work/0101-cap）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/53070212936
- 2027-01-01 11:09 research-candidates.yml failure（workflow_dispatch・work/0101-cap）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/53073833588
- 2027-01-01 11:14 research-candidates.yml failure（workflow_dispatch・work/0101-cap）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/53074369035
- 2027-01-01 11:43 research-candidates.yml failure（workflow_dispatch・work/0101-cap）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/53077617904
- 2027-01-01 11:45 research-candidates.yml cancelled（workflow_dispatch・work/0101-cap） https://github.com/retroeater/mj/actions/runs/53077742590
- 2027-01-01 11:45 research-candidates.yml cancelled（workflow_dispatch・work/0101-cap） https://github.com/retroeater/mj/actions/runs/53077749241
- 2027-01-01 11:45 research-candidates.yml cancelled（workflow_dispatch・work/0101-cap） https://github.com/retroeater/mj/actions/runs/53077755563
- 2027-01-01 11:45 research-candidates.yml cancelled（workflow_dispatch・work/0101-cap） https://github.com/retroeater/mj/actions/runs/53077761927
- 2027-01-01 11:47 research-candidates.yml failure（workflow_dispatch・work/0101-cap）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/53078000215
- 2027-01-01 11:48 research-candidates.yml failure（workflow_dispatch・work/0101-cap）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/53078085223
- 2027-01-01 11:49 check-assets.yml in_progress（workflow_dispatch・work/0101-mck-checks） https://github.com/retroeater/mj/actions/runs/53078235891
- 2027-01-01 11:49 research-candidates.yml in_progress（workflow_dispatch・work/0101-cap） https://github.com/retroeater/mj/actions/runs/53078257493
- 2027-01-01 11:50 research-candidates.yml pending（workflow_dispatch・work/0101-cap） https://github.com/retroeater/mj/actions/runs/53078268859

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず60分以上。skipped は除く）

- 2026-12-31 23:13 fetch-youtube.yml success（workflow_dispatch・cloudflare）所要 11分22秒（直近20回の中央値 9分29秒） https://github.com/retroeater/mj/actions/runs/52979571287

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-0101-CAP-14.md（着手 2027-01-01） https://github.com/retroeater/mj/blob/work/0101-cap/docs/logs/CHAT-0101-CAP-14.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり〈ubuntu-slim は単価の比で3分の1〉、日付は JST。前日が240分以上、月の累計が含まれる3,000分の50%・75%を超えた、または請求の見込みが目標 $30 を超えるとき。請求の見込みは月の累計＋直近7日の1日平均×残りの日数から、含まれる $18 を引いた額）

- 前日（12/31）: 181分
- 12月の累計（12/1〜12/31）: 13,103分（含まれる 3,000分の 436%。75% を超えた）
- 前日の作業ブランチの上位: work/1231-whi 18分・work/1231-qiz 13分・work/1230-uix-ask 11分
- 前日の作業ブランチのページの再生成（手動）の all: なし

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. 鍵の形を含む作業ログ（値は出さない。判定は mj の scripts/scan_secret_history.py の kinds_in）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- 【新】#832 サイト横断の平仄（文言・配色・部品・押した反応）: SRV への連絡先（最終更新 2027-01-01） https://github.com/retroeater/mj/issues/832
- #741 note の新着記事（最終更新 2026-12-13） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-24） https://github.com/retroeater/mj/issues/713
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/572
- 【新】#568 転送（リダイレクト）の四半期の棚卸し（最終更新 2027-01-01） https://github.com/retroeater/mj/issues/568
- 【新】#545 帰り道の新しい回（最終更新 2027-01-01） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-31） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-12-23） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-12-30） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-12-29） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-29） https://github.com/retroeater/mj/issues/357
- 【新】#352 画像リンク切れの検知結果（最終更新 2027-01-01） https://github.com/retroeater/mj/issues/352
- ラベル（分野）の無い issue: 2件 #846・#828

## 10. Claude 公式の X の投稿（@claudeai・@claudedevs、直近36時間。取得は run-daily.yml のジョブ xcyber。種類は投稿・返信・リポスト・引用。「なし」は投稿なし、「取得できず」は取れなかったアカウント）

なし

## 11. Claude の changelog（https://claude.com/ja/changelog の埋め込みデータ。公開日〈時刻なし〉が取得日〈JST〉の3日前以降のエントリを古い順に。行頭の【新】は取得日に初めて現れたエントリ〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はページの最新のエントリの日付と読めた総数〈古い版を読んでいないかの目安〉。「なし」は対象のエントリなし、「取得できず」は取れなかった日）

- ページの最新のエントリ: 2026-12-22（読めた総数 392件）
- なし

## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-21（読めた総数 25件）
- なし

## 13. 続きの無い判断待ち（状態が「判断待ち」で続きの指示の無い作業ログ。全系列。系列ごとに新しい順。「判断」は「判断が必要なこと」の1行目。題・判断は80字まで）

- CHAT-0101-MCK-58（着手 2027-01-01） 自己レビューで繰り返された指摘を止める検査を3つ足す（決定の記録・実行されないテスト・消した名前の残り）／判断: 検査1に残った小さな穴を直してからマージするか。3つの検査はできていて、テストも通っている。自己レビューの最後の回で穴が1つ見つかり、決まりのとおりマージせず… https://github.com/retroeater/mj/blob/work/0101-mck-checks/docs/logs/CHAT-0101-MCK-58.md
- CHAT-0101-GHF-10（着手 2027-01-01） GHF の残りの決定と1/1の結果を docs に記録し、#493 を確かめて閉じる／判断: #493 を開けたままにするか。10月6日より後に、操作が自動の判定に拒否された記録が7件見つかった（最後は12月21日）。推奨は開けたままにして、次に指示が… https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-0101-GHF-10.md
- CHAT-1226-TOP-121（着手 2026-12-26） 「はじめての方へ」/start/ の残りの直しをすべて入れて、公開の手前（プレビュー）で止める（#771）／判断: /start/ をいつ公開（マージ）するか（取り消した直しは無い。a〜h は全部入れた） https://github.com/retroeater/mj/blob/work/1221-top/docs/logs/CHAT-1226-TOP-121.md
- CHAT-1225-JWI-04（着手 2026-12-25） WRC・WRC-R の順位変動の通過ラインに得点を出し、通過ラインの推移のページを未公開で作る／判断: WRC 第20期の30位（南ていか、+75.8）は通過か敗退か。12/18 の決定は「敗退（通過は29位まで）」だが、「JWRC」シートの「結果」が今日「通過…〈続きらしい指示: CHAT-1225-JWI-07〉 https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1225-JWI-04.md
- CHAT-1223-EKS-19（着手 2026-12-23） Safari に当たる WebKit で全種類のページを撮り、Chromium と違う崩れを洗い出して一覧にする（調べだけ。直さない）／判断: 下の一覧のどれを直すか。推奨は、表1の A（共通の CSS の1か所で 153 ページに効く）と、表4の1（目盛りの「+」が切れる。両方のブラウザで出る）の2…〈続きらしい指示: CHAT-1223-EKS-20〉 https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-EKS-19.md
- CHAT-1204-PRP-72（着手 2026-12-04） pro/ の個別ページの年表を見本1の形に直し、プレビューで止める／判断: 年表を今回の公開に乗せるか（プレビューで「経過」の確認用の選手の表の人を見て決める）〈続きらしい指示: CHAT-1204-PRP-73〉 https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1204-PRP-72.md
- CHAT-1103-RYO-05（着手 2026-11-03） r/ の空間に置く場面と写真の候補を、retroeater の X の写真付きの投稿（約15年分）から集めて提案する（調べと提案だけ。r/ は変えない）／判断: 場面の案（`## 経過`「場面の案」）: ニューヨーク駐在（高層階の部屋・公園と水辺の散歩道・街角と地下鉄）／帰国後〜専業前（荷ほどきの部屋・朝の通勤路・大会… https://github.com/retroeater/mj/blob/work/1103-ryo5/docs/logs/CHAT-1103-RYO-05.md

## 14. 指示の週の集計（着手日〈JST〉で昨日までの7日ごと。判断待ちは、続きの有無に関わらず状態が「判断待ち」のもの。「マージだけ」は、判断待ちの続きで題に「マージ」がある指示の数で、直しを兼ねるものも含む目安）

- 直近7日（12/25〜12/31）: 指示 234本・判断待ち 42本（18%）・マージだけ 18本
- その前の7日（12/18〜12/24）: 指示 425本・判断待ち 128本（30%）・マージだけ 64本

## 15. 平野さんの入力待ち（毎朝の運行の後の件数。シート・公開カレンダー・鍵の台帳は run-daily.yml のジョブ waiting が数え、/live・ログは常設 issue の本文の件数。「取得できず」は読めなかった項目）

- 候補タブの採否（「状態」が空。「見つからない」を除く）: 986件（A 63・B 28・C 74・D 10・E 183・G 278・H 324・I 2・Q 4・Z 20）
- 「記事」シートの確かめ（「表示」が空）: 0件
- /live の掲載の保留: 0件 https://github.com/retroeater/mj/issues/691
- ログの毎日確かめる投稿: 0件 https://github.com/retroeater/mj/issues/679
- 予定表の「掲載」が空: 1,322件（うち今日以降 453件）
- 帰り道の新しい回（「掲載」が空）: 0件
- 女流勉強会の新しい回（「掲載」が空）: 0件
- 最強戦の【3】手動補正で、卓に当たらない行: 0件
- 結果の反映待ち（決勝・決定戦の翌朝から）: 0件
- 登録用の URL で読めないカレンダー: 0件
- 今日以降の予定が0件のカレンダー: 1件（最強戦 試合日程）
- 期限が30日以内の鍵: 0件 https://github.com/retroeater/mj/issues/601

## 16. ryoei.pro・@retroeater・平野良栄に触れた X の投稿（本人の投稿とリポストを除く直近48時間の件数。取得は run-daily.yml のジョブ xcyber。投稿の中身はここに書かない。「取得できず」は取れなかった日）

- 1件（うち直近24時間 0件、本文・リンクに語が見つからない 0件）
- 中身（mj の権限が要る）: https://github.com/retroeater/mj/actions/runs/53021525751

## 17. 脅威情報（直近72時間に公開・更新された項目の件数。情報源は番号で書き、中身はここに書かない。取得は run-daily.yml のジョブ xcyber。「取得できず」は取れなかった日で、0件とは別）

- 情報源1: 直近72時間 0件・一番新しい項目 2026-12-24（全269件）
- 情報源2: 直近72時間 0件・一番新しい項目 2026-12-22（全30件）
- 情報源3: 直近72時間 0件・一番新しい項目 2026-12-09（全10件）
- 情報源4: 直近72時間 0件・一番新しい項目 2026-12-18（全20件）
- 情報源5: 直近72時間 0件・一番新しい項目 2026-12-18（全100件）
- 中身（mj の権限が要る）: https://github.com/retroeater/mj/actions/runs/53021525751

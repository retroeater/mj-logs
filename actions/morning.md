# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-23 04:02 JST（見た範囲: 2026-12-22 02:02 JST から。1・3・4節は開始か終了がこの後の実行）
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
- 2026-12-23 03:11 run-daily.yml failure（workflow_dispatch・work/1223-aut-wait）ジョブ「birthday / sync」 https://github.com/retroeater/mj/actions/runs/51132557896
- 2026-12-23 03:11 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」：生成に失敗したページを飛ばしました: ask_data（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/51132657339
- 2026-12-23 03:14 regenerate-page.yml cancelled（workflow_dispatch・work/1223-wkp-checkout）ジョブ「regenerate」「houou_seat_issue」「wayhome_notice」 https://github.com/retroeater/mj/actions/runs/51133210574
- 2026-12-23 03:21 regenerate-page.yml failure（workflow_dispatch・work/1223-cfu-redir）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51134862214
- 2026-12-23 03:24 check-assets.yml failure（workflow_dispatch・work/1223-uix-pro）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/51135400538
- 2026-12-23 03:37 regenerate-page.yml failure（workflow_dispatch・work/1221-eks）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51138355663
- 2026-12-23 03:39 regenerate-page.yml failure（workflow_dispatch・work/1221-eks）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51138738428
- 2026-12-23 03:39 regenerate-page.yml failure（push・cloudflare）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/51138742400
- 2026-12-23 04:00 run-daily.yml in_progress（workflow_dispatch・cloudflare） https://github.com/retroeater/mj/actions/runs/51143136118
- 2026-12-23 04:00 fetch-redirect-counts.yml in_progress（workflow_dispatch・work/1223-aiv-ref） https://github.com/retroeater/mj/actions/runs/51143206452
- 2026-12-23 04:00 check-assets.yml in_progress（workflow_dispatch・work/1223-sim-cred） https://github.com/retroeater/mj/actions/runs/51143255648
- 2026-12-23 04:02 fetch-redirect-counts.yml pending（workflow_dispatch・work/1223-aiv-ref） https://github.com/retroeater/mj/actions/runs/51143549635

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-12-22 02:24 regenerate-page.yml success（workflow_dispatch・cloudflare）所要 12分35秒（直近20回の中央値 3分26秒） https://github.com/retroeater/mj/actions/runs/50857468927
- 2026-12-23 03:11 regenerate-page.yml failure（push・cloudflare）所要 10分24秒（直近20回の中央値 3分26秒） https://github.com/retroeater/mj/actions/runs/51132657339

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1223-AIV-04.md（着手 2026-12-23） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AIV-04.md
- CHAT-1223-GMF-01.md（着手 2026-12-23） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GMF-01.md
- CHAT-1223-SEO-47.md（着手 2026-12-23） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SEO-47.md
- CHAT-1223-SIM-07.md（着手 2026-12-23（JST）） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SIM-07.md
- CHAT-1223-WKP-84.md（着手 2026-12-23） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-84.md
- CHAT-1223-YTA-02.md（着手 2026-12-23） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-YTA-02.md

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

## 13. 続きの無い判断待ち（状態が「判断待ち」で続きの指示の無い作業ログ。全系列。系列ごとに新しい順。「判断」は「判断が必要なこと」の1行目。題・判断は80字まで）

- CHAT-1223-MBF-01（着手 2026-12-23） スマホの小さい直し4件（ロゴの押せる範囲・404の入口・ログの検索欄の案内文・番組の検索欄の枠）／判断: 4件をこの形で cloudflare へマージしてよいか（推奨: マージする。止まる条件はどれにも当たらず、生成物の差分は log/ の案内文の1行だけ） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-MBF-01.md
- CHAT-1223-GHF-01（着手 2026-12-23） check-assets の所要が延び直した原因を調べ、60秒以内に戻す／判断: 直した後の8回のうち7回は60秒以内、遅い側のランナーに当たった1回が63秒（課金2分）だった。残りをどうするか https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GHF-01.md
- CHAT-1223-EKS-16（着手 2026-12-23） 番組の見出しの写真のリンクの直し（#785、work/1221-eks）を、cloudflare を取り込んで確かめ直してからマージし、#785 を閉じる／判断: #785 の (1) をどう直すか。WebKitGTK で全 105 ページを測ると、丸だけが次の行に回るページは 360px で 13、390px で 8 … https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-16.md
- CHAT-1223-ABT-01（着手 2026-12-23） 済んだ issue 3件を閉じ、「このサイトについて」/about/ の公開と ⓘ の入口をプレビューまで作る／判断: ⓘ（#746）を先頭の版から外した。未マージの work/1223-mbf が帯の同じ節（ロゴの押せる範囲）と design.md の同じ行を変えていて、止ま… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ABT-01.md
- CHAT-1222-SRV-93（着手 2026-12-22） 段4の最初の測定（読むだけ）: 自前の JS を圧縮したときの減りと、HTML のコメントの種類と量／判断: JS の圧縮を入れるか。おすすめは、段4の版の印と同時に、案1（圧縮した版をコミットする）の B0（コメントと行頭の空白だけを落とす。依存なし）で入れる。理由… https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-93.md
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

- 直近7日（12/16〜12/22）: 指示 275本・判断待ち 109本（40%）・マージだけ 50本
- その前の7日（12/9〜12/15）: 7日そろわない（控えの無い日がある）

## 15. 平野さんの入力待ち（毎朝の運行の後の件数。シートは run-daily.yml のジョブ waiting が数え、/live・ログは常設 issue の本文の件数。「取得できず」は読めなかった項目）

- 候補タブの採否（「状態」が空。「見つからない」を除く）: 取得できず（今日・昨日の run-daily.yml の定期実行に、終わった取得のジョブが無い）
- 「記事」シートの確かめ（「表示」が空）: 取得できず（今日・昨日の run-daily.yml の定期実行に、終わった取得のジョブが無い）
- /live の掲載の保留: 4件（2026-12-22 の時点） https://github.com/retroeater/mj/issues/691
- ログの毎日確かめる投稿: 10件（2026-12-22 の時点） https://github.com/retroeater/mj/issues/679
- 予定表の「掲載」が空: 取得できず（今日・昨日の run-daily.yml の定期実行に、終わった取得のジョブが無い）

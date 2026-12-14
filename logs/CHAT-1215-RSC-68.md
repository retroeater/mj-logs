# CHAT-1215-RSC-68

- 着手日時: 2026-12-15
- 対象issue: #388（候補の調べもの）
- ブランチ: work/1215-rsc（ログと決定。origin/cloudflare から作った）、work/1214-rsc-prof（調べのコード。マージしない）
- 着手時HEAD: 5c040e8ddd

## 指示

【Claude作成】Claude Code 向け指示：出演番組の候補119行（CHAT-1214-RSC-67）について、本人の出演・範囲に入るか・放送年を Claude API の Web 検索で確かめて一覧にする（一度きり、シートは読み書きしない、コードはマージしない）
Chat-Ref: CHAT-1215-RSC-68
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。調べのコードはマージしない〉
貼る時機: いつでも（2026-12-17 9:00 JST までに終える。11月分のクレジットがそこで失効する）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-rsc-prof の push と work/1215-rsc の作成・push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。調べのコードは未マージの work/1214-rsc-prof を続けて使う（RSC-67 で種別 R を 7a1e7f27b1 まで push 済み。リモートに無ければ止まる）。ログと決定は新しい work/1215-rsc を origin/cloudflare から作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: work/1215-rsc は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1214-rsc-prof はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1214-RSC-67 で集めた出演番組の候補119行（61人）は、モデルの答えのままで、出典を開いて確かめていない。映画の127作品を確かめたとき（CHAT-1213-RSC-54）と同じ形で、行ごとに本人の出演・範囲に入るか・放送年を確かめ、平野さんが採る行を決めやすくする。

### 決定（2026-12-15、平野さん）
- 出演番組の候補119行を、出典を開いて確かめる一回を回す（約 $3 の見込み）
- 範囲は CHAT-1214-RSC-67 の決定のまま（麻雀以外の番組で、テレビ〈地上波・BS・CS〉と配信のオリジナル番組。YouTube などの動画サイトの動画・麻雀の対局・解説・実況・講座の番組は入れない）

### 前提（チャット側。平野さんの決定ではない）
- 対象は下の119行（CHAT-1214-RSC-67 のログの表から、チャット側が写した。番号は振り直した。引用文の列は省いた）。シートは読まず、この表を入力にする（どのシートにも書かない）
- 調べ方: 種別 R と同じブランチに一度きりの種別を足す（記号は使われていない次の英大文字）。設定は RSC-54 の確かめと同じ（モデル claude-haiku-5-5・`max_uses` 2・ryoei.pro を `blocked_domains`・キー ANTHROPIC_API_KEY_ONEOFF。違えば実物をログに書く）。1行1回の問い合わせ。返させるもの: 本人（日本プロ麻雀連盟の麻雀プロ）が出演したか（はい・いいえ・不明）と出演の形／番組の種類（ドラマ・バラエティ・ドキュメンタリー・情報・クイズ・麻雀の番組・パチンコ等の遊技の番組・その他）／局・配信（テレビ・配信オリジナル・YouTube 等の動画・ラジオ）／放送年（分かれば年月日）／根拠（短く）／出典 URL
- 推奨はコードで決める（チャット側の案）: 出演が「はい」かつ、種類が麻雀の番組でなく、局・配信がテレビか配信オリジナル → Y。出演が「いいえ」、または麻雀の番組、または YouTube 等の動画・ラジオ → N。それ以外 → 要確認。パチンコ・パチスロ等の遊技の番組は、範囲の決定に無いので要確認にする
- 同じ人・同じ番組の行が2つ以上あれば、推奨の列に「重なり（#n と同じ）」と添える
- 費用の見込み: 1行 $0.02〜0.03（RSC-54 は127行 $3.20）で、119行で約 $3。合計の上限は $8。1回 $5 までで、待機の上限15分（CLAUDE.md）に収まる件数（70〜90件）ずつ分けて回す
- ワークスペース ryoei-pro-oneoff の上限は $160。今月の残りは約 $37（チャット側の見積もり。Console は見ていない（要確認））

## 手順
1. 種別を足し、テストを通し、新しい文脈のサブエージェントにレビューさせる（収束は docs/notes/self-review.md のとおり）。まず3行（#1・下の表で同名の可能性に ○ のある行の先頭・範囲の外の可能性がある行〈「麻雀」「パチンコ」の語を含む行〉の先頭）で回し、答えの形をログに書く。利用の上限・クレジット不足のエラーが返ったら、応答の本文を書いて止まる（ほかのキーは試さない）
2. 残りを回し、このログの `## 経過` に次を書く:
   - 回ごとの run の番号・件数・実額・所要時間、合計の実額と1行あたり
   - 推奨ごとの件数（Y・N・要確認）
   - 表（119行全件、下の表の順）: `#｜名前｜番組名｜本人の出演（はい・いいえ・不明〈出演の形〉）｜番組の種類｜局・配信｜放送年（調べた値）｜放送年（渡した値）｜推奨｜根拠（短く）｜出典 URL`
3. work/1215-rsc でこのログを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-15（CHAT-1215-RSC-68、出演番組の確かめ）」の節で書き、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。docs/notes/research-candidates.md の「種別」の表に、この種別の行（一度きり・コードは work/1214-rsc-prof に残してマージしていない）を足す。#388 に、件数と推奨ごとの件数と実額をコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- 合計の実額が $8 に届いた（そこまでの結果をログに書いて止まる。手順3は進めてよい）
- 手順1で止まるとき
- どのシートにも書く処理が動いた
- 未マージの work/ ブランチが `scripts/research_candidates.py` の同じ関数を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。work/1214-rsc-prof は除く。別の箇所なら止まらずログに書く）
- work/1215-rsc の差分が、このログ・docs/decisions/pros.md・docs/notes/research-candidates.md の外に出る
- docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（work/1215-rsc だけ。work/1214-rsc-prof はマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-RSC-68.md?v=<SHA> だけ）で書く

## 対象の119行（#｜名前｜番組名｜局・配信｜放送年（日）｜出演の形｜出典URL｜同名の可能性。CHAT-1214-RSC-67 のログの表から）
| # | 名前 | 番組名 | 局・配信 | 放送年（日） | 出演の形 | 出典URL | 同名の可能性 |
|---|---|---|---|---|---|---|---|
| 1 | 東克明 | 突破ファイル | 日本テレビ(NTV) |  | 再現ドラマ出演(美ら海水族館の職員役) | https://www.satellite-osaka.com/artists/azuma.html |  |
| 2 | 荒正義 | たけしの等々力ベース | BSフジ |  | ゲスト(麻雀対局のゲストとして招かれた) | https://note.com/kinmakuroki/n/n33e6bbfc0749 |  |
| 3 | 安藤りな | エハラマサヒロのパチバラ7 | エンタメ～テレ（スカパー！） |  | レギュラー（パチンコ・パチスロ番組のレギュラーオーディション優勝後に出演） | https://www.skyperfectv.co.jp/program/search/cast/?actorId=TR690615953783 |  |
| 4 | 石井良樹 | Nスタやまがた（特集） | 山形放送(TUY) | 2022 | 特集の取材対象（王位獲得後に特集で紹介された） | https://kinmaweb.jp/archives/183203 |  |
| 5 | 和泉由希子 | 不機嫌なジーン 第3話 | フジテレビ | 2005-01-31 | 出演（ドラマ。役名は出典に記載なし） | https://ja.wikipedia.org/wiki/%E5%92%8C%E6%B3%89%E7%94%B1%E5%B8%8C%E5%AD%90 |  |
| 6 | 和泉由希子 | あいのり | フジテレビ | 2006 | 出演者（恋愛バラエティ。2006年に「和泉」のニックネームで約5か月出演） | https://note.com/kinma/n/n4d0aa724d2ca |  |
| 7 | 和泉由希子 | あいのり | フジテレビ | 2007 | 出演（Wikipedia の出演一覧では 2006年1月〜6月、2007年12月11日の放送と記載） | https://ja.wikipedia.org/wiki/%E5%92%8C%E6%B3%89%E7%94%B1%E5%B8%8C%E5%AD%90 |  |
| 8 | 和泉由希子 | アイドリング!!! | フジテレビ（721・739） | 2007 | 「マニアイドル」で麻雀の講師として出演。2007年7月28日深夜のスペシャルでは解説者として出演 | https://ja.wikipedia.org/wiki/%E5%92%8C%E6%B3%89%E7%94%B1%E5%B8%8C%E5%AD%90 |  |
| 9 | 伊藤俊介 | 第31回高校生クイズ | 日本テレビ |  | 出場者(本人のプロフィールによる自己申告) | https://x.com/s_tachyon |  |
| 10 | 伊藤直輝 | 日ビ 全力取材!JRのウラ側【新幹線から指令室まで激レア(秘)映像大公開】 | テレビ東京 | 2024-08-04 | 出演(詳細な役割は未確認) | https://www.oricon.co.jp/prof/437689/tv/ | ○ |
| 11 | 梅中悠介 | デイリーニュース（J:COM東葛・葛飾） | J:COM東葛・葛飾 |  | キャスター | https://www.joystaff.jp/talent/195/ |  |
| 12 | 梅中悠介 | TOKYOほっと情報 | TX（テレビ埼玉・東京など） |  | ナレーション | https://www.joystaff.jp/talent/195/ |  |
| 13 | 梅中悠介 | NEWS930 | TVS（テレビ埼玉） |  | キャスター | https://www.joystaff.jp/talent/195/ |  |
| 14 | 梅中悠介 | ミルリッチ | TBS |  | 司会（EX企画コーナー内） | https://www.joystaff.jp/talent/195/ |  |
| 15 | 梅中悠介 | 宝くじドカーンと8000万円スペシャル～富山版～ | BBT（ケーブルテレビ・富山） |  | 進行 | https://www.joystaff.jp/talent/195/ |  |
| 16 | 襟川麻衣子 | 見て！聞いて！得するテレビ「う・ら・ら」（C.C.9ケーブルテレビ・栃木版） | C.C.9ケーブルテレビ |  | リポーター(レギュラー) | https://ja.wikipedia.org/wiki/%E8%A5%9F%E5%B7%9D%E9%BA%BB%E8%A1%A3%E5%AD%90 |  |
| 17 | 襟川麻衣子 | 芸能人が本気で考えた!ドッキリGP | 不明(出典では放送局未確認) |  | ナレーション(出典の記載。別の箇所では「バンジーロワイヤル」等のゲームマスターとも記載) | https://pedia.3rd-in.co.jp/wiki/%E8%A5%9F%E5%B7%9D%E9%BA%BB%E8%A1%A3%E5%AD%90 |  |
| 18 | 岡田紗佳 | もしかして、スト6やってます？ | ABEMA | 2024-12-25 | ゲスト出演 | https://news.biglobe.ne.jp/entertainment/1226/abt_241226_0987929073.html |  |
| 19 | 小笠原奈央 | あいのり | フジテレビ系 |  | 出演者(大学在学中に参加。麻雀を始める前) | https://data.northitalia.com/drama/20231020s00041000195000c-72991/ |  |
| 20 | 沖ヒカル | パチドルクエスト season2 / season3 | スカパー!(V☆パラダイス) | 2017 | 出演(木村魚拓・夏目花実と共演の育成バラエティ) | https://www.skyperfectv.co.jp/program/search/cast/?aid=303397 |  |
| 21 | 沖ヒカル | NEWニューヨーク | テレビ朝日 | 2022-09-07 | ゲスト(マヂラブ村上の披露宴リハーサル企画に出演、余興でネタも披露) | https://g-journal.jp/2022/09/post_316354.html |  |
| 22 | 沖ヒカル | あずぱち!～吾妻橋ぱちプロダクション外伝～ | スカパー!(V☆パラダイス) | 2023 | 出演(パチンコ業界の実戦バラエティ、岡野陽一と共演) | https://www.skyperfectv.co.jp/program/search/cast/?aid=303397 |  |
| 23 | 小車祥 | ドォーモ | 地元テレビ（福岡のテレビ局・局名は未確認） |  | レギュラーのリポーター（本人のブログでは、地元テレビのレポーターを務めた経緯が書かれている。番組内で矢沢永吉氏と対談したとも書かれている） | https://note.com/minicar/n/ndaf377e52065 |  |
| 24 | 加藤貴一 | ハモネプ | フジテレビ(局名は出典に明記なし) | 2014 | 出場者(アカペラグループの一員として出場) | https://x.com/katohito58 |  |
| 25 | 川上レイ | じゃん旅 ～麻雀しながら旅しよう～ | CS（スカパー!の番組表に掲載。放送局名は掲載ページに明記なし） | 2026 | 出演（若手女流プロ4名のうちの1人として温泉旅行に参加） | https://www.skyperfectv.co.jp/program/search/cast/?actorId=TR699347536591 |  |
| 26 | ガース | SmaSTATION!!（「ベラベラステーション」コーナー） | テレビ朝日 |  | コーナー出演(ゲスト) | https://ja.wikipedia.org/wiki/%E3%82%AC%E3%83%BC%E3%82%B9_(%E9%9B%80%E5%A3%AB) |  |
| 27 | 木下遥 | イチモニ! | 北海道テレビ放送 | 2019-2021 | お天気キャスター（2019年4月〜2021年9月） | https://ja.wikipedia.org/wiki/%E6%9C%A8%E4%B8%8B%E9%81%A5 |  |
| 28 | 木下遥 | じゃん旅 ～麻雀しながら旅しよう～ | メ～テレNEXT（スカパー！CS301） |  | 出演（日本プロ麻雀連盟の女流プロ4名の1人） | https://tv.apple.com/jp/show/%E3%81%97%E3%82%83%E3%82%93%E6%97%85-%E9%BA%BB%E9%9B%80%E3%81%97%E3%81%AA%E3%81%8B%E3%82%89%E6%97%85%E3%81%97%E3%82%88%E3%81%86/umc.cmc.delpo3d5bd303a7yv5eadwv?l=en |  |
| 29 | 木下遥 | ブラキタ | 北海道放送 |  | 出演（番組内容・役割は出典に記載なし） | https://ja.wikipedia.org/wiki/%E6%9C%A8%E4%B8%8B%E9%81%A5 |  |
| 30 | 木下遥 | ぷりっぷり | 北海道テレビ放送 |  | 出演（番組内容・役割は出典に記載なし） | https://ja.wikipedia.org/wiki/%E6%9C%A8%E4%B8%8B%E9%81%A5 |  |
| 31 | 客野直 | アカギ | BSスカパー系（出典では『BSスカパ…』と途中まで表示） | 2015-07-17 | 出演（第10話の出演者として「客野 直」と記載） | http://www.tvdrama-db.com/name/p/type-CAST=keyex-%E5%AE%A2%E9%87%8E%E3%80%80%E3%80%80%E7%9B%B4 | ○ |
| 32 | 黒沢咲 | 王様のブランチ | TBS | 2022-03-12 | 出演(役割の記載なし) | https://ja.wikipedia.org/wiki/%E9%BB%92%E6%B2%A2%E5%92%B2 |  |
| 33 | こうちゃん | ジャンオニ!!! | フジテレビ | 2026-11-21 | 出演(HIKAKINさん率いる頭脳派チームの一員) | https://shigeyuki.net/information/?p=5555 |  |
| 34 | 駒田真子 | 爆報THEフライデー | 未確認(出典に放送局の記載なし) |  | ゲスト(父の駒田徳広さんと親子で出演) | https://chops.chips.jp/komadanorihiro-mako-8148 |  |
| 35 | 近藤廉 | ミリオンジョー | テレビ東京 | 2019 | 出演(萩原聖人演じる寺師の部下役) | https://mj-dragon.com/special/kondoren-pro.html |  |
| 36 | 近藤廉 | 逃亡医F | 日本テレビ | 2022 | 出演(救急隊員役と本人が説明) | https://mj-dragon.com/special/kondoren-pro.html |  |
| 37 | 近藤廉 | 天 赤木しげる葬式編 |  |  | 出演(アマチュア雀士役、麻雀の決勝卓シーン) | https://mj-dragon.com/kigyo/kondoren.html |  |
| 38 | 西城凛 | 甘王の共感スクール | テレビ朝日 |  | 出演作品として掲載(エージェンシーの主な出演作品一覧) | https://e-h-a.tv/model/saijorin/ |  |
| 39 | 西城凛 | 中居正広の金曜日のスマたちへ | TBS |  | 出演作品として掲載(エージェンシーの主な出演作品一覧) | https://e-h-a.tv/model/saijorin/ |  |
| 40 | 西城凛 | ジェネレーション天国 | フジテレビ |  | 出演作品として掲載(エージェンシーの主な出演作品一覧) | https://e-h-a.tv/model/saijorin/ |  |
| 41 | 桜川姫子 | ザ・ノンフィクション | フジテレビ | 2018-09-30 | ドキュメンタリーの被写体(西嶋ゆかりプロとの密着取材) | https://jan39.com/news/9077/ |  |
| 42 | 佐々木寿人 | アメトーーク!『プロ麻雀・Mリーグ芸人』 | テレビ朝日 | 2023-01-12 | ゲスト | https://ja.wikipedia.org/wiki/%E4%BD%90%E3%80%85%E6%9C%A8%E5%AF%BF%E4%BA%BA |  |
| 43 | 佐々木寿人 | ラヴィット！（企画「麻雀一局だけなら俺が世界一強い！」） | TBS | 2024-07-10 | 生出演（企画の参加者としてプロ雀士が出演） | https://note.com/kotetsu_oosaka/n/nec7d565bdc9e |  |
| 44 | 佐藤あいり | 中学生日記 | NHK |  | 出演(学生時代、主役経験あり) | https://ja.wikipedia.org/wiki/%E4%BD%90%E8%97%A4%E3%81%82%E3%81%84%E3%82%8A_(%E9%9B%80%E5%A3%AB) |  |
| 45 | 猿川真寿 | 天 天和通りの快男児 | テレビ東京（ドラマパラビ・Paravi配信） | 2018-10-03 | 出演（第2話〜第4話に登場） | https://majandofu.com/sarukawa-masatoshi |  |
| 46 | 猿川真寿 | 朝メシまで。 | テレビ朝日 | 2025-06-11 | 一般客として出演（ロケ中に取材された親子の父親役ではなく、店内で食事する一般客として映り込み） | https://encount.press/archives/809818/ |  |
| 47 | 篠原冴美 | お願い!ランキング 2部 | テレビ朝日 | 2016-12-02 | ゲスト出演 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E |  |
| 48 | 篠原冴美 | パチFUN! | TOKYO MX・テレビ埼玉・チバテレ・サンテレビ・テレビ愛知 | 2017-02-24 | レギュラー出演 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E |  |
| 49 | 篠原冴美 | 真夜中ゲームアイドル部 | チバテレビ | 2018-01-27 | 出演 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E |  |
| 50 | 篠原冴美 | 世界で一番怖い授業"閲覧注意" | Amazonプライム・ビデオチャンネル | 2018-06-16 | 出演 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E |  |
| 51 | 篠原冴美 | 一夜づけ | テレビ東京 | 2018-07-11 | 出演 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E |  |
| 52 | 篠原冴美 | BS12ポーカー オールイン | BS12 | 2023-02 | 出演・優勝 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E |  |
| 53 | 篠原冴美 | 有吉反省会 | 日本テレビ |  | 出演 | https://cloudcasting.jp/profile/NDY1ODI8f2f |  |
| 54 | 篠原冴美 | 中居くん決めて！ | TBS |  | 出演 | https://cloudcasting.jp/profile/NDY1ODI8f2f |  |
| 55 | 篠原冴美 | ニノさん | 日本テレビ |  | 出演 | https://cloudcasting.jp/profile/NDY1ODI8f2f |  |
| 56 | 篠原冴美 | 踊る!さんま御殿!! | 日本テレビ |  | 出演 | https://cloudcasting.jp/profile/NDY1ODI8f2f |  |
| 57 | 篠原冴美 | おねだりマスカットSP! | TOKYO MX |  | 出演 | https://cloudcasting.jp/profile/NDY1ODI8f2f |  |
| 58 | 篠原冴美 | じゃん旅 ～麻雀しながら旅しよう～ | メ～テレNEXT（CS301）／エンタメ～テレ |  | 出演（女流プロ4名の温泉旅行企画） | https://www.skyperfectv.co.jp/program/search/cast/?actorId=TR690167703629 |  |
| 59 | 白鳥翔 | ABEMA 中継(ワールドシリーズ・オブ・ポーカー2026 生中継) | ABEMA | 2026 | ゲスト出演(ポーカー世界大会の生中継に解説・ゲストとして出演) | https://news.yahoo.co.jp/articles/12b245ebbaa7605b5692034eef032bee23465f45 |  |
| 60 | 白銀紗希 | パチスロ常勝理論！ | MONDO TV |  | ゲスト（#448に出演） | https://www.discoveryjapan.jp/mondotv/3f45trsxx/ |  |
| 61 | ジェン | 恋のから騒ぎ | 日本テレビ | 2004 | 出演(役割は未確認) | https://www.junglecity.com/people/hottalk/interview-jenn/ |  |
| 62 | ジェン | SmaStation | 未確認 | 2004-2005 | 出演(役割は未確認) | https://ja.wikipedia.org/wiki/%E3%82%B8%E3%82%A7%E3%83%B3_(%E3%83%97%E3%83%AD%E9%9B%80%E5%A3%AB) | ○ |
| 63 | ジェン | アイチテル | 未確認 | 2006 | 出演(役割は未確認) | https://ja.wikipedia.org/wiki/%E3%82%B8%E3%82%A7%E3%83%B3_(%E3%83%97%E3%83%AD%E9%9B%80%E5%A3%AB) | ○ |
| 64 | 菅原千瑛 | KO麻雀 | 不明 | 2014 | 出演(麻雀バラエティ番組) | https://majandofu.com/sugawara-hiroe |  |
| 65 | 杉浦まゆ | パチスロ常勝理論 | MONDO21（MONDO TV） | 2022-06-26 | ゲスト（パチスロ攻略番組の若手女流雀士ゲスト） | https://ja.wikipedia.org/wiki/%E6%9D%89%E6%B5%A6%E3%81%BE%E3%82%86 |  |
| 66 | 杉浦幸 | 有吉反省会 | 不明(出典に局名の記載なし) | 2014-03-23 | ゲスト(プロ雀士になったことを公開・反省する内容) | https://jyannsi.com/archives/437 |  |
| 67 | 鈴木大介 | 将棋フォーカス「プロ棋士・プロ麻雀士 二刀流・鈴木大介九段」 | NHK教育テレビ | 2024-12-22 | 被写体(本人が語る特集回) | https://www.web.nhk/tv/an/shogi/pl/series-tep-JV8MQK55Q4/ep/KV6W1LLP99 |  |
| 68 | 鈴木大介 | 鈴木大介の将棋講座(第25、26回) | スカパー!(CS・囲碁将棋系チャンネル) |  | 講師(レギュラー形式の将棋講座) | https://www.skyperfectv.co.jp/program/search/cast/?actorId=TR391874075239 |  |
| 69 | 瀬戸熊直樹 | ドラマ『天 天和通りの快男児』 | テレビ東京（ドラマパラビ）・Paraviで配信 | 2018-10-03 | 出演(第1話から登場。ドラマ出演は初挑戦) | https://www.oricon.co.jp/news/2119984/full/ |  |
| 70 | 高宮まり | 女神降臨（#78） | MONDO TV（CS） | 2013-09-13 | ゲスト（グラビア番組への出演） | https://mj-news.net/news/20130912280 |  |
| 71 | 滝沢和典 | いねむり先生 | テレビ朝日（ドラマスペシャル） | 2013-09-15 | 闘牌監修（出演ではなく監修としての参加） | https://ja.wikipedia.org/wiki/%E6%BB%9D%E6%B2%A2%E5%92%8C%E5%85%B8 |  |
| 72 | 滝沢和典 | 天 赤木しげる葬式編 | テレビ東京（BSテレ東で2020-01-02にも放送） | 2019-12-29 | 雀士・滝沢 役（出演） | https://ja.wikipedia.org/wiki/%E6%BB%9D%E6%B2%A2%E5%92%8C%E5%85%B8 |  |
| 73 | 瀧原光 | イチモニ！（イチモニ！ファミリー） | HTB北海道テレビ |  | 出演者(「イチモニ！ファミリー」コーナーに登場) | https://www.htb.co.jp/ichimoni/family/takiharahikaru.html |  |
| 74 | 武田雛歩 | 美少女クエスト | フジテレビ | 2018-06-07 | 出演(出演回は2018年6月14日の放送も含む) | https://ja.wikipedia.org/wiki/%E6%AD%A6%E7%94%B0%E9%9B%9B%E6%AD%A9 |  |
| 75 | 武田雛歩 | ひなほのトップ目とったんで! | TBSチャンネル1 | 2019-09-22 | 出演(番組名の一部に本人名あり) | https://ja.wikipedia.org/wiki/%E6%AD%A6%E7%94%B0%E9%9B%9B%E6%AD%A9 |  |
| 76 | 武田雛歩 | 芸能人が本気で考えた！ドッキリGP | フジテレビ | 2020-02-29 | 出演(たけやま3.5のメンバーとして) | https://ja.wikipedia.org/wiki/%E3%81%9F%E3%81%91%E3%82%84%E3%81%BE3.5 |  |
| 77 | 武田雛歩 | たけやま3.5 雛歩の紙散歩 | 南海放送(地方局) | 2022-07-06 | 出演(番組名に本人名あり。放送期間 2022年7月6日〜2025年3月26日) | https://ja.wikipedia.org/wiki/%E6%AD%A6%E7%94%B0%E9%9B%9B%E6%AD%A9 |  |
| 78 | 武田雛歩 | 所さん！事件ですよ | NHK | 2024-08-31 | ゲスト | https://thetv.jp/person/2000033567/ |  |
| 79 | 田中健渡 | 東京去る人、来る人 | BSフジ | 2025-03-22 | 密着取材の被写体(本人が大阪から東京へ引っ越す様子が放送) | https://x.com/kento_ryanso |  |
| 80 | 伊達朱里紗 | 坂上忍の勝たせてあげたいTV | 日本テレビ | 2023-07-16 | ナレーション | https://ja.wikipedia.org/wiki/%E4%BC%8A%E9%81%94%E6%9C%B1%E9%87%8C%E7%B4%97 |  |
| 81 | 伊達朱里紗 | 世界まる見え!テレビ特捜部 | 日本テレビ | 2024-06-24 | 出演回あり(番組の出演作品として掲載) | https://thetv.jp/person/1000093195/ |  |
| 82 | 辻本一樹 | めざましテレビ | フジテレビ | 2021-04-14 | テレビ番組で紹介された（出演形態は不明） | https://kakaku.com/tv/search/keyword=%E8%BE%BB%E6%9C%AC%E4%B8%80%E6%A8%B9/ |  |
| 83 | 東城りお | 麻雀女子会 | カンテレ(TVer で配信) |  | 出演者(プロ雀士として掲載。エピソードは熱海温泉編・箱根温泉編) | https://tver.jp/talents/t04d598 |  |
| 84 | 部谷幸則 | 麻雀プロ歌の祭典 Mリーガー軍vs歌うまプロ雀士軍 カラオケガチ対決! | テレビ朝日 |  | 構成およびMC | https://ja.wikipedia.org/wiki/%E3%83%91%E3%82%B8%E3%83%A3%E3%83%9E%E3%81%A8%E3%82%8A%E3%82%84 |  |
| 85 | 内藤正樹 | 水曜日のダウンタウン | TBS |  | 出演（お笑いコンビ「ブラックパイナーSOS」の内藤として） | https://trend-at-tv.com/word/116099 |  |
| 86 | 内藤正樹 | THE夜もヒッパレ | 日本テレビ |  | 出演（ブラックパイナーSOSの内藤として） | https://wikiwand.com/ja/articles/%E3%83%96%E3%83%A9%E3%83%83%E3%82%AF%E3%83%91%E3%82%A4%E3%83%8A%E3%83%BCSOS |  |
| 87 | 内藤正樹 | ヤンチャ黙示録 | テレビ東京 |  | 出演（ブラックパイナーSOSの内藤として） | https://wikiwand.com/ja/articles/%E3%83%96%E3%83%A9%E3%83%83%E3%82%AF%E3%83%91%E3%82%A4%E3%83%8A%E3%83%BCSOS |  |
| 88 | 内藤正樹 | 夢のトカチン王国 | テレビ東京 |  | 出演（ブラックパイナーSOSの内藤として） | https://wikiwand.com/ja/articles/%E3%83%96%E3%83%A9%E3%83%83%E3%82%AF%E3%83%91%E3%82%A4%E3%83%8A%E3%83%BCSOS |  |
| 89 | 内藤正樹 | 志村けんのだいじょうぶだぁ | フジテレビ |  | 出演（ブラックパイナーSOSの内藤として） | https://wikiwand.com/ja/articles/%E3%83%96%E3%83%A9%E3%83%83%E3%82%AF%E3%83%91%E3%82%A4%E3%83%8A%E3%83%BCSOS |  |
| 90 | 内藤正樹 | 年中夢中コンビニ宴ス | テレビ朝日 |  | 出演（ブラックパイナーSOSの内藤として） | https://wikiwand.com/ja/articles/%E3%83%96%E3%83%A9%E3%83%83%E3%82%AF%E3%83%91%E3%82%A4%E3%83%8A%E3%83%BCSOS |  |
| 91 | 中嶋野乃 | ザ！世界仰天ニュース | 日本テレビ | 2022 | ドラマパートへの出演(詳細不明) | https://eggstar.info/talent/%E4%B8%AD%E5%B6%8B%E9%87%8E%E4%B9%83/ |  |
| 92 | 中嶋野乃 | NHK逆転人生 | NHK |  | 出演(役名の詳細は不明。経歴に「受付EX」「先生EX」と記載) | https://eggstar.info/talent/%E4%B8%AD%E5%B6%8B%E9%87%8E%E4%B9%83/ |  |
| 93 | 中嶋野乃 | おかしな刑事 | テレビ朝日 |  | スペシャルドラマ出演(団子屋店員役、19・20話) | https://eggstar.info/talent/%E4%B8%AD%E5%B6%8B%E9%87%8E%E4%B9%83/ |  |
| 94 | 中田花奈 | 東京アイドル戦線 | テレビ東京 | 2017-07-06 | 出演(出演の形の詳細は不明) | https://www.wikiwand.com/ja/%E4%B8%AD%E7%94%B0%E8%8A%B1%E5%A5%88 |  |
| 95 | 中田花奈 | カンニング竹山のイチバン研究所 | TOKYO MX | 2021-04-24 | 出演(出演の形の詳細は不明) | https://en.wikiwand.com/ja/%E4%B8%AD%E7%94%B0%E8%8A%B1%E5%A5%88 |  |
| 96 | 中田花奈 | ぐるり東京 江戸散歩 | TOKYO MX | 2022-04-02 | 出演(出演の形の詳細は不明) | https://www.wikiwand.com/ja/%E4%B8%AD%E7%94%B0%E8%8A%B1%E5%A5%88 |  |
| 97 | 中田花奈 | グッド!モーニング | テレビ朝日系 | 2024 | 出演(出演の形の詳細は不明) | https://www.oricon.co.jp/prof/617598/tv/ |  |
| 98 | 中田花奈 | クイズ多い方が勝ち！ | 日本テレビ系 | 2024-04-26 | 出演(ゲストの可能性が高いが、出演の形は不明) | https://kananakada.jp/s/m17/news/list?ima=5401&page=5 |  |
| 99 | 中村優花 | やんごとなき一族 | フジテレビ | 2022-04-21 | 出演（使用人役） | https://www.weblio.jp/content/%E4%B8%AD%E6%9D%91%E5%84%AA%E8%8A%B1+(%E3%83%95%E3%83%AA%E3%83%BC%E3%82%A2%E3%83%8A%E3%82%A6%E3%83%B3%E3%82%B5%E3%83%BC) |  |
| 100 | 二階堂亜樹 | グッドルッキンクラブ | 日本テレビ系列 | 2007-02-17 | 出演(詳細不明。番組の種類・出演形式は未確認) | https://www.oricon.co.jp/prof/504082/tv/p/2/ |  |
| 101 | 二階堂瑠美 | タモリ倶楽部 二階堂姉妹に挑戦！われめDEスッポンポン | テレビ朝日 | 2000-02-08 | ゲスト(二階堂姉妹として出演) | https://ja.wikipedia.org/wiki/%E4%BA%8C%E9%9A%8E%E5%A0%82%E7%91%A0%E7%BE%8E |  |
| 102 | 二階堂瑠美 | SHOW激!今夜もドル箱【二階堂瑠美・二階堂亜樹】 | テレビ東京 | 2024-10-01 | ゲスト(姉妹で出演、パチンコ・スロット企画) | https://www.tv-tokyo.co.jp/broad_tvtokyo/program/detail/202410/17615_202410012500.html |  |
| 103 | 西嶋ゆかり | ザ・ノンフィクション「何故 わかってくれないの…」 | フジテレビ | 2018-09-30 | ドキュメンタリーの被写体(桜川姫子プロと2人で特集) | https://jan39.com/news/9077/ |  |
| 104 | 萩原聖人 | 二軒目どうする？〜ツマミのハナシ〜 | テレビ東京 | 2025 | ゲスト出演(深夜放送、麻雀について語る) | https://news.livedoor.com/article/detail/30054479/ |  |
| 105 | 林美沙希 | EXITのモータースポーツ応援宣言 | テレビ朝日 | 2023-09-07 | 出演（出演番組一覧に掲載。役割は不明） | https://www.tv-ranking.com/detail/37585/ |  |
| 106 | 林美沙希 | テレメンタリー2023 | テレビ朝日 | 2023-11-25 | 出演（出演番組一覧に掲載。役割は不明） | https://www.tv-ranking.com/detail/37585/ |  |
| 107 | 林美沙希 | 激レアさんを連れてきた。 | テレビ朝日 | 2024 | 出演（出演番組一覧に掲載。役割は不明） | https://www.tv-ranking.com/detail/37585/ |  |
| 108 | 林美沙希 | 有働由美子の健康案内人! | テレビ朝日 | 2026 | ナレーション | https://www.wikiwand.com/ja/%E6%9E%97%E7%BE%8E%E6%B2%99%E5%B8%8C |  |
| 109 | 林美沙希 | 大下容子ワイド！スクランブル | テレビ朝日 |  | 出演中（アナウンサー） | https://www.wikiwand.com/ja/%E6%9E%97%E7%BE%8E%E6%B2%99%E5%B8%8C |  |
| 110 | 林美沙希 | 報道ステーション | テレビ朝日 |  | キャスター（出演経歴。気象キャスターを務めたと記載） | https://renote.net/articles/91239 |  |
| 111 | 林美沙希 | スーパーJチャンネル | テレビ朝日 |  | メインキャスターを歴任（出演経歴） | https://renote.net/articles/91239 |  |
| 112 | 日吉辰哉 | アメトーーク！（『プロ麻雀・Mリーグ芸人』回） | テレビ朝日 | 2023-01-12 | Mリーグ公式実況としてゲスト出演(雛壇メンバーとMリーガーによる1局の対戦を実況) | https://m-league.jp/news202212191000/ |  |
| 113 | 藤崎智 | ABEMA「熱闘！Mリーグ」(特集) | ABEMA |  | 特集の対象(出演) | https://mj-news.net/column/20210630161969 |  |
| 114 | ポロリ | パチスロ常勝理論！（プレイバック2024 パチスロ常勝理論！） | MONDO TV（スカパー!） | 2024 | レギュラー出演（メインを務めるパチスロ実戦番組。ポロリが看板出演者） | https://www.discoveryjapan.jp/mondotv/3f45trsxx/ |  |
| 115 | 松岡千晶 | 新婚さんいらっしゃい！ | 地上波(放送局は出典に記載なし) | 2023-04-23 | ゲスト(夫の多賀徳仁プロと夫婦で出演) | https://kinmaweb.jp/archives/194334 |  |
| 116 | 宮内こずえ | 妻にはショナイで！「麻雀でキメたい！」編 | CSチャンネル日テレプラス（日テレプラス ドラマ・アニメ・スポーツ） | 2016 | ゲスト（麻雀の魅力を紹介する回に出演） | https://talent-dictionary.com/%E5%AE%AE%E5%86%85%E3%81%93%E3%81%9A%E3%81%88 |  |
| 117 | 吉田幸雄 | NHKニュース おはよう日本 | NHK | 2025-11-21 | 出演(役割不明) | https://www.oricon.co.jp/prof/713325/ | ○ |
| 118 | 吉田幸雄 | 秘密のケンミンSHOW極 | 日本テレビ | 2026-02-12 | 出演(役割不明) | https://www.oricon.co.jp/prof/713325/ | ○ |
| 119 | 和久津晶 | 有吉反省会 | 日本テレビ | 2016-10-01 | ゲスト出演 | https://jan39.com/news/3277/ |  |

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a076c240）: https://github.com/retroeater/mj-logs/tree/main/guide/a076c240

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/784153b4.md

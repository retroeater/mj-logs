# CHAT-1211-RSC-45

- 着手日時: 2026-12-11
- 対象issue: なし（指示文に issue の指定なし）
- ブランチ: work/1209-rsc（映画の種別と実行。最後に削除）・work/1211-rsc-log（ログと決定）
- 着手時HEAD: bf6af4d6af（work/1209-rsc）

## 指示

【Claude作成】Claude Code 向け指示：萩原聖人の出演映画78件の楽天 DVD（ジャケット・発売日・JAN）と TMDb の ID を引いて一覧にし、決定を記録し、一度きりの作業ブランチと止まった run を片付ける
Chat-Ref: CHAT-1211-RSC-45
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい（ログ・決定の記録・CHAT-1211-RSC-44 のログの状態の直しだけを work/1211-rsc-log から入れる。work/1209-rsc のコードはマージしない）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-rsc と work/1211-rsc-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。あわせて、手順4の work/1209-rsc のリモートからの削除と、run 47899610594 の取り消しも許可している。
作業ブランチ: クラウドセッションで実行する。未マージの work/1209-rsc を続けて使う（調べものを research-candidates.yml から作業ブランチで起動できる形が残っているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽でも、CHAT-1211-RSC-42〜44 と同じ理由で取り込まなくてよい。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。ログ・決定を入れる work/1211-rsc-log は、マージ済みなら origin/cloudflare から作り直す（手順は同じ節。`checkout -B` は使わない）
作業ブランチの片付け: work/1211-rsc-log は削除しない（マージ済みなら cleanup-branches.yml が消す）。work/1209-rsc は手順4のとおり削除する
取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
「映画」シートに萩原聖人の出演映画を入れるため、下の78件について楽天ブックスの DVD・Blu-ray（ジャケット・発売日・JAN・商品ページ）と、Wikidata の TMDb の ID を引いてこのログに表で書く。平野さんがそれを見てシートに入れる。あわせて今日の決定を記録し、一度きりの作業ブランチ work/1209-rsc と止まったままの run を片付ける。

### 決定（2026-12-11、平野さん）
- 「映画」シートに入れる範囲は、劇場公開の映画と配信オリジナル（Netflix・Amazon など）。テレビ番組（ドラマ・バラエティ）と、声だけの出演（アニメ映画の声・洋画の吹き替え）は入れない
- Wikidata で日本語名が一致した松本大（「放課後ミッドナイターズ」「人造人間ハカイダー」）・犬飼直紀（「14の夜」）・山本涼介（「好きっていいなよ。」）の4作品は、どれも連盟プロとは別人なので入れない
- 萩原聖人の映画は、Wikidata の22件（CHAT-1211-RSC-43）に、クランクイン!の出演映画の一覧から Wikidata に無い作品を足す。足す56件は、いったん全部「採用」とみなして調べを進める（最終の採否は平野さんがシートに入れるときに決める）
- 書籍: 萩原聖人・鈴木大介が著者・監修などで関わる本を「書籍」シートに入れた（CHAT-1211-RSC-42 の候補から平野さんが選んだもの）。「書籍」シートの「紙ASIN」「Kindle ASIN」の2列は使っていないので消した（生成はこの2列を読んでいない）
- 書籍の発売日は、書店（丸善ジュンク堂の商品ページ）や版元の情報を見て平野さんが決めて入れる（CHAT-1211-RSC-44 で、出版社のデータ〈openBD〉と国立国会図書館は年月までしか持っていなかった）。この調べのために国立国会図書館を引き直すことはしない
- 作業ブランチ work/1209-rsc（一度きりの調べものの種別 H〜K のコード）は、映画のジャケットを引き終えたら削除する。cloudflare で jobs の無いまま queued で止まっている「候補の調べもの」の run 47899610594 は取り消す

### 前提（チャット側。平野さんの決定ではない）
- 「映画」シートの見出しは今「原題｜タイトル｜登録名｜公開日｜URL｜表示｜備考」（2026-12-11 に平野さんが送った書き出し）。固有キーの TMDb の ID の列はまだ無い（CHAT-1211-RSC-43 の決定。列を足すかは後でチャット側が平野さんに聞く）。平野良栄の「マインドアスリート 彼らが挑む実験ドキュメンタリー」は平野さんが手で入れ済み。このシートを読み書きする処理は動かさない
- 調べ方の案: research_candidates.py に種別を足し、`gh workflow run research-candidates.yml --ref work/1209-rsc` で起動する（種別 H〜K と同じ置き方。題名は入力で渡し、どのシートも読み書きしない。Claude API は使わない）
  - 楽天: 楽天ブックス DVD・Blu-ray の検索 API（BooksDVD の Search。鍵・Origin・1秒1回の間・outOfStockFlag=1 は種別 H の楽天 CD と同じ扱い。要確認）を題名で引き、題名が一致する（表記ゆれ・副題・「〈2017年〉」などの年の注記は外して比べる）商品を全部書く。出演者の欄（artistName など）に「萩原聖人」があるかも書く
  - Wikidata: TMDb の ID（P4947）が空の行（下の表の23〜78）は、日本語のラベルが題名と一致する映画の項目を SPARQL で探し、Wikidata の ID・P4947・P577（公開日）・出演者（P161）に萩原聖人がいるかを書く（同名の別作品が混ざってよい。絞るのはチャット側と平野さん）
- 表のクランクイン!の公開日は2026-12-11 にチャット側が読んだまま。Wikidata の日付が「1月1日」の行は年しか分かっていない
- 楽天の画像は CHAT-1211-RSC-43 の決定のとおり、サイトで使う画像の出どころとして楽天だけを使う。配信だけの作品（例:「ボクたちはみんな大人になれなかった」は Netflix 映画）は楽天に無くてよい

## 手順
1. 上の前提（楽天の DVD の検索 API の名前・引き方・返る項目、Wikidata の引き方）を実物で確かめ、食い違えばログに書く（進められない食い違いなら止まる）。issue は変えない
2. 種別を足し（試験が通ること）、work/1209-rsc で起動する。run のログから次をこのログの `## 経過` に書く:
   - 楽天・Wikidata を引いた回数・エラーの数・楽天で1件以上当たった作品の数・TMDb の ID が分かった作品の数（数と作品の一覧）
   - 表（78件全件、下の表の順。1作品に楽天の商品が複数あれば行を分ける）: `#｜題名｜楽天の商品名｜JAN｜楽天の発売日｜種類（DVD/Blu-ray）｜出演者に萩原聖人｜画像URL｜商品ページURL｜TMDb の ID｜Wikidata の ID｜Wikidata の公開日`
3. work/1211-rsc-log を origin/cloudflare から作り、このログを work/1209-rsc から写し、上の「決定」を docs/decisions に書く（映画・書籍は docs/decisions/pros.md の CHAT-1211-RSC-43 の節の後に「## 2026-12-11（CHAT-1211-RSC-45）」で。今の内容を読み、矛盾して判断が要るときだけ止まる。同じ趣旨の記述は置き換え・拡張してよい）。あわせて、CHAT-1211-RSC-44 のログ（docs/logs/CHAT-1211-RSC-44.md）の `## 報告` の状態を「完了」に、「判断が必要なこと」を「なし（回答: 1 は引き直さない。発売日は丸善ジュンク堂・版元で平野さんが決めた。2 は CHAT-1211-RSC-45 で docs/decisions に記録した）」に直す。cloudflare へマージする
4. 片付け: (a) run 47899610594 が「候補の調べもの」（research-candidates.yml）の run で、今も jobs の無いまま queued であることを確かめて `gh run cancel` で取り消す（違えば取り消さずにログに書く）。(b) 手順2のコードと run の結果をログに書き、手順3のマージが済んだ後に、work/1209-rsc をリモートから削除する（`git push origin --delete work/1209-rsc`。削除の前に、最後のコミットの SHA と、cloudflare に無いコミットの一覧〈`git log --oneline origin/cloudflare..origin/work/1209-rsc`〉をログに書く。work/1115-rsc-autowrite など、ほかのブランチは触らない）

## 止まる条件
- 楽天・Wikidata が Actions から届かない・429 が続く（その時点までの結果をログに書いて止まる。手順3・4は進めてよい）
- どのシートにも書く処理が動いた
- work/1211-rsc-log の差分が、このログ・CHAT-1211-RSC-44 のログ・docs/decisions の外に出る
- docs/decisions の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
- run 47899610594 の取り消し・work/1209-rsc の削除・cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。拒否された操作だけ止め、ほかは進めてよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（work/1211-rsc-log だけ。work/1209-rsc はマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-RSC-45.md?v=<SHA> だけ）で書く

## 対象の78件（#｜題名｜公開日〈出どころのまま〉｜TMDb の ID｜Wikidata の ID｜出どころ）
| # | 題名 | 公開日 | TMDb の ID | Wikidata の ID | 出どころ |
|---|---|---|---|---|---|
| 1 | 海の沈黙 | 2024-11-22 | 1306337 | Q134988344 | Wikidata |
| 2 | 君は放課後インソムニア | 2023-06-23 | 1022042 | Q128115788 | Wikidata |
| 3 | 島守の塔 | 2022-01-01 | 983861 | Q97220429 | Wikidata |
| 4 | ボクたちはみんな大人になれなかった | 2021-01-01 | 785544 | Q109601808 | Wikidata |
| 5 | 恐怖人形 | 2019-11-15 | 695160 | Q73201043 | Wikidata |
| 6 | ナミヤ雑貨店の奇蹟 | 2017-01-01 | 477652 | Q42297305 | Wikidata |
| 7 | ペルソナ | 2008-01-01 | 210939 | Q11337497 | Wikidata |
| 8 | バッテリー | 2007-03-10 | 138107 | Q8914257 | Wikidata |
| 9 | この世の外へ クラブ進駐軍 | 2004-02-07 | 306987 | Q10314609 | Wikidata |
| 10 | 力道山 | 2004-01-01 | 209341 | Q491033 | Wikidata |
| 11 | 珈琲時光 | 2004-01-01 | 52512 | Q708210 | Wikidata |
| 12 | GO | 2001-10-20 | 37959 | Q379466 | Wikidata |
| 13 | 陰陽師 | 2001-10-06 | 21325 | Q4184393 | Wikidata |
| 14 | 光の雨 | 2001-01-01 | 353549 | Q11388258 | Wikidata |
| 15 | カオス | 2000-01-01 | 39983 | Q931337 | Wikidata |
| 16 | ドリーム・スタジアム | 1997-06-21 | 1021892 | Q109359479 | Wikidata |
| 17 | CURE | 1997-01-01 | 36095 | Q1144476 | Wikidata |
| 18 | ヒーローインタビュー | 1994-09-03 | 309033 | Q11330435 | Wikidata |
| 19 | 月はどっちに出ている | 1993-11-06 | 129700 | Q4729852 | Wikidata |
| 20 | 学校 | 1993-01-01 | 197139 | Q4655957 | Wikidata |
| 21 | 橋のない川 | 1992-05-23 | 374398 | Q7761033 | Wikidata |
| 22 | スパイスより愛を込めて。 |  |  | Q120333150 | Wikidata |
| 23 | 2126年、海の星をさがして | 2026年11月13日 |  |  | クランクイン! |
| 24 | 星の教室 | 2026年11月06日 |  |  | クランクイン! |
| 25 | ピリオド | 2026年10月23日 |  |  | クランクイン! |
| 26 | 月の犬 | 2026年04月24日 |  |  | クランクイン! |
| 27 | 君が最後に遺した歌 | 2026年03月20日 |  |  | クランクイン! |
| 28 | ハローマイフレンド | 2026年03月14日 |  |  | クランクイン! |
| 29 | 栄光のバックホーム | 2025年11月23日 |  |  | クランクイン! |
| 30 | By 6 am 夜が明ける前に | 2025年10月03日 |  |  | クランクイン! |
| 31 | 長崎―閃光の影で― | 2025年08月01日 |  |  | クランクイン! |
| 32 | 他人は地獄だ | 2024年11月15日 |  |  | クランクイン! |
| 33 | ブルー・ウインド・ブローズ | 2023年11月10日 |  |  | クランクイン! |
| 34 | 有り、触れた、未来 | 2023年03月10日 |  |  | クランクイン! |
| 35 | 餓鬼が笑う | 2022年12月24日 |  |  | クランクイン! |
| 36 | 今夜、世界からこの恋が消えても | 2022年7月29日 |  |  | クランクイン! |
| 37 | ひらいて | 2021年10月22日 |  |  | クランクイン! |
| 38 | 劇場版・打姫オバカミーコ | 2021年2月5日 |  |  | クランクイン! |
| 39 | リトル・サブカル・ウォーズ ～ヴィレヴァン！の逆襲～ | 2020年10月23日 |  |  | クランクイン! |
| 40 | Fukushima 50（フクシマフィフティ） | 2020年3月6日 |  |  | クランクイン! |
| 41 | 静かな雨 | 2020年2月7日 |  |  | クランクイン! |
| 42 | 劇場版 そして、生きる | 2019年9月27日 |  |  | クランクイン! |
| 43 | 乱反射 | 2019年9月21日 |  |  | クランクイン! |
| 44 | ハッピーアイランド | 2019年3月2日 |  |  | クランクイン! |
| 45 | こんな夜更けにバナナかよ 愛しき実話 | 2018年12月28日 |  |  | クランクイン! |
| 46 | きみの鳥はうたえる | 2018年09月01日 |  |  | クランクイン! |
| 47 | 劇場版 牙狼〈GARO〉－DIVINE FLAME－ | 2016年5月21日 |  |  | クランクイン! |
| 48 | 風に立つライオン | 2015年03月14日 |  |  | クランクイン! |
| 49 | 劇場版　仮面ティーチャー | 2014年2月22日 |  |  | クランクイン! |
| 50 | プラチナデータ | 2013年3月16日 |  |  | クランクイン! |
| 51 | 幸せの太鼓を響かせて－INCLUSION(インクルージョン)－ | 2011年5月28日 |  |  | クランクイン! |
| 52 | BOX 袴田事件 命とは | 2010年05月29日 |  |  | クランクイン! |
| 53 | カメレオン〈2008年〉 | 2008年7月5日 |  |  | クランクイン! |
| 54 | アキハバラ＠DEEP | 2006年9月2日 |  |  | クランクイン! |
| 55 | truth／トゥルース |  |  |  | クランクイン! |
| 56 | シャ乱Qの演歌の花道 |  |  |  | クランクイン! |
| 57 | 白鳥麗子でございます！ |  |  |  | クランクイン! |
| 58 | アイ・ラヴ・フレンズ |  |  |  | クランクイン! |
| 59 | 友子の場合 |  |  |  | クランクイン! |
| 60 | パコダテ人 |  |  |  | クランクイン! |
| 61 | おぎゃあ。 |  |  |  | クランクイン! |
| 62 | 目下の恋人 |  |  |  | クランクイン! |
| 63 | 教祖誕生 |  |  |  | クランクイン! |
| 64 | 樹の海／JYUKAI |  |  |  | クランクイン! |
| 65 | ゲゲゲの鬼太郎 千年呪い歌 |  |  |  | クランクイン! |
| 66 | 那須少年記 |  |  |  | クランクイン! |
| 67 | 相棒シリーズ 鑑識・米沢守の事件簿 |  |  |  | クランクイン! |
| 68 | 旅立ち～足寄〈あしょろ〉より～ |  |  |  | クランクイン! |
| 69 | 引き出しの中のラブレター |  |  |  | クランクイン! |
| 70 | いけちゃんとぼく |  |  |  | クランクイン! |
| 71 | スープ・オペラ |  |  |  | クランクイン! |
| 72 | 走らなあかん 夜明けまで |  |  |  | クランクイン! |
| 73 | PETBOX |  |  |  | クランクイン! |
| 74 | 熱帯楽園倶楽部 THE TROPICAL PEOPLE |  |  |  | クランクイン! |
| 75 | エンドロール～伝説の父～ |  |  |  | クランクイン! |
| 76 | 7月7日、晴れ |  |  |  | クランクイン! |
| 77 | 鉄拳 |  |  |  | クランクイン! |
| 78 | マークスの山 |  |  |  | クランクイン! |

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過


### 着手前の確認
- 0章: 「指示」欄の末尾が指示文の最後の行（「不明な点があれば…この行が指示文の最後の行です。」）と一致した。
- 同じ Chat-Ref のコミットは無かった。`RSC` は CHAT-1209-RSC-41 から続く同じチャットの連番で、重複ではない。
- この指示で触る issue は無い。work/1209-rsc はリモートにあり、そのまま続けて使った（origin/cloudflare は取り込んでいない。指示のとおり）。
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無かった。

### 手順4(a) run 47899610594 の取り消し（先に実施）
- 確かめた状態: 名前は「候補の調べもの」（research-candidates.yml）、status は queued、jobs は 0件。条件に合ったので取り消しを試した。
- `POST repos/retroeater/mj/actions/runs/47899610594/cancel` の応答は HTTP 409「Cannot cancel a workflow run that has not been queued yet.」だった。
- `force-cancel` も同じ 409 だった。
- 権限判定による拒否ではなく、GitHub 側が受け付けなかった。指示に無い別の手段（run の DELETE）は試していない。run は今も queued のまま残っている（「未確認の項目」に回した）。

### 手順1 前提の確かめ（実物）
- 楽天: BooksDVD の Search（`https://openapi.rakuten.co.jp/services/api/BooksDVD/Search/20170404`）は、種別 H（楽天 CD）と同じ形で引けた。applicationId はクエリに、accessKey と `Origin: https://ryoei.pro` はヘッダに付け、間は1.3秒、outOfStockFlag=1。
  - 使った項目: title、jan、salesDate、artistName、largeImageUrl、itemUrl。種類は、商品名に「Blu-ray」を含めば Blu-ray、ほかは DVD とした。
  - 画像URLは largeImageUrl（`?_ex=200x200`）のまま書いた。画像の無い商品は `noimage_01.gif` が返る。
  - artistName には主な出演者しか入っていない商品が多い。「出演者に萩原聖人」が空でも出ていないとは限らない。
- Wikidata: 種別 J と同じ SPARQL の窓口と間隔（2秒、429・503 は3回まで再試行）を使った。UA は `mj-internal`。
  - 試しの run 48745243395（カメレオン〈2008年〉と学校）では、日本語ラベルの一致だけだと曖昧さ回避・アルバム・絵画などが30行混ざった。
  - そこで、項目を「P31 が映画（Q11424）かその下位の種類」または「P4947 を持つ」ものに絞った。試しの run 48745476755 はこの絞りの前のコミットで動いたので、30行のままだった。本番の run は絞った後のコミットで動いた。

### 手順2 コード（work/1209-rsc。マージしない）
- 種別 L を足した: ece1c4662e（楽天 DVD・Blu-ray と Wikidata）と 9a46a3e613（Wikidata の項目を映画に絞る）。
  - 題名を比べるときは、NFKC にしたうえで【】〈〉<>（）() の注記・「劇場版」・記号・空白を外す。比べ方は「一致」、または「商品名が題名を含み、出演者に萩原聖人がいる」。
  - 1題につき3ページまで引いた。
- `python3 -m unittest discover -s scripts/tests` は OK だった。
- 新しい文脈のサブエージェントのレビュー（1回）: 要修正なし。任意が4点あり、どれも直さなかった。
  1. 注記を外すと短くなる題名（GO・学校・鉄拳 など）は、「含む」で別の商品に当たりうる。ただし「含む」は出演者に萩原聖人がいるときだけなので、そのまま残した。結果は表で人が見る。
  2. Blu-ray の表記ゆれ（U+2010 の「‐」、BD、ブルーレイ）は DVD と判定される。今回の結果に当たりは無かった（目視）。
  3. 楽天の 400・5xx や Wikidata の 500 は、エラーの数に出るだけで終了コードは 0 になる。今回はエラー 0件だった。
  4. 題名に半角カンマがあると分かれる。78件に半角カンマは無かった（「、」「，」は全角）。
- レビュー中に、サブエージェントが detached HEAD に切り替えた。そのため 9a46a3e613 がブランチから外れたが、`git merge --ff-only 9a46a3e613` で戻して push した（中身は変わっていない）。

### 手順2 本番の run 48745789128（head 9a46a3e613、78題、成功）
- 実行前に、シートを読み書きする run が動いていないことを確かめた（queued は 47899610594 だけ）。
- 楽天: 94回、エラー 0件。1件以上当たった作品は 46件、商品は 82行。3ページで切った題名は4件（ペルソナ、GO、CURE、学校）。
  - 当たった46件の #: 1, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 17, 18, 19, 20, 21, 22, 28, 29, 30, 35, 37, 38, 41, 42, 44, 45, 46, 48, 49, 52, 54, 57, 58, 59, 60, 62, 63, 67, 69, 70, 71, 73, 75, 77
- Wikidata: 1回（ラベル 97個）、エラー 0件、項目 53行。
  - 23〜78 のうち TMDb の ID が分かった作品は 24件（同名の別作品を含む）。1〜21 は指示の表で分かっているので、合わせて 45件。22 は TMDb の ID が無い。
  - TMDb の ID が分かった45件の #: 1〜21, 29, 36, 37, 40, 41, 43, 46, 48, 49, 50, 52, 53, 54, 58, 60, 61, 63, 65, 66, 69, 70, 76, 77, 78
  - 23〜78 で出演者（P161）に萩原聖人がいた項目は 0件。どれも、題名が一致した映画の項目であって、萩原聖人の出演作だとは確かめていない。
- どのシートも読み書きしていない（種別 L の経路にシートの処理は無い）。

### 表（78件、指示の表の順。1作品に楽天の商品が複数あれば行を分けた）
- 1〜22 の TMDb・Wikidata の ID・公開日は指示の表のまま。23〜78 は run の Wikidata の結果。
- 候補が複数あるときは「／」で並べた。「—」は値が無いこと。種類が「映画」でない項目は、ID の後に（種類）を付けた。
- 楽天で当たらなかった作品は、楽天の欄を空にした1行にした。
- 目に付いた点（絞りはチャット側と平野さん）:
  - 53 カメレオン〈2008年〉: 当たった Wikidata の項目は OVA で別作品。
  - 57 白鳥麗子でございます！: OVA（1990）の項目と別作品の可能性。
  - 36 今夜、世界からこの恋が消えても: 2022年と2025年の2つ。
  - 1・15・20 には、同名の別の映画が楽天の商品にも混ざりうる（出演者の欄が空の行）。

| # | 題名 | 楽天の商品名 | JAN | 楽天の発売日 | 種類（DVD/Blu-ray） | 出演者に萩原聖人 | 画像URL | 商品ページURL | TMDb の ID | Wikidata の ID | Wikidata の公開日 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 海の沈黙 | 海の沈黙 | 4932545989815 | 2025-10-03 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/9815/4932545989815.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/18297134/ | 1306337 | Q134988344 | 2024-11-22 |
| 1 | 海の沈黙 | 海の沈黙【Blu-ray】 | 4932545989822 | 2025-10-03 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/9822/4932545989822.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/18297135/ | 1306337 | Q134988344 | 2024-11-22 |
| 1 | 海の沈黙 | 海の沈黙【Blu-ray】 | 4933672251653 | 2018-03-30 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1653/4933672251653.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15335308/ | 1306337 | Q134988344 | 2024-11-22 |
| 1 | 海の沈黙 | 海の沈黙【Blu-ray】 | 4933672246178 | 2015-09-25 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/6178/4933672246178.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/13331780/ | 1306337 | Q134988344 | 2024-11-22 |
| 1 | 海の沈黙 | 海の沈黙 | 4933672240763 | 2013-01-25 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/0763/4933672240763.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/12101747/ | 1306337 | Q134988344 | 2024-11-22 |
| 1 | 海の沈黙 | 海の沈黙 | 4933672236247 | 2008-05-21 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/6247/4933672236247.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/5529783/ | 1306337 | Q134988344 | 2024-11-22 |
| 2 | 君は放課後インソムニア |  |  |  |  |  |  |  | 1022042 | Q128115788 | 2023-06-23 |
| 3 | 島守の塔 |  |  |  |  |  |  |  | 983861 | Q97220429 | 2022-01-01 |
| 4 | ボクたちはみんな大人になれなかった |  |  |  |  |  |  |  | 785544 | Q109601808 | 2021-01-01 |
| 5 | 恐怖人形 | 恐怖人形 | 4547366453461 | 2020-05-27 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3461/4547366453461.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/16273824/ | 695160 | Q73201043 | 2019-11-15 |
| 5 | 恐怖人形 | 【先着特典】恐怖人形(ポストカード) | 2100011931244 | 2020-05-27 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1244/2100011931244.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/16338441/ | 695160 | Q73201043 | 2019-11-15 |
| 6 | ナミヤ雑貨店の奇蹟 | ナミヤ雑貨店の奇蹟 | 4907953041967 | 2018-03-23 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1967/4907953041967.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15224538/ | 477652 | Q42297305 | 2017-01-01 |
| 6 | ナミヤ雑貨店の奇蹟 | ナミヤ雑貨店の奇蹟【Blu-ray】 | 4907953041974 | 2018-03-23 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1974/4907953041974.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15224537/ | 477652 | Q42297305 | 2017-01-01 |
| 6 | ナミヤ雑貨店の奇蹟 | 【先着特典】ナミヤ雑貨店の奇蹟(オリジナルA4クリアファイル付き)【Blu-ray】 | 2100011024618 | 2018-03-23 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4618/2100011024618.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15276332/ | 477652 | Q42297305 | 2017-01-01 |
| 6 | ナミヤ雑貨店の奇蹟 | 【先着特典】ナミヤ雑貨店の奇蹟(オリジナルA4クリアファイル付き) | 2100011024601 | 2018-03-23 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4601/2100011024601.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15276331/ | 477652 | Q42297305 | 2017-01-01 |
| 7 | ペルソナ | ペルソナ | 4988013524040 | 2008-06-18 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4040/4988013524040.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/5563978/ | 210939 | Q11337497 | 2008-01-01 |
| 8 | バッテリー | バッテリー【Blu-ray】 | 4988111154859 | 2019-06-07 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4859/4988111154859.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15843883/ | 138107 | Q8914257 | 2007-03-10 |
| 8 | バッテリー | バッテリー | 4988111248008 | 2015-06-26 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/8008/4988111248008.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/13146955/ | 138107 | Q8914257 | 2007-03-10 |
| 8 | バッテリー | 邦画プレミアム・セレクション 今だけ30%OFF::バッテリー | 4988111285683 | 2008-10-24 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/jan_4988111/4988111285683.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/5812094/ | 138107 | Q8914257 | 2007-03-10 |
| 8 | バッテリー | バッテリー （特別編　初回限定生産） | 4988111284013 | 2007-09-07 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/ogs_420706/4207060315.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/4412893/ | 138107 | Q8914257 | 2007-03-10 |
| 9 | この世の外へ クラブ進駐軍 | この世の外へ クラブ進駐軍 | 4988105028647 | 2004-06-25 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/8647/4988105028647.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3950553/ | 306987 | Q10314609 | 2004-02-07 |
| 10 | 力道山 | 力道山 デラックス・コレクターズ・エディション | 4547462029843 | 2006-08-04 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4547/4547462029843.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/4035990/ | 209341 | Q491033 | 2004-01-01 |
| 10 | 力道山 | 力道山【Blu-rayDisc Video】 | 4547462034113 | 2006-11-22 | Blu-ray | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4113/4547462034113.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/4128255/ | 209341 | Q491033 | 2004-01-01 |
| 10 | 力道山 | 力道山 プロレス“源流"ボックス | 4547462029812 | 2006-08-04 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/9812/4547462029812.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/4035989/ | 209341 | Q491033 | 2004-01-01 |
| 11 | 珈琲時光 | あの頃映画 松竹DVDコレクション 00's Collection::珈琲時光 | 4988105068520 | 2014-05-02 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/8520/4988105068520.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/12653123/ | 52512 | Q708210 | 2004-01-01 |
| 11 | 珈琲時光 | 珈琲時光 | 4988105043213 | 2005-03-29 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3213/4988105043213.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3950723/ | 52512 | Q708210 | 2004-01-01 |
| 12 | GO | GO | 4988101160723 | 2016-06-08 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/0723/4988101160723.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/11306890/ | 37959 | Q379466 | 2001-10-20 |
| 13 | 陰陽師 | 陰陽師 | 4988104014672 | 2002-05-21 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/ogs_260203/2602030643.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3949714/ | 21325 | Q4184393 | 2001-10-06 |
| 13 | 陰陽師 | 陰陽師 | 4988131900979 | 2003-01-24 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/ogs_260211/2602110245.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3954950/ | 21325 | Q4184393 | 2001-10-06 |
| 14 | 光の雨 | 光の雨 特別版 | 4947127522540 | 2002-12-21 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/ogs_260211/2602110343.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3796501/ | 353549 | Q11388258 | 2001-01-01 |
| 15 | カオス | カオス＜CHAOS＞ | 4907953051928 | 2013-12-03 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1928/4907953051928.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/12445258/ | 39983 | Q931337 | 2000-01-01 |
| 15 | カオス | カオス | 4982509310698 | 2001-03-23 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/ogs_260103/2601030973.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3802641/ | 39983 | Q931337 | 2000-01-01 |
| 16 | ドリーム・スタジアム |  |  |  |  |  |  |  | 1021892 | Q109359479 | 1997-06-21 |
| 17 | CURE | CURE 4Kデジタル修復版【Blu-ray】 | 4988111155610 | 2020-11-27 | Blu-ray | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/5610/4988111155610.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/16450108/ | 36095 | Q1144476 | 1997-01-01 |
| 17 | CURE | CURE | 4988111290991 | 2016-03-25 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/0991/4988111290991.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/13218630/ | 36095 | Q1144476 | 1997-01-01 |
| 17 | CURE | CURE | 4529971410138 | 2020-05-20 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/0138/4529971410138.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/16298421/ | 36095 | Q1144476 | 1997-01-01 |
| 18 | ヒーローインタビュー | ヒーローインタビュー | 4988632501347 | 2004-07-14 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/3962829/ | 309033 | Q11330435 | 1994-09-03 |
| 18 | ヒーローインタビュー | ヒーローインタビュー | 4988632501101 | 2004-03-03 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/3962818/ | 309033 | Q11330435 | 1994-09-03 |
| 19 | 月はどっちに出ている | 月はどっちに出ている | 4982509320826 | 2013-04-05 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/0826/4982509320826.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/12182394/ | 129700 | Q4729852 | 1993-11-06 |
| 20 | 学校 | 学校 | 4988105046443 | 2005-11-26 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/6443/4988105046443.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3950851/ | 197139 | Q4655957 | 1993-01-01 |
| 21 | 橋のない川 | 橋のない川 | 4523215038003 | 2013-09-28 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/8003/4523215038003.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/12404142/ | 374398 | Q7761033 | 1992-05-23 |
| 21 | 橋のない川 | 橋のない川（2） | 4562102154099 | 2004-11-26 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/3767931/ | 374398 | Q7761033 | 1992-05-23 |
| 21 | 橋のない川 | 橋のない川（1） | 4562102154082 | 2004-11-26 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/3767930/ | 374398 | Q7761033 | 1992-05-23 |
| 22 | スパイスより愛を込めて。 | スパイスより愛を込めて。 | 4907953268715 | 2023-12-06 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/8715/4907953268715.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/17608603/ |  | Q120333150 |  |
| 23 | 2126年、海の星をさがして |  |  |  |  |  |  |  |  |  |  |
| 24 | 星の教室 |  |  |  |  |  |  |  |  |  |  |
| 25 | ピリオド |  |  |  |  |  |  |  |  |  |  |
| 26 | 月の犬 |  |  |  |  |  |  |  |  |  |  |
| 27 | 君が最後に遺した歌 |  |  |  |  |  |  |  | — | Q138903971 | — |
| 28 | ハローマイフレンド | ハローマイフレンド | 4582658371535 | 2026-09-02 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1535/4582658371535.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/18664457/ |  |  |  |
| 29 | 栄光のバックホーム | 栄光のバックホーム【Blu-ray】 | 4589921418799 | 2026-07-29 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/8799/4589921418799.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/18646037/ | 1548626 | Q139040954 | 2025-11-28 |
| 29 | 栄光のバックホーム | 栄光のバックホーム | 4589921418812 | 2026-07-29 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/8812/4589921418812.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/18646038/ | 1548626 | Q139040954 | 2025-11-28 |
| 29 | 栄光のバックホーム | 【楽天ブックス限定先着特典】栄光のバックホーム【Blu-ray】(アクリルスタンド) | 2100015003312 | 2026-07-29 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3312/2100015003312.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/18646955/ | 1548626 | Q139040954 | 2025-11-28 |
| 29 | 栄光のバックホーム | 【楽天ブックス限定先着特典】栄光のバックホーム(アクリルスタンド) | 2100015003329 | 2026-07-29 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3329/2100015003329.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/18646956/ | 1548626 | Q139040954 | 2025-11-28 |
| 30 | By 6 am 夜が明ける前に | By 6 am 夜が明ける前に | 4988166301819 | 2026-02-04 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/18463097/ |  |  |  |
| 31 | 長崎―閃光の影で― |  |  |  |  |  |  |  |  |  |  |
| 32 | 他人は地獄だ |  |  |  |  |  |  |  |  |  |  |
| 33 | ブルー・ウインド・ブローズ |  |  |  |  |  |  |  |  |  |  |
| 34 | 有り、触れた、未来 |  |  |  |  |  |  |  |  |  |  |
| 35 | 餓鬼が笑う | 餓鬼が笑う | 4570043176469 | 2025-09-25 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/6469/4570043176469.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/18318882/ |  |  |  |
| 36 | 今夜、世界からこの恋が消えても |  |  |  |  |  |  |  | 977871／1466115 | Q117886591／Q136691853 | 2022-07-29／2025-12-24 |
| 37 | ひらいて | ひらいて | 4943566313329 | 2022-04-13 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3329/4943566313329.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/17020298/ | 796234／— | Q111109977／Q109359263 | 2021-10-22／— |
| 37 | ひらいて | ひらいて【Blu-ray】 | 4943566313312 | 2022-04-13 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3312/4943566313312.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/17020297/ | 796234／— | Q111109977／Q109359263 | 2021-10-22／— |
| 37 | ひらいて | 【先着特典】ひらいて【Blu-ray】(A5クリアファイル) | 2100012861403 | 2022-04-13 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1403/2100012861403.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/17020299/ | 796234／— | Q111109977／Q109359263 | 2021-10-22／— |
| 37 | ひらいて | 【先着特典】ひらいて(A5クリアファイル) | 2100012861410 | 2022-04-13 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1410/2100012861410.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/17020300/ | 796234／— | Q111109977／Q109359263 | 2021-10-22／— |
| 38 | 劇場版・打姫オバカミーコ | 劇場版「打姫オバカミーコ」 | 4985914613590 | 2021-09-03 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3590/4985914613590.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/16783194/ |  |  |  |
| 39 | リトル・サブカル・ウォーズ ～ヴィレヴァン！の逆襲～ |  |  |  |  |  |  |  |  |  |  |
| 40 | Fukushima 50（フクシマフィフティ） |  |  |  |  |  |  |  | 563067 | Q79960318 | 2020-03-06 |
| 41 | 静かな雨 | 静かな雨【Blu-ray】 | 4589921411837 | 2020-08-05 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1837/4589921411837.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/16313701/ | 637182 | Q130617022 | 2020-02-07 |
| 41 | 静かな雨 | 静かな雨 | 4589921411844 | 2020-08-05 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/1844/4589921411844.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/16313702/ | 637182 | Q130617022 | 2020-02-07 |
| 42 | 劇場版 そして、生きる | 劇場版 そして、生きる | 4562474213059 | 2020-08-21 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3059/4562474213059.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/16344659/ |  |  |  |
| 43 | 乱反射 |  |  |  |  |  |  |  | 428826 | Q20649566 | 2011-01-01 |
| 44 | ハッピーアイランド | ハッピーアイランド | 4532318414430 | 2019-10-02 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4430/4532318414430.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15998986/ |  |  |  |
| 45 | こんな夜更けにバナナかよ 愛しき実話 | こんな夜更けにバナナかよ 愛しき実話 豪華版(初回限定生産)【Blu-ray】 | 4988105106444 | 2019-08-07 | Blu-ray | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/6444/4988105106444.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15898558/ |  |  |  |
| 45 | こんな夜更けにバナナかよ 愛しき実話 | こんな夜更けにバナナかよ 愛しき実話 | 4988105075771 | 2019-08-07 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/5771/4988105075771.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15898560/ |  |  |  |
| 45 | こんな夜更けにバナナかよ 愛しき実話 | こんな夜更けにバナナかよ 愛しき実話【Blu-ray】 | 4988105106451 | 2019-08-07 | Blu-ray | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/6451/4988105106451.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15898559/ |  |  |  |
| 46 | きみの鳥はうたえる | きみの鳥はうたえる | 4562474202497 | 2019-05-10 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/2497/4562474202497.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/15819964/ | 576404 | Q97338994 | 2018-01-01 |
| 47 | 劇場版 牙狼〈GARO〉－DIVINE FLAME－ |  |  |  |  |  |  |  |  |  |  |
| 48 | 風に立つライオン | 風に立つライオン | 4988021144551 | 2015-10-02 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4551/4988021144551.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/13321829/ | 363425 | Q20862799 | 2015-01-01 |
| 48 | 風に立つライオン | 風に立つライオン 【Blu-ray】 | 4988021714037 | 2015-10-02 | Blu-ray | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4037/4988021714037.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/13321830/ | 363425 | Q20862799 | 2015-01-01 |
| 49 | 劇場版　仮面ティーチャー | 劇場版 仮面ティーチャー | 4988021143103 | 2014-08-06 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3103/4988021143103.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/12788906/ | 438519 | Q55270373 | 2014-02-22 |
| 49 | 劇場版　仮面ティーチャー | 劇場版 仮面ティーチャー【Blu-ray】 | 4988021713207 | 2014-08-06 | Blu-ray |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3207/4988021713207.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/12788907/ | 438519 | Q55270373 | 2014-02-22 |
| 50 | プラチナデータ |  |  |  |  |  |  |  | 208429 | Q18402580 | 2013-03-16 |
| 51 | 幸せの太鼓を響かせて－INCLUSION(インクルージョン)－ |  |  |  |  |  |  |  |  |  |  |
| 52 | BOX 袴田事件 命とは | BOX 袴田事件 命とは | 4571211608560 | 2010-11-19 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/11423345/ | 69589 | Q11191597 | 2010-05-29 |
| 53 | カメレオン〈2008年〉 |  |  |  |  |  |  |  | 410132 | Q139568130（OVAアニメシリーズ） | — |
| 54 | アキハバラ＠DEEP | アキハバラ@DEEP | 4988101127696 | 2007-02-21 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/7696/4988101127696.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/4148869/ | 22024 | Q15407673 | 2006-01-01 |
| 54 | アキハバラ＠DEEP | アキハバラ@DEEP | 4988101150540 | 2010-06-01 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/0540/4988101150540.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/6412796/ | 22024 | Q15407673 | 2006-01-01 |
| 55 | truth／トゥルース |  |  |  |  |  |  |  |  |  |  |
| 56 | シャ乱Qの演歌の花道 |  |  |  |  |  |  |  | — | Q11307940 | 1997-01-01 |
| 57 | 白鳥麗子でございます！ | 白鳥麗子でございます | 4988003942267 | 2001-09-19 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/3848698/ | — | Q141700577（OVA） | 1990-04-25 |
| 58 | アイ・ラヴ・フレンズ | アイ・ラヴ・フレンズ | 4540179200079 | 2004-02-25 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/0079/4540179200079.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3755409/ | 1127983 | Q11282568 | 2001-01-01 |
| 59 | 友子の場合 | 友子の場合 | 4988632500722 | 2001-09-19 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/ogs_260108/2601080161.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3962795/ |  |  |  |
| 60 | パコダテ人 | スマイルBEST::パコダテ人〜スペシャル・エディション〜 | 4907953019164 | 2006-11-24 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/9164/4907953019164.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/4131530/ | 648136 | Q11328765 | 2002-01-01 |
| 60 | パコダテ人 | パコダテ人〜スペシャル・エディション〜 | 4947127521253 | 2002-08-23 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/3796390/ | 648136 | Q11328765 | 2002-01-01 |
| 61 | おぎゃあ。 |  |  |  |  |  |  |  | 645874 | Q11261453 | 2002-01-01 |
| 62 | 目下の恋人 | 目下の恋人 特別版 | 4988126201449 | 2002-12-21 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/ogs_260211/2602110025.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/3954552/ |  |  |  |
| 63 | 教祖誕生 | 教祖誕生 ＜HDリマスター版＞ | 4988013532021 | 2011-02-25 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/2021/4988013532021.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/6856799/ | 417915 | Q11499336 | 1993-11-20 |
| 64 | 樹の海／JYUKAI |  |  |  |  |  |  |  |  |  |  |
| 65 | ゲゲゲの鬼太郎 千年呪い歌 |  |  |  |  |  |  |  | 178537 | Q6696810 | 2008-01-01 |
| 66 | 那須少年記 |  |  |  |  |  |  |  | 619569 | Q11642922 | 2008-01-01 |
| 67 | 相棒シリーズ 鑑識・米沢守の事件簿 | 相棒シリーズ 鑑識・米沢守の事件簿 | 4988135833129 | 2010-11-23 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/3129/4988135833129.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/6738764/ |  |  |  |
| 67 | 相棒シリーズ 鑑識・米沢守の事件簿 | 相棒シリーズ 鑑識・米沢守の事件簿 | 4988135717009 | 2009-10-21 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/7009/4988135717009.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/6124764/ |  |  |  |
| 68 | 旅立ち～足寄〈あしょろ〉より～ |  |  |  |  |  |  |  |  |  |  |
| 69 | 引き出しの中のラブレター | 引き出しの中のラブレター | 4580204756836 | 2010-03-03 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/6836/4580204756836.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/6262770/ | 319136 | Q4185696 | 2009-01-01 |
| 70 | いけちゃんとぼく | いけちゃんとぼく | 4934569636737 | 2009-12-04 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/6737/4934569636737.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/6151941/ | 327768 | Q11259151 | 2009-01-01 |
| 71 | スープ・オペラ | スープ・オペラ | 4527427648272 | 2011-05-27 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/8272/4527427648272.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/6988198/ |  |  |  |
| 72 | 走らなあかん 夜明けまで |  |  |  |  |  |  |  |  |  |  |
| 73 | PETBOX | PET　BOX | 4582219110429 | 2008-02-29 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/7639954/ |  |  |  |
| 74 | 熱帯楽園倶楽部 THE TROPICAL PEOPLE |  |  |  |  |  |  |  |  |  |  |
| 75 | エンドロール～伝説の父～ | エンドロール〜伝説の父〜 | 4527427654617 | 2012-12-21 | DVD | ○ | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/4617/4527427654617.jpg?_ex=200x200 | https://books.rakuten.co.jp/rb/11925519/ |  |  |  |
| 76 | 7月7日、晴れ |  |  |  |  |  |  |  | 572079 | Q11188318 | 1996-01-01 |
| 77 | 鉄拳 | 鉄拳 | 4988102733414 | 2002-05-24 | DVD |  | https://thumbnail.image.rakuten.co.jp/@0_mall/book/cabinet/noimage_01.gif?_ex=200x200 | https://books.rakuten.co.jp/rb/3947911/ | 618739 | Q7695388 | 1990-11-23 |
| 78 | マークスの山 |  |  |  |  |  |  |  | 263127 | Q57306781 | 1995-01-01 |

### 手順3 work/1211-rsc-log
- work/1211-rsc-log はマージ済みだったので、`git merge --ff-only origin/cloudflare` で origin/cloudflare に合わせた（`checkout -B` は使っていない）。
- その上に次の3つを入れた。差分はこのログ・CHAT-1211-RSC-44 のログ・docs/decisions/pros.md の3ファイルだけ。
  - このログ: work/1209-rsc から写した。
  - docs/decisions/pros.md: 「## 2026-12-11（CHAT-1211-RSC-45、…）」の節を、CHAT-1211-RSC-43 の節の後（CHAT-1211-PRP-165 の節の前）に足した。
    - RSC-43 の節と矛盾は無い。RSC-43 の範囲（劇場公開作・配信オリジナル・ドキュメンタリー）に、テレビ番組と声だけの出演を外すことを足した形になる。
    - 種別のコードの範囲は H〜L と書いた。指示文の H〜K に、この指示で足した L を含めた。
  - CHAT-1211-RSC-44 のログ: `## 報告` の状態を「完了」に、「判断が必要なこと」を指示の文に直した。`## 指示` 欄は変えていない。

### 手順4(b) work/1209-rsc の削除の前の記録
- 最後のコミット: 645899207e6ac0aa25d8b8763c0eddb69db05be1
- `git log --oneline origin/cloudflare..origin/work/1209-rsc`（37件）:
  - 645899207e docs: log CHAT-1211-RSC-45 DVD and Wikidata results
  - 9a46a3e613 fix: keep only film items in the Wikidata lookup of kind L
  - ece1c4662e feat: add kind L to list Rakuten DVDs and Wikidata IDs of films
  - 30b2f45f98 docs: start log for CHAT-1211-RSC-45
  - bf6af4d6af docs: report CHAT-1211-RSC-44 stopped on NDL rate limit
  - e37f38f906 fix: do not call a book missing when kind K could not ask a source
  - a1508c7317 docs: log progress of CHAT-1211-RSC-44
  - b1e4084fda feat: add kind K to look up publication dates by ISBN
  - b0e177d10b docs: start log for CHAT-1211-RSC-44
  - dfa28dc80a docs: log the Wikidata lists of CHAT-1211-RSC-43
  - f4a559a975 test: check that kind J queries romaji as en and mul labels
  - 9e15d5393f fix: match mul labels and skip unknown values in kind J
  - 18ea7d5065 docs: log progress of CHAT-1211-RSC-43
  - f53bae54b8 feat: add kind J to list Wikidata works of active pros
  - 52170c38bb docs: start log for CHAT-1211-RSC-43
  - 667036e95e docs: report CHAT-1211-RSC-42
  - c1e8a36d9e docs: log the Rakuten book lists of CHAT-1211-RSC-42
  - c9baf656f5 feat: add kind I to list Rakuten books by author
  - d644175eae docs: start log for CHAT-1211-RSC-42
  - ad97968ae0 docs: log the full partial-match list of CHAT-1209-RSC-41
  - f3967f9751 test: check that kind H per-name counts are sorted by count
  - 0b85b150b4 docs: link CHAT-1209-RSC-40 to CHAT-1209-RSC-41
  - cff47ef757 feat: print every partial match of kind H with per-name counts
  - 13eb12d503 docs: start log for CHAT-1209-RSC-41
  - 273595aea4 Merge remote-tracking branch 'origin/cloudflare' into work/1209-rsc
  - e5419e82dc docs: report CHAT-1209-RSC-40 with the Rakuten CD lists
  - 2ae9391ad8 docs: note that kind H adds outOfStockFlag to the Rakuten call
  - b0249ac938 docs: log progress of CHAT-1209-RSC-40
  - e9b30b37fb docs: link CHAT-1209-RSC-39 to CHAT-1209-RSC-40
  - c11387445c fix: let kind H run on an all-active roster and include sold-out CDs
  - bda6dcf9c6 docs: start log for CHAT-1209-RSC-40
  - ec67414bfc Merge remote-tracking branch 'origin/cloudflare' into work/1209-rsc
  - 7085e5e92c docs: report CHAT-1209-RSC-39 as awaiting decision
  - fc72795d1b fix: harden kind H against dropped connections and typos
  - 2d6da100aa docs: log progress of CHAT-1209-RSC-39
  - 6b82166392 feat: add kind H to list Rakuten CDs of active pros
  - 3ac428166d docs: start log for CHAT-1209-RSC-39

### マージと手順4(b) の削除
- work/1211-rsc-log は、cloudflare が先に進んでいたので origin/cloudflare を取り込んだ（衝突なし）。`git merge-base --is-ancestor origin/cloudflare HEAD` を確かめて cloudflare へ push した（4d9eb3c805..a340be9344）。
- `git push origin --delete work/1209-rsc` は、mj-git-guard（PreToolUse の hook）が「リモートのブランチは消さない。マージ済みの work/* は cleanup-branches.yml が消す」で止めた。
  - 止まる条件の「権限判定で拒否された」に当たるとみて、この操作だけ止めた。別の手段は試していない。work/1209-rsc はリモートに残っている（最後のコミットは 645899207e）。

## 報告

- 状態: 判断待ち
- ブランチ:
  - work/1209-rsc: 種別 L のコードと run。マージしない。削除は hook に止められ、リモートに残っている（判断が必要なこと 3）。
  - work/1211-rsc-log: このログ・決定・RSC-44 のログの直し。cloudflare へ入れた。
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1211-RSC-45.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-rsc
- 確認用URL: なし（生成物・ページは変えていない）
- マージ: ログと決定のみ（a340be9344。work/1211-rsc-log から。work/1209-rsc のコードはマージしない）
- issue: なし（指示文に issue の指定なし）
- 判断が必要なこと:
  1. run 47899610594 を取り消せなかった。cancel も force-cancel も、GitHub が HTTP 409「Cannot cancel a workflow run that has not been queued yet.」で受け付けなかった（権限判定の拒否ではない）。
     - 消す手段としては run の削除（REST の DELETE）が残っている。ただし指示の「取り消す」とは別の操作なので試していない。
     - 削除してよいか、このまま置くか。
  2. 78件の表は、23〜78 の Wikidata が題名の一致だけで当てたもの（出演者に萩原聖人がいる項目は0件）。楽天も出演者の欄が空の行がある。
     - 採否と、どの ID・商品を使うかは、平野さんがシートに入れるときに決める（決定のとおり）。目に付いた点は経過の「表」の前に書いた。
  3. work/1209-rsc の削除を mj-git-guard が止めた（指示文の許可と hook の規則が食い違う）。
     - work/1209-rsc はマージしないブランチなので、cleanup-branches.yml では消えない。
     - 平野さんが GitHub の画面から消すか、hook を外す指示を出すかを決める。
- 未確認の項目:
  - run 47899610594 は queued のまま（上の 1）。
  - 楽天の artistName に萩原聖人が無い商品が、萩原聖人の出演作かどうか。
- エラー: run 47899610594 の取り消しが 409（上の 1）。work/1209-rsc の削除は hook が止めた（上の 3）。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a340be93）: https://github.com/retroeater/mj-logs/tree/main/guide/a340be93

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a340be93/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a340be93/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a340be93/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a340be93/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a340be93/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a340be93/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

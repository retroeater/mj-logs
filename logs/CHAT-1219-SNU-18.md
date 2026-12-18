# CHAT-1219-SNU-18

- 着手日時: 2026-12-19
- 対象issue: #754
- ブランチ: work/1219-snu
- 着手時HEAD: 1adc08ee8d

## 指示

【Claude作成】Claude Code 向け指示：最強戦の卓の写真（#754）で、平野さんが SNS ブック【4】に入れる 26 件の手順書の材料を作る（調査だけ。何も直さない）
Chat-Ref: CHAT-1219-SNU-18
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1219-SNU-17 で、最強戦の卓の選手の写真はパソコン（幅 1280・倍率2）で 26 件が足りないと分かった。平野さんが X の今のアイコンを確かめて SNS ブックの【4】手動補正に入れるための、1件ずつの一覧と手順をログに出す。チャット側がそれを手順書（.md）にして平野さんへ渡す。この指示では何も直さない（コード・生成物・シート・文書を変えない。ワークフローは動かさない。変わるのはログだけ）。
決定（2026-12-19、平野さん。SRV のチャットからの伝言による）

* #754 は D: SNU-17 の続きの案の、案1（コードで srcset に原寸の URL を 3x で足す）と案2（26 件を【4】に入れる）の両方を行う（記録だけ直して閉じる案A、案1だけの案B、案2だけの案C は採らない）
* 案2: パソコンで足りない 26 件について、平野さんが X の今のアイコンを確かめて、SNS ブックの【4】に入れる。手順書は、1件ずつ X のプロフィールへの直接のリンクと【4】に入れる値の形を書き、ページの多い順（小山剛志 591・馬場裕一 87・白鳥翔 46 …）に並べる。入れた後に、生成と同じ経路で読んで反映を確かめる手順も入れる
* #754 の本文と docs/decisions の記録の直しは、SRV の指示（CHAT-1219-SRV-69）で行う（この指示では触らない）

前提（チャット側。平野さんの決定ではない）

* この指示は案2 の手順書の材料だけ。案1（コードの直し）は、マージの可否を平野さんに伺ってから別の指示で出す
* 26 件の名前・ページの数・今の実寸・原寸の実寸・写真の登録の時期は、CHAT-1219-SNU-17 のログの表にある（測り直さなくてよい。表から写す）
* クラウドセッションはシートを読めない見込み。X の ID は、生成物（pro/ の個別ページ・saikyo/ のページなどの X へのリンク）から拾う。生成物から拾えない選手は、名前だけ書いて「SNS ブックの【2】で ID を見る」と書く（ID を推測で書かない）
* 「小山剛志」は SNU-17 で2つの名前（司会・実況のカードの alt）で数えている。【4】は名前で引くので、入れる行の名前がどれになるかを書く（要確認）
* 【4】の列の並び・入れる値の形（X画像URL は `_400x400`、名前で引く、空のセルは上書きしない）は docs/notes/sns-book.md にある見込み。列の名前は文書とコード（見出しの定義）から取り、推測で書かない
* 平野さんが X の画面から今のアイコンの画像の URL を得る操作（Windows のブラウザ）は、チャット側は確かめていない。Code も X を開けない見込みなので、分かる範囲（画像の URL の形〈pbs.twimg.com/profile_images/<番号>/<名前>_400x400.<拡張子>〉、今の【3】の URL の番号と違えば写真が替わっていると分かること）を書き、確かめていない操作は「未確認」と書く
* 【4】を直しただけの日は再生成されない（docs/notes/sns-book.md）。最強戦のページへの反映は「最強戦の再生成」が要る。12月の Actions の使用量は含まれる分を超えているので、この指示ではワークフローを動かさない（案1 の指示の再生成とまとめる見込み）

手順

1. docs/notes/sns-book.md と、【4】を読むコード（`lib/sns.py` ほか）を読み、次を書く: 【4】に入れる行の形（どの列に何を入れるか、名前の書き方、備考）、入れた値がページに出るまでの経路、【4】に入れずに【3】を取り直させる方法があるか（あれば、平野さんの操作と、どちらが手間が少ないか。決定は【4】への入力なので、案として書くだけ）、【4】に X 以外の画像の URL を入れたときの出方（srcset・大きさの書き換え）
2. SNU-17 の 26 件を、ページの多い順に表にする: 名前（【4】に書く名前）・ページの数・今の実寸・写真の登録の時期・X のプロフィールへのリンク（https://x.com/<ID>）・今ページに出ている画像の URL（`_400x400`）。今のアイコンに替えても足りないままになりうる見分け方（新しい画像の実寸が 348px 以上か。平野さんが確かめる方法）も添える
3. 入れた後の確かめの手順を書く: 平野さんが自分で見られる確かめ（どのページのどこを見るか）と、Code が生成と同じ経路で読んで確かめる方法（シートを読めるのはどの実行か。どのワークフロー・どのモードなら反映と確かめを1回で済ませられるか。案1 のマージ後の再生成とまとめられるか）

止まる条件

* SNU-17 の表の 26 件と、生成物から数え直した件数・名前が食い違う（食い違いを書いて止まる）
* 調べるためにシート・コード・生成物・ワークフローを変える・動かす必要が出た（変えずに、分かった所までを書いて止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（26 件の表と、【4】に入れる値の形、入れた後の確かめの手順を、報告の中にそのまま手順書へ写せる形で置く）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SNU-18.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0: 「指示」欄の末尾は指示文の最後の行と一致した
- 着手前の確認: 同じ Chat-Ref のコミット無し。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている。work/1219-snu に origin/cloudflare を取り込んで使った（1adc08ee8d）
- 26 件の数え直し: cloudflare の saikyo/ の卓のページ（666 ページ）から写真の URL を洗い直すと、SNU-17 と同じ 350 件で、26 件の URL・ページの数・名前はすべて一致した（止まる条件に当たらない）
- 手順1（docs/notes/sns-book.md・`scripts/lib/sns.py`・`scripts/lib/sns_book.py`・`scripts/update_sns_book.py`・`scripts/lib/x_images.py`・`scripts/generate_saikyo_pages.py` を読んだ）:
  - 【4】の見出しは【3】と同じ（と備考）。【3】の見出しはコード（`sns_book.images_header()`）で「シート・名前・X・X数値ID・X画像URL・X取得日・X状態・note・note画像URL・…・YouTube・YouTube画像URL・…」。読むときに【4】で求める見出しは「名前」だけ（`sns.load()` の `_records(TAB_OVERRIDE, (COL_NAME,))`）。値は「名前」で引き、【4】の空でないセルだけが【3】を上書きする（`sns.build()`）。【4】の「X」（ID）の列は使わない
  - 名前の書き方: 【2】の「名前」と同じ文字（SNS ブックの名前は「プロ」の登録名か「連盟プロ以外」の名前）。最強戦の生成は「最強戦」シートの名前を「別名」で今の名前に直してから引くので、卓のページに出ている名前と同じ。小山剛志は、出場者のカードも司会・実況のカード（alt が「司会・実況 小山剛志」）も同じ人で、【4】の行は「小山剛志」の1行
  - 入れた値がページに出るまで: 【4】の X画像URL → `sns.load()`（生成の実行が `sheets-reader` で読む）→ 最強戦の生成が末尾を `_400x400` に書き換えて src、`_200x200` を srcset の 1x に → 再生成の実行が saikyo/ をコミット → Workers Builds。SNS ブックは pro/・live/・title/・houou/・Mつくなど全部の生成が読むので、【4】の値はそれらのページにも出る（それぞれの再生成の後）。【4】を直しただけでは毎日の更新は再生成しない
  - 【4】に入れずに【3】を取り直させる方法: 毎日の更新（`update_sns_book.x_cell()`）は、【3】のその人の行の「X画像URL」が空なら、前の値を残さずに X API で今のアイコンを取る（ID が変わったときも同じ）。平野さんの操作は【3】の X画像URL のセルを消すだけで、翌朝の更新が今のアイコンの URL を書く（X API を1人1回呼ぶ。上限・クレジットが切れていれば「上限で未取得」になり翌日以降）。【4】と比べると、URL を写す手間が無く、後で本人がアイコンを替えたときにも【3】の自動の取り直しが効く。ただし今のアイコンも小さければ変わらない（入れる前にどちらも X で大きさを確かめる要がある）。決定は【4】への入力なので、案として書くだけ
  - 【4】に X 以外の画像の URL を入れたとき: `x_images.with_size()` は pbs.twimg.com の profile_images の大きさの末尾があるときだけ書き換えるので、ほかの URL はそのまま src に出し、`small_x_images()` も同じ URL になるので srcset は付かない。pro/ などの小さい写真（`_80x80`）も同じ大きい画像をそのまま読む。X の画像の原寸（末尾の大きさなし）の URL も同じ扱い（書き換えられない）なので、X の画像は `_400x400` の形で入れる。毎朝の検知（check-image-links.yml）は【4】の値も確かめ、取れなければ「【4】手動補正の値が取れない(自動では直さない)」として #352 に出す
- 手順2: X の ID は、生成物の X へのリンク（saikyo/ の司会・実況・解説のカード、mtsuku/・live/・title/ のカードのうち、その写真を囲むリンク）と、pro/<個別>/index.html のうちその写真を出しているページの X へのリンクから拾った。21 件は拾えた。JOKER・三木敏裕・パタ☆ロッソ・近藤くみこ・虫眼鏡の 5 件は拾えない（連盟プロ以外で、X のリンクを出すページに出ていない）。表は報告に置いた
- 手順3: 報告の「入れた後の確かめ」に書いた。シートを読めるのは GitHub Actions の実行（Secret `SHEETS_READER_SA_KEY`）だけで、このクラウドセッションは読めない

## 報告

- 状態: 完了（手順書の材料。何も直していない）
- ブランチ: work/1219-snu
- ログ: docs/logs/CHAT-1219-SNU-18.md
- 比較URL: なし（ログだけ）
- 確認用URL: なし（docs のみ）
- マージ: cloudflare 65a12689d7（ログだけ。1adc08ee8d から fast-forward）
- issue: #754（コメントしていない。open のまま）

### 手順書へ写す材料

#### A. 【4】手動補正に入れる値の形

- タブ: SNS ブックの「【4】手動補正」。見出しは【3】と同じ（シート・名前・X・X数値ID・X画像URL・X取得日・X状態・note…・YouTube…）と「備考」
- 1人1行。入れるのは2つだけ:
  - 「名前」: 下の表の「【4】に書く名前」（SNS ブックの【2】の「名前」と1字も違わないこと。名前で引く）
  - 「X画像URL」: X の今のアイコンの画像の URL を `https://pbs.twimg.com/profile_images/<番号>/<名前>_400x400.<拡張子>` の形で（末尾は `_400x400`。原寸〈末尾の大きさなし〉や X 以外の URL は大きさの書き換えと srcset が効かなくなる）
  - ほかの列は空のまま（空のセルは【3】を上書きしない）。「備考」は自由（例: 2026-12-19 #754）
- 小山剛志は、出場者と司会・実況のカードが同じ人なので「小山剛志」の1行

#### B. 1件ずつの確かめ方（平野さん）

1. 表の「X のプロフィール」を開き、アイコンを押して出る画像の URL を得る（Windows のブラウザでの操作の手順は未確認。画像を右クリックして「画像アドレスをコピー」などの見込み）
2. URL の `<番号>` が表の「今ページに出ている画像」の番号と同じなら、アイコンは替わっていない（入れても変わらない）
3. 違えば、その URL（末尾を `_400x400` にしたもの）をブラウザで開いて大きさを見る（Chrome などは画像だけのタブの題名に「(幅×高さ)」が出る見込み。未確認）。幅が 348 以上ならパソコンで足りる。348 未満なら、入れてもパソコンで足りないまま（X 以外の写真が要る）
4. 足りるものだけ【4】に入れる

#### C. 26 件（ページの多い順）

| 順 | 【4】に書く名前 | ページの数 | 今の実寸（`_400x400`） | 写真の登録の時期 | X のプロフィール | 今ページに出ている画像（【3】か【4】の今の値） |
|---|---|---|---|---|---|---|
| 1 | 小山剛志 | 591 | 220x220 | 2016-10 | https://x.com/_higetter_ | https://pbs.twimg.com/profile_images/785063358332407808/UkkGpB_5_400x400.jpg |
| 2 | 馬場裕一 | 87 | 128x128 | 2015-10 | https://x.com/biglipbabby | https://pbs.twimg.com/profile_images/652783945851924480/bJUDBvz5_400x400.jpg |
| 3 | 白鳥翔 | 46 | 298x298 | 2026-09 | https://x.com/s_Shochan0827 | https://pbs.twimg.com/profile_images/2099405627668017153/KxOxm68t_400x400.jpg |
| 4 | 古橋崇志 | 44 | 279x279 | 2026-09 | https://x.com/furu_fururu | https://pbs.twimg.com/profile_images/2102618409565646848/kKMZKrne_400x400.jpg |
| 5 | 藤崎智 | 36 | 320x320 | 2015-03 | https://x.com/kog4000all | https://pbs.twimg.com/profile_images/575195521070977024/2j3gDs4b_400x400.jpeg |
| 6 | 石橋伸洋 | 30 | 197x197 | 2022-07 | https://x.com/rate1484 | https://pbs.twimg.com/profile_images/1551833473622880256/YCtOm-Z3_400x400.jpg |
| 7 | 沢崎誠 | 26 | 268x268 | 2022-07 | https://x.com/sawazakimakoto | https://pbs.twimg.com/profile_images/1543869016854302721/h0OjEvgY_400x400.jpg |
| 8 | 愛内よしえ | 13 | 293x293 | 2017-10 | https://x.com/aiuchiyoshie | https://pbs.twimg.com/profile_images/915502591517237248/W60NT3_T_400x400.jpg |
| 9 | 大村朋宏 | 11 | 155x155 | 2021-06 | https://x.com/shinobineeenaaa | https://pbs.twimg.com/profile_images/1402098834142990336/koKoJo6u_400x400.jpg |
| 10 | 新井啓文 | 11 | 239x239 | 2026-07 | https://x.com/araikeibun | https://pbs.twimg.com/profile_images/2078803454437576704/7z-h-yVA_400x400.jpg |
| 11 | 山井弘 | 11 | 267x267 | 2015-10 | https://x.com/yamaihirosi | https://pbs.twimg.com/profile_images/656777523372494848/ZbRAfP_R_400x400.jpg |
| 12 | 池沢麻奈美 | 9 | 308x308 | 2015-12 | https://x.com/ikechan0922 | https://pbs.twimg.com/profile_images/681293586831249408/lzoyDmlJ_400x400.jpg |
| 13 | 忍田幸夫 | 8 | 259x259 | 2025-11 | https://x.com/YukioOshida | https://pbs.twimg.com/profile_images/1984421743793217536/8OJ8Vjsr_400x400.jpg |
| 14 | 山部正人 | 7 | 273x273 | 2024-10 | https://x.com/7cb0a1d68a274ae | https://pbs.twimg.com/profile_images/1851843268092583936/HQIu1x9C_400x400.jpg |
| 15 | 古川孝次 | 4 | 240x240 | 2018-09 | https://x.com/mahjong0_0 | https://pbs.twimg.com/profile_images/1036950495129001985/JLGTZkbb_400x400.jpg |
| 16 | JOKER | 4 | 257x257 | 2025-12 | 生成物から拾えない（SNS ブックの【2】で ID を見る） | https://pbs.twimg.com/profile_images/2004571214849998849/X5LiH5w5_400x400.jpg |
| 17 | 川上直也 | 4 | 225x225 | 2015-10 | https://x.com/chashichahi | https://pbs.twimg.com/profile_images/653507904754966528/kiWv937s_400x400.jpg |
| 18 | りんのなお | 3 | 318x318 | 2025-02 | https://x.com/futaba012362 | https://pbs.twimg.com/profile_images/1889940704241262594/qVVXh8VJ_400x400.jpg |
| 19 | 三木敏裕 | 3 | 218x218 | 2026-02 | 生成物から拾えない（SNS ブックの【2】で ID を見る） | https://pbs.twimg.com/profile_images/2020429074355945472/BtNSfGiT_400x400.jpg |
| 20 | 太田優介 | 2 | 174x174 | 2022-05 | https://x.com/gulu0115 | https://pbs.twimg.com/profile_images/1525097887100592129/J3hjwW_6_400x400.jpg |
| 21 | こうちゃん | 2 | 300x300 | 2025-07 | https://x.com/Miracle_Fusion | https://pbs.twimg.com/profile_images/1945408940109647873/Jpwh-D26_400x400.jpg |
| 22 | パタ☆ロッソ | 2 | 341x341 | 2026-08 | 生成物から拾えない（SNS ブックの【2】で ID を見る） | https://pbs.twimg.com/profile_images/2083683417988972544/gyKzzxn0_400x400.jpg |
| 23 | 近藤くみこ | 2 | 225x225 | 2015-10 | 生成物から拾えない（SNS ブックの【2】で ID を見る） | https://pbs.twimg.com/profile_images/655777975846080513/jWZ3GSln_400x400.jpg |
| 24 | 櫛田利太 | 1 | 240x240 | 2018-07 | https://x.com/kusshi95 | https://pbs.twimg.com/profile_images/1019291506052485120/QxU-gv9C_400x400.jpg |
| 25 | 虫眼鏡 | 1 | 345x345 | 2019-05 | 生成物から拾えない（SNS ブックの【2】で ID を見る） | https://pbs.twimg.com/profile_images/1130412320830525445/_MYAgFCD_400x400.jpg |
| 26 | 安田麻里菜 | 1 | 291x291 | 2020-11 | https://x.com/0530marina | https://pbs.twimg.com/profile_images/1323945252953059329/UQl__hF7_400x400.jpg |

- 「今の実寸」はどれも 348 未満（パソコン〈幅 1280・倍率2〉で 348px 要る）。「写真の登録の時期」は URL の番号から出した時期で、2015〜2018 年のものは今のアイコンが別の写真になっている見込みがある。2025〜2026 年のものは、今のアイコンそのものが小さい見込み
- X の ID を生成物から拾えない 5 件（JOKER・三木敏裕・パタ☆ロッソ・近藤くみこ・虫眼鏡）は、SNS ブックの【2】で ID を見る

#### D. 入れた後の確かめ

- 反映には再生成が要る（【4】を直しただけの日は再生成されない）。シートを読めるのは GitHub Actions の実行だけ
- 1回で済ませる道:
  - 案1（コードの直し）のマージより前に【4】を入れておけば、マージの push で `regenerate-page.yml` が saikyo_pages を作り直すときに【4】も読まれ、卓のページに両方が出る（追加の実行なし）。pro/・live/・title/ などの写真は、翌週月曜の定期の `all` の再生成で替わる
  - 案1 と別に急ぐなら「最強戦の再生成」（regenerate-saikyo.yml、cloudflare・regenerate オン）を1回。saikyo/ と pro/ が作り直される
- 平野さんが見る所: 再生成の後、表の各選手が出る卓のページ（例: 小山剛志は `https://ryoei.pro/saikyo/2019/20190223-s1-a.html` の「司会・実況・解説」）の写真が新しいアイコンに替わったか。替わっていなければ、【4】の名前の綴りか URL の形を見直す
- Code の確かめ: 再生成のコミットの差分で、26 件の写真の URL が【4】の値に替わったかを数え、新しい画像の実寸を測る（SNU-17 と同じ測り方）。取れない値は、翌朝の check-image-links.yml が #352 に「【4】手動補正の値が取れない」と出す

#### E. 【4】の代わりの案（決定は【4】。案として）

- 【3】のその人の行の「X画像URL」のセルを消すと、翌朝の毎日の更新が X API で今のアイコンの URL を書き直す（ID が同じでも前の値を残さない）。URL を写す手間が無く、後でアイコンが替わったときも自動の取り直しが効く。ただし今のアイコンも小さければ変わらない

- 判断が必要なこと:
  - 【4】の代わりに【3】の X画像URL を消す案（上の E）を採るか（決定は【4】への入力のまま。手間は E の方が少ない）
  - 手順書の B の 1・3 のブラウザの操作は未確認
- 未確認の項目: X の今のアイコン（X を開けない・X API を呼べない）、SNS ブックの【2】【4】の今の値（シートを読めない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1adc08ee）: https://github.com/retroeater/mj-logs/tree/main/guide/1adc08ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eb30465d.md

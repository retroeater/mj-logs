# サイトの調査・実測結果

このファイルは完了済み作業の記録。現状とルールは docs/handover.md。

---

### パフォーマンス

- **INPは458ms**（良好とされる200msの2倍以上）。ソート操作でのみ発生する
- 内訳は**描画443ms・JSの処理0.0ms**。JavaScriptは問題ない
- 原因は**1,102行すべてを描画し直すこと**。DOM操作の方法を2通り試したが
  （`DocumentFragment` / `replaceChild`）いずれも改善しなかった
- `content-visibility: auto` はスクロール時には効くが、DOM順序が入れ替わる場面では効かない
- **仮想スクロールは採用しない。** DOMにない行は Ctrl+F で見つけられなくなるため
- 根本解決は表示件数を絞ること（#24の五十音タブ）。新サイトで対応する

### ランキング系3ページ（houou_ranking / ouka_ranking / wrc_ranking）の性質

型Aの残り3ページ（すべてランキング系）は他と性質が違うため#7での
移行難度が高い。

- 共用している`league_ranking.js`（772行）は表示ロジックではなく
  **集計エンジン**。スプレッドシートから生データを取り、「通算得点」
  「期最高得点」「期連続浮き回数」「節単位浮き率」など9部門の指標を
  ブラウザ側で計算している
- 部門ごとにクエリが異なり、リーグごとに閾値も違う（期連続浮きの
  最小回数は鳳凰6、桜花・JWRC・特昇3 など）
- そのため移行は「行をHTMLにする」作業ではなく、**集計ロジックを
  Pythonへ移植する**作業になる。他の型Aとは性質が違い、分量も大きい
- 上位100件に絞る`DEFAULT_RANK_LIMIT`があるため、出力自体は小さい
- **進め方の案**: 9部門すべてを1つのHTMLに焼き込み、`?division=`を
  ページ内の表示切替パラメータとして扱えば、現在のURL形式を維持できる
- **検証の進め方**: 集計ロジックだけ先にPythonへ移植して結果を書き出し、
  現行ページの表示と突合して一致を確認してから、HTML生成とページ側の
  JSを作る。ロジックの誤りとマークアップの誤りを同時にデバッグしない
  ため

### 画像ドメインの実測結果（#9 の材料）

**2026-09-14、全27ページと`wayhome/`配下38ページの`<img src>`を機械的に
洗い出して更新した（11ドメイン）。** 初回は2026-09-12（12ドメイン）。
#3でjpml_prosのYouTube画像がAPI取得になり、`yt3.googleusercontent.com`が
消えて`yt3.ggpht.com`に一本化されたため。

```
for f in *.html wayhome/*.html; do grep -o '<img[^>]*>' "$f" | grep -o ' src="https\?://[^/"]*' | sed 's/.*\/\///'; done | sort | uniq -c | sort -rn
```

| ドメイン | 発生ページ |
|---|---|
| `img.youtube.com` | jpml_test / video_en / video_live / video_mtsuku / video_wayhome / wayhome/* / index |
| `pbs.twimg.com` | jpml_pros / jpml_titles / resource_logs / saikyo_mens / saikyo_results |
| `ron2.jp` | jpml_pros / jpml_test / jpml_titles |
| `abs.twimg.com` | jpml_pros（11件）/ saikyo_results（2件）。データ側13件が残っている（#135） |
| `yt3.ggpht.com` | jpml_pros（82件、YouTubeアイコンのすべて。#3） |
| `assets.st-note.com` | jpml_pros |
| `d2l930y2yx77uc.cloudfront.net` | jpml_pros |
| `stat.profile.ameba.jp` | jpml_pros |
| `kinmaweb.jp` | saikyo_results（1,326件） |
| `i.ytimg.com` | index |
| `www.icualumni.com` | index |
| `image.p-c2-x.abema-tv.com` | saikyo/<年度>/ の卓・対局のページ（ABEMA のサムネイル。2026-10-11 に足した、#502・#425。上の 2026-09-14 の実測の後。公開は #549） |

`yt3.googleusercontent.com`は2026-09-14時点でどのページにも出現しない
（`docs/`以外のリポジトリ全体を検索して0件）。以前はjpml_prosのYouTube
アイコン（シートN列の手入力URL）で使われていた。`data-fallback`属性の
外部URLは`img.youtube.com`のみ（video_wayhome）で、上表に含まれる。
Google Charts依存の6ページ（ブラウザ側で描画するため上のコマンドでは
拾えない）は、列が名前・期・リーグ・数値のみで、参照する「鳳凰」「桜花」
「JWRC」シートのA〜U列にも`<img`・外部URLを含むセルは無かった（2026-09-14確認）。

`video_live`には`hayabusa.io`が1件だけ混じっていた（スプレッドシートに
手入力されたもので、2026年9月10日に削除済み）。このように少数の例外が
紛れ込むため、#9でCSPの`img-src`を書くときは、生成済みHTMLから実際に
使われているドメインを機械的に洗い出すこと。

### favicon・apple-touch-icon の扱い（#174、2026-09-12）

**iOSはホーム画面アイコンのアルファチャンネルを扱わず、透過部分を黒で
合成する。** 紺の円＋白いRで四隅が透過だった apple-touch-icon.png は、
ホーム画面で黒い四隅が見える状態だった（角丸マスクはiOS側が後から掛ける）。
透過を保ったまま黒を消すことはできないため、四隅まで紺で埋めた不透明版
（180×180・RGB）に差し替えた。円の輪郭はiOSの角丸マスクが代わりを果たす。

- **favicon.ico は透過のままでよい。** ブラウザのタブは透過を正しく扱う
  ため、丸く表示されるのが正しい挙動。2026-12-19 に、暗いタブで紺の丸の輪郭が溶けるため外周に明るい縁（#dbe4f5、16px は 1px・32px は 1.5px・48px は 2px）を足した（字と丸の中は変えない。CHAT-1219-SRV-71）
- **SVG のアイコン（`/favicon.svg`）を ICO の前に宣言する**（2026-12-19、CHAT-1219-SRV-71）。字は Alfa Slab One（SIL OFL 1.1）の「R」をパスにしたもの（フォントは配信しない）。
  中の `prefers-color-scheme` で、暗い配色では明るい丸（#dbe4f5）に紺の字へ入れ替える。宣言は `scripts/lib/page.py` の `HEAD_TEMPLATE` と、再生成の対象外のページ（404.html・start/・推しの1年）に手で置いた。ICO の行には `sizes="32x32"` を付ける（無いと Chrome が SVG より ICO を選ぶ。CHAT-1219-SRV-74）。検査は `scripts/tests/test_site_icon.py`
- **すでにホーム画面に追加済みのアイコンは差し替わらない。** 追加時点の
  画像が端末に焼き付くため、検証は削除→再追加で行う
- **link タグの無い下層ページからでも、iOSはルートの
  /apple-touch-icon.png をフォールバックで取得する**（jpml_pros.html
  から追加して実測）。現在 <link rel="apple-touch-icon"> は index.html
  にしか無いが、実害は無い
- **`/apple-touch-icon-precomposed.png` も直下に置く（中身は `apple-touch-icon.png` と同じ。転送にはしない）。**
  iOS が探しに来て、CHAT-1215-ANL-04 で32日に850件の 404 になっていた（2026-12-17、CHAT-1217-RDR-11）。`-240x240` の付いた名前は置かない
- アイコン名は各ページの title 先頭から取られる（上記の例では
  「プロ」）。jpml_pros.html はこの名前を
  `<meta name="apple-mobile-web-app-title" content="連盟プロ">` で
  個別に固定した（#177、2026-09-13）。他26ページ＋wayhome 38枚が使う
  共通の HEAD_TEMPLATE 側は未対応のまま。全ページに広げるかどうかは
  別issueで判断する
- **iOS 17以降、「ホーム画面に追加」ダイアログに「Webアプリとして開く」
  トグルがあり、既定でオンになっている（#177の実機確認、2026-09-13）。**
  `apple-mobile-web-app-capable` を宣言していなくてもこのトグルは表示
  され、既定でオンのため、スタンドアロン起動にするかどうかは実質
  ユーザー側の選択になっている。宣言の有無でこのトグルをオフには
  倒せない。「宣言しなければスタンドアロンにならない」という前提は
  誤りだった（#177の「前提と限界」に書いた理由づけの訂正。capableを
  追加していない結論自体は変わらない）
- **theme-color は manifest と別に入れた**（系統ごとの値。docs/notes/design.md の
  `theme-color` の行、2026-12-11、#271）。iOS 26 以降の Safari は theme-color を
  使わず、ページの背景の色から帯の色を決める（確かめた範囲。Apple の公式の
  告知は無い。WebKit Bugzilla 301756、Apple Developer Forums の thread 801239）。
  効くのは主に Android の Chrome など

**見送った項目**:

- Web App Manifest。PWA化を却下済みのため見送り。Androidもmanifestが
  なければ apple-touch-icon を拾うため、アイコン品質の面では不要
  （theme-color は上の箇条のとおり別に入れた）

### index.html の特殊性（#15）

解消済み（2026-12-09、#101）。テンプレート（BootstrapMade の iPortfolio）由来のトップを生成物の新トップに替え、専用のライブラリ（glightbox・aos・isotope-layout・waypoints・typed.js・purecounter、計232KB）と `index.css`・`index.js` を消した。

**ライセンス上の制約**: 無料ライセンスのため、フッターの
「Designed by BootstrapMade」は削除できない。
テンプレートから離れれば制約もなくなる。

**トップページの位置づけ（決定済み）**: 個人の実績を見せる場。
選手データベースはポートフォリオを構成する要素の一つ。

### SEO

- **`llms.txt`を設置した（2026-09-12、#161）。** #161は元々SEO/AIO施策10件には
  含めていなかった項目（主要なAI検索が現時点で参照している証拠が弱いため）だが、
  導入コストがほぼゼロなことから改めて実施することにした。生成スクリプトは
  作らず手書きの静的ファイル1枚に留めている（新サイトのビルド#21側で自動生成
  する余地を残す判断）。更新時はCLAUDE.mdの「CLAUDE.md / handover.mdの更新
  ルール」節のとおり、ページ増減のたびに手動で追随させる必要がある
- Search Console のデータで、**検索結果に出た22URLのうち14件が `?name=` 付き**だった。
  訪問者は特定の選手を探して来ている
- **CTRは約4%**（表示48回・クリック2回）。掲載順位は1〜12位と悪くない。
  ただし**これは2026-09-09時点の未確定値**。GSCのデータは後から埋まるため、
  2026-09-12に取り直すと2026-09-06の1日だけで48表示ある。エクスポートは
  `docs/gsc/`、詳細は#142参照
- 原因は `<title>` と考えられ、#5で26ページ分を整備した。効果測定は#142で行う
- 削除済みURL（`jpml_articles.html` 等）へのアクセスは**0件**だった
- Search Console にインデックスされているのは **`.html` 形式のみ**。
  拡張子なしURLは1件も登録されていない（#89の判断根拠）
- `?name=` 付きURLの中身は「上位が突出せず裾野が広い」分布。
  元氏なづは・白銀紗希・野村駿・猿川真寿・如月明日香などが
  1〜3回ずつ。選手個別ページを作る構想（新サイト）の後押しになる
- **#142 初回計測（2026-09-12、handoverへの追記）**: GSCのデータ開始が
  2026-09-06、title整備（#5）の適用が2026-09-09のため、変更前として
  使える期間は3日しかなく、28日 vs 28日の比較は成立しない。09-06〜09-08
  （表示128・クリック3・CTR 2.3%・順位9.1、確定）と09-09〜09-11（表示71・
  クリック4・CTR 5.6%・順位11.4、**未確定＝GSCデータがまだ埋まっていない**）
  を並べたが、母数が極小（クリック3件と4件）かつ直近3日は点線データのため、
  この数字からは結論を出さない。2回目の計測は次の項目（2026-10-09）。
  詳細は#142のコメント参照
- **#142 2回目の計測（2026-10-09 取得、期間 2026-09-09〜10-06＝title整備から28日）**:
  変更後28日は クリック109・表示2,582・CTR 4.2%・順位10.3（1日あたり 3.9クリック・92.2表示）。
  変更前3日（09-06〜09-08）は 3・128・2.3%・9.1（1日あたり 1.0・42.7）。
  1日あたりは増えたが、変更前がクリック3件だけで CTR の95%区間（約0.8〜6.7%）が
  変更後（約3.5〜5.1%）と重なり、サイト全体の公開ページが増えた時期でもあるので、
  **title整備の効果とは言えない**（言えるのは「整備後の期間は表示・クリックが増えている」まで）。
  順位は母集団が変わるので比べない。日別は取っていないため直近3日の欠けは確かめていない。
  #5の再オープン分（短いtitleの共通末尾）は適用日が#5から読めず、別表にしていない。
  表は `docs/gsc/2026-10-09/title-effect.md`。次は2026-11-01の月次の取得（#269）
- **title/ の公開（2026-09-28）前後の着地先（同、`docs/gsc/2026-10-09/tournament-queries.md`）**:
  大会名クエリ12行（11クエリ）は表示337・クリック2で、11行（表示336）が
  `houou_ranking.html?sheet=鳳凰` に着地したまま（10-01 の取得は336。重なる期間が長く、変化と言えない）。
  (1) title/ は入口 `title/` だけが出た（表示48〈10-01 の取得では9〉、クエリは「麻雀 タイトルホルダー 一覧」14・"jpmdl" 7 ほか）。
  大会ページ・期ページは0件。(2) 鳳凰の `houou_ranking.html?sheet=鳳凰` の表示は 555 → 558 で減っていない。
  (3) 「女流桜花」「十段位」を含むクエリは今回も0件。#459から引き継いだ項目:
  「鳳凰位 歴代」などは `title/houou/` へ移らず `houou_ranking.html` に着地し続けている
  （表示177）。`houou_ranking.html` の title・description を #5 で検討する根拠になる（直していない）
- **最強戦（saikyo/）配下の表示（同、`docs/gsc/2026-10-09/saikyo-pages.md`）**:
  sitemap-saikyo.xml の17ページ合計で表示1（`/saikyo/2026.html?match=20260920`、クエリ「超頭脳合戦」、クリック0）。
  表示の無いページは登録されていないとは限らない。URL検査での再確認は2026-10-21（#511）
- **#142 3回目の計測（2026-11-01 取得、期間 2026-10-02〜10-29）**:
  クリック375・表示11,653・CTR 3.2%・順位9.2（1日あたり 13.4クリック・416.2表示）。前の回（09-09〜10-06）は
  109・2,582・4.2%・10.3。CTR の低下は表示されるページ・クエリが増えた（母集団が変わった）ためと読め、
  期間中に houou/ の公開（2026-10-16、#540）もあったので、**title整備の効果とは言えない**のは前の回と同じ。
  (2) 「鳳凰位 歴代」は旧 `houou_ranking.html` から301の転送先 `houou/ranking/total/` へ移った（表示115）が、
  `title/houou/` へは移っていない。(3) title/ の大会ページ・期ページが初めて出た（31ページ・表示752、入口 `title/` は146）。
  (4) saikyo/ は102ページ・表示987。(5) `houou/players/` は表示1,096、旧 `houou_leagues.html` も161残る。
  表は `docs/gsc/2026-11-01/title-effect.md`（大会名クエリは `tournament-queries.md`、saikyo/ は `saikyo-pages.md`）
- **`sitemap-pages.xml`がGSCで「型: 不明 / 1件のエラー」になっていた
  （2026-09-12、#162の本番検証で発覚）。** 原因は冒頭のXMLコメント内に
  あった「`regenerate.py --list`」の`--`。XMLコメントは`--`を含められない
  決まりで、`xml.etree.ElementTree`でもパースエラーになることを確認した。
  **この`--`は#162より前、#121（`fde321c`）の時点から存在していた**
  （#162のサイトマップインデックス化で複製されただけで、#162が原因では
  ない）。`regenerate.py --list`→`regenerate.pyの一覧オプション`に書き換えて
  解消した。再発防止として、`regenerate-page.yml`のサイトマップ更新後と
  `scripts/generate_wayhome_episodes.py`のサイトマップ書き出し前に、
  3ファイル（`sitemap.xml` / `sitemap-pages.xml` / `sitemap-wayhome.xml`）の
  well-formedness確認を追加した（壊れていれば止まる）

### URLパラメータの棚卸し（#7）

各ページの `?name=` `?tag=` 等が、他ページからのリンクで実際に使われて
いるか調べた結果。**2026-09-11に方針が決まり、この表は内部リンクの有無の
記録として残す（下記参照）。削除はしていないし、今後もしない。**

**内部リンクがあるもの（残す）**

| リンク先 | パラメータ | 件数 | 発生元 |
|---|---|---|---|
| `jpml_pros.html` | `name` | 1,099 | `jpml_titles` の各行 |
| `houou_leagues.html` | `name` | 716 | `jpml_pros` |
| `houou_results.html` | `name` | 691 | `jpml_pros` |
| `jpml_titles.html` | `name` | 419 | `jpml_pros` |
| `video_live.html` | `name` | 319 | `jpml_pros`（**移行済み**） |
| `ouka_results.html` | `name` | 178 | `jpml_pros` |
| `ouka_leagues.html` | `name` | 178 | `jpml_pros` |
| `saikyo_results.html` | `tag` | 156 | `jpml_pros`（**移行済み**） |
| `resource_logs.html` | `name` / `tag` | 1 + 16 | ページ内にハードコード |

**内部リンクが見つからないもの**

| ページ | パラメータ |
|---|---|
| `jpml_pros` | `place` / `league` / `ouka` |
| `jpml_titles` | `tag` |
| `jpml_test` | `name` |
| `houou_results` / `ouka_results` | `class` |
| `league_ranking`（ランキング3ページ） | `division` / `name` |
| `saikyo_results` | `name`（**移行済み**。バグ修正あり、下記参照） |
| `saikyo_mens` | `name` / `tag`（**移行済み**） |
| `rh_paifu` | `name`（**移行済み**。2026-11-06 にページを廃止、404、#673） |
| `video_en` / `video_mtsuku` | `name`（**移行済み**） |
| `wrc_results` | `name` |

**照合方法の差と、リンク元・件数の調査（2026-09-24、ebf82608 の生成物）。**
全ページの JS を読み、生成物の `?` 付きリンクを数えた。そろえ方の決着は案A（`docs/notes/saikyo-page-design.md`・#410・#415）。
全文（照合の表・リンク元の表・同姓同名と表記ゆれの実例）の出典: CHAT-0924-TQ-09
（[削除前のログ](https://github.com/retroeater/mj/blob/c73e1800a3bcc183b6ab6ae29a88863dd0d37e96/docs/logs/CHAT-0924-TQ-09.md)）。

- 選手を指すパラメータは3通り: `?q=`（title/・live/）、`?player=`（saikyo/）、`?name=`（旧来の表のページ）。入力に合わせて URL を書き換えるページは無い
- 照合の違い:
  - 部分一致・空白区切りの AND・NFKC と小文字化: title/ と live/ の `?q=`（title/ は大会名・期・年も引く）
  - 部分一致・NFKC と空白除去と小文字化（1語）: saikyo/ トップの `?player=`（旧 `?tag=` も受ける、#350）
  - 部分一致・小文字化だけ: jpml_pros の `?name=`、jpml_test・video_live・video_en・video_mtsuku・rh_paifu の `?name=`（`table.js` の `data-filter-param`）、`*_ranking` の `?name=`（Google Charts の StringFilter の初期値）
  - 完全一致: jpml_titles・resource_logs・saikyo_mens の `?name=`（`table.js` の `data-name-mode="exact"`）、`*_results` の `?name=`（シートへの問い合わせ）、`*_leagues` の `?name=`（JSON のキー）、saikyo/ 年度ページの `?match=`
- リンク元の件数（おもなもの）: live/ の個別ページ → live/ トップ `?q=` 3,793、jpml_titles → jpml_pros `?name=` 1,103、jpml_pros → houou_leagues 716・houou_results 691・jpml_titles 422・video_live 319・ouka_results と ouka_leagues 各178・saikyo/ `?player=` 156。title/・saikyo/・live/ の間のリンクにパラメータ付きの URL は無い。sitemap*.xml・llms.txt にも無い
- 完全一致で困る場面: 同姓同名は「プロ」1,100名・title/ 581人・saikyo/ 440人のどれにも無い。改名は「別名」タブ16行（title/ は吸収するが旧来の表は旧名のまま、#222）。表記ゆれは live/ に「高」6件・「髙」2件（部分一致でも寄らない、#415。2026-12-14 から検索は字体の表〈`assets/search_match.js`〉で寄せる。データの表記のゆれはシートで直す）
- サイト独自の選手の固定 ID は無い（龍龍の ID は1,100名中844名だけ）。ID で指す案は #219 と一緒に決める

**`video_wayhome`だけは2026-09-12（#162）に`?name=`の受け入れを廃止した。**
他ページと違い一覧・引き継ぎの対象から外れている。理由と経緯は本節末尾
（「2026-09-11、#113の判断」の段落の後）参照。

内部リンクがないことは「不要」を意味しない。Search Consoleのデータで
「検索結果に出た22URLのうち14件が`?name=`付き」と分かっているが（SEO節）、
どのページのものかは未確認。消すと検索流入が全件表示に落ちる恐れがある。

**`saikyo_results.html`の`?name=`にはバグがあった（2026-09-11、実機確認・移行時に修正）。**
旧JS（`saikyo_results.js`）はコメントで「A 対局日 / H 名前」と列の意味を
書きながら、実際のクエリは `AND A = "..."` で対局日（A列）に対する完全一致に
なっており、名前（H列）は一度も参照されていなかった。gh-pages版で実機確認
（実在の選手名を指定すると0件、実在の対局日を指定するとヒット）して再現も
取った。**削除すると検索流入がどうなるか判断できない**ため、パラメータ自体は
残しつつ、コメントが示す「本来意図されていたはずの挙動」（H列＝名前の完全
一致）に修正して移行した（`scripts/generate_saikyo_results.py`）。バグの
再現はしていない。#122（Search Consoleの`?name=`付きURL調査）に関連する
可能性があるため、#7にコメントで記録した。

**2026-09-11、#113の判断（canonicalなし）に合わせて、URLパラメータは
残り8ページも一律そのまま引き継ぐことに決めた。** ページごとに個別判断する
運用は終了。#122（Search Consoleでの内訳エクスポート）は削除判断の前提では
なくなり、新サイト設計用の基礎データ取得に目的が変わった。
`resource_logs`は移行済み・内部リンク（名前セレクトボックス3件・
タグリンク16本）は静的HTMLへそのまま引き継いだ。`video_wayhome` /
`video_en` / `rh_paifu` / `saikyo_mens` / `video_mtsuku`
（2026-09-11移行）はいずれも`?name=`パラメータをそのまま引き継いだ
（`saikyo_mens`は`?tag=`も）。

**2026-09-12（#162）、`video_wayhome`だけこの方針を覆し`?name=`の受け入れを
廃止した。** GSCの検索結果に`video_wayhome.html?name=...`の形では出ておらず、
平野さんが使う想定もないことを確認した上での判断（上記「一律そのまま
引き継ぐ」から唯一の例外）。`video_wayhome.js`の`#info_filter`への初期値
付けを削除し、URLの`?name=`は単に無視される（絞り込み欄自体は残る。
入力しても検索結果には影響しない）。これにより#159（`?name=`付きURLから
選手個別ページへの301マッピングを設計する）が検討していた「一覧ページの
`?name=`→個別ページ」パターンのうち、少なくとも`video_wayhome`は対象外に
なった旨を#159にコメントで残した。

### 外部サービス

- **ron2.jp（龍龍）は `/wp-json/` が nginx の段階で403。** HTMLページは200で取得できる。
  そのため龍龍画像の同期確認（`check_ron2_images.py`。2026-09-28 に廃止）はHTMLを解析していた
- X・note の画像を自サイトで再配信することは**規約上グレー**。著作権も選手個人にある。
  ron2.jp の845枚は連盟の資産なので、そこだけなら許諾のハードルが低い（#25は保留）
- **Supabase の無料枠は1週間アクセスがないと自動停止する**ため却下した
- microCMS はメンバー数が有料プランでも3人のため却下した

### リンクの配色（#26/#108、2026-09-12）

`.mj-table` 内のテキストリンクがBootstrap既定色 `#0d6efd` のままで、偶数行
`#fafafa` に対して4.31:1・ホバー行 `#d6e9f8` に対して3.62:1しかなく、
WCAG AA(4.5:1)を割っていた（#108で発見。白地単体では4.50:1でぎりぎり
AAは満たしていたため見落とされていた）。#26（リンクの見た目をモダンにする、
移行前タスク28）と合わせて紺寄りの `#14459b` に変更し、同時に下線位置の
調整と画像専用リンクの下線除去も行った。style.cssのみの変更で、
64ページとも読み込むため再生成は不要。

**3背景でのコントラスト比**（偶数行は #345 以降の値）

| 背景 | 色 | コントラスト比 | 判定 |
|---|---|---|---|
| 白 `#ffffff` | `#14459b`（通常） | 8.92:1 | AAA |
| 偶数行・見出し `#f2f2f2` | `#14459b`（通常） | 7.97:1 | AAA |
| ホバー行 `#d6e9f8` | `#0d2f6e`（ホバー） | 10.23:1 | AAA |

WCAG 2.1のrelative luminance式（sRGBガンマ補正込み）で計算した値。いずれも
AA(4.5:1)はもちろんAAA(7:1)も上回る。#108 当時の偶数行は `#fafafa`（8.55:1）。

`jpml_pros.html` をlighthouse CLIで再計測し、`color-contrast` 監査が
fail→passになったことを確認済み。詳細は `docs/lighthouse-baseline.md`
「リンクの配色（#26/#108）」を参照。

**Bootstrap変数を上書きした理由**

`a{ color: ... }` と直接書かず、`:root` で `--bs-link-color` /
`--bs-link-color-rgb` / `--bs-link-hover-color` / `--bs-link-hover-color-rgb`
を上書きした。Bootstrap自身の `a:hover { --bs-link-color-rgb: var(--bs-link-hover-color-rgb); }`
という仕掛けと、`.mj-video-page a:not(.mj-video-btn)`（詳細度0,2,1）などの
既存の上書きを、どちらも変更なしでそのまま活かせるため。`-rgb`と非-`rgb`の
両方が必要なのは、`a{}` 自体は`-rgb`版（`rgba(var(--bs-link-color-rgb),
...)`のような形）を、`.btn-link`や`.nav`系は非-`rgb`版を参照していて
片方だけでは食い違うため。ナビ（`.nav-link`/`.dropdown-item`/`.navbar-brand`）
は`--bs-navbar-*`/`--bs-dropdown-*`を使うため影響を受けず、濃色固定の
`video_wayhome.html`と`wayhome/`配下38枚も`--mj-v-accent`(`#7fb3d5`)を使う
ため影響を受けない。CDPで実測し、両方とも変更前と同じ色のままであることを
確認した。

**`a:has(> img)` で下線を消した判断**

画像だけを包むリンク（アイコン・サムネイル、全26ページ+wayhome/配下38枚で
10,604本）は下線を消した。下線は「リンクである」ことを色以外の手段で示す
ために文字リンクには必要だが、画像リンクは画像自体がその手掛かりになる
ため不要（48pxの選手アイコンや16pxのリンクアイコンの真下に線が1本入って
いるだけの状態だった）。`img`が`<a>`の直下にない例が0件であることを
確認したうえで`>`で絞っている（画像と文字が混在するリンクの下線は残す
ため）。`.mj-plain`（`resource_logs`の2,576本など）は元々
`text-decoration: none`のみで下線を持たないため対象外・影響なし。

**表の背景色の方針（#344/#345、2026-09-16）**

- `.mj-table` の表の文字（本文 `#212529`・リンク `#14459b`・ホバー中のリンク `#0d2f6e`）は
  WCAG AAA（7:1）を満たす。並べ替えボタンのフォーカス枠 `#1B3B6F` は 1.4.11（3:1）を満たす。
  新サイトでも同じ基準を引き継ぐ
- 縞模様（偶数行）と見出しの背景は `#f2f2f2`（#345）。表に出る文字色が上の2色（＋ホバー）だけであることは、
  `.mj-table` を使う12ページの計算済みスタイルを headless Chrome で全件集計して確認した（#344）
- **AAA を保てる上限は `#e4e4e4`**（リンク 7.02:1。`#e3e3e3` では 6.95:1 で割る）。境界を決めているのはリンク色。
  #344 でこの境界値にしたが、本番で重く見えたため #345 で `#f2f2f2` にした。値を変えるときは style.css のコメントを参照
- **縞模様そのものにはWCAGの数値基準は無い。** 行を見分ける手掛かりで、理解に必須の図形（1.4.11 の対象）ではないため。
  白との比は `#f2f2f2` で 1.119:1

| `#f2f2f2` に対して | 比 | 基準 |
|---|---|---|
| 本文 `#212529` | 13.78:1 | AAA 7:1 |
| リンク `#14459b` | 7.97:1 | AAA 7:1 |
| ホバー中のリンク `#0d2f6e` | 11.38:1 | AAA 7:1 |
| フォーカス枠 `#1B3B6F` | 9.86:1 | 1.4.11 3:1 |

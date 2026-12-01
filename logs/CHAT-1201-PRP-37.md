# CHAT-1201-PRP-37

- 着手日時: 2026-12-01
- 対象issue: #641
- ブランチ: work/1101-prp-pub
- 着手時HEAD: 8ad7c5dfa

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチ work/1101-prp-pub に cloudflare（11/4 以降の約2,000コミットと、公開の前に入れた変更）を取り込み直し、公開の段の変更を今の形に通し直す。マージはしない Chat-Ref: CHAT-1201-PRP-37 マージ: 判断待ちで止まる（このブランチのマージが pro/ の公開になる。告知動画の後に、別の指示でマージする） 貼る時機: いつでも（新しいセッションを推奨〈衝突が多く、読む量が多いため〉。毎朝の作り直し〈日本時間の朝6時〜8時ごろ〉と重なる時間は避ける） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（公開の準備のため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なので merge で取り込む（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。衝突の解き方は下の「決定」と「前提」のとおり。そこに書いていない衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-33・CHAT-1201-PRP-36 のログの `## 報告` で、公開の前に入れる変更（画面: PRP-23・25・26・31、AI 検索: PRP-29・35）が cloudflare に入っていることを確かめる（入っていなければ何もせず止まる）。CHAT-1104-PRP-20 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1201-PRP-37` を足して push する。

目的
公開の日を「公開のマージを1本出すだけ」にする。公開のブランチは 2026-11-04（CHAT-1104-PRP-20）のままで、cloudflare から大きく遅れている。cloudflare の今の形を土台に、公開の段の変更（pro/ を外に見せる変更と、公開中のページから pro/ の個別ページへ人を送る変更）を通し直す。番号は CHAT-1130-PRP-21 のログの「5. レビューの表」の番号。
決定（平野さん）

* 2026-11-30（O7）: 取り込み直しは、cloudflare の今の形を土台に、公開のブランチの変更（個別ページへのリンクなど公開の段）を通し直す形で Code が解く。解いた箇所はログに引用し、書いていない衝突は止まる
* 2026-11-30（S6）: 個人成績の名前の面は「写真＝連盟プロの個別ページ、アイコン＝SNS」。在籍者（slug がある人）は写真が `/pro/<slug>/` へ、それ以外は写真にリンクなし。SNS のアイコンはどちらも出す（鳳凰戦・女流桜花・WRC リーグ・WRC-R・最強戦で同じ形）
* 2026-11-30（S11）: 成績ページの写真から個別ページへのリンクに、押したときの反応を最強戦と同じ形で足す（読み上げの文は「<名前>の連盟プロのページ」のまま）
* 2026-11-30（E19）: 写真のリンク切れの点検は続け、対象を旧ページから pro/ に替える（公開のブランチの準備が今の形と合うかを確かめる）
* 2026-11-30（O13）: 退会・改名の後、成績ページと帰り道の写真のリンクが次の週次の作り直しまで 404 になりうる点は受け入れ、コードに `簡略化:` で上限を書く
* 2026-11-04〜12-01: cloudflare に未公開のまま入れたもの（PRP-11・13・17・23・25・26・31・33）と AI 検索（PRP-36）は、cloudflare の形を正とする。pro/ のトップの質問欄は戻さない
* 2026-11-04: live/ の公開のブランチとの衝突（`sitemap-pro.xml` と `sitemap-live.xml` を同じ行に足したもの）は両方を残す。docs/decisions・docs/logs の追記どうしは両方を残す
* この指示ではしないもの（次の指示で行う）: AI 検索の選手のカードの行き先と名簿の拡大（K1・K2・K3）、`llms.txt` の連盟プロの行の AI 検索の句（K10・E4）、末尾「/」の 301（L16）、公開の日の手順の更新（E8・E12・O11）

前提（チャット側。平野さんの決定ではない）

* 衝突の見込みと解き方の見立ては、PRP-21 のログの「2. 取り込みの見込み」と表の S1〜S4・L7・L8・L12・E2・E5・T1・O4〜O9 の行。生成物でない衝突は、最強戦の2ファイル（`scripts/generate_saikyo_pages.py`・`assets/saikyo.js`）・live/ の2ファイル・`llms.txt`・`docs/notes/github-actions.md` の見込み。11/30 以降の変更（`assets/league.js`・`scripts/generate_houou_pages.py`〈PRP-25〉、`assets/pro.js`・`scripts/generate_pro_pages.py`〈PRP-23・31〉、`style.css`〈PRP-26〉、`.github/workflows/regenerate-saikyo.yml`〈PRP-27・30〉）でも増える
* ファイルごとの向き:
   * pro/ の生成・JS・CSS・docs: cloudflare の形を土台に、`docs/notes/pro-pages.md`「未公開のまま入れたものと、公開のマージで入れるもの」の公開の段だけを通す（noindex を外す・canonical・`sitemap-pro.xml`・navbar の行き先・`index.html` のサイドメニュー・転送の Worker・OGP など）
   * 4大会と最強戦の名前の面: 上の S6 の形。slug の判定は `scripts/lib/pro_search.py`（`load_slugs()`・`page_path()`）。新しい判定は作らない
   * live/ の対局ページの選手のカード・title/ の期ページの決勝メンバー・順位変動・帰り道: cloudflare の今の形に、行き先（在籍者は `/pro/<slug>/`）だけを通す（PRP-19・20 の形）
   * `workers/ask/`・`assets/nav.js`・`assets/top_ask.js`・AI 検索のデータ: cloudflare の側をそのまま取る（この指示では変えない）
   * `llms.txt`: cloudflare の行を土台に、サイトマップの行の `sitemap-pro.xml` の句と、連盟プロの行（今の pro/ に合う文。質問欄の記述は入れない。牌譜の行は戻さない）だけを足す
   * ワークフロー・`scripts/update_sitemap_lastmod.py`・`check_image_links`: cloudflare の形を土台に、`sitemap-pro.xml`・pro/ の点検の対象だけを通す。`regenerate-page.yml` の冒頭のコメントの workflow_call の呼び出し元に、最強戦の再生成を書き足す（PRP-30 の報告。コメントだけ）
   * 生成されたページ・データ（pro/・title/・順位変動・4大会・live/・wayhome/・`sitemap*.xml`・`workers/pros-redirect/data.json`）: 解いた後のスクリプトで作り直す。`sitemap*.xml` の lastmod は手で書き換えない
* 区分②の行のうち取り込み直しで片付くもの（O3・O8 の pro の分・O20〜O24・E11・S17・S25・T16 など）は、PRP-21 の表の「Code の見立て」を読んで、この指示の中で一緒に片付けてよい（片付けた番号と、残した番号を報告に書く）
* 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）

手順

1. `origin/cloudflare` を取り込み、上の向きで衝突を解く。解いたファイルごとに、土台にした側・通した変更・解いた後の該当箇所の引用を `## 経過` に表にする。S11・O13 を入れ、検査を足す（足した検査は修正前のコードで失敗することを確かめる）
2. `regenerate-page.yml` で作業ブランチの全ページを作り直す（`check` で止まらないこと）。変えたワークフローは、docs/notes/github-actions.md「ワークフローを変更したとき」のとおり作業ブランチで手動実行して確かめる（`regenerate-sitemap.yml` で `sitemap-pro.xml` が読めること、`check-image-links.yml` を書き込まない形で動かして pro/ の節が出ること）
3. 確かめ: テスト（`python3 -m unittest discover -s scripts/tests` と `node --test 'workers/*/test/*.test.mjs'`）。cloudflare と作業ブランチの生成物の差分を、同じデータで比べて種類ごとに数えた表（PRP-21 の O20 の方法。見込み: pro/ は公開の段の差分、4大会・最強戦・live/・title/・順位変動・帰り道は在籍者の行き先、`sitemap-pro.xml`・転送の Worker のデータが新しいファイル。ほかが出たら止まる）。リンク先の slug に `pro/<slug>/index.html` が全部あること。プレビュー（付かなければローカル）で、`pro/`・`pro/sho.shiratori.23/`・4大会と最強戦の個人成績1つずつ・live/ の対局ページ1つ・title/ の期ページ1つ・帰り道の各話1つを、360px と広い幅・ライトとダークで見る。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。上の「決定」のうち docs/decisions に無いものを足し、`docs/notes/pro-pages.md`「公開のマージ」と #641 の本文を今の残りに合わせる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 0章の確かめで、公開の前に入れる変更が cloudflare に入っていない
* 上に解き方を書いていない衝突が出た（解かずに、衝突したファイルと両側の変更の要点を書いて止まる。上の向きで機械的に決まるものは進めてよい）
* cloudflare に未公開のまま入れたもの・AI 検索の変更が、取り込みの後で消えている・古い形に戻っている（公開のブランチの古い側を取ってしまった印）
* 生成物に、見込みで説明できない差分が出た。または、リンク先の slug に `pro/<slug>/index.html` が無いものが1つでもある
* テストが落ちる、`check` が止まる、ワークフローの手動実行が失敗する（取り込みと解き方で直せる範囲は直してよい。直せなければ止まる。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
* この指示では `cloudflare` へマージしない（完了の報告は「判断待ち」）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューの URL はターミナルにだけ書く。報告に、平野さんがプレビューで見るページと見どころを表で書く
* マージは冒頭の「マージ:」の行のとおり（しない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-37.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認（2026-12-01 10:11 JST）

- 「指示」欄の末尾は指示文の最後の行と一致（貼られた指示文は冒頭の雛形の行の改行が詰まって1段落になっていたので、そのまま写した。雛形の行〈Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ〉はそろっている。「作業ブランチの片付け」の行は無い〈止まらずに書く〉）。同じ Chat-Ref のコミットは無い。#641 は open
- PRP-33（画面: PRP-23・25・26・31、a414e7191..a0406bad4）・PRP-36（AI 検索: PRP-29・35、74107e1a2..55723e960）のログの `## 報告` で、どちらも cloudflare にマージ済み
- 作業ブランチ: work/1101-prp-pub はリモート・ローカルとも 8ad7c5dfa（同じ）。cloudflare から 2,174 コミット遅れ、cloudflare に無いコミット 116
- PRP-20 のログの状態に「 / 続き: CHAT-1201-PRP-37」を足し、このログと同じコミット（331558a52）で push。#641 に着手中のコメント（issuecomment-7297229356）

### 1. 取り込みと衝突の解き方（`git merge origin/cloudflare`、マージのコミット 8a033ba88）

衝突: 生成物 2,727（pro/ 849・houou/ 776・jwrc/ 341・live/ 335〈modify/delete 3件〉・wrcr/ 198・ouka/ 190・title/ 34・wayhome/ 3・saikyo/ 1）、サイトマップ 2、生成物でないもの 11。

| ファイル | 土台にした側 | 通した変更 | 解いた後の該当箇所 |
|---|---|---|---|
| 生成物（pro/・houou/・ouka/・jwrc/・wrcr/・live/・title/・wayhome/・saikyo/ の衝突したもの） | cloudflare | なし（後で Actions で作り直す） | — |
| `live/champions-league/29/f.html`・`30/f.html`・`live/masters/27/sf.html`（cloudflare で削除、公開のブランチで変更） | cloudflare（消す） | なし | 削除 |
| `sitemap-pages.xml` | cloudflare の lastmod | 公開のブランチの `jpml_pros.html` の項を外す（説明のコメントは自動で入った） | `<loc>https://ryoei.pro/</loc>` の lastmod は cloudflare の 2026-10-29。`jpml_pros.html` の `<url>` は無い。lastmod は手で書き換えていない（作り直しの後に同期が導く） |
| `sitemap-wayhome.xml` | cloudflare の lastmod | なし | 2か所とも cloudflare の値（2026-11-10・2026-11-25） |
| `scripts/generate_houou_pages.py` | cloudflare（`sns`） | `pro_search` の import | `from lib import ampai, check, houou_tab, live, meibo, pro_search, pro_sheet, ranking, results, sns  # noqa: E402`（`add_pro_slugs()`・`result_files(..., slugs)` は自動で入った） |
| `assets/league.js` | cloudflare（写真はリンクなし、`playerPhoto()` の1か所で決める形） | 在籍者（成績 JSON の `slug`）の写真だけ `/pro/<slug>/` へ（S6）。X への写真のリンクは戻さない | `playerPhoto(data)`: `if (!data.slug) { return image }` → `a.className = 'mj-houou-player-link'`・`href = '/pro/' + encodeURIComponent(data.slug) + '/'`・`aria-label = data.name + 'の連盟プロのページ'` |
| `style.css`（衝突なし。S11 で足した） | cloudflare | `.mj-houou-player-link:active > * { opacity: 0.7; }`（最強戦の `.mj-saikyo-n-avatar-link` と同じ形） | — |
| `scripts/generate_saikyo_pages.py`（4か所） | cloudflare（`records`・`sns_ids`・`load_sns_ids()`・添字8の `[X, note, YouTube]`・添字11の対戦相手・`"s"`） | 引数 `slugs` と添字12の slug（CHAT-1104-SKN-02 の決定） | `def players_data(matches, years, cs, divisions, profiles, records, sns_ids, slugs=None)`、行の末尾 `divisions.get(name), vs, (slugs or {}).get(name, "")])`、`write_menu()` の呼び出しに `pro_search.load_slugs()` |
| `assets/saikyo.js`（2か所） | cloudflare（`sns`・`vs`・`vsView()`・`snsIcons()`） | 分解に `slug`（添字12）、`renderPlayer()` の写真を在籍者だけ `/pro/<slug>/` へ | `const [name, …, last, sns, lines, divs, vs, slug] = p`、`if (p.slug) { a = el('a', 'mj-houou-player-link') … } else { head.append(image) }`。コメントの「写真〈リンクなし〉」を「在籍者は連盟プロの個別ページへ、ほかはリンクなし」に |
| `scripts/tests/test_saikyo_menu.py`（衝突なし・落ちた） | 公開のブランチの `PlayerSlugTest` | 8引数で呼び、`[11]` を `[12]` に（SKN-02 の記録どおり） | `g.players_data(matches, years, cs, {}, {}, {}, {}, {"A": "a.a.30"})`・`rows["A"][12]` |
| `scripts/tests/test_saikyo_vs.py`（衝突なし・落ちた） | cloudflare | 対戦相手を `p[-1]` でなく `p[11]` で読む（最後は slug になった） | 3か所 |
| `scripts/generate_live_pages.py`（2か所） | cloudflare（`live_candidate`・`live_extract` の import、対局者の無いページで節を出さない `if cards:`〈#682 No.29〉） | `pro_search` の import と `staff_cards(..., slugs)` | `from lib import check, live, live_candidate, live_extract, live_layer3, members, name_book, pro_search, x_images`、`staff = staff_cards(page, photos, book, prefix, slugs)` |
| `scripts/tests/test_live_pages.py`（末尾の追記どうし） | 両方 | cloudflare の続きの検査（同じクラスの続き）の後に、公開のブランチの `PlayerCardTest` を置いた。cloudflare の `EmptyPlayersTest` の `build_individual()` の呼び出しに `slugs` の `{}` を足した | — |
| `scripts/generate_pro_pages.py`（4か所） | cloudflare（旧名 `olds`・`old_names()`〈L6〉、トップの title `TOP_LIST_TITLE`・`og_title`〈E1〉、★の注記〈K11〉、索引の旧名の列） | 公開の段の `aliases`（301 の表の旧名）・canonical・索引の NAME・SLUG のコメント | `Site` は `plans, olds, aliases` の順、`return Site(..., plans, old_names(book), aliases)`、トップの `PageMeta(..., og_title=TOP_TITLE, canonical=TOP_URL)` |
| `llms.txt`（サイトマップの行） | cloudflare（「タイトル戦」の語） | 「、連盟プロのトップ・個別ページ（sitemap-pro.xml）」だけ | 「…放送対局のトップ・タイトル戦・期・対局のページ（sitemap-live.xml）、連盟プロのトップ・個別ページ（sitemap-pro.xml）」。連盟プロの行は公開のブランチの文のまま（質問欄の句なし、牌譜の行は無い） |
| `docs/notes/github-actions.md`（`check-image-links.yml` の行） | cloudflare（run-weekly の経緯） | ジョブ `check` の対象を pro/ に | 「連盟プロのトップ `pro/index.html` の X の画像（ジョブ `check`。2026-11-01 の pro/ の公開の準備で `jpml_pros.html` から移した、#641）」 |
| `docs/notes/pro-pages.md`（個別ページの title の行） | cloudflare（description の節の名前〈S15〉） | canonical の文 | 「canonical はトップ・個別ページとも自分自身（og:url と同じ値、K13・2026-11-01）」 |
| `docs/decisions/pros.md`（末尾の追記どうし） | 両方 | 公開のブランチの PRP-19・20 の節の後に cloudflare の PRP-21 以降 | — |

- 取り込みの後、AI 検索のファイル（`workers/ask/`・`assets/nav.js`・`assets/top_ask.js`・`scripts/generate_ask_data*.py`）は cloudflare と同じ（差分0）。cloudflare との差分（生成物・docs/logs・docs/decisions を除く）は公開のブランチの変更と同じ顔ぶれ（63ファイル）で、`assets/pro.js` はコメント1行、`style.css` は pro/ の見出しのコメントと S11 の規則だけ。未公開のまま入れたもの（PRP-23 の旧名・PRP-31 のサムネイル・PRP-26 の色の定義など）は cloudflare の形のまま
- O8: `regenerate-sitemap.yml` の well-formed の一覧は、公開のブランチの9つ（mtsuku・exam・live・pro を含む）で入った
- E19: `check_image_links.py` の対象は pro/index.html（公開のブランチのまま、自動で入った）

### 2. S11・O13 と検査（c58c048f0）

- S11: `style.css` の `.mj-houou-player-link:active > *`（上）
- O13: `scripts/lib/pro_search.py` の冒頭に `簡略化:`（成績ページ・帰り道は push と週次だけで作り直すので、退会・改名で pro/ の個別ページが消えると写真のリンクが次の週次まで 404 になりうる。詰めるなら、pro/ を作り直した日に slug の変わった選手の載るページも作り直す）
- `regenerate-page.yml` の冒頭のコメントに、最強戦の再生成からの workflow_call を書き足した（コメントだけ）
- 検査: `test_houou_pages.py` の `NameFaceJsTest.test_member_photo_goes_to_pro_page`（`playerPhoto()` を node で動かし、slug のある人は `<a class="mj-houou-player-link" href="/pro/<slug>/" aria-label="<名前>の連盟プロのページ">`・新しいタブにしない、`style.css` の押したときの規則）。cloudflare の `league.js`・`style.css` に戻すと落ちる（errors=1）。slug の無い人がリンクにならない検査は cloudflare の `test_photo_is_not_a_link` がそのまま通る

### 3. 生成と、変えたワークフローの手動実行（作業ブランチ）

- 起動の前に動いている実行が無いことを確かめた。`regenerate-page.yml` の `all` はスプレッドシートを読むだけ
- `regenerate-page.yml` `all`・`check: true`（run 46552406136）success・「止まるページなし」→ 本生成（run 46552935266）success、コミット 21b24c56d（10:23〜10:26 JST）
- `regenerate-sitemap.yml`（run 46554557834）success: well-formed の一覧に `sitemap-pro.xml` を含めて読めた。lastmod の同期は「変更なし」
- `check-image-links.yml`（run 46554719443、`dry_run: true`）success: ジョブ `check` は pro/index.html の画像 845件を確認・切れ0（E19）。書く手順は dry-run で、#352（closed、最終更新 11/15）は変わっていない。`saikyo`・`sns_book` も success
- `regenerate-page.yml` の新旧の比べ（`dry_run`＋`compare_ref` に cloudflare の SHA、run 46553507855）は、作業ブランチの生成物をコミットした後なので「両方の生成で変わったファイル」しか出ず（48件、どれも行き先の差）、全体の比べにならなかった。代わりに下のとおりコミット済みの生成物を直接比べた

### 4. 生成物の差分（cloudflare と作業ブランチ、最後の取り込みと作り直しの後）

比べ方: cloudflare と作業ブランチの生成物を1ファイルずつ、見込みの変更（pro/ の noindex を外す・canonical・OGP の画像の場所、写真・カードのリンクの行き先〈`https://x.com/…`・新しいタブ・読み上げの文 ↔ `/pro/<slug>/`〉、リンクの無い行が `<div>` から `<a>` になる差、JSON の `slug`、最強戦の行の添字12）をならして、同じになるかを見た（スクリプトは scratchpad、結果はこの表）。

| 種類 | 変わったファイル | 見込みどおり | 残った差とその理由 |
|---|---|---|---|
| pro/ | 1,099 | 1,099 | なし（noindex を外す・canonical・`img/ogp/pro/`） |
| houou/・ouka/・jwrc/・wrcr/ の JSON（results・race） | 776・198・343・198 | すべて | なし（在籍者に `slug`） |
| saikyo/players/index.html | 1 | 1 | なし（462人すべて13要素、slug あり158人） |
| live/ | 965 | 965 | なし（選手・実況・解説のカードの行き先）。最初の比べでは 49ファイルに、cloudflare の 09:13 JST の作り直しの後に元のシートで足された動画1本（WRC 第3回 予選 1回戦 初日、森山茂和ほか）の差があったが、取り込み直しの後は消えた |
| title/ | 329 | 229 | 100: 行の右端の `mj-saikyo-n-chev`（リンクの行は ›、リンクの無い行は幅だけの `mj-title-chev-space`）の差。リンクの有無に伴うもので見込みの内 |
| wayhome/ | 46 | 0 | 46: 写真の読み上げの文「<名前>さんのX」→「<名前>さんの連盟プロのページ」。リンクの行き先に伴うもので見込みの内 |
| 新しいファイル | 2 | — | `sitemap-pro.xml`（1,099件）・`workers/pros-redirect/data.json` |
| ほか | `index.html`・`jpml_pros.html`（OGP の画像の場所）・`navbar.js`・`llms.txt`・`sitemap.xml`（`sitemap-pro.xml` を足す）・`sitemap-pages.xml`（`jpml_pros.html` を外す）・`sitemap-live/saikyo/title/wayhome.xml`（作り直したページの lastmod を同期が導いた値） | 公開の段 | — |

- リンク先の slug: live/・title/・wayhome/・saikyo/・top の HTML の `/pro/<slug>/` 1,098種類と、JSON の slug 758種類のすべてに `pro/<slug>/index.html` がある（欠け0）
- pro/ の noindex: 0件（公開の段で外した）

### 5. プレビュー（Workers Builds: mj success、UA に mj-internal）

360px（ライト・ダーク）と 1024px（ライト）で開き、要素の有無・リンク・はみ出しを機械で見て、画面写真を目で見た。

| ページ | 結果 |
|---|---|
| `/pro/`・`/pro/sho.shiratori.23/` | noindex なし・canonical は自分自身・はみ出しなし |
| `/houou/players/?name=白鳥翔`・`/ouka/players/?name=魚谷侑未`・`/jwrc/`・`/wrcr/`・`/saikyo/players/?name=白鳥翔` | 名前の面の写真が `/pro/<slug>/`（読み上げ「<名前>の連盟プロのページ」、新しいタブにしない）、SNS のアイコンはそのまま |
| `/live/gpmax/11/b16-a.html` | 選手のカード6枚が `/pro/` へ |
| `/title/houou/42.html` | 決勝メンバー4人が `/pro/` へ |
| `/wayhome/8w7SW0XgX64.html` | 写真が `/pro/sho.shiratori.23/` へ |

### 6. 差分レビュー（新しい文脈のサブエージェント、1回）

- must-fix なし。should-fix 3件を直した: (1) マージの後に cloudflare が16コミット進み、`generate_log_pages.py` の `HIDDEN_POSTS` などが「消えた」ように見える → もう一度取り込んだ（f2adef227。衝突は生成物の `live/wrc/3/q.html` だけで、cloudflare 側を取り `live_pages pro_pages` を作り直した、run 46556616351・コミット 27bd53cb8） (2) `docs/notes/static-generation.md` の pro/ が「noindex・メニュー未掲載」のまま → 公開の形に、`sitemap-pages.xml` の件数を 53件に (3) O13 の `簡略化:` で saikyo/ を週次だけと書いていた → 毎朝作り直すが pro/ より先、と書き分けた（94e55cb35）
- nit: `players_data()` の docstring の「最後から2番目」→「添字11」に直した。`jpml_pros.html` の 301 は Worker だけが担う（平野さんの作業 P1 の前にマージしても旧ページが出るだけで壊れない）→ 報告に書く
- 確かめられたこと: AI 検索のファイル・`_redirects`・`_headers`・`wrangler.jsonc` は cloudflare と差0／cloudflare が足したもの（pro/ の旧名・title・★の注記、最強戦の SNS・対戦成績、live/ の `if cards:` など）はすべて残る／変えた関数の呼び出し元はすべて新しい引数／公開ページに `jpml_pros.html` への href は無い／テスト全件 OK

### 7. 文書・issue

- `docs/notes/pro-pages.md`「公開のマージ」を今の残りに直した（23669f6b2）。`docs/notes/static-generation.md`（94e55cb35）
- #641 の本文: O7・L1・T6・T7・S6・K11・E1・L6・S8・S11・T3・K4・K5・K8・T13・T15・E19 に [x] を付け、入れた指示を書き添えた。「公開の後に回す」に PRP-25 の共通の部品の件を足した
- docs/decisions/pros.md に PRP-37 の節（a5d53928b）。S6・S11・E19・O7・O13 は 2026-11-30 の節に既にある
- 区分②の片付け: O3（Python 3.14 の上で全テスト OK）・O8（`sitemap-pro.xml` とほか3つ）・O20（生成物の比べを上の方法で）・O21（変えたワークフローを手動実行）・O22（static-generation.md）・O23（pro-pages.md）・O24（#641 の本文）・E11（Worker の Spend limits は文書のまま、触らず）・S17・S25・T16（取り込みと作り直しで済んだ）・O4・O5・O6（取り込みで済み、確かめた）。残した: K1〜K3・K10・E4・L16・E8・E12・O11（次の指示）

## 報告

- 状態: 判断待ち / 続き: CHAT-1201-PRP-38
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-37.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: プレビューあり（URL は最終報告）。この版の印: 成績ページの名前の面の写真を押すと pro/ の個別ページへ移り、pro/ に noindex が無い
- マージ: 未（このブランチのマージが pro/ の公開になる。告知動画の後に、別の指示で）
- issue: #641（本文を更新・コメント）
- 判断が必要なこと:
  - 公開のマージの時機（告知動画の後）。マージの指示では、その時点の cloudflare をもう一度取り込む（この報告の時点でも cloudflare は13コミット先に進んでいる。ほかのセッションの docs・生成物）
  - `jpml_pros.html` の 301 は Worker `mj-pros-redirect` だけが担う。平野さんの作業 P1（Workers Builds のプロジェクトを作る）の前にマージすると、旧ページがそのまま出る（壊れはしない）
  - 次の指示で入れるもの: K1・K2・K3（AI 検索の選手のカードの行き先と名簿の拡大）、K10・E4（`llms.txt` の連盟プロの行の AI 検索の句）、L16（末尾「/」の 301）、E8・E12・O11（公開の日の手順）

平野さんがプレビューで見るページと見どころ:

| ページ | 見どころ |
|---|---|
| `/pro/` | 表・絞り込み・★の注記・検索欄が今の本番の pro/ と同じ形（未公開の版で見ていた形） |
| `/pro/sho.shiratori.23/` | 名前の面・今後の予定・放送対局（サムネイルの代わりの画像）・AI 検索の例文「例：これまでの成績は？」 |
| `/houou/players/?name=白鳥翔`（ouka・jwrc・wrcr も同じ） | 名前の面の写真を押すと個別ページへ（押した瞬間に写真が少し薄くなる）。X・note・YouTube はアイコンから |
| `/saikyo/players/?name=白鳥翔` | 同じ形。「対戦成績」のタブが今までどおり |
| `/live/gpmax/11/b16-a.html` | 選手・実況・解説のカードから個別ページへ（同じタブ） |
| `/title/houou/42.html` | 決勝メンバーの行から個別ページへ |
| `/wayhome/8w7SW0XgX64.html` | 写真から個別ページへ |
| 帯の「≡」・`index.html` のサイドメニュー | 「連盟プロ」が `/pro/` へ |

- 未確認の項目:
  - Safari・実機での見え方（Chromium で確かめた）
  - 本番での見え方（マージしていない）
- エラー: なし。作業ブランチの1回目の全ページの作り直しの確かめのコマンドが、確かめの式の書き方で終了コード1を返した（実行は2回とも success）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 267606c8）: https://github.com/retroeater/mj-logs/tree/main/guide/267606c8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/77c0504c.md

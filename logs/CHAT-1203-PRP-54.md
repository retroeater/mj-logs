# CHAT-1203-PRP-54

- 着手日時: 2026-12-03
- 対象issue: #641
- ブランチ: work/1203-prp-s1
- 着手時HEAD: 27f094895

## 指示

【Claude作成】Claude Code 向け指示：pro/ の公開の第1弾を組み立てる（公開のブランチを merge し、公開の段だけを戻す。プレビューで止まる） Chat-Ref: CHAT-1203-PRP-54 マージ: 判断待ちで止まる 貼る時機: いつでも（CHAT-1203-PRP-53 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-prp-s1 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-prp-s1 を使う（第1弾を数本の指示で積むため、ログ用の work/1203-prp と分ける）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-prp-s1 origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。公開のブランチ work/1101-prp-pub には push しない（公開の日まで残す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ を未公開（noindex）のまま、公開のブランチの変更の大半を cloudflare に入れる（第1弾）。公開の段だけを戻すコミットを1つ足し、公開の日はそれを revert する。楽天の書籍データの週次の取り直しを 12/22 の期限までに本番で動かすことも狙い。この指示はプレビューで止まり、マージは次の指示で行う。
決定（2026-12-03、平野さん）
進め方

* 第1弾は CHAT-1203-PRP-52 の案1で入れる: cloudflare から分けたブランチに公開のブランチを merge し、公開の段だけを戻すコミットを1つ足す。公開の日はその戻しを revert する
* 差分全体のレビュー（CHAT-1203-PRP-53）を先に済ませてから組み立てる（済んだ）
* 別のブランチで入れる予定だったもの（#668・#257/#139・鳳凰戦の「最近見た選手」のキーの引っ越し）も、第1弾に一緒に入れる（PRP-50 の「別のブランチで」を置き換え）
* OGP の画像の置き場所の移動（PRP-53 の R-13）と転送の Worker のコード（R-14）は戻さず、第1弾に入れる
* AI 検索のカードの写真と「ほか N件」（`assets/top_ask.js`）は第1弾で入れる（戻さない）
* `/pro/*/plans.ics` には `_headers` で `X-Robots-Tag: noindex` を付ける。公開の後も外さない 見た目（この指示では実装しない。次の指示で入れる。docs/decisions には記録する）
* pro/ のトップの「きょう」（今日の誕生日・今日の対局・放送）は外す。サイト全体のトップ（top/）で扱う（同日の「pro/ のトップに乗せる」を置き換え）
* 比較ページ（pro/compare/）への導線は pro/ のトップに置かず、個別ページからだけにする
* 個別ページの「ほかの選手と比べる」「出演の予定をカレンダーで受け取る」は、名前の面の右上（☆の隣）にアイコンだけで置く（案A。長押し・マウスを乗せたときの説明と読み上げの名前は付ける）
* 「比べる」のアイコンは VS。最強戦の「対戦成績」の vs と同じアイコン（同じ部品）にそろえる
* カレンダーのアイコンを押すと下からシートを出し、「カレンダーのアプリに追加」（iPhone・Mac。`webcal://`）・「Google カレンダーに追加」（PC）・「URL をコピー」（ほかのアプリ）を並べ、コピーの貼り先と「スマホの Google カレンダーのアプリからは追加できない。PC で一度追加するとスマホのアプリにも出る」の説明を出す（案A。今の「URL をコピー」は押しても何をすればよいか分からなかった） レビューの所見への回答
* 「役職」「書籍」シートにフィルタ・非表示の行があるときは、生成を止める（#432 と同じ形。PRP-53 の F-5）
* slug が変わった選手の `plans.ics` は 404 のままにし、仕様に一言書く（PRP-53 の F-24）

前提（チャット側。平野さんの決定ではない）

* 戻す箇所の正は `docs/logs/CHAT-1203-PRP-53.md` の「手順3: 案1 で戻す『公開の段』の確定した一覧」（R-1〜）。ただし上の決定で R-13・R-14 は戻さない。戻しはコミット単位の revert でなく、ファイル・ハンク単位で cloudflare の形に戻す1つのコミットにする（PRP-53 の F-14）。R-1 の漏れ（比較ページの noindex が2つになる）も直す。`workers/ask/test/members.test.mjs` は R-11 と一緒に外す（F-4）
* R-11（AI 検索）を戻すときは、cloudflare の今の `workers/ask/src/ask.mjs`（CHAT-1203-AIC-61 の `playerTextProblems()` の直し、cloudflare 2845761e5 を含む）の形にする。戻した後の `workers/ask/` の差分が cloudflare と0になるかを確かめる（0でなければ、残る差分を報告に全部書く。`workers/ask/**` が変わると mj-ask のビルドが動くため）
* BKS からの伝言（2026-12-03）: books/ の楽天の書影・リンクは BKS-03・04 で外した（または外す）。公開のブランチが足す `docs/notes/books-freeze.md`「楽天の期限」の1行（books/ は 2026-09-22 の取得のまま…）と、同じ文書の「再開するときに戻す手順」の3（`regenerate-page.yml` の楽天の取得の `if: false` を戻す手順。公開のブランチが外すので古くなる）を、今の実物に合わせて直す。`data/rakuten_books.json` は PRP の担当（BKS は触れない）
* TTL の伝言: title/ の「最近見た選手」は cloudflare に入った（1bba71c26、キー `mj:recent-players:title`）。`docs/new-page-checklist.md`「localStorage の規約」のキーの一覧を書き直すときは、このキーも入れる
* #696 の着手の前提（LVP-75 と TTL の作業が本番に入る）はそろった（チャット側の確かめ。LVP-75 は PRP-52、TTL は伝言）。#696 はこの指示の範囲外
* 衝突の見込み: PRP-53 では cloudflare（6979de9cd）との `git merge-tree` で衝突は生成物の `sitemap-live.xml` だけ。その後に cloudflare に入ったもの（TRP・AIC-61・BKS など）で増えている見込みがある
* 生成物の衝突は解かずに作り直す（`docs/notes/branch-operations.md`「生成物を含む作業ブランチを取り込む・マージするとき」）。`docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは両方を残す
* 未マージの work/ ブランチとの重なりは `git branch -r --no-merged origin/cloudflare` で確かめる（PRP-52 の表に work/1115-rsc-autowrite〈`run-daily.yml`・`check_unused_names.py`〉など）

手順

1. 組み立て: origin/cloudflare から work/1203-prp-s1 を作り、origin/work/1101-prp-pub を merge する（rebase しない）。生成物でない文書の衝突は、両方の変更が両立するもの（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外のコードの衝突は解かずに止まる。続けて、公開の段を戻すコミットを1つ作る（上の前提のとおり）。同じコミットか別のコミットで、`_headers` の `.ics` の noindex と、books-freeze.md の2か所を直す。テスト（CLAUDE.md の Python・Node すべて）を回して全部通ることを確かめる
2. 記録: 上の「決定」を `docs/decisions/pros.md` に 2026-12-03（CHAT-1203-PRP-54）の節として足す（追記先の今の内容〈PRP-48〜50 の節〉を読み、置き換えの印は `docs/decisions/README.md` の書き方で）。`docs/notes/pro-pages.md` に、第1弾の後に残る「公開の段」の一覧（戻したコミットの SHA と、公開の日に revert すること）を書く。#641 の本文の「公開の日の手順」に「第1弾の戻しのコミットを revert する」を足す。前のログ `docs/logs/CHAT-1203-PRP-52.md`・`docs/logs/CHAT-1203-PRP-53.md` の `## 報告` の状態の末尾に `/ 続き: CHAT-1203-PRP-54` を足す
3. 確かめ: 作業ブランチを ref にして `regenerate-page.yml` を `target_page: all` で手動実行し、生成物を push させる。そのうえで、公開中のページの生成物（houou/・ouka/・jwrc/・wrcr/・saikyo/・title/・live/・帰り道・順位変動・`navbar.js`・`index.html`・`llms.txt`・サイトマップ）を origin/cloudflare と比べ、差分を種類ごとに表にする。許す差分は (a) その日のシートの変化で説明できるもの（cloudflare の同じ日の再生成と比べる）と (b) 第1弾に入れると決めたもの（AI 検索のカードの写真と「ほか N件」、OGP の画像の場所、#257 の検知、鳳凰戦の最近見た選手のキー）だけ。pro/ の全ページ（トップ・個別・比較）に noindex が1つずつあり、canonical が無く、`sitemap-pro.xml` が無いことも数で確かめる。プレビュー（`Workers Builds: mj` の check-run の Preview URL）で、ナビの「連盟プロ」が `/jpml_pros.html` のままで、pro/ の個別ページが開けることを headless Chrome で確かめる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* merge でコードの衝突が出て、上の前提で解き方が決まらない（衝突したファイルと箇所を書いて止まる）
* 戻した後のテストが落ちる（自分の変更で落ちると分かっているテストは直してよい。それ以外は止まる）
* 手順3 の比べで、許す差分 (a)(b) のほかの差分が公開中のページに出た（全部を表に書いて止まる）
* pro/ のどれかのページに noindex が無い・2つある、canonical がある、`sitemap-pro.xml` がある、ナビ・`index.html`・`llms.txt` の行き先が pro/ になっている
* 未マージの work/ ブランチが、戻しの対象のファイルの同じ関数・同じ行を変えている（同じファイルの別の箇所なら止まらずログに書く）
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、全ページの再生成を待つため、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」には、プレビューで平野さんに見てほしいページと、マージの指示で決めることを書く
* マージは冒頭の「マージ:」の行のとおり（cloudflare へは入れない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-54.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行（「不明な点があれば…この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref のコミット: なし。`PRP` は既存の識別子（最初の指示ではない）
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有る
- #641: open。最後のコメントは同じセッションの PRP-53 の判断待ち（他セッションの着手中なし）。着手中のコメントを書いた
- 作業ブランチ: リモートに無かったので origin/cloudflare（27f094895）から作った
- 0章ゲート: CLAUDE.md・handover.md は変えない（handover.md は R-12 の1語だけ）。未マージの work/ との重なりは下の「未マージのブランチ」

### 手順1: 組み立て

- `git merge --no-ff origin/work/1101-prp-pub`（1d99c8686）→ マージコミット 55aa28780
  - 衝突は生成物の `sitemap-live.xml` だけ（lastmod の日付だけ。公開のブランチ側は lastmod 以外を変えていない）。cloudflare 側を採った（`checkout --ours`。手順3の全ページの再生成で作り直す）。文書・コードの衝突は無し
- 戻しのコミット 36fea8612（`revert: hold back the pro/ publish stage for the first release`。公開の日にこれを revert する）。PRP-53 の R-1〜R-12 をファイル・ハンク単位で cloudflare の形に戻した。R-13（OGP の画像の場所）・R-14（転送の Worker）は戻さない

| # | 戻した中身 | 戻し方 |
|---|---|---|
| R-1 | `generate_pro_pages.py` の `head()` が全ページに `NOINDEX_TAG`（コメントも cloudflare の形）。`render_compare()` の `head("../../", NOINDEX_TAG)` の引数を外した（二重の noindex の漏れ） | ハンク |
| R-2 | `render_player()`・`render_top()` の `canonical=` を外した | ハンク |
| R-3 | `SITEMAP_PATH`・`build_sitemap()`・`main()` の書き出し・`run_check()` の「サイトマップ」と、使われなくなった `import xml.etree.ElementTree` を外した。`sitemap-pro.xml` を削除。`sitemap.xml` は cloudflare の形。`update_sitemap_lastmod.py`・`sitemap-lastmod.md`・`regenerate-sitemap.yml`・`regenerate-page.yml` の一覧とコメントから pro だけを外した（mtsuku・exam・live の句は残す）。**漏れ（PRP-53 の一覧に無かった）: `sitemap-pages.xml` から `jpml_pros.html` の項が外れていた（99d8df461 以降の生成）ので cloudflare の形に戻した** | ハンク・ファイル |
| R-4 | `navbar.js`・`index.html` は cloudflare の形。`llms.txt` は連盟プロの行とサイトマップの行だけ戻し、3行目の「約1,100名」は残す | ファイル・ハンク |
| R-5 | `assets/league_race.js` は cloudflare の形。`generate_houou_pages.py` の `add_pro_slugs()` を外す | ファイル・ハンク |
| R-6・R-7 | `generate_houou_pages.py`・`assets/league.js`・`generate_saikyo_pages.py`・`assets/saikyo.js`・`lib/results.py` を cloudflare の形（SNS のアイコンあり・写真はリンクなし）に戻し、鳳凰戦の最近見た選手のキー（30ef97e7e: `HOUOU.script`・`RECENT_KEY`/`RECENT_FROM`・`moveRecent()`・`module.exports`）だけを足し直した。`module.exports` は `snsIcons` と `moveRecent` 等の両方。`style.css` の `.mj-houou-player-link:active`（F-15）を外し、最強戦の字の色の `:is(…, .mj-pro-sns)` を戻した | ファイル＋足し直し |
| R-8 | `generate_title_pages.py` は cloudflare の形。`test_title_member_links.py` を削除、`test_title_years.py` は cloudflare の形 | ファイル |
| R-9 | `generate_live_pages.py`・`test_live_pages.py` は cloudflare の形 | ファイル |
| R-10 | `lib/wayhome.py`・`generate_video_wayhome.py`・`generate_wayhome_episodes.py`・`test_wayhome_links.py`・`test_wayhome_player_links.py` は cloudflare の形 | ファイル |
| R-11 | `workers/ask/` の `src/ask.mjs`・`src/query.mjs`・`test/schedule.test.mjs` は cloudflare の形、`test/members.test.mjs` は削除。`generate_ask_data_schedule.py`・`test_ask_data_schedule.py` は cloudflare の形。`ask-worker.md` は cloudflare の形に写真と「ほか N件」の文だけを足した。`assets/top_ask.js`・`test_top_page.py`・`lib/pro_search.py` は残す | ファイル・ハンク |
| R-12 | `check-assets.yml`・`navbar.js`・`regenerate.py` のコメント・`assets/pro.js:1`・`style.css` の pro/ の見出し・`generate_pro_pages.py` の docstring・`handover.md`・`static-generation.md`・`cloudflare.md`（pro/ の canonical の記述と件数）を「未公開」の形に戻した。`pro-pages.md` は手順2で書く | ハンク |
| テスト | `test_pro_pages.py` の `PublishTest` を cloudflare の `MetaTest` の形（noindex がちょうど1つ・canonical なし）にし、`sitemap-pro.xml` の検査を外した。`test_pro_compare.py` は noindex がちょうど1つ・`build_sitemap` とトップの noindex なしの検査を外した。`test_houou_pages.py`・`test_saikyo_*`・`test_hidden_pros.py`・`test_canonical.py`・`test_navbar.py` は cloudflare の形（`test_houou_pages.py` に `RecentKeyTest` だけ足し直した） | ハンク・ファイル |

- 戻した後の `workers/ask/` の差分（origin/cloudflare と）: **0**（`git diff --stat origin/cloudflare -- workers/ask` が空）
- 別のコミット 018ac99a5: `_headers` に `/pro/:slug/plans.ics` の `X-Robots-Tag: noindex`（公開の日の revert で消えないよう戻しのコミットと分けた。`:slug` は1段の名前の置き換え）、`books-freeze.md` の2か所（「楽天の期限」の books/ の行を「HTML から外した」形に、「再開するときに戻す手順」の3を「`if: false` は外れて週次と手動の all で動いている」形に）
- `docs/new-page-checklist.md`「localStorage の規約」のキーの一覧は merge の後の形で `title` を含む（TTL の伝言のとおり。書き直していない）
- テスト（戻しの後）: Python 2,594件 OK。Node: ask 243/243・pros-redirect 8/8・scheduler 47/47
  - 戻しの前に落ちた5件（`test_pro_pages` の公開の段の3件・`test_pro_compare` の2件）は自分の戻しで落ちると分かっているもので、上の「テスト」の行のとおり直した

### 未マージのブランチ（戻しの対象のファイルとの重なり）

- work/1203-trp（TRP-04、検索欄の自前の消すボタン）: `assets/saikyo.js`（対戦成績の選ぶ欄）・`generate_live_pages.py`（`build_search()`）・`generate_saikyo_pages.py`（`build_vs_card()`）・`generate_title_pages.py`（`search_html()`）・`lib/wayhome.py`（`build_filterbar_html()`）・`style.css`。戻した関数（写真・カードの行き先、SNS のアイコン）とは別の関数なので止まらない。戻しの後のこれらのファイルは cloudflare と同じなので、TRP のマージとは衝突しない。公開の日の revert で同じファイルに公開の段が戻るときに隣り合う行がありうる
- work/1203-prp-yt: 公開のブランチの古い先端（e1ad665b2）＋ #330 の確かめのコミット 36f7ad4c7（`fetch-youtube.yml` だけ）。戻しの対象の差分は公開のブランチから来たもので、このブランチ自身の変更は戻しの対象に無い
- work/1103-ryo5・work/1115-rsc-autowrite: `scripts/tests/` の別のファイルだけ（`test_survey_ryoei_photos.py`・`test_research_candidates.py`）

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1203-prp-s1
- ログ: https://github.com/retroeater/mj/blob/work/1203-prp-s1/docs/logs/CHAT-1203-PRP-54.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-prp-s1
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 27f09489）: https://github.com/retroeater/mj-logs/tree/main/guide/27f09489

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md

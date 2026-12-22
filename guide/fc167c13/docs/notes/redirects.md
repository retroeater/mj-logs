# 転送（リダイレクト）の一覧と四半期の棚卸し

ryoei.pro のすべての転送の一覧と、四半期ごとの棚卸しの手順。常設の issue は #568（棚卸しの記録はそのコメント）。

- **URL の構造は保つ。** 検索エンジンに載っている URL を変える改善は慎重にし、変えるときは旧 URL からの対応表（`_redirects` の 301）を同じ変更で作る（後回しにすると漏れる。退役した `docs/new-site-design.md` §7・§9 から移した）
- 「棚卸しの対象」「別名」の表と `_redirects` の一致は `scripts/tests/test_redirects_inventory.py` が確かめる（「仕組み」が Worker の行は下の項目。表の1・2列目と、`_redirects` の 200 でも末尾スラッシュ付けでもなく `# live: generated` 〜 `# live: end` の外の行）。`_redirects` に旧 URL の 301 を足す・消すときは、同じコミットで表の行も足す・消す
- テストで拾えない転送（ダッシュボードのルール・JS の移動）は、足したときに下の表へ手で書く（docs/new-page-checklist.md の旧ページの項目）
- 「仕組み」が Worker の行（ルートだけで動く別の Worker が返す 301）は「棚卸しの対象」に置き、`test_redirects_inventory.py` が `_redirects` の代わりにその Worker の `wrangler.jsonc` のルートと照合する（#641）

## 常設（棚卸しの対象外）

| 種類 | 仕組み | 範囲 | 記録 |
|---|---|---|---|
| www → apex（308、クエリを保つ） | Cloudflare の Redirect Rule「www to apex」 | `www.ryoei.pro` の全パス | #115、docs/notes/cloudflare.md「www→apexのRedirect Rule」 |
| http → https | Always Use HTTPS | 全パス | docs/notes/cloudflare.md |
| 末尾スラッシュを付ける 301 | `_redirects` | `/saikyo`・`/saikyo/vs`・`/saikyo/years`・`/saikyo/players`・`/title`・`/live`・`/log`・`/calendar`・`/about`・`/houou`・`/ouka`・`/jwrc`・`/wrcr`・`/jpml`・`/pro`・`/r`・`/wayhome`・`/mtsuku`・`/study`・`/exam` と `/title/<大会>`（21行。`test_title_redirects.py` が検査）、`/saikyo/<年度>`（16行。`test_saikyo_redirects.py` が検査） | #455・#549 |
| 連盟プロの個別ページ・比較ページの末尾スラッシュを付ける 301 | `_redirects` の `# pro: generated` 〜 `# pro: end`（`scripts/generate_pro_pages.py` の `redirects_content()` が書き、区画を1行目の直後に置く。プレースホルダー・`*` の行より後ろの静的な行は動的な規則に数えられ、動的の上限 100 を超えた残りが捨てられるため。1行の `/pro/:slug` の規則は `/pro/search.json` などにも当たるため使わない。実物の並びは `test_pro_pages.py` の `RedirectsTest` が検査） | `/pro/compare` と `/pro/<slug>` → 末尾に `/`（在籍者の数＋1行。退会・改名で slug が消えると行も消える。1,800行を超えたら Worker へ移す） | 2026-12-03 の決定（#641）。生成物なので行ごとに照らし合わせない |
| index.html を持つディレクトリの末尾スラッシュを付ける 301（上の行の残り） | `_redirects` の手書きの節（saikyo/・houou/・ouka/・jwrc/・wrcr/・jpml/ の群ごと）と `# live: generated` 〜 `# live: end`（`scripts/generate_live_pages.py` の `redirects_content()` が大会ごとに書く） | `/houou/<ページ>`（13行）・`/ouka/<ページ>`（11行）・`/jwrc/<ページ>`（11行）・`/wrcr/<ページ>`（11行）・`/jpml/<ページ>`（11行。成績の行が入るまでページはトップだけ）・`/saikyo/ranking/<ページ>`（6行）・`/live/<大会>`（21行。大会が消えたら `/live/` へ付け替え）。公開の木で index.html を持つディレクトリごとに転送されることを `test_trailing_slash_redirects.py` が検査（`quiz/<日付>/` は1行の `/quiz/:slug` が受ける。2026-12-19 の決定34）。外すトリガ: 外さない（ページがある限り要る） | #694（2026-12-17 の決定、CHAT-1217-LVP-137） |
| `/live` の URL 変更の 301 | `_redirects` の `# live: generated` 〜 `# live: end`（`scripts/generate_live_pages.py` が書く） | 2026-10-14 時点で `/live/teiou/3/b16.html`・`/live/teiou/4/b16.html` → 同じ期の `f.html` | docs/notes/live-page-design.md「3-4」。生成物なので行ごとに照らし合わせない。当面は消さない |
| 内部の書き換え（200） | `_redirects` | 48行（`/`、各ディレクトリの `index.html`、`/saikyo/<年度>/`〈16行〉、`/title/:slug/` など） | docs/notes/cloudflare.md「配信設定」。転送ではないので棚卸ししない |

ダッシュボードのルール: Redirect Rules は「www to apex」1本（Order 1、Active、308。その後に `?match=` のルールが足された。下の「ダッシュボードの転送」）。Bulk Redirects のリストは 0（0 out of 5）。Rules の Overview のほかの種類（URL Rewrite・Configuration・Origin・Request/Response Header Transform・Cache・Cache Response・Custom Error・Compression・Trace）はいずれも 0。Page Rules の欄は Overview に無かった。
2026-10-14 平野さんの画面で確認（申告値）。セッションからは検証できない。

## 棚卸しの対象

旧 URL の 301。四半期の棚卸しで「削除の基準」に当たれば行を消す（消すと 404）。
「入れた日」は、`_redirects` のその行が cloudflare（本番）に入った日（JST、転送が効き始めた日。ページの公開の日ではない）を YYYY-MM-DD で始めて書く（注記は後ろの括弧）。#568 の月次のコメントの「判定できる日」（入れた日＋90日）はこの列から出す（`scripts/fetch_redirect_counts.py`。日付で始まることは `scripts/tests/test_fetch_redirect_counts.py` が確かめる）。

| 転送元 | 転送先 | 仕組み | 入れた日 | issue | 最後の棚卸し |
|---|---|---|---|---|---|
| `/resource_books.html` | `https://booklog.jp/users/retroeater` | `_redirects` 301 | 2026-09-07 | GitHub Pages からの移行。2026-11-27 にメニューから外し「別名」から移した・#692・#568 | 未（初回 2027-01 上旬） |
| `/resource_calendar.html` | `/calendar/` | `_redirects` 301（2026-12-09 に転送先を Google カレンダーの埋め込み〈月表示〉から替えた。月表示へのリンクは `/calendar/` のページの側に持つ） | 2026-09-07 | GitHub Pages からの移行。2026-12-09 にメニューの href を `/calendar/` に替え「別名」から移した・#728・#568 | 未（初回 2027-01 上旬） |
| `/saikyo_results.html` | `/saikyo/` | `_redirects` 301 | 2026-09-21 | #350・#434（#568 に統合） | 未（初回 2027-01 上旬） |
| `/jpml_titles.html` | `/title/` | `_redirects` 301 | 2026-09-30 | #441・#485 | 未（初回 2027-01 上旬） |
| `/video_wayhome.html` | `/wayhome/` | `_redirects` 301 | 2026-10-13 | #559 | 未（初回 2027-01 上旬） |
| `/video_mtsuku.html` | `/mtsuku/` | `_redirects` 301 | 2026-10-15 | #570 | 未（初回 2027-01 上旬） |
| `/video_live.html` | `/live/` | `_redirects` 301（`?name=<名前>` は Cloudflare の既定で付いたまま転送され、`assets/live.js` が `?q=` と同じ絞り込みとして受ける）。**期限つき: 棚卸しで、Cloudflare の集計で `/video_live.html` の `?name=` 付きの流入が無いと確かめたら、この行と `assets/live.js` の `?name=` の受け付けを一緒に外す**（2026-11-04 の決定。旧 `jpml_pros.html` の放送対局の件数のリンクも `?name=` で来るので、#641 で pro/ に替わるまでは流入が残る） | 2026-11-04 | #362 | 未（初回 2027-02 上旬） |
| `/jpml_test.html` | `/exam/` | `_redirects` 301（クエリは Cloudflare の既定で付いたまま転送されるが、`/exam/` は `?name=` を読まない） | 2026-10-19 | #613 | 未（初回 2027-01 上旬） |
| `/tanilog.html` | `/log/?name=谷岡育夫` | `_redirects` 301（2026-11 に転送先を `/resource_logs.html?name=谷岡育夫` から直した。2段の転送にしない） | 2026-09-07 | GitHub Pages からの移行・#640 | 未（初回 2027-01 上旬） |
| `/resource_logs.html` | `/log/` | `_redirects` 301（クエリは Cloudflare の既定で引き継ぐ。`?name=` は log/ の投稿者の絞り込み、`?tag=` は検索語の初期値。`?tag=tanilog` は下の「JS の移動」） | 2026-11-04（#640 の公開） | #640・#255 | 未（初回 2027-01 上旬） |
| `/jpml_logs.html` | `/log/` | `_redirects` 301（5d51cd2eb1「removed unused pages」で消した旧ページ。CHAT-1215-ANL-04 で32日に 404 が160件〈ボット以外120件〉あった） | 2026-12-18 | #568 | 未（初回 2027-04 上旬） |
| `/houou/ranking/` | `/houou/ranking/total/` | `_redirects` 301（クエリを引き継ぐ。`?division=` は下の「JS の移動」） | 2026-10-14 | #518・#540（通算得点を `total/` に移した開発中の入口） | 未（初回 2027-01 上旬） |
| `/ouka/ranking/` | `/ouka/ranking/total/` | `_redirects` 301（クエリを引き継ぐ。houou/ と同じ入口の形） | 2026-10-18（未公開で入れた。#519） | #519 | 未（初回 2027-01 上旬） |
| `/jwrc/ranking/` | `/jwrc/ranking/total/` | `_redirects` 301（クエリを引き継ぐ。houou/ と同じ入口の形） | 2026-10-18（公開は 2026-10-19、#599） | #594 | 未（初回 2027-01 上旬） |
| `/wrcr/ranking/` | `/wrcr/ranking/total/` | `_redirects` 301（クエリを引き継ぐ。jwrc/ と同じ入口の形） | 2026-10-19（公開は同じ日、#611） | #366 | 未（初回 2027-01 上旬） |
| `/jpml/ranking/` | `/jpml/ranking/total/` | `_redirects` 301（クエリを引き継ぐ。jwrc/ と同じ入口の形。成績の行が入るまで行き先は無い） | 2026-12-18（未公開で入れた。公開は #788） | #787 | 未（初回 2027-04 上旬） |
| `/saikyo/ranking/` | `/saikyo/ranking/champion/` | `_redirects` 301（クエリを引き継ぐ。houou/ と同じ入口の形） | 2026-10-23（公開は 2026-10-26、#627） | #626 | 未（初回 2027-01 上旬） |
| `/saikyo/ranking/qualifier-win/` | `/saikyo/ranking/champion/` | `_redirects` 301（2026-10-27 に外した部門「予選優勝」。`:slug` の 200 より上に置く。`test_saikyo_redirects.py` が検査） | 2026-10-27 | #633 | 未（初回 2027-01 上旬。`/saikyo/?q=` の棚卸しと一緒に、流入が無ければ外す） |
| `/saikyo/ranking/qualifier-final/` | `/saikyo/ranking/champion/` | `_redirects` 301（同じく「予選決勝」） | 2026-10-27 | #633 | 未（同上） |
| `/saikyo/ranking/qualifier-pass/` | `/saikyo/ranking/champion/` | `_redirects` 301（同じく「予選通過」） | 2026-10-27 | #633 | 未（同上） |
| `/houou_ranking.html` | `/houou/ranking/total/` | `_redirects` 301（クエリを引き継ぐ。`?division=` は下の「JS の移動」、`?sheet=` は読まれない） | 2026-10-16（#540 の公開） | #540 | 未（初回 2027-01 上旬） |
| `/houou_leagues.html` | `/houou/leagues/` | `_redirects` 301（`?name=` を引き継ぎ、下の「JS の移動」で個人成績のリーグのタブへ） | 2026-10-16（#540 の公開） | #540 | 未（初回 2027-01 上旬） |
| `/houou_race.html` | `/houou/race/` | `_redirects` 301 | 2026-10-16（#540 の公開） | #540 | 未（初回 2027-01 上旬） |
| `/houou_results.html` | `/houou/players/` | `_redirects` 301（`?name=` を引き継ぐ） | 2026-10-16（#540 の公開） | #540 | 未（初回 2027-01 上旬） |
| `/ouka_ranking.html` | `/ouka/ranking/total/` | `_redirects` 301（クエリを引き継ぐ） | 2026-10-19 | #591 | 未（初回 2027-01 上旬） |
| `/ouka_leagues.html` | `/ouka/leagues/` | `_redirects` 301（`?name=` を引き継ぎ、下の「JS の移動」で個人成績のリーグのタブへ） | 2026-10-19 | #591 | 未（初回 2027-01 上旬） |
| `/ouka_results.html` | `/ouka/players/` | `_redirects` 301（`?name=` を引き継ぐ） | 2026-10-19 | #591 | 未（初回 2027-01 上旬） |
| `/wrc_ranking.html` | `/jwrc/ranking/total/` | `_redirects` 301（クエリを引き継ぐ。`?division=` は下の「JS の移動」、jwrc/ に無い部門〈期単位浮き率・期連続浮き回数〉は total/ のまま。`?sheet=` は読まれない） | 2026-10-19 | #599 | 未（初回 2027-01 上旬） |
| `/wrc_results.html` | `/jwrc/players/` | `_redirects` 301（`?name=` を引き継ぐ） | 2026-10-19 | #599 | 未（初回 2027-01 上旬） |
| `/saikyo/2011.html` | `/saikyo/2011/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2012.html` | `/saikyo/2012/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2013.html` | `/saikyo/2013/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2014.html` | `/saikyo/2014/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2015.html` | `/saikyo/2015/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2016.html` | `/saikyo/2016/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2017.html` | `/saikyo/2017/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2018.html` | `/saikyo/2018/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2019.html` | `/saikyo/2019/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2020.html` | `/saikyo/2020/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2021.html` | `/saikyo/2021/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2022.html` | `/saikyo/2022/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2023.html` | `/saikyo/2023/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2024.html` | `/saikyo/2024/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2025.html` | `/saikyo/2025/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/saikyo/2026.html` | `/saikyo/2026/` | `_redirects` 301 | 2026-10-16（#549 の公開） | #549 | 未（初回 2027-01 上旬） |
| `/jpml_pros.html` | `/pro/<slug>/`（`?name=` が在籍者の名前か「別名」の旧名）、ほかは `/pro/` | Worker `mj-pros-redirect`（ルート `ryoei.pro/jpml_pros.html*`、`workers/pros-redirect/`。クエリの違いはパスで1つに数える。`_redirects` には無く、`test_redirects_inventory.py` が Worker のルートと照合する） | 2026-12-05（P1〈`docs/notes/pros-redirect-worker.md`〉の日。同じ日に本番の 301 を確かめた） | #641・#159 | 未（判定できる日 2027-03-05。Worker の 301 が集計に出るかは P1 の翌月の月次〈2027-01-01〉で確かめる） |
| `/top/` | `/` | `_redirects` 301（未公開の間の新トップ。完全一致なので `/top/birthdays.json` には当たらない） | 2026-12-09（公開のマージの日。マージの日がずれたら、マージの指示でその日付に直す） | #101 | 未（初回 2027-01 上旬） |
| `/top` | `/` | `_redirects` 301（同上。`/top/` を経ない1段の転送） | 2026-12-09（同上） | #101 | 未（初回 2027-01 上旬） |

`/jpml_titles.html` の行を消すときは `assets/title.js` の `?name=` の受け取りも消す（#485 の「終えるときの作業」）。

## 別名（流入に関係なく残す）

サイトのリンク（navbar など）が今も使っている転送と、ほかの規則のために置いた転送。リンクを差し替えるまで・その規則がある間は棚卸しの対象にしない。

| 転送元 | 転送先 | 仕組み | 入れた日 | issue | 最後の棚卸し |
|---|---|---|---|---|---|
| `/quiz/index.html` | `/quiz/` | `_redirects` 301。後ろの `/quiz/:slug  /quiz/:slug/  301`（日ごとのページの末尾スラッシュ）はファイルがあっても当たるため、その前の静的な行で受ける（2026-12-19 の決定34）。`/quiz/:slug` の行がある間は残す | 2026-12-19 | #772・#279 | 対象外 |

## JS の移動（エッジで数えられない）

ページの JS が `location.replace` で移すもの。サーバには 200 で届くため Cloudflare の集計では転送として数えられない。ページの作り直しと一緒に消す。

| 移動元 | 移動先 | 場所 | issue |
|---|---|---|---|
| 旧年度ページ（`/saikyo/<年度>.html`、301 で `/saikyo/<年度>/` へ来る）の `#<卓のアンカー>`・`#match-…` | 対局・卓のページ | `assets/saikyo.js`（対応表は `#saikyo_anchor_map`、`generate_saikyo_pages.py` の `anchor_map_json()`） | #425 |
| `houou/ranking/total/`・`ouka/ranking/total/`・`jwrc/ranking/total/`・`wrcr/ranking/total/` の `?division=`（`/houou/ranking/?division=`・`/houou_ranking.html?division=`・`/ouka_ranking.html?division=`・`/wrc_ranking.html?division=` は 301 で `total/` へ来る） | その部門のページ | `assets/league.js` | #518・#519・#594・#599 |
| `log/?tag=tanilog`（`/resource_logs.html?tag=tanilog` は 301 で来る） | 投稿者「谷岡育夫」の絞り込み（`?name=谷岡育夫` と同じ。アドレス欄は次に操作したときに書き換わる） | `assets/log.js` の `readParams()`（2026-11-04 の決定）。外す条件: 四半期の棚卸しで `resource_logs.html?tag=tanilog` の流入が0件になったら | #640 |
| `houou/leagues/`（`/houou_leagues.html` は 301 で来る） | `houou/players/?view=league`（`?name=` を保つ） | `assets/league.js`（2026-10-12） | #518 |
| `ouka/leagues/`（`/ouka_leagues.html` は 301 で来る） | `ouka/players/?view=league`（`?name=` を保つ） | `assets/league.js`（houou/ と同じ。生成は #591） | #591 |
| `/saikyo/?q=<名前>`（今までのトップの検索の URL。外で共有されたもの） | `/saikyo/players/?name=<名前>` | `assets/saikyo.js`（新しいトップ、2026-10-26。サイト内のリンク〈jpml_pros・卓のページの「すべて見る」〉は個人成績へ直接張り替えた）。**期限つき: 公開から3か月後（2027-01 上旬）の棚卸しで、Cloudflare の集計で `/saikyo/?q=` の流入が無いと確かめたら、この行・JS の節・新しいトップの `saikyo.js` の読み込みを外す**（2026-10-23 の決定6。JS の移動は集計に出ないので、`/saikyo/` の流入のクエリつきの件数で見る） | #627 |

## ダッシュボードの転送（テストで拾えない）

| 転送元 | 転送先 | 仕組み | issue |
|---|---|---|---|
| 最強戦の旧年度ページの `?match=`（`/saikyo/<年度>.html?match=<対局識別子>`） | `/saikyo/<年度>/<対局識別子>.html`（1ホップ。個別ページに無い値は 404） | Single Redirect ルール（ダッシュボード、#549 の公開の後に平野さんが作った）。2026-10-29 に本番の応答で動いていることを確かめた（ルールの名前・式・順序はセッションから見えない） | #549 |

既知の問題: `?match=` の後ろに他のクエリが付くと、クエリ文字列全体を識別子として使い、存在しない URL へ 301 する（例: `?match=20240317&utm_source=x` → `/saikyo/2024/20240317&utm_source=x.html` → 404。2026-10-29 に本番で確認）。扱いは #568 の棚卸しで決める。

## 予定（公開時に増える）

今は無い。

## 棚卸しの手順（四半期ごと、1・4・7・10月の上旬）

月次の Search Console の取得（`fetch-gsc.yml`、毎月1日）と流入の集計の後に行う。

1. 「棚卸しの対象」の各行について、直近90日の流入を見る
   - 転送の件数（ボット以外）: #568 の月次のコメント（下の「流入の測り方」）の直近3か月の合計
   - Search Console の着地: `docs/gsc/<取得日>/page.csv` の転送元 URL（クエリ付きの変種を含む）の表示・クリック。ページ一覧から消えているかも見る
   - Bing の引用: Bing Webmaster Tools の AI Performance の Pages（期間 3M。約90日で、基準の直近90日とほぼそろう）の、転送元 URL（クエリ付きの変種を含む）の引用数（平野さんが画面で見る。チャット側は Chrome で読めれば読む。API では取らない）。Bing の検索のクリックは上の転送の件数に出るので、Search Performance は見ない
2. **削除の基準: 直近90日で、ボット以外の転送が0件、かつ Search Console の着地も0件、かつ Bing の引用も0件**（2026-10-14 の決定、Bing の引用は 2026-11-12 に追加。引用されている旧 URL を消すと AI の回答のリンクが 404 になる）。当たる行は `_redirects` と上の表から消す（同じコミット）。消すと SNS などの古いリンクが 404 になることは基準の中で受け入れている
   - **入れた日から90日経っていない行は判定しない**（#568 の表の「判定できる日」より前。2026-11-01 の決定）。「最後の棚卸し」に「判定前（判定できる日 YYYY-MM-DD）」と書いて次の棚卸しへ回す
3. 当たらない行は「最後の棚卸し」に日付と件数の要約を書く
4. 「別名」「JS の移動」「予定」の行が今も正しいか（navbar のリンク・JS・issue の状態）を見直す
5. 結果を #568 にコメントし、次回の日付をカレンダー「ryoei.pro」に入れる（チャット側）

## 流入の測り方

**`fetch-redirect-counts.yml`**（毎月1日 02:00 JST に `run-monthly.yml` から、`fetch-gsc.yml` の後）が、`scripts/fetch_redirect_counts.py` で「棚卸しの対象」の表の転送元（表から読む。手で二重に持たない）について前月分（JST）の件数を取り、
`docs/redirect-counts/<YYYY-MM>.csv`（列 `path`・`status`・`count`・`count_non_bot`。公開しない、`.assetsignore` の `docs`）にコミットし、#568 に前月分と直近3か月の合計の表をコメントする。
ファイル冒頭の `ENABLED` が `'true'` でないあいだは予約実行も dry-run。手動実行は入力 `dry_run`（既定は真）と `month`（YYYY-MM、空なら前月）。

- **データセット: GraphQL Analytics API の `httpRequestsAdaptiveGroups`（ゾーン単位）。** `clientRequestPath_in` で転送元に絞り（HEAD は除く。下の「404 のパスごとの件数」）、`clientRequestPath`・`edgeResponseStatus` でまとめた `count`。CSV には出た状態コードをすべて書き、#568 のコメントは 301 の件数
- **期間:** Adaptive のデータセットは「どのプランでも少なくとも31日」保持する（公式「GraphQL Analytics API — Limits」）。スクリプトは毎回 `settings` の `notOlderThan`・`maxDuration` を読み、月の始まりが保持期間より古ければ取れる所まで詰め（コメントに範囲を書く）、`maxDuration` ごとに分けて問い合わせる。31日の月は、1日 02:00 JST の実行で月の始まりの数時間が保持期間の外になりうる。90日は一度に取らず、月ごとの集計3つを足す
- **ボット:** Pro でも GraphQL の `botManagementDecision` は値を返す（2026-12-21 の実測で `verified_bot`・`likely_human`・`likely_automated`・`automated`・`other`。CHAT-1221-BTS-01。ダッシュボードの Bot Analytics は Business 以上〈公式「Bot Analytics」〉）。転送の集計では使っておらず、`botManagementDecision` に切り替えるかは RDR の系列（#568）で判断する。今は `availableFields` に `userAgent` があれば、`userAgent_notlike` で除いた件数を `count_non_bot` に書く。除くのは `bot`・`crawl`・`spider`・`slurp`（先頭が大文字のものも）と、道具・自分たちの目印の UA（`curl`・`python-requests`・`Python-urllib`・`Go-http-client`・`HeadlessChrome`・`Playwright`・`node-fetch`・`axios`・`mj-internal`・`Wget`・`python-httpx`・`aiohttp`・`okhttp`・`Java/`・`libwww-perl`・`Scrapy`）を含む User-Agent（並びは `BOT_UA_PATTERNS`）と、空の User-Agent（`userAgent_neq: ""`）。道具の UA と空の UA を除くのは 2026-11 分から。`2026-10.csv` 以前の `count_non_bot` には自分たちの curl などが入っており、直近3か月の合計にも 2026-12 分まで混ざる。`like` が大文字・小文字を区別するかは公式に書かれていないため、区別する前提で書く。条件の数の上限も公式に無い。`userAgent` が無ければ空にし、総数で判断する（総数が0ならボット以外も0）
- **旧 URL への 429 は調べない:** 2026-10 分で `houou_leagues`・`houou_results`・`ouka_leagues`・`ouka_results` に 429 が出ており、どれも「ボット以外」に残るが、出どころは調べない（削除の基準と #568 の表は 301 だけを数え、429 は Rate limiting が止めているため。2026-11-01 の決定）
- **件数は推定値:** `count` は抜き取り（adaptive sampling）から推した全体の推定値で、抜き取った行の数ではない（公式「Sampling」「Confidence intervals」の例で `count` と `confidence` の `estimate` が等しく、`sampleSize` が別に返る）。数十件以下は誤差が大きい。#568 のコメントには、`avg { sampleInterval }` から求めた月の抜き取りの間隔の平均を出す
- **トークン:** 読み取りだけ（ゾーン ryoei.pro の Analytics Read と、アカウントの Account Analytics Read。後者は #653 の Web Analytics の訪問数〈`scripts/check_web_analytics.py`〉を読むために 2026-12-01 に足した）。Secret 名は `CF_ANALYTICS_TOKEN`（CLAUDE.md「禁止事項」の `CLOUDFLARE_API_TOKEN` とは別の名前・別の権限。2026-10-14 の決定）。ゾーンの ID はリポジトリの変数 `CF_ZONE_ID`（秘密ではない）、無ければスクリプトが名前から引く
- **#564 との関係:** 毎朝の運行（`run-daily.yml`）には入れない。#564 の段④で `fetch-gsc.yml` と一緒に Worker `mj-scheduler` の起動の表の `run-monthly.yml` へ移した（GitHub の `schedule` は 2026-12-01 に外した）

### 404 のパスごとの件数（CHAT-1217-RDR-11）

同じ実行・同じ期間（詰め・分け方・ボットの除外も転送と同じ）で、`edgeResponseStatus` が 404 の件数を `clientRequestPath` ごとに数える（クエリ文字列は扱わない。2026-12-15 の決定、docs/decisions/cloudflare.md）。

- **HEAD は除く:** 全体・ボット以外の問い合わせに `clientRequestHTTPMethodName_neq: "HEAD"` を入れる（転送の件数の問い合わせも同じ。404 のページが候補を HEAD で確かめるため、下の「404 のページ」。2026-12 分から、CHAT-1222-RDR-17）
- **CSV:** `docs/redirect-counts/<YYYY-MM>-404.csv`（列 `path`・`count`・`count_non_bot`）に、取れたパスをすべて書く（上位で切らない。2026-12-17 の決定）。1回の問い合わせは `settings` の `maxPageSize` 種類まで（件数の多い順）。どれかの窓で上限に届いたら、CSV の最後に `/` で始まらない行でその旨を書き、コメントにも出す（件数の少ないパスが欠け、合計は下限になる）。四半期は月ごとの CSV 3つを足して見る
- **#568 のコメント:** 転送の表の後ろに「404 のパス」の節を足す。直せる見込みのある区分（`_redirects` の転送元・今あるページ・今あるページ〈末尾の `/` なし〉・今あるページ〈`.html` なし〉・過去にあったページ）の行だけを、ボット以外の件数の多い順に上位30行出し、全区分の合計（パスの種類・件数）の表を添える。抜き取りの間隔の平均も出す
- **区分の付け方**（上から順に当てる。`scripts/fetch_redirect_counts.py` の `classify`。集計の月当時でなく実行時のリポジトリで付けるので、月の途中で直したものは転送元・今あるページに入る）:
  - Worker の経路: `workers/*/wrangler.jsonc` の `ryoei.pro` のルート（`/api/*` の `mj-ask`、`/jpml_pros.html*` の `mj-pros-redirect`）。ゾーン単位のデータセットなので Worker が返す 404 も入る
  - `_redirects` の転送元: 301 などの転送の行（`*`・`:name` を含む。200 の書き換えは除く）
  - 今あるページ（`.html` なし）: 末尾が `/` でも `.html` でもないパスで、`<パス>.html` がリポジトリにある（`html_handling` が `none` のため `.html` を補わない。CHAT-1217-RDR-13）。`.assetsignore` の最上位のフォルダの下は除く
  - 今あるページ: パスに当たる HTML（末尾が `/` なら `index.html`、`.html` ならそのもの、どちらでもなければ `<パス>/index.html`〈末尾の `/` なしの区分〉）がリポジトリにある。`.assetsignore` の最上位のフォルダの下は除く
  - 過去にあったページ: 同じ HTML が git の履歴で消されたことがある（`git log --full-history --diff-filter=D`。ワークフローは `fetch-depth: 0` で全履歴を取る。浅いクローンでは判定せず、コメントにその旨を出す）
  - 端末が自分で取りに来るもの: `/apple-touch-icon*`・`/.well-known/*`・`/favicon*`
  - どれでもない: 残り（大半は脆弱性の探索。ボットらしい UA の除外では落ちない）
- **失敗しても転送の分は止めない:** 404 の取得・区分けで例外が出たら、転送の CSV とコメントはそのまま書き、コメントの 404 の節を「取れなかった」の1行にする（404 の CSV は書かない）

### 404 のページ（CHAT-1222-SRV-84）

`404.html`（手書き・再生成の対象外。`wrangler.jsonc` の `not_found_handling: "404-page"` で、どの深さの URL でもそのパスのまま返る）に、「もしかして」（P1）と「よく使う入口」（P3）を置く（2026-12-15 の決定、docs/decisions/site-review.md）。404 のページに計測は足さない（数えるのは上の「404 のパスごとの件数」）。

- **入口4つ（P3）:** 連盟プロ `/pro/`・タイトル戦 `/title/`・放送対局 `/live/`・カレンダー `/calendar/`。語と行き先は `navbar.js` の共通ナビと同じ
- **もしかして（P1）:** `404.js`（CSP の `script-src 'self'` のためインラインにしない）が `location.pathname` の形から候補を出す。候補が無ければ枠（`#mj-404-maybe`）は `hidden` のまま。パスはすべて根から書く。新しいデータは作らず、形ごとに今ある索引を1つだけ読む（1つの URL で読むのは多くて 177KB）

| 形 | 例 | 候補 | 読むもの |
|---|---|---|---|
| `/pro/<何か>/` | slug の打ち間違い・姓名の順の逆・日本語の名前・`.html` 付き | 選手を3人まで（slug の英字の編集距離2以内、姓名の語がすべて一致、名前・読みの一致や部分一致。強い当たりがあれば片方の語だけの当たりは混ぜない） | `/pro/search.json`（177KB） |
| `/title/<大会>/<何か>` | 回の番号の違い・大会名の打ち間違い | 番号の近い回を2つと大会のページ（大会名は4字以上で編集距離2以内） | `/title/search.json`（101KB） |
| ほかで、拡張子の無い末尾か2段以上のパス | `/live/<大会>/<期>`（`.html` の付け忘れ）・`/live/<大会>/<期>/<違う卓>.html` | `<パス>.html`、次に上の階層を深い順に3つまで（根は入口と重なるので出さない）のうち、有る最初の1つ | HEAD 多くて4回（当たったら止める） |
| 1段で拡張子のあるもの | `/.env`・`/apple-touch-icon-240x240.png`（上の実測の上位） | なし（ボットの探り・端末が取りに来るものが大半） | なし |

- 有るディレクトリの末尾の `/` なし（ANL-04 の上位の `/houou/players` など）は `_redirects` が 301 にするので、404 のページには来ない
- URL は `location.pathname` をそのまま使わず、区切ったパスから根の `/` で組み立て直す（`//` で始まるパスを外のオリジンへの URL にしない）
- **HEAD は数えない:** 上の階層などを HEAD で確かめて無かった分（1回の 404 で多くて4件）と、`<パス>.html` を HEAD で確かめて `_redirects` の転送元に当たった 301 は、上の「404 のパスごとの件数」と転送の件数のどちらにも入れない（`scripts/fetch_redirect_counts.py` が `clientRequestHTTPMethodName` が `HEAD` の要求を全体・ボット以外とも除く。2026-12 分から。2026-12-22 の決定、CHAT-1222-SRV-85・CHAT-1222-RDR-17）
- 検査: `scripts/tests/js/not_found.test.js`（形ごとに候補が出ること・出ないこと、当たりの無い形では何も読まないこと、HEAD は多くて4回で当たったら止めること、`//` で始まるパスから外の URL を作らないこと、表示の decode、候補が無ければ枠を隠したままにすること、404.html の枠と入口）

### ics・RSS の取得回数（CHAT-1217-RDR-13）

同じ実行・同じ期間で、`/pro/*/plans.ics`（`clientRequestPath_like: "/pro/%/plans.ics"`、全選手の合計。選手ごとには分けない）と `/feed.xml` の件数を、UA の種類・`edgeResponseStatus`・`clientRequestScheme` ごとに数え、常設 issue #304 にコメントする（2026-12-17 の決定）。

- **件数の意味:** 登録の人数ではなく「取りに来ている先が残っているか」。サーバーがまとめて取りに来るもの（集約サービス・Google カレンダー）があり、1件が何人分かは分からない。コメントにも1行で書く
- **ボット:** 除かない（全体の件数で見る。ボットらしい UA の条件は転送・404 と同じものを変えない）
- **UA の種類**（上から順に、UA に含む文字列で当てる。`UA_KINDS`）: Google カレンダー（`Google-Calendar`）・Apple のカレンダー（`dataaccessd`・`CalendarAgent`）・集約サービス（`OshiFeed`・`Feedly`・`Inoreader`・`Feedbin`・`NewsBlur`）・ボットらしい UA（`BOT_UA_PATTERNS` の文字列を含む。`Mozilla/` で始まるクローラーと `mj-internal` の巡回をブラウザから分ける。除きはしない）・ブラウザ（`Mozilla/` で始まる）・その他（空の UA など）。顔ぶれは CHAT-1217-RDR-11 の試しから決めた。「その他」が増えたら足す
- **CSV:** `docs/redirect-counts/<YYYY-MM>-feeds.csv`（列 `target`・`ua_kind`・`status`・`scheme`・`count`）。UA の生の文字列は書かない（種類だけ）
- **#304 のコメント:** 対象ごとに全体の件数と UA の種類 × 状態コードの表。`http` で来たものがあれば件数（うち 301）を1行添える。抜き取りの間隔の平均も出す。0件の対象は「取得なし」
- **上限:** 1回の問い合わせは `maxPageSize` 種類まで（件数の多い順）。どれかの窓で届いたら、コメントに「件数は下限」と出す（CSV には書かない）
- **失敗しても転送・404 の分は止めない:** 例外が出たら #304 へのコメントを「取れなかった」の1行にし、feeds の CSV は書かない。ワークフローの #304 の段は #568 の段が失敗しても走る（`if: ${{ !cancelled() }}`）

### 実測（2026-12-16、作業ブランチ work/1215-anl-404 での手動実行、CHAT-1215-ANL-04）

run 49670882317。`settings` の `httpRequestsAdaptiveGroups`: `notOlderThan` 2,764,800 秒（32日）、`maxDuration` 2,764,800 秒（32日）、`maxPageSize` 10,000（下の 2026-10-15 の 31日・30日から変わった）。31日の月も1回で問い合わせる。
2026-12-17 の CHAT-1217-RDR-11 の手動実行でも同じ値だった。

### 実測（cloudflare での手動実行、2026-10-15 JST）

run 38611255688・38611403811（dry-run）。

- **API は通る。** `settings` の `httpRequestsAdaptiveGroups`: `enabled` 真、`notOlderThan` 2,678,400 秒（31日）、`maxDuration` 2,592,000 秒（30日）、`maxPageSize` 10,000。31日の月は2回に分けて問い合わせる（2026-10-15 の値。今の値は上の 2026-12-16 の節）
- ゾーンの ID は `GET /zones?name=ryoei.pro` で引けた（変数 `CF_ZONE_ID` は未設定のまま）。`/user/tokens/verify` は 401（アカウントのトークンのため。スクリプトは続ける）
- **`_redirects` の 301 はゾーンの集計に 301 として出る。** 2026-10-01〜10-15 で `/jpml_titles.html` 301 が487件・403 が93件、`/saikyo_results.html` 301 が88件・403 が26件など（403 は Super Bot Fight Mode などの遮断と思われる。未確認）
- `availableFields` のボット・User-Agent に関わる次元: `dimensions_userAgent`・`dimensions_userAgentBrowser`・`dimensions_userAgentOS`・`dimensions_requestSource`・`dimensions_botManagementDecision`・`dimensions_verifiedBotCategory`。`userAgent_notlike` による除外は通り、2026-09（09-13 以降）で `/saikyo_results.html` は 301 が120件・ボットらしい UA を除くと11件だった。`verifiedBotCategory` も使えるが、今は使っていない

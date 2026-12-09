# CHAT-1205-TOP-28

- 着手日時: 2026-12-05
- 対象issue: #101
- ブランチ: work/1205-top
- 着手時HEAD: b202462d0

## 指示

【Claude作成】Claude Code 向け指示：新トップ top/ を r/ より先にサイトのトップ（index.html）として公開する（#101） Chat-Ref: CHAT-1205-TOP-28 マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1205-top を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-top origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
新トップ top/（未公開・noindex。`scripts/generate_top_page.py`・ページ名 `top_page`）を、サイトのトップ `index.html` として公開する。決めてあった順（r/ と pro/ の公開の後）を変え、pro/ の公開（2026-12-05）を受けて、r/ より先に切り替える。今のトップ（手書きの `index.html`、平野さんの紹介）は置き換えて無くす。
決定（2026-12-05、平野さん。TOP 系列のチャットで）

* r/ の公開（#656）を後回しにして、新トップを先にサイトのトップとして公開する（→ 置き換え: CHAT-1103-TOP-01 の「新トップの公開は r/ の公開〈#656〉と pro/ の公開〈#641〉の後」のうち r/ の後の部分）
* r/ の公開までの間、今のトップの紹介（About・Facts・Portfolio・Resume）は載せるページを作らない（一時的なページ・転送も作らない）。紹介の移り先は r/ のまま（#655・#656）
* pro/ の公開は 2026-12-05 に済み、本番の ★ と top/ の「お気に入りの予定」がつながることを平野さんが本番で確かめた（滝沢和典・平野良栄で、予定のある・無いの2つ）

前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

* 決めてあること（docs/decisions/top.md、CHAT-1103-TOP-02）: `index.html` は生成物にし、切り替えの指示で `generate_top_page.py` の出力先を `top/` から `index.html` に変える。題は「日本プロ麻雀連盟の選手と大会のデータ | ryoei.pro」。docs/handover.md「新サイトの第一弾は index.html（#101）」・docs/new-site-design.md「最初に作るのは index.html」の食い違いはこの指示で直す
* 公開の手順は docs/new-page-checklist.md「段2 公開する（公開の issue）」に従う（noindex を外す・canonical・サイトマップ・`llms.txt`〈手書き〉・OGP など。項目は実物で読む）。navbar・nav.js のロゴは今も `/` を指している見込み（要確認）
* `_redirects` の先頭の `/ /index.html 200` は消さない（CLAUDE.md の禁止事項）。`/top/` は `/` へ転送する（`/top/` に来た人と、すでに貼られたリンクのため）。`top/birthdays.json` など top/ 配下のデータの置き場所は、ページから読む URL と転送の当たり方を見て決める（`/top/` の転送がデータに当たらない形にする。選んだ形と理由をログに書く）
* 今の手書きの `index.html` が読んでいる `index.css`・`index.js`・テンプレートの vendor のファイル（要確認）は、ほかに読むページが無ければ消す（読み手を洗い出して表にする。残すものは理由を書く）。r/ は自分の部品を持っている見込み（要確認。r/ の作業は RYO 系列の未マージの work/1204-ryo などで進行中なので、r/ 配下は変えない）
* 今の `index.html` の中身は git の履歴に残るので、別に退避しない
* 生成と運用: `top_page` は毎朝の運行で作り直される（今は top/ を書く）。出力先を変えたあと、毎朝の運行・`regenerate.py --changed` の判定・サイトマップの lastmod（`update_sitemap_lastmod.py --from-git`）が `index.html` を正しく扱うことを確かめる
* サイトのトップの中身が変わるので、`llms.txt` の先頭の説明・トップの行、`docs/notes/static-generation.md`「ページの一覧」、`docs/notes/top-page.md`、docs/handover.md の該当の行を直す。r/ を「良栄」の紹介の移り先として書いている所は、r/ が未公開のままであることがわかる形にする

手順

1. 上の前提を実物で確かめ、`## 経過` に表（読み手・変えるファイル・扱い）で書く。`git branch -r --no-merged origin/cloudflare` の各ブランチで、変えるファイル（`scripts/generate_top_page.py`・`index.html`・`index.css`・`index.js`・`_redirects`・`llms.txt`・サイトマップの生成・navbar・`assets/nav.js`）の同じ行・関数を変えているものを一覧にする。#101 に着手中コメント
2. 出力先を `index.html` に変え、公開の手順（noindex・canonical・サイトマップ・`llms.txt`・OGP）、`/top/` の転送、使われなくなった部品の片付け、テスト・docs（上の決定を `docs/decisions/top.md` に、置き換えも書く）を直す。全ページを生成し直して差分を確かめる
3. 検査・自己レビュー（docs/notes/self-review.md）・`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝origin/cloudflare。差の出た生成物の一覧と中身を書く。楽天の書影の取り直しによる差〈TOP-26・27 の3件の形〉は、同じコードどうしの比べでも出るなら分けて書く）・画面の確かめ（`/` を 360px・400px・PC 幅、明暗。`/top/` が `/` に転送されること）。ブランチ名の別名 URL でプレビューできる状態にし、cloudflare との差分の一覧をログに書いて止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 決めてあることと実物が食い違う（`generate_top_page.py` の出力先の決め方、`_redirects` の先頭行など。違いを書いて止まる）
* 未マージの work/ ブランチが上の変えるファイルの同じ行・関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* 消そうとする部品を、今の `index.html` のほかのページ（r/・古い表のページなど）が読んでいて、消すと壊れる（その部品は消さずに残し、読み手を書いて進める）
* r/ 配下・RYO 系列の担当のファイル、PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）を変える必要が出た
* 新しい依存・外部ドメインが要る
* #101 に他セッションの着手中コメントがある

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-TOP-28.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-05）

- Chat-Ref の重複: `git log --all --grep=CHAT-1205-TOP-28` は0件。`work/1205-top` はローカル・リモートとも無く、origin/cloudflare（b202462d0）から作った
- 指示欄の末尾は指示文の最後の行「不明な点があれば…この行が指示文の最後の行です。」と一致
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #101: open。他セッションの着手中コメントなし（直近は TOP-27 の解除）。着手中コメントを付けた
- 0章ゲート（未マージの work/ の重なり）は下の「手順1」

### 手順1: 前提の確かめ

| 前提 | 実物 | 扱い |
|---|---|---|
| `index.html` は生成物にし、出力先を top/ から変える（TOP-02 の決定） | docs/decisions/top.md「2026-11-03（CHAT-1103-TOP-02）」に一致。`generate_top_page.py` の定数に「切り替えの指示で〜にする」のコメント（`OUTPUT_DIR`・`ASSET_PREFIX`・`PAGE_URL`・`NOINDEX_TAG`・`BIRTHDAYS_URL`） | そのとおり変える |
| 題「日本プロ麻雀連盟の選手と大会のデータ \| ryoei.pro」 | `TITLE` がこの値 | 変えない |
| `_redirects` 先頭 `/  /index.html  200` | 1行目にある。top/ の区画は末尾（1226〜1228行目: `/top /top/ 301`・`/top/ /top/index.html 200`） | 先頭は消さない。top/ の2行を `/` への 301 に替える |
| navbar・nav.js のロゴは `/` を指す | `navbar.js` の `navbar-brand` の href は `/index.html`（帯のロゴ `mj-nav-band-logo` も同じ値を写す）。`/index.html` は `html_handling: none` でファイルそのものを返すので新トップに着く | 変えない（`/` に直すのはこの指示の外。下の「判断が必要なこと」） |
| navbar.js の白地のナビの判定 | `location.pathname.indexOf('/top/') === 0` で「トップ」（印なし） | `/`・`/index.html` に替える |
| nav.js | パスで `/top/` を見る所は無い（askContext は前方一致の表で、`/` はどれにも当たらず横断） | 変えない。テストの例の `/top/` を `/` に替える |
| 毎朝の運行 | `update-live-channel.yml` の `target_page` に `top_page`。書く対象は `regenerate.py` の `OUTPUT_OVERRIDES["top_page"] = "top/"` | `"index.html top/"` に替える |
| `regenerate.py --changed` | `pages_for_changes()` は生成スクリプト・`<page>.js`・`scripts/lib/` で決める。出力先は見ない | 変えない |
| サイトマップの lastmod | `sitemap-pages.xml` に `https://ryoei.pro/` が既にある。`update_sitemap_lastmod.py` の `path_for()` は `/` を `index.html` にする | 変えない。毎朝 index.html が変われば lastmod も進む（pro/ と同じ） |
| canonical | 既定で出さない（new-page-checklist 段2、#113）。今の index.html にも無い | 出さない |
| OGP | 今の index.html と top/ とも `img/ogp/site/index-white.png`（og:url は top/ が `/top/`） | og:url を `https://ryoei.pro/` にする |

#### 消す部品の読み手

| 部品 | 読み手（index.html のほか） | 扱い |
|---|---|---|
| `index.css` | なし（docs の記述だけ） | 消す |
| `index.js` | なし | 消す |
| `assets/vendor/aos/` | なし | 消す |
| `assets/vendor/glightbox/` | なし | 消す |
| `assets/vendor/purecounter/` | なし | 消す |
| `assets/vendor/isotope-layout/` | なし | 消す |
| `assets/vendor/typed.js/` | なし | 消す |
| `assets/vendor/waypoints/` | なし | 消す |
| `img/hero-bg.webp` | `index.css` だけ | 消す |
| `assets/vendor/bootstrap/` | 全ページ | 残す |
| `img/profile-img.webp`・`img/Mind_Games_KEY_VIS_4.3_RYOEI_PRIME_CLEAN_JAPANESE.webp` | r/（`r/index.html`・`r/world-data.json`・`generate_ryoei_pages.py`） | 残す |
| `apple-touch-icon.png` | `_headers`・`check-assets.yml` の許可リスト（ブラウザが既定のパスで読む） | 残す |

r/ は自分の部品（`assets/ryoei/`・`assets/vendor/three-0.169.0/`）を持ち、上の消すものを読んでいない。

#### top/ 配下のデータの置き場所

`top/birthdays.json` のまま（URL `/top/birthdays.json`）にする。生成スクリプトのコメントは「切り替えで `/birthdays.json` にする」だったが、次の理由で変える:

- `_redirects` の `/top/` の行は完全一致で、`/top/birthdays.json` には当たらない（splat を使わない）
- 最上位に新しい公開の項目（`birthdays.json`）を増やさない。`check-assets.yml` の許可リストに `top` は既にある
- 切り替えの前後でデータの URL が変わらないので、キャッシュに残った古いページ・JS も読める

#### 未マージの work/ ブランチの重なり

`git branch -r --no-merged origin/cloudflare` の13本（自分の work/1205-top を含む）で、`scripts/generate_top_page.py`・`index.html`・`index.css`・`index.js`・`_redirects`・`llms.txt`・サイトマップ（`sitemap*.xml`・`update_sitemap_lastmod.py`）・`navbar.js`・`assets/nav.js`・`scripts/regenerate.py`・`assets/top.js`・`check-assets.yml` を変えているものは0本。RYO 系列の work/1204-ryo はマージ済み（未マージは work/1103-ryo5 だけで、上のファイルを変えていない）。

### 手順2: 実装（49ba9aa31）

- `scripts/generate_top_page.py`: 出力を `index.html`、`ASSET_PREFIX` を `""`、`PAGE_URL` を `https://ryoei.pro/`、`NOINDEX_TAG` を外した。誕生日の JSON は `DATA_DIR`（`top/`）に書く
- `scripts/regenerate.py`: `OUTPUT_OVERRIDES["top_page"]` を `"index.html top/"`
- `_redirects`: top/ の2行を `/top  /  301`・`/top/  /  301` に替えた（生成の区画〈`# pro:`・`# live:`〉の外）。先頭行はそのまま
- `navbar.js`: 白地のナビの判定を `/`・`/index.html` に
- 消した: `index.css`・`index.js`・`img/hero-bg.webp`・`assets/vendor/` の aos・glightbox・purecounter・isotope-layout・typed.js・waypoints・`top/index.html`
- `.github/workflows/check-assets.yml`: 許可リストの `top` のコメントだけ直した（`top/birthdays.json` が残るので `top` は残す）。work/ への push で自動で走る
- docs: `llms.txt`（先頭の説明・トップの行）・`docs/handover.md`（ページ構成・新サイトの第一弾・文書の表・最終更新）・`docs/new-site-design.md`（着手順序・再開の手引き）・`docs/notes/top-page.md`・`docs/notes/static-generation.md`「ページの一覧」・`docs/notes/redirects.md`（`/top`・`/top/` の行。入れた日は予定の 2026-12-05）・`docs/notes/cloudflare.md`（CSP の段の glightbox・typed.js）
- 直さなかったもの: `scripts/lib/page.py` の SKIP_LINK のコメント「index.html以外はbootstrap.min.cssを読む」（共通ライブラリの変更は全ページの再生成を起こすため。top-page.md に書いた）
- `index.html` はローカルでは鍵が無く生成できないので、cloudflare の `top/index.html` を新しい形に置き換えて作った（noindex の行を消し、og:url と `../` を直した）。`<head>` は `render()` の出力と一致（`head same: True`）。生成し直しはワークフローで行う
- テスト: `python3 -m unittest discover -s scripts/tests` → 2690 件 OK。修正前のコード（origin/cloudflare の worktree に新しい `test_top_page.py` だけ写す）では `test_panel_order_and_head`・`test_redirects`・`test_runs_after_pro_and_daily` の3件が FAIL
- 起動前に実行中・待機中の run を見た: 自分の push の「公開対象の検査」だけ（シートを読み書きしない）。`regenerate-page.yml` を作業ブランチで dry_run なし・all で起動（run 47486086108）

### 手順2（続き）: 全ページの生成し直し

- run 47486086108（作業ブランチ、dry_run なし・all、成功）→ 75cd9441e。変わったのは `data/rakuten_books.json` だけ（楽天の書影の取り直し: fetched_on 12-03→12-05、found 72→71）。`index.html` はローカルで作ったものと同じ（変更なし）

### 手順3: 検査・自己レビュー・比べ・画面

#### 自己レビュー（1回目、新しい文脈のサブエージェント）

要修正は0件。提案12件:

| 指摘 | 扱い |
|---|---|
| 1. 比べ（dry_run・compare_ref）を dry_run なしの生成と別に回すか | 意図どおり（dry_run なしは index.html を生成物にするため。比べは下で別に回した） |
| 2. `docs/notes/design.md` の新しいナビの対象に `/top/`・`top/` | 直した（6700f9e3f） |
| 3. `docs/notes/a11y-manual-check.md`「D. index.html」が旧トップの手順 | 直した（6700f9e3f） |
| 4. `docs/notes/site-findings.md`「index.html の特殊性」がライブラリを稼働中と書く | 直した（解消済みに置き換え、6700f9e3f） |
| 5. `docs/notes/saikyo-page-design.md` の「トップは navbar を使わない」 | 直した（6700f9e3f） |
| 6. `docs/notes/cloudflare.md` の「innerHTML は index.js に1箇所」 | 直した（日付つきの調べの記録なので注記、6700f9e3f） |
| 7. `docs/notes/search-for-agents.md` の top/ の行 | 意図どおり（調べた時点の記録で、同じ表の pro/ も当時の状態のまま） |
| 8. `docs/notes/pro-pages.md`・`static-generation.md` の「top/ が読む」 | 直した（6700f9e3f） |
| 9. 新トップに `apple-touch-icon` の `<link>` が無い | 意図どおり（ほかの生成ページも同じ。iOS は既定のパス `/apple-touch-icon.png` を読む） |
| 10. `/top/index.html` は転送されず 404 | 意図どおり（未公開・noindex の間の URL で、貼られるのは `/top/`。行を増やさない） |
| 11. `ASSET_PREFIX = ""`・`PAGE_URL = SITE_URL` の別名が残る | 意図どおり（変更行数を最小にした） |
| 12. `check-assets.yml` のコメントの変更を実行で確かめる | 確かめた: 「公開対象の検査」 run 47486071259（49ba9aa31）・47486568595（6700f9e3f）・47486651808（d32f58f10）とも success |

2回目のレビューは受けていない（1回目の後の直しは docs だけで、コード・生成物は変えていない）。

#### cloudflare の取り込み

- origin/cloudflare が b202462d0 → 04433287c（PRP-81 のマージ）に進んだ。`git merge-tree` で衝突なしを確かめて取り込んだ（d32f58f10）。取り込んだ後のテスト 2690 件 OK

#### regenerate-page.yml の比べ（dry_run・all）

- 起動前に実行中・待機中の run を見た: 無し（シートを読み書きする実行なし）
- run 47486573194（compare_ref＝origin/cloudflare 04433287c）: 成功、注釈「compare: 差分なし」
- run 47486580773（compare_ref＝作業ブランチ自身 6700f9e3f、同じコードどうし）: 成功、注釈「compare: 差分なし」
- 楽天の書影による差: この回は比べに出なかった（作業ブランチは 75cd9441e で取り直し済みで、両方のコードの生成で同じ中身になった）。cloudflare との差には `data/rakuten_books.json` が入る（上の 75cd9441e。コードによらないデータの取り直し）

#### cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`、ログを除く）

| ファイル | 中身 |
|---|---|
| `index.html` | 手書きのトップ → 新トップの生成物（題・noindex なし・og:url `https://ryoei.pro/`） |
| `top/index.html` | 消した（`top/birthdays.json` は残る） |
| `index.css`・`index.js`・`img/hero-bg.webp` | 消した |
| `assets/vendor/` の aos・glightbox・isotope-layout・purecounter・typed.js・waypoints | 消した（8ファイル） |
| `scripts/generate_top_page.py`・`scripts/regenerate.py`・`scripts/tests/test_top_page.py` | 出力先の切り替えと検査 |
| `_redirects` | `/top`・`/top/` → `/`（301） |
| `navbar.js` | 白地のナビの判定を `/`・`/index.html` に |
| `.github/workflows/check-assets.yml` | 許可リストの `top` のコメント |
| `llms.txt` | 先頭の説明・トップの行 |
| `data/rakuten_books.json` | 楽天の書影の取り直し（生成し直しのとき。コードの変更によらない） |
| docs | `docs/handover.md`・`docs/new-site-design.md`・`docs/notes/` の top-page・static-generation・redirects・cloudflare・design・a11y-manual-check・site-findings・saikyo-page-design・pro-pages |

#### プレビューでの確かめ（ブランチ名の別名 URL、d32f58f10、UA に mj-internal）

- `curl`: `/` 200・`/index.html` 200・`/top` 301 → `/`・`/top/` 301 → `/`・`/top/birthdays.json` 200・`/top/index.html` 404・`/index.css` 404・`/assets/vendor/aos/aos.js` 404・`/r/` 200。`/` に `name="robots"` は0件、題「日本プロ麻雀連盟の選手と大会のデータ | ryoei.pro」、og:url `https://ryoei.pro/`
- Playwright（Chromium）: `/` を 360・400・1280px × 明暗の6画面（`docs/logs/CHAT-1205-TOP-28/top-<幅>-<明暗>.png`）。6画面とも白地のナビの帯が出て、横のはみ出しなし（scrollWidth＝幅）。コンソールのエラーは Cloudflare Web Analytics の beacon の読み込み失敗1件だけ（このコンテナのプロキシが static.cloudflareinsights.com をつながないため。ほかのページも同じ）。`/top/` を開くと `/` に着く
- 本番は変えていない（マージしていない）

## 報告

- 状態: 取り下げ（2026-12-09 の決定、CHAT-1209-TOP-62。work/1205-top の公開の準備は CHAT-1209-TOP-53〜55 で cloudflare から作り直した） / 続き: CHAT-1205-TOP-29
- ブランチ: work/1205-top
- ログ: https://github.com/retroeater/mj/blob/work/1205-top/docs/logs/CHAT-1205-TOP-28.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-top
- 確認用URL: プレビューあり（URL は最終報告）。`/`（新トップ。ナビの帯の下に h1「ryoei.pro」、お気に入りの予定・誕生日・新着の番組の面）と `/top/`（`/` に転送）
- マージ: 未（指示の「マージ: 判断待ちで止まる」のとおり。チャット側がプレビューを見てから平野さんに聞く）
- issue: #101
- 判断が必要なこと:
  - cloudflare へのマージ（`git push origin work/1205-top:cloudflare`。マージで本番のトップが替わる）
  - `top/birthdays.json` は生成スクリプトのコメントの予定（`/birthdays.json`）でなく、今の URL のまま置いた（理由は `## 経過`「top/ 配下のデータの置き場所」）
  - navbar のロゴの href は `/index.html` のまま（`/` に着くのと同じページ。`/` に直すなら全ページの見た目は変わらないが navbar.js の変更が増えるので、この指示では変えていない）
  - `docs/notes/redirects.md` の `/top`・`/top/` の「入れた日」は 2026-12-05（予定）。マージの日が違えば直す
- 未確認の項目:
  - 本番での見え方（マージ前のため）
  - `data/rakuten_books.json` の差（楽天の書影の取り直し）はマージに入る。コードの変更によらない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4047670f）: https://github.com/retroeater/mj-logs/tree/main/guide/4047670f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md

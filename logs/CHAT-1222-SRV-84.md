# CHAT-1222-SRV-84

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-404（origin/cloudflare から作った）
- 着手時HEAD: 6d4bd28dac

## 指示

【Claude作成】Claude Code 向け指示：404 のページに「もしかして」（P1）と入口4つ（P3）を足し、プレビューで止まる
Chat-Ref: CHAT-1222-SRV-84
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1222-srv-404 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
404 のページを、迷った人が次へ進めるページにする。開こうとした URL から選手・大会の候補を出す「もしかして」（P1）と、よく使う入口4つ（P3）を足す。あわせて、VTR の提案の docs の1行（title-pages.md の search.json の `s`）を足す。
決定（2026-12-15、平野さん。CHAT-1215-SRV-63 の前後のチャット）

* 404 のページは工夫する。モチーフ（キャラクター）は使わない。「ちょっと気の利いた、実用的」な形にする
* 入れるもの: P1（開こうとした URL から選手・大会の候補を出す「もしかして」）、P3（連盟プロ・タイトル戦・放送対局・カレンダーの入口4つ）
* 入れないもの: 牌で 404 を表す絵、「流局」の一言、「山から1枚引く」、廃止の案内、今日の一問への入口
* P4（404 が出た URL を数える）は ANL の受け持ちで、Cloudflare の側のデータで数える（CHAT-1215-ANL-04）。404 のページには計測を足さない
* 受け持ち: 404 の工夫は SRV（CHAT-1215-SRV-63 の担当の決定）

前提（チャット側。平野さんの決定ではない）

* `404.html` は手書きで、再生成の対象外（CHAT-1219-SRV-71・CHAT-1222-SRV-83 で head のアイコンの宣言を手で足した）。右の余白は `.mj-margin-text` で直した（docs/decisions/site-review.md の 2026-10-09 の決定）。今の中身・読み込む CSS と JS・CSP の扱いは要確認
* 候補の元は、新しいデータを作らず、今ある索引を読む形を想定（要確認）: pro/search.json（添字8が slug）、title/search.json、houou などの search.json。404 のページで読むのは、URL の形から当たりの付くものだけにして、最初の表示を重くしない
* URL の形の例（要確認・Code が実物から決める）: `/pro/<slug>/…` の slug の打ち間違い、旧 URL（`*.html` のページ。docs/notes/redirects.md の転送の一覧）、大会名・選手名の一部。候補の出し方（一致の度合い・出す数）は Code が決め、理由を書く
* 検索の部品 `assets/suggest.js` は SUG の受け持ち。この作業では変えない（使うだけならよい。変えるのが要るなら止まる）
* 404 のページはどの深さの URL でも出るので、相対パスに頼らない（今の `404.html` の `/favicon.svg` のような根からのパス）
* 入口4つの行き先: /pro/・/title/・/live/・/calendar/（要確認）。言い回しはサイトのナビと同じ語にする
* docs の1行: docs/notes/title-pages.md の search.json の鍵を説明している行に、`s`（slug）の説明を足す（CHAT-1221-VTR-02 の提案。`build_search_data()` の docstring と pro-pages.md に説明がある）

手順

1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で `404.html`・`assets/suggest.js`・`docs/notes/title-pages.md` を変えている未マージの work/ が無いかを確かめる。今の `404.html` と、本番で 404 が出たときの配信（Workers の扱い・CSP）を読み、候補の元に使える索引と大きさを表にする。CHAT-1215-ANL-04 のログの上位のパスを見て、P1 が当たりを付けられる URL の形を3〜5種類に分ける
2. `404.html` に P1 と P3 を足す。P1 は候補が無いときは出さない（空の枠を見せない）。テストを足して流す（URL の形ごとに候補が出ること・出ないこと。足したテストは、直しを外すと落ちることを確かめる）。docs/notes/title-pages.md に `s` の説明の1行を足す。404 のページの作りを docs/notes/ の当たる文書に書く
3. プレビューで、手順1の URL の形ごとに1つずつ（候補が出る形と、出ない形を含む）を開き、Chromium の 390px・1280px の明暗で撮る。WebKit が使えれば 390px の明も撮る（CHAT-1221-SRV-80 の WebKitGTK の手順）。判断待ちで止まり、平野さんがプレビューで開く URL を報告に並べる

止まる条件

* #734 が閉じている、他セッションの着手中コメントがある
* 未マージの work/ ブランチが `404.html`・`docs/notes/title-pages.md` の同じ箇所を変えている
* P1 に、新しいデータの生成・ワークフローの変更・`assets/suggest.js` の変更が要る
* 404 のページで読むデータが、1つの URL で合わせて 300KB（圧縮前）を超える（大きさと、減らす案を書いて止まる）
* CSP のために、P1 の作りに `_headers` の変更が要る
* テストが通らない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-84.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。#734 は open、他セッションの着手中コメントなし（最後は SRV-83 の結果）。指示欄の末尾は指示文の最後の行と一致。雛形の行は揃っている。未マージの work/ で `404.html`・`assets/suggest.js`・`docs/notes/title-pages.md` を変えているもの、件名に 404 を含むものは無い
- 手順1: #734 に着手のコメント（7920484259）

### 今の 404.html と配信

- `404.html` は手書き・再生成の対象外。head は SRV-83 のアイコンの2行と `/style.min.css`、Web Analytics のビーコン。本文は `.mj-margin-text` に見出しと2行の案内と「トップへ戻る」。body の `.mj-404` を style.css の色の規則と navbar.js が見る
- 配信: `wrangler.jsonc` の `html_handling: "none"`・`not_found_handling: "404-page"`。どの深さの URL でも、そのパスのまま 404 で 404.html を返す
- CSP（`_headers`）: `script-src 'self' https://static.cloudflareinsights.com`、`connect-src 'self' https://cloudflareinsights.com`。インラインの script は動かないので、手書きのページの決まりどおり同名の `404.js`（根に置く。check-assets は最上位の `*.js` を許す）にした。同じオリジンへの fetch・HEAD は `connect-src 'self'` で通る。`_headers` の変更は要らない

候補の元に使える索引（どれも作り直しで毎朝書かれる生成物。新しいデータは作らない）:

| 索引 | 大きさ（圧縮前） | 中身 | 使い道 |
|---|---:|---|---|
| `pro/search.json` | 176,787 B | `players`: 名前・読み・ローマ字・…・期・写真・slug（添字8） | 選手の候補（使う） |
| `title/search.json` | 100,832 B | `t` 大会（名前・URL）、`m` 回（名前・URL・年・…）、`p`・`a`・`s` | 大会と回の候補（使う） |
| `houou/search.json` | 121,157 B | 鳳凰戦の選手（slug を含む） | pro/ と重なるので使わない |
| `jwrc/`・`ouka/`・`wrcr/search.json` | 60,681・31,412・36,809 B | 各リーグの選手 | 同上 |
| `log/search.json` | 899,921 B | 店・駅 | 大きく、404 の当たりに関係しないので使わない |

URL の形（CHAT-1215-ANL-04 のログの上位30件と、今の転送を見て分けた）:

| 形 | ANL-04 の上位での例 | 今の扱い |
|---|---|---|
| 有るディレクトリの末尾の `/` なし | `/houou/players`・`/jwrc/players`・`/ouka/players`・`/wrcr/players` | その後に `_redirects` で 301 になった（本番で確かめた。`/calendar`・`/title/houou` なども 301）。404 のページに来ないので、末尾に `/` を付ける形は作らなかった（1回目の実装では作ったが、レビューの後に外した） |
| 消した旧ページ（`*.html`） | `/jpml_logs.html` | 301（`_redirects`、2026-12-18）。来ない |
| 選手の個別ページの違い（`/pro/<何か>/`） | 上位には無い（ボットが大半のため）。打ち間違い・古い slug・日本語の名前を想定 | pro/search.json から3人まで |
| 大会・回の違い（`/title/<大会>/<何か>`） | 同上。回の番号の違い・大会名の打ち間違いを想定 | title/search.json から回2つと大会 |
| ほか（拡張子の無い末尾・2段以上） | `.html` の付け忘れ、`/live/…` の深い URL の違い | `<パス>.html` → 上の階層の順に HEAD で確かめ、有る最初の1つ |
| ボットの探り・端末が取りに来るもの | `/wp-admin/index.php`・`/.env`・`/.aws/credentials`・`/apple-touch-icon-*.png` | 1段で拡張子のあるものは何も読まずに出さない。2段以上（`/wp-admin/index.php`）は HEAD で確かめて無いので出さない |

### 作り（8b237808a2 → cd84644385・db68cc1883）

- `404.html`: 案内の下に「もしかして:」の枠（`<div id="mj-404-maybe" hidden>`、中は空の `<ul>`）、「よく使う入口:」の4つ（連盟プロ `/pro/`・タイトル戦 `/title/`・放送対局 `/live/`・カレンダー `/calendar/`。navbar.js の共通ナビと同じ語と行き先）、`</main>` の後に `<script src="/404.js">`。style.css は変えていない（素の一覧）
- `404.js`: `location.pathname` の形を分け（`classify`）、候補を集めて（`candidates`）、あれば枠に並べて出す（`render`。textContent と href で入れる）。候補が無ければ枠は隠したまま。URL は区切ったパスから根の `/` で組み立て直す
  - 選手: slug の英字の編集距離2以内（90〜70点）、姓名の語がすべて一致（80）、ローマ字の姓名と距離2以内（70）、名前・読みの一致（100）・部分一致（60）、名字だけ（40）。強い当たり（60以上）があれば弱い当たりは混ぜず、3人まで。理由: 打ち間違いの候補は少ないほうが選びやすく、名字だけの当たりは多すぎるため（名字だけのときは索引の順で先頭の3人。`簡略化:` のコメントに書いた）
  - 大会: 大会の slug が一致すればそれ、無ければ4字以上で距離2以内の大会。回は URL の番号に近い順に2つ、その後に大会のページ。理由: 回の番号違い（まだ無い期など）が多いと見て、近い回と一覧の入口を出す
  - 近く: 拡張子の無い末尾は `<パス>.html`、次に上の階層を深い順に3つまで（根は入口4つと重なるので出さない）を HEAD で確かめ、最初に有った1つ（多くて4回、当たったら止める）
- 読むデータ: 1つの URL で多くて pro/search.json の 176,787 B（上限 300KB の内）。索引を2つ読む形は無い。当たりの無い形では何も読まない
- `assets/suggest.js` は変えていない（使ってもいない。候補の並びは素の一覧で足りた）
- docs: docs/notes/title-pages.md の search.json の鍵の行に `s`（名前 → slug）を足した。docs/notes/redirects.md に「404 のページ（CHAT-1222-SRV-84）」の節を足した（形・候補・読むもの・検査）
- 本物の索引で確かめた例: `hisato.sasaki.23`・`hisato-sasaki`・`sasaki.hisato.22`・`ささきひさと` → 佐々木寿人（22期）だけ、`佐々木`・`sasaki` → 佐々木の3人、`tarou.yamada`・`aaa` → なし、`/title/houou/44.html` → 第42期・第41期・鳳凰戦、`/title/mastres/` → 麻雀マスターズ。選手1,097人の照合は 12ms 以内

### テスト

- `scripts/tests/js/not_found.test.js`（12件）: 形の分け方、上の階層、近く（`.html` → 上の階層の順・当たったら止める・多くて4回・無ければ出さない）、`//` で始まるパスから外の URL を作らない、表示の decode、選手（打ち間違い・逆順・`.html` 付き・日本語・当たらない語）、大会（回・打ち間違い・短い語・当たらない語）、当たりの無い形では何も読まない、描画（候補が無ければ隠したまま・リンクの字と行き先）、404.html の枠と入口
- 直しを外すと落ちる: 404.js を消す・404.html を戻すと落ちる。`//` の直しを戻す変異と、大会名の長さの下限を外す変異で、それぞれの検査が落ちる（戻すと通る）
- `python3 -m unittest discover -s scripts/tests` OK（skip 1）、`node --test scripts/tests/js/*.test.js` 375件 pass

### レビュー（新しい文脈のサブエージェント、2往復）

| 往復 | 指摘 | 扱い |
|---|---|---|
| 1 | must-fix: なし | — |
| 1 | should-fix: `//evil.com/x` のようなパスで、`path + '/'` が外のオリジンへの HEAD と href になる（今は CSP と CORS で止まる） | 区切ったパスから組み立て直し、検査を足した（cd84644385） |
| 1 | should-fix: HEAD の空振りが、ANL の 404 の件数（ボット以外）に混ざる | 直さず、docs に書いて判断待ちにした（下の「判断が必要なこと」） |
| 1 | should-fix: `.html` の無いパスで `<パス>.html` を候補にしない | `<パス>.html` を先に確かめる形にした（cd84644385） |
| 1 | should-fix: docs の「HEAD 1回」と表の例（今は 301）が実物と違う | 表を直した（cd84644385） |
| 1 | should-fix: 短い大会名（`/title/ou/`）がどれかに距離2以内で当たる | 4字以上だけ編集距離で当てる（cd84644385） |
| 1 | should-fix: テストが本物の確かめ・描画を通らない | 本物の `firstExisting`（回数・止めること）と `render`（fake_dom）を検査した（cd84644385） |
| 1 | nit: 表示がパスのまま・名字だけの候補・pro の `.html` 付き・日本語の大会名・`%2e%2e`・索引の形が違うときの拒否 | 表示の decode、`.html` を落とす、`簡略化:` のコメント、最後の `.catch` を足した。日本語の大会名・`%2e%2e` は直していない（害なし） |
| 2 | must-fix・should-fix: なし。末尾の `/` を補う形を外しても、`index.html` のあるディレクトリはすべて `_redirects` で 301 になる（漏れ0件） | — |
| 2 | nit: redirects.md の「検査:」の行が古い、`io.exists` を外して渡している | 直した（db68cc1883） |
| 2 | nit: 日本語の大会名、`%2e%2e`、末尾が `x.` のパスで `x..html` を確かめる | 直していない（害なし） |

### プレビューでの確かめ（cd84644385 の版。db68cc1883 は関数の渡し方と docs だけ）

Chromium（390px・1280px × 明暗、24枚）と WebKitGTK 2.52（390px の明、6枚）で同じ結果。画像は scratchpad にだけ置いた（選手の名前が写るため、リポジトリには入れない）。コンソールの誤りは、ページ自身の 404 と、HEAD の空振りの 404 と、Web Analytics のビーコン（この環境から届かない）だけ。

| 形 | 開いた URL | 「もしかして」 |
|---|---|---|
| 選手 | `/pro/hisato.sasaki.23/` | 佐々木寿人（22期） |
| 大会 | `/title/houou/44.html` | 第42期鳳凰戦・第41期鳳凰戦・鳳凰戦 |
| `.html` の付け忘れ | `/resource_dictionary` | `/resource_dictionary.html` |
| 上の階層 | `/live/judan/99/zz.html` | `/live/judan/` |
| 出ない（2段・無い） | `/wp-admin/index.php` | 枠を出さない |
| 出ない（1段・拡張子） | `/.env` | 枠を出さない（何も読まない） |

- 入口4つと「トップへ戻る」はどの URL でも出る。明暗とも文字とリンクの色は今の 404 のページの規則のまま

## 報告

- 状態: 判断待ち / 続き: CHAT-1222-SRV-85
- ブランチ: work/1222-srv-404
- ログ: https://github.com/retroeater/mj/blob/work/1222-srv-404/docs/logs/CHAT-1222-SRV-84.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-srv-404
- 確認用URL: プレビューあり（URL は最終報告）。開いて見る URL（プレビューのホストの後ろに付ける）: `/pro/hisato.sasaki.23/`（選手）・`/title/houou/44.html`（大会）・`/resource_dictionary`（`.html` の付け忘れ）・`/live/judan/99/zz.html`（上の階層）・`/wp-admin/index.php`（出ない）・`/.env`（出ない）。この版で見えるはずの印: 404 のページに「よく使う入口:」の4つ（連盟プロ・タイトル戦・放送対局・カレンダー）が出る
- マージ: 未（平野さんの判断待ち）
- issue: #734
- 判断が必要なこと:
  - マージしてよいか（iPhone の Safari で上の URL を開いて見た後に）
  - 「もしかして」の HEAD の空振り（上の階層などを確かめて無かったもの）は、Cloudflare の 404 の件数（P4、RDR の月次の CSV）に、ブラウザの UA の 404（ボット以外）として入る。404 のページを開いた1回あたり多くて4件。決定の「404 のページには計測を足さない」には触れないが、P4 の数を少し膨らませる。(a) このままにし、数えるときに HEAD を除く（`clientRequestHTTPMethodName`。RDR・ANL の受け持ち）、(b) 上の階層の確かめをやめる（候補は選手・大会だけになる）、のどちらにするか。Code は (a) を勧める（候補の役に立つ分が大きく、除くのは集計の側の1条件）
  - 「近く」の候補は、行き先のページの名前を読まずにパス（`/live/judan/` など）で出している（名前を読むと、ページ本体を GET して重くなるため）。このままでよいか
- 未確認の項目:
  - iPhone の Safari での見え方（WebKitGTK では確かめた）。平野さんがプレビューで上の URL を開けば済む
  - 本番の 404 で Web Analytics のビーコンと 404.js が並んで動くこと（この環境からビーコンのホストに届かないため。CSP の `script-src` には両方入っている）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d0c8ed85）: https://github.com/retroeater/mj-logs/tree/main/guide/d0c8ed85

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/58527901.md

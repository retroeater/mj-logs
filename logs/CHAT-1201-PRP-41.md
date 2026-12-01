# CHAT-1201-PRP-41

- 着手日時: 2026-12-01
- 対象issue: #641
- ブランチ: work/1101-prp-pub
- 着手時HEAD: d3e4f865f

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチで、pro/ のトップの表の見出しを固定し、5大会の個人成績の名前の面から SNS のリンクを外す
Chat-Ref: CHAT-1201-PRP-41
マージ: 判断待ちで止まる（プレビューを平野さんが見てから。このブランチのマージは pro/ の公開で、別の指示で行う）
貼る時機: いつでも（CHAT-1201-PRP-39 は判断待ちで済んでいる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1101-prp-pub の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（pro/ の公開のブランチで、公開の前に入れる変更を重ねているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。
取り込みの衝突: 生成ページと docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。ほかの文書で両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-39 のログの `## 報告` の状態が「判断待ち」であることを確かめ、違えば止まる。

## 目的
平野さんがプレビューで公開のブランチを見た結果（2026-12-01）の直し2点を入れる。(1) pro/ のトップの表の見出しを、下へ送っても上に残す (2) 個人成績の名前の面から X・YouTube などのリンクを外す（写真から pro/ の個別ページへ行けるようになったため）。

### 決定（2026-12-01、平野さん）
- pro/ のトップの表の見出しの行（名前・所属・入会期・鳳凰・桜花）を、表を下へ送っても画面の上に固定する。公開のブランチに入れる
- 鳳凰戦・女流桜花・WRC・WRC-R・最強戦の5つの個人成績のページの名前の面から、X・note・YouTube などの SNS のリンクを外す。写真から pro/ の個別ページへ行け、個別ページの名前の面に SNS のリンクがあるため。2026-11-30 の S6 の「SNS のアイコンを出す」の部分を置き換える（写真の X へのリンクを外すのはそのまま）。pro/ の個別ページの SNS のリンクは残す
- CHAT-1201-PRP-39 の判断待ちへの回答: 個別ページの段位・性別のチップは今の形（2段目に同じ幅、並びは所属・入会期・誕生日・段位・性別）でよい。性別の表示は「男性」「女性」のまま（名簿の値は「男」「女」）
- 個別ページの AI 検索の例文は「例：これまでの成績は？」のままでよい
- プレビューの確認（2026-12-01）: 白鳥翔・魚谷侑未の個別ページ、live/ の対局ページ、title/ の期のページ、帰り道の回、段位・性別の絞り込みは OK。iPhone の Safari でも1ページ確かめた

### 前提（チャット側。平野さんの決定ではない）
- SNS のリンクを外すのは公開のブランチだけ。本番（cloudflare）の個人成績の写真は、まだ pro/ へリンクしていないので、本番だけで外すと SNS へ行く道が無くなる（要確認: 本番と公開のブランチの名前の面の違い）
- 2026-12-01 18:00 ごろ、チャット側が REST で未マージの work/ と cloudflare を比べた範囲では、`generate_pro_pages.py`・`generate_houou_pages.py`・`generate_saikyo_pages.py`・`assets/league.js`・`scripts/lib/sns_icons.py` を変えているのは work/1101-prp-pub だけだった（着手時に Code が確かめ直す）
- 名前の面の SNS のアイコンは `scripts/generate_houou_pages.py`・`scripts/generate_saikyo_pages.py` が `lib.sns_icons` を読み、`assets/league.js` も関わっていそう（要確認。開いた関数名と行番号をログに書く）。外した後に使われなくなる import・関数・CSS は消す。pro/ が使う `lib.sns_icons` 自体は残る
- 見出しの固定は CSS（`position: sticky`）で足りる見込み。画面の上の帯（ナビ）の下に止める位置合わせと、表を囲む要素の `overflow` で効かなくならないかを確かめる（要確認）。表の外枠の作りを変えないと効かないときは、変えずに止まって報告する
- 帰り道のタマシュ・エルドスの回（wayhome/o28svvuVI0M.html）は、チャット側がプレビューを見た範囲で写真もリンクも無い（「プロ」シートに居ない人には写真・リンクを出さない作りと見られる）。この指示では触らない

## 手順
1. 取り込みと確かめ: origin/cloudflare を取り込み、上の前提の「要確認」を実物で確かめる（食い違えば止まる）。`git branch -r --no-merged origin/cloudflare` の各ブランチと、変えるファイルの重なりを見る。CHAT-1201-PRP-39 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1201-PRP-41` を足す
2. pro/ のトップの表の見出しを固定する。プレビューで、幅 360px と 1280px の両方で、表を下へ送ったときに見出しが帯の下に残り、行と重なって読めなくならないことを確かめる。絞り込みのシート・検索欄・★の注記の動きが変わっていないことも確かめる
3. 5つの個人成績のページの名前の面から SNS のリンクを外し、全ページを作り直して差分を確かめる。プレビューで、白鳥翔（鳳凰戦・最強戦）と、女流桜花・WRC・WRC-R からそれぞれ1名の名前の面を見て、SNS のリンクが無く、写真から pro/ の個別ページへ移ることを確かめる。pro/ の個別ページの SNS のリンクは残っていることも確かめる

## 止まる条件
- 前提が実物と食い違う
- 見出しの固定に、表の外枠の作り（`overflow` を持つ要素・表の組み方）の変更が要る
- 作り直しの差分に、変えた2点と、取り込み・シートの新しいデータで説明できる変化のほかが出る（想定外の行を全部ログに書いて止まる）
- 未マージの work/ ブランチが変えるファイルの同じ関数・同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所なら止まらずにログに書く）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューで平野さんが見るページと見どころを、PRP-39 と同じ表の形で書く（URL はパスだけ）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-41.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認（2026-12-01 18:07 JST）

- 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・取り込みの衝突）はそろっている。「作業ブランチの片付け」の行は無い（止まらずに書く）。同じ Chat-Ref のコミットは無い
- PRP-39 のログの状態は「判断待ち」。ローカルの work/1101-prp-pub はリモートと同じ（d3e4f865f）なので切り替えた。PRP-39 のログの状態に続きを足し、このログと同じコミット（263514c2d）で push

### 1. 取り込みと前提の確かめ

- `git merge origin/cloudflare`（26f48acee）: 衝突は title/ の生成物 22件だけ（gpmax 5・judan 8・jwrc 1・masters 2・oui 2・pro-queen 4）。cloudflare 側を取り、後の作り直しで公開の段の行き先（`/pro/<slug>/`）に戻した
- 未マージの work/ で `scripts/generate_pro_pages.py`・`generate_houou_pages.py`・`generate_saikyo_pages.py`・`assets/league.js`・`assets/saikyo.js`・`scripts/lib/sns_icons.py`・`style.css` を変えているものは無い（公開のブランチを除く）
- 本番（cloudflare）と公開のブランチの名前の面: 本番は「写真はリンクなし＋X・note・YouTube のアイコン」、公開のブランチは「在籍者の写真から `/pro/<slug>/`＋アイコン」。前提のとおり
- SNS のアイコンを作る場所（開いた関数と行）:
  - 鳳凰戦・女流桜花・WRC・WRC-R: `scripts/generate_houou_pages.py` の `load_profiles()`（306〜327行の `sns_ids`〈`sns.fetch_pros()`・`sns.lookup()`〉で note・YouTube を引き `Profile(note=, youtube=)` へ）と `render_players()`（459〜460行の `houou_sns` の JSON）、`scripts/lib/results.py` の `Profile.x/note/youtube` と `player_data()` の `"sns"`、`assets/league.js` の `SNS_LINKS`・`snsIcons()`（656〜680行）と `renderPlayer()` の呼び出し（703行）
  - 最強戦: `scripts/generate_saikyo_pages.py` の `players_data()`（行の添字8 `[X, note, YouTube]`・`"s"`）と `load_sns_ids()`（1680行）、`assets/saikyo.js` の `SNS_LINKS`（692行）・`snsIcons()`（957行）と `renderPlayer()` の呼び出し（995行）
  - pro/ は `lib/sns_icons.py` の `sns_icon()` を使い、この指示では変えない

### 2. 見出しの固定（止まった）

- pro/ のトップの表 `.mj-pro-table` は、角を丸めるための `overflow: hidden` を持つ（style.css の `.mj-pro-table`）。表より上の祖先に overflow の指定は無い
- プレビューで見出しのセルに `position: sticky; top: 0`（帯の下を狙うなら 48px）をその場で当てて確かめた（ファイルは変えていない）:

| 幅 | 表の overflow | 下へ送った後の見出しの位置 |
|---|---|---|
| 360px | hidden（今の形） | 画面の外（-2,231px。固定されない） |
| 1280px | hidden（今の形） | 画面の外（同じ） |
| 360px | clip に替えた場合 | 0px（固定される。角の丸めも残る） |
| 360px | visible に替えた場合 | 0px（固定されるが角の丸めが消える） |
| 1280px | clip に替えた場合 | 0px |

- 帯（ナビ、48px）は pro/ では固定されておらず（`position: relative`）、下へ送ると一緒に流れる。見出しは画面の上端（0px）に止まる形になる
- 表の外枠の `overflow` を替えないと効かないので、止まる条件「見出しの固定に、表の外枠の作り（`overflow` を持つ要素）の変更が要る」に当たる。見出しの固定は入れていない（手順3 は見出しと独立しているので進めた）

### 3. 個人成績の名前の面から SNS のリンクを外す（cf6f3f215）

- 上の場所からアイコンと、使われなくなったものを消した: `league.js` の `SNS_LINKS`・`snsIcons()`・その export、`houou_sns` の JSON、`results.Profile` の `x`・`note`・`youtube` と JSON の `sns`、`load_profiles()` の SNS ブックの読み取り、`saikyo.js` の `SNS_LINKS`・`snsIcons()`、最強戦の行の添字8（SNS の ID）と `"s"`・`load_sns_ids()`（対戦相手は添字10、slug は添字11。`ask_roster()` の名前の面の行は `p[8]`）、最強戦のページの色の規則の `.mj-pro-sns`。pro/ の `.mj-pro-icons`・`.mj-pro-sns` と `lib/sns_icons.py` は残した
- 検査: `test_houou_pages.py` の `PlayerSnsTest.test_no_sns_in_player_data_or_page`（JSON に `sns`・`x` が無い、一覧に `houou_sns` が無い）・`NameFaceJsTest.test_no_sns_icons`、`test_saikyo_menu.py` の `PlayerSlugTest`（12要素・slug は添字11・`"s"` が無い）。変更前のコードでは3件落ちる。SNS の検査（`test_icons_for_ids`・`test_sns_ids_in_player_data`・`test_load_sns_ids`・`SnsIdsTest`）は消し、`test_saikyo_vs` の添字・`test_canonical`・`test_saikyo_check` の `load_sns_ids` の差し替えを直した
- 作り直し: `regenerate-page.yml` の `houou_pages ouka_pages jwrc_pages wrcr_pages saikyo_pages title_pages`（check run 46614565868「止まるページなし」→ 本生成 run 46614864500）、コミット 277a81bfc。起動の前に動いている実行は無く、生成はスプレッドシートを読むだけ

| 種類 | 件数 | 中身 |
|---|---|---|
| `*/results/*.json`（houou 715・ouka 178・jwrc 324・wrcr 191） | 1,408 | 旧版から `"sns"` を除くと新版と同じ（全件、スクリプトで照合） |
| `houou/`・`ouka/`・`jwrc/`・`wrcr/` の `players/index.html` | 4 | `houou_sns` の script の1行を除いただけ |
| `saikyo/players/index.html` | 1 | 各行の添字8と `"s"` を除いただけ（462名、各12要素） |
| `title/` の期ページ | 22 | 取り込みで cloudflare 側を取った衝突の分が、公開の段の行き先（在籍者は `/pro/<slug>/`）に戻った |
| ほか | 0 | |

- プレビュー（Workers Builds: mj success、UA に mj-internal）: 鳳凰戦・最強戦・WRC・WRC-R の白鳥翔、女流桜花の魚谷侑未（ダーク）で、名前の面の SNS のリンクは0件、写真を押すと `/pro/sho.shiratori.23/`・`/pro/yuumi.uotani.25/` へ移る。`/pro/sho.shiratori.23/` の名前の面の SNS のリンクは2つ残る

### 4. 差分レビュー（新しい文脈のサブエージェント、1回）と記録

- must-fix なし。should-fix: 文書が SNS のアイコンを「ある」と書いていた（`docs/notes/houou-top.md` の名前の面と成績 JSON、`docs/notes/saikyo-page-design.md` の名前の面と「X へは名前の面のアイコンから」、`docs/notes/pro-pages.md` の添字12・`sns_ids`）→ 直した。`test_saikyo_vs.py` の使われなくなった `mock` の import → 消した（6d6a79169）
- nit: 検査の `SHAPES` の名残 → 消した。`load_profiles()` の `x_profiles` は写真のために要るのでそのまま。title/ の差分は経過の3に書いた
- 確かめられたこと: 消した部品の参照は残っていない／未使用の import は無い／pro/ はアイコンを保つ／生成物の照合（上の表と同じ）／テスト全件・node 295件 OK
- docs/decisions: pros.md に PRP-41 の節（見出しの固定は入れていないことを添えた）。S6 の「SNS のアイコンを出す」の行（pros.md・houou.md）と saikyo.md の CHAT-1104-SKN-01 のアイコンの行に「→ 置き換え」（f9a506125）

## 報告

- 状態: 中断（見出しの固定は止まる条件に当たり入れていない。SNS のリンクを外す方は済んで判断待ち） / 続き: CHAT-1201-PRP-42
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-41.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: プレビューあり（URL は最終報告）。この版の印: 個人成績の名前の面に X・YouTube のアイコンが無い
- マージ: 未（公開のマージは別の指示で）
- issue: #641
- 判断が必要なこと:
  - pro/ のトップの表の見出しの固定: 表 `.mj-pro-table` の `overflow: hidden`（角の丸め）のために `position: sticky` が効かない。選べる形: (a) 表の `overflow: hidden` を `overflow: clip` に替える（1行。角の丸めは残り、プレビューで見出しが 0px に止まるのを確かめた。`clip` は新しめのブラウザの機能〈記憶では Safari 16 以降〉で、古い端末では固定されず今の形になる）／(b) 表の `overflow` を外し、角の丸めをセルに付け直す（数行）／(c) 固定しない。**Code の見立て（決定ではない）**: (a)。どれも止まる条件の「表の外枠の作りの変更」に当たるので、選んでもらってから入れる。帯（ナビ）は pro/ で固定されていないので、見出しは画面の上端に止まる
  - SNS のリンクを外した5大会の個人成績のプレビューの確認（下の表）

平野さんがプレビューで見るページと見どころ:

| ページ | 見どころ |
|---|---|
| `/houou/players/?name=白鳥翔` | 名前の面に X・YouTube のアイコンが無い。写真を押すと `/pro/sho.shiratori.23/` へ |
| `/ouka/players/?name=魚谷侑未` | 同じ（`/pro/yuumi.uotani.25/` へ） |
| `/jwrc/players/?name=白鳥翔`・`/wrcr/players/?name=白鳥翔` | 同じ |
| `/saikyo/players/?name=白鳥翔` | 同じ。「対戦成績」のタブは今までどおり |
| `/pro/sho.shiratori.23/` | 名前の面の X・YouTube のアイコンは残っている |

- 未確認の項目:
  - 見出しの固定（入れていない）
  - Safari・実機での見え方（Chromium で確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 450712ad）: https://github.com/retroeater/mj-logs/tree/main/guide/450712ad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

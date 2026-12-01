# CHAT-1201-PRP-38

- 着手日時: 2026-12-01
- 対象issue: #641
- ブランチ: work/1101-prp-pub
- 着手時HEAD: 8cb84b846

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチで、末尾「/」の無い個別ページの URL の転送を確かめて入れ、公開の日の手順を今の形に直し、pro/ に関わる issue 10件の扱いの候補を挙げる。マージはしない Chat-Ref: CHAT-1201-PRP-38 マージ: 判断待ちで止まる（このブランチのマージが pro/ の公開になる。告知動画の後に、別の指示でマージする） 貼る時機: いつでも（PRP-37 と同じセッションでも、新しいセッションでもよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（公開の準備のため）。この指示では `origin/cloudflare` を取り込まない（PRP-37 で取り込んだ。次の取り込みは、AI 検索の指示か公開のマージの指示で行う）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-37 のログの `## 報告` を読み、状態が判断待ちで、取り込み直しが origin/work/1101-prp-pub にあることを確かめる（無ければ何もせず止まる）。PRP-37 のログの状態の末尾に `/ 続き: CHAT-1201-PRP-38` を足して push する。

目的
公開のブランチの取り込み直し（PRP-37）が済んだ。公開の前に残る作業のうち、AI 検索に関わらないものを片付ける（AI 検索の選手のカードと名簿は、AIC の直し〈CHAT-1201-AIC-56〉のマージを待って別の指示で行う）。番号は CHAT-1130-PRP-21 のログの「5. レビューの表」の番号。
決定（平野さん）

* 2026-11-30（L16）: 末尾の「/」の無い個別ページの URL を、まずプレビューで 404 かを確かめ、1行の規則で 301 にできれば公開のブランチに入れる。副作用があれば入れずに報告する
* 2026-11-30（E8）: 転送を入れた数週間後に、旧 `jpml_pros.html` を1件だけ URL 検査して 2026-11-12 の記録と比べる。公開の日の手順に1行足す
* 2026-11-15・11-30（O11）: Search Console の基準は、公開のマージの指示の冒頭で `fetch-gsc.yml` を手動で実行して取る（旧 `jpml_pros.html` への着地の件数も表にして残す）
* 2026-12-01（MCK のチャット経由）: pro/ に関わる issue 10件（#159・#13・#24・#82・#238・#405・#23・#22・#139・#416）の見直しは、#641 の指示で扱う。Code に「閉じる・題を直す・新サイト送りをやめる」などの候補を挙げさせ、平野さんが決める

前提（チャット側。平野さんの決定ではない）

* L16 の確かめ方: プレビューで `/pro/sho.shiratori.23`（末尾「/」なし）の応答を見る。すでに「/」付きへ送られていれば何も足さず、その旨を書く。404 なら、`_redirects` に1行の規則（`/pro/:slug` を `/pro/:slug/` へ 301 の形の見込み。書き方は docs/notes/cloudflare.md と title/ の既存の行に合わせる）を足して、次を全部プレビューで確かめる: `/pro/`・`/pro`・`/pro/search.json`・`/pro/plans.json`・`/pro/<slug>/`・`/pro/<slug>/index.html`・存在しない slug・`?q=` 付き。どれかが今と違う応答になるなら、入れずに戻して報告する。`_redirects` の行数・規則の数の上限（docs/notes/redirects.md）に響かないこと。`_redirects` 先頭の `/ /index.html 200` は消さない（CLAUDE.md「禁止事項」）
* 転送を足したら、転送の一覧（docs/notes/redirects.md）と、`_redirects` を確かめる既存のテストに足す（RDR の棚卸しの対象になる）
* 公開の日の手順の正は `docs/notes/pro-pages.md`「公開のマージ（#641）」と `docs/notes/pros-redirect-worker.md`。足す・直すもの: 冒頭で `fetch-gsc.yml` を手動実行して基準を取る（O11）／マージの指示でその時点の cloudflare をもう一度取り込む／P1（Workers Builds のプロジェクトを作る）の前にマージすると旧ページがそのまま出る（壊れはしない）こと／P1 の後に、API tokens の画面で `mj build token` が1本のまま（増えていない）ことを平野さんが見る（E12。値は申告値として書く）／転送の数週間後の旧ページの URL 検査（E8）／Workers の Spend limits に達すると転送の Worker も止まること（E11。PRP-37 で入れていれば重ねない）
* issue 10件の手がかりは、CHAT-1201-MCK-43 のログの `## 経過`「(5) の結果」の表（題・状態・最後の更新日・見直しの観点）。#159 のラベルは MCK の側（CHAT-1201-MCK-44）が変えるので触らない
* 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）

手順

1. L16 を上の確かめ方で行い、応答の表（URL・足す前・足した後）を `## 経過` に書く。入れたなら、テストと転送の一覧を足す
2. 公開の日の手順の文書を上のとおり直す（追記先の今の内容を読み、同じ趣旨の記述は置き換える）。#641 の本文の「公開の日」の手順を文書に合わせる
3. issue 10件を読み（本文・コメント・ラベル・新サイト送り〈親 #296〉かどうか）、1件ずつ、今の状態・pro/ の公開で何が変わるか・扱いの候補（閉じる／題を直す〈直した題の案〉／新サイト送りをやめる／そのまま）・Code の見立て（見立てであって決定ではないと書き分ける）を表にして `## 報告` に書く。issue の状態・題・ラベル・本文は変えない。テスト（`python3 -m unittest discover -s scripts/tests`）と、新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。上の「決定」のうち docs/decisions に無いものを足す

止まる条件

* 0章の確かめで、PRP-37 の取り込み直しが作業ブランチに無い
* L16 の規則を足すと、上の確かめの URL のどれかが今と違う応答になる（規則は入れずに戻し、応答の表を書いて、手順2・3は進める）
* テストが落ちる（直せる範囲は直してよい。直せなければ止まる）
* この指示で変えてよいのは、`_redirects`・そのテスト・docs・#641 の本文とコメントだけ。issue 10件は読むだけ
* この指示では `cloudflare` へマージしない（完了の報告は「判断待ち」）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューの URL はターミナルにだけ書く
* マージは冒頭の「マージ:」の行のとおり（しない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-38.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認（2026-12-01 11:12 JST）

- 「指示」欄の末尾は指示文の最後の行と一致（貼られた指示文は冒頭の雛形の行の改行が詰まって1段落になっていたので、そのまま写した。雛形の行〈Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ〉はそろっている。「作業ブランチの片付け」の行は無い〈止まらずに書く〉）。同じ Chat-Ref のコミットは無い。#641 は open
- PRP-37 のログの状態は判断待ちで、取り込み直し（8a033ba88・f2adef227）は origin/work/1101-prp-pub（8cb84b846、ローカルと同じ）にある。PRP-37 のログの状態に続きを足し、このログと同じコミット（d42c18fa8）で push。#641 に着手中のコメント（issuecomment-7298375937）
- この指示では cloudflare を取り込んでいない

### 1. L16（末尾「/」の無い個別ページの URL）

プレビュー（work-1101-prp-pub の別名、UA に mj-internal）で応答を見た。足す前（8cb84b846 の版）→ 1行の規則 `/pro/:slug  /pro/:slug/  301` を `/pro/:slug/  /pro/:slug/index.html  200` の次に足した版（af695c10d、試し）:

| URL | 足す前 | 足した後 |
|---|---|---|
| `/pro/sho.shiratori.23` | 404 | 301 → `/pro/sho.shiratori.23/` |
| `/pro/` | 200 | 200 |
| `/pro` | 301 → `/pro/` | 301 → `/pro/` |
| `/pro/search.json` | 200 | **301 → `/pro/search.json/`（壊れる）** |
| `/pro/plans.json` | 200 | **301 → `/pro/plans.json/`（壊れる）** |
| `/pro/sho.shiratori.23/` | 200 | 200 |
| `/pro/sho.shiratori.23/index.html` | 200 | 200 |
| `/pro/index.html` | 200 | **301 → `/pro/index.html/`（壊れる）** |
| `/pro/no.such.99/` | 404 | 404 |
| `/pro/no.such.99` | 404 | 301 → `/pro/no.such.99/`（その先は 404） |
| `/pro/?q=白鳥`（符号化した URL） | 200 | 200 |
| `/pro/sho.shiratori.23?q=x` | 404 | 301 → `/pro/sho.shiratori.23/?q=x` |

- `:slug` は1つの区切りの何にでも当たるので、pro/ の直下のファイル（検索の索引 `search.json`・予定 `plans.json`・`index.html`）にも当たった。止まる条件に当たるので、規則は戻した（d99741399 で戻した。`_redirects` の差分は 8cb84b846 から0）。戻した後のプレビューで `/pro/search.json`・`/pro/plans.json`・`/pro/index.html` は 200、`/pro/sho.shiratori.23` は 404 に戻った
- title/ も同じ理由でワイルドカードを置かず、大会ごとに1行ずつ書いている（`docs/notes/title-pages.md`、#455）。pro/ で同じ形にするなら、在籍者 1,098人の1行ずつ（静的な規則。`_redirects` は今 165行）を生成で書く形になる（下の「判断が必要なこと」）
- テスト・転送の一覧は、規則を入れていないので足していない

### 2. 公開の日の手順（2933f41e0）

- `docs/notes/pro-pages.md` に「公開の日の手順」の節（1〜7）: O11（冒頭で `fetch-gsc.yml`、旧 `jpml_pros.html` への着地の件数も表に）・その時点の cloudflare の取り込み直しと作り直し・P1 の前にマージしても旧ページが出るだけ・P1 と E12・E8・E11・L16 を入れていないこと
- `docs/notes/pros-redirect-worker.md`: P1 の手順の 6 に E12（API Tokens の一覧で `mj build token` が1本のままかを見る。申告値として記録）、「Workers の Spend limits との関係」の節（E11。上限に達すると `/jpml_pros.html` が error 1103、サイトの静的アセットは見られるまま。PRP-37 では入れていなかった）
- #641 の本文の「公開の日・その後にやること」に、手順の正が文書であることと O11・取り込み直し・P1 の前のマージ・E12・E11 の行を足し、L16 の行に確かめた結果を書き添えた

### 3. issue 10件

本文・コメント・ラベル・#296 の子かどうかを読んだ（状態・題・ラベル・本文は変えていない）。手がかりは CHAT-1201-MCK-43 のログの「(5) の結果」の表と、#641 の本文の「閉じる issue」の行（11-02 ごろの見込み）。表は `## 報告`

### 4. 差分レビュー（新しい文脈のサブエージェント、1回）と決定

- must-fix なし。should-fix: (1) `pro-pages.md` の「次の指示で入れるもの」に L16・E8・E12・O11 が残っていた → 消した (2) Spend limits の記述が `cloudflare.md`「Workers の Spend limits」（Worker を足すと止まる側に入る、と既にある）と重なる → `pros-redirect-worker.md` の節は1行の参照に、`pro-pages.md` の手順の6は `cloudflare.md` を直接指す形に (3) L16 の応答の表がログに無い（レビューの時点）→ 経過の1に書いた (4) 恒久の手順書から作業ログ（PRP-37 の「4.」）を指していた → 比べ方を本文に1文で書いた（59e09cd49）
- nit: L16 の参照を Chat-Ref から docs/decisions に替えた。手順の4・5の言い換えは参照付きなので残した
- 確かめられたこと: `_redirects` の差し引きは0／`fetch-gsc.yml` は workflow_dispatch を持つ／参照先の節はすべてある／テスト全件 OK
- docs/decisions/pros.md に PRP-38 の節（E12・E11・issue 10件の扱いの決め方）。O11・E8・L16 は 2026-11-30 の節に既にある

## 報告

- 状態: 判断待ち / 続き: CHAT-1201-PRP-39
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-38.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: プレビューあり（URL は最終報告）。この版の印は PRP-37 と同じ（`_redirects` は変えていない）
- マージ: 未（公開のマージは告知動画の後に、別の指示で）
- issue: #641（本文を更新・コメント）。10件は読むだけ
- 判断が必要なこと:
  - L16: 1行の規則は `/pro/search.json`・`/pro/plans.json`・`/pro/index.html` も 301 にして壊すので入れていない（経過の表）。選べる形: (a) 404 のまま（今の title/ の大会ページ以外と同じ）／(b) 在籍者ごとの1行（1,098行の静的な規則。`generate_pro_pages.py` が `_redirects` の目印の間を書き換える。live/ の生成の目印と同じ形。今 165行が 1,263行になる。静的な規則の上限は公式の文書で確かめていない〈記憶では 2,000〉ので、選ぶなら先に確かめる）／(c) 転送の Worker `mj-pros-redirect` のルートを `/pro/*` に広げる（pro/ のすべての要求が Worker を通り、Spend limits の対象になる）。**Code の見立て（決定ではない）**: (a)。`/pro/<slug>` への外からのリンクは今は無く、サイト内のリンクはすべて「/」付き
  - issue 10件の扱い（下の表。**Code の見立てであって決定ではない**）

| issue | 今の状態 | pro/ の公開で何が変わるか | 扱いの候補 | Code の見立て |
|---|---|---|---|---|
| #159 ?name= 付きURLから選手個別ページへの301マッピングを設計する | Open・状況: 待ち（12-01 に MCK-44 が保留から変えた）・#296 の子ではない | 設計（Worker `mj-pros-redirect`）は公開のブランチにある。効くのは公開のマージと P1 の後 | 閉じる（P1 の後の確かめで 301 を本番で見てから）／そのまま | P1 の後の確かめが済んだら閉じる。それまでそのまま（ラベルは MCK の側が持つ） |
| #13 構造化データ(JSON-LD)を追加する | Open・保留・#296 の子・対象: jpml_pros | pro/ の個別ページに `Person`・`BreadcrumbList` がある。トップに `ItemList` は足さない（10-29 の決定） | 閉じる（「対応済み」とコメント）／題を直す | 公開のマージの日に閉じる（#641 の本文の予定どおり） |
| #24 五十音の行タブで絞り込めるようにする | Open・保留・#296 の子・対象: jpml_pros | pro/ のトップの絞り込みのシートに「よみ」のタブ（あ〜わ）がある | 閉じる／新サイト送りをやめる | 公開のマージの日に閉じる（pro/ で実現済み） |
| #82 SNSシェア・URLコピーボタンを設置する | Open・保留・#296 の子 | 共有ボタンは pro/ に置かない（10-31 の決定）。現行サイトの分は #409（closed） | 閉じる／そのまま（新サイト送り） | 閉じる（置かないと決めたため。理由のコメントに 10-31 の決定と #409 を書く） |
| #238 表の行全体を選手個別ページへのリンクにする | Open・保留・#296 の子 | pro/ のトップの表の行は個別ページへ（`data-slug`）。ランキング・成績の表の行の行き先は個人成績のページのまま | 閉じる／題を直す（案「ランキング・成績の表の行から連盟プロの個別ページへ行けるようにするか決める」）／そのまま | 題を直して残す（pro/ の表は済み、ほかの表は別の論点。公開の後に） |
| #405 名簿の属性（段位・性別）を pro/ の一覧・個別ページに載せる | Open・保留・#296 の子・対象: jpml_pros | 公開で変わらない（段位・性別はまだ出していない） | 新サイト送りをやめる（pro/ は公開済みのサイトになる）／閉じる（出さないと決めたなら） | 新サイト送りをやめ、保留のまま残す（ラベルの対象を pro/ に。出すかは平野さんの判断） |
| #23 スクロール中に検索ボックスを開くと背後にデータ行が見える | Open・保留・対象: jpml_pros・#296 の子ではない | `jpml_pros.html` は公開の後に 301（P1 の後）で見られなくなる。片付けは #645 | 閉じる／#245 に統合（#641 の本文の予定） | P1 の後に閉じる（jpml_pros の不具合で、ページが無くなる。#245 も同じ理由で閉じる候補） |
| #22 X・note・YouTube列をかな順でソートできるようにする | Open・保留・対象: jpml_pros | pro/ のトップの表に X・note・YouTube の列は無い（アイコンは個別ページ） | 閉じる | P1 の後に閉じる（対象のページと列が無くなる） |
| #139 check_image_links.py の対象を jpml_pros.html 以外の生成済みページへ広げるか決める | Open・保留なし・分野: 自動化 | 対象は公開のブランチで pro/index.html に替わる（E19、PRP-37 で 845件を確かめた）。ほかのページへ広げるかの論点は残る | 題を直す（案「check_image_links.py の対象を pro/ 以外の生成済みページへ広げるか決める」） | 公開のマージの日に題を直して残す |
| #416 jpml_pros の列見出しの略語（鳳凰43後・最強出場など）に凡例を足す | Open・保留なし・対象: jpml_pros | pro/ のトップの表の見出しは「名前・所属・入会期・鳳凰・桜花」で、略語は「鳳凰」「桜花」だけ | 閉じる／題を直す（案「pro/ のトップの表の見出し（鳳凰・桜花）に意味の手がかりを足すか決める」） | P1 の後に閉じる（略語の多い表が無くなる。pro/ の見出しは別に気になれば起票） |

- 未確認の項目:
  - L16 の (b)・(c) は試していない（判断の後）
  - Safari・実機での見え方（PRP-37 と同じ）
- エラー: なし。L16 の試しで `_redirects` に1行足し、プレビューで確かめて戻した（作業ブランチだけ。cloudflare には入っていない）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 040ca336）: https://github.com/retroeater/mj-logs/tree/main/guide/040ca336

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

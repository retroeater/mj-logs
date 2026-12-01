# CHAT-1130-LVP-70

- 着手日時: 2026-12-01
- 対象issue: #690
- ブランチ: work/1130-lvp-690
- 着手時HEAD: 74107e1a2

## 指示

【Claude作成】Claude Code 向け指示：title/ と live/ の期ページを両方向にリンクする（#690、案③）。プレビューで止まり、反映は 12/1 の URL 検査の後 Chat-Ref: CHAT-1130-LVP-70 マージ: 判断待ちで止まる 貼る時機: いつでも（CHAT-1130-LVP-69 と並行でよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-lvp-690 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1130-lvp-690 を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-lvp-690 origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#690 の案③（title/ の期ページと live/ の期ページを、生成で両方向にリンクする）を作り、プレビューで止まる。やることと経緯は #690 の本文を正とする。
決定（平野さん）

* 2026-11-23: 案③（両方向のリンクを生成で足す。どちらかにしか無い期はリンクを出さない）
* 2026-11-30: #690 に着手する。本番への反映（マージ）は 2026-12-01 の月次の URL 検査の後にする。この指示ではマージしない。マージは、URL 検査の結果を見てから別の指示で出す

前提（チャット側。平野さんの決定ではない）

* 12/1 の URL 検査を待つのは、もともと #690 の着手の時機が「12/1 の月次の URL 検査で、子サイトマップの個別送信の効き目を比べた後」だったため（#690 の経緯、#458）。この指示では、リンクを足すことが 12/1 の検査の比べ方に響くかの見立てを書くだけにする（検査そのものには触らない）
* 期の対応（title/ の期と live/ の期の表記・記号、例 `title/judan/43.html` と `live/judan/43.html`）は生成の中で決める。対応の規則・合わない期（どちらかにしか無い・記号が違う）の数を表にする
* リンクの置き場所と文言は、それぞれのページの今の部品（パンくず・関連のリンク・ボタンなど）と、docs/notes/design.md・ほかのページの同じ役のリンクに合わせて Code が案を選ぶ。選んだ形と理由をログに書く
* 2026-11-04 に live/ の期の「決勝結果（タイトル戦）」のリンクを外した経緯（#362 の公開の作業）があるので、そのときの決定（docs/decisions/live.md）と食い違わない形にする
* SEO 系列の案B（title/ の期ページから同じ期の live/ の対局へのリンク）は同じ主題（#690 の経緯）。今の SEO の決定（docs/decisions/seo-bing.md・aio.md、内部リンク）と食い違わないかを確かめる
* 未マージの work/1101-prp-pub（pro/ の公開）は `scripts/generate_live_pages.py` の対局ページの選手のカードの行き先を変えている。期ページの生成と重なるかを確かめる

手順

1. title/ と live/ の期ページの対応を、生成物（`data/live_pages.json`・title/ の生成のデータ）で数えて表にする（両方にある期の数、片方にしか無い期の数とタイトル戦ごとの内訳、記号の違い）。リンクの置き場所と文言の案を、両方のページの今の部品から選ぶ
2. 生成（title/ と live/ の両方）にリンクを足し、テスト（両方にある期だけにリンクが出る、片方にしか無い期には出ない、リンク先が実在する）を足してテストを通す。docs/notes/ の両ページの資料と docs/decisions/live.md・title.md（LVP-70 の決定）を直す
3. 全ページの dry run で変わるページの数を数え（期ページだけであること）、作業ブランチで title/ と live/ を生成する。プレビューで、2〜3のタイトル戦の期ページで両方向のリンクが出て、行き来できることを headless Chrome（375px と 1280px）で確かめ、表にする。平野さんに見てもらう URL をログの「確認用URL」に書く。12/1 の URL 検査への響き方の見立てを書く。#690 に進み具合をコメントする

止まる条件

* 他セッションの着手中コメントが #690 にあり、まだ終わっていない
* 期の対応が単純な規則で決まらず、手で対応表を持つ必要がある期が全体の1割を超える（表を書いて止まる）
* 2026-11-04 の live/ の決定、または SEO の決定と食い違い、どちらが正か判断が要る
* 未マージの work/ ブランチが title/・live/ の期ページの生成の同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。work/1101-prp-pub の対局ページの選手のカードの行き先は、期ページの生成と重ならない限り止まる理由にしない）
* dry run で、期ページのほかに変わるページがあり、理由が説明できない
* テスト・check-assets.yml が今回の変更で落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい。自分の変更で落ちると分かっているテストは直してよい）
* 生成物が `git diff --stat` で +10% を超えて大きくなる

完了条件

* プレビューの確かめが済んだら、判断待ちで止まる（マージしない）。マージは 12/1 の URL 検査の結果と、平野さんがプレビューを見た後に、別の指示で出す
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-LVP-70.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットなし。work/1130-lvp-690 はリモートに無く、origin/cloudflare から作った。#690 に他セッションの着手中なし（コメントは 2026-11-28 の「告知の後に回す」だけ）。着手中コメントを書いた。冒頭の雛形の行の欠けなし
- 未マージの work/:
  - work/1101-prp-pub が generate_title_pages.py の期ページ（`period_body` の引数と決勝メンバーの行き先）と docs/notes/title-pages.md の期ページの行を変えている。今回の変更はそれらの行から離して足した（`period_body` は帰り道の行の次に1行。title-pages.md は別の行に1項目）。`git merge-tree` で、prp-pub との衝突は今回の変更の前後で同じ（generate_live_pages.py の2か所〈build_individual の近く〉と test_live_pages.py。もとからある）で、増えていない
  - work/1130-lvp-27（LVP-69、判断待ち）が docs/decisions/live.md の末尾に節を足している。末尾の追記どうしで、取り込みでは両方を残す形で解ける
- 着手の後に cloudflare が進んだ（ほかの作業のマージ）ので取り込んだ

### 手順1: 期の対応と置き場所

- 対応の規則: タイトル戦の記号（`live/<記号>/`・`title/<記号>/`）と期のファイル名（`43.html`・`2026.html`・`3.html` など）が両方で同じ。手で持つ対応表は要らない（止まる条件「1割を超える」に当たらない）

| 項目 | 数 |
|---|---|
| タイトル戦（両方にある） | 21（片方だけのタイトル戦は無い） |
| 両方にある期 | 174 |
| live/ にしか無い期 | 2（麻雀日本シリーズ 2026・達人戦 第4期。どちらも進行中で、title/ の決勝結果がまだ無い） |
| title/ にしか無い期 | 192（放送対局の動画の無い古い期など。鳳凰戦 38・王位戦 40・十段戦 30・新人王戦 30・麻雀マスターズ 23・女流桜花 11・プロクイーン 10・麻雀グランプリMAX 3・WRCリーグ 2・若獅子戦 2・麻雀日本シリーズ 2〈2020・2021〉・小島武夫杯帝王戦 1） |
| 記号の違い | 0 |

- 置き場所と文言（Code が選んだ）: 両方のページは白地の新しい形で、面の行の部品（`.mj-saikyo-n-row`、右に ›）がある。節を1つ足して、行を1つ置く
  - title/ の期ページ: 帰り道の後に節「放送対局」（`h2#title_live`）、行は「第43期十段戦の放送対局」で live/ の期ページへ（title/ の既存のリンクと同じくルート相対 `/live/…`）
  - live/ の期ページ: ステージの節の後に節「決勝結果」、行は「第43期十段戦の決勝結果」で title/ の期ページへ（live/ の既存のリンクと同じく相対 `../../title/…`）。「決勝結果」は、帰り道の各話から title/ の期ページへのボタンと同じ語
  - 理由: パンくずとシートは同じセクションの中の移動に使っていて、別のセクションへの行き先を入れると役が混ざる。2026-11-04 に外した「決勝結果（タイトル戦）」と同じ向きのつなぎで、外したときの決定は「つなぎ方は公開の後の別の issue（＝#690）で扱う」なので食い違わない
- 相手の期があるかは、相手の生成物がリポジトリにあるかで決める（`live_html()`・`title_period_section()`）。live/ と title/ は別々に作り直すので、新しい期は両方を作り直した後に出る
- SEO の決定（docs/decisions/seo-bing.md・aio.md）に、title/ と live/ の間のリンクを妨げるものは無い

### 手順2: 作った（feat コミット）

- generate_title_pages.py: `live_period_path()`・`live_html()` と定数 `LIVE_SECTION_ID`・`LIVE_HEADING`、`period_body` に1行
- generate_live_pages.py: `title_period_path()`・`title_period_section()` と定数 `TITLE_RESULT_HEADING`、`build_period` に1行
- テスト scripts/tests/test_period_links.py（5本）: 相手の期があるときだけ節と行が出る（両方向）、無いときは出ない（両方向）、行き先の形。テスト OK
- docs: live-page-design.md（「相互リンクは今は無い」の行を置き換えた）、title-pages.md（期ページの節「放送対局」の項目を足した）、decisions/live.md・title.md（LVP-70 の決定）

### 手順3: dry run・生成・プレビュー

- dry run（compare_ref=origin/cloudflare。同じデータを旧コードでも作って比べる）: live_pages（run 46548137449）174件、title_pages（run 46548326343）174件。どちらも両方にある期の期ページと過不足なく一致（live/ は各4行、title/ は各1行）。ほかに変わるファイルなし
- 生成（run 46548501476・46548737891。d62ec4e12・d1f5492fa。確かめ用で、マージのときに戻す）: 400ファイル、+1,371 −460 行。期ページのほかに個別ページ・トップ・data・サイトマップも変わっているが、これは cloudflare の最後の作り直しの後のシートとサムネイルの記録の変化（作業ブランチの生成は最新のデータで作る）。コードの違いだけで変わるのは上の dry run の 174＋174
- プレビュー（Workers Builds 成功）で headless Chrome（375px・1280px、UA に mj-internal）:

| 確かめたこと | 375px | 1280px |
|---|---|---|
| 十段戦 第43期: title/ の「第43期十段戦の放送対局」→ live/ → 「第43期十段戦の決勝結果」→ title/ | /live/judan/43.html → /title/judan/43.html | 同じ |
| 鳳匠戦 第1期 | /live/housho/1.html → /title/housho/1.html | 同じ |
| WRC リーグ 第14期 | /live/jwrc/14.html → /title/jwrc/14.html | 同じ |
| title/ にしか無い期（十段戦 第1期） | 節「放送対局」なし | 同じ |
| live/ にしか無い期（達人戦 第4期） | 節「決勝結果」なし | 同じ |
| 横のはみ出し | なし | なし |

  スクショ（scratchpad の pw70/）: title-<記号>-<期>-<幅>.png・live-<記号>-<期>-<幅>.png、並べたもの pair.png

### 12/1 の URL 検査への響き方（見立て）

- 月次の URL 検査（#458）は、子サイトマップ（sitemap-title.xml・sitemap-live.xml など）を個別に送信した効き目を、URL ごとのインデックスの状態で比べる。リンクを足すと、title/ と live/ の期ページの間に内部リンクが 348本（174×2）増え、クロールで見つかりやすくなる
- 12/1 の検査より前に入れると、インデックスの変化が「サイトマップの個別送信」と「内部リンクの追加」のどちらによるかを分けられなくなる。検査の後に入れれば、12/1 の結果は今の条件のまま比べられ、内部リンクの効き目は次の月（1/1）の検査で見ることになる
- このためマージは 12/1 の検査の結果を取った後がよい（決定のとおり）。サイトマップの中身（URL の一覧）は変わらない（dry run で sitemap-*.xml の差分なし）。lastmod は、変わった期ページの分だけ作り直した日に進む

### 差分のレビュー（新しい文脈のサブエージェント、1回）と直し

- 必ず直す指摘3件、すべて直した:
  1. title-pages.md で、新しい項目が既存の子項目（【3】の掲載=N）の前に入り、入れ子が崩れていた → 子項目の後ろへ移した
  2. title-pages.md の「「放送対局」のリンクは廃止」が残っていた → 「このとき廃止していた（2026-11-30 に #690 で戻した）」に直した
  3. 相手の生成物の有無で決める作りに `簡略化:` のコメントが無かった → 両方の関数に、遅れ方（regenerate.py の all は live/ を先に作るので、title→live の向きは同じ回で揃う。live→title の向きは次の live/ の生成まで遅れ、title/ から消えた期へのリンクが1回分残る）と次の一手（相手の期の一覧をシートから求める）を書いた
- 任意の指摘で直したもの: docstring と docs の「両方を作り直した後に出る」を上の正しい遅れ方に替えた、regenerate.py の生成物の読み合いのコメントに title/ と live/ の相互の読み込みを足した、`title_period_section()` に期の題を渡して文字列の重複をなくした、title-pages.md の「両方にある期は174」を外した（数はこのログに残す）
- 直さなかったもの: 年の形の期で両側の行の文言の並びが違う（それぞれのページの h1 の書き方に合わせた結果）、見出しの id `title_live` と既存の `title_lives` が似ている、`period_body`・`build_period` に節が入ることの結合のテスト（生成物で174ページずつ確かめた）
- 直した後もテスト OK。生成物は変わらない（文字列は同じ）

## 報告

- 状態: 判断待ち / 続き: CHAT-1201-LVP-72
- ブランチ: work/1130-lvp-690
- ログ: https://github.com/retroeater/mj/blob/work/1130-lvp-690/docs/logs/CHAT-1130-LVP-70.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-lvp-690
- 確認用URL: プレビューあり（URL は最終報告）。見てもらうページ: title/judan/43.html（下の節「放送対局」）→ live/judan/43.html（下の節「決勝結果」）、title/housho/1.html、title/jwrc/14.html。リンクが出ない例: title/judan/1.html・live/tatsujin/4.html。この版の印: title/judan/43.html の最後の節が「放送対局」
- マージ: 未（指示どおりプレビューで止まる。12/1 の URL 検査の結果と、平野さんがプレビューを見た後の別の指示で）。作業ブランチには確かめ用の生成物（d62ec4e12・d1f5492fa）が入っている。マージのときは戻して cloudflare で live/・title/ を作り直す（生成物には cloudflare の最後の作り直しの後のデータの変化も入っているため）
- issue: #690（着手中・進み具合のコメント）
- 判断が必要なこと:
  - プレビューを見て、置き場所（両ページの末尾の節）と文言（「…の放送対局」「…の決勝結果」）でよいか
  - マージの時機: 12/1 の月次の URL 検査の結果を取った後（`## 経過`「12/1 の URL 検査への響き方」）
- 未確認の項目: 本番（マージしていない）
- エラー: なし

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

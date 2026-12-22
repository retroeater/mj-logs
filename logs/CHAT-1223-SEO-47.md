# CHAT-1223-SEO-47

- 着手日時: 2026-12-23
- 対象issue: #283
- ブランチ: work/1223-seo-title
- 着手時HEAD: 4c887ce55e

## 指示

【Claude作成】Claude Code 向け指示：鳳凰戦・女流桜花のトップの title に「成績・ランキング・順位変動」を足す

Chat-Ref: CHAT-1223-SEO-47

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-seo-title を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-seo-title の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-seo-title を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
検索結果で何が見られるページか分かるように、`houou/`・`ouka/` のトップの `<title>` だけを変える。主なねらいは、検索結果で押される割合を上げること。

### 決定（2026-12-23、平野さん）
- 鳳凰戦のトップの title を「鳳凰戦 成績・ランキング・順位変動 | 日本プロ麻雀連盟 | ryoei.pro」にする
- 女流桜花のトップの title を「女流桜花 成績・ランキング・順位変動 | 日本プロ麻雀連盟 | ryoei.pro」にする
- 後ろの「| 日本プロ麻雀連盟 | ryoei.pro」と、ページの見出し（h1）は変えない
- 採らなかった案: 女流桜花だけ直す／今のまま

### 前提（チャット側。平野さんの決定ではない）
- 根拠の数字（チャット側が 2026-12-23 に確かめた。決定の記録に「根拠」として分けて書く）:
  - Bing の Keyword Research（2026-09-22〜12-19、Bing 全体の表示回数）: 「鳳凰戦」505、「女流桜花」443、「鳳凰位戦」262。「鳳凰戦 結果」「鳳凰戦 順位」「鳳凰戦 成績表」「女流桜花 成績表」はデータ不足。「女流桜花 結果」は回数制限で確かめきれていない
  - Google（`docs/gsc/2026-12-05/20261105-20261202/query-page.csv`、ryoei.pro の実績。クエリの全ページの合計）: 「女流桜花」表示 418・クリック 4・平均 9.6位（うち `ouka/` が表示 383）、「鳳凰戦」表示 95・クリック 0・平均 9.4位（うち `houou/` が表示 62）
- チャット側の判断: og:title は今のまま（「鳳凰戦 | 日本プロ麻雀連盟 | ryoei.pro」「女流桜花 | 日本プロ麻雀連盟 | ryoei.pro」）にする。X のカードの帯に出るので短くする docs/new-page-checklist.md の項目と、title だけを変えた前例（docs/decisions/seo-bing.md の 2026-12-02〈CHAT-1202-SHO-01〉）に合わせた。`PageMeta.og_title`（scripts/lib/page.py）で分けられる
- 変える場所（mj の実物を 2026-12-23 に読んだ）: scripts/generate_houou_pages.py の `render_top()` の `page_title = title()`。同じ関数を JWRC・WRCR・JPML のトップも通るので、鳳凰戦と女流桜花だけが変わる形にする（作り方は実物に合わせて選んでよい）。`title()` は下位のページも使うので、`CONTEST.name` を変えない
- チャット側の読み: `<title>` はページの画面の中には出ないので、「止めるもの」の「公開済みのページの見た目の変化」には当たらない。下の止まる条件（本文の差分が0）で確かめる
- #283（title・og:title の段の規則）は未決のまま。この変更は2ページの文言だけで、段の規則は決めない。#283 の本文・状態・ラベルは変えない

## 手順
1. `render_top()` を直し、鳳凰戦と女流桜花の title が新しい文言、og:title と h1 が今のまま、WRCリーグ・WRC-Rリーグ・JPMLリーグのトップの title が今のままであることを確かめるテストを scripts/tests/test_houou_pages.py に足す（直す前のコードで落ちることも確かめる）
2. houou_pages・ouka_pages・jwrc_pages・wrcr_pages・jpml_pages を再生成して差分を確かめる。シートの変更による差分が混ざったら、この変更による差分と分けてログに書く（許す範囲は「止まる条件」）
3. 決定を docs/decisions/seo-bing.md に足し（2026-12-23〈CHAT-1223-SEO-46〉の「女流桜花・鳳凰戦トップの題は、検索数を見てから始める」が済んだと分かるように書く）、#283 に、2ページの title を変えたことをコメントする

## 止まる条件
- `houou/index.html`・`ouka/index.html` の差分に、`<title>` の行と、アセットの版など再生成のたびに変わる既知の行のほかの変化がある（説明文の人数・期など、シートの変更で説明できる行は止まらずに、ログに全部書く。`<body>` の中の差分は0）
- ほかの生成ページ（houou/・ouka/ の下位のページ、jwrc/・wrcr/・jpml/）に、シートの変更で説明できない差分がある
- og:title・h1・canonical・パンくずのどれかが変わる
- 未マージの work/ ブランチが scripts/generate_houou_pages.py の `render_top()`・`title()`・`meta()` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり。マージしたら、本番の2ページの `<title>` を確かめてログに書く（確かめられなければ「未確認の項目」に書く）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SEO-47.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは全ブランチに無し。`SEO` はこのセッションの最初の指示ではないため識別子の重複確認は対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し。#283 は open（コメントの対象。題「title・og:title の段の規則と h1 との対応を決めてそろえる」）。他セッションの着手中コメントは無し（最後は 2026-12-09 の SRV の棚卸しと書き直し）。続きの指示ではない。「決定」欄に平野さんの判断と読めない行は無し
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- 作業ブランチ: `work/1223-seo-title` はローカル・リモートとも無く、`git checkout -b work/1223-seo-title origin/cloudflare` で作成（着手時 HEAD 4c887ce55e）
- 0章ゲート: CLAUDE.md 23,092バイト・docs/handover.md 23,030バイト。未マージの work/ ブランチで scripts/generate_houou_pages.py・scripts/tests/test_houou_pages.py・houou/index.html・ouka/index.html・docs/decisions/seo-bing.md を変えているものは無し
- 「マージ: 条件つき承認」の範囲: 変えるのは2ページの `<title>`（画面には出ない）と、生成スクリプト・テスト・docs。「止めるもの」には当たらないと読んだ（チャット側の読みと同じ。本文の差分0で確かめる）
- 1. 実装: `Contest` に `top_title`（既定は空）を足し、HOUOU・OUKA に定数 `TOP_TITLE = "成績・ランキング・順位変動"` を渡した。`render_top()` は `top_title` があれば「<大会名> <top_title> | 日本プロ麻雀連盟 | ryoei.pro」を title にし、og:title は `dataclasses.replace(meta(...), og_title=title())` で今の形のまま分けた（`PageMeta.og_title`）。`title()`・`meta()`・`CONTEST.name` は変えていない
- テスト: scripts/tests/test_houou_pages.py に `TopTitleTest` を足した（5大会のトップの title・og:title・h1 を決定の文言と比べる）。直す前のコードで `python3 -m unittest test_houou_pages.TopTitleTest` → 鳳凰戦で「'鳳凰戦 | 日本プロ麻雀連盟 | ryoei.pro' != '鳳凰戦 成績・ランキング・順位変動 | …'」で FAILED（failures=1）。直した後は test_houou_pages の98件 OK
- 2. 再生成: regenerate-page.yml を ref work/1223-seo-title・target_page「houou_pages ouka_pages jwrc_pages wrcr_pages jpml_pages」で手動実行（実行 51141479562、success）。コミット fb08d6b622「chore: regenerate houou/ ouka/ jwrc/ wrcr/ jpml/ via GitHub Actions」の差分は houou/index.html・ouka/index.html の `<title>` 1行ずつと、sitemap-pages.xml の2ページの lastmod（2026-12-19 → 2026-12-23、`update_sitemap_lastmod.py` の自動）の3ファイル・4行だけ。`<body>` の中・og:title・h1・canonical・description・パンくずの差分は0。jwrc/・wrcr/・jpml/ と houou/・ouka/ の下位のページは差分無し（シートの変更による差分も無し）
- 全テスト: `python3 -m unittest discover -s scripts/tests` は最初 3,982件中 1件失敗（`test_league_pages_compare.test_every_contest_field_is_in_doc`: `['top_title'] != []`。Contest の項目を docs/notes/league-pages-compare.md に載せる検査）。表に `top_title` の行を足して OK（skipped 1）。`node --test scripts/tests/js/*.test.js` は pass 427・fail 0
- 自己レビュー（新しい文脈の general-purpose のサブエージェント、1回）:

| 指摘 | 扱い |
|---|---|
| 要修正: Contest に `top_title` を足したのに docs/notes/league-pages-compare.md の表に行が無く、test_league_pages_compare が落ちる | 直した（a862b12f5d の1つ前のコミット「docs: list Contest.top_title in the league pages comparison」） |
| 任意: docs/notes/houou-top.md の「トップは『鳳凰戦 \| 日本プロ麻雀連盟 \| ryoei.pro』」が新しい title と食い違う。ouka-top.md にトップの title の記述が無い | 直した（成果物と別のコミット a862b12f5d「docs: note the new houou and ouka top titles」。CLAUDE.md のガイド文と既存コードの食い違いの規則） |
| 提案: render_top の `" \| ".join(…, ORG, SITE)` が title() の並びを書き直している | 意図どおり（title() は「<ページ> \| 大会名 \| …」の形で、大会名の後ろに語を足す形は作れない。出力はテストで決定の文言と比べている） |
| 提案: TopTitleTest に canonical と BreadcrumbList の確かめを足す | 見送り（canonical・パンくずは今回のコードの変更が触らず、生成物の差分で0を確かめた） |

  - 直しは docs だけで、新しいコードは足していないため、2回目のレビューはしていない
- 決定: docs/decisions/seo-bing.md に「2026-12-23（CHAT-1223-SEO-47）」の節を足した。指示文は「SEO-46 の『検索数を見てから始める』が済んだと分かるように書く」だが、docs/decisions/README.md は「実装が済んだかどうかの追記はしない」とするため、古い行には注記せず、新しい節の側に「SEO-46 の…を受け、検索数を見て決めた」と書いた（記述同士の食い違いはルールの側を優先）
- 3. #283 にコメント（https://github.com/retroeater/mj/issues/283#issuecomment-7963784544 ）。本文・状態・ラベルは変えていない
- check-assets.yml を ref work/1223-seo-title で手動実行（実行 51143180218、head 6287c23083）: success
- 取り込み: push 直前の再 fetch で cloudflare が2回進んでいた（4c887ce55e → 3781ae0d67 → 3dfa696a5f。SIM・UIX・WKP の作業）。どちらも `git merge origin/cloudflare` で衝突無し。取り込み後の全テストは OK（skipped 1）。check-assets の success（6287c23083）の後に変わったのは取り込みとログだけ
- マージ: `git push origin work/1223-seo-title:cloudflare` の出力は `3dfa696a5f..d4f3d3fedf  work/1223-seo-title -> cloudflare`
- 本番の確かめ（2026-12-22T19:05Z、UA に `mj-internal`）: `https://ryoei.pro/houou/` の `<title>鳳凰戦 成績・ランキング・順位変動 | 日本プロ麻雀連盟 | ryoei.pro</title>`、og:title「鳳凰戦 | 日本プロ麻雀連盟 | ryoei.pro」。`https://ryoei.pro/ouka/` の `<title>女流桜花 成績・ランキング・順位変動 | 日本プロ麻雀連盟 | ryoei.pro</title>`、og:title「女流桜花 | 日本プロ麻雀連盟 | ryoei.pro」。本番の HTML で確かめた（ブラウザの見え方・検索結果の表示は見ていない）

## 報告

- 状態: 完了
- ブランチ: work/1223-seo-title
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-SEO-47.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-seo-title
- 確認用URL: プレビューは使っていない（本番の HTML で `houou/`・`ouka/` の `<title>` を確かめた。見た目の変化は無い）
- マージ: 済（d4f3d3fedf）
- issue: #283（コメント）
- 判断が必要なこと: なし
- 未確認の項目:
  - 検索結果で押される割合の変化（Search Console・Bing の次の月次の取得で見る。この指示では測っていない）
  - 決定の記録は、指示文の「SEO-46 の行が済んだと分かるように」でなく、docs/decisions/README.md の「実装が済んだかの追記はしない」に従い、新しい節の側から指した（仮置き。古い行にも注記するなら次の指示で）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3dfa696a）: https://github.com/retroeater/mj-logs/tree/main/guide/3dfa696a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

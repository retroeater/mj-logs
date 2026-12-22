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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a72c328b）: https://github.com/retroeater/mj-logs/tree/main/guide/a72c328b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

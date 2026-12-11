# CHAT-1211-TSF-01

- 着手日時: 2026-12-11
- 対象issue: #734
- ブランチ: work/1211-tsf
- 着手時HEAD: 174a98368e

## 指示

【Claude作成】Claude Code 向け指示：タイトル戦 title/ の入口で、検索結果と「最近見た選手」に絞り込みを掛ける（プレビューで止まる）
Chat-Ref: CHAT-1211-TSF-01
マージ: 判断待ちで止まる
作業ブランチ: クラウドセッションで実行する。work/1211-tsf を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-tsf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-tsf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
title/ の入口では、絞り込みを掛けたまま検索すると、絞り込みを見ない結果が出る。一方で絞り込みの印は残るので、表示が食い違う。CHAT-1211-SRV-32 の `## 報告` (b) の 16・17 に当たる。検索結果と「最近見た選手」の両方に絞り込みを掛けて、印と表示を一致させる。系列 TSF は title/ の検索の直しを受け持つ（TTL・TRP の続き）。

### 決定（2026-12-11、平野さん）
- 検索結果にも絞り込みを掛ける（案A）。docs/decisions/title.md の「2026-12-07（CHAT-1207-FLT-05）」「2026-12-07（CHAT-1207-FLT-08）」の節にある「検索中は絞り込みを検索結果に掛けない」（FLT-02 で選んだ形）を置き換える
- 絞り込み中の「最近見た選手」は、絞り込みに当たる選手だけを出す（案A）
- マージはプレビューを見てから決める

### 前提（チャット側。平野さんの決定ではない）
- SRV のチャットからの伝言による：平野さんは 2026-12-11 に「title/ の検索の不具合は TRP に伝え、16 を先に直してもらう」と決めた。(b) の 9（読みで探せない）と 20（打つたびの作り直しが重い）は、この指示では直さない。27（最近見た選手を blur の直後に作り直す）は #752（系列 SUG）が受け持つので触らない
- チャット側の判断：検索の結果が絞り込みのせいで 0件になったときは、「該当する選手はいません」に続けて、絞り込みを外したときの人数を示し、絞り込みを外せる案内を出す（文面・形は pro/ などにあればそれにそろえ、無ければ仮置きする。仮置きは報告に書く）
- 原因の箇所は title.js の `applyFilter`（SRV-32 の (b)16。行番号は（要確認））。最近見た選手の作りは title.js の 670 行あたり（SRV-32 の (b)27。（要確認））
- 「絞り込みに当たる」の意味は、入口の写真カードに掛けている今の絞り込み（★お気に入り・年・タイトル戦）と同じ判定とする（チャット側の案。実物の判定の作りに合わせてよく、合わせた形は報告に書く）
- 右端の「決勝N回」は、今のまま「検索に当たった期の数」（docs/decisions/title.md の TRP-08 の節）。絞り込みが掛かれば、N はその絞り込みの中の数になる見込み（（要確認）。これで決定と食い違うと判断したら止まる）

## 手順
1. 今の動きを確かめる。title.js の `applyFilter` と最近見た選手の作りを読み、上の前提（検索中は絞り込みを見ない・最近見た選手は絞り込みを見ない）がそのとおりかを確かめる。食い違えば止まる。`git branch -r --no-merged origin/cloudflare` で、title.js・title/ の生成（`scripts/generate_title_pages.py`）・title/ のテストの同じ関数を変えている未マージの work/ ブランチがないかを見る。#734 と、title/ の検索・絞り込みの open issue（クローズ済みも含めて）を検索し、状態をログに書く。
2. 直す。検索結果と最近見た選手に絞り込みを掛け、0件のときの案内を足す。テスト（title/ にテストが無ければ、SRV-32 の (c) P3 にならって「絞り込み中の結果の人数＝絞り込みに当たる選手の数」を確かめるテスト）を足し、確かめる対象を外すと落ちることも確かめる。docs/decisions/title.md の 12-07 の該当の行に「→ 置き換え: 2026-12-11（CHAT-1211-TSF-01）」を付け、今日の決定を足す。仕様の文書（docs/notes/title-pages.md）に検索と絞り込みの組み合わせの記述があれば直す。
3. 確かめる。プレビューで次を確かめ、撮った幅とページを報告に書く：絞り込み（年・タイトル戦・★お気に入りの各1つと組み合わせ1つ）×検索（漢字・ひらがな・変換中・1文字）の結果と印の一致／0件の案内と、そこから絞り込みを外せること／最近見た選手の出方と、押したときに期の一覧が出ること／指（touch）での選択／CPU を落とした計測で、直す前より遅くなっていないこと（「2」を打ったときの時間を、直す前後で並べる）。iPhone の実機の確かめは Code ではできないので、平野さんに見てもらうページ（プレビュー）と操作を報告に書く。#734 に着手中のコメントを書く（本文・状態・ラベルは変えない）。

## 止まる条件
- 手順1の前提が実物と食い違う
- 同じ論点（title/ の検索と絞り込み）の open issue があり、別の系列が着手中
- 未マージの work/ ブランチが title.js の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分が title/ の入口の動き（title.js・その CSS）・テスト・docs（docs/decisions/ を含む）の外に出る必要がある
- 直した後、絞り込みなしの検索の結果が直す前と1件でも違う
- テストが通らない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-TSF-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- Chat-Ref の重複: `git log --all -E --grep 'CHAT-[0-9]{4}-TSF-'` と `docs/logs/CHAT-*-TSF-*.md` の履歴はともに0件（TSF の最初の指示）
- 作業ブランチ: `origin/work/1211-tsf`・ローカルともに無く、`git checkout -b work/1211-tsf origin/cloudflare`（174a98368e）で用意
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- issue の state: #734 は open
- 決定の欄: 3行とも平野さんの判断と読める

### 手順1（今の動き・重なり）

- 対象のファイルは `title.js` ではなく `assets/title.js`（入口は `title/index.html` が `../assets/title.js` を読む。指示文の「title.js」はこれと読んだ）
- `applyFilter`（`assets/title.js` の 590 行）は `queryWords()` と検索データだけで当たりを作り、絞り込み（★・年・タイトル戦）を見ない。絞り込みの画面は別の `DOMContentLoaded` の閉包にあり、冒頭のコメント（772 行）に「絞り込みは検索結果には掛けない」と明記。前提どおり
- 最近見た選手は `showRecent()`（550 行）が `readRecent()` と検索データの有無だけで作り、絞り込みを見ない。前提どおり。指示文の「670 行あたり」は `blur` で `showRecent` を呼ぶ行（#752 の受け持ちなので触らない）
- 「決勝N回」は `buildPlayer` の `entries.length`（当たった期の数）。当たる期を絞り込みで減らせば、N は絞り込みの中の数になる（TRP-09 の「検索に当たった期の数」と食い違わない）
- 未マージの work/ ブランチ: `assets/title.js`・`scripts/generate_title_pages.py`・`scripts/tests/test_title_js.py`・`docs/decisions/title.md`・`docs/notes/title-pages.md` を変えているものは無い。`style.css` を変えているのは work/1204-prp-nenpyo・work/1210-fcs・work/1211-srv（いずれも title/ の検索・絞り込みとは別の箇所。この指示では style.css を変えない見込み）
- issue: title/ の検索と絞り込みの組み合わせを主題にした issue は open・closed とも見当たらない（`search/issues` で「title/ 検索 絞り込み」「タイトル戦 絞り込み」「is:open タイトル戦」）。近いもの: #720（closed、入口の絞り込み）、#709（closed、行の形）、#752（open、候補の部品。SRV-35 が style.css で着手中だが別の論点）、#734（open、包括レビュー後の直し。最新は SRV-35 の判断待ちのコメント）
- pro/ などに「絞り込みを外すと N人」の文面は無い（`assets/pro.js` は 0人のとき「該当する選手はいません」だけ）。0件の案内は仮置きする

## 報告

- 状態: 対応中
- ブランチ: work/1211-tsf
- ログ: https://github.com/retroeater/mj/blob/work/1211-tsf/docs/logs/CHAT-1211-TSF-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-tsf
- 確認用URL: なし
- マージ: 未
- issue: #734
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 174a9836）: https://github.com/retroeater/mj-logs/tree/main/guide/174a9836

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/174a9836.md

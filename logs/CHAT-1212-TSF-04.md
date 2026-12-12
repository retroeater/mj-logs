# CHAT-1212-TSF-04

- 着手日時: 2026-12-12
- 対象issue: #734
- ブランチ: work/1212-tsf
- 着手時HEAD: 8055509ea0

## 指示

【Claude作成】Claude Code 向け指示：title/ の検索を読み・ローマ字でも当たるようにし、結果の件数に上限を設ける（プレビューで止まる）
Chat-Ref: CHAT-1212-TSF-04
マージ: 判断待ちで止まる
作業ブランチ: クラウドセッションで実行する。work/1212-tsf を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
貼る時機: CHAT-1212-TSF-03 のマージの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-tsf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-tsf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1212-TSF-03 のログの `## 報告` を読み、work/1211-tsf が cloudflare へマージ済みであることを確かめる。マージされていなければ何もせず止まる。

## 目的
CHAT-1211-SRV-32 の `## 報告` (b) の 9（title/ の検索は読みを持たず、ひらがなで探せない）と 20（打つたびに最大583人を作り直して重い）を直す。

### 決定（2026-12-12、平野さん）
- title/search.json の選手に、読みとローマ字を足す。pro/ の search.json と同じ形にする（案A、19:23）
- 検索結果に出す件数に上限を設け、続きは「さらに N 人を表示」のような操作で出す（案A、19:23）
- マージはプレビューを見てから決める（案A、19:24）

### 前提（チャット側。平野さんの決定ではない）
- 読みの出どころは、pro/ の search.json と同じ選手の情報の見込み（（要確認）。違う出どころしか無ければ止まる）。読みやローマ字の無い選手は、今のまま名前などで当たればよい
- 上限の数は Code が計測して提案し、仮置きする（例は 50人。CPU を6倍遅くした計測で、「2」と打ったときの時間が十分短くなる数）。ボタンの文面と形は、サイト内に同じ働きの部品があればそれにそろえ、無ければ仮置きする。仮置きはすべて「判断が必要なこと」に書く
- 上限は TSF-01〜03 で入れた絞り込みの後の結果に掛ける（絞り込み中の人数・0件の案内の動きは変えない）
- 右端の「決勝N回」・行を開く動き・最近見た選手・1人のとき自動で開く動き・キー操作は今のまま
- (b)27（最近見た選手の blur 直後の作り直し）は #752（系列 SUG）が受け持つので触らない

## 手順
1. 今の作りを確かめる。title/search.json の選手の key と、それを作る生成（`scripts/generate_title_pages.py` など。（要確認））、pro/ の search.json の読み・ローマ字の形と出どころ、title.js の結果の作り（`replaceChildren`）を読む。前提と食い違えば止まる。`git branch -r --no-merged origin/cloudflare` で、同じファイルの同じ関数を変えている未マージの work/ ブランチがないかを見る。
2. 直す。title/search.json に読み・ローマ字を足し、検索がそれにも当たるようにする。結果の件数に上限と「さらに表示」を入れる。テストを足し（ひらがな・ローマ字で当たる、上限で切れる、さらに表示で続きが出る）、確かめる対象を外すと落ちることを確かめる。docs/decisions/title.md に今日の決定を、docs/notes/title-pages.md に仕様を書く。生成物の差分（search.json）は、足した key の分だけであることを確かめる。
3. 確かめる。プレビューで次を確かめ、撮った幅とページを報告に書く：ひらがな（例「いしざき」）・変換中・ローマ字・1文字・絞り込みとの組み合わせで当たる人数（pro/ の検索で同じ語を打ったときの人数と並べた表）／上限で切れることと、さらに表示で続きが出ること（指〈touch〉でも）／CPU を6倍遅くした計測で、「2」と打ったときの時間を直す前後で並べる／search.json の大きさを直す前後で並べる。iPhone の実機で平野さんに見てもらうページ（プレビュー）と操作を「判断が必要なこと」に書く。#734 に着手中と判断待ちのコメントを書く（本文・状態・ラベルは変えない）。

## 止まる条件
- 手順0・1の前提が食い違う
- 未マージの work/ ブランチが、title.js・title/ の生成・title/ のテストの同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分が title/ の入口の動き（title.js・その CSS）・title/ の生成と search.json・テスト・docs（docs/decisions/ を含む）の外に出る必要がある
- 上限より少ない件数で済む検索の結果が、直す前と1件でも違う（読み・ローマ字で新しく当たるようになった分は除く。除いた分は表に書く）
- search.json の差分に、足した key のほかの変化がある（シートの変化で説明できるものは除き、その分を報告に書く）
- テストが通らない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-TSF-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- CHAT-1212-TSF-03 のログ `## 報告` は「マージ: 済（f543d71776）」。`git merge-base --is-ancestor f543d71776 origin/cloudflare` は真 → work/1211-tsf はマージ済み
- 同じ Chat-Ref のコミット・ログなし。TSF は既存の系列（この指示は4本目）。#734 は open
- 0章ゲート（指示文の 0.）を満たす。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- work/1212-tsf は無かったので `git checkout -b work/1212-tsf origin/cloudflare`（8055509ea0）で作った
- #734 に着手中のコメント（https://github.com/retroeater/mj/issues/734#issuecomment-7651635803）

### 手順1: 今の作り
- title/search.json の選手は `p:[[名前, 画像, [[期の番号, 順位]], 補足]]`（ほかに `t`・`m`・`a`）。583人・366期。作るのは `scripts/generate_title_pages.py` の `build_search_data`
- pro/search.json の行は `[名前, 読み, ローマ字, "", 鳳凰位, 所属, 入会, 画像, slug]`。読みは名簿（`meibo.fetch_members()` の `kana`）、ローマ字は名簿の英字（`meibo.fetch_english_names()` の「姓 名」）。title/ の生成も名簿は読んでいる（`search_extras`）ので、同じ出どころで足せる → 前提どおり
- title/search.json の `p` を読むのは title.js のほか `generate_pro_pages.py`（`title_wins`・`title_finals`）と `generate_ask_data.py`。どれも位置 0・2 だけを使うので、末尾に足しても影響しない
- title.js の結果は `applyFilter` が毎回 `list.replaceChildren()` してから当たった全員を `buildPlayer` で作る（上限なし）。照合は title.js の `normalize`（NFKC・空白除去・小文字。カタカナ→ひらがなはしない）で、名前と期の表記だけに当てる
- pro/ の照合は `assets/search_match.js`（mjSearch。ひらがな化・ローマ字の姓名逆順を含む）
- 同じ働きの部品: 最強戦の「もっと見る」（`button.mj-saikyo-n-more`、`assets/saikyo.js` の `VS_MORE_TEXT`）。style.css の規則は `body.mj-saikyo-n-page` だけに掛かる
- 未マージの work/ ブランチで、title.js・title/ の生成・title/ のテスト・search_match.js を変えているものは無い。style.css は work/1204-prp-nenpyo（年表の節の追加）と work/1212-fcs-pub（昇降級予測の節）が変えているが、`mj-saikyo-n-more` とは別の箇所 → 止まらない

## 報告

- 状態: 対応中
- ブランチ: work/1212-tsf
- ログ: https://github.com/retroeater/mj/blob/work/1212-tsf/docs/logs/CHAT-1212-TSF-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1212-tsf
- 確認用URL: なし
- マージ: 未
- issue: #734
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f543d717）: https://github.com/retroeater/mj-logs/tree/main/guide/f543d717

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f543d717/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f543d717/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f543d717/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f543d717/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f543d717/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f543d717/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e79fc99b.md

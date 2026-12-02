# CHAT-1202-PRP-46

- 着手日時: 2026-12-02
- 対象issue: #654
- ブランチ: work/1101-prp-pub
- 着手時HEAD: df4af4963

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチで、AI 検索の綴りが重なる別人の答えを直し、選手のカードを「ほか N件」と写真にする（PRP-45 の続き）
Chat-Ref: CHAT-1202-PRP-46
マージ: 判断待ちで止まる（このブランチのマージは pro/ の公開で、別の指示で行う）
貼る時機: CHAT-1202-PRP-45 の判断待ちの後（そのログの `## 報告` の状態が「判断待ち」であることを0章で確かめる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1101-prp-pub の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（pro/ の公開のブランチで、公開の前に入れる変更を重ねているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込む（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。
取り込みの衝突: 生成ページと docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。`workers/ask/` と `assets/top_ask.js` の衝突は、cloudflare の形を土台にして、公開のブランチの変更を通し直す（2026-11-30 の O7 の決定）。ほかの文書で両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1202-PRP-45 のログの `## 報告` の状態が「判断待ち」であることを確かめ、違えば止まる。

## 目的
PRP-45 の判断待ちへの回答と、AI 検索の選手のカードの直し2点を、公開のブランチに入れる。

### 決定（2026-12-02、平野さん）
- PRP-45 の判断待ちへの回答: 姓だけの質問の候補は PRP-45 の形でよい（記録のある選手に当たる姓は前後で同じ、記録の無い在籍者はほかに当たる人がいないときだけ候補に出る）
- PRP-45 の判断待ちへの回答: 名前の綴りが重なる別人がいるときは直す。名前が完全に一致する在籍者がいるときは、一部が一致する別人の成績で答えない（例: 「鈴木淳の成績は？」は鈴木淳一さんの成績でなく、鈴木淳さんの「記録がありません」で答え、カードは鈴木淳さんの pro/ の個別ページ）。同姓同名のとき（例: 「山口哲也」と「山口哲也（17期）」）は、答えの中で同じ名前の在籍者がほかにもいることを添える。公開の前に入れる
- PRP-45 の判断待ちへの回答: 取り込みの衝突の `sitemap-pages.xml` は、作業ブランチの側（`jpml_pros.html` の項を外したまま）を採った解き方でよい
- 選手のカードの「ほか N名」を「ほか N件」に変える。数えているのはカード（選手×大会）の枚数なので、言葉を合わせる。カードを選手ごとに1枚にまとめることはしない（行き先の決まり K1 を保つため）
- 選手のカードの丸を、頭文字から写真に変える。AI 検索の欄が、カードを出すときに `pro/search.json` を読んで写真の URL を引く（Worker のデータは増やさない）。`pro/search.json` に居ない人（在籍者でない人）は今までどおり頭文字

### 前提（チャット側。平野さんの決定ではない）
- カードは `assets/top_ask.js`（共通ナビの AI 検索の欄）の `playerCard()`・`showCards()`・`splitCards()` が作る。`playerCard()` に「簡略化: 写真は出さない（横断の応答は写真を持たない）」の行があり、`showCards()` が「ほか ' + rest.length + '名」を作る。テストは `scripts/tests/test_top_page.py`（チャット側が 2026-12-02 に公開のブランチで読んだ）
- `pro/search.json`（公開のブランチで約 177KB）は `players` の各行に名前・読み・英字・支部・入会期・写真の URL（pbs.twimg.com）・slug を持つ（チャット側が先頭だけ読んだ。列の並びは要確認）。カードの名前は大会の表記なので、改名・同姓同名・「（17期）」のような添え字で名前が一致しないことがある（引き方は Code が決め、一致しないときは頭文字のまま）
- 写真の画像の読み込みは、ほかの新サイトのカード（成績ページ・pro/）が既に pbs.twimg.com から読んでいるので、CSP（`_headers`）の許可は増えない見込み（要確認）。`pro/search.json` の読み込みは同じオリジン
- 綴りが重なる別人の直しは `workers/ask/` の名前の引き当て（PRP-45 で名簿を広げたところ）。当たる組の数は、直す前に数えてログに書く（組に選手の属性を書かない）
- `assets/top_ask.js` を変えている未マージの work/ ブランチは、2026-12-02 23:50 にチャット側が REST で見た範囲では無かった（公開のブランチは比べるファイルが多く、一覧が切れていた。着手時に Code が確かめ直す）

## 手順
1. 取り込みと確かめ: origin/cloudflare を取り込み、上の前提を実物で確かめる（食い違えば止まる）。`git branch -r --no-merged origin/cloudflare` の各ブランチと、変えるファイルの重なりを見る。CHAT-1202-PRP-45 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1202-PRP-46` を足す
2. 綴りが重なる別人の直しを入れる。当たる組を数え、`workers/ask/` のテストで「完全一致する在籍者がいるとき、一部一致の別人で答えない」「同姓同名のとき、もう1人いることを添える」を確かめる（直す前のコードで新しいテストが落ちることも確かめる）。PRP-45 の比べ（名前の頭2文字 1,262語）をもう一度回し、変わった答えが当たる組の名前の問いだけであることを確かめる
3. カードの2点を入れる（「ほか N件」、`pro/search.json` からの写真）。`scripts/tests/test_top_page.py` に検査を足す（名前が一致しないときは頭文字のまま、を含む）。プレビューで、AI 検索の欄の見た目（写真の丸・「ほか N件」）を確かめる。ただし Worker にはプレビューが無いので、カードを出すところは、応答の `players[]` の形を写したテスト・模擬の応答で確かめる（確かめ方をログに書く）

## 止まる条件
- 前提が実物と食い違う
- 綴りの直しで、当たる組の名前の問いのほかの答えが変わる、または既存のテストが落ちる（変わった答えとテストを全部ログに書いて止まる）
- 写真に CSP の許可の追加が要る、または `pro/search.json` を読むのに新しい依存が要る
- 作り直しの差分に、この指示の変更と、取り込み・シートの新しいデータで説明できる変化のほかが出る（想定外の行を全部ログに書いて止まる）
- 未マージの work/ ブランチが `workers/ask/` または `assets/top_ask.js` の同じ関数を変えている、または取り込みで衝突し、上の「取り込みの衝突」で解けない（同じファイルの別の箇所なら止まらずにログに書く）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューで平野さんが見るページと見どころを表で書く（URL はパスだけ）。公開のマージの後に本番で聞く質問の案に、綴りが重なる組の1問（例 鈴木淳）を足す
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1202-PRP-46.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1202-PRP-46.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: なし
- マージ: 未
- issue: #654
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cceca667）: https://github.com/retroeater/mj-logs/tree/main/guide/cceca667

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/14588035.md

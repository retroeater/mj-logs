# CHAT-1212-TOP-71

- 着手日時: 2026-12-12
- 対象issue: なし
- ブランチ: work/1212-top-2
- 着手時HEAD: 79cda58bb0

## 指示

【Claude作成】Claude Code 向け指示：トップの道場部ゲストの「今日の道場部ゲストはいません」の1行を外し、条件を満たせばマージする
Chat-Ref: CHAT-1212-TOP-71
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-top-2 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1212-top-2 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
サイトのトップの道場部ゲストの面で、今日のゲストがいない日に出る「今日の道場部ゲストはいません」の1行を外す。

### 決定（2026-12-12、平野さん）
- 「今日の道場部ゲストはいません」の1行は要らない。今日のゲストがいない日は、次回の小見出し（「次回 · ◯月◯日（◯）」）から始める。**置き換え**: docs/decisions/top.md の「今日のゲストが0人の日は、『今日の道場部ゲストはいません』の1行（TOP-46 で変えた文のまま）の下に次回を出す」
- 今日も次回もいない日に面ごと隠す今の動きは変えない
- マージ: 下の「止まる条件」をすべて満たせば cloudflare へマージしてよい（10:33）

### 前提（チャット側。平野さんの決定ではない）
- 1行は `scripts/generate_top_page.py` の `DOJO_NONE` と `dojo_panel()` の `<p class="mj-top-none" data-top-none>` で焼き、`assets/top.js` が閲覧した日に合わせて `data-top-none` の出し入れをしている見込み（origin/cloudflare で生成側を見た。JS 側は要確認）。生成と JS の両方から外し、使う所が無くなった定数・CSS・JS の処理も消す
- 誕生日の面の「今日の誕生日の選手はいません」（同じ `mj-top-none` の部品の見込み、要確認）は変えない
- CHAT-1211-TOP-69 で入れた「もっと見る」で足した日の小見出し（日付だけ）は変えない。今日がいない日の最初の日は「次回 · 」の小見出しのまま

## 手順
1. `git branch -r --no-merged origin/cloudflare` で、`scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・`docs/notes/top-page.md`・`scripts/tests/test_top_page.py` の同じ関数・行を変えている未マージの work/ が無いか確かめる。上の前提を実物で確かめ、食い違えば止まる
2. 1行を外す（上の決定と前提のとおり）。検査を足す（今日がいない日に1行が出ない・次回の小見出しから始まる・今日も次回もいない日は面を隠す・誕生日の「いません」は残る）。足した検査は、確かめる対象を外すと落ちることを確かめる。docs/notes/top-page.md の道場部ゲストの節を直す
3. 確かめてマージする: (a) `python3 -m unittest discover -s scripts/tests` がすべて通る (b) `top_page` を作業ブランチで再生成し、`index.html` の差分が1行の削除と、その日の毎朝の再生成で入る分だけ (c) 390px・明暗で、今日がいない日の形（作業ツリーで日付を変えて）と今日がいる日の形を撮り、ログに書く (d) 差分（生成物を除く）を新しい文脈のサブエージェントに1回レビューさせる（docs/notes/self-review.md）。要修正が出たら直さずに止まる。すべて満たしたら CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおりマージし、本番の `index.html` に「今日の道場部ゲストはいません」が無いことを確かめる

## 止まる条件
- 「前提」が実物と食い違い、作り方を決め直す必要がある
- 未マージの work/ ブランチが〈上の手順1のファイル〉の同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 3 の (a)〜(d) のどれかを満たさない（マージしない）
- 誕生日の面など、道場部ゲスト以外の面を変える必要が出た
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-TOP-71.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 35d52ba7）: https://github.com/retroeater/mj-logs/tree/main/guide/35d52ba7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/295ab2e5.md

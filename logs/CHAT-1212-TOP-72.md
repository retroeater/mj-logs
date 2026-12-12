# CHAT-1212-TOP-72

- 着手日時: 2026-12-12
- 対象issue: なし
- ブランチ: work/1212-top-3
- 着手時HEAD: 2af1876ef6

## 指示

【Claude作成】Claude Code 向け指示：トップの選手の写真（X の _80x80）に srcset を足し、条件を満たせばマージする Chat-Ref: CHAT-1212-TOP-72 マージ: 承認済み（チャットで） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-top-3 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1212-top-3 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

目的
サイトのトップ（`/`）で X の `_80x80` を 40px に出している選手の写真が、3倍の画面で粗い（CHAT-1211-SRV-31 の (a) 画像の表の「トップ」の行。足りる割合 0.67）。順位表・pro/ と同じく `srcset="_80x80 1x, _200x200 2x"` を足す。
決定（平野さん）

* トップの選手の写真に `srcset="_80x80 1x, _200x200 2x"` を足す（1枚 3KB → 10KB）。1x が読めないときに srcset を外す処理を入れる（2026-12-11、SRV-31 の案を採用。SRV からの伝言で TOP に回った）
* マージ: 下の「止まる条件」をすべて満たせば cloudflare へマージしてよい（2026-12-12 23:10）

前提（チャット側。平野さんの決定ではない）

* 順位表・pro/ の同じ直しは CHAT-1211-PRP-169〜171 で入った（マージ済み）。部品は、生成側が `scripts/lib/x_images.py` の `srcset_2x()`、JS 側が `assets/league.js` の `srcset2x()`・`retryWithoutSrcset()`（`assets/pro.js` にも同じ形の写しがある）。origin/cloudflare で名前を見た。中身と、トップから使えるかは要確認
* トップで当たる写真（要確認。SRV-31 は「最強戦の段」と書いたが、トップにその段は無く、`mj-saikyo-n-avatar`〈選手の部品の行の 40px の丸〉の写真と見られる）: 生成が焼く道場部ゲスト・誕生日の行と、`assets/top.js` が描くお気に入りの予定の行。実物で洗い出し、当たる所すべてに付ける
* チャット側の判断: 生成側は `srcset_2x()` を使う。JS 側は、`assets/top.js` から `league.js` の部品を読めるならそれを使い、読めなければ pro.js と同じく写しを置く（写しには元の関数名を書いたコメントを付ける。新しい共通ファイルは作らない）。どちらにしたかと理由をログに書く
* 写真の無い人の頭の1字の丸、ほかの面（書籍の楽天・番組の YouTube・記事の note の画像）は変えない

手順

1. `git branch -r --no-merged origin/cloudflare` で、`scripts/generate_top_page.py`・`assets/top.js`・`scripts/lib/x_images.py`・`assets/league.js`・`docs/notes/top-page.md`・`scripts/tests/test_top_page.py` の同じ関数・行を変えている未マージの work/ が無いか確かめる。上の前提（部品の中身と、トップで当たる写真）を実物で確かめ、食い違えば止まる
2. 上の決定と前提のとおり付ける。検査を足す（生成が焼く写真に srcset が付く・X の `_80x80` 以外には付かない・1x が読めないときに srcset を外して読み直す処理がある〈JS の動きは検査で固めず撮影で確かめる、2026-12-11 の決定のまま〉）。足した検査は、確かめる対象を外すと落ちることを確かめる。docs/notes/top-page.md の写真の行を直す
3. 確かめてマージする: (a) `python3 -m unittest discover -s scripts/tests` がすべて通る (b) `top_page` を作業ブランチで再生成し、`index.html` の差分が srcset の追加と、その日の毎朝の再生成で入る分だけ (c) 倍率3・390px で、道場部ゲスト・誕生日・お気に入りの予定（お気に入りを入れた状態）の写真が `_200x200` で読まれることを撮ってログに書く。`pbs.twimg.com` の `_200x200` だけを止めたときに、壊れた画像の印が残らず `_80x80` が出ることを確かめる (d) 差分（生成物を除く）を新しい文脈のサブエージェントに1回レビューさせる（docs/notes/self-review.md）。要修正が出たら直さずに止まる。すべて満たしたら CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおりマージし、本番の `index.html` の写真に srcset があることを確かめる

止まる条件

* 「前提」が実物と食い違い、作り方を決め直す必要がある
* 未マージの work/ ブランチが〈上の手順1のファイル〉の同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 3 の (a)〜(d) のどれかを満たさない（マージしない）
* `scripts/lib/x_images.py`・`assets/league.js`・`assets/pro.js` など、トップ以外のページの出力を変える必要が出た
* CSP（`_headers`）を変える必要が出た
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-TOP-72.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2af1876e）: https://github.com/retroeater/mj-logs/tree/main/guide/2af1876e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2af1876e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2af1876e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2af1876e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2af1876e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2af1876e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2af1876e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dd31f346.md

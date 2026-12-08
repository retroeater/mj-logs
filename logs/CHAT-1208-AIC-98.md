# CHAT-1208-AIC-98

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-aic-cmt
- 着手時HEAD: 33916eccce

## 指示

【Claude作成】Claude Code 向け指示：style.css の新しいナビの節の頭のコメント（`.mj-nav-new` は houou/ だけに付く）を実物に合わせる Chat-Ref: CHAT-1208-AIC-98 マージ: 承認済み（チャットで、条件つき。2026-12-08、平野さん）。条件は「止まる条件」のマージの項目。1つでも外れたらマージせずに止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic-cmt を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-cmt の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic-cmt を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-AIC-95 の自己レビューで見つかった、`style.css` の新しいナビの節の頭のコメント「`.mj-nav-new`〈navbar.js が houou/ だけに付ける〉」を、今の実物（新しい形のナビのページすべてに付く）に合わせる。コメントだけの直しで、見た目は変えない。
決定（2026-12-08、平野さん）

* このコメントは小さな指示1本で直す（次にナビの節を触る指示に含める案・直さない案は採らない）
* マージは条件つきで承認（条件は止まる条件のマージの項目）

前提（チャット側。平野さんの決定ではない）

* 場所と古い文面は CHAT-1208-AIC-95 のログ `## 報告`「判断が必要なこと」（着手時に実物で確かめ直す）
* `.mj-nav-new` を付ける条件は `navbar.js` の `newNavCurrent` の連鎖（CHAT-1208-AIC-88 のログ `## 経過`「手順1」の表、CHAT-1208-AIC-89 で `mj-404` を足した）。コメントには対象のページを並べず、「navbar.js が新しい形にするページ（docs/notes/design.md「共通ナビ（新しい形）」）」の形で書けば、ページが増えても古くならない見込み（文面は Code が決める）

手順

1. コメントの場所と、`navbar.js` で `.mj-nav-new` を付ける所を実物で確かめる
2. コメントを実物に合わせて直す。同じ節の中にほかにも houou/ だけを前提にした古いコメントがあれば、一覧をログに書く（この指示では、頭のコメント以外は直さない）
3. 止まる条件のマージの項目をすべて満たせば、docs/decisions に決定を書いてマージする

止まる条件

* 前提の事実が実物と食い違い、どちらが正かで直す範囲が変わる
* 未マージの work/ ブランチが同じ行を変えている、または取り込みで衝突する
* マージの条件（1つでも外れたらマージせずに止まる）:
   * (1) 差分が `style.css` のコメントの行（CSS の規則は変えない）と docs/logs・docs/decisions だけ
   * (2) `python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js` と check-assets の `check` が通る（docs/notes/branch-operations.md「マージするとき」）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの後の追いの push を含む）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-98.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 33916ecc）: https://github.com/retroeater/mj-logs/tree/main/guide/33916ecc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

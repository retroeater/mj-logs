# CHAT-1211-TOP-65

- 着手日時: 2026-12-11
- 対象issue: #734
- ブランチ: work/1211-top-2
- 着手時HEAD: b5df753cf1

## 指示

【Claude作成】Claude Code 向け指示：古いナビの片付け②の残り4件を直し、work/1211-top-2 を cloudflare へマージする（CHAT-1211-TOP-64 の続き） Chat-Ref: CHAT-1211-TOP-65 マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たせばマージせず止まる 貼る時機: いつでも（CHAT-1211-TOP-64 は判断待ち） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-top-2 への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1211-top-2 を続けて使う（CHAT-1211-TOP-64 の成果物と全ページの再生成が載っているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1211-TOP-64 の判断待ち（(e) のレビューの要修正1件と提案3件）に答え、4件を直してから work/1211-top-2 を cloudflare へマージする。
決定（2026-12-11、平野さん）

* CHAT-1211-TOP-64 の「判断が必要なこと」の4件は、すべて直してマージする:
   1. `docs/new-page-checklist.md` の `data-search="off"`〈#163〉の規約を消す（「〈#162〉）」までにする）
   2. `style.css` の `:root` の `--bs-emphasis-color-rgb`・`--bs-border-radius`（読む所が無い）を消す
   3. `assets/ryoei/world.css` の `.navbar.mj-nav-new` の規則（当たらない）を消す
   4. `.mj-table thead th` などの `var(--content-offset, 90px)`・`var(--mj-nav-h, 56px)` の既定値（古いナビの高さ）を、帯の高さ 48px にそろえる
* 確かめ方は CHAT-1211-TOP-64 と同じ（差分のレビューと代表ページの撮り比べがノイズだけならマージしてよい）。既定値を変えて見た目が変わるのは JS が動かないときだけなので、それは許す

前提（チャット側。平野さんの決定ではない）

* 4件の場所と件数は CHAT-1211-TOP-64 のログの `## 報告` と `## 経過`「style.css の規則の表」のとおり（要確認。既定値は4か所）
* `assets/ryoei/world.css` は未公開の r/（RYO の系列、無期保留）の CSS。当たらない規則を消すだけなので、RYO への伝言は要らない（チャット側の判断）
* 既定値の 48px は、`.navbar.mj-nav-band` の min-height（帯の高さ）に合わせる。`--content-offset` は帯の高さに表の上の部品の高さを足した値のことがあるので、48px にそろえるのが意味の上で正しいかを実物で確かめ、合わないものは直さずにログに書く（チャット側の判断）
* 直す前の撮り比べの材料は、TOP-64 の「後」の側をそのまま使ってよい

手順

1. CHAT-1211-TOP-64 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-TOP-65` を足す。上の4件の場所を実物で確かめ、食い違えば止まる。`git branch -r --no-merged origin/cloudflare` で、`style.css`・`assets/ryoei/world.css`・`docs/new-page-checklist.md` の同じ箇所を変えている未マージの work/ が無いことを確かめる
2. 4件を直す（決定のとおり）。テストに関わるものがあれば合わせる。共有の `style.css` を変えるので、`style.min.css` の書き方は TOP-64 と同じ手順で作り直す
3. 確かめる: (a) `python3 -m unittest discover -s scripts/tests` がすべて通る (b) TOP-64 と同じ代表ページ・同じ撮り方で、TOP-64 の後と比べて差がノイズだけ（JS が動く状態で撮る）。表のページの見出しの固定位置も比べる (c) `git diff <TOP-64 の最後の成果物のコミット>..HEAD --stat` の変更が、`style.css`・`style.min.css`・`assets/ryoei/world.css`・`docs/new-page-checklist.md`・scripts/tests/・docs/decisions/・docs/logs/ だけ（取り込みの merge で入った分は除く） (d) この指示の差分を新しい文脈のサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 4件が決定どおりか、消した変数・規則を読む所が本当に無いか、既定値 48px が意味の上で合うか）。要修正が出たら直さずに止まる すべて満たしたら、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする（全ページの再生成を含むので、取り込みで生成物が衝突したら docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」に従う）。マージの後、#734 に②の結果（消した規則の数と、この続きで直した4件）をコメントする（TOP-64 で書く予定だった内容）

止まる条件

* 4件の場所が実物と食い違う（既定値の件数のずれは止まらずログに書く）
* 3 の (a)〜(d) のどれかを満たさない
* `_headers`・ワークフロー・Worker など、3 の (c) の範囲の外を変える必要が出た
* 未マージの work/ ブランチが、対象のファイルの同じ規則・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突〈生成物を含む作業ブランチの取り込み〉はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-TOP-65.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6fddfa25）: https://github.com/retroeater/mj-logs/tree/main/guide/6fddfa25

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6fddfa25/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6fddfa25/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6fddfa25/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6fddfa25/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6fddfa25/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6fddfa25/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/758a4759.md

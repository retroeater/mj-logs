# CHAT-1211-TOP-69

- 着手日時: 2026-12-11
- 対象issue: #750
- ブランチ: work/1211-top-4
- 着手時HEAD: 4e0a936830

## 指示

【Claude作成】Claude Code 向け指示：トップの「記事」の面の続き（道場部ゲストの小見出しと ⓘ の枠を直し、条件を満たせばマージする）
Chat-Ref: CHAT-1211-TOP-69
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-top-4 の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1211-top-4 を続けて使う（CHAT-1211-TOP-67・68 の「記事」の面の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1211-TOP-68 の判断待ちへの回答を入れて直し、work/1211-top-4（TOP-67・68・69）を cloudflare へマージする。issue は #750。

### 決定（2026-12-11、平野さん）
- TOP-68 の仮置きの値は、下の2つのほかはすべてそのまま決定とする（お気に入り0人の ⓘ、1人以上は見出しの字だけ、道場部ゲストの「もっと見る」で3日ずつ、番組は3件ずつ・上限12件、画面は「公開日 · 名前」のまま・コードと文書は「関係する選手」）
- 道場部ゲストの「もっと見る」で足した日の小見出しは、日付だけにする（例「12月15日（火）」。「次回」はすぐ次の1日だけ。案A）
- top.js の DOM の動きは検査で固めない（jsdom の依存を足さない。画面の撮影で確かめる形のまま。案A）
- ⓘ にキーボードでフォーカスしたときの枠が開いた1行にかかるのを直す（案A）
- マージ: 直しの後、下の「止まる条件」をすべて満たせば cloudflare へマージしてよい（23:32）
- iPhone の実機の確かめ（TOP-68 の報告の4つの操作）は、平野さんがマージの後に本番で行う

### 前提（チャット側。平野さんの決定ではない）
- チャット側は TOP-68 のプレビュー（HEAD 4e0a936830 の別名 URL、PC の Chrome）で、お気に入り0人の ⓘ の開閉、道場部ゲストの「もっと見る」（12/15・16・17 が足された）、記事41件・「もっと見る」で3件から6件、登録名「-」の行が日付だけで出ること、見出し画像が出ることを見た
- 小見出しの関数は `dojo_panel()`・`dayLabelShown()`（TOP-68 の報告。要確認）

## 手順
1. 前の指示のログ（docs/logs/CHAT-1211-TOP-68.md）の `## 報告` の状態の末尾に ` / 続き: CHAT-1211-TOP-69` を足す。`git branch -r --no-merged origin/cloudflare` で、`scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・`scripts/generate_pro_pages.py`・`docs/notes/top-page.md`・`docs/notes/pro-pages.md` の同じ関数・行を変えている未マージの work/ が無いか確かめる。origin/cloudflare を取り込む
2. 小見出しと ⓘ の枠を直す（上の決定のとおり）。小見出しの検査を足し（「次回」は1日目だけ、足した日は日付だけ）、確かめる対象を外すと落ちることを確かめる。docs/notes/top-page.md の道場部ゲストの節を直す
3. 確かめてマージする: (a) `python3 -m unittest discover -s scripts/tests` がすべて通る (b) `top_page` を作業ブランチで再生成し、origin/cloudflare の `index.html` との差分が、記事の面・お気に入り・道場部ゲスト・件数の直し（TOP-67〜69）と、その日の毎朝の再生成で入る分だけ (c) pro/ を再生成（dry_run）して差分が無い (d) 390px・1280px、明暗で道場部ゲスト（押す前と後）と ⓘ のキーボードのフォーカスを撮り、ログに書く (e) この指示の差分（生成物を除く）を新しい文脈のサブエージェントに1回レビューさせる（docs/notes/self-review.md）。要修正が出たら直さずに止まる。すべて満たしたら CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおりマージし、本番の `index.html` に `top_articles` があることを確かめる。#750 は、残る作業があれば別の issue に起票してから閉じる（「状況:」ラベルを外す）

## 止まる条件
- 「前提」の関数が実物と食い違い、作り方を決め直す必要がある
- 未マージの work/ ブランチが〈上の手順1のファイル〉の同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 3 の (a)〜(e) のどれかを満たさない（マージしない）
- pro/ のページの見た目・中身を変える必要が出た
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-TOP-69.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 28c43702）: https://github.com/retroeater/mj-logs/tree/main/guide/28c43702

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c6f543a3.md

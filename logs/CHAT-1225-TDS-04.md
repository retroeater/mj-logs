# CHAT-1225-TDS-04

- 着手日時: 2026-12-25
- 対象issue: なし
- ブランチ: work/1223-tds
- 着手時HEAD: 1a45cc1b21

## 指示

【Claude作成】Claude Code 向け指示：個人成績の選手ごとの説明文（CHAT-1223-TDS-01〜CHAT-1224-TDS-03）を最新の cloudflare に合わせてマージする

Chat-Ref: CHAT-1225-TDS-04

マージ: 承認済み（チャットで）

貼る時機: いつでも（CHAT-1224-TDS-03 は、「マージ可」を受けたあと判断待ちで返されて止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-tds を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-tds の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。前の指示の続きなので、日付の違う work/1225-tds は作らない。

作業ブランチ: クラウドセッションで実行する。未マージの work/1223-tds を続けて使う（CHAT-1223-TDS-01〜CHAT-1224-TDS-03 の変更をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
検索結果に出る個人成績の説明文を、選手ごとの内容にして本番に入れる。CHAT-1224-TDS-03 の「判断が必要なこと」に答え、止まっていたマージを終える。

### 決定（2026-12-25、平野さん）
- CHAT-1223-TDS-01・CHAT-1224-TDS-02・CHAT-1224-TDS-03 の変更をマージしてよい
- 連盟プロの個別ページの説明文の「現女流桜花」「現鳳凰位」も、「タイトル」シートの最新の優勝者から取る形にそろえる（女流桜花の改善案の3の採用）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 連盟プロの個別ページの直しは、この指示では行わない。マージの後に、女流桜花の改善案の指示に入れる。この指示では決定の記録だけを書く
- チャット側の判断: `scripts/generate_saikyo_pages.py` の衝突は、この枝の `top_title()`・`top_lead()` と cloudflare の `write_rows()` を両方残して解く（CHAT-1224-TDS-03 のログの、捨てる複製での試しの結果による）
- この枝は、houou の内部名の付け替え（#614、CHAT-1224-SRV-100）より前に分かれている
- 第21期女流桜花の優勝者は、平野さんがシートに入れる。入っていなくてもマージしてよい

## 手順
1. docs/notes/branch-operations.md「houou の内部名の付け替えより前に分かれたブランチを取り込むとき」のとおりに origin/cloudflare を取り込む。この枝で足したコード・テスト・docs に古い名前が残っていないことも確かめる
2. 鳳凰戦・女流桜花・WRCリーグ・WRC-Rリーグ・JPMLリーグ・最強戦のページを再生成し、テスト・検査・自己レビューを通す。ブラウザで、鳳凰戦と女流桜花の「タイトル」シートの最新の優勝者・リーグの選手、WRC-Rリーグ・最強戦の選手を1名ずつ開き、説明文と canonical が CHAT-1224-TDS-03 までの決定の形で、エラーが無いことを確かめる
3. 決定を docs/decisions に足し、CHAT-1224-TDS-03 のログの状態の末尾に「 / 続き: CHAT-1225-TDS-04」を足してからマージする。マージの後、本番の `houou/race/` と `saikyo/` の title と、個人成績の JS が新しい版になったことを確かめる（15分で本番が古いままなら「未確認の項目」に回して完了にする）

## 止まる条件
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 取り込んだ後の cloudflare との差分に、次のほかの変化がある: CHAT-1223-TDS-01〜CHAT-1224-TDS-03 とこの指示のコード・テスト・docs・ログ、`*.min.js`、鳳凰戦の順位変動と最強戦トップの title・description・og:description・ページ末尾の説明文、鳳凰戦と女流桜花の個人成績のページに渡す保持者のデータ、sitemap の lastmod、アセットの版など再生成のたびに変わる既知の行、シートの変更で説明できる行
- 自己レビューで、説明文・画面・データを変えないと直せない要修正が出た（変えない要修正は直して、docs/notes/self-review.md「収束」の上限の内で再レビューする）
- 未マージの work/ ブランチが、この枝の変えた関数の同じ行を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-TDS-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 904b83cc）: https://github.com/retroeater/mj-logs/tree/main/guide/904b83cc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/57d5a12b.md

# CHAT-1223-AUT-07

- 着手日時: 2026-12-23
- 対象issue: #337
- ブランチ: work/1223-aut-sheets
- 着手時HEAD: fe38816119

## 指示

【Claude作成】Claude Code 向け指示：シートと生成ページの対応表を作り終えてマージする（#337、AUT-06 の続き）

Chat-Ref: CHAT-1223-AUT-07

マージ: 条件つき承認

貼る時機: CHAT-1223-AUT-06 の完了または判断待ちの後（2026-12-23 12:28 JST に、チャット側が判断待ちを確かめた）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aut-sheets を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aut-sheets の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1223-aut-sheets を続けて使う（AUT-06 の成果物を仕上げてマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
AUT-06 で作った対応表の仕組みに、実際の表を入れて確かめ、本番に入れる。

### 決定（2026-12-23、平野さん）
- 自動化の改善案20個の13番「シートの変更を検知して関係するページだけ再生成する」は、毎朝1回、04:00 の運行の中で見に行き、変わったシートに関係するページだけを作り直す形にする（日中の数時間おきと、知らせるだけの形は採らない）。作るのは後の指示で、この指示では記録だけを行う

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断（AUT-06 の「判断が必要なこと」への回答。止まる条件はチャット側が置いたものなので、チャット側で直す）:
  - 1: 全ページの再生成（作業ブランチ、書き込みあり）を動かして続ける
  - 2: 所要は、Sheets API の利用上限（429）の待ちを除いた時間で比べる。AUT-06 の実測は、待ちを除くと 118秒（この変更）と 153秒（直近の `all`）で、延びていない。API の呼び出しの数も同じだった
- 429 の待ちは、ほかのセッションの実行と重なると増える。空きを待つ間に、ほかの手順（取り込み・テスト・文書の見直し）を先に進めてよい

## 手順
1. cloudflare を取り込み、空きを見て、作業ブランチで regenerate-page.yml の `all`（dry_run なし）を動かし、`scripts/page_reads.json` をコミットさせる
2. AUT-06 の手順3を行う: 表を、#337 の例（「帰り道」シート → `video_wayhome` と `wayhome_episodes`）と、ほかに3枚のシートで、コードを読んだ結果と突き合わせる。できた表（シートごとのページ数と名前。スプレッドシートは定数名）をログに書く
3. 全テスト（AUT-06 で落ちていた `test_page_reads.py` の2件を含む）・AUT-06 の後の差分の自己レビュー（docs/notes/self-review.md。差分が表と記録だけなら、同文書の対象に当たるかで決める）・check-assets の手動実行の後、条件を満たせばマージして #337 を閉じる。CHAT-1223-AUT-06 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1223-AUT-07` を足し、上の「決定」を docs/decisions/automation.md に記録する

## 止まる条件
- 空きを待つのは15分を3回まで（この手順だけ、待機の上限15分の例外とする）。毎朝 03:30〜04:45 JST は起動しない。3回待っても空かなければ、起動せずに報告する
- 作業ブランチの `all` で、この変更による生成物の差分が出る（シートの更新・日付・ほかのセッションの変更による差分は除く。見分けた理由をログに書く）
- `all` の所要が、429 の待ちを除いて、直近の `all` より1分以上延びる
- 表が、コードを読んだ結果と食い違い、直しても残る
- 未マージの work/ ブランチが、変える関数の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 新しい Secret・権限・依存・毎朝動くジョブが要る、シートへの書き込みが要る
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AUT-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e3ea200e）: https://github.com/retroeater/mj-logs/tree/main/guide/e3ea200e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/548232be.md

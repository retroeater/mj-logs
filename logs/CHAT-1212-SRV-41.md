# CHAT-1212-SRV-41

- 着手日時: 2026-12-12
- 対象issue: #734
- ブランチ: work/1211-srv
- 着手時HEAD: 16111f7b29（work/1211-srv。origin/cloudflare dbe6623656 を merge して着手）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1212-SRV-39 の続き（レビューの要修正2件と提案2件を直し、cloudflare へマージする）
Chat-Ref: CHAT-1212-SRV-41
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。未マージの work/1211-srv を続けて使う（CHAT-1211-SRV-37 の検索の直しと SRV-39 の直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1212-SRV-39 のレビューで出た要修正2件と提案2件を直し、cloudflare へマージする。これで、最強戦・動画の一覧・log/ の検索の直し（SRV-37）と、/about/ の1文（SRV-39）が本番に入る。

### 決定（2026-12-12、平野さん）

- SRV-39 の判断1（レビューの要修正）: 案A。要修正2件（scripts/tests/test_video_search.py の test_only_members のコメントを「1回（姓名と名姓が同じなので1つにする）」にする、docs/notes/static-generation.md の `regenerate.py` の項の RUN_LAST の列挙に女流勉強会・プロテストの一覧を足す〈docs は別のコミット〉）と、提案3（`簡略化:` の言い方）・提案4（一覧の data-info に読みが入るテストを1本）を直してマージする
- SRV-39 の判断2（log/ の駅名の読み）: 案B。今は入れない（駅データ.jp の無料の表には読みがなが無く、有料の表〈税込4,400円・6か月〉は使わない）。店名の読みと同じく、log/ の使われ方を見てから考える。CHAT-1211-SRV-37 の判断2 の案A（駅データ.jp の表を使う）は、これで置き換わる
- SRV-39 の判断3（iPhone での確かめ）: SRV-37 のプレビューの確かめ（2026-12-12「よい」）で足りる。見た目と動きは変わっていない

### 前提（チャット側。平野さんの決定ではない）

- コード・生成物は変わらない見込みなので、再生成は要らない（SRV-39 の報告）。直した後に生成物の差分が出たら、理由を書く
- WKP の CHAT-1212-WKP-64（work/1212-wkp-saikyo）が、about/ の別の節（作り直しの周期の1文を消す）を変えている。先に WKP-64 がマージされていると、取り込みで about/ の生成物がぶつかりうる。生成物の衝突は docs/notes/branch-operations.md の解き方に従う
- マージの後の自動再生成（regenerate-page.yml）では、SRV-37・39 で再生成した系統（最強戦・動画の一覧4番組・log/・about/）のほかに、シート側の変更が反映されうる。差分はその範囲を見込んで確かめる

## 手順

1. 未マージの work/1211-srv を用意する（「作業ブランチ」の行のとおり）。docs/logs/CHAT-1212-SRV-39.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1212-SRV-41` を足す（`## 指示` の欄は変えない）。
2. 決定のとおりに直し、`python3 -m unittest discover -s scripts/tests` と当たる JS のテストを回す。docs/decisions の分野のファイルに、この指示の決定を `## 2026-12-12（CHAT-1212-SRV-41）` の節で書く。
3. SRV-39 からの差分だけをサブエージェントに1回レビューさせる（docs/notes/self-review.md）。要修正が出たら、直さずに止まる。出なければ、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番で saikyo/vs に「かつまた」と打って候補が出ること、/about/ の「記録の扱い」に1文が入っていることを確かめる。#734 にコメントする。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1211-srv がリモートに無い
- レビューで要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（本番の確かめの結果、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-SRV-41.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dbe66236）: https://github.com/retroeater/mj-logs/tree/main/guide/dbe66236

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbe66236/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbe66236/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbe66236/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbe66236/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbe66236/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbe66236/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e79fc99b.md

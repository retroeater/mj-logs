# CHAT-1213-SRV-45

- 着手日時: 2026-12-13
- 対象issue: #734
- ブランチ: work/1212-srv
- 着手時HEAD: 80fe017a46（work/1212-srv の 815b4d2c30 に origin/cloudflare を merge）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1212-SRV-44 の続き（レビューの軽い提案3件を直し、cloudflare へマージする）
Chat-Ref: CHAT-1213-SRV-45
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。未マージの work/1212-srv を続けて使う（CHAT-1212-SRV-44 の「戻る」で検索欄が空になる件の直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1212-SRV-44 のレビューで出た軽い提案3件を直し、cloudflare へマージする。これで title/・log/・動画の一覧（帰り道・Mつく・女流勉強会・プロテスト）・calendar/ で、ブラウザの「戻る」で戻ったときに検索欄の語が残るようになる。

### 決定（2026-12-13、平野さん）

- SRV-44 の判断1（iPhone での確かめ）: プレビューを iPhone で見て問題なし（「OK」）
- SRV-44 の判断2（レビューの軽い提案3件）: 案A。マージの前に直す。対象は、fake_dom.js の stub() にある使わない別名 `const key = selector`、コメントの「assets/live.js と同じ」を同じ点（次のタスクに回すこと）だけに絞る言い方、「bfcache でない pageshow」の検査に付ける説明のコメント（直す前のコードでも通る理由と、persisted の見分けを守る検査であること）

### 前提（チャット側。平野さんの決定ではない）

- 3件ともコメント・検査の部品だけの直しで、動きは変わらない見込み。4つの JS は `<script src>` で読む別のファイルなので、再生成は要らない（SRV-44 の報告）。直した後に生成物の差分が出たら、理由を書く
- 未マージの work/1212-tsf（TSF）が assets/title.js の検索の当て方を変えている（SRV-44 の報告では pageshow・読み込みの初期化とは別の箇所）。先に TSF がマージされていると、取り込みで title.js がぶつかりうる
- マージの後の自動再生成（regenerate-page.yml）は、この変更では生成物を変えない見込み。シート側の変更が反映されることはあるので、その差分は理由と合わせて書けばよい

## 手順

1. 未マージの work/1212-srv を用意する（「作業ブランチ」の行のとおり）。docs/logs/CHAT-1212-SRV-44.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1213-SRV-45` を足す（`## 指示` の欄は変えない）。
2. 決定のとおりに3件を直し、`node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` を回す。docs/decisions の分野のファイル（SRV-44 の決定を書いたファイル）に、この指示の決定を `## 2026-12-13（CHAT-1213-SRV-45）` の節で書く。
3. SRV-44 からの差分だけをサブエージェントに1回レビューさせる（docs/notes/self-review.md）。要修正が出たら、直さずに止まる。出なければ、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番の assets/title.js・assets/log.js・assets/calendar.js・video_wayhome.js がこの版になっていること（配信された中身に pagehide の処理が入っていること）を確かめる。#734 にコメントする。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1212-srv がリモートに無い
- 3件の直しで、JS の動き（コメント・検査の部品のほか）を変える必要が出た
- レビューで要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（本番の確かめの結果、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-45.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9dcd13f4）: https://github.com/retroeater/mj-logs/tree/main/guide/9dcd13f4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9dcd13f4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9dcd13f4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9dcd13f4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9dcd13f4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9dcd13f4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9dcd13f4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md

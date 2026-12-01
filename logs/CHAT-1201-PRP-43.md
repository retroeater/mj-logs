# CHAT-1201-PRP-43

- 着手日時: 2026-12-01
- 対象issue: #641
- ブランチ: work/1101-prp-pub
- 着手時HEAD: 8cb53b1b9

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチで、pro/ のトップの固定した見出しの下に区切りの線を足す（PRP-42 の続き）
Chat-Ref: CHAT-1201-PRP-43
マージ: 判断待ちで止まる（プレビューを平野さんが見てから。このブランチのマージは pro/ の公開で、別の指示で行う）
貼る時機: CHAT-1201-PRP-42 の判断待ちの後（そのログの `## 報告` の状態が「判断待ち」であることを0章で確かめる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1101-prp-pub の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（pro/ の公開のブランチで、公開の前に入れる変更を重ねているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。
取り込みの衝突: 生成ページと docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。ほかの文書で両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-42 のログの `## 報告` の状態が「判断待ち」であることを確かめ、違えば止まる。

## 目的
PRP-42 で固定した pro/ のトップの表の見出しの下に区切りの線を足し、固定中に見出しと下を通る行の境目が分かるようにする。

### 決定（2026-12-01、平野さん）
- PRP-42 の判断待ちへの回答: 固定した見出しの下に区切りの線を足す

### 前提（チャット側。平野さんの決定ではない）
- 線は表の行どうしの間の線と同じ太さ・色にする（チャット側の案。PRP-42 のログの見立てでは1行の直し。要確認: どの規則に足すか、開いた行番号をログに書く）
- チャット側が PRP-42 のプレビューを幅 1366px で見た範囲では、固定中の見出しのすぐ下に、下を通る行の写真の端が切れて見えた

## 手順
1. 取り込みと確かめ: origin/cloudflare を取り込み、上の前提を実物で確かめる（食い違えば止まる）。`git branch -r --no-merged origin/cloudflare` の各ブランチと、変えるファイルの重なりを見る。CHAT-1201-PRP-42 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1201-PRP-43` を足す
2. 線を足す。プレビューで、幅 360px と 1280px の両方、明るい配色と暗い配色の両方で、表を送っていないときに線が二重に見えないこと、送ったときに見出しの下に線が残ることを確かめる
3. 作り直しが要るか（CSS だけか、生成物にも入るか）を確かめ、要るなら作り直して差分を確かめる

## 止まる条件
- 前提が実物と食い違う
- 線が二重に見える、または角の丸め・表の横の収まりが崩れ、1〜2行の直しで解けない
- 作り直しの差分に、線の追加と、取り込み・シートの新しいデータで説明できる変化のほかが出る（想定外の行を全部ログに書いて止まる）
- 未マージの work/ ブランチが変えるファイルの同じ規則を変えている、または取り込みで衝突する（同じファイルの別の箇所なら止まらずにログに書く）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューで平野さんが見るページと見どころを表で書く（URL はパスだけ）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-43.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-43.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 450712ad）: https://github.com/retroeater/mj-logs/tree/main/guide/450712ad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

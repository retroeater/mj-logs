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

### 0. 着手前の確認（2026-12-01）

- 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・取り込みの衝突）はそろっている。「作業ブランチの片付け」の行は無い（止まらずに書く）。同じ Chat-Ref のコミットは無い
- PRP-42 のログの `## 報告` の状態は「判断待ち」。ローカルの work/1101-prp-pub はリモートと同じ（8cb53b1b9）。PRP-42 のログの状態に続きを足し、このログと同じコミット（6cbffafe6）で push

### 1. 取り込みと前提

- cloudflare は作業ブランチの祖先で、取り込みは要らなかった
- 未マージの work/ で `style.css` の `.mj-pro-table` の規則を変えているものは無い
- 前提のとおり: 行どうしの線は `style.css` の `.mj-pro-table :is(th, td)`（5645〜5652行）の `border-top: 1px solid var(--mj-n-line)`。見出しは `.mj-pro-table thead th`（5664〜5670行、`border-top: 0`）。この規則に1行足す

### 2. 線（782d5127e）

- 見出しのセルに `box-shadow: 0 1px 0 var(--mj-n-line)`（行の線と同じ色・1px）。見出しの内側に線を引くと、送っていないときに最初の行の上の線と並んで2px になるため、見出しのすぐ下の1px（最初の行の上の線と同じ画素の行）に置いた
- プレビュー（Workers Builds: mj success、UA に mj-internal、等倍）で、見出しの下の境目の画素を数えた:

| 幅・配色 | 送っていないとき（線の行） | 送ったとき（線の行） | 線の色 | 横のはみ出し |
|---|---|---|---|---|
| 360px ライト | 1行（1px） | 見出しのすぐ下に1行 | #e5e5e5（行の線と同じ） | なし |
| 360px ダーク | 1行 | 同じ | #38383a（同じ） | なし |
| 1280px ライト | 1行 | 同じ | #e5e5e5 | なし |
| 1280px ダーク | 1行 | 同じ | #38383a | なし |

- 作り直し: 要らない（CSS だけ）

### 3. 差分レビュー（新しい文脈のサブエージェント、1回）

- must-fix・should-fix なし。nit: 125%・150% などの拡大率では、影（1 CSS px）と枠の線（整数のデバイス px に丸める）で太さがわずかに違って見えることがある（2本にはならない）／送っている途中の一瞬、行の線が影のすぐ下に来て2px に見えるフレームがある（止まれば1本）
- 確かめられたこと: 絞り込みで行を隠しても最初に見える行の線と重なって1本／0件のときは影が `overflow: clip` で切れる／隣のセルの間に隙間・重なりは無い／暗い配色も行の線と同じ変数
- docs/decisions/pros.md に PRP-43 の節

## 報告

- 状態: 判断待ち / 続き: CHAT-1201-PRP-44
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-43.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: プレビューあり（URL は最終報告）。この版の印: pro/ のトップの表を下へ送ると、固定した見出しのすぐ下に線がある
- マージ: 未（公開のマージは別の指示で）
- issue: #641
- 判断が必要なこと: なし（プレビューで見るのは下の表）

平野さんがプレビューで見るページと見どころ:

| ページ | 見どころ |
|---|---|
| `/pro/`（幅の狭い画面） | 送っていないとき、見出しと最初の行の間の線が1本。下へ送ると、見出しのすぐ下に線が残り、行の写真は線の下で切れる |
| `/pro/`（PC の広い画面・暗い配色） | 同じ |

- 未確認の項目:
  - iPhone の Safari・拡大率が等倍でない画面での線の太さ（Chromium の等倍で確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 21e9d872）: https://github.com/retroeater/mj-logs/tree/main/guide/21e9d872

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

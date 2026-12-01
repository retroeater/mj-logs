# CHAT-1201-PRP-44

- 着手日時: 2026-12-01
- 対象issue: #641
- ブランチ: work/1101-prp-pub
- 着手時HEAD: 40f54ee22

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチで、pro/ のトップの固定した見出しが iPhone の Safari で上端に止まらない件を直す（PRP-43 の続き） Chat-Ref: CHAT-1201-PRP-44 マージ: 判断待ちで止まる（プレビューを平野さんが iPhone で見てから。このブランチのマージは pro/ の公開で、別の指示で行う） 貼る時機: CHAT-1201-PRP-43 の判断待ちの後（そのログの `## 報告` の状態が「判断待ち」であることを0章で確かめる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1101-prp-pub の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（pro/ の公開のブランチで、公開の前に入れる変更を重ねているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。 取り込みの衝突: 生成ページと docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。ほかの文書で両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-43 のログの `## 報告` の状態が「判断待ち」であることを確かめ、違えば止まる。

目的
PRP-42・43 で入れた pro/ のトップの表の見出しの固定が、iPhone の Safari で画面の上端に止まらず、見出しより上を行がすり抜けて見える。原因を確かめて直す。
決定（2026-12-01、平野さん）

* 見出しは画面の上端に固定する（PRP-41〜43 の決定のまま。今回は不具合の直しで、決定は変えない）
* PRP-41 で SNS のリンクを外した個人成績のプレビュー（女流桜花・WRC・WRC-R・最強戦）は OK

前提（チャット側。平野さんの決定ではない）

* 平野さんの iPhone の Safari（暗い配色、アドレスバーは画面の下）の 2026-12-01 20:27 のスクリーンショットで見えたこと（申告値。Code からは検証できない）:
   * 見出しの行は固定されているが、画面の上端ではなく、上端から行1つ分ほど下（ステータスバーの下に行がもう1行見える位置）で止まっている。見出しより上の隙間を、行（写真・名前・所属・入会期・鳳凰のチップ）がすり抜けて見える
   * 見出しの下に横線が2本あり、その間に下を通る行の写真の端が細く見える（PRP-43 で足した線と、行の境の線が別々に見えているように見える）
* チャット側が Chrome（幅 1366px、暗い配色）で見た範囲では、見出しは画面の上端に止まり、すり抜けは無かった。Safari だけの違いと見られる（要確認）
* 原因の候補（チャット側の推測で、確かめていない）: 見出しの `top` の値、`overflow: clip` の Safari での扱い、`viewport-fit=cover` と safe area、`thead` と `th` のどちらに sticky を付けているか。推測に合わせて直さず、実物で確かめる

手順

1. 取り込みと確かめ: origin/cloudflare を取り込み、PRP-42・43 で変えた CSS を開いて、規則とファイル・行番号をログに書く。`git branch -r --no-merged origin/cloudflare` の各ブランチと、変えるファイルの重なりを見る。CHAT-1201-PRP-43 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1201-PRP-44` を足す
2. 原因を確かめる。このセッションで WebKit（例: リポジトリで既に使っている Playwright の WebKit）を新しい依存を足さずに動かせるなら、iPhone に近い幅（390px 前後）で上の症状が再現するかを見て、原因を特定する。動かせなければ、CSS と仕様から原因の見立てを書き、見立てと直し方の候補をログに書く
3. 直す。WebKit で確かめられたときは、直した後に、WebKit と Chromium の両方で見出しが上端に止まり、すり抜けが無く、線が1本に見えることを確かめる。確かめられないときは、Chromium の今の見え方を変えない直しに限って入れ、Safari での確かめを「未確認の項目」に書く

止まる条件

* 前提が実物と食い違う（例: PRP-42・43 の変更がブランチに無い）
* 直すのに、表の外枠の作り（`overflow` を持つ要素・表の組み方）や見出しの固定の仕組みを変える必要がある（PRP-42 の (b) に当たる直しを含む）。直し方の候補と、それぞれのよい点・気になる点をログに書いて止まる
* 原因の見立てが2つ以上あって絞れず、どれを直すかで見え方が変わる
* 作り直しの差分に、この直しと、取り込み・シートの新しいデータで説明できる変化のほかが出る（想定外の行を全部ログに書いて止まる）
* 未マージの work/ ブランチが変えるファイルの同じ規則を変えている、または取り込みで衝突する（同じファイルの別の箇所なら止まらずにログに書く）
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。原因（確かめたのか見立てなのかを分けて）と、平野さんが iPhone で見るページと見どころを表で書く（URL はパスだけ）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-44.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-44.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: なし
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

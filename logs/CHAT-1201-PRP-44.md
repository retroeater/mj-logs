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

### 1. 取り込みと確かめ
- origin/cloudflare を merge で取り込み（cd5107f0f、衝突なし）。CHAT-1201-PRP-43 の状態に `/ 続き: CHAT-1201-PRP-44` を足した
- PRP-42・43 の規則（style.css）: 5634〜5643 `.mj-pro-table`（`border-collapse: separate`・`border-radius: 12px`・`overflow: hidden` の次に `overflow: clip`）、5664〜5671 `.mj-pro-table thead th`（`position: sticky`・`top: 0`・`z-index: 1`・`border-top: 0`・`box-shadow: 0 1px 0 var(--mj-n-line)`）。前提どおり
- pro/index.html: viewport は `width=device-width, initial-scale=1, shrink-to-fit=no`（`viewport-fit=cover` なし）。`theme-color` の meta なし。表に `caption.visually-hidden` あり。pro/ の帯は固定されていない
- 未マージの work/ ブランチで style.css の `.mj-pro-table` の規則・pro/index.html を変えるものはなし

### 2. 原因の確かめ
- このコンテナの Playwright には Chromium だけがあり、WebKit は `playwright install` をしないと動かない（新しい依存に当たるため入れない）。WebKit では確かめられなかった
- Chromium の iPhone 13 の模擬（390×664、暗い配色、プレビュー）で pro/ を 1500・3000px 送った: 見出しの `th` の上端は 0、高さ 56px、行は 53px。上端に止まり、すり抜けは無い（確かめた。Chromium だけ）
- 「見出しの下の線が2本、その間に写真の端」: Chromium でも、見出しの下を行が途中まで通り過ぎているとき、見出しの線（PRP-43 の影）と次の行の境の線の間に、通り過ぎる行の写真の下端が細く見える（スクリーンショットで確かめた）。Safari だけの不具合ではなく、行が見出しの下を通る間は必ず出る見え方と見られる
- 見立て（どれも WebKit で確かめていない）:
  - (A) iPhone の Safari（アドレスバーが下）は、ページをステータスバーの裏まで描く。`top: 0` は表示領域の上端（ステータスバーの下）に止まるため、ステータスバーの帯に行が透けて見え、「上端から行1つ分下で止まり、その上を行がすり抜ける」ように見える。ステータスバーの高さ（新しい iPhone で約 54pt）が行の高さ（53px）とほぼ同じで、申告の「行1つ分」と合う
  - (B) WebKit が `th` の sticky の止まる位置を、表の作り（`caption`・`border-collapse: separate`）や `overflow: clip` を含めて Chromium と違って求め、見出しが本当に上端より下で止まっている
  - (A) ならスクリーンショットで時刻・電池の表示が行に重なって見え、(B) ならステータスバーと見出しの間に、ステータスバーと重ならない行が1行ある。申告の文（「ステータスバーの下に行がもう1行見える」）だけでは分けられない
- 直し方の候補（どれも Safari で確かめられない。止まる条件「見立てが2つ以上で絞れず、どれを直すかで見え方が変わる」に当たるため、入れずに止まる）:

| 候補 | 対象の見立て | よい点 | 気になる点 |
|---|---|---|---|
| 1. viewport に `viewport-fit=cover`、見出しを `top: env(safe-area-inset-top)` にし、見出しの上に背景の帯を出してステータスバーの裏を塞ぐ | (A) | Chromium・PC では `env()` が 0 で見え方は変わらない。表の作りも固定の仕組みも変えない | viewport を変えると iPhone の横向きでページ全体が切り欠きの下まで広がり、左右の余白の手当てが要る（pro/ だけ他ページと違う形になる）。帯の出し方は試行が要る |
| 2. `theme-color` の meta をページの背景色で入れる | (A) | 1行で足りる | 新しい Safari はステータスバーの色付けに使わないことがあり、効くか分からない。透けを消すものではない |
| 3. sticky を `th` から `thead` へ移す | (B) | WebKit の表のセルの sticky の癖を避けられる可能性 | 固定の仕組みの変更（止まる条件）。古い Chromium で効かない |
| 4. `caption` を外し、表の名前は `aria-label` にする | (B) | 表の作りが単純になる | 表の組み方の変更（止まる条件）。効くかは見立て |
| 5. 角の丸めを `overflow: clip` から外す（丸めを端のセルに付けるなど） | (B) | `overflow` を持つ要素が無くなり、sticky が祖先の影響を受けない | 表の外枠の作りの変更（止まる条件、PRP-42 の (b) に近い） |

- 線2本の見え方は (A)(B) と別の話で、直すなら「行が見出しの下に入ったら線を消す」ことは CSS だけではできない。今の見え方を受け入れるか、線を見出しの内側（`inset` の影）に替えて行の境の線と重ならないようにするか（見え方が変わる）の判断になる

## 報告

- 状態: 判断待ち / 続き: CHAT-1202-PRP-45
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-44.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: あり（ターミナルに書いた。PRP-43 と同じプレビュー。今回のコードの変更なし）
- マージ: 未（判断待ちで止まる指示）
- issue: #641
- 判断が必要なこと:
  - 原因の見立てが2つで絞れない（WebKit を動かせず確かめていない）。(A) ステータスバーの裏に行が透けて見えている／(B) Safari で見出しが本当に上端より下で止まっている。見分け方: 平野さんの iPhone のスクリーンショットで、見出しの上に見える行が時刻・電池の表示と重なっているか（重なれば (A)、ステータスバーの下に重ならない行が1行あれば (B)）
  - (A) なら候補1（`viewport-fit=cover` と `env(safe-area-inset-top)`、見出しの上の帯）を入れてよいか。(B) なら候補3〜5（固定の仕組み・表の作りの変更）のどれにするか。比べた表は `## 経過` の 2
  - 見出しの下の線2本（間に通り過ぎる行の写真の端）は Chromium でも出る見え方だった。このままでよいか
- 未確認の項目:
  - Safari（WebKit）での見え方・原因（このセッションに WebKit が無い）
- エラー: なし

平野さんが iPhone で見るところ（今回は直していないため、見立てを分けるための確かめ）:

| ページ | 見どころ |
|---|---|
| /pro/ | 表を下へ送って見出しが止まったとき、見出しの上に見える行がステータスバー（時刻・電池）と重なっているか、ステータスバーより下に別にあるか |
| /pro/ | 同じ状態で、iPhone を横向きにしたとき・Safari の設定でアドレスバーを上にしたときに、見出しの上の隙間が消えるか（消えれば (A) の見立てが強まる） |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b6d3b653）: https://github.com/retroeater/mj-logs/tree/main/guide/b6d3b653

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e3b6fc60.md

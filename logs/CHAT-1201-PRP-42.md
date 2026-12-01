# CHAT-1201-PRP-42

- 着手日時: 2026-12-01
- 対象issue: #641
- ブランチ: work/1101-prp-pub
- 着手時HEAD: bb41b91e8

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチで、pro/ のトップの表の見出しを固定する（`overflow: clip`。PRP-41 の続き）
Chat-Ref: CHAT-1201-PRP-42
マージ: 判断待ちで止まる（プレビューを平野さんが見てから。このブランチのマージは pro/ の公開で、別の指示で行う）
貼る時機: CHAT-1201-PRP-41 の中断の後（そのログの `## 報告` の状態が「中断」であることを0章で確かめる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1101-prp-pub の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（pro/ の公開のブランチで、公開の前に入れる変更を重ねているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。
取り込みの衝突: 生成ページと docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。ほかの文書で両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-41 のログの `## 報告` の状態が「中断」で、見出しの固定の選べる形に (a) `overflow: clip` があることを確かめ、違えば止まる。

## 目的
CHAT-1201-PRP-41 で止まった pro/ のトップの表の見出しの固定を、平野さんが選んだ形 (a) で入れる。

### 決定（2026-12-01、平野さん）
- PRP-41 の判断待ちへの回答: 見出しの固定は (a)。表 `.mj-pro-table` の `overflow: hidden` を `overflow: clip` に替え、見出しの行を `position: sticky` で画面の上端に止める。`clip` を使えない古いブラウザでは固定されず今の形のままになるのを受け入れる
- 帰り道で「プロ」シートに居ない人（例 タマシュ・エルドスの回）は、今のまま写真も X のリンクも出さない
- title/ の決勝メンバーなどの行の右端の「›」は、今のまま残す（押せる行にだけ付く。押せない行と見分けるため）
- PRP-41 で外した5大会の個人成績の名前の面の SNS のリンク: 鳳凰戦（白鳥翔）のプレビューはチャット側が見て、SNS のリンクが無く写真が個別ページへのリンクになっていることを確かめた。残りの確かめは公開のマージの前に平野さんが行う

### 前提（チャット側。平野さんの決定ではない）
- 見出しの固定の直しは CSS の1か所（PRP-41 のログの見立て。要確認: どのファイルのどの規則か、開いた行番号をログに書く）。帯（ナビ）は pro/ で固定されていないので、見出しは画面の上端に止まる（PRP-41 のログ）

## 手順
1. 取り込みと確かめ: origin/cloudflare を取り込み、上の前提を実物で確かめる（食い違えば止まる）。`git branch -r --no-merged origin/cloudflare` の各ブランチと、変えるファイルの重なりを見る。CHAT-1201-PRP-41 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1201-PRP-42` を足す
2. 見出しの固定を入れる。プレビューで、幅 360px と 1280px の両方で、表を下へ送ったときに見出しが上端に残り、行と重なって読めなくならないこと、角の丸めが残っていることを確かめる。絞り込みのシート・検索欄・★の注記の動きが変わっていないことも確かめる
3. 全ページを作り直す必要があるか（CSS だけか、生成物にも入るか）を確かめ、要るなら作り直して差分を確かめる

## 止まる条件
- 前提が実物と食い違う
- `overflow: clip` に替えても固定が効かない、または角の丸め・表の横の収まりが崩れる（直し方を変えずに止まって報告する）
- 作り直しの差分に、見出しの固定と、取り込み・シートの新しいデータで説明できる変化のほかが出る（想定外の行を全部ログに書いて止まる）
- 未マージの work/ ブランチが変えるファイルの同じ規則・同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所なら止まらずにログに書く）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューで平野さんが見るページと見どころを表で書く（URL はパスだけ。iPhone の Safari で固定されるかを見る行を入れる）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-42.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認（2026-12-01）

- 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・取り込みの衝突）はそろっている。「作業ブランチの片付け」の行は無い（止まらずに書く）。同じ Chat-Ref のコミットは無い
- PRP-41 のログの `## 報告` の状態は「中断」で、見出しの固定の選べる形に (a) `overflow: clip` がある。ローカルの work/1101-prp-pub はリモートと同じ（bb41b91e8）。PRP-41 のログの状態に続きを足し、このログと同じコミット（a27765158）で push

### 1. 取り込みと前提

- `git merge origin/cloudflare`: 衝突なし
- 未マージの work/ で `style.css` の `.mj-pro-table` の規則を変えているものは無い
- 直す場所は前提のとおり CSS だけ: `style.css` の `.mj-pro-table`（5634〜5642行、`overflow: hidden`）と `.mj-pro-table thead th`（5663〜5665行）。表より上の祖先に overflow の指定は無く、帯（ナビ）は pro/ で固定されていない

### 2. 見出しの固定（78eaf88a7・直し）

- `.mj-pro-table` に `overflow: clip`（角の丸め）、`thead th` に `position: sticky; top: 0; z-index: 1; background: var(--mj-n-surface)`（行のリンクの `::after` より上、地は表と同じ色）
- 差分レビューの must-fix: `clip` を読めない古いブラウザでは宣言が捨てられて `overflow: visible` になり、「今の形のまま」にならず角が切られなくなる → `overflow: hidden;` の次に `overflow: clip;` を書く2行にした（古いブラウザは hidden〈今の形〉、新しいブラウザは clip）
- プレビュー（Workers Builds: mj success、UA に mj-internal）:

| 幅・配色 | 表の overflow・角 | 下へ送った後の見出し | 横のはみ出し |
|---|---|---|---|
| 360px ライト | clip・12px | 上端（0px）、見出しの位置を指すと見出しが前 | なし（表 328px） |
| 360px ダーク | clip・12px | 同じ | なし |
| 1280px ライト | clip・12px | 同じ | なし（表 368px） |

- ほかの動き: 検索欄（「白鳥」で候補1件）・絞り込みのシート（開いて「よみ: あ」で 259人、`?kana=あ`、絞った後に送っても見出しは上端）・★の注記（開く）は今までどおり
- 作り直し: 要らない（CSS だけ。ページは `style.css` を版の印なしで読み、表の HTML は変えていない）

### 3. 差分レビュー（新しい文脈のサブエージェント、1回）

- must-fix 1件（上の古いブラウザの代わりの指定）→ 直した
- nit（直していない）: 並べ替えボタンのフォーカスの枠が、隣の見出しのセルの地で 1px 隠れる／固定中の見出しの下に区切りの線が無い（行の上の線が流れる。足すなら見出しに `box-shadow: inset 0 -1px var(--mj-n-line)`）
- 確かめられたこと: `.mj-pro-table` は pro/ のトップだけ／`--mj-n-surface` はライト #ffffff・ダーク #1c1c1e で表の地と同じ／z-index 1 は絞り込みのシート・暗幕（fixed）の下、AI 検索の欄とは重ならない／CSS だけで作り直し不要
- docs/decisions/pros.md に PRP-42 の節（決定4つ）

## 報告

- 状態: 判断待ち / 続き: CHAT-1201-PRP-43
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-42.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: プレビューあり（URL は最終報告）。この版の印: pro/ のトップの表を下へ送ると、見出しの行が画面の上に残る
- マージ: 未（公開のマージは別の指示で）
- issue: #641
- 判断が必要なこと:
  - 見出しの固定の見え方（下の表）。固定中は見出しの下に区切りの線が無い（行の上の線が流れていく）。気になるなら線を足せる（1行）

平野さんがプレビューで見るページと見どころ:

| ページ | 見どころ |
|---|---|
| `/pro/`（幅の狭い画面） | 表を下へ送ると「名前・所属・入会期・鳳凰・桜花」の行が画面の上端に残り、行が下を通る。角の丸めは残る |
| `/pro/`（PC の広い画面） | 同じ |
| `/pro/` を iPhone の Safari で | 見出しが固定されるか（Safari 16 以降は固定される見込み。それより古いと固定されず今の形） |
| `/pro/?kana=あ`（絞り込んだ後） | 絞った一覧でも見出しが残る。絞り込みのシートを開くと、シートが見出しより上に出る |

- 未確認の項目:
  - iPhone の Safari での固定（Chromium で確かめた）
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

# CHAT-1213-SRV-52

- 着手日時: 2026-12-13
- 対象issue: #734・#528
- ブランチ: work/1213-srv（マージ済みのものを origin/cloudflare まで進めて使う）
- 着手時HEAD: 878ef43e2c（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：style.css の「確か」に効いていない宣言 99 と、どこにも当たらない規則 15 を消し、cloudflare へマージする
Chat-Ref: CHAT-1213-SRV-52
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1213-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1213-SRV-51 の洗い出しのうち「確か」のものを一度に消し、読む人の誤解の元（上書きされて効いていない宣言・どのページにも当たらない規則）を減らす。見た目は変えない。

### 決定（2026-12-13、平野さん）

- SRV-51 の判断1: 案A。「確か」だけを一度に消す。表A の「確か」の 99 宣言（43 規則）と、表B の「確か」の 15 規則。SRV-50 で見つかった2つ（`.mj-race.mj-houou-race` の `--mj-race-warm` と、`.mj-houou-players` に残る6つの変数）と、それを指すコメントも含む。「怪しい」（表A 276・表B 264）はこの指示では触らない（後で系統ごとに伺う）
- SRV-51 の判断2: 案A。表B の Bootstrap から移した 11 規則を消すときに、style.css の先頭のコメント（「ページが当たる規則だけを写した」）を実物に合わせて直す。消した後も食い違いが残るなら、残る分を書き足す
- 撮り比べで、既知のノイズのほかに違いが出たらマージせずに止まる

### 前提（チャット側。平野さんの決定ではない）

- 消す対象の正は SRV-51 のログ（docs/logs/CHAT-1213-SRV-51.md）の表A・表B の「確か」の行。行番号は SRV-51 の後の変更で動いていることがあるので、セレクタと宣言で探す
- 宣言を消して規則が空になるなら、規則ごと消してよい。消した宣言・規則を指すコメント（SRV-51 のログでは 3844〜3846 行・4874 行など）は、実物に合わせて直すか消す
- 撮り比べるページ: SRV-51 の見本で「確か」の規則が当たったページ（43 ページ前後）と、CHAT-1211-SRV-27 の代表 13 ページ。明暗×390/1280。画素と計算済みスタイルを比べる。既知のノイズは SRV-27 のログのものと、houou/players/ の検索欄のカーソル（SRV-49 のログ）、SVG の乱数の id（SRV-50 のログ）
- style.css を変えたら style.min.css も作り直す。生成物（HTML）は変わらない見込み。マージの後の自動再生成でシート側の変更が反映されることはあるので、差分が出たら理由を書く
- #528 は SRV-50 の残りがこの指示で片付くので、残りが無ければ閉じてよい。#734 は閉じない

## 手順

1. 作業ブランチを用意する。docs/logs/CHAT-1213-SRV-51.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1213-SRV-52` を足す（`## 指示` の欄は変えない）。表A・表B の「確か」の行が実物にあるかを確かめる。未マージの work/ ブランチのうち、消す規則・宣言と同じ規則を変えているものを確かめる。
2. 決定のとおりに消し、コメントを直し、style.min.css を作り直す。前提のページを消す前と後で撮り比べる。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。消したものの一覧（規則・宣言・数）をログに全件で書く。docs/decisions の分野のファイル（SRV-51 の決定を書いたファイル）に、この指示の決定を `## 2026-12-13（CHAT-1213-SRV-52）` の節で書く。
3. 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか〈「確か」だけを消したか、「怪しい」に触れていないか〉・消した宣言が本当に効いていなかったか・コメントが実物に合うか・受け持ちの外の変更）。要修正が出たら、直さずに止まる。出なければ、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番の style.min.css が作業ブランチのものと一致することを確かめる。#734・#528 にコメントする（#528 は残りが無ければ閉じる）。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。#734・#528 のどちらかが閉じている
- 表A・表B の「確か」の行が実物に無い、または数が SRV-51 のログと食い違う（見込み: 表A 99 宣言・表B 15 規則。±0）
- 撮り比べで、既知のノイズのほかに画素か計算済みスタイルの違いが出た（マージせずに止まる）
- 未マージの work/ ブランチが、この指示で消す同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- テストが落ちた。レビューで要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（消したものの一覧、撮り比べの結果、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-52.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 878ef43e）: https://github.com/retroeater/mj-logs/tree/main/guide/878ef43e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

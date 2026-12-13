# CHAT-1213-SRV-49

- 着手日時: 2026-12-13
- 対象issue: #734・#528
- ブランチ: work/1213-srv（マージ済みのものを origin/cloudflare まで進めて使う）
- 着手時HEAD: f0f064ebb2（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：race/ の効いていない色の宣言2つを消し、race/ の外の `--mj-houou-label`（#5a6170）の字のコントラストを測る Chat-Ref: CHAT-1213-SRV-49 マージ: 判断待ちで止まる 作業ブランチ: クラウドセッションで実行する。work/1213-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 貼る時機: CHAT-1213-SRV-48 のマージの後（cloudflare に work/1213-srv の SRV-47 の直しが入っていること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-SRV-47 の判断2・3 の答え。race/ で後の規則に上書きされて効いていない色の宣言を消し、読む人の誤解の元を減らす。race/ の外で表示されうる灰色の字（`--mj-houou-label` の #5a6170）が、置かれた背景で基準の比を満たすかを測る。
決定（2026-12-13、平野さん）

* SRV-47 の判断2: 案A。race/ の効いていない宣言2つ（`.mj-race` の `--mj-race-muted: #6a7180`、`.mj-race.mj-houou-race` の `--mj-race-muted: #5a6170`）を消す。race/ を明暗×390/1280 で撮り比べ、見た目が変わらないことを確かめる
* SRV-47 の判断3: 案A。race/ の外で `--mj-houou-label`（#5a6170）が表示される箇所を、明暗×390/1280 で洗い出して測る。docs/notes/design.md「コントラストの基準」の当たる段を満たさないものだけ直す（直すときは判断待ちで止まる）
* マージはプレビューで止め、報告を見てから別の指示で出す

前提（チャット側。平野さんの決定ではない）

* 宣言の場所は SRV-47 のログでは style.css の 3285 行（`.mj-race`）と 4880 行（`.mj-race.mj-houou-race`）、上書きは 5906 行（`.mj-race:is(.mj-houou, .mj-houou-race)`）。行は動いていることがあるので、規則で探す（要確認）
* 消すのは `--mj-race-muted` の宣言の行だけ。同じ規則のほかの宣言は残す。規則が空になるなら規則ごと消してよい
* style.css を変えたら style.min.css も作り直す（いつもの手順のとおり）。生成物（HTML）は変わらない見込み
* `--mj-houou-label` を使う範囲は、SRV-47 のログでは `.mj-houou-players` の系統（players/compare.html など）。`.mj-race.mj-houou-players` では上書きされる。実際に表示される箇所は実物で確かめる（要確認）
* 洗い出しの表は全件で書く（ページ・明暗・幅・要素・字・背景・比・当たる段・満たすか）。#5a6170 が出ないページは「出ない」と1行で書けばよい

手順

1. 作業ブランチを用意し、宣言2つと上書きの規則、`--mj-houou-label` の定義と使われ方が SRV-47 のログのとおりかを確かめる。未マージの work/ ブランチのうち、style.css の race/・`.mj-houou-players` の規則を変えているものを確かめる。
2. 宣言2つを消し、style.min.css を作り直す。race/（houou/race/・ouka/race/・jwrc/race/・wrcr/race/）を消す前と後で明暗×390/1280 で撮り比べ、画素と計算済みスタイルが同じことを確かめる。`--mj-houou-label` が表示される箇所を洗い出して測る。足りないものがあれば直し、直したページを前後で撮る。`python3 -m unittest discover -s scripts/tests` と当たる JS のテストを回す。docs/decisions の分野のファイルに、この指示の決定を `## 2026-12-13（CHAT-1213-SRV-49）` の節で書く。
3. 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか・消した宣言が本当に効いていなかったか・見た目の変化が直した色だけか・受け持ちの外の変更）。要修正が出たら、直さずに止まる。作業ブランチを push し、#734・#528 に判断待ちのコメントを書く。`## 報告` の「判断が必要なこと」にマージの可否（消した宣言・測った表・直した色の有無と、直したときに平野さんに見てほしいページ）を書いて止まる。マージはしない。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。SRV-48 のマージが cloudflare に入っていない。#734・#528 のどちらかが閉じている
* 宣言2つ・上書きの規則・`--mj-houou-label` が SRV-47 のログと食い違う
* 宣言を消すと race/ の画素か計算済みスタイルが変わった（ノイズは SRV-27 のログの既知のものを除く）
* 未マージの work/ ブランチが、この指示で変える同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* レビューで要修正が出た
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（`--mj-houou-label` を測った表を全件で含める）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-49.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a7bc10a1）: https://github.com/retroeater/mj-logs/tree/main/guide/a7bc10a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

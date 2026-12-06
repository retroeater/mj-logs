# CHAT-1206-AIC-70

- 着手日時: 2026-12-06
- 対象issue: #654・#696（調べのみ。コメントしない）
- ブランチ: work/1206-aic
- 着手時HEAD: 8bbcbe846

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の選手のカードを、全ページでそろえた選手の部品（#696）と突き合わせて違いを表にする（調べだけ） Chat-Ref: CHAT-1206-AIC-70 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（調べだけ。変わるのは docs/logs と、要れば docs/decisions だけ） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1206-aic を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
PRP が選手のカード・行の形を全ページでそろえた（#696、CHAT-1206-PRP-106・108・110）。AI 検索の選手のカードは #696 では触らず、AIC で合わせるかを決めることになった。決める前に、今の AI 検索のカードと「選手の部品」の形の違いを、受け持ちの系列（押した先は AIC、見た目は TOP）に分けて事実の表にする。コード・画面・issue の本文は変えない。
決定（2026-12-06、平野さん）

* AI 検索の選手のカードは #696 では触らず、AIC の側で合わせるかを決める（PRP のチャットで）
* 合わせる・直す前に、まず違いを調べる（調べだけの指示を先に出す。AIC のチャットで）

前提（チャット側。平野さんの決定ではない）

* 合わせる形の正は docs/notes/design.md「選手の部品（写真・名前の面・行・カード）」の行。決定は docs/decisions/pros.md の 2026-12-06（CHAT-1206-PRP-106・108・110）の節、検査は `scripts/tests/test_player_parts.py`。この行の「当てるページ」の欄に「AI 検索のカード〈`workers/ask/`〉は未確認」と注記がある（直すのは合わせる・残すと決めた後の指示。この指示では直さない）
* 受け持ち: docs/notes/ask-worker.md「運用の学び」の「系列の受け持ち」の項（画面〈`assets/top_ask.js`・`assets/nav.js`〉は TOP、Worker〈`workers/ask/`〉は AIC）
* チャット側の読み（要確認）: Worker は応答の `players[{name, contest, url}]` を返すだけで、カードの描画（写真の丸・頭文字の丸・枚数・「ほか N件」）は `assets/top_ask.js` が行う（ask-worker.md の `players` の行）。押した先は、記録のある人はその大会の個人成績、5大会に記録の無い在籍者だけ pro/ の個別ページ（2026-11-30 の決定 K1）。カードは「選手×大会」で1枚。新しい押した先の順（pro/ の個別ページ → その大会の個人成績 → X → リンクなし）とは違う見込み
* 押した先を pro/ にそろえると、同じ人の複数の大会のカードが同じページを指すことになる（カードのまとめ方の論点。決めるのは後）

手順

1. 読む: design.md の「選手の部品」の行、pros.md の 2026-12-06（PRP-106・108・110）の節、`scripts/tests/test_player_parts.py` が何を検査しているか（AI 検索のカードが対象に入っているか）、`workers/ask/` で `players` を作る箇所（関数名と行番号）、`assets/top_ask.js` でカードを描く箇所（関数名と行番号）。前提の「チャット側の読み」が食い違えば、食い違いをログに書いて進める（止まらない）
2. 突き合わせの表を `## 経過` に書く。行は「部品の項目」（押した先の順・写真の大きさと形・写真が無い／読めないときの代わり・行全体のリンクと ›・名前の字の大きさ・カードの単位〈選手×大会か選手か〉・その他 design.md の行にある項目）、列は「design.md の形」「今の AI 検索のカード（コードの場所）」「違うか」「受け持ち（AIC〈Worker の url・players の作り方〉か TOP〈top_ask.js の描画〉か）」。押した先は、5大会に記録のある在籍者・記録の無い在籍者・在籍していない人（退会・他団体）・同じ名前の人の4つで、今どこへ飛ぶか（`url` の値の形）を実物のコードとテストから書く。数を書くときは名前の一覧も書く
3. 「判断が必要なこと」に、違いの行ごとに「合わせる／意図して残す違いに足す」の判断が要ることを、受け持ちの系列を添えて書く。カードの単位（選手×大会を選手1枚にまとめるか）の論点も書く。合わせる案・残す案の良し悪しはチャット側の案として分けて書いてよい。issue（#654・#696）にはコメントしない

止まる条件

* 同じ論点（AI 検索のカードを選手の部品に合わせる）の open の issue があるか、#654・#696 に TOP・PRP 系列の着手中コメントがあり同じ箇所を直している（調べは止めずに、見つけたものを報告に書く。止まるのは、すでに直す指示が進んでいて調べが無駄になるときだけ）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が `assets/top_ask.js` か `workers/ask/` の `players` を作る箇所を変えている（止まらずに、ブランチ名と変えている箇所をログに書く。調べは cloudflare の今の形で行う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-AIC-70.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d6dfc544）: https://github.com/retroeater/mj-logs/tree/main/guide/d6dfc544

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6dfc544/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6dfc544/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6dfc544/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6dfc544/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6dfc544/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6dfc544/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d6dfc544.md

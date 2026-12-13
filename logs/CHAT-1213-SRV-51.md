# CHAT-1213-SRV-51

- 着手日時: 2026-12-13
- 対象issue: #734・#528
- ブランチ: work/1213-srv（マージ済みのものを origin/cloudflare まで進めて使う）
- 着手時HEAD: 60a04723db（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：style.css 全体で、後の規則に上書きされて効いていない宣言を洗い出す（調べるだけ）
Chat-Ref: CHAT-1213-SRV-51
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
作業ブランチ: クラウドセッションで実行する。work/1213-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1213-SRV-47・49・50 のレビューのたびに、同じ型の残り（後の規則に上書きされて、どの要素にも効いていない宣言）が少しずつ見つかった。1件ずつ直すのをやめ、style.css 全体の数と場所を一度に洗い出して、消す範囲を平野さんが決められるようにする。

### 決定（2026-12-13、平野さん）

- SRV-50 の判断1・2: 案A。まず style.css 全体で、上書きされて効いていない宣言を仕組みで洗い出す（調べるだけ。この指示ではコードを変えない）。一覧を見てから、消す範囲を決める
- SRV-50 で見つかった2つ（`.mj-race.mj-houou-race` の `--mj-race-warm: #c2410c` とそれを指すコメント、`.mj-houou-players` に残る6つの変数と上のコメントの「比較ページ(players/compare.html)」）も、この洗い出しに含める

### 前提（チャット側。平野さんの決定ではない）

- 洗い出しの方法は実物に合わせて決めてよい。例: (1) 静的に、同じ要素の集まりに当たる後の規則（同じか高い詳細度）が同じ性質・変数を定め直している宣言を探す (2) 生成済みのページをブラウザで開き、宣言ごとに「その宣言が勝つ要素が1つでもあるか」を見る。どちらの方法か、見たページの範囲、方法の限界（JS が後から付けるクラス・状態〈:hover・開いた状態など〉・@media の条件で見逃す・誤る見込み）をログに書く
- 全ページを開くのが重ければ、SRV-49 と同じく最上位のフォルダごとの見本にしてよい（範囲をログに書く）。JS で付くクラスは assets/ の JS を読んで補う
- 「効いていない」の判定が怪しいもの（状態や JS のクラスで勝つかもしれないもの）は、確かなものと分けて書く
- あわせて、セレクタがどのページのどの要素にも当たらない規則（宣言でなく規則ごと使われていないもの）も、別の表で数える。JS が作る要素に当たる規則を誤って数えないよう、同じく確かなものと怪しいものを分ける
- 新サイトに移っていない古いページの規則が多く混ざっている見込み。表に「どの系統の規則か」（新サイト・番組・旧サイト・r/ など、分かる範囲で）の列を付ける

## 手順

1. 作業ブランチを用意する。#734・#528 に着手中のコメントを書く（本文・状態・ラベルは変えない）。
2. 洗い出す。結果を2つの表にして、ログに全件で書く（略さない）。
   - 表A（効いていない宣言）: 行番号・セレクタ・宣言・上書きしている規則（行番号）・系統・確かさ（確か／怪しい〈理由〉）
   - 表B（どこにも当たらない規則）: 行番号・セレクタ・宣言の数・系統・確かさ
   - それぞれの合計と、系統ごとの数
3. `## 報告` の「判断が必要なこと」に、消す範囲の案（例: 確かなものだけ・系統ごとに段を分ける）と、それぞれで見込まれる手間（撮り比べるページの数など）を書いて止まる。#734・#528 に判断待ちのコメントを書く。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。#734・#528 のどちらかが閉じている
- 洗い出しで、ログと決定のファイルのほかを変える必要が出た（変えずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（表A・表B を全件で含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-51.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a19256c4）: https://github.com/retroeater/mj-logs/tree/main/guide/a19256c4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

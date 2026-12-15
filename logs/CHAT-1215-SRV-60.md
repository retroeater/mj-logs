# CHAT-1215-SRV-60

- 着手日時: 2026-12-15
- 対象issue: #734・#528
- ブランチ: work/1215-srv（CHAT-1215-SRV-59 の続き）
- 着手時HEAD: 790a65a7ac

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1215-SRV-59 の続き（戻した1行のレビュー・描画の揺れの文言・capture.mjs の注記と起票を済ませ、cloudflare へマージする）
Chat-Ref: CHAT-1215-SRV-60
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。未マージの work/1215-srv を続けて使う（CHAT-1215-SRV-59 の削除と、この指示の直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1215-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1215-SRV-59 の判断待ち3件の答えを入れ、SRV-59 の削除（共通ナビの系統と #734 の持ち越し）と一緒に cloudflare へマージする。見た目は変えない。

### 決定（2026-12-15、平野さん）

- SRV-59 の判断1（戻した1行）: 案A。ⓘ（`.mj-houou-ask-info`）の `align-items: center` を戻した直し（93d9311374）は、その差分だけをレビューしてからマージする
- SRV-59 の判断2（ouka/players/ のグラフの線のふち）: 案A。描画の揺れとみなす。撮り比べの既知のノイズの「描画の揺れ」の条件の文言を、「同じ CSS 同士の撮り直しでも、同じ種類の描画（同じ線・同じ図）に出る画素の違い」に広げる。全要素の計算済みスタイルが同じであることは条件のまま残し、計算済みスタイルの違いが出たら止まる点は変えない
- SRV-59 の判断3（capture.mjs）: 案A。今は場面2を直さない。scripts/promo_video/saikyo/capture.mjs の場面2に「今の最強戦のページに合わない（消したクラスを指している）。次に最強戦の宣伝動画を作るときに作り直す」旨の注記を1行入れる。作り直すきっかけを issue に書く

### 前提（チャット側。平野さんの決定ではない）

- 描画の揺れの決まりは、SRV-56 で足した文書の箇所（SRV-56・57・59 のログに場所がある）を直す。SRV-59 で直した design.md の言い回し（#492 の表を付けた分）とは別の箇所
- 起票の前に、同じ論点の issue（最強戦の宣伝動画・promo_video・capture.mjs）を検索する。あればそこにコメントし、無ければ起票する（題の例:「最強戦の宣伝動画: 撮影の場面2を今のページに合わせて作り直す」。本文に、きっかけ〈次に最強戦の宣伝動画を作るとき〉と、指しているクラスが SRV-57 で消えたことを書く）
- capture.mjs の注記はコメントだけで、動きは変えない。宣伝動画の撮影は毎朝の運行に入っていない見込み（要確認。入っていて場面2で落ちるなら、注記だけでは足りないので止まる）
- レビューの扱いは SRV-55〜59 と同じ: 要修正がコメント・文書の食い違いだけなら、直して docs/notes/self-review.md「収束」の上限の内で再レビューしてよい。上限に達した時点で残る指摘がコメント・文書の食い違いだけなら、直さずに #734 に移してマージしてよい（未レビューの直しは入れない）。宣言・規則の変更が要る指摘が出たら、直さずに止まる
- 宣言・規則は変えないので、撮り比べはしない。style.min.css が SRV-59 の HEAD（93d9311374 の後）と同じことで確かめる

## 手順

1. 未マージの work/1215-srv を用意する（「作業ブランチ」の行のとおり）。docs/logs/CHAT-1215-SRV-59.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1215-SRV-60` を足す（`## 指示` の欄は変えない）。
2. 描画の揺れの文言を直す。capture.mjs に注記を入れる。同じ論点の issue を検索し、コメントか起票をする。style.min.css が変わっていないことを確かめる。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。docs/decisions の分野のファイル（SRV-52〜59 の決定を書いたファイル）に、この指示の決定を `## 2026-12-15（CHAT-1215-SRV-60）` の節で書く。
3. 93d9311374 の差分と、この指示の差分をサブエージェントにレビューさせる（docs/notes/self-review.md。観点: 戻した宣言が origin/cloudflare と同じか・ⓘの見た目に要る宣言がほかに消えていないか・文言の直しが決定のとおりか・注記と起票が決定のとおりか）。前提のとおりに扱う。マージできるときは、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージし、本番の style.min.css が作業ブランチのものと一致することを確かめる。#734・#528 にコメントする（どちらも閉じない）。`## 報告` に、次の回（残りの系統をまとめた回）に回したものを書く。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1215-srv がリモートに無い。#734・#528 のどちらかが閉じている
- 93d9311374 が work/1215-srv に無い
- capture.mjs の場面2が毎朝の運行などで実際に走っていて、注記だけでは足りない
- style.min.css が SRV-59 の HEAD と変わった
- レビューで、宣言・規則の変更が要る要修正が出た。テストが落ちた
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（レビューの結果、起票かコメントした issue の番号、#734 に移した指摘があればその一覧、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-SRV-60.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0dc2026c）: https://github.com/retroeater/mj-logs/tree/main/guide/0dc2026c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dc2bd9f7.md

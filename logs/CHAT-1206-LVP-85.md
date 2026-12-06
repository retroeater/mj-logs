# CHAT-1206-LVP-85

- 着手日時: 2026-12-06
- 対象issue: #705
- ブランチ: work/1206-lvp
- 着手時HEAD: c5dd77a37d

## 指示

【Claude作成】Claude Code 向け指示：#705 の続き（候補が出ている間は0件の文を出さない・照合の規則 mjSearch を別のファイルに分ける）を直し、機械的な確かめが通ればマージして #705 を閉じる
Chat-Ref: CHAT-1206-LVP-85
マージ: 承認済み（チャットで）。ただし下の「止まる条件」の機械的な確かめが1つでも通らなければ、マージせずに判断待ちで止まる（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の例外 #372）
貼る時機: CHAT-1206-LVP-84 の判断待ちの後（work/1206-lvp に CHAT-1206-LVP-84 のログがあり、`## 報告` の状態が「判断待ち」。満たされなければ何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1206-lvp を続けて使う（CHAT-1206-LVP-84 の候補の実装の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成物は docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1206-LVP-84（判断待ち）の「判断が必要なこと」への回答。#705 の候補の実装を直して cloudflare にマージし、#705 を閉じる。

### 決定（2026-12-06、平野さん）
- 人名の候補が出ている間は、全文検索の「該当する対局はありません」を出さない（候補が閉じれば今までどおり出す）
- 候補を選んだ後に欄から離れる動き（スマホでキーボードを閉じる）は今のまま
- 照合の規則 `mjSearch` を `assets/league.js` から別のファイルに分け、live/ のトップは league.js を読まずにそのファイルだけを読む。league.js・`assets/pro.js` ほか mjSearch を使うページもそのファイルを読む（規則は1か所のまま）
- LVP-84 の仮置きの細部（`## 経過` の「仮置きにした細部」の表）は、上の0件の文のほかは今のまま
- マージは、下の「止まる条件」の機械的な確かめがすべて通ればしてよい（ほかの問いと分けて認めた）

### 前提（チャット側。平野さんの決定ではない）
- 平野さんが 2026-12-06 にプレビュー（LVP-84 の版）で日本語入力の「なつめ」を確かめ、スクリーンショットを2枚送った: 1枚目は候補（対局者 夏目一花 10件／対局者 夏目翠 5件）の下に「該当する対局はありません」が出た状態、2枚目は Enter の後に候補が閉じ、全文検索の「該当する対局はありません」だけが残った状態（変換の確定で候補が選ばれ、ページが移ることは無かった）。画面の文字の形から PC の Chrome（Windows の日本語入力）と見ている。iPhone の Safari の変換中の Enter は、引き続き実機で確かめていない（「未確認の項目」に残してよい）
- チャット側が Chrome でプレビューを開き（広い画面）、「二階堂」で4行（亜樹・瑠美 × 対局者／実況・解説、51・7・61・4件）が見本どおりの形で出ることを見た
- **キャッシュの移り変わりの注意（チャット側の見立て。要確認）**: 古い league.js（mjSearch を `const` で宣言している版）がブラウザに残っている人が、新しい HTML（分けたファイルと league.js の両方を読む）を開くと、同じ名前の `const` を2つのスクリプトが宣言して、後から読んだ方が SyntaxError で止まるおそれがある（houou/・pro/ ほかの検索が動かなくなる）。`_headers` で非 vendor の assets/ のキャッシュの期間を確かめ、古い league.js が残っていても壊れない形にする（例: 分けたファイルの側を、既に定義されていれば上書きしない形にする、など。形は Code が選び、確かめた方法をログに書く）
- LVP-84 の2回目のレビューで #705 に移した提案（`show()` のコメント「（閉じる処理は先に済んでいる）」が合わない場合がある）も、この指示でコメントを直す
- mjSearch を使うのは league.js の候補・`assets/pro.js`（表の絞り込み・比較ページの候補）・`assets/live.js`。league.js を読む生成は `scripts/generate_houou_pages.py`・`generate_pro_pages.py`・`generate_saikyo_pages.py`・`scripts/lib/results.py`（チャット側の grep。洗い出しは Code が `git grep` で行う）

## 手順
1. **着手前の確かめと前のログ**: #705 が open で、ほかのセッションの着手中のコメントが無いことを確かめる（LVP-84 の着手中のコメントは自分の系列）。LVP-84 のログの `## 報告` の「状態:」の行の末尾に ` / 続き: CHAT-1206-LVP-85` を足す。`git branch -r --no-merged origin/cloudflare` の各ブランチで、`assets/league.js`・`assets/pro.js`・`assets/live.js`・league.js を読む生成と重なる変更が無いかを見てログに書く
2. **直し・再生成・機械的な確かめ**: 決定の2点と `show()` のコメントを直す。mjSearch を分けたファイルを読むページを `git grep 'league.js'`・`git grep mjSearch` で洗い出してログに列挙し、関係するページをすべて再生成してコミットする。**その後で** `python3 -m unittest discover -s scripts/tests` と node のテストの全件を流す。作業ブランチのプレビューを headless Chrome の 360px と 375px で開き（UA に `mj-internal`）、下の止まる条件の確かめを行う。最終報告の前に docs/notes/self-review.md のとおりサブエージェントにレビューさせる
3. **マージ・本番の確かめ・#705・記録**: 止まる条件に1つも当たらなければ、CLAUDE.md「ブランチ運用」のとおりマージする。本番（`?v=<未使用の値>` 付き、UA に `mj-internal`）で、(a)(b)(e) を繰り返す。本番の反映が15分で確かめられなければ「未確認の項目」に回して完了にし、#705 は閉じない。問題が無ければ、#705 に決定と確かめた結果（ログの手順3の節を引用）をコメントして閉じる（残るものがあれば起票してから）。LVP-84・LVP-85 の決定を docs/decisions/live.md に足し、docs/notes/live-page-design.md・docs/notes/pro-pages.md・docs/notes/houou-top.md ほかの、mjSearch の置き場所を書いた記述を直す

## 止まる条件
- #705 が closed、またはほかのセッションの着手中のコメントがある
- 前提の実物の記述が食い違い、決定の形で作れない。**決定に無い形を選ぶ必要が出たら、マージせずに止まる**
- 未マージの work/ ブランチが上のファイルの同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 新しい依存（パッケージ・外部の読み込み）が要る
- 機械的な確かめ（マージの条件。1つでも外れたらマージせずに判断待ちで止まり、外れた点を表で書く）:
  - (a) live/ のトップで、候補が出ている間は「該当する対局はありません」が出ない（「なつめ」「natsume」）。候補を閉じた後（Enter・Escape）と、候補の出ない語（「多井」で行がある、行も候補も無い語）では、今までどおり行または0件の文が出る
  - (b) LVP-84 の機械的な確かめの16人で、候補の件数と選んだ先の `?player=`／`?staff=` の行の数と data の数が一致（食い違い 0）。上下キー・Enter（選んだとき・選ばないとき）・Escape の動きが LVP-84 のキーの表と同じ
  - (c) live/ のトップが league.js を読まない。mjSearch を使うすべてのページが、分けたファイルを league.js・pro.js・live.js より先に読む（生成済みのファイルで機械的に数える）
  - (d) `scripts/tests/test_search_match.py` を含むテストの全件と node のテストの全件の成功を、生成物をコミットした後に流した結果で確かめた
  - (e) プレビューで、pro/ のトップの検索（候補と表の絞り込み）・pro/ の比較ページの候補・houou/players/ の検索・saikyo/ の mjSearch を使う欄で、代表の語（漢字・読み・ローマ字・旧名を1つずつ）の結果が、直す前（本番）と同じ。コンソールのエラーが無い（Cloudflare Web Analytics の読み込みの失敗は除く）
  - (f) 古い league.js（直す前の版）を読み込ませた状態で新しいページを開いても、SyntaxError が出ず検索が動く（確かめ方は Code が選び、ログに書く）
  - (g) live/ のトップの 360px・375px で横スクロールが無い
  - (h) 生成物の差分が、スクリプトの読み込みの行（と再生成で入るシートの変化）で説明できる。説明できない種類の差分が出たら、想定外の行をすべて書いて止まる（docs/notes/chat-routines.md「生成物を含む変更の止まる条件」）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから再生成する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- マージ後の check-run の失敗は、今回の変更による失敗なら止まり、無関係な失敗なら原因を報告に書いて残りの手順を進めてよい。全ページの再生成やマージ後の再生成を待つときは、同じセッションで合計45分まで待ってよい
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。機械的な確かめ (a)〜(h) の結果を表で `## 経過` に書く。iPhone の Safari の変換中の Enter は、確かめられなければ「未確認の項目」に書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-LVP-85.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1206-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1206-lvp/docs/logs/CHAT-1206-LVP-85.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-lvp
- 確認用URL: なし
- マージ: 未
- issue: #705
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b3d4d1e6）: https://github.com/retroeater/mj-logs/tree/main/guide/b3d4d1e6

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b64af965.md

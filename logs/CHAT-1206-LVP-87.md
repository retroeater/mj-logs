# CHAT-1206-LVP-87

- 着手日時: 2026-12-06
- 対象issue: #715
- ブランチ: work/1206-lvp
- 着手時HEAD: 42be9bfbbc

## 指示

【Claude作成】Claude Code 向け指示：#715 live/ の検索の候補の0件の文の書き直しの往復と、LoadOrderTest の正規表現を直し、機械的な確かめが通ればマージして #715 を閉じる
Chat-Ref: CHAT-1206-LVP-87
マージ: 承認済み（チャットで）。ただし下の「止まる条件」の機械的な確かめが1つでも通らなければ、マージせずに判断待ちで止まる（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の例外 #372）
貼る時機: CHAT-1206-LVP-85 のマージの後（`git log origin/cloudflare --grep='CHAT-1206-LVP-85'` にコミットがあること。満たされなければ何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1206-lvp を続けて使う（未マージなのは LVP-85 の最終ログのコミット 42be9bfbbc〈docs/logs のみ〉だけの見込み。それ以外の未マージのコミットがあれば止まる）。`git checkout -b work/1206-lvp origin/work/1206-lvp` で作り、`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら `git merge origin/cloudflare` で取り込む（rebase しない。手順は docs/notes/cloud-sessions.md「作業ブランチの用意」の「未マージの作業を続ける」）。リモートに無ければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1206-LVP-86 は、作業ブランチの判定（未マージの最終ログが残っていた）で着手前に止まったため欠番にし、この指示で出し直す（平野さんの決定 2026-12-06: 案1 未マージのまま続ける）。中身は LVP-86 と同じ。
CHAT-1206-LVP-85 の最後のレビューの提案で起票した #715 の2点を直し、#715 を閉じる。見た目と動き（候補・絞り込み・0件の文の出る条件）は変えない。

### 決定（2026-12-06、平野さん）
- #715 の2点（0件の文の書き直しの往復、`LoadOrderTest.TAG` の正規表現）を今直す
- マージは、下の「止まる条件」の機械的な確かめがすべて通ればしてよい（ほかの問いと分けて認めた）

### 前提（チャット側。平野さんの決定ではない）
- 中身は #715 の本文による（チャット側が REST で読んだ。2026-12-06）: (1) `assets/live.js` の `bindSuggest` で、`show()` が先頭の `close()` → `syncCount()` で0件の文を書き、直後に消す往復が1文字ごとに起きる（role="status" の中身が2回変わり、支援技術によっては読み上げる）。`choose()` も `close()` → `render()` の順で同じ往復がある。候補が出ていた語を消して全文検索で当たる語を貼ると、debounce の 120ms の間だけ古い0件の文が見える (2) `scripts/tests/test_search_match.py` の `LoadOrderTest.TAG` の `\bsrc=` が `data-src=` にも一致し、単引用符・クエリ付きの src を拾わない
- 直し方は #715 の「直し方の例」を参考に Code が選んでよい（例: `close()` を「枠を閉じる」と「文を合わせる」に分け、`show()` の最後で1回だけ `syncCount()`。`choose()` は `render()` を先に。正規表現は `\ssrc=`・単引用符・クエリを受ける）
- 0件の文の出る条件は LVP-85 の決定のまま（候補が出ている間は出さない。候補を閉じた後・候補の出ない語では今までどおり）

## 手順
1. **着手前の確かめ**: #715 が open で、ほかのセッションの着手中のコメントが無いことを確かめ、着手中をコメントする。`git branch -r --no-merged origin/cloudflare` の各ブランチで `assets/live.js`・`scripts/tests/test_search_match.py` と重なる変更が無いかを見てログに書く
2. **直し・確かめ**: 2点を直す。(1) は node のテスト（`scripts/tests/js/`）に、1回の入力・候補の選択で role="status" の中身が何回変わるかの検査を残す（直す前のコードで落ちることを先に確かめる）。(2) は直す前と後の正規表現で、全 HTML の判定に効くページの数と一覧が同じことを確かめ、`data-src=`・単引用符・クエリ付きの見本の検査を足す。生成物が変わらないことを確かめる（変わるなら再生成してコミットし、その後で）。`python3 -m unittest discover -s scripts/tests` と node のテストの全件を流す。作業ブランチのプレビューを headless Chrome の 360px で開き（UA に `mj-internal`）、下の止まる条件の確かめを行う。最終報告の前に docs/notes/self-review.md のとおりサブエージェントにレビューさせる
3. **マージ・本番の確かめ・#715・記録**: 止まる条件に1つも当たらなければ、CLAUDE.md「ブランチ運用」のとおりマージする。本番（`?v=<未使用の値>` 付き、UA に `mj-internal`）で (a)(b) を繰り返す。本番の反映が15分で確かめられなければ「未確認の項目」に回して完了にし、#715 は閉じない。問題が無ければ #715 に確かめた結果（ログの手順3の節を引用）をコメントして閉じる。docs/decisions/live.md に決定の節を足し、docs/notes/live-page-design.md の該当の記述があれば直す

## 止まる条件
- #715 が closed、またはほかのセッションの着手中のコメントがある
- #715 の本文の記述と実物が食い違い、直す形を決め直す必要がある。**決定・前提に無い形（0件の文の出る条件・候補の動きを変えるなど）を選ぶ必要が出たら、マージせずに止まる**
- 未マージの work/ ブランチが上のファイルの同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 機械的な確かめ（マージの条件。1つでも外れたらマージせずに判断待ちで止まり、外れた点を表で書く）:
  - (a) プレビューの live/ のトップで、「natsume」を1文字ずつ打つ間・候補を選ぶとき・Enter・Escape のそれぞれで、role="status" の中身の変わる回数が1回以下（MutationObserver などで数える）。0件の文が出るか出ないかの結果は、LVP-85 の (a) と同じ
  - (b) 候補が出ていた語を消して全文検索で当たる語（例「十段戦」）を貼ったとき、0件の文が一度も出ない
  - (c) LVP-84 の機械的な確かめの16人で、候補の件数と選んだ先の行の数と data の数が一致（食い違い 0）。上下キー・Enter・Escape の動きが LVP-84 のキーの表と同じ
  - (d) 正規表現の直しの前と後で、全 HTML の判定に効くページの数と一覧が同じ（LVP-85 の時点で 1,156）
  - (e) テストの全件と node のテストの全件が成功（生成物を作り直したときは、コミットした後に流した結果）
  - (f) 生成物の差分が無い（あれば、説明できない種類をすべて書いて止まる）
- マージ後の check-run の失敗は、今回の変更による失敗なら止まり、無関係な失敗なら原因を報告に書いて残りの手順を進めてよい
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。機械的な確かめ (a)〜(f) の結果を表で `## 経過` に書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-LVP-87.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1206-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1206-lvp/docs/logs/CHAT-1206-LVP-87.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-lvp
- 確認用URL: なし
- マージ: 未
- issue: #715
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 26c68673）: https://github.com/retroeater/mj-logs/tree/main/guide/26c68673

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/26c68673/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/26c68673/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/26c68673/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/26c68673/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/26c68673/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/26c68673/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b64af965.md

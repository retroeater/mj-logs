# CHAT-1211-SRV-36

- 着手日時: 2026-12-11
- 対象issue: #734
- ブランチ: work/1211-srv
- 着手時HEAD: ccaa0bf0b6（work/1211-srv 52185ba5b9 に origin/cloudflare afa933401d を merge）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1211-SRV-35 の続き（P1 のテストと選んだ行の灰色の字を直し、差分のレビューを受けてマージする）
Chat-Ref: CHAT-1211-SRV-36
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。未マージの work/1211-srv を続けて使う（CHAT-1211-SRV-35 の候補の見た目と P1 のテストを直してマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1211-SRV-35 のレビューで出た要修正を、平野さんの答えのとおりに直す。差分だけをもう一度レビューさせ、要修正が無ければ cloudflare へマージする。候補の見た目はこれで本番に入る。

### 決定（2026-12-11、平野さん）

- SRV-35 のプレビューを iPhone で見て、マージしてよい（「よい」）
- SRV-35 の判断1（P1 のテストの直し方）: 案A。`body` を要素名だけに当てる（`.mj-houou-card-body` を許す一覧に足すか、節の印で絞る）。`leaks()` を、セレクタのすべてのクラスが外に出るときだけ数える形にする。許す一覧の誤った1件（`.mj-houou-suggest-item.is-recent:has(.mj-houou-recent-badge)`）を外す。テストの上限を `簡略化:` で1行残す。宣言を固定する案B は採らない
- SRV-35 の判断2（選んだ行の灰色の字）: 案A。↑↓・hover で選んだ行の灰色の字だけ、本文の色（`--mj-n-text`）に上げる。地を薄くする案B は採らない。足したコメント「地を濃くすると 7:1 を割るため地は変えない」は事実と合う書き方に直す

### 前提（チャット側。平野さんの決定ではない）

- チャット側の判断: SRV-35 の判断4（saikyo/vs でひらがな「かつまた」の候補が0件）は、CHAT-1211-SRV-32 の (b)8「saikyo/vs が読みで探せない」と同じ件。平野さんの決定（2026-12-11）で、動いているチャットの無い系列（最強戦・動画の一覧・log/）の分は SRV が直すので、後の SRV の指示で扱う。#752 には入れない
- チャット側の判断: SRV-35 の判断3 は、平野さんがプレビューを見て「よい」と答えたことで済んだ。判断5 は、この指示がその続き
- レビューの提案6（docs/decisions の「直したもの」に style.css の3つの規則が無い）は、この指示で書き足す
- 選んだ行の字の色は、動画の系統（6.17）と r/（5.95）でも割っていた（SRV-35 のレビュー）。それぞれの本文の色に上げ、明暗で 7:1 以上になるかを測ってログに書く

## 手順

1. 未マージの work/1211-srv を用意する（「作業ブランチ」の行のとおり）。docs/logs/CHAT-1211-SRV-35.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1211-SRV-36` を足す（`## 指示` の欄は変えない）。
2. 決定のとおりに、P1 のテスト・許す一覧・選んだ行の灰色の字・コメントを直し、`style.min.css` を書き直す。docs/decisions の SRV-35 の節に、style.css で直した3つの規則を書き足し、この指示の決定を `## 2026-12-11（CHAT-1211-SRV-36）` の節で書く。`python3 -m unittest discover -s scripts/tests` を回す。
3. 確かめる: (a) 選んだ行の灰色の字のコントラストを、新サイト・動画の系統・r/ の明暗で測った表 (b) 候補を出すページのうち、選んだ行が出る3ページ（live/・houou/players/・pro/）を明暗×390 で撮り、SRV-35 のプレビューと並べる (c) 候補を出さないページで、画面・印刷・計算済みスタイルが SRV-35 の確かめと同じ（代表13ページ×明暗×390/1280 と印刷8ページ。ノイズは SRV-27 のログの既知のもの）(d) SRV-35 からの差分だけをサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか・テストが今回の事故〈限定の無い上書き〉を見つけられるか・コントラスト）。すべて満たしたら、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージし、本番で `/live/` の候補の枠に枠線か影が付いていることを確かめる。#734 に、候補の見た目を直したことをコメントする。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1211-srv がリモートに無い
- (a) で、どこかの明暗で 7:1 を割る
- (b)(c) で、ノイズ以外の違いが出た。(d) で要修正が出た（直さずに止まる）
- 未マージの work/ ブランチが style.css の同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（(a) の表、テストの許す一覧の変更、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-36.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj afa93340）: https://github.com/retroeater/mj-logs/tree/main/guide/afa93340

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c6f543a3.md

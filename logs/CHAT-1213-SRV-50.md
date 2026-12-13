# CHAT-1213-SRV-50

- 着手日時: 2026-12-13
- 対象issue: #734・#528
- ブランチ: work/1213-srv（CHAT-1213-SRV-49 の続き）
- 着手時HEAD: 01ba581aff（origin/work/1213-srv）。origin/cloudflare を merge で取り込んで 87375aae8a

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1213-SRV-49 の続き（`--mj-houou-label` の効いていない宣言とコメント2つを直し、cloudflare へマージする）
Chat-Ref: CHAT-1213-SRV-50
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。未マージの work/1213-srv を続けて使う（CHAT-1213-SRV-49 の宣言の削除と、この指示の直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1213-SRV-49 で見つかった同じ型の残り（効いていない `--mj-houou-label` の宣言と、実物と食い違うコメント2つ）を直し、SRV-49 の宣言の削除と一緒に cloudflare へマージする。見た目は変えない。

### 決定（2026-12-13、平野さん）

- SRV-49 の判断1〜3: 案A。次の3つを足してからマージする
  - style.css の `.mj-houou-players { --mj-houou-label: #5a6170; }` の宣言を消す（5ページとも `.mj-race.mj-houou-players` に上書きされて効いていない）
  - その上のコメント「ラベルは #5a6170(白地 6.3:1。R-02 の値)」を実物に合わせて直す（実際の色は `--mj-n-muted` で、明 #555555・暗 #aeaeb2）
  - `.mj-race.mj-houou-race` の上のコメント「点検の指摘(R-01・R-02 の色、…)」を、R-02 の宣言を消した後の中身（R-01 の `--mj-race-warm` だけ）に合わせて直す
- players/ の5ページを明暗×390/1280 で撮り比べ、画素と計算済みスタイルが同じときだけマージする

### 前提（チャット側。平野さんの決定ではない）

- 宣言を消して規則が空になるなら、規則ごと消してよい。コメントの言い方は実物に合わせて決めてよい
- 撮り比べの既知のノイズ: houou/players/ の検索欄のカーソル（390 で (33,152)-(45,167)、1280 で (473,152)-(485,167) の 12×15px。SRV-49 のログ）と、SRV-27 のログの既知のもの
- style.css を変えたら style.min.css も作り直す。生成物（HTML）は変わらない見込み。マージの後の自動再生成でシート側の変更が反映されることはあるので、差分が出たら理由を書く
- この直しで #528 の提案3件（と、その後に見つかった残り）はすべて片付く見込み。残りが無ければ #528 は閉じてよい

## 手順

1. 未マージの work/1213-srv を用意する（「作業ブランチ」の行のとおり）。docs/logs/CHAT-1213-SRV-49.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1213-SRV-50` を足す（`## 指示` の欄は変えない）。宣言1つとコメント2つが SRV-49 のログのとおりかを確かめる。
2. 決定のとおりに直し、style.min.css を作り直す。players/ の5ページ（houou・ouka・jwrc・wrcr・saikyo）を、直す前（SRV-49 の HEAD）と後で明暗×390/1280 で撮り比べ、画素と計算済みスタイルが同じことを確かめる（選手を出した画面も含める。SRV-49 の撮り方のとおり）。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。docs/decisions の分野のファイル（SRV-49 の決定を書いたファイル）に、この指示の決定を `## 2026-12-13（CHAT-1213-SRV-50）` の節で書く。
3. SRV-49 からの差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md）。要修正が出たら、直さずに止まる。出なければ、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。#734・#528 にコメントする（#528 は残りが無ければ閉じる。#734 は閉じない）。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1213-srv がリモートに無い。#734・#528 のどちらかが閉じている
- 宣言・コメントが SRV-49 のログと食い違う
- 撮り比べで、既知のノイズのほかに画素か計算済みスタイルの違いが出た（マージせずに止まる）
- 取り込んだ後のテストが落ちた
- レビューで要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（撮り比べの結果、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-50.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9628bde1）: https://github.com/retroeater/mj-logs/tree/main/guide/9628bde1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

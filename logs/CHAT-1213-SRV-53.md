# CHAT-1213-SRV-53

- 着手日時: 2026-12-13
- 対象issue: #734・#528
- ブランチ: work/1213-srv（未マージのものを続けて使い、origin/cloudflare を merge で取り込んだ）
- 着手時HEAD: 38d14156a4（78197ff0ac に origin/cloudflare fa4576149f を取り込んだもの）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1213-SRV-52 の続き（消した宣言を前提にしたコメントを直し、cloudflare へマージする）
Chat-Ref: CHAT-1213-SRV-53
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。未マージの work/1213-srv を続けて使う（CHAT-1213-SRV-52 の削除〈23a7a50ebb ほか〉と、この指示の直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1213-SRV-52 の自己レビューで出た要修正（消した宣言を前提にしたままのコメント5か所）と提案2つを直し、SRV-52 の削除と一緒に cloudflare へマージする。見た目は変えない。

### 決定（2026-12-13、平野さん）

- SRV-52 の判断（要修正）: 案A。要修正の5か所（style.css の「.mj-table既定の56px」「ホバーは .mj-table と同じ #d6e9f8」、`.mj-race-title` の「中央寄せ…同じ大きさ」、`place-items: normal` の「上の節の中央寄せを外す」、「上の節の flex」）と、提案の2つ（「期: 大きな数字」「字は期の数字と同じ大きさ」、`.mj-houou-players` の `--mj-houou-*` の注記）のコメントを実物に合わせて直す。差分だけを再レビューしてからマージする。`place-items: normal` の宣言は消さずに残す（コメントだけ直す）
- SRV-52 の判断（#528）: 案A。閉じない。マージの後も開けておく
- SRV-52 の判断（読まれなくなった :root の変数 `--bs-font-sans-serif`・`--bs-body-font-family`・`--bs-border-width`）: 案A。この指示では残し、「怪しい」の洗い出しのときに一緒に扱う
- SRV-52 の判断（撮り比べ）: 案A。3本を並列で撮ったときだけ出た数画素の違いは、ノイズとみなす

### 前提（チャット側。平野さんの決定ではない）

- 行番号は SRV-52 のログのもの。動いていることがあるので、コメントの文で探す
- コメントだけの直しなので、style.min.css は変わらない見込み（コメントを落として作る場合）。変わったら作り直し、理由を書く
- チャット側の判断: 念のため、マージの前の最後の撮り比べ（origin/cloudflare と HEAD）を、並列なしで1本ずつ撮る。ページは SRV-52 と同じ。既知のノイズは SRV-52 の指示の前提のとおり
- レビューの再実行は docs/notes/self-review.md「収束」の上限の内で行う。上限を超えたら止まる

## 手順

1. 未マージの work/1213-srv を用意する（「作業ブランチ」の行のとおり）。docs/logs/CHAT-1213-SRV-52.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1213-SRV-53` を足す（`## 指示` の欄は変えない）。直す7か所のコメントが実物にあることを確かめる。
2. 決定のとおりにコメントを直す。style.min.css を作り直す必要があるかを確かめる。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。並列なしの撮り比べ（前提のとおり）を行う。docs/decisions の分野のファイル（SRV-52 の決定を書いたファイル）に、この指示の決定を `## 2026-12-13（CHAT-1213-SRV-53）` の節で書く。
3. SRV-52 からの差分だけをサブエージェントに再レビューさせる（docs/notes/self-review.md。観点: 直したコメントが実物に合うか・SRV-52 のレビューの要修正が残っていないか・コメントのほかを変えていないか）。要修正が出たら、直さずに止まる。出なければ、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番の style.min.css が作業ブランチのものと一致することを確かめる。#734・#528 にコメントする（どちらも閉じない）。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1213-srv がリモートに無い。#734・#528 のどちらかが閉じている
- 直す7か所のコメントが実物に無い
- 直しで、コメントのほか（宣言・規則）を変える必要が出た
- 並列なしの撮り比べで、既知のノイズのほかに画素か計算済みスタイルの違いが出た（マージせずに止まる）
- テストが落ちた。レビューで要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直したコメントの一覧、撮り比べの結果、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-53.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fa457614）: https://github.com/retroeater/mj-logs/tree/main/guide/fa457614

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

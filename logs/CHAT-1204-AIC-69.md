# CHAT-1204-AIC-69

- 着手日時: 2026-12-04
- 対象issue: #654
- ブランチ: work/1204-aic
- 着手時HEAD: 9117fc094

## 指示

【Claude作成】Claude Code 向け指示：トップの AI 検索で選手のカードが出ないことがある件（PRP-53 の所見 F-33）を #654 に記録し、TOP 系列に回す Chat-Ref: CHAT-1204-AIC-69 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（変わるのは docs/logs・docs/decisions だけ） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-aic を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-aic origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1203-PRP-53 のレビューの所見 F-33（トップの AI 検索で、写真の索引を待つ時間に上限が無く、読み込みが止まると選手のカードが出ない）を、PRP から AIC が受け取った。`assets/top_ask.js` は TOP 系列の受け持ちなので、AIC は直さずに #654 に記録し、TOP 系列へ回す。コードは変えない。
決定（2026-12-04、平野さん）

* PRP では直さず、AIC に回す（PRP のチャットで）
* AIC でも直さない。#654 に所見を記録し、TOP 系列（`assets/top_ask.js` の受け持ち）に回して TOP が直す（AIC のチャットで）
* 直すかどうか、どちらの直し方にするか、いつ直すかは TOP 系列が決める

前提（チャット側。平野さんの決定ではない）

* 受け持ちの決まりは docs/notes/ask-worker.md「運用の学び」の「系列の受け持ち」の項（画面は TOP、Worker は AIC。AIC は #654 にコメントして TOP に回す、AIC-30・40 の形）
* F-33 の正は CHAT-1203-PRP-53 のログの所見の表の F-33 の行（`assets/top_ask.js:126-137・233`、`loadPhotos`・`showCards`。行番号はレビューの時点のもの）
* AIC から添える直し方の案（チャット側の案）: 先に頭文字でカードを出し、写真が届いたら替える（今ある `簡略化:` のコメントに書かれた次の一手）。待つ秒数を決めなくてよく、止まったときと遅れたときが同じ動きで済むため。もう一つの案（数秒で打ち切り、写真無しのカードを出す）も並べて書く
* #707（入力中に選手名の候補を出す、AIC が持つ。作るのは pro/ の公開の後）も `assets/top_ask.js` を変えるので、TOP 系列の直しと重なりうる

手順

1. #654 の状態と、#654 の最近のコメント（AIC-30・40 の形のコメント）を読む。`assets/top_ask.js` の今の `loadPhotos`・`showCards` と `簡略化:` のコメントを読み、F-33 の記述（待つ時間に上限が無い）が今の cloudflare でも当たるかを確かめる。当たらなければ（すでに直っている等）コメントせずに止まる。F-33 を扱う open の issue・TOP 系列の着手中コメントがあれば止まる
2. #654 にコメントを足す: F-33 の中身（PRP-53 のログの F-33 の行から引用し、今の行番号を添える）、上の決定（日付と平野さんの決定であること）、AIC からの直し方の案2つ（チャット側の案と明記し、推奨の理由を添える）、#707 と重なりうること。本文・状態・ラベルは変えない
3. docs/decisions/operations.md の末尾に、この決定を追記する（追記先の今の内容を読み、同じ趣旨の記述があれば置き換え・拡張してよい。矛盾があれば止まる）

止まる条件

* F-33 が今の cloudflare で当たらない
* F-33 を扱う open の issue がある、または #654 に TOP 系列の着手中コメントがあり同じ箇所を直している
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が docs/decisions/operations.md の末尾を変えている（両方が両立する追記どうしの衝突は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる）。`assets/top_ask.js` を変えている未マージのブランチがあれば、止まらずにブランチ名をログと #654 のコメントに書く
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（#654 のコメントの URL を書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-AIC-69.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 783c5ec9）: https://github.com/retroeater/mj-logs/tree/main/guide/783c5ec9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/23d19364.md

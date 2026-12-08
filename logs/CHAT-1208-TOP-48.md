# CHAT-1208-TOP-48

- 着手日時: 2026-12-08
- 対象issue: #726・#101
- ブランチ: work/1208-top
- 着手時HEAD: ca790802bb

## 指示

【Claude作成】Claude Code 向け指示：log/ の AI 検索から `context: "log"` で問い、入力欄の例を log/ 向けにする（#726 の段階A の画面、#101） Chat-Ref: CHAT-1208-TOP-48 マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない。TOP-47 でマージ済みの見込みなので origin/cloudflare から作り直す） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。 CHAT-1208-TOP-47 のログの `## 報告` の「判断が必要なこと」の1つ目（今日も次回もいない日の扱い）を「回答済み（2026-12-08、平野さん: 面ごと隠す。今の形のまま）」に直す（状態は「完了」のまま）。

目的
log/ のページの AI 検索の問いを、log/ の問い（`context: "log"`）として Worker に送り、入力欄の例を log/ 向けにする。Worker の側（AIC 系列、CHAT-1208-AIC-93）は本番に入っていて、画面が送るまで来訪者の問いは log/ の答えに流れない。
決定

* 2026-12-08、平野さん（AIC 系列のチャットで。TOP 系列に依頼された）:
   * 入口は E1: log/ のページの AI 検索だけが log/ の問いとして答える（`context: "log"`）。ほかのページの問いで log/ を見分けて答える形（E2）は今はしない。log/ の中に専用の欄は置かない
   * log/ の入力欄の例は「例：ラーメンの店は？」
   * 実装は2本に分け、先に Worker とデータ（AIC、済）、後で画面（TOP、この指示）
   * 現在地からの近さ（「ここから近いラーメンの店は？」）は今回は入れない（段階A の Worker は現在地を受けない。入れるかは AIC 系列で後で決める）
* 2026-12-08、平野さん（TOP 系列のチャットで）: 道場部ゲストで今日も次回もいない日は、面ごと隠す（TOP-47 の今の形のまま。TOP-47 のログの「判断が必要なこと」への回答）

前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

* チャット側が cloudflare（ca790802bb）で読んだ: `assets/nav.js` の `ASK_CONTEXTS`（19行目付近）は `{ '/houou/': 'houou', '/ouka/': 'ouka', '/jwrc/': 'jwrc', '/wrcr/': 'wrcr', '/saikyo/': 'saikyo' }` で `/log/` が無い。入力欄の例は `ASK_PLACEHOLDERS`（30行目付近）と既定の `ASK_PLACEHOLDER`。`askContext()`（78行目付近）が pathname の先頭で当てる
* 直し方の案（CHAT-1208-AIC-87 のログ「(d) 画面」の E1）: `ASK_CONTEXTS` に `'/log/': 'log'`、`ASK_PLACEHOLDERS` に `log: '例：ラーメンの店は？'` を足す。`scripts/tests/js/` の nav の検査に log/ の文脈と例を足す
* Worker の答え（AIC のログ CHAT-1208-AIC-87・93）: log/ の問いの答えは `contests: []`・`players: []` で、出典は `sources` の `{label, href}`（log/ の URL）。今の `assets/top_ask.js` の表示のまま出る見込み（AIC は画面で確かめていない）。出典のリンクや「ほか」の表示などで直しが要るとわかったら、直さずにログに書いて止まる
* Worker・`workers/ask/` は AIC 系列の担当。変えない
* 未マージの work/ ブランチで `assets/nav.js`・`assets/top_ask.js` を変えているもの（AIC の #707 など）を一覧にする

手順

1. 上の前提を実物で確かめ、`## 経過` に書く。#101・#726 に着手中コメント
2. 直し、検査を足す（log/ で `context` が `log`・例が「例：ラーメンの店は？」、ほかのページは今のまま）。修正前のコードでは新しい検査が落ちることを先に確かめる。上の決定を `docs/decisions/top.md` に足す（AIC 系列の決定は AIC が書いた分と重ねない。参照でよい）。docs/notes の該当の記述（ask-worker.md の画面の文脈の表など、あれば）を直す
3. 自己レビュー（docs/notes/self-review.md）。画面の確かめ: ブランチ名の別名 URL の `/log/` で AI 検索の欄を開き、例が出ること、問いを1つ（「ラーメンの店は？」）送って、送った本文に `context: "log"` が入り、答えと出典が表示されること（UA に `mj-internal`。Worker がプレビューの origin を受けないときは、送った本文の確かめまでにして、そのことをログに書く）。ほかのページ（`/houou/`・`/pro/`）の例が今のままであること。390px と 1280px。cloudflare との差分の一覧をログに書いて止まる

止まる条件

* `assets/nav.js` の実物が上の前提と違う、または log/ で AI 検索の欄が出ない
* log/ の答えの表示に `assets/top_ask.js` の直しが要る（直さずに書いて止まる）
* Worker（`workers/ask/`）を変える必要が出た
* 未マージの work/ ブランチが `assets/nav.js` の `ASK_CONTEXTS`・`ASK_PLACEHOLDERS`・`askContext()` を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* #101・#726 に他セッションの着手中コメントがある

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-TOP-48.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1208-top
- ログ: https://github.com/retroeater/mj/blob/work/1208-top/docs/logs/CHAT-1208-TOP-48.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-top
- 確認用URL: なし
- マージ: 未
- issue: #726・#101
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 59e92999）: https://github.com/retroeater/mj-logs/tree/main/guide/59e92999

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

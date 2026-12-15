# CHAT-1215-FCS-28

- 着手日時: 2026-12-15（JST）
- 対象issue: #758
- ブランチ: work/1215-fcs-pick

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測の「選手を探す」で選んだ後の動きを直し、プレビューで止まる（#758）
Chat-Ref: CHAT-1215-FCS-28
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-fcs-pick を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
公開中の昇降級予測（houou/forecast/）で、「選手を探す」に1文字（例「谷」）を入れて候補から選手（例 谷岡育夫）を選ぶと、(1) 検索欄が入れた1文字のまま (2) 「<選手名>の期・リーグ」のチップが出た期の数だけ並び、縦に長すぎる（谷岡育夫で41件）。これを直す。
決定（2026-12-15、平野さん）

* 候補から選手を選んだら、検索欄には選んだ選手の名前を出す（入れた文字のままにしない）
* 「<選手名>の期・リーグ」のチップの一覧はやめる。選手を選んだら、その選手の最新の期・リーグ（組）の表へ移る。ほかの期・リーグは、今ある「題名のボタン → 下からのシート」で選び、そのシートを選んだ選手の期・リーグだけに絞って開く（チャット側が並べた3案〈A 最近の3件＋すべて表示・B 1行の横スクロール・C この形〉から C を選んだ）
* 選手の推移のまとめ（「<選手名>（<リーグ>）」の題で、時点ごとの累計・昇級・降級と最終の結果を出す欄）は出さない（不要）。表の中のその選手の行のハイライト・太字も付けない。選手を選ぶことは、既存の表（期・リーグの選び方）を選手で絞り込むだけにする（2026-12-11 の「行全体を個人ページへのリンクにする」はそのまま）

前提（チャット側。平野さんの決定ではない）

* 「最新の期・リーグ」は、その選手がいる期のうち最も新しい期（進行中の期を含む）の、その選手のリーグ（組）。節は、その期の既定の節（進行中の期なら取り込んだ最新の節、過去の期なら今の既定）
* 絞り込みは、検索欄の × で選手を外すと解け、シートは今のとおり全部の期・リーグを出す。絞っている間は、シートの上に「<選手名>の期・リーグ」と分かる見出しを出す（文言は Code が仮置き。仮置きは報告に書く）
* 今の `?name=` が付ける行の印と選手の推移の欄は外す。`?name=` は「選手で絞り込んでいる」ことを表すのに使い続けてよい（外すか残すかは Code が決めて報告に書く）。URL の形は今の規約（docs/new-page-checklist.md の URL パラメータの規約）に合わせる。推移の欄のために生成している json があれば、使わなくなった部分は消す（消したものを報告に書く）
* 選手を探す部品の候補・照合の規則（`assets/search_match.js`）は変えない。houou/ のほかのページの部品の挙動は変えない
* 告知の投稿（2026-12-15 18:00 の予定）の前後でも、このマージは平野さんの確認の後（判断待ちで止まる）

手順

1. #758 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で `assets/houou_forecast.js`・`scripts/generate_houou_pages.py`・`style.css` の houou/ の節を変えている未マージの work/ を確かめる
2. 上の決定どおりに直し、テストを足す（選んだ後の検索欄の文字・最新の期への移動・推移の欄と行の印が出ないこと・シートの絞り込みと × での解除）。作業ブランチで昇降級予測を作り直す
3. プレビューで、「谷」→ 谷岡育夫、在籍していない（最新の期にいない）選手、進行中の期にいる選手（例 第43期後期 C2 の選手）の3通りを 360px と 1280px で確かめ、判断待ちで止まる。docs/decisions/houou.md と昇降級予測の設計メモ（あれば）にこの指示の決定を足す。平野さんに見てほしい操作とプレビューの手順を報告に書く

止まる条件

* #758 が Open でない、または他のセッションの着手中のコメントがある
* 生成物の差分が、昇降級予測のページとその部品のほかに及ぶ（想定外の行は全部ログに書く）
* houou/ のほかのページ（順位変動など）の見た目・挙動が変わった
* テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（仮置きを書く）
* マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-28.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3cf94f3d）: https://github.com/retroeater/mj-logs/tree/main/guide/3cf94f3d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md

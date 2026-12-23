# CHAT-1224-SRV-99

- 着手日時: 2026-12-24
- 対象issue: #734・#713
- ブランチ: work/1224-srv
- 着手時HEAD: 2379e90bfa

## 指示

【Claude作成】Claude Code 向け指示：共通化の後片付け3件（日が進むと落ちる Worker の検査・候補の写真の 1x の読み直し・足りない検査と使われない残り）（#734・#713）
Chat-Ref: CHAT-1224-SRV-99
マージ: 条件つき承認
貼る時機: いつでも（前提の CHAT-1224-SRV-98 はマージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1224-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1224-SRV-98（JS の小さい部品の共通化）で見つかって残したものを片付ける。
決定（平野さん）

* なし（新しい決定は無い）

前提（チャット側。平野さんの決定ではない）
Worker の検査（#713）

* `workers/ask/test/next.test.mjs` の「決定戦・リーグ・ランキング →…」は、実物の `data-schedule.json` に女流桜花の次の決定戦がある前提で書かれている。日付が 2026-12-24 に進んだデータで落ちることを、CHAT-1224-SRV-98 が確かめた。Worker のコードは壊れていない
* 直し方の案: この検査の予定を、実物のデータでなく作りのデータにする。確かめたいこと（段の呼び方が大会ごとに変わる）は保つ
* 同じ `data-schedule.json` を読む検査が `workers/ask/test/` にほかにもある（direct・lead・members・next-contest・profile・title-outside・titles・unanswered・variants-index・variants）。日が進んで予定が減ると落ちるものがほかに無いかも調べる

候補の写真

* 番組の一覧4ページでは、候補の写真の 2x だけが読めないとき、1x を試さずに頭の1字の丸になる（`assets/photo.js` の `watch()` の「簡略化:」のコメント）。ほかのページと同じく、1x を読み直す動きにする
* 直し方は、今ある `dataOnly` の動きを全ページの動きにする形を勧める。ほかのページの写真の差し替えが変わらないことを確かめる。変わるページがあれば、番組の一覧4ページだけを直す形にする
* 見た目が変わるのは、2x が読めなかったときに丸でなく写真が出ることだけ。不具合の直しなので、「公開済みのページの見た目の変化」とは見なさない

#734 に移した残り

* live・league_race・houou_forecast の面の開閉の検査を足す。`assets/league.js` の `imageFailed()` など、検査だけが使っている残りを消す（CHAT-1224-SRV-98 のログ「レビュー」）

やらないこと

* #614（内部の名前の付け替え）は、この指示では行わない
* ★の名前の無い項目の扱いの違い（カレンダーだけが捨てる）は、このまま残す
* 続きの指示の本数の知らせへの回答: この系列は #734 の段を順に進めているもので、同じ論点の往復ではない。進め方は変えない

手順

1. Worker の検査。 `data-schedule.json` を先の日付のデータ（予定が減った状態と、予定が無い状態）に置き換えて Worker のテストを回し、落ちる検査を洗い出して、日が進んでも落ちない形に直す。実物のデータでも通ることを確かめる
2. 候補の写真。 1x の読み直しを直し、検査を足す。直す前のコードで、その検査が落ちることを確かめる。写真が読めないとき（1x だけ・2x だけ・両方・JS より先に失敗）を、写真を使うページの種類ごとの代表で前後に比べる
3. 残りとまとめ。 面の開閉の検査を足し、使われない残りを消す。圧縮版を作り直す。CLAUDE.md「判断・作業の原則」のとおりレビューさせ、check-assets を作業ブランチで通し、「マージ:」の行のとおりマージして本番を確かめる

止まる条件

* 前提の事実が実物と食い違い、上のとおりに直せない（検査の数や名前の違いだけでは止まらない）
* Worker の検査が、データの進みでなく Worker のコードの不具合で落ちている（その1件は直さずに報告する。ほかは進める）
* 写真の差し替えのほかに、公開済みのページの見た目か動きが変わる（同じコードどうしでも出る揺れを除く。その直しだけ取り消して、残りを進める）
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
* 新しい依存・ワークフローの変更が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。直した検査の一覧と、消した残りの一覧を入れる
* #713 と #734 に結果をコメントする。どちらも閉じない
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-SRV-99.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a0e053f9.md

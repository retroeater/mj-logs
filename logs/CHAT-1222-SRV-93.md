# CHAT-1222-SRV-93

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-js
- 着手時HEAD: 1baacdda31

## 指示

【Claude作成】Claude Code 向け指示：段4の最初の測定（読むだけ）: 自前の JS を圧縮したときの減りと、HTML のコメントの種類と量

Chat-Ref: CHAT-1222-SRV-93

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-srv-js を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#734 の段4（版の印と長いキャッシュ）に入る前に、自前の JS を圧縮する値打ちがあるかを平野さんが決められる数字を出す。あわせて、段4の測定に含めると決めてある HTML のコメントの種類と量も数える。サイトのファイル・生成スクリプト・ワークフローは変えない。

### 決定（2026-12-22、平野さん）
- 58問目は A: 2本目（アイコンの差し替え）を待つ間に、段4の JS の圧縮の測定を先に進める。測るだけで、入れるかどうかは結果を見て決める
- 54問目は A: 連盟プロの絞り込みの SNS（X・note・YouTube）は、アイコンをやめて3つとも文字にする。docs/decisions/pros.md の 2026-12-07 の「アイコンだけで出す」決定を置き換える。直すのは2本目
- 55問目は A: X と YouTube の公式の素材は、平野さんがダウンロードしてチャットに添付する（添付済み。使うファイルは2本目の指示に書く）
- 56問目は A: X と YouTube のアイコンは公式の色にする。明るい配色は黒、暗い配色は白。成績詳細の X を字の色にする決定（2026-12-19、CHAT-1219-SRV-73）を置き換える。直すのは2本目
- 57問目は A: 2本目は、プレビューを平野さんが見てからマージする

### 前提（チャット側。平野さんの決定ではない）
- 既決（docs/decisions/site-review.md）: (1) minify は、HTML はしない。JS は段4の最初に、圧縮後の減りを測ってから決める（「2026-12-18（CHAT-1218-SRV-65。2026-12-11 の決定の記録）」の節）。(2) HTML のコメントは、段4の測定で種類と量を数え、内部の事情が読めるものだけを洗い出してから直す（「2026-12-19（CHAT-1219-SRV-67）」の節）
- docs/notes/cloudflare.md「検討して見送った技術(2026-09-09〜10)」の minify の却下は、上の 2026-12-11 の決定より前のもの。この指示では直さず、食い違いとしてログに書く（圧縮の採否が決まってから直す）
- 2026-12-22 15:25 ごろの cloudflare では、公開の自前の JS（vendor を除く）は最大が `assets/league.js`（102,754 バイト、gzip -9 で 33,266）、次が `assets/pro.js`（64,984、20,254）。数は実物で取り直す
- `style.min.css` では、コメントと空白を落とすだけで gzip がおよそ3分の1になった（docs/notes/perf-baseline.md）。JS で同じ程度に減るかを確かめるのが今回の中心
- 圧縮の道具（terser・esbuild など）は、測るためだけに、リポジトリの外の作業ディレクトリに入れて使ってよい。リポジトリの依存には足さない。使った名前と版をログに書く

## 手順
1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。公開の自前の JS（`.assetsignore` で外れるもの・vendor・`workers/`・`.github/` を除く）を全件挙げ、1ファイルずつ、そのまま・gzip -9・brotli 11 の大きさを次の3通りで測って全件の表にする。(A) 今のまま (B) コメントと余分な空白だけを落とす（名前は変えない） (C) 名前の短縮まで行う（ページや別のファイルから呼ぶ名前は変えない設定）。本番の圧縮は brotli 11 より弱いので、本番の実際の転送量（UA に `mj-internal`）も (A) について測り、本番で減る量の見込みを出す
2. 利用者にどれだけ効くかを出す。(1) 代表のページ（トップ・pro/・pro/ の個別・live/・title/・houou/players/・saikyo/players/・log/・calendar/・帰り道の一覧と各話）で、最初に読む JS の合計が (A)(B)(C) でいくつになるかと、ページ全体の転送量に占める割合を表にする。(2) 遅い回線の見立てとして、docs/notes/perf-baseline.md と同じラボの条件があればそれで、(A) と (C) の読み込みの時間を同じ回数ずつ測って中央値とばらつきを書く（ばらつきに埋もれるなら、そう書く）。(3) (B)(C) の JS に差し替えたとき、`node --test scripts/tests/js/*.test.js` が通るかと、代表のページでエラーが出ないかを、作業ディレクトリの写しで確かめる。(4) 入れる場合の形を2〜3案、手間（`style.min.css` と同じくコミットするか、ページの参照を変える再生成の件数、衝突、テスト、デバッグのしやすさ、新しい依存の要否）と一緒に並べる
3. HTML のコメントを数える。公開の全 HTML の `<!-- … -->` を、同じ文面（値だけ違うものは1つの型）でまとめ、型・件数・合計のバイト数・gzip 後に減る見込み・書いている所（生成スクリプトか手書きのファイル）を全件の表にする。内部の事情（issue 番号・Chat-Ref・シートや作業の都合）が読めるものに印を付ける。`<!-- Bootstrap Navigation Bar -->` は2本目で消すので、その旨だけ書く。結果を #734 にコメントする

## 止まる条件
- #734 が閉じている、他セッションの着手中コメントがある（SRV の系列の、終わった指示のものは除く）
- `docs/logs/`・`docs/decisions/` のほかのファイルを変える必要が出た（2本目の決定を記録するときの、置き換えられた決定への「→ 置き換え」の追記は docs/decisions の中なので行ってよい）
- 決定の欄の置き換え先（2026-12-07 と 2026-12-19 の決定）が docs/decisions に見つからないか、中身が食い違う: 測定は最後まで進め、その追記だけ止めて報告に書く
- 本番へまとめて要求を送って、403 や 429 が返る（繰り返さず、本番の値は「未確認の項目」に回して進む）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、JS の圧縮を入れるかのおすすめと理由、内部の事情が読めるコメントの扱いの案を書く
- 決定を docs/decisions/site-review.md（54問目は pros.md）に記録する
- 測定に使ったスクリプトは、ログに全文か、perf-baseline.md のものを使ったならその名前を書く。リポジトリの `scripts/` には足さない
- マージは冒頭の「マージ:」の行のとおり（入るのはログと決定だけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-93.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1baacdda）: https://github.com/retroeater/mj-logs/tree/main/guide/1baacdda

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

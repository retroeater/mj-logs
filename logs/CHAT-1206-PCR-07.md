# CHAT-1206-PCR-07

- 着手日時: 2026-12-06
- 対象issue: #619
- ブランチ: work/1206-pcr
- 着手時HEAD: b64af9651

## 指示

【Claude作成】Claude Code 向け指示：#619 の2（mj-ask の 404・405 の応答に nosniff を足す）を直し、本番で確かめる Chat-Ref: CHAT-1206-PCR-07 マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1206-pcr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-pcr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#619 の2（Worker `mj-ask` の 404・405 の応答に `x-content-type-options: nosniff` が無い）を直す。#619 の1（CI の依存のハッシュ付きの requirements 化）は、この指示では触らない。
決定（2026-12-06、平野さん）

* #619 に着手する（朝のチャットで決定、範囲と順番はこのチャットで決定）。先に2をこの指示で直し、1は PCR の系列の `upsert-issue`・知らせの段の指示のマージの後に別の指示で直す（案A）
* マージは条件付きで承認する。次をすべて満たせば Code がそのまま cloudflare へマージする
   1. テスト（CLAUDE.md の Python・Node すべて）が全部通る。`workers/ask` に、404・405 の応答に nosniff が付くことを確かめるテストを足す
   2. 足したテストが、直す前のコード（origin/cloudflare）では落ちる
   3. 差分が `workers/ask`（ソースとテスト）と説明の docs（`docs/notes/ask-worker.md`・`docs/decisions/security.md`・このログ）だけ
   4. 404・405 以外の応答（200・400・401・429 など）のヘッダと本文が変わらないことを、テストで示す
   5. マージの後、Workers Builds の check-run（`mj-ask`）が success で、本番で 404・405 の応答に `x-content-type-options: nosniff` が付く（付かなければ報告して止まる）
   6. サブエージェントのレビューの指摘が残っていない

前提（チャット側。平野さんの決定ではない）

* 404・405 を返す所は `workers/ask/src/index.mjs` の入口（ほかの `/api/*` は 404、週次の入口 `/api/ask/weekly` の 404・405 も含む見込み〈要確認〉）。`docs/notes/ask-worker.md` の入口の表と「週次の cron」の節、`docs/decisions/security.md` の #598・#619 の行を読む。応答を作る所が複数あれば、共通の作り方にそろえてよい（振る舞いは条件4のとおり変えない）
* 404・405 のほかにも nosniff の無い応答が見つかったら、直さずにログに一覧で書く（範囲を広げるかは後で平野さんに諮る）
* `workers/ask` は AIC の系列の持ち物。未マージの AIC の作業ブランチとの重なりを確かめる
* 本番の確かめは、回数の制限（Rate limiting rule は `/api/ask` の POST）に当たらない要求で行う（例: GET `/api/x` → 404、GET `/api/ask` → 405〈要確認〉）。要求には `docs/notes/github-actions.md` などにある内部の UA の決まり（`mj-internal`）があれば従う。Workers Builds の成否は `docs/notes/cloudflare.md`「ビルド成否と本番の確認範囲（check-runs）」のとおり
* #619 の3（`assets/houou_ask.js` の `image.src = thumb`）は、この指示では触らない

手順

1. 確かめ: 404・405 を返す所と、今のヘッダを表にする。未マージの work/ ブランチ（特に AIC の系列）と `workers/ask` の重なりを確かめる
2. 直す: nosniff を足し、テストを足す。`docs/notes/ask-worker.md` と `docs/decisions/security.md`（#619 の2を直した旨）を直す
3. 確かめてマージ: テスト、サブエージェントのレビューを行い、条件1〜4・6を満たせばマージする。マージ後に条件5を確かめる。#619 に、直したこと・マージの SHA・本番の確かめの結果をコメントする（本文・状態・ラベルは変えない。1が残るので閉じない）

止まる条件

* 手順1の前提が実物と食い違う
* 他のセッションの着手中コメントが #619 にある
* 未マージの work/ ブランチが `workers/ask` の同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
* 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる。条件5はマージの後なので、満たさなければ報告して止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。404・405 を返す所と直す前後のヘッダ、nosniff の無いほかの応答の一覧（あれば）、本番の確かめ（要求・状態・ヘッダ）、マージの条件1〜6の成否を表で書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PCR-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3d7e0b1c）: https://github.com/retroeater/mj-logs/tree/main/guide/3d7e0b1c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d7e0b1c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d7e0b1c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d7e0b1c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d7e0b1c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d7e0b1c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d7e0b1c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b64af965.md

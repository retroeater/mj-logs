# CHAT-1205-PRP-78

- 着手日時: 2026-12-05
- 対象issue: #641・#159・#23・#245・#22・#416・#420
- ブランチ: work/1205-prp
- 着手時HEAD: 5001d2a10

## 指示

【Claude作成】Claude Code 向け指示：P1（旧 jpml_pros.html の転送の Worker）が本番で効いているかを確かめ、記録して P1 の後に閉じる issue を閉じる Chat-Ref: CHAT-1205-PRP-78 マージ: 承認済み（docs だけの変更に限る。テストが通ること。コード・生成物を変える必要が出たらマージせずに止まる） 貼る時機: いつでも（平野さんが 2026-12-05 に P1 の手作業を済ませた） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージ（docs だけ）、下の issue を閉じることを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開（CHAT-1205-PRP-74）の後に平野さんが P1（`workers/pros-redirect` を Workers Builds の `mj-pros-redirect` として入れる）を済ませたので、本番で転送が効いているかを確かめて記録し、P1 の後に閉じると決めていた issue を閉じる。
決定（平野さん）

* P1 の後に閉じる issue: #159・#23・#245・#22・#416・#420（#420 は houou/ の2ページを `?name=` 付きで確かめてから。2026-12-01・03）
* 旧ページの退役（#645）はこの指示ではしない（`jpml_pros.html` は消さない）
* このマージは docs だけなら承認済み

平野さんの申告（2026-12-05 12:44〜13:02 JST、画面で見た値）

* プロジェクト `mj-pros-redirect`: Git は retroeater/mj、Production branch `cloudflare`、Build command なし、Deploy command `npx wrangler deploy`、Root directory `/workers/pros-redirect`、Build watch paths の Include `workers/pros-redirect/**`、API token `mj build token`、Preview builds は OFF、Variables なし
* 作るときに「mj build token に artifacts_read・artifacts_write が足りない」という注意が出たが、`docs/notes/cloudflare.md` の「権限は手で絞らず触らないこと」に従い、トークンは触らずに Deploy した
* Workers Observability は有効にしていない（12/1 からの使用量に応じた課金のため）
* プロジェクトの Domains タブの「Custom Domains and Routes」は「No custom domains」と表示され、ルートが1つも見えなかった。workers.dev の URL（Production・Preview）は両方 OFF
* My Profile → API Tokens は2本（`mj-builds-read`・`mj build token (Workers Builds)`）。`mj build token` は1本のまま（E12）
* ブラウザで `https://ryoei.pro/jpml_pros.html` を開くと `https://ryoei.pro/pro/` に、`https://ryoei.pro/jpml_pros.html?name=白鳥翔` を開くと白鳥翔の個別ページに移った

前提（チャット側。平野さんの決定ではない）

* 確かめは `docs/notes/pros-redirect-worker.md` の「P1 の後に確かめること」のとおり（`/jpml_pros.html` が /pro/ へ 301・`?name=` が該当の /pro/<slug>/ へ・ほかのパスは 200・`/jpml_pros.htmlx` は 404 など）。状態コードと Location を表に書く。旧名（「別名」の表）と非在籍者の `?name=` も1件ずつ
* 転送をどこが返しているか（`mj-pros-redirect` の Worker か、`_redirects`・`mj` の Worker など別の所か）を、応答のヘッダや Cloudflare の API（読み取りだけ。`CF_BUILDS_TOKEN` などで読める範囲）で確かめ、Domains タブにルートが見えなかったこととの関係をログに書く。読めなければ「未確認」として書く。Cloudflare の設定は変えない
* 記録: `docs/notes/redirects.md` の「入れた日」、`docs/notes/pros-redirect-worker.md`・`docs/notes/cloudflare.md`（プロジェクトの設定、artifacts の注意を触らなかったこと、Observability を有効にしていないこと、トークンが1本のまま）を直す。`docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-78）の節を足す。#641 にコメントし、本文の P1 の行に済みを付ける
* issue を閉じるときは、確かめた結果と SHA を書く。確かめが通らなかった件に関わる issue は閉じない

手順

1. 本番で転送を確かめる（上の前提の表）。#420 の houou/ の2ページを `?name=` 付きで確かめる
2. 転送を返している所を確かめ、記録を直す（docs だけ）。テストを回す
3. cloudflare へマージする（docs だけ）。確かめが通った issue を閉じる

止まる条件

* 転送のどれかが期待と違う（閉じずに、表をログに書いて止まる）
* コード・生成物を変える必要が出た（マージせずに止まる）
* 外のサイト・API に触れる一時的な接続の失敗は、1回やり直して通れば止まらない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。閉じた issue を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-78.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。対象の issue（#159・#23・#245・#22・#416・#420・#641）は open
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順はあるが、貼られた指示文では見出しから「作業ブランチの片付け」までが改行なしの1行につながっていた（中身の欠けは無い）
- 作業ブランチ: origin/work/1205-prp・ローカルとも origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp/docs/logs/CHAT-1205-PRP-78.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5001d2a1）: https://github.com/retroeater/mj-logs/tree/main/guide/5001d2a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5001d2a1.md

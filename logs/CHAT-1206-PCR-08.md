# CHAT-1206-PCR-08

- 着手日時: 2026-12-06
- 対象issue: #619
- ブランチ: work/1206-pcr
- 着手時HEAD: b3d4d1e6a

## 指示

【Claude作成】Claude Code 向け指示：mj-ask の週次の入口の 401・200 の応答にも nosniff を足し、本番で確かめる
Chat-Ref: CHAT-1206-PCR-08
マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる
貼る時機: いつでも（CHAT-1206-PCR-07 は cloudflare にマージ済み〈81d385b46〉）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-pcr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-pcr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1206-PCR-07 の報告の「nosniff の無いほかの応答」のうち、`workers/ask` の週次の入口（`weekly.mjs`）の 401（Bearer が合わない）と 200（週次の要約）にも `x-content-type-options: nosniff` を足す。

### 決定（2026-12-06、平野さん）
- 週次の入口の 401・200 に nosniff を足すのを、今すぐ短い指示で行う（案B）。`workers/pros-redirect` の 301・Worker の例外による 500 系・WAF の 403 は範囲の外のまま
- マージは条件付きで承認する（PCR-07 と同じ条件で、対象を週次の入口の 401・200 に置き換える）。次をすべて満たせば Code がそのまま cloudflare へマージする
  1. テスト（CLAUDE.md の Python・Node すべて）が全部通る。401・200 の応答に nosniff が付くことを確かめるテストを足す
  2. 足したテストが、直す前のコード（origin/cloudflare）では落ちる
  3. 差分が `workers/ask`（ソースとテスト）と説明の docs（`docs/notes/ask-worker.md`・`docs/decisions/security.md`・このログ）だけ
  4. それ以外の応答（PCR-07 で直した 404・405 を含む）のヘッダと本文が変わらないことを、テストで示す
  5. マージの後、Workers Builds の check-run（`mj-ask`）が success で、本番で週次の入口の 401 に nosniff が付く（200 は合言葉が要るのでテストで代える）。付かなければ報告して止まる
  6. サブエージェントのレビューの指摘が残っていない

### 前提（チャット側。平野さんの決定ではない）
- 対象の応答と今のヘッダは CHAT-1206-PCR-07 のログの表のとおり（401: `content-type: text/plain;charset=UTF-8`、200: `cache-control: no-store`・`content-type: application/json`）。PCR-07 で入れた nosniff の付け方（共通の作り方があればそれ）にそろえる
- 本番の 401 の確かめは、週次の入口に合わない Bearer を付けた POST で行う（要確認。Secret が無ければ 404 になる。回数の制限〈`/api/ask` の POST〉には当たらない見込み）。合言葉の値はログに書かない
- `workers/ask` は AIC の系列の持ち物。未マージの AIC の作業ブランチとの重なりを確かめる

## 手順
1. 確かめ: 401・200 を返す所と今のヘッダが PCR-07 のログのとおりか確かめる（食い違えば止まる）。未マージの work/ ブランチとの重なりを確かめる
2. 直す: nosniff を足し、テストを足す。`docs/notes/ask-worker.md`・`docs/decisions/security.md` を直す
3. 確かめてマージ: テスト、サブエージェントのレビューを行い、条件1〜4・6を満たせばマージする。マージ後に条件5を確かめる。#619 に、直したこと・マージの SHA・本番の確かめの結果をコメントする（本文・状態・ラベルは変えない。1・3が残るので閉じない）

## 止まる条件
- 手順1の前提が実物と食い違う
- 他のセッションの着手中コメントが #619 にある
- 未マージの work/ ブランチが `workers/ask` の同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
- 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる。条件5はマージの後なので、満たさなければ報告して止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。直す前後のヘッダ、本番の確かめ（要求・状態・ヘッダ）、マージの条件1〜6の成否を表で書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PCR-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b3d4d1e6）: https://github.com/retroeater/mj-logs/tree/main/guide/b3d4d1e6

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b3d4d1e6/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b64af965.md

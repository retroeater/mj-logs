# CHAT-1204-AIC-64

- 着手日時: 2026-12-04
- 対象issue: #654
- ブランチ: work/1204-aic
- 着手時HEAD: 03128b7e5

## 指示

【Claude作成】Claude Code 向け指示：名簿が変わると落ちるテスト（佐々木寿人の WRC 決勝だけの前提、名字・略称が1人に当たる前提）を、名簿の増減で落ちない形に置き換える（CHAT-1204-AIC-63 の続き）
Chat-Ref: CHAT-1204-AIC-64
マージ: 承認済み（チャットで、2026-12-04、平野さん。テストだけの変更で、`node --test 'workers/ask/test/*.test.mjs'` の全件が通ることが条件）。`workers/ask/src/` と `workers/ask/data*.json` は変えない
貼る時機: いつでも（PRP の公開のマージ〈work/1101-prp-pub、#641〉より前に入れたい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-aic を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-aic origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。識別子 `AIC` はこのチャットの系列（AIC-01〜63 で使用。AIC-17・24・31 は欠番）。

## 目的
CHAT-1204-AIC-63 の「判断が必要なこと」の2つを直す。どちらもデータの進みでなく、名簿の変化で落ちるテスト。PRP の公開のブランチ（work/1101-prp-pub）には、名簿を在籍者の全員に広げる変更（CHAT-1202-PRP-45。5大会に記録の無い在籍者 365人）が入っていて、公開のマージで名字の当たりが増えると、マージの当日にテストが落ちて公開を止めうる。

### 決定（2026-12-04、平野さん）
- 佐々木寿人を「WRC リーグで決勝の記録しか無い選手」として使う検査（all.test:177・cross.test:109・124・values.test:45・81）は、名簿にいない決勝だけの選手か、テストの中で固めたデータ（frozen）に置き換える
- 名字・略称の問い（redo.test の「中田」、player.test の「hiro」「中田」「寿」など）は、テストの中で作った小さな名簿（tiny）で、「1人に当たる」「複数に当たる」の両方を確かめる形にする
- テストだけを変える。マージは冒頭の「マージ:」の行の条件で承認

### 前提（チャット側。平野さんの決定ではない）
- 対象の行は AIC-63 のログの「判断が必要なこと」のとおり（要確認。手順1で洗い直す）
- 名簿の拡大（PRP-45）の形は、公開のブランチの `scripts/generate_ask_data.py` と生成物で見られる（要確認）。公開のブランチの名簿を取り込んだ写し（テストの中で名簿に人を足したもの）でも通ることを確かめれば、公開のマージで落ちない見込み
- テストが確かめている中身（決勝だけの選手の答え方、名字の当て方・候補の並べ方）は弱めない。置き換えの前後で、同じ検査の数を表にする

## 手順
1. 洗う: AIC-63 のログの2つと、`workers/ask/test/` で「実データの名簿で当たる人数」に頼る所（名字・略称・ローマ字・名前の一部の問い）を `git grep` で洗い、ファイル・行・問い・当たる人数・確かめている中身を表にする。公開のブランチ（origin/work/1101-prp-pub）の名簿でこれらの問いを引いたとき、当たる人数が変わるものを表に足す（読むだけ。公開のブランチは変えない）
2. 置き換える: 決定のとおり置き換える。置き換えた後、名簿に同じ名字の人を1人足した写しと、公開のブランチの名簿を取り込んだ写しでも通ることを確かめる。`node --test 'workers/ask/test/*.test.mjs'` と `python3 -m unittest discover -s scripts/tests` を通す。自己レビュー（docs/notes/self-review.md）を受ける
3. マージと記録: cloudflare へマージする。AIC-63 のログの状態の末尾に ` / 続き: CHAT-1204-AIC-64` を足す。docs/notes/ask-worker.md の AIC-63 で足した行の隣に「名字・略称の問いを確かめるテストは、実データの名簿の人数に頼らず tiny の名簿を使う」を足し、docs/decisions/operations.md に「2026-12-04（CHAT-1204-AIC-64）」として上の決定を書く（追記先の今の内容を読んでから）。#654 に結果をコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- 置き換えると、確かめている中身が弱まる行がある（その行は置き換えずに、理由を「判断が必要なこと」に書く。ほかの行は進めてよい）
- 直すために `workers/ask/src/` か `workers/ask/data*.json` を変える必要がある
- 手順1で、公開のブランチの名簿で、テストでなく本番の答えが変わる（例: 今1人に当たる名字が複数に当たり、答えの形が変わる）ものが見つかった（直さずに表に書き、報告する。PRP の領分）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧。PRP の work/1101-prp-pub を含む）が同じテストのファイルを変えている、または取り込みで衝突する（別のファイルの変更では止まらず、ログに書く）
- 取り込みで生成物でない文書が衝突した。ただし、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- 2回目のレビューの後に直した（マージせず判断待ち、docs/notes/self-review.md「収束」）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-AIC-64.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 03128b7e）: https://github.com/retroeater/mj-logs/tree/main/guide/03128b7e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

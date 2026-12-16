# CHAT-1216-RSC-76

- 着手日時: 2026-12-16
- 対象issue: #628（名前かな）
- ブランチ: work/1216-rsc-76-log（ログと決定）、work/1216-rsc-74（調べのコード。RSC-74 の続き。マージしない）
- 着手時HEAD: ac9e1c073a

## 指示

【Claude作成】Claude Code 向け指示：名前かなが空の残り19人を、11月分のクレジットの残りで回せるだけ Opus 5.5 で調べ直す（CHAT-1216-RSC-74 の (1) の続き。候補タブに書く、コードはマージしない）
Chat-Ref: CHAT-1216-RSC-76
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。調べのコードはマージしない〉
貼る時機: すぐ（2026-12-17 9:00 JST までに回し終える。11月分のクレジットがそこで失効する）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1216-rsc-74 の push と work/1216-rsc-76-log の作成・push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。調べのコードは未マージの work/1216-rsc-74 を続けて使う（RSC-74 で種別 Y を b5648af3a9 まで push 済み。リモートに無ければ止まる）。ログと決定は新しい work/1216-rsc-76-log を origin/cloudflare から作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: work/1216-rsc-76-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1216-rsc-74 はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1216-RSC-74 の (1)（名前かなが空の25人を Opus 5.5 で調べ直す）は、上限 $6 に届いて6人で止まった。残り19人を、11月分の API クレジット（2026-12-17 9:00 JST に失効）の残りで回せるだけ回す。

### 決定（2026-12-16、平野さん）
- RSC-74 の判断待ちへの回答: 名前かなの残り19人は、RSC-75 の後、11月分の残りで回せるだけ回す

### 前提（チャット側。平野さんの決定ではない）
- 回し方は RSC-74 の (1)（種別 Y、claude-opus-5-5・`max_uses` 4、候補タブに新しい行として書く）のまま。対象は RSC-74 で調べていない19人で、並びは RSC-74 と同じ
- 上限は合計 $14（1人あたり約 $0.85 なので、16人ほどの見込み）。チャット側の見積もり: 11月分の残りは約 $20（2026-12-15 22:35 の $74.24 から RSC-70〜75 の実額 $53.3 を引いた値。毎朝の自動の分は引いていない）、組織の今月の上限 $200 の残りは約 $22（要確認。Console は見ていない）。1回の run の上限は `--max-cost` $5 まで
- ハンドルネームの人は見つからないことが多い（RSC-74 の観察）。並びの順のまま回し、飛ばさない
- 候補の値（名前と読み）はログに書かない（RSC-74 と同じ。件数だけ）

## 手順
1. RSC-74 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1216-RSC-76` を足す（手順3のマージに含める）
2. 残り19人を、1回の run の上限 $5 で回す。合計が $14 を超えない見込みのところで止める。回ごとの run の番号・人数・実額・所要時間と、確度ごとの件数（照合済み・未照合・見つからない）、合計の実額、回せなかった人数をログに書く
3. work/1216-rsc-76-log でこのログを入れ、上の「決定」を docs/decisions/pros.md の「## 2026-12-16（CHAT-1216-RSC-72〜74、11月分の残りの使い道）」の節に足し、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。#628 に件数をコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- 合計の実額が $14 に届く見込みになった（そこまでの結果をログに書いて止まる。手順3は進めてよい）
- Anthropic API の例外（利用の上限・クレジット不足など）が出た（それまでの結果を書いて止まる。手順3は進めてよい。応答の本文をログに書く）
- 候補タブの外に書く処理が動いた
- work/1216-rsc-76-log の差分が、このログ・RSC-74 のログ・docs/decisions/pros.md の外に出る
- docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（work/1216-rsc-76-log だけ。work/1216-rsc-74 はマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-RSC-76.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac9e1c07）: https://github.com/retroeater/mj-logs/tree/main/guide/ac9e1c07

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac9e1c07/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac9e1c07/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac9e1c07/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac9e1c07/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac9e1c07/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac9e1c07/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00156293.md

# CHAT-1220-WKP-72

- 着手日時: 2026-12-20
- 対象issue: #564
- ブランチ: work/1220-wkp
- 着手時HEAD: e198a0004c

## 指示

【Claude作成】Claude Code 向け指示：1月の Actions を月 $30 に収めるための直し（案1 調べものの並行化・案2 docs だけの差分では check-assets を回さない・案5 作業ブランチの all で書影を取らない）

Chat-Ref: CHAT-1220-WKP-72

マージ: 承認済み（チャットで）。ただし下の「マージの条件」をすべて満たすときだけ

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1220-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1220-wkp を新しく作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1219-WKP-71（判断待ち）の続き。WKP-71 の案の表のうち、平野さんが入れると決めた案1・2・5 を直す。案3 は調べが要るので、この指示のマージの後に別の指示（WKP-73）で扱う。

### 決定（2026-12-20、平野さん。WKP-71 の「判断が必要なこと」への回答）
- 案1 を入れる: research_candidates.py を4本の並行にする（調べものの量は変えない）
- 案2 を入れる: 差分が検査の要らないパスだけのときは check-assets を手動実行しない、と docs/notes/branch-operations.md に書く（hook の判定は変えない）
- 案3 を入れる（別の指示 WKP-73 で、調べてから直す）
- 案4 は入れない（issues: write を鍵を持つジョブに持たせ、ジョブごとに権限を分けた今の形を崩すため）
- 案5 を入れる: 作業ブランチでの全ページの再生成（all、コミットする回）で、楽天の書影の取得を飛ばす（dry_run では 2026-12-11 に止め済み）
- 案6 は入れない（2026-12-05 の「workers のテストは毎朝」〈#713〉を覆さない）
- 見込み（WKP-71 の値から、チャット側の足し引き）: 案1・2・3・5 で1月 約 $24〜25
- この指示は下の「マージの条件」をすべて満たせばマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 直し方の目安・減る分・行は WKP-71 の `## 経過` の案の表のとおり。実物と違えば実物に合わせてログに書く
- 2026-12-20 09:xx にチャット側が `git branch -r --no-merged origin/cloudflare` を見た: work/1218-rsc-78・work/1219-rsc-79 が .github/workflows/research-candidates.yml を変えている（scripts/research_candidates.py は変えていない）。案1 はできるだけ scripts/research_candidates.py の側で直す。ほかの未マージのブランチは scripts/tests/ の別のファイルを変えている（要確認）
- 案1 の並行は、今の 429・5xx の扱い（取り直し・止める条件、YOUTUBE_STOP_ERRORS など）を各並行の中でもそのまま保つ。同時の要求の上限は、今の Claude API・X・YouTube の使い方で 429 が増えない本数にする（4本が多ければ減らしてよい。本数と理由をログに書く）
- 案5 の「作業ブランチ」の見分けは、2026-12-11 の dry_run の楽天を止めた直し（CHAT-1211-WKP-47〜51 のどれか）の形に合わせる

## 手順
1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1219-WKP-71 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1220-WKP-72` を足して push する。上の未マージのブランチの重なりを実物で見直す。`.claude/rules/workflows.md` を読む。
2. 案1・2・5 を直す。案1 は並行にした後も結果（R_候補 に書く行・順番・件数）が今と同じになることを、テスト（API はモック）で確かめる。案5 は、作業ブランチの all で書影の段が飛ぶことと、cloudflare の all・毎朝の運行では今までどおり取ることを、テストかワークフローの条件の読み合わせで確かめる。新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。
3. 変えたワークフローを作業ブランチで、書き込みの無い入力（dry-run・check など）で手動実行して確かめる。research-candidates に書き込みの無い入力が無ければ、手動実行はせずにマージせず止まる。マージの条件をすべて満たせばマージし、#564 に、直した案・減る分の見込み・残り（案3 は WKP-73）をコメントする。

## マージの条件（すべて満たすときだけマージする。1つでも満たさなければマージせずに判断待ちで止まる）
1. `python3 -m unittest discover -s scripts/tests` が通る
2. 変えたワークフローを作業ブランチで、書き込みの無い入力で手動実行してすべて success（外の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら満たす）
3. レビュー（往復は2回まで）で、直していない要修正の指摘が残らない
4. 差分が、案1・2・5 とそれに伴うテスト・文書・docs/logs/・docs/decisions/ の範囲だけ
5. `origin/cloudflare` の取り込みで衝突しない（両方の変更が両立する衝突〈追記どうし・隣り合う行〉は両方を残して解いてよい。解いた後の該当箇所をログに引用する）

## 止まる条件
- #564 に他セッションの着手中コメントがある
- 案1 を直すのに research-candidates.yml の、未マージの RSC のブランチが変えている行・段を変える必要がある（案1 だけ外して案2・5 を進め、判断が必要なことに書く）
- 並行にすると、結果が今と変わる・429 の扱いが保てない（案1 だけ外して進め、理由を書く）
- 新しい依存（パッケージ・外部 API）が要る（足さずに止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。マージの条件1〜5の結果を1行ずつ、手動実行の run の URL、#564 のコメントの URL を書く
- 決定は docs/decisions/automation.md に足す（上の「決定」の全部）
- マージは冒頭の「マージ:」の行とマージの条件のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-WKP-72.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e198a000）: https://github.com/retroeater/mj-logs/tree/main/guide/e198a000

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e198a000.md

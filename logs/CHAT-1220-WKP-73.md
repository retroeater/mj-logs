# CHAT-1220-WKP-73

- 着手日時: 2026-12-20
- 対象issue: #564
- ブランチ: work/1220-wkp
- 着手時HEAD: 6ee486479f

## 指示

【Claude作成】Claude Code 向け指示：調べもの（research_candidates.py）に並行で回す共通の関数を足し、main と一度きりのスクリプトが使える形にする（1月の Actions を月 $30 に収めるため）

Chat-Ref: CHAT-1220-WKP-73

マージ: 承認済み（チャットで）。ただし下の「マージの条件」をすべて満たすときだけ

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1220-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1220-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1220-WKP-72（判断待ち）の続き。WKP-72 で外した案1 を、平野さんの回答に合わせて入れ直す。12/12〜18 の調べものの分の大半は RSC の作業ブランチの一度きりのスクリプト（`research()` を自分のループで回す）だったので、main だけでなく、一度きりのスクリプトからも呼べる「並行で回す共通の関数」を research_candidates.py に足し、main をそれで回す。一度きりのスクリプト（RSC の作業ブランチにあり、cloudflare には無い）を直すのは RSC の系列（チャット側が伝言で頼む）。

### 決定（2026-12-20、平野さん。WKP-72 の「判断が必要なこと」への回答）
- 並行の共通の関数を作り、main と一度きりのスクリプトが使う形にする（1月の調べものの量は絞らない。予算は月 $30 のまま）
- 費用の上限（--cap）に届く回で、書く件数が順に調べたときより減る差は受け入れる（上限は超えない。無駄は多くても「並行の本数−1」件分）
- RSC の未マージのブランチ work/1115-rsc-autowrite は待たずに進める。残すか・取り込むときに衝突を解くかは RSC の判断に任せ、チャット側が伝言で伝える
- この指示は下の「マージの条件」をすべて満たせばマージしてよい（2026-12-20 の案1 のマージの承認を、この形に入れ直したものに当てる）

### 前提（チャット側。平野さんの決定ではない）
- WKP-72 の `## 経過` の案1 の調べ（並行の作り・模擬の結果・上限の回の件数の差）を下敷きにする。WKP-72 で書いて外した並行の実装がログか作業ブランチの履歴に残っていれば、それを元にしてよい
- 2026-12-20 にチャット側が origin/cloudflare で見た: scripts/research_candidates.py に `def research(create, model, system, user_text, budget: Budget, tools=TOOLS)`（1408行目あたり）と `def main(argv=None)`（1653行目あたり）がある。一度きりのスクリプト（research_names.py など）は cloudflare の scripts/ には無い（RSC の作業ブランチにある。要確認）
- 並行の本数の既定は4（WKP-71 の案）。共通の関数は本数を引数で受け、Budget（費用の上限）を並行のあいだで正しく共有する（上限を超えない）。429・5xx の扱い（取り直し・止める条件、YOUTUBE_STOP_ERRORS など）は各並行の中で今のまま保つ
- 結果（R_候補 に書く行・順番・件数）は、上限に届かない回では順に調べたときと同じにする（書く順は対象の順にそろえる）
- 未マージのブランチ work/1218-rsc-78・work/1219-rsc-79 は research-candidates.yml を変えている。この指示では research-candidates.yml を変えない

## 手順
1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1220-WKP-72 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1220-WKP-73` を足して push する。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に scripts/research_candidates.py・scripts/tests/test_research_candidates.py があるかを見る（work/1115-rsc-autowrite は重なっていても止まらず、重なる関数をログに書く）。RSC の作業ブランチにある一度きりのスクリプトのうち、`research()` を自分のループで回しているものの名前と数を、読むだけで確かめてログに書く（直さない）。
2. 共通の関数を足し、main をそれで回す。テスト（API はモック）で、上限に届かない回は順に調べたときと結果が同じこと、上限に届く回は上限を超えないこと、429 の扱いが変わらないことを確かめる。docs/notes の調べものの文書に、一度きりのスクリプトからの使い方（呼び方の例を数行）を書く。新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。
3. 作業ブランチで research-candidates を、書き込みの無い入力（dry-run）で手動実行して success を確かめる（書き込みの無い入力が無ければ、手動実行はせずにマージせず止まる）。所要を、同じ入力の直近の cloudflare の run と比べてログに書く。マージの条件をすべて満たせばマージし、#564 に、直したこと・所要の比べ・一度きりのスクリプトの数（RSC が使う形に直すと減る分の見込み）をコメントする。

## マージの条件（すべて満たすときだけマージする。1つでも満たさなければマージせずに判断待ちで止まる）
1. `python3 -m unittest discover -s scripts/tests` が通る
2. 作業ブランチで research-candidates を書き込みの無い入力で手動実行して success（外の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら満たす）
3. レビュー（往復は2回まで）で、直していない要修正の指摘が残らない
4. 差分が scripts/research_candidates.py・そのテスト・docs/notes の調べものの文書・docs/logs/・docs/decisions/ だけ（research-candidates.yml は変えない）
5. `origin/cloudflare` の取り込みで衝突しない（両方の変更が両立する衝突〈追記どうし・隣り合う行〉は両方を残して解いてよい。解いた後の該当箇所をログに引用する）

## 止まる条件
- #564 に他セッションの着手中コメントがある
- 並行にすると、上限に届かない回でも結果が順のときと変わる・上限を超えうる・429 の扱いが保てない（直さずに止まる）
- 新しい依存（パッケージ・外部 API）が要る（標準ライブラリの concurrent.futures などで足りなければ止まる）
- research-candidates.yml を変える必要がある（変えずに止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。マージの条件1〜5の結果を1行ずつ、手動実行の run の URL と所要の比べ、#564 のコメントの URL、一度きりのスクリプトの名前と数を書く
- 決定は docs/decisions/automation.md に足す（上の「決定」の全部）
- マージは冒頭の「マージ:」の行とマージの条件のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-WKP-73.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順1（着手前の確認と洗い出し）

- 冒頭の雛形の行: 欠けなし
- 同じ Chat-Ref のコミット: なし。`WKP` の重複: 既存の続きの指示（最初の指示ではない）
- #564 の他セッションの着手中コメント: なし。着手中: https://github.com/retroeater/mj/issues/564#issuecomment-7879018879
- CHAT-1220-WKP-72 の状態に「続き: CHAT-1220-WKP-73」を足した（6f3c5aeef8）
- 指示文の「--cap」は、実物では `--max-cost`（意味は同じ。実物の名前で書く）
- 未マージの `work/` ブランチのうち research_candidates.py とそのテストを変えるもの: work/1115-rsc-autowrite だけ。
  変えている箇所は `parse_args`・`run_sokuho`・`sokuho_label`・`sokuho_rows`・import 付近で、main の調べるループと `Budget` には触れていない（衝突の見込みは小さい）
- 単発のスクリプト（RSC のブランチで research() を自前のループで回すもの、読むだけ）: リモートに残るブランチでは 1本
  - scripts/oneoff_rsc79_check.py（work/1219-rsc-79。決まった問い4件を `rc.Budget(args.max_cost, MAX_USES)` で順に `rc.research(...)`、StopCalls で抜ける）
  - 12/12〜18 の大口（research_names.py・research_media.py・research_review.py）は、置かれていたブランチ（work/1214-rsc-prof・1216-rsc-72・1216-rsc-73・1216-rsc-74）がリモートに無く、手元にもオブジェクトが無いため読めない

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6ee48647）: https://github.com/retroeater/mj-logs/tree/main/guide/6ee48647

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ee48647/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ee48647/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ee48647/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ee48647/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ee48647/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ee48647/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e198a000.md

# CHAT-1201-PRP-34

- 着手日時: 2026-12-01
- 対象issue: #641・#654
- ブランチ: work/1201-prp-ex
- 着手時HEAD: 85bf13a16

## 指示

【Claude作成】Claude Code 向け指示：pro/ の個別ページの AI 検索の例文の候補を、本番の AI 検索で実際に聞いて答えを比べる（読むだけ。10問まで）
Chat-Ref: CHAT-1201-PRP-34
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（変えるのは docs/logs と docs/decisions だけ）
貼る時機: 本番の AI 検索の1日の枠（同じ接続元から10問）が戻ってから（CHAT-1201-PRP-32 が 2026-12-01 00:41 JST までに10問を使った。枠の数え方と戻る時刻は Code が `docs/notes/ask-worker.md` と Worker のコードで確かめ、足りなければ1問も送らずに、戻る時刻を書いて止まる）。同じ日に AI 検索へ質問する別の指示と重ねない
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-prp-ex を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-prp-ex origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-33 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1201-PRP-34` を足して push する。

## 目的
pro/ の個別ページの AI 検索の例文は「例：決勝に出たのは何回？」と決めていたが、CHAT-1201-PRP-32 の本番の答えで、決勝の回数に答えられていないと分かった（白鳥翔は最強戦の決勝の卓の回数だけ答え、鳳凰戦の決定戦は数えない。こばりしんは「この検索結果には決勝への進出回数は含まれておらず」）。例文を選び直すために、候補を本番で実際に聞いて、答えを並べる。コード・生成物・ワークフローは変えない。

### 決定（2026-12-01、平野さん）
- 個別ページの例文は、AI 検索を直すときに選び直す。候補を本番で試した結果を見て決める
- （2026-11-30 の決定。例文の条件）実名は入れない。画面を見ればすぐ分かること（次の対局など）は例にしない

### 前提（チャット側。平野さんの決定ではない）
- 今の本番の Worker は、ページの選手を文脈として受け取らない（PRP-29 は本番に入っていない）。そのため、候補の文の頭に選手名を付けた形（「<選手名>の…」）で `/top/` から聞いて、答えの形を見る。PRP-29 が入った後は、選手名の無い同じ文が、ページの選手について同じ道で答える見込み
- 選手は2人: 記録の多い選手（白鳥翔）と、鳳凰戦のリーグの成績だけの選手（こばりしん）。PRP-32 の1番・2番と同じ2人
- 候補は5つ（チャット側の案。2人×5つ＝10問で、1日の枠をちょうど使う）:
  1. これまでの成績は？
  2. これまでの最高成績は？
  3. 鳳凰戦の成績は？
  4. タイトルを取ったのは何回？
  5. 昇級したのは何回？
- 判定の観点: 事実が正しいか（データ〈`workers/ask/data-*.json`〉と照らす）／聞かれたことに答えているか（数えられないものを「含まれていない」と言う・聞いていないことを長く答える、は減点）／内部の言葉に近い言い回し（「この検索結果には」など）が出ないか／どちらの選手でも意味の通る答えになるか／個別ページの画面を見ただけでは分からないことか（`pro/<slug>/index.html` に同じ内容があるかを見る）
- 質問は UA に `mj-internal` を含めて送る。本番（ryoei.pro）へのリクエストは、AI 検索の10問を含めて、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）
- 例文が答えられない原因が Worker の型（数える仕組みが無い）にあるなら、どの型なら数えられるかを `workers/ask/` のコードで確かめ、その型に合う例文の案を2つまで足して書く（足した案は本番では聞かない。枠が無いため）

## 手順
1. 枠の数え方と残りを確かめる（足りなければ止まる）。`workers/ask/` の型（1回目の判定の型と引数）のうち、選手についての問いが通る道を表にする
2. 上の10問を本番で聞き、質問・答えの全文・カード・判定（観点ごと）を表にして `## 経過` に書く
3. 候補ごとのまとめ（2人の答えの良し悪し・例文としての向き不向き）と、Code の見立ての順位を `## 報告` に書く（**見立てであって決定ではない**と書き分ける）。上の「決定」を docs/decisions/pros.md に足す

## 止まる条件
- 1日の枠が10問に足りない（1問も送らずに、戻る時刻を書いて止まる）
- 途中で枠の上限（429 など）に当たった（そこでやめ、聞けた分だけ表にして、残りを「未確認の項目」に書く）
- この指示で変えてよいのは docs/logs・docs/decisions だけ。ほかを変える必要が出たら、変えずに「判断が必要なこと」に書く

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-34.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1201-prp-ex
- ログ: https://github.com/retroeater/mj/blob/work/1201-prp-ex/docs/logs/CHAT-1201-PRP-34.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-prp-ex
- 確認用URL: なし
- マージ: 未
- issue: #641・#654
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0406bad）: https://github.com/retroeater/mj-logs/tree/main/guide/a0406bad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/22450913.md

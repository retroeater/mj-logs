# CHAT-1223-AUT-05

- 着手日時: 2026-12-23
- 対象issue: なし（該当の issue は手順1で探す）
- ブランチ: work/1223-aut-result
- 着手時HEAD: 7b85ae0089

## 指示

【Claude作成】Claude Code 向け指示：決勝が終わったのに結果がシートに入っていない大会を、翌朝から朝の報告に出す
Chat-Ref: CHAT-1223-AUT-05
マージ: 条件つき承認
貼る時機: いつでも（CHAT-1223-AUT-04 は 2026-12-23 09:01 JST に cloudflare へ入った。origin/cloudflare の `scripts/count_waiting.py` に `OVERRIDES` があることを0章の後に確かめ、無ければ止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aut-result を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aut-result の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-aut-result を使う（マージ済みの work/1223-aut・work/1223-aut-wait・work/1223-aut-notice は使わず、origin/cloudflare から新しく分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
大会の結果の反映は手作業で、忘れても気づく仕組みがカレンダーの手入力の予定しか無い。連盟の予定表の決勝・決定戦の日と、結果のシートを毎朝比べ、まだ入っていない大会を朝の報告の「15. 平野さんの入力待ち」に出す。
決定（2026-12-23、平野さん）

* 自動化の改善案20個の4番「成績の反映待ちを予定表から自動で知らせる」（採ることは CHAT-1223-AUT-03 で docs/decisions/automation.md に記録済み）は、決勝・決定戦の日の翌朝から知らせる。入力するまで毎朝出す（3日後から・7日後からは採らない）

前提（チャット側。平野さんの決定ではない）
事実（2026-12-23 に cloudflare の d05af98 で確かめた）:

* 予定表のブックは `scripts/lib/yotei.py`。件名から大会は `event_of()`（`EVENTS` の名前）、決勝かどうかは `category()`（女流桜花・鳳凰戦は「決定戦」、ほかは「決勝・決定戦」）、期は `KI_RE`・`KANJI_KI` で読める。【2】に「日付・件名・大会・分け」の列がある
* title/ のページは「タイトル」シートの「表示」が Y の行から作る。大会の改称は `lib/taikai_names.py`
* 女流桜花の期の成績は「桜花」シートで、進行中の期は「表示」が全行 N（#744。2026-12-23 時点で open）。期限は、女流桜花がプレーオフの最終日、WRC-R がトーナメントの日（docs/decisions/houou.md の CHAT-1211-MOK-01）
* 15節は `scripts/count_waiting.py`（run-daily のジョブ `waiting`）が数え、`scripts/morning_report.py` が書く

チャット側の案（同じ目的なら実物に合わせて変えてよい。選んだ理由をログに書く）:

* 新しいジョブは足さず、`count_waiting.py` に項目を1つ足す
* 判定: 予定表の決勝・決定戦の予定を（大会, 期）でまとめ、その最後の日が昨日以前で、「タイトル」シートにその大会・期の「表示」Y の行が無いものを「反映待ち」とする。複数日の決勝は最後の日で見る（途中の日の翌朝には出さない）
* 期のリーグの成績のシートもある大会（女流桜花・WRC・WRC-R）は、そのシートにその期の「表示」Y の行が無ければ、同じ行に「リーグの成績も未反映」のように添える。鳳凰戦は、鳳凰位決定戦の結果（「タイトル」シート）だけを見る
* 対象は title/ に載せている大会だけ（「タイトル戦」シートの区分・状態で決まる。docs/notes/title-pages.md「ページと生成」）。`EVENTS` にあっても載せていないもの（プロアマ、お正月特番、JPMLリーグなど）は数えない。`EVENTS` と title/ で名前が違う大会（例: 「帝王戦」と「小島武夫杯帝王戦」）は、対応を決めて突き合わせ、載せている大会なのに対応の無いものが出たらテストか実行で分かるようにする
* 期の無い大会（年で数える大会）は、年で突き合わせられるなら入れ、できなければ外して、外した大会名をログと docs に書く
* 件名の「決定戦」でも優勝を決める対局でないもの（挑戦者決定戦、代表決定戦など）は外す。実物の件名の一覧で確かめる
* さかのぼるのは直近1年まで。古い未入力は棚卸しの話なので、この知らせに混ぜない
* 出し方の見本（例）: `- 結果の反映待ち（決勝・決定戦の翌朝から）: 1件（第21期女流桜花〈決定戦 11/23〉）`。0件の行も出す。件数が多いときは新しい順に10件まで書き、残りは「ほか N件」
* 公開の morning.md とログに出してよいのは、大会の名前（`EVENTS` の決まった名前）・期・決勝の日・件数だけ。件名の原文・人の名前・ブックの ID は出さない。鍵を渡すジョブのログで値が伏せられない形にする（AUT-02 の経過）

手順

1. 同じ論点の open issue（クローズ済みも含めて検索）と、未マージの work/ ブランチとの重なり（`scripts/count_waiting.py`・`scripts/morning_report.py`・`scripts/lib/yotei.py`）を確かめる。#744 には着手しない（読むだけ。コメントも書かない）
2. 項目を作り、テストを足す（決勝の翌日・当日・複数日の途中・もう入っている期・「表示」N・改称前の大会名・漢数字の期・期の無い大会・優勝を決めない「決定戦」・1年より前・読めないとき）。docs/notes/github-actions.md の15節の説明と、docs/notes/yotei-sheet.md の使い道の説明を合わせる
3. 全テスト・自己レビュー（docs/notes/self-review.md）・check-assets の手動実行・作業ブランチでの run-daily の手動実行（`scheduled` は付けない）を行い、15節の7項目の出力をログに写す。出た大会を1件ずつ、本当に未反映か（「タイトル」シートと title/ のページ）を確かめてログに表で書く。条件を満たせばマージする

止まる条件

* 上の「事実」と実物が食い違う、または同じ論点の issue・未マージのブランチがある
* 実物で確かめて、反映済みの大会が「反映待ち」に出る誤りが、直しても残る
* 反映待ちが10件を超える（判定の誤りか、さかのぼる範囲の見直しが要る）
* 未マージの work/ ブランチが、変える関数の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 毎朝動くジョブが増える、新しい Secret・権限・依存が要る、シートへの書き込みが要る
* 手動実行は、スプレッドシートを読み書きする実行（ほかのセッションの分・ページの再生成を含む）が無いことを見てから起動する。15分待っても空かなければ、起動せずに報告する。起動した後にほかの実行が重なり、変えていないジョブだけが Sheets API の 429 で失敗したときは止まらず、ログに書く
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AUT-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c2ac3526.md

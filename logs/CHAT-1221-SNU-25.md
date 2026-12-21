# CHAT-1221-SNU-25

- 着手日時: 2026-12-21
- 対象issue: なし（#754 の案2 の振り返りの調べ。issue にはコメントしない）
- ブランチ: work/1221-snu-chk
- 着手時HEAD: 6102685b62

## 指示

【Claude作成】Claude Code 向け指示：SNS ブック【3】の X画像URL を消す前に確かめる手段と、2026-12-21 の写真の抜けの原因2つを調べる（調査だけ）
Chat-Ref: CHAT-1221-SNU-25
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snu-chk の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snu-chk を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#754 の案2（SNS ブック【3】の X画像URL のセルを消して取り直す）の振り返りで、分からないまま残った3点を調べる。結果で、docs/notes/sns-book.md の注意の文（CHAT-1221-SNU-24 で足した）を直すか、作りを直すかを決める材料にする。コード・生成物・シート・文書（ログのほか）は変えない。ワークフローは動かさない（過去の run のログを読むだけ）。issue にはコメントしない。
決定（2026-12-21、平野さん）

* この調査の指示を作ってよい（チャットで「よい」）

前提（チャット側。平野さんの決定ではない）

* 事実の出どころは CHAT-1221-SNU-22 のログ（「手順1」「前提との食い違い2」）。チャット側は mj を読めないので、下の「分からない点」はどれも未確認
* 調べる3点:
   * (1) セルを消す前に、今の X のアイコンが【3】の URL と同じかを、シートに書かずに確かめる手段があるか。update-sns-book.yml の mode（check・dry_run つきの update など）と `scripts/update_sns_book.py` を読み、今の作りでできること・できないことを書く。できないなら、足すとしたらどこに何を足すかの案（大きさの見積もりつき。実装はしない）。X API の呼び出しの数と費用の見込みも書く
   * (2) 小山剛志・馬場裕一は、【3】のセルが 2026-12-20 12:47 ごろ〜12-21 04:00（run-daily #90）の間ずっと空だったのに、生成物の写真が変わらなかった（SNU-22 の表）。一方、残り 24 人は 12-21 08:56〜08:57 の再生成（regenerate-page #1543、e1e72e0f5a）で写真が消えた。この差の理由。その間に cloudflare で SNS ブックを読む再生成が走ったか（run の一覧とコミットで）、走ったならなぜ2人の写真が残ったか（前の値を残す作り・キャッシュ・読むタブの違いなど）を、コードの関数名と行で書く
   * (3) regenerate-page #1543 のきっかけは「CHAT-1221-PRP-196 の docs のコミット（b682d2e5cc）の push」とログにある。docs だけの push で、なぜ 470 ファイルの再生成（全ページに見える）が走ったか。push の範囲（`github.event.before`〜`github.sha`）にほかのコミットが入っていたか、検知の条件のどれに当たったかを、run のログと regenerate-page.yml で確かめる
* 結果から、次の問いへの答えの案も書く（決めるのは平野さん）:
   * docs/notes/sns-book.md の注意の文（「セルを消してから取り直すまでの間にほかの再生成が走ると、その間は写真の無い形が本番に出る。消したらすぐに update-sns-book を手動で起動する」）は、事実に合っているか。直すならどう直すか
   * 空から元と同じ URL に戻ったときも「値が変わった」と数えて全ページの再生成を呼ぶ作りを、直す値打ちがあるか（直す所と大きさの見積もり）

手順

1. `scripts/update_sns_book.py`（`x_cell()` と、ページが使う値が変わった人を数える所）・update-sns-book.yml・regenerate-page.yml・最強戦の生成が SNS ブックの画像を読む所を読む
2. 2026-12-20 12:40〜12-21 09:10（JST）の cloudflare の run（regenerate-page・update-sns-book・run-daily・regenerate-saikyo）を REST で一覧にし（run 番号・時刻・きっかけ・結論・コミット）、(2)(3) を確かめる。ジョブのログは必要な run だけ読む
3. (1)(2)(3) の答えと、上の2つの問いへの答えの案をログに書く。分からないまま残る点は「未確認の項目」に書く

止まる条件

* 貼る時機・着手前の確認で食い違いがある
* 調べるだけで済まず、ワークフローを動かす・コードを直す・シートに書かないと答えられない（しないで、何が要るかを報告する）
* run のログが保存の期間を過ぎて読めない（読めた範囲で報告する）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNU-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed5dec7d）: https://github.com/retroeater/mj-logs/tree/main/guide/ed5dec7d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed5dec7d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed5dec7d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed5dec7d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed5dec7d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed5dec7d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed5dec7d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md

# CHAT-1223-CAP-02

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-cap-batch
- 着手時HEAD: bcdc0f96b3

## 指示

【Claude作成】Claude Code 向け指示：調べものを Message Batches API で回せるようにする
Chat-Ref: CHAT-1223-CAP-02
マージ: 条件つき承認
貼る時機: CHAT-1223-CAP-01 の完了または判断待ちの後（同じセッションで続ける場合。01 のマージは待たない）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-cap-batch を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-cap-batch の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-cap-batch を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
急がない調べもの（`scripts/research_candidates.py`）を Message Batches API で回せるようにし、トークンの費用を半分にする。
決定（2026-12-23、平野さん）

* Claude API を使った改善案20個のうち、3（調べものの Batch API での実行）を採用。指示文を作ってよい（20個への回答の全体は CHAT-1223-CAP-01 が docs/decisions/features.md に記録する）

前提（チャット側。平野さんの決定ではない）

* 公式の文書（https://platform.claude.com/docs/en/build-with-claude/message-batches ）を WebFetch で読んだ内容の要約（2026-12-23。原文は着手時に確かめる）: Web 検索・Web 取得は Batch でも使える。`pause_turn` で返ることがあり、続きは次の要求で送る。多くは1時間以内に終わり、24時間で期限切れ。結果は29日取れる。支出の上限を少し超えることがある。Web 検索の1回ごとの料金が割り引かれるかは書かれていない
* チャット側の判断:
   * 今の逐次・並行の呼び方は残し、Batch は入力で選ぶ。既定は変えない。毎朝の種別 D（API を使わない）には影響させない
   * ジョブを待たせない形にする: 送る回と受け取る回を分け、受け取る回は送った Batch を指定して起動する。対象の照合・確度・候補タブへの追記は今と同じ道筋を通す
   * 費用は、トークンを半額・Web 検索を定価で数える。途中で止められないので、送る前に全件の最大の見込みを `max_cost` と比べ、超えるなら送らない
   * `pause_turn` と答えの無い対象の続きは、受け取る回で今の呼び方で送ってよい（この分は定価で数える）。期限切れ・エラーの対象は、候補タブに書かずに名前を出す
   * モデルの一覧（5.5 系）は変えない（2026-12-22 に、調べものの 5.6 での調べ直しはしないと決まっている）
* 調べものを当たり率で自動停止する案（docs/decisions/automation.md の 2026-12-22 の採用、未実装）は、Batch では途中で止められない。この指示では実装せず、1回に送る件数の上限を持たせて、少数で当たりを見てから残りを送れるようにする

手順

1. 公式の文書の原文で上の要約を確かめ、今の要求の組み立て（ツール・`strict`・citations）が Batch でそのまま送れるかを確かめる
2. 実装とテスト。結果の順番の入れ替わり・日本語の対象キー（`custom_id` に使えない）・`pause_turn`・期限切れ・一部だけの失敗・同じ Batch を2回受け取ったときに行が重ならないことを、作り物の応答で確かめる。使い方を docs/notes/research-candidates.md に書く（規則は足さない）
3. 作業ブランチで、候補タブに書かない試しを、同じ対象5〜10件・同じモデルで今の呼び方と Batch の両方で1回ずつ行う。件数・確度・検索の回数・トークン・費用・終わるまでの時間を表にして報告する。Batch が15分で終わらなければ、待たずに受け取りを後の節目に回す

止まる条件

* 原文が上の要約と食い違い、作り方が変わる（Web 検索・取得が Batch で使えない、今のツールの組み合わせを受け付けない など）
* 試しで、Batch の応答から今と同じ照合（出典の本文と引用文の突き合わせ）ができない
* この指示の API の費用の合計が $2 を超える見込みになった
* 新しい Secret・新しいワークフローが要ると分かった
* 差分が `scripts/research_candidates.py`（とその部品）・テスト・`research-candidates.yml`・`run-daily.yml` の渡す入力・docs のほかに及ぶ
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* Claude API が、ワークスペース・組織の支出の上限かクレジットの不足で断った（上限を上げる・別のキーに替えることはしない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（かかった費用の実額を書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-CAP-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/572ae724.md

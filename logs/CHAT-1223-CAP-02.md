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

## 経過

### 1. 着手前の確認

- 指示欄の末尾は指示文の末尾と一致。同じ Chat-Ref のコミットなし。`CAP` はこのセッションの識別子（01 は完了・マージ済み）。対象の issue は無い。`CHAT-1223-XPI-01` の後に `scripts/research_candidates.py` を変えている未マージのブランチも無い。`docs/notes/github-actions.md` は work/1103-ryo5・work/1223-aut-sheets が変えているが、この指示では触らない
- 前提の食い違い: 「当たり率で自動停止する案は未実装」とあるが、同じ日の CHAT-1223-SLM-03 で実装済み（docs/notes/research-candidates.md「当たり率で止まる」）。作り方は変わらない（Batch の途中では止めず、1回に送る件数の上限を持つ）ので止まらずに進めた。今ある基準は、送る前にだけ見る
- マージは条件つき承認。Batch は入力で選んだときだけ動き、費用は同じ対象なら減るので、「止めるもの」に当たらない

### 2. 公式の文書（2026-12-23）

| 確かめたこと | 結果 |
|---|---|
| Web 検索・Web 取得 | 使える（"Tool use, including all server tools (web search, web fetch, …)"）。版の制限は書かれていない |
| 受け付けないもの | `stream`・`speed`・`fallbacks`・`max_tokens: 0`・Async tools など。`strict`・citations・クライアント側のツールの制限は無い（下の試しで今の要求のまま通った） |
| 料金 | トークンは半額。Web 検索は "priced the same as those in regular Messages API requests"（要約の「書かれていない」は web-search-tool のページに書かれていた。定価で数える前提と一致）。キャッシュの倍率とは重なる |
| 時間・期限・保持 | 多くは1時間以内、24時間で期限切れ、結果は29日 |
| 支出の上限 | "batches might go slightly over the spend limit" |
| `custom_id` | `^[a-zA-Z0-9_-]{1,64}$` |
| 結果 | 順番は送った順と限らない。期限切れ・エラーは課金なし |
| `pause_turn` の続き | 応答をそのまま足して次の要求で送る（server-tools）。続きを Batch と今の呼び方のどちらで送ってもよいという記述は、取得の道具の要約にだけ出た（原文は確かめられていない） |

### 3. 実装

- 入力 `batch`（`send` / `msgbatch_…`）。`send` は1要求目だけを1つの Batch で送って終わる。受け取る回は、送った回のモデル・回数・`recheck` と対象を `custom_id` の符号から読み、`choose()`・`research()`・照合・候補タブへの追記は今の道筋を通す
- 1要求の中身は `request_params()` に、応答の扱いは `research()` の `take()` にまとめ、今の呼び方と Batch で同じものを使う
- 2回受け取っても行が重ならない仕組み: 今までの「同じモデルの行があれば飛ばす」と、備考の末尾の「（Batch ID）」（`recheck` で送ったときに要る）

### 4. 試し（候補タブに書かない。Haiku 5.5、種別 A、検索・取得 2回）

1組目はまだ調べていない8人、2組目は読みが公開されている5人（1組目がほぼ「見つからない」で、出典の照合を確かめられなかったため足した）。書かないために、作業ブランチに一時コミット（3f0ad87dd2・c955d01d4a）を置き、終わって戻した（`git diff ebd5c6b025 -- scripts .github` は空）。

| | 8人・今の呼び方 | 8人・Batch | 5人・今の呼び方 | 5人・Batch |
|---|---|---|---|---|
| 実行 | 51235819889 | 送る 51235793868・受け取る 51236790317 | 51236384597 | 送る 51236263763・受け取る 51236510501 |
| 照合済み・未照合・見つからない | 0・0・8 | 0・1・7 | 1・4・0 | 2・3・0 |
| 要求（続きを含む） | 8 | 8（続きなし） | 5 | 5（続きなし） |
| 検索・取得 | 15・10 | 16・12 | 9・6 | 10・6 |
| 入力・出力トークン | 549,496・7,512 | 586,580・8,151 | 349,049・6,974 | 386,762・6,941 |
| 費用 | $0.2542 | $0.2156 | $0.1284 | $0.1211 |
| うちトークン | $0.1042 | $0.0556 | $0.0384 | $0.0211 |
| うち検索 | $0.15 | $0.16 | $0.09 | $0.10 |
| 時間 | 45秒 | 2.2分（送ってから終わるまで） | 64秒 | 1.6分 |

- トークンの費用はほぼ半分になった。ただし Haiku では Web 検索（$0.01／回、割引なし）が費用の6〜8割を占めるので、全体では 6〜15% の減りにとどまる。トークンの単価が高い Sonnet・Opus ほど効く
- 照合: Batch の応答にも開いたページの本文が入り、引用文との突き合わせで「照合済み」が2件出た。止まる条件に当たらない
- 終わる前の Batch を受け取ると「まだ終わっていない」で終わることも確かめた（51235984406）
- API の費用の合計: $0.7193（$2 の内）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 548232be）: https://github.com/retroeater/mj-logs/tree/main/guide/548232be

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/572ae724.md

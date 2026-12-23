# CHAT-1223-AUT-11

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1223-aut-daily
- 着手時HEAD: 860be6aeb9

## 指示

【Claude作成】Claude Code 向け指示：SNS の値が変わらない朝も、毎朝の運行で全ページを作り直す
Chat-Ref: CHAT-1223-AUT-11
マージ: 承認済み（チャットで）。条件は、下の「止まる条件」に1つも当たらないこと
貼る時機: いつでも（CHAT-1223-AUT-09 の判断待ちへの回答と続き）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aut-daily を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aut-daily の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-aut-daily を使う（work/1223-aut… のほかのブランチは使わず、origin/cloudflare から新しく分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
どのシートを直しても、翌朝には本番のページに出るようにする。今は、SNS スプレッドシートの使う値が変わった朝だけ全ページを作り直していて、月6〜7日は翌朝に出ない（CHAT-1223-AUT-09 のログの `## 経過`「前提の食い違い」）。
決定（2026-12-23、平野さん）

* CHAT-1223-AUT-09 の「判断が必要なこと」は案A: SNS の値が変わらない朝も、毎朝の運行で全ページを作り直す。改善案20個の13番の「変わったシートを検知し、関係するページだけを作り直す形にする」（docs/decisions/automation.md の CHAT-1223-AUT-07 の節）を置き換える
* 増える使用量は月30〜35分の見込みと知ったうえで、確認がすべて通れば cloudflare にマージしてよい

前提（チャット側。平野さんの決定ではない）

* 変えるのは、定期実行（`scheduled` が真）で `update-sns-book.yml` の mode `update` が動くときの、ジョブ `regenerate` の動く条件が中心の見込み。実物に合わせて、小さく済む形を選ぶ
* 守ってほしいこと:
   * 手動実行・dry_run・mode が `update` 以外のとき・月次の運行から呼ばれたときの動きは変えない
   * ジョブ `update` が失敗した朝も、全ページの再生成は動かす（SNS の更新の失敗で、シートの直しが出なくならないように）。取り消したときは動かさない。失敗そのものは今までどおり知らせる
   * 月曜の週次の再生成と手動の実行は変えない
* 変わったシートを見つける仕組みは作らない。対応表（`scripts/page_reads.json`）は、手で引くためと検査のために今のまま残す

手順

1. 同じ論点の open issue と、未マージの work/ ブランチとの重なりを確かめる。起票は要らない（関係する issue が無いため、経過はこのログに書く）。`update-sns-book.yml` を呼ぶ側と、呼ばれ方ごとに `regenerate` が動くかどうかの前後の表をログに書く
2. 条件を変え、テストを足す（呼ばれ方ごとに動く・動かないを、条件を戻すと落ちる形で確かめる）。`docs/notes/sns-book.md`・`docs/notes/github-actions.md` と、「変わった日だけ」と書いてある所を検索して合わせる（規則は足さない）。CHAT-1223-AUT-09 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1223-AUT-11` を足す
3. 作業ブランチで run-daily の手動実行（`scheduled` は付けない）を1回行い、全体が通り、`sns / regenerate` が今までどおり動かないことを見る。全テスト・check-assets・自己レビュー（docs/notes/self-review.md）の後にマージする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。03:30 JST から定期の run-daily が終わるまでは起動しない。Sheets API の 429 や一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。
止まる条件

* 前提が食い違う、同じ論点の issue がある、他セッションの着手中コメントがある
* 未マージの work/ ブランチが `.github/workflows/update-sns-book.yml`・`run-daily.yml` の同じジョブを変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 増える使用量の見込みが月50分を超える
* 手順1の表で、定期の mode `update` のほかの呼ばれ方の動きが変わる
* 新しい Secret・権限・ワークフロー・依存が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「未確認の項目」に、翌朝の本番で見るもの（ジョブの名前と、SNS の値が変わらなかった朝だと分かるログの行）を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AUT-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確かめ

- 「指示」欄の末尾は指示文の末尾と一致。同じ Chat-Ref のコミット 0件。冒頭の雛形の行の欠けはなし
- 同じ論点の open issue は無い（REST の検索を3通り）。起票はしていない
- 未マージの work/ で `update-sns-book.yml`・`run-daily.yml` を変えているものは無い。`docs/notes/github-actions.md` は work/1103-ryo5・work/1223-aly-axe・work/1224-gdi が別の行を変えている（止まらない）

### 呼ばれ方ごとの前後（ジョブ `regenerate` が全ページを再生成するか）

`update-sns-book.yml` を呼ぶのは `run-daily.yml`（ジョブ `sns`）と `run-monthly.yml`（ジョブ `xmetrics`）と、画面からの手動。

| 呼ばれ方 | 前 | 後 |
|---|---|---|
| run-daily の定期（mode `update`）で、値が変わった | 動く | 動く |
| 同じく、値が変わらない | 動かない | **動く** |
| 同じく、ジョブ `update` が失敗した | 動かない | **動く**（`update` の失敗は今までどおり残り、運行は失敗になる） |
| 同じく、取り消した | 動かない | 動かない |
| run-daily の手動（mode `check`・dry_run） | 動かない | 動かない |
| run-monthly の定期・手動（mode `metrics`） | 動かない | 動かない |
| 手動の `update`・`init`（書く実行） | 成功して値が変わったときだけ | 同じ |
| 手動の `check`・`note`・`updates`・dry_run | 動かない | 動かない |

入力 `scheduled` を手で付けて mode `update` を選ぶと定期と同じに動く（入力の説明は「手では付けない」）。

### 変えたもの

- `update-sns-book.yml` のジョブ `regenerate` の条件の1行だけで済んだ。権限・Secret・ジョブは足していない
- 検査: 呼ばれ方の表をテストにした（`test_run_monthly.py` の `test_regenerate_per_caller`）。元の条件に戻す・`!cancelled()` を外す・mode の条件を外す・`update` の成功の条件を外す、の4通りで落ちることを確かめた。前の「条件は変わらない」のテストは、決定で仕様が変わったので置き換えた
- 「変わった日だけ」「週次だけ」と書いてあった文書とコメントを合わせた。「最強戦」シートを直した日に依頼で手動実行する決まり（2026-12-12 の決定）は、そのまま残した
- 残した古い説明（どれもコメント）: `scripts/lib/pro_search.py`・`generate_live_pages.py`・`generate_quiz_pages.py`・`generate_top_page.py`（変えると push で再生成が起動するため）と、`regenerate-page.yml` のジョブの打ち切りの説明

### 使用量の見込み

直近45日で動かなかった朝は13日（月9日ほど）、直近30日では7日。1回は約5分（2ジョブの切り上げ）なので、月35〜45分ほど増える。止まる条件の50分の内。

### 確かめ

- 全テスト 4403件・失敗0、JS pass 541・fail 0（最後の文書の直しの前）
- 自己レビュー（新しいサブエージェント、2往復）:

| 回 | 指摘 | 扱い |
|---|---|---|
| 1 | 要修正なし。提案: 古い説明が残っている所 | 文書とテストのコメントは直した。スクリプト・`regenerate-page.yml` のコメントは上のとおり残した |
| 2 | 要修正なし。提案: 帰り道の新しい回は、毎朝の再生成だけでは出ない | `top-page.md` に書いた。`video-exam.md` の「週次の再生成で反映」も直した（どちらも文書だけ） |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2fbb84a1）: https://github.com/retroeater/mj-logs/tree/main/guide/2fbb84a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/860be6ae.md

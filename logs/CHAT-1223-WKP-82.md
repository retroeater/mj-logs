# CHAT-1223-WKP-82

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-wkp-cost
- 着手時HEAD: af496bf0fa

## 指示

【Claude作成】Claude Code 向け指示：朝の報告の6節に、Actions の月末の請求の見込みと、予算 $50 に届く日を出す

Chat-Ref: CHAT-1223-WKP-82

マージ: 承認済み（チャットで。条件つき。条件は「止まる条件」の「マージの条件」）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-wkp-cost を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-wkp-cost の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-wkp-cost を使う（origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Actions の請求が予算（$50）に届くと、毎朝の運行も月末まで止まる。朝の報告で、届く前に気づけるようにし、目標（月 $30）を超えそうかも分かるようにする（#564）。

### 決定（2026-12-23、平野さん）
- 朝の報告に出すのは「$50 に届く日」と「目標の $30 を超える見込みか」で、分けて書く（予算 $50・目標 月 $30 の決定は docs/decisions/automation.md の CHAT-1223-WKP-81 の節）
- この指示は、マージの条件をすべて満たせば Code が cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 案そのものの採用は 2026-12-22 の決定で、docs/decisions/automation.md の CHAT-1223-WKP-81 の節（改善案の2）と、CHAT-1222-SLM-01 の決定の節（案6「朝の報告に月末の着地見込み〈$〉を出す」）に記録がある。中身が同じなので、この1本で両方を済ませる（チャット側の判断。平野さんに伝えた）
- 貼っていない CHAT-1223-WKP-80 の作り直し。80 は欠番
- 今の作り（2026-12-23 に cloudflare で読んだ）:
  - `scripts/actions_usage.py` の `job_minutes()` は、ジョブごとに1分へ切り上げ、`ubuntu-slim` のジョブに `SLIM_RATIO`（1/3）を掛ける。mj-logs の `actions/usage.json` の日ごとの `minutes` は `ubuntu-latest` の分にそろっているので、金額は `minutes` × $0.006 で出せる。`usage.json` の形も数え方も変えなくてよい
  - `scripts/morning_report.py` の `usage_lines()` が6節を書く。前日が 240分以上か、月の累計が含まれる分の 50%・75% を超えたときだけ出し、どちらでもなければ「なし」。月の初日の朝は前月の累計になる
- 単価は1分 $0.006（`ubuntu-latest`）・$0.002（1-core）。GitHub の文書「Actions runner pricing」の要約で読んだ。Pro に含まれるのは月 $18（3,000分 × $0.006）
- チャット側の案（目的が同じなら、実物に合わせて変えてよい）:
  - 請求の見込み ＝（月の累計の分 ＋ 締まった直近7日の1日平均 × 月の残りの日数）× $0.006 − $18（0 を下回れば $0）。直近7日は前の月の日を含んでよい。締まった日が7日に足りなければ、ある日だけで平均する
  - $50 に届く日 ＝ 累計の金額が $18 ＋ $50 に達する見込みの日。月の中で届かなければ「届かない見込み」。既に達していれば「届いた見込み」
  - 行の見本: 「- 1月の請求の見込み（見積もり）: 約 $34。目標 $30 を超える見込み。予算 $50 には届かない見込み」「- 1月の請求の見込み（見積もり）: 約 $62。目標 $30 を超える見込み。予算 $50 に 1/27 ごろ届く（届くと毎朝の運行も月末まで止まる）」
  - 見込みが目標 $30 を超える日は、今の条件に当たらなくても6節を出す。今の条件で出る日にも同じ行を添える。どちらにも当たらなければ今までどおり「なし」
  - 月の途中の日がそろわない（集計中の）ときは、見込みを出さず「集計中」と書く。月の初日の朝は、前月の請求の見積もり（見込みではなく累計から）を書く
  - 目標・予算・単価・含まれる額は、それぞれ定数1つ。12月は予算が $70 なので、この行は 2027年1月の分から出す（始まりの月の定数。2027-01-01 の朝は前月＝12月の分なので出さず、初めて出るのは 2027-01-02 の朝）
- Billing の画面は UTC の日で数えるので、額は少しずれる
- 朝の報告の skill は6節の行を「なし」でなければそのまま1行ずつ転記する（チャット側で skill を読んで確かめた。skill の変更は要らない）
- 未マージの work/1223-aut-wait・work/1223-ykw-morning が `scripts/morning_report.py` の別の関数・節の数と docs/notes/github-actions.md の隣の行を変えている（2026-12-23 に読んだ。`usage_lines()` は変えていない）

## 手順
1. 上の「今の作り」を実物で確かめ、食い違えば止まる。`usage_lines()` に見込みの行を足し、`scripts/morning_report.py` の6節の見出し（出る条件の説明）と docs/notes/github-actions.md の6節の説明を直す
2. 検査を `scripts/tests/test_actions_usage.py` に足す: 目標の下／目標の上で予算の下／予算に届く（届く日）／既に届いた／締まった日が7日に足りない／集計中／月の初日の朝／12月の分では行が出ない／今の条件に当たらないが目標を超える日に6節が出る。足した検査が、直す前のコードで落ちることを確かめる
3. mj-logs の今の `actions/usage.json` を読み、日付を 2027年1月に置き換えた作り物（リポジトリに入れない）で6節を出し、出た行をログに引用する。1日 316分・220分・480分 が続く場合の3つで、手計算と合うことも示す

## 止まる条件
- #564 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが、`usage_lines()` か `scripts/actions_usage.py` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- `actions/usage.json` の形・API の呼び出しの数を変える必要が出た
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- マージの条件（1つでも満たさなければ、マージせずに判断待ちで止まる）:
  1. テストがすべて通り、check-assets の手動実行が success
  2. レビューで直すべき指摘が残っていない
  3. 差分が、`scripts/morning_report.py`・`scripts/actions_usage.py`・`scripts/tests/`・docs/notes・docs/decisions・docs/logs だけ
- 外のサイト・API への一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手順3で出た3つの行を `## 報告` にも引用する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-82.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 指示欄の末尾は「この行が指示文の最後の行です。」で一致。同じ Chat-Ref のコミットは無い。雛形の行の欠けも無い
- #564 は open で、他セッションの着手中は無い（最後の SLM-02 はマージ済み、WKP-81 は完了）
- 未マージのブランチ: `usage_lines()`・`scripts/actions_usage.py` を変えているものは無い。work/1223-aut-wait・work/1223-ykw-morning は `scripts/morning_report.py` の別の関数と `import re`、docs/notes/github-actions.md の6節の近くの行を変えている（後からマージする側で、隣り合う行の衝突が起こりうる）
- 「今の作り」（`job_minutes()`・`usage_lines()`・`usage.json` の形）は指示文のとおり

### 変えたこと
- `scripts/actions_usage.py`: 単価・含まれる額・目標・予算・始まりの月・平均の日数の定数と、分から額を出す `bill()`。`usage.json` の形・数え方・API の呼び出しは変えていない
- `scripts/morning_report.py`: `bill_line()` を足し、`usage_lines()` で累計の行の次に出す。見込みが目標を超える日は、今の条件に当たらなくても6節を出す。見出しの説明も直した
- 額は整数に丸めて書くが、目標を超えるかは丸める前の額で決める（$30.4 は「約 $30。目標 $30 を超える見込み」になる）
- 月の初日の朝は「1月の請求（見積もり）: 約 $41。目標 $30 を超えた。予算 $50 には届かなかった」の形

### 検証
- 足した検査13件のうち12件が、直す前のコードで落ちた（失敗9・エラー3）。残り1件は「12月の分では行が出ない」で、直す前も行が無いため通る。直した後は全テスト 3,906件が通る
- mj-logs の `actions/usage.json`（12/22 まで締まっている）の日付を31日ずらした作り物で、1/16 の朝の6節を出した。手計算と一致

| 1日の分 | 手計算の請求 | 予算に届くまで | 出た行 |
|---|---|---|---|
| 316 | (316×31)×0.006−18 = 40.78 | 35.9日（月内に届かない） | - 1月の請求の見込み（見積もり）: 約 $41。目標 $30 を超える見込み。予算 $50 には届かない見込み |
| 220 | (220×31)×0.006−18 = 22.92 | 51.5日（月内に届かない） | - 1月の請求の見込み（見積もり）: 約 $23。目標 $30 を超えない見込み。予算 $50 には届かない見込み |
| 480 | (480×31)×0.006−18 = 71.28 | 23.6日（1/24） | - 1月の請求の見込み（見積もり）: 約 $71。目標 $30 を超える見込み。予算 $50 に 1/24 ごろ届く（届くと毎朝の運行も月末まで止まる） |

- 12月の 1〜22日の実際の分をそのまま1月に置くと、1/23 の朝は「約 $48。目標 $30 を超える見込み。予算 $50 には届かない見込み」

### レビュー（新しい文脈のサブエージェント、1回）
要修正なし。別に書いた計算と乱数の4万通りで突き合わせ、2027-01-01 の朝までの6節の行が直す前と同じことも確かめた。

| 指摘 | 扱い |
|---|---|
| 提案: 直近7日が 0分の検査が無い | 足した（検査は計14件） |
| 提案: 「約 $30。目標 $30 を超えた」のように、丸めた額と判定が食い違って見えることがある | 見送り（見本の書き方に合わせた。判定は丸める前の額） |
| 提案: 目標を 0.5セント未満だけ超える額は「超えない」になる | 見送り（見積もりなので影響しない） |

### マージ
- cloudflare を取り込み（衝突なし）、取り込み後の 9216cd8b6e で Python 3,910件がすべて通り、check-assets の手動実行も success https://github.com/retroeater/mj/actions/runs/51119958901
- 差分は指定の範囲だけ。#564 に他セッションの新しい着手中は無い
- push の範囲: `08fe82cae9..9216cd8b6e`。Workers Builds のチェックは success（公開ページは変わらない）

## 報告

- 状態: 完了
- ブランチ: work/1223-wkp-cost
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-WKP-82.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-wkp-cost
- 確認用URL: https://github.com/retroeater/mj-logs/blob/main/actions/morning.md （6節。請求の行は 2027-01-02 の朝から出る）
- マージ: 済（9216cd8b6e）
- issue: #564（着手・完了のコメント。閉じていない）
- 6節に出る行（mj-logs の usage.json の日付を1月に置き換えた作り物、1/16 の朝。手計算と一致）:
  - 1日 316分: 「- 1月の請求の見込み（見積もり）: 約 $41。目標 $30 を超える見込み。予算 $50 には届かない見込み」
  - 1日 220分: 「- 1月の請求の見込み（見積もり）: 約 $23。目標 $30 を超えない見込み。予算 $50 には届かない見込み」
  - 1日 480分: 「- 1月の請求の見込み（見積もり）: 約 $71。目標 $30 を超える見込み。予算 $50 に 1/24 ごろ届く（届くと毎朝の運行も月末まで止まる）」
- 判断が必要なこと: なし
- 未確認の項目:
  - 本物の morning.md に請求の行が出ること。2027-01-02 の朝に、朝のチャットが6節を見れば済む（見込みが $30 以下で、前日が 240分未満・累計が 50% 以下なら「なし」が正しい）
  - 見積もりと実際の請求の差。2月の初めに、平野さんの Billing の画面の1月の額と、2/1 の朝の「1月の請求（見積もり）」を比べれば分かる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9849a204）: https://github.com/retroeater/mj-logs/tree/main/guide/9849a204

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9849a204/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9849a204/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9849a204/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9849a204/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9849a204/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9849a204/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md

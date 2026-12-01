# CHAT-1201-PRP-40

- 着手日時: 2026-12-01
- 対象issue: なし
- ブランチ: work/1201-prp
- 着手時HEAD: 37b6a58e6

## 指示

【Claude作成】Claude Code 向け指示：PRP のチャットの振り返りの申送り（返答の最後の一覧の書き方を1行直し、約束を記録する）
Chat-Ref: CHAT-1201-PRP-40
マージ: ドキュメントのみなので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/1201-prp〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-prp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
PRP のチャット（pro/ の公開準備、#641）の振り返りで出た知見のうち、手順に落とせるものを文書に残す。変更は docs のみ（docs/notes/chat-side-operations.md・docs/decisions/・docs/logs/）。

### 決定（2026-12-01、平野さん）
- このチャットはここまでとし、申送りの後、新しいチャットへ引き継ぐ
- 「12/01 の RDR の確かめ」は、返答の最後の一覧から外す（出どころを示せなかったため。チャット側が後でカレンダーを調べ、元は【R#568】の予定で、2027-01-01 へ移してあると分かった）

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 返答の最後の「平野さんの手作業の残り」に、日付つきの行を「12/01 の RDR の確かめ」のように短い呼び名で載せ続けた。当日に平野さんが着手しようとしたとき、チャット側は出どころ（カレンダーの予定【R#568】。前提が満たされず翌月へ移す決まり）を示せず、12/1 の予定だけを見て「根拠が無い」と答えた | ガイド文（docs/notes/chat-side-operations.md の、返答の最後の一覧の行） | チャットの返答の書き方で、Code のテスト・hook・ワークフローからは見えない（計算的センサーに落とせない）。Code の着手前の確認にも当たらない（指示文を経由しない、チャットと平野さんの間のやり取り）。残る層はチャット側が毎回読むガイド文だけ。既にある行（一覧を出す決まり）に一句足す形にし、行は増やさない |

- 足す一句の案（実物の文に合わせて変えてよい。趣旨は変えない）: 「日付つきの行は、カレンダーの予定の件名（【R#番号】…）のまま書く。その日が来たら、前後の月まで範囲を広げて予定を読んでから答える（予定は移されていることがある）」
- 約束（docs/decisions/operations.md に残す。ガイド文には足さない）
  1. issue の扱いを平野さんに聞く問いには、「今作る」の選択肢を入れる（#405 で選択肢に無く、平野さんが選択肢の外から決めた）
  2. 新しい値を画面に出す指示では、表示の語（名簿の値をそのまま出すか、語を足すか）を「前提」に書く（PRP-39 で書かず、完了の後に問いが1つ増えた）
  3. 推奨の根拠にした事実（仕組み・画面の動き）は、問いの前に mj-logs か Code の報告で確かめ、確かめていなければ問いの中でそう書く（S8・T15・L16・AI 検索の例文で、前提や推奨を後から直した）
  4. 本番でしか確かめられない変更（AI 検索）のマージの指示には、同じ読み・同じ綴りの別人がいる入力を、質問の候補に入れる（PRP-32 でローマ字の同名を見落とし、マージを戻した）
- 追記先の容量は Code が作業ブランチの上で測る（上限と警告域は `check-assets.yml`）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。語は「手作業の残り」「返答の最後の一覧」「カレンダーの予定の件名」。
2. docs/notes/chat-side-operations.md の今の内容を読み、返答の最後に一覧を出す行（「未完了の指示」と平野さんの手作業の残り）に、上の一句を足す。
   - 足す前に、作業ブランチの上で容量（上限・警告域との差）を測ってログに書く。足すと警告域に入るなら、足さずに止まる
   - 同じ趣旨の記述が既にあれば、置き換え・拡張にする（処理を報告に書く）
   - 規則と理由の一句だけを書く。事例（12/01 の件）は文書に書かない
3. docs/decisions/operations.md に「2026-12-01（CHAT-1201-PRP-40）」の節を足し、上の「決定」と「約束」1〜4を書く（書き方は docs/decisions/README.md。ほかの系列の直近の振り返りの節の形に合わせる）。

## 止まる条件
- 同じ論点の open issue がある
- 追記先の今の記述と上の一句が矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張する）
- docs/notes/chat-side-operations.md が、足すと警告域に入る
- 未マージの work/ ブランチが docs/notes/chat-side-operations.md の同じ行を変えている、または取り込みで衝突する（docs/decisions の末尾の追記どうしは、両方を残して解いてよい。解いた後の該当箇所をログに引用する）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-40.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・片付け）はそろっている。同じ Chat-Ref のコミットは無い
- 作業ブランチ: origin/work/1201-prp（b5f7d6572、PRP-32 の戻し）は cloudflare にマージ済み、ローカルには無いので `git checkout -b work/1201-prp origin/cloudflare`
- ガイド文に規則を足す指示で、「知見 → 選んだ層 → 理由」の表が指示文の前提にある（CLAUDE.md「Chat-Ref」の止まる条件に当たらない）

### 1. 同じ論点の issue

- `search/issues`（`repo:retroeater/mj is:issue`、クローズ済みを含む）で「手作業の残り」「返答の最後の一覧」「カレンダーの予定の件名」を検索。当たったのは #630・#176・#567・#538・#662・#492・#479 で、どれも別の論点（返答の最後の一覧の日付の行の書き方を扱うものは無い）

### 2. chat-side-operations.md

- 容量（作業ブランチの上、`check-assets.yml` の値）: 足す前 22,013 バイト（警告域 25,600 まで 3,587・上限 27,648 まで 5,635）→ 足した後 22,255 バイト（警告域まで 3,345）
- 未マージの work/ で `docs/notes/chat-side-operations.md` を変えているものは無い
- 51行目の「返答の最後に、「未完了の指示」…と、平野さんの手作業の残り・「後で伺う」と言った問いを一覧で出す」の項目に、同じ行の続きとして一句を足した（行は増やしていない。同じ趣旨の記述は無く、矛盾も無い）: 「日付つきの行は、カレンダーの予定の件名（【R#番号】…）のまま書く。その日が来たら、前後の月まで範囲を広げて予定を読んでから答える（予定は移されていることがある）」。事例は書いていない

### 3. docs/decisions/operations.md

- 「2026-12-01（CHAT-1201-PRP-40）」の節に、決定2つ・申送りの中身・約束4つを、直近の MCK-48 の振り返りの節の形（申送り → 約束の入れ子）で書いた
- テスト（`python3 -m unittest discover -s scripts/tests`）全件 OK
- コミット 8d4ba7012

## 報告

- 状態: 完了（マージ済み）
- ブランチ: work/1201-prp
- ログ: https://github.com/retroeater/mj/blob/work/1201-prp/docs/logs/CHAT-1201-PRP-40.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-prp
- 確認用URL: なし
- マージ: 済（ドキュメントのみ）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 964d708c）: https://github.com/retroeater/mj-logs/tree/main/guide/964d708c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/964d708c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/964d708c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/964d708c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/964d708c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/964d708c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/964d708c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

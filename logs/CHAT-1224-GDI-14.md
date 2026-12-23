# CHAT-1224-GDI-14

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1224-gdi
- 着手時HEAD: 860be6ae

## 指示

【Claude作成】Claude Code 向け指示：docs/notes の小さな残り3件（古い語・読みにくい文・指す先の無い参照）を直す
Chat-Ref: CHAT-1224-GDI-14
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-gdi を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-gdi の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1224-gdi を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
ガイド文書の棚卸し（GDI の系列）で残した小さな直しを片付ける。文の意味と規則は変えず、語・読みやすさ・参照先だけを直す。
決定（2026-12-24、平野さん）

* 用語集の古い語（「予約実行」「起動の表」など）の一括の置き換えは、docs/notes/cloudflare.md だけで行う（案 A）。docs/notes/glossary.md の「一括では置き換えない」を、この文書に限って置き換える。残りの文書も全部直す案（B）と、置き換えない案（C）は採らない。ほかの文書は、今の決まりのとおり触るときに直す

前提（チャット側。平野さんの決定ではない）

* 用語集の例外は、既に docs/notes/github-actions.md と docs/notes/scheduler-worker.md の2文書にある（docs/decisions/operations.md「2026-12-23（CHAT-1223-GDI-09、#492）」）。今回の決定は、これに1文書を足すもの
* チャット側の判断: 手順1で直す語は、用語集の「GitHub Actions・Worker」の表の「使わない語」に限る（この文書の「保険」、ワークフローを数える「本」も含む）。「ブック」「タブ」などほかの表の語は対象にしない
* チャット側の判断: 手順2・3の直し方の文面は Code が決めてよい
* docs/notes/cloudflare.md の「予約実行」には2つの意味が混ざっている（2026-12-24 に cloudflare で確かめた）。Worker `mj-scheduler` からの起動を指すものと、mj-logs の `sync-from-mj.yml` の GitHub の `schedule` での実行を指すもの。用語集では前者が「定期実行」、後者が「cron 実行」
* docs/notes/cloudflare.md の「2節「予約実行の未実行」」は、朝の報告（morning.md）の節の名前の引用で、`scripts/morning_report.py` が出す文字列に合わせてある
* docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「事例は同じ節」3か所の元の事例は、次の節にあった（2026-12-24 に内容を照合した）
   * 「マージ・クローズ・止まる条件・待機」の Code が自分で用意できない素材の項: handover-archive-2026.md「chat-routines.md の活用案の対象の数・確かめに使う素材の事例（2026-12-08 の申送り〈MAP〉、CHAT-1208-MAP-08）」
   * 「シート・データの読み取り・公開しない情報」の初版のデータ（xlsx）の項: docs/decisions/operations.md「2026-12-09（CHAT-1209-RYO-18）」
   * 「外のサイト・API・費用・Claude の出力」の robots.txt の項: handover-archive-2026.md「外の取得と robots.txt を書く前に見なかった例（PRP、2026-12-09）」
* `fetch-x-posts.yml` の行（docs/notes/github-actions.md「ワークフローの一覧」）の「ブック」は、未マージの work/1103-ryo5 が同じ行を変えているので、今回も直さない（docs/logs/CHAT-1223-GDI-09.md の「## 報告」）
* `workers/scheduler/` と `scripts/` の「予約実行」は、出力や判定に使う文字列なので直さない

手順

1. docs/notes/cloudflare.md の古い語を用語集の語に直す。1か所ずつ意味を見て「定期実行」「cron 実行」「スケジュール」などを選び、節の名前・出力の文字列の引用は残す。直した所と残した所を、前後の語の表でログの経過に書く
2. docs/notes/github-actions.md「run-daily.yml」の「手動実行（`scheduled` なし）はドライランだけ。」で始まる項を、`regenerate-saikyo` だけは例外で差分をコミットすることが最初の文から分かるように書き直す。今の動きを run-daily.yml の実物で確かめ、文と食い違えば直さずに報告する
3. docs/notes/chat-routines.md の「事例は同じ節」3か所を、「前提」の節を指す参照に直す。書く前に、指す先の節にその事例があることを確かめる
4. 文書の参照のテスト（`scripts/tests/test_doc_references.py`）を含む `scripts/tests/` を通す

止まる条件

* 差分が docs/notes/cloudflare.md・docs/notes/github-actions.md・docs/notes/chat-routines.md・docs/decisions/・docs/logs/ の外に及ぶ
* 直すと、規則・手順・事実の意味が変わる（その箇所だけ外して進め、外した箇所と理由を報告に書く）
* 手順3の指す先に、その事例が無い（その箇所だけ外して進め、報告に書く）
* 未マージの work/ ブランチが、直す行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる行だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* docs/notes/cloudflare.md に、用語集の「GitHub Actions・Worker」の表の「使わない語」が、残すと決めた引用のほかに無い（「本」はワークフローを数えるものだけが対象。監視・ルール・ビルド・トークンなどを数える「本」はそのまま）
* docs/notes/chat-routines.md に「事例は同じ節」が無い（外した箇所を除く）
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-GDI-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。issue の指定は無し
- 未マージの work/ ブランチの重なり: docs/notes/cloudflare.md は work/1223-abt（516・579行）・work/1223-tds（578行の追加）、docs/notes/github-actions.md は work/1103-ryo5（36行）・work/1223-aly-axe（135・155・405行の追加）。どれも直す行と別なので、重なりで外したものは無い。docs/notes/chat-routines.md を変えているものは無い

### 1. docs/notes/cloudflare.md の語

直した所:

| 場所 | 前 | 後 | 意味 |
|---|---|---|---|
| Worker `mj-scheduler` の説明 | 予約実行を起動する Worker | 定期実行を起動する Worker | Worker からの起動 |
| `HIT_D1_TOKEN` の行 | ほかの本と共有 | ほかのワークフローと共有 | ワークフロー |
| 上限に達したときの表 | 予約実行の起動 | 定期実行の起動 | Worker からの起動 |
| `mj-scheduler` が止まると | 予約実行の起動が全部止まり | 定期実行の起動が全部止まり | Worker からの起動 |
| 同 | 起動の表の行 | スケジュールの行 | `schedule.json` |
| 同 | run-daily が呼ぶ14本 | 14 のワークフロー | ワークフローの数 |
| 同 | run-weekly の5本・run-monthly の7本 | 5 つのワークフロー・7 つのワークフロー | ワークフローの数 |
| 同 | GitHub の予約実行なので遅れる | GitHub の cron 実行なので遅れる | mj-logs の `schedule` |
| 同 | 保険が無い | フォールバック実行が無い | GitHub の `schedule` の備え |
| 同 | 1日1回の予約実行だけになり | 1日1回の cron 実行だけになり | mj-logs の `schedule` |
| 再開の手順 | 予約実行は止まったまま | 定期実行は止まったまま | Worker からの起動 |

残した所:

| 場所 | 語 | 理由 |
|---|---|---|
| `mj-scheduler` が止まると | 「予約実行の未実行」 | 朝の報告の節の名前の引用（`scripts/morning_report.py` が出す文字列） |
| 各所 | 監視・ルール・ビルド・check-run・トークン・cron・ブランチを数える「本」 | ワークフローの数ではない |

### 2. docs/notes/github-actions.md「run-daily.yml」の手動実行の項

- 実物と一致: `run-daily.yml` の `saikyo` は `regenerate: true` を必ず渡し、`regenerate-saikyo.yml` は手動実行なら曜日に関係なく再生成へ進み、`regenerate-page.yml` を `dry_run` なしで呼ぶ（差分は実行ブランチにコミット）。ABEMA の更新は `dry_run`、ほかのワークフローはドライランか書かない入力
- 前: 「手動実行（`scheduled` なし）はドライランだけ。各ワークフローに件数だけ・dry-run の入力を渡す（`regenerate-saikyo` だけは曜日に関係なく再生成し、差分があれば実行ブランチにコミットする）。」
- 後: 「手動実行（`scheduled` なし）は、`regenerate-saikyo` の再生成だけが例外で差分をコミットし、ほかのワークフローはドライラン（件数だけ・dry-run の入力を渡す）。`regenerate-saikyo` は曜日に関係なく再生成し、差分があれば実行ブランチにコミットする。」

### 3. docs/notes/chat-routines.md の「事例は同じ節」

3か所とも、指す先に事例があることを読んで確かめてから、節の名前の参照に直した。

| 項 | 指す先 | 事例 |
|---|---|---|
| 用意できない素材 | handover-archive-2026.md の MAP の節 | スマホの共有リンクの素材が無く、CHAT-1208-MAP-03 が判断待ちで止まった |
| 初版の xlsx | docs/decisions/operations.md の CHAT-1209-RYO-18 の節の振り返りの (iii) | 日付の列を文字列の書式にせず、書式の変更と38行の確かめを頼んだ |
| robots.txt | handover-archive-2026.md の PRP の節 | note の robots.txt が RSS を禁じていて、CHAT-1209-PRP-138 が止まった |

### 検査とマージ

- テストの全件（`test_doc_references.py` を含む）: 4402 件 OK
- check-assets: run 51386164288、4d7f6e6df3、success。先に起動した run 51385572557 は push の反映より前の版（1abb9a77a4）で動いたので、起動し直した
- 差分は文書だけなので、サブエージェントのレビューはしていない（CLAUDE.md「判断・作業の原則」の対象の外）
- マージの push の範囲: `860be6aeb9..4d7f6e6df3`（取り込みは要らなかった）

## 報告

- 状態: 完了
- ブランチ: work/1224-gdi
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1224-GDI-14.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1224-gdi
- 確認用URL: なし
- マージ: 済（4d7f6e6df3）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目:
  - 3件とも直した。外した箇所は無い。docs/notes/cloudflare.md に残した古い語は、朝の報告の節の名前「予約実行の未実行」の引用だけ
  - 「保険が無い」は「フォールバック実行が無い」にした（用語集の対応のとおり）
  - run-daily の手動実行の文は、実物（`run-daily.yml`・`regenerate-saikyo.yml`）と一致していた。動きの記述は変えず、例外を先に書いた
  - 初版の xlsx の事例は、CHAT-1209-RYO-18 の節の中でも振り返りの (iii) にあるので、参照に (iii) まで書いた
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2fbb84a1）: https://github.com/retroeater/mj-logs/tree/main/guide/2fbb84a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/860be6ae.md

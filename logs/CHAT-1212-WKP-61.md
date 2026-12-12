# CHAT-1212-WKP-61

- 着手日時: 2026-12-12
- 対象issue: #564
- ブランチ: work/1212-wkp-cycle
- 着手時HEAD: 79cda58bb0

## 指示

【Claude作成】Claude Code 向け指示：毎朝の運行の4本を週1にし、最強戦の再生成と書籍の同期を「変更を検知したときだけ」にする
Chat-Ref: CHAT-1212-WKP-61
マージ: 承認済み（チャットで）
貼る時機: いつでも（前提だった check-assets の切り替えは CHAT-1212-WKP-60 でマージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-wkp-cycle を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-wkp-cycle の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1212-wkp-cycle を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1211-WKP-55 は、貼る時機の前提（CHAT-1211-WKP-54 のマージ）が満たされる前に貼られ、ログもコミットも作らずに止まった。CHAT-1211-WKP-54 は続きの CHAT-1212-WKP-60 でマージされ、元の「貼る時機」の行のままでは進めないため、この番号で出し直す（CHAT-1211-WKP-55 は欠番）。中身は同じ。
Actions の使用量を減らす（#564。調査は CHAT-1211-WKP-52 のログの `## 経過`「C-1」「C-2」）。毎朝の運行（run-daily.yml）のうち、遅れても困らない知らせの4本を週1にし、平野さんが手で更新するシートを読む2本を、読んだ値が変わったときだけ動かす。

### 決定（2026-12-11、平野さん。この指示で初めて docs/decisions に書く）
- 週1にする: 画像のリンク切れの検知のうち SNS ブック（check-image-links.yml のジョブ sns_book とその issue）、名簿（check-meibo.yml。名簿の不一致・Ampai）、最強戦の出場者の登録漏れ（check-saikyo-unregistered.yml）、マージ済みブランチの片付け（cleanup-branches.yml）。名簿と登録漏れは、2026-11-02 に run-daily へ移した決定（docs/decisions/automation.md の CHAT-1102-WKP-09・10 の節。節の見出しは要確認）を置き換える
- 変更を検知したときだけ動かす: 最強戦の再生成（regenerate-saikyo.yml のジョブ regenerate）と、書籍の同期（sync-books-calendar.yml）
- 毎日のまま: 画像の検知の残り（check・saikyo）、X の投稿 → log/ の4本、道場部ゲスト・誕生日のカレンダー、帰り道、速報（sokuho）
- 調べもの（research_candidates.py の種別 G）の並行化は今は入れない。SNS ブックの区分1 を回すと決めたときに伺う
- この指示は、下の「止まる条件」のマージの条件 (1)〜(6) をすべて満たせばマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- チャット側が origin/cloudflare（2026-12-11 夜の時点）で読んだ実物（その後の変更は実物で確かめる）:
  - run-daily.yml は Worker から毎日起動され、各本を `uses:` で呼ぶ。式（`if:`）の中に曜日を出す関数は無い
  - check-image-links.yml のジョブ sns_book は `needs: check`（check は毎日動く）
  - regenerate-saikyo.yml は abema（ABEMA ブックの更新。毎日動く）→ regenerate（regenerate-page.yml を呼ぶ）の順
  - sync-books-calendar.yml はジョブ sync の1本。run-daily の books は `contents: read`
  - `docs`・`scripts` は .assetsignore にあり配信されない
- チャット側の案（実物に合わせて変えてよい。変えたらログに書く）:
  - **曜日を出すためだけのジョブは足さない**（1日1分で、減りが消える）。週1の曜日は月曜（JST）。手動実行では曜日に関係なく動かす
  - sns_book: 毎日動く check の出力に「今日は週1の日か」を足し、sns_book とその issue のジョブの `if:` で見る（SNS ブックの更新の後の値を見る並びは変えない。2026-11-05〜11-10 に run-weekly へ移して #352 を誤って開いた経緯があるため、run-weekly へは移さない）
  - 名簿・登録漏れ・ブランチの片付け: run-daily から外し、run-weekly.yml（月曜）から呼ぶ。並びの制約（先に済ませる本）が無いことを確かめる。あれば、その本は sns_book と同じ「毎日動くジョブの出力を見る」形を探し、無ければ止まる
  - 最強戦の再生成: 毎日動く abema（またはその前の段）で、regenerate が読むシートの値のハッシュを出し、前回と同じなら regenerate のジョブを飛ばす（skipped は課金されない）。前回の値は、配信されない場所の小さいファイルにし、再生成がコミットするときに一緒に書く
  - 書籍: ジョブ sync の始めのほうで「書籍」の読んだ値のハッシュを前回と比べ、同じなら残りの段を飛ばす。前回の値の置き場所は、権限を増やさずに作れる形を探す
  - 前回の値が無い・読めない・比べる段が失敗したときは、動かす側に倒す

- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
| --- | --- | --- |
| 週1にした本・検知を入れた本の一覧と、手で動かす手順 | ガイド文（docs/notes/github-actions.md の一覧の行と run-daily・run-weekly の節） | 運行の説明は文書が正。規則ではなく記述の置き換え |
| シートを直した日に検知が漏れた | 足さない | 月曜の全ページの再生成が最大7日で拾う。漏れに気づいたら手動実行で足りる |

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。「前提」の実物と、置き換える決定の節を確かめ、食い違えば止まる。.claude/rules/workflows.md と docs/notes/github-actions.md の該当の節を読む。次の2点を先に確かめ、結果をログに書く:
   - **最強戦の再生成は、シートの値が同じでも日付で生成物が変わるか**（今後の予定・過去の切り替えなど）。12/1〜10 の毎朝の実行で、シートが変わっていない日にコミットがあったかも見る。日付で変わるなら、ハッシュに日付を含めても毎日動くことになるので、最強戦の検知は入れずに外して進め、報告に書く
   - **朝の報告・運行表（scripts/morning_report.py・actions_status.py・workers/scheduler/schedule.json を読む側）が、週1にした本・飛ばした本を「動かなかった」「遅れ」と誤って出さないか**。出す作りなら、直せる範囲（スクリプトとテスト）で直し、Worker の起動の表を変える必要があれば止まる
2. 実装する（週1の4本、最強戦の検知、書籍の検知）。検査を scripts/tests/ に足す: 週1の日の判定（月曜は真・ほかは偽・手動実行は真、JST の日付の境目）、ハッシュの比べ（同じなら飛ばす・違えば動かす・前回の値が無い／壊れているときは動かす・シートの行の並びや空白だけの差の扱い）、ワークフローの形（run-daily から外した本が run-weekly にある、sns_book の `if:`、docs/notes/github-actions.md の一覧の表との突き合わせ）。足した検査は、確かめる対象を外すと落ちることを確かめる。
3. 文書を直す（docs/notes/github-actions.md の一覧の行・run-daily と run-weekly の節・権限と Secret の表、run-daily.yml・run-weekly.yml の冒頭のコメント。ほかに週1・毎日に触れる記述があれば同じ指示で置き換える）。
4. 確かめてマージする。作業ブランチで、変えたワークフローを書かない入力で手動実行する（run-daily と run-weekly を1回ずつ。足りなければ個別の本を1回ずつ。`scheduled` は付けない）。週1にした本が見込みどおりに動く・飛ぶこと、検知を入れた本が「前回と同じ」で飛ぶことと「前回の値なし」で動くことを確かめる。差分を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md）。条件を満たせば、その時点の CLAUDE.md・docs/notes/branch-operations.md の手順（マージ前の check-assets の手動実行）でマージする。

## 止まる条件
- マージの条件（1つでも満たさなければマージせずに止まる）:
  - (1) Python と node のテストがすべて通り、手順2の検査が足されている
  - (2) 作業ブランチでの手動実行で、週1にした本と検知を入れた本が見込みどおりに動く・飛ぶ
  - (3) 毎朝の運行のほかの本の並び・条件・権限・渡す Secret が変わらない（run-daily.yml の差分が、対象の本の行と冒頭のコメントだけ）
  - (4) origin/cloudflare との差分が、run-daily.yml・run-weekly.yml・対象の本のワークフロー（check-image-links.yml・check-meibo.yml・check-saikyo-unregistered.yml・cleanup-branches.yml・regenerate-saikyo.yml・sync-books-calendar.yml）・検知のスクリプトとテスト・前回の値のファイル・朝の報告と運行表のスクリプト（手順1で要ると分かったときだけ）・docs/notes/・docs/logs/・docs/decisions/ だけ
  - (5) 前回の値の置き場所が、配信されない場所である（.assetsignore と check-assets の許可リストで確かめる）。シートの値そのものは置かない（ハッシュだけ）
  - (6) 自己レビューで、直していない要修正が残らない（往復は2回まで）
- 同じ論点の open issue がある、#564 に他セッションの着手中コメントがある
- ジョブの権限（`permissions`）・渡す Secret を増やす、新しい action・依存を足す、Worker（workers/scheduler）の起動の表を変える、のどれかが要る。**書籍の検知だけがこれに当たるときは、書籍を外して残りを進め、報告に案を書く**（最強戦も同じ扱い。週1の4本がこれに当たるときは止まる）
- 週1にする本に、run-weekly のほかの本との並びの制約や、同じ Secret・同じ API の上限の重なり（Sheets の読み取りの 429 など）が見つかり、月曜の運行が長くなる・落ちる見込みがある
- 作業ブランチでの手動実行が、この変更と関係のある失敗で終わる（関係の無い外の失敗〈API の一時的な失敗など〉は、同じ実行を1回だけやり直す）
- 追記先の記述と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張して報告に書く）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`git branch -r --no-merged origin/cloudflare` で確かめる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。`## 経過` に、手順1の2点の結果、週1にした本ごとの形（どこで曜日を見るか）、検知の形（何のハッシュを・どこに置くか・飛ばしたときの課金の分）、外した本があればその理由と案、手動実行の run の URL、変更の後の毎朝・月曜の運行の見込みの分（本ごと）を書く。「未確認の項目」に、翌朝（予約の起動）で確かめること（週1の本が月曜だけ動く・検知が飛ばす）を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-WKP-61.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 同じ Chat-Ref のコミット: なし（`git log --all --grep=CHAT-1212-WKP-61` は0件）。WKP は既存の識別子。CHAT-1211-WKP-55 のコミット・ログも無い（欠番）
- 作業ブランチ: origin/work/1212-wkp-cycle・ローカルとも無かったので `git checkout -b work/1212-wkp-cycle origin/cloudflare`（79cda58bb0）
- #564: open。直近の着手中コメントは CHAT-1212-WKP-59（完了のコメント済み）。他セッションの着手中は無い。着手中のコメントを書いた
- 同じ論点の issue（`search/issues`、open・closed）: 「週1」「run-daily 週1」「regenerate-saikyo」「sync-books-calendar」「変更を検知」「cleanup-branches」などで探した。open で同じ論点のものは無い（#564 が親。#647〈全部を日次にする案A〉は closed。#659〈朝の報告の判定: 起動の表の変更前の日〉は Worker の表を変えないので当たらない）
- 未マージの work/ ブランチ（ログと決定のほか）で変えるファイルに触るもの:
  - origin/work/1115-rsc-autowrite（2026-12-01、CHAT-1115-RSC-31）: run-daily.yml の冒頭のコメントの sokuho の行と、ジョブ `saikyo` の `needs: [sns, sokuho]`・`sokuho` の `issues: write`。この指示で変える行（meibo・branches・unregistered・books の行、builds・workers の needs）とは別の行。止めずにここに書く（取り込むときに冒頭のコメントで隣り合う行の衝突が出うる）
  - origin/work/1103-ryo5: docs/notes/github-actions.md の fetch-x-posts の行だけ（この指示で変える行と別）
- 「前提」の実物（origin/cloudflare 79cda58bb0）: run-daily.yml は各本を `uses:` で呼ぶ・式に曜日の関数は無い／check-image-links.yml の sns_book は `needs: check`／regenerate-saikyo.yml は abema → regenerate（regenerate-page.yml）／sync-books-calendar.yml はジョブ sync の1本、run-daily の books は `contents: read`／.assetsignore に docs・scripts。どれも前提のとおり
- 置き換える決定の節: docs/decisions/automation.md の「## 2026-11-02（CHAT-1102-WKP-09）」「## 2026-11-02（CHAT-1102-WKP-10）」（見出しは指示文のとおり）。cleanup-branches は WKP-09・10 の対象ではない（2026-10-15 から run-daily）
- .claude/rules/workflows.md と docs/notes/github-actions.md「run-daily.yml」「run-weekly.yml・run-monthly.yml」「権限と Secret の渡し方」を読んだ

### 手順1の1点目: 最強戦の再生成は日付で生成物が変わるか

- 結果: **変わる**。regenerate-saikyo.yml のジョブ regenerate は `saikyo_pages pro_pages ask_data_schedule` を作り直す。`generate_pro_pages.py` の `prepare()` は今日（JST）で、今後の予定（放送対局・最強戦の卓・道場部。今日より前の予定を落とす）、CD の「発売前」、楽天の書影の保存の期限、記事の公開日の警告を決める（`load_plans`・`cd_table`・`load_covers`）。さらに pro_pages は「最強戦」シートのほかに放送のカレンダー・道場部のカレンダー・SNS ブック・書籍などを読むので、「最強戦」の値のハッシュでは生成物の変化を捉えられない（saikyo_pages 自身は、日付を使うのがサイトマップの新しい URL の lastmod だけ）
- 12/1〜12/11 の予約の運行（run-daily の11回）で、ジョブ `saikyo / regenerate / regenerate` のログの「変更をコミット・push」は11回とも「変更なし」（コミット0回）。同じ運行の前の本（`live` の再生成〈毎朝 pro/・workers/ask/data-schedule.json を含む〉、`sns` の再生成〈12/5 を除く毎朝、all に近い範囲〉）が先に同じページを今日の日付で作り直しているため
- 指示のとおり、最強戦の検知は入れずに外して進める（報告に案を書く）

### 手順1の2点目: 朝の報告・運行表が週1・飛ばしを誤って出すか

- 結果: **出さない作り**。直さない
  - scripts/morning_report.py: 1節（失敗）は結論が success・skipped 以外だけ（`OK_CONCLUSIONS`）。2節（未実行）は cron か Worker の表の行を持つワークフロー（run-daily・run-weekly・run-monthly と cron の残る本）だけを見て、呼ばれる側の本（check-meibo など）は `not crons and not wf_rows` で飛ばす。呼ぶ関係（`daily_callers`）は Worker の表のワークフローの `uses:` から読むので、run-weekly へ移しても追随する
  - 3節（所要時間）は run-daily の比（直近20回の中央値の3倍以上かつ＋5分以上）。月曜だけ sns_book（約5分）が動いても、run-daily の所要は約19〜23分（12/7〜12/11）で、中央値が5分ほど下がっても3倍に届かない。run-weekly は約4〜7分（11/15〜12/6）で、足す3本（各1〜2分）は logs と並行で、所要を決める youtube の後ろには並ばない
  - scripts/actions_dashboard.py（運行表）: つながりはワークフローのファイルから起こす（`parse_workflow`）。skipped のジョブは「–」で出す
  - workers/scheduler/schedule.json: run-daily（毎日 04:00）・run-weekly（月曜 03:00）・run-monthly の3行のまま。Worker の起動の表は変えない

### 書籍の検知の置き場所（手順1で決めた形）

- 前回の値は Actions のキャッシュ（`actions/cache`。sync-dojo-calendar.yml の「前回の状態」と同じ版・同じ形〈キーに run_id、restore-keys で直近を取り出す〉）に、ハッシュだけを置く。リポジトリにも配信にも置かないので (5) を満たす。キャッシュは `contents: read` のまま使え（sync-dojo-calendar の job と同じ）、権限・Secret・新しい action を足さない
- ハッシュは「書籍」シートの読んだ値そのものではなく、同期が書く予定の一覧（`event_body` の結果。楽天のリンク〈data の書影の一覧と保存の期限〉・発売日・書名・カレンダーID を含む）を ISBN13 の順に並べたもの。シートの行の並びだけの差は同じハッシュ、予定に出る値の差（書名の空白を含む）は違うハッシュになる。同期に使わない列は読まない（今のまま）
- 補足（書いた後に確かめた）: シートの値の前後の空白は読む段（`lib/sheets.py` の `_normalize()`）で除くので、前後の空白だけの差は同じハッシュ。書名の中の空白の差は予定に出るので違うハッシュ（検査 `test_予定に出る値の差は違う`）

### 実装（8252a28528）

- 週1の4本:
  - SNS ブックの画像（check-image-links.yml のジョブ `sns_book`・`sns_book_issue`）: 毎日動くジョブ `check` に段「週1の日かを決める」を足し（`resolve-mode` の後）、出力 `weekly` を出す。予約の起動（`steps.mode.outputs.scheduled` が true）は `TZ=Asia/Tokyo date +%u` が 1（月曜）のときだけ true、手動実行は曜日に関係なく true。`sns_book` の `if:` に `needs.check.outputs.weekly != 'false'`（`check` が決める前に落ちた日は空なので動かす側）。`sns_book_issue` は今の `needs.sns_book.result == 'success'` のまま飛ぶ。動かない日は #352 の「SNS ブック」の節を前の回のまま残す（`check_issue` は自分の節だけを書き換える）。run-daily の中の並び（sns の後）は変えない。曜日のためのジョブは足していない
  - 名簿（check-meibo）・登録漏れ（check-saikyo-unregistered）・ブランチの片付け（cleanup-branches）: run-daily のジョブ `meibo`・`unregistered`・`branches` を外し（`builds`・`workers` の needs からも外した）、run-weekly に同じ入力・権限・Secret で足した（月曜 03:00 JST）。曜日は Worker の表（run-weekly の行）が決める。並びの制約: 3本とも needs を持たず、run-daily で後に待つのは `builds`・`workers` だけ（cleanup-branches は cloudflare にコミットしない）。run-weekly ではほかの本と並行（`youtube` は `logs` の後のまま）
- 書籍（sync-books-calendar.yml・scripts/sync_books_calendar.py）: `--check-state --state books-state.json` で、同期が書く予定の一覧（`event_body` の結果を ISBN13 の順）とカレンダー ID の SHA-256 を前回の値と比べ、同じなら終了コード 3。段「前回の同期と比べる」が 3 のときだけ `changed=false` にし、テスト・Google の認証・同期・実行サマリの段を飛ばす。0 と失敗（3 以外）は同期する側。同期の段は `--state` を付け、同期が終わった後（dry-run も）にハッシュだけを書く。前回の値は `actions/cache`（sync-dojo-calendar.yml と同じ SHA）のキー `books-state-<apply>-<run_id>-<run_attempt>`、restore-keys `books-state-<apply>-`。手動実行の入力 `force` で比べる段を飛ばす（予約の起動では見ない）。setup-python の `test: 'true'` を外し、テストは比べた後の段で回す
- 最強戦の再生成: 入れていない（手順1の1点目）
- 検査: scripts/tests/test_weekly_jobs.py（新規。週1の段を `date` だけ差し替えて動かす〈月 04:00・月 00:00 は真、日 23:59・火 00:00・木は偽、手動は真〉、run-daily から外した本が run-weekly にある、needs が今あるジョブだけを指す、sns_book の if、毎日のままの画像のジョブは weekly を見ない、github-actions.md の一覧の行が呼ぶ側と合う）、scripts/tests/test_books_calendar.py（ハッシュ: 行の並びだけは同じ・書名の中の空白・発売日・楽天のリンク・本の増減・カレンダーで違う、前回の値の無い・壊れた〈空・`{`・`[]`・`"x"`・別のキー〉・違うは偽、`--check-state` の終了コードと、同期の後に書くこと・比べるだけではカレンダーを読まず書かないこと）
- 確かめ:
  - `python3 -m unittest discover -s scripts/tests` → Ran 3219 tests OK (skipped=1)。node: `node --test .github/actions/upsert-issue/test/*.test.js .github/actions/worker-tests/test/*.test.js scripts/tests/js/*.test.js` → 133 pass、`node --test workers/*/test/*.test.mjs` → 376 pass
  - 変更前（origin/cloudflare を git archive で展開し、足した2ファイルだけを置いた）: 足した検査が failures 5・errors 11 で落ちる
  - 変異（scratchpad の mutate61.py。1つずつ入れて戻す）14件すべて落ちた: 手動の真を外す・TZ を UTC に・sns_book の if・出力 weekly・run-weekly の meibo・run-daily の needs に meibo を戻す・run-daily に branches を戻す・一覧の行を毎朝に戻す・ハッシュの並べ替え・ハッシュのカレンダー ID・壊れた値の AttributeError・`sys.exit(UNCHANGED_EXIT)`・同期の後の書き込み・比べるだけの `return`

### 文書（手順3）

- docs/notes/github-actions.md: 一覧の行（check-image-links・check-saikyo-unregistered・check-meibo・sync-books-calendar・cleanup-branches・run-daily・run-weekly）、「run-daily.yml」の並び、「run-weekly.yml・run-monthly.yml」に3本の節、「権限と Secret の渡し方」の表（3行を run-weekly へ）、手動実行の節（sns_book・cleanup-branches・check-meibo・check-saikyo-unregistered・sync-books-calendar）
- ほかに週1・毎日に触れる記述を置き換えた: books-calendar.md・cloud-sessions.md（ブランチの削除は毎週月曜）・saikyo-page-design.md・scheduler-worker.md・sns-book.md・static-generation.md・video-mtsuku.md・cloudflare.md（「run-daily が呼ぶ13本」は今より前から実物〈17本〉と食い違っていた。14本と run-weekly の5本に直した）
- run-daily.yml・run-weekly.yml・呼ばれる3本の冒頭のコメントも直した

### 作業ブランチでの手動実行（手順4、`scheduled` なし）

- run-weekly（8252a28528）: https://github.com/retroeater/mj/actions/runs/48913008669 → success。`meibo / meibo`・`meibo / ampai`・`meibo_issue`・`ampai_issue`・`unregistered / check`・`check_issue`・`branches / delete` が動き、どれも `dry_run: true`。`logs / cleanup` success、`youtube` は手動実行なので skipped。所要 約2分（01:28:23〜01:30:23）
- run-daily（8252a28528）: https://github.com/retroeater/mj/actions/runs/48913005478 → success（01:28:18〜01:42:29）。`meibo`・`unregistered`・`branches` のジョブは無い。`images / check` のログ「SNS ブックの画像を確かめるか(週1): true」で `sns_book`・`sns_book_issue` が動いた（手動実行は曜日に関係なく動く）。`books / sync`: 「Cache not found for input keys: books-state-false-48913005478, books-state-false-」→「前回の同期と違う予定か、前回の値がありません。同期します」→ テスト 3219件 OK → 「追加 0件 / 更新 0件 / 削除 0件」→「Cache saved with key: books-state-false-48913005478」（前回の値なしで動く）。`saikyo / regenerate` は「変更なし」で作業ブランチにコミットしなかった
- sync-books-calendar の単独（e030790f8a、`apply=false`）: https://github.com/retroeater/mj/actions/runs/48914225426 → success（25秒）。「Cache hit for restore-key: books-state-false-48913005478」→「前回の同期と同じ予定です。同期を飛ばします」→ テスト・Google に認証・同期・実行サマリは skipped →「Cache saved with key: books-state-false-48914225426-1」（前回と同じで飛ぶ。キーの形を変えた後も restore-keys で前の形のキーを取り出せた）
- 予約の起動で sns_book が月曜以外に飛ぶことは、`scheduled` を付けないと起こせないので、検査（段を動かす test_weekly_jobs）で確かめ、実物は翌朝からの予約の起動で見る（未確認の項目）

### 自己レビュー（docs/notes/self-review.md）

- 1回目（新しい文脈のサブエージェント、origin/cloudflare...8252a28528）: 要修正なし、提案9件。レビュー側の証跡: 全テスト 3219件 OK、変更前で新しい2ファイルが failures 5・errors 11、変異（builds の needs に branches・sns_book の if を外す）で落ちる、比べる段を終了コード 0/3/1/2 で動かして `changed` が true/false/true/true、zizmor 1.33.1 `--offline` の新旧で新しい種類の指摘なし（増えたのは行を動かした分の self-repository だけ）

| 指摘 | 扱い |
|---|---|
| 提案: docs の古い「毎朝・run-daily」（github-actions.md の手動実行の節2か所・static-generation.md 3か所・video-mtsuku.md） | 直した（e030790f8a） |
| 提案: issue に出る文言の「毎朝」（check_meibo.py・check_ampai.py の footer、check_image_links.py の ISSUE_INTRO、check_saikyo_unregistered.py の docstring） | 見送り（マージの条件 (4) の範囲の外のスクリプト。#564 にコメント） |
| 提案: sync-books-calendar.yml の段のつながりに検査が無い | 直した（test_weekly_jobs.py の `BooksWorkflowTest`。比べる段を偽の python3 の終了コード 3・0・1・2 で動かす、後の段の if、キーの形、force の if。e030790f8a） |
| 提案: TZ の変異が手元の TZ 次第で通る | 直した（検査の環境で `TZ='UTC'` に固定。e030790f8a） |
| 提案: 手動の dry-run も前回と同じなら飛ぶことが文書に無い | 直した（github-actions.md・books-calendar.md に1行。e030790f8a） |
| 提案: スクリプト（plan・write）を直しただけでは同期しない | 直した（`簡略化:` のコメントと文書に force を書いた。e030790f8a） |
| 提案: 同じ run の再実行でキャッシュを保存しない | 直した（キーに `github.run_attempt`。e030790f8a） |
| 提案: run-weekly の「youtube の前に済む」は needs で保証されない | 直した（「youtube とも独立」。e030790f8a） |
| 提案: 月曜の起動が無かった週に sns_book が動かないことの `簡略化:` が無い | 直した（check-image-links.yml に1行。e030790f8a） |
| 提案: docs/decisions がまだ無い | 意図どおり（完了の前のコミットで入れる） |

- 直しの後の確かめ: 全テスト OK、変異の追加5件（終了コードの振り分け・同期の段の if・キーから apply・同期の `--state`・`TZ=Asia/Tokyo` を外す〈手元を TZ=Asia/Tokyo にして〉）がすべて落ちた（mutate61b.py）。最初の14件も落ちるまま
- 2回目（8252a28528..e030790f8a だけ）: 要修正なし、提案1件。レビュー側の証跡: restore-keys の前方一致は新旧のキーで崩れない、比べる段を6通りに壊してすべて落ちる、`TZ=Asia/Tokyo` の環境でも誤って通らない、docs/notes 全体に古い記述の残りなし

| 指摘 | 扱い |
|---|---|
| 提案: キャッシュのキーの検査が前方一致だけで、キーの後ろ（run_id・run_attempt）を消しても・restore-keys に run_id を足しても落ちない | 見送り（2回目のレビューの後に直すとレビューを受けていない変更になるため。#564 にコメント） |

### 変更の後の運行の見込み（本ごと、課金の分）

- 前提: 課金は job ごとに分を切り上げる。飛ばした（skipped）ジョブは課金されない。値は 12/1〜12/11 の run-daily の各ジョブの所要から
- 名簿（meibo・ampai と issue の2本）・登録漏れ（check と issue）・ブランチの片付け: 3本で毎日 約8〜9分 → 月曜の run-weekly だけ（同じ約8〜9分）。週に 約50分 減る
- SNS ブックの画像（sns_book と sns_book_issue）: 毎日 約6分 → 月曜だけ。週に 約36分 減る
- 書籍（sync-books-calendar）: 毎日 約2分（テスト 約1分を含む）→ 予定が前回と同じ日は 約1分（キャッシュの取り出し・シートの読み・比べるだけ）。週に 約7分 減る
- 最強戦の再生成: 変えない（外した）
- 合計: 週に 約93分（月に 約400分）。月曜の run-weekly は 約8〜9分 増える（新しい分ではなく run-daily からの移動）。月曜の run-daily は sns_book の分だけ今日までと同じ

### マージ

- `origin/cloudflare` が進んでいた（TOP-71・RSC-48 の10コミット。触るファイルは重ならない）ので取り込んだ（704e66b55b、衝突なし）。取り込み後の全テスト 3223件 OK (skipped=1)
- 取り込みで非文書の変更が入ったので check-assets を取り込み後の HEAD で手動実行: https://github.com/retroeater/mj/actions/runs/48914945992 → success（e030790f8a の手動実行 https://github.com/retroeater/mj/actions/runs/48914568742 も success、Ran 3222 tests）
- 条件 (4): `git diff --no-renames --name-only origin/cloudflare...HEAD` は、ワークフロー7本・scripts/sync_books_calendar.py・検査2本・docs/notes 9本・docs/logs・docs/decisions だけ。条件 (3): run-daily の差は meibo・unregistered・branches のジョブ、builds・workers の needs、冒頭のコメントだけ。条件 (5): 前回の値は Actions のキャッシュ（リポジトリにも配信にも無い）、中身は `{"hash": ...}` だけ
- 再 fetch → `git merge-base --is-ancestor origin/cloudflare HEAD` 真 → `git push origin work/1212-wkp-cycle:cloudflare`: 8b1708b612..704e66b55b
- マージの後: 704e66b55b の check-runs は「Workers Builds: mj」success・「check」success。この SHA の Actions の run は手動の check-assets（workflow_dispatch）だけで、push での実行は無い。本番の見え方は確かめていない（ページは変えていない）
- #564 に完了のコメント（外した最強戦の案・見送ったレビューの提案を含む）: https://github.com/retroeater/mj/issues/564#issuecomment-7641620549

### 未確認の項目の確かめ（試した手段）

- 予約の起動（`scheduled: true`）で月曜以外に sns_book が飛ぶこと・run-weekly で3本が `dry_run: false` で動くことは、手動実行では起こせない（`scheduled` を付けないと指示した）。代わりに段を偽の `date` で動かす検査（test_weekly_jobs.py の `WeeklyDayTest`）と、run-weekly の3本のジョブの入力が run-daily にあった時と同じこと（差分）で確かめた。実物は次の予約の起動で見る
- 書籍の「前回と同じで飛ぶ」は作業ブランチのキャッシュ（`apply=false`）で確かめた。キャッシュはブランチごとなので、`cloudflare` の予約の起動（`apply=true`）では初回は「前回の値なし」で同期し、2回目から飛ぶ見込み

## 報告

- 状態: 完了
- ブランチ: work/1212-wkp-cycle
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1212-WKP-61.md
- 比較URL: https://github.com/retroeater/mj/compare/8b1708b612...704e66b55b
- 確認用URL: なし（ページは変えていない）
- マージ: 済（8b1708b612..704e66b55b）
- issue: #564
- 判断が必要なこと: なし（#564 に移した）
- 未確認の項目: 12/13（日）04:00 JST の run-daily（予約）で `images / sns_book` が skipped、`books / sync` が初回なので同期してキャッシュを保存すること。12/14（月）03:00 の run-weekly で meibo・unregistered・branches が `dry_run: false` で動くこと、04:00 の run-daily で sns_book が動き、`books / sync` の「前回の同期と比べる」が「同じ」で後の段が skipped になること（シートが変わっていなければ）。どれも Actions の run のジョブの conclusion を見れば済む（朝の報告か次のセッション）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b4ebe8f8）: https://github.com/retroeater/mj-logs/tree/main/guide/b4ebe8f8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b0723ef8.md

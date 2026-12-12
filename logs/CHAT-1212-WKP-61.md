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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 35d52ba7）: https://github.com/retroeater/mj-logs/tree/main/guide/35d52ba7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/295ab2e5.md

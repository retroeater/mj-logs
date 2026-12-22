# CHAT-1223-WKP-83

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-wkp-timeout
- 着手時HEAD: d682ad219b

## 指示

【Claude作成】Claude Code 向け指示：Actions の上限時間の無いジョブに `timeout-minutes` を付け、毎朝の速報の調べ（research-candidates の種別 D）を `ubuntu-slim` で動かす

Chat-Ref: CHAT-1223-WKP-83

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-wkp-timeout を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-wkp-timeout の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-wkp-timeout を使う（origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
上限時間の無いジョブが固まると、GitHub の既定の6時間まで動き続けて費用と後続の待ちになる。ふだんの所要に見合う上限を付ける。あわせて、毎朝動く軽いジョブを単価の安いランナーに移す（#564）。

### 決定（2026-12-22、平野さん。docs/decisions/automation.md の CHAT-1223-WKP-81 の節「改善案20個への回答」）
- 4: `timeout-minutes` の無いジョブに付ける
- 5: research-candidates も `ubuntu-slim` へ移す

### 前提（チャット側。平野さんの決定ではない）
- `uses:` で別のワークフローを呼ぶジョブを除き、`timeout-minutes` の無いジョブは次の23（2026-12-23 02:30 JST ごろの cloudflare で読んだ。未マージの分は数えていない）。括弧は、2026-11-01 以降に REST で引けた範囲のジョブの所要の最大（秒。`-` は今回測っていないもの）:
  - check-assets / check（146）、check-image-links / check（220）・gone_list（14）、check-meibo / meibo（119）・ampai（38）、check-saikyo-unregistered / check（38）、cleanup-branches / delete（205）、cleanup-logs / cleanup（98）
  - fetch-gsc / fetch（11,894＝12/1 の URL 検査。並行化の後は約30〜35分の見込み。中の段に `timeout-minutes: 330` がある）・robots（-）、fetch-hit-counts / fetch（88）、fetch-redirect-counts / fetch（138）、fetch-youtube / fetch（24）・report（-）
  - regenerate-saikyo / abema_notice（-）、regenerate-sitemap / sync（186、`ubuntu-slim`）、run-monthly / closed-issue（25）、sync-birthday-calendar / sync（164）、sync-books-calendar / sync（571、`ubuntu-slim`、12/22 の1回）、sync-dojo-calendar / sync（117）、sync-yotei / sync（171）
  - update-live-channel / unused_prev（10、`ubuntu-slim`）・update（408）
- チャット側の判断（実物に合わせて変えてよい）:
  - 上限の目安は「所要の最大の3倍」を 5・10・15・20・30 分のどれかに切り上げ、5分を下回らせない。`ubuntu-slim` は15分で打ち切られるので15分まで。待ちや再試行を中に持つジョブは、その最長の時間を下回らせない
  - fetch-gsc / fetch は、中の段の 330分より長い値（350分）にする。URL 検査の実測は 2027-01-01 の後なので、短くするのはこの指示ではしない
  - research-candidates は、種別 D（毎朝の sokuho。中央値 25秒・最大 52秒、28回）だけを `ubuntu-slim` にする。手動の実行（A・B・C・G）には約30分の回があり（12/9 の2回）、`ubuntu-slim` の15分の打ち切りに当たるため、`ubuntu-latest` のまま残す。形は `runs-on: ${{ inputs.kind == 'D' && 'ubuntu-slim' || 'ubuntu-latest' }}` を想定。減る額は月 $0.1 ほどの見込みで小さい
  - 今後のジョブに付け忘れないよう、検査を1本足す（ガイド文に規則は足さない）
- docs/notes/github-actions.md「ランナーの選び方」に「使っているジョブの正は `grep -n 'runs-on: ubuntu-slim'`」とある。上の形だとこの検索に出ないので、書き方を合わせる（ジョブの一覧の探し方の事実の直しで、規則は変えない）
- 使用量の数え方（`scripts/actions_usage.py`）はジョブの `labels` で見るので、変えなくてよい
- 未マージの work/1223-aut-wait が `run-daily.yml` を変えている（ジョブ `waiting` を足す）。run-daily.yml には上の23のジョブが無いので、この指示では変えない見込み

## 手順
1. 上限の無いジョブを数え直し、上の一覧と違えばログに書いて今の実物で進める（増えていれば同じ目安で付ける）。各ジョブの所要の最大と、中の待ち・再試行の最長を調べ、付ける値を決めて全件を表でログに書く。値を付け、research-candidates の `runs-on` を変える
2. `scripts/tests/` に検査を1本足す: `uses:` で呼ぶジョブを除くすべてのジョブに `timeout-minutes` があること、`ubuntu-slim` を直接書いたジョブは15分以下であること。変える前のワークフローで落ちることを確かめる
3. 変えたワークフローを、作業ブランチで書かない入力（dry_run・件数だけなど）で1回ずつ手動実行し、success と所要・ランナーのラベルを表でログに書く。research-candidates は D の dry_run で `ubuntu-slim` になり、A の dry_run で `ubuntu-latest` のままであることを見る。書かない入力では動かないジョブ・起動すると issue やシートやカレンダーに書くジョブは動かさず、理由とともに一覧で報告に書く（変えたのが `timeout-minutes` の1行だけなら、これだけでマージを止めない）

## 止まる条件
- #564 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが、同じジョブの `runs-on`・`timeout-minutes` の行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 手順3の手動実行が、この変更が原因で失敗した。research-candidates の D が `ubuntu-slim` で失敗したか2分を超えたときは、その `runs-on` の変更だけを外して残りを進め、報告に書く
- 差分が、`.github/workflows/`（`timeout-minutes` の追加と research-candidates の `runs-on`・その説明のコメントだけ）・`scripts/tests/`・docs/notes/github-actions.md・docs/notes/research-candidates.md・docs/decisions・docs/logs の外に出る
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- 外のサイト・API への一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。付けた上限の一番短い余裕（上限÷所要の最大）のジョブ3つを報告に書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-83.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 指示欄の末尾は最後の行と一致。同じ Chat-Ref のコミットは無い。雛形の行の欠けも無い。#564 は open で、他セッションの着手中は無い
- 未マージのブランチで、同じジョブの `runs-on`・`timeout-minutes` の行を変えているものは無い（work/1223-aut-wait は run-daily.yml にジョブを足すだけで上限5分つき。work/1103-ryo5 は fetch-x-posts.yml）
- 上限の無いジョブは数え直して23で、指示文の一覧と一致

### 決めた値
所要の最大は REST で取り直した（手動実行と、run-daily・run-monthly から呼ばれた分の両方。2026-11-01 以降。取った中の最大で、指示文の値のほうが大きければそちら）。
待ち・再試行は、読み取り1つが最長で約200秒（時間切れ60秒 × 3回 ＋ 間の待ち20秒。`scripts/lib/net_retry.py`）。

| ワークフロー / ジョブ | 所要の最大（秒） | 上限（分） | 余裕（倍） | 補足 |
|---|---|---|---|---|
| check-assets / check | 324 | 20 | 3.7 | 最大は 11/3。12/12 以降は約160〜180秒 |
| check-image-links / check | 275 | 15 | 3.3 | |
| check-image-links / gone_list | 14 | 5 | 21 | |
| check-meibo / meibo | 184 | 10 | 3.3 | |
| check-meibo / ampai | 193 | 10 | 3.1 | |
| check-saikyo-unregistered / check | 187 | 10 | 3.2 | |
| cleanup-branches / delete | 229 | 15 | 3.9 | |
| cleanup-logs / cleanup | 98 | 5 | 3.1 | |
| fetch-gsc / fetch | 11,894 | 350 | 1.8 | 中の段の330分より長く。並行化の後は約30〜35分の見込み |
| fetch-gsc / robots | 実測なし | 5 | - | issue へのコメント1つ |
| fetch-hit-counts / fetch | 88 | 10 | 6.8 | 3倍なら5分だが、読み取りの待ち200秒を足すと届くので10分 |
| fetch-redirect-counts / fetch | 169 | 10 | 3.6 | |
| fetch-youtube / fetch | 59 | 5 | 5.1 | |
| fetch-youtube / report | 4 | 5 | 75 | |
| regenerate-saikyo / abema_notice | 実測なし | 5 | - | issue へのコメント1つ |
| regenerate-sitemap / sync（slim） | 266 | 15 | 3.4 | |
| run-monthly / closed-issue | 25 | 5 | 12 | |
| sync-birthday-calendar / sync | 164。全件の回は 874（2026-09-19） | 30 | 2.1 | 全件が更新になる回は約15分（docs/notes/birthday-calendar.md） |
| sync-books-calendar / sync（slim） | 571 | 15 | 1.6 | slim の打ち切りが15分なので、これより延ばせない。571秒のうち約6分はテストの全件 |
| sync-dojo-calendar / sync | 117 | 10 | 5.1 | |
| sync-yotei / sync | 171。全件の回は 1,811（2026-09-30） | 45 | 1.5 | 目安の最大30分では全件の回（今の件数で約32分の見込み）に足りないので、段の外の45分にした |
| update-live-channel / unused_prev（slim） | 10 | 5 | 30 | |
| update-live-channel / update | 408 | 30 | 4.4 | |

- research-candidates: `runs-on` を種別 D のときだけ `ubuntu-slim` にした。D の所要の最大は 108秒（11/15）で、指示文の 52秒より長い回があったが、数分までなので条件に合う
- fetch-gsc の段のコメント「ジョブの上限(既定 360分)」を 350分に直した。変えた上限の説明なので、差分の範囲（説明のコメント）の内と判断した

### 検証
- 足した検査 `scripts/tests/test_workflow_timeouts.py` は、変える前のワークフローで23ジョブを挙げて落ち、変えた後は通る
- 書かない入力での手動実行（作業ブランチ。どれも success）:

| ワークフロー | 入力 | ジョブ | ランナー | 所要（秒） | 実行 |
|---|---|---|---|---|---|
| research-candidates | D・dry_run | research | ubuntu-slim | 44 | 51126489861 |
| research-candidates | A・dry_run | research | ubuntu-latest | 94 | 51126563519 |
| check-assets | なし | check | ubuntu-latest | 83 | 51126496111 |
| check-image-links | dry_run | check | ubuntu-latest | 189 | 51126595387 |
| check-meibo | dry_run | meibo・ampai | ubuntu-latest | 101・26 | 51126501653 |
| check-saikyo-unregistered | dry_run | check | ubuntu-latest | 22 | 51126588625 |
| cleanup-branches | dry_run | delete | ubuntu-latest | 39 | 51126507594 |
| cleanup-logs | dry_run | cleanup | ubuntu-latest | 60 | 51126513197 |
| fetch-gsc | inspect・inspect_plan（件数だけ） | fetch | ubuntu-latest | 68 | 51126517039 |
| fetch-hit-counts | dry_run | fetch | ubuntu-latest | 74 | 51126521921 |
| fetch-redirect-counts | dry_run | fetch | ubuntu-latest | 124 | 51126527684 |
| sync-birthday-calendar | apply なし | sync | ubuntu-latest | 152、30分に直した後 87 | 51126533907・51127236074 |
| sync-books-calendar | apply なし・force | sync | ubuntu-slim | 278 | 51126540384 |
| sync-yotei | apply なし | sync | ubuntu-latest | 105、45分に直した後 100 | 51126601464・51127241769 |
| update-live-channel | apply なし | unused_prev・update | ubuntu-slim・ubuntu-latest | 14・265 | 51126547814 |

- 動かさなかったもの（どれも変えたのは `timeout-minutes` の1行だけ）:
  - sync-dojo-calendar: apply なしでも issue にコメントしうる
  - fetch-youtube: 書かない入力が無く、データをコミットしてページを作り直す
  - regenerate-sitemap: 実行したブランチへサイトマップをコミットする
  - run-monthly / closed-issue・regenerate-saikyo / abema_notice・fetch-gsc / robots: issue に書くジョブで、書かない入力では動かない
  - check-image-links / gone_list: dry_run では動かない（データをコミットするジョブ）

### レビュー（新しい文脈のサブエージェント、2回）

| 指摘 | 扱い |
|---|---|
| 要修正: 誕生日カレンダーの10分は、全件が更新になる回（約15分）で切れる | 直した（bb3fa98e2d、30分） |
| 要修正: 予定表の10分は、公開カレンダーの全件を書く回（約30分）で切れる | 直した（bb3fa98e2d、45分） |
| 提案: fetch-gsc の段のコメントの「既定 360分」が合わなくなる | 直した（bb3fa98e2d） |
| 提案: 検査が `ubuntu-slim` の引用符つき・配列を見ない | `簡略化:` のコメントを残した（bb3fa98e2d） |
| 提案: 検査の読み取りを test_push_credentials.py の `jobs()` にそろえる | 見送り（新しい版のほうが、行の後ろのコメントに強い） |
| 提案: 道場部の Claude API の呼び出しに時間切れの指定が無い | 見送り（翌朝にまた読むので害が小さい） |
| 2回目: 要修正なし。提案: 予定表のコメントは「直す」より「書く」が正確 | 見送り（意味は通る。直すとレビューを受けていない差分になる） |

### 取り込みの衝突
docs/decisions/automation.md の末尾で、cloudflare の節（CHAT-1223-YKW-02）と自分の節の追記が衝突した。両方を残し、cloudflare の節を先にした。解いた後の該当箇所（見出しと最初の行）:

```
## 2026-12-23（CHAT-1223-YKW-02）

- 続きの無い判断待ちを全系列から拾い、朝の報告（`actions/morning.md`）に並べる（2026-12-22、平野さん）
（以下、同じ節の4項目）

## 2026-12-23（CHAT-1223-WKP-83、#564）

- CHAT-1223-WKP-81 の節の改善案4（`timeout-minutes` の無いジョブに付ける）と5（research-candidates を `ubuntu-slim` へ）を入れた。（以下略）
```

### マージ
- 衝突を解いた aa90ae88e7 で Python 3,943件がすべて通り、check-assets の手動実行も success https://github.com/retroeater/mj/actions/runs/51128073763
- その間に進んだ cloudflare を取り込んだだけの 9721aec6ef を push（衝突なし。取り込んだ後もワークフローの検査は通る）。範囲: `41236e3e59..9721aec6ef`
- Workers Builds のチェックは success（公開ページは変わらない）
- check-image-links の手動実行は、変えたジョブ `check` が success の後、変えていないジョブ `sns_book` がこの記録の時点で実行中

## 報告

- 状態: 完了
- ブランチ: work/1223-wkp-timeout
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-WKP-83.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-wkp-timeout
- 確認用URL: なし（公開ページは変わらない）
- マージ: 済（9721aec6ef）
- issue: #564（着手・完了のコメント。閉じていない）
- 付けた上限: 23ジョブ（全件の値は `## 経過` の表）。余裕が一番短い3つ:
  - sync-yotei / sync: 45分 ÷ 1,811秒 = 1.5倍（公開カレンダーの全件を書く回。ふだんの回なら約16倍）
  - sync-books-calendar / sync: 15分 ÷ 571秒 = 1.6倍（`ubuntu-slim` の打ち切りが15分なので延ばせない。571秒のうち約6分はテストの全件で、テストが増えると縮む）
  - fetch-gsc / fetch: 350分 ÷ 11,894秒 = 1.8倍（並行化の前の回。後は約30〜35分の見込み）
- research-candidates: 種別 D は `ubuntu-slim` で 44秒 success、A は `ubuntu-latest` のまま 94秒 success
- 手動実行で動かさなかったもの（どれも変えたのは `timeout-minutes` の1行だけ）: sync-dojo-calendar（書かない入力でも issue にコメントしうる）／fetch-youtube（書かない入力が無く、データをコミットする）／regenerate-sitemap（サイトマップをコミットする）／run-monthly の closed-issue・regenerate-saikyo の abema_notice・fetch-gsc の robots（issue に書くジョブ）／check-image-links の gone_list（dry_run では動かず、データをコミットする）
- 判断が必要なこと: なし
- 未確認の項目:
  - 毎朝の運行から呼んだときの種別 D のランナー。12/23 04:00 の `run-daily` のジョブ `sokuho / research` が `ubuntu-slim` で success かを、12/23 の朝にチャット側が見れば済む（手動実行では確かめた）
  - 仮置き: 誕生日カレンダー30分・予定表45分・fetch-hit-counts 10分（指示文の目安どおりなら10・10・5分）／ほかの案: 目安どおりにし、全件を書く回は途中で切れて次の実行で続きを書く／戻し方: 各ワークフローの `timeout-minutes` の1行を書き換える
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ca35d9ff）: https://github.com/retroeater/mj-logs/tree/main/guide/ca35d9ff

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ca35d9ff.md

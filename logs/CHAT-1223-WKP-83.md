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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d682ad21）: https://github.com/retroeater/mj-logs/tree/main/guide/d682ad21

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md

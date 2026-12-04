# CHAT-1204-WKP-27

- 着手日時: 2026-12-04
- 対象issue: #711
- ブランチ: work/1204-wkp
- 着手時HEAD: 805883e6b

## 指示

【Claude作成】Claude Code 向け指示：#711 の見回りのジョブの続き（bot のコミットの見分け方を「リポジトリの活動の API の、cloudflare への push の先頭」に替えて、CHAT-1204-WKP-26 の手順2・3を進める）
Chat-Ref: CHAT-1204-WKP-27
マージ: 承認済み（チャットで。下の「止まる条件」の機械的な条件をすべて満たすときだけ。1つでも満たさなければマージせず止まる）
作業ブランチ: クラウドセッションで実行する。未マージの work/1204-wkp を続けて使う（CHAT-1204-WKP-26 の判断待ちの続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: CHAT-1204-WKP-26 の判断待ちの後（いつでも）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。
（続きの指示）CHAT-1204-WKP-26 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1204-WKP-27` を足す（docs/logs/CHAT-1204-WKP-26.md。この指示の最初のコミットで）。

## 目的

CHAT-1204-WKP-26 の目的（#711: bot のコミットの本番ビルドの失敗を、毎朝の運行の最後の見回りで知らせる）をそのまま進める。WKP-26 が止まった理由（bot のコミットの見分け方の前提の誤り）を、平野さんの決定で直す。

### 決定（2026-12-04、平野さん）
- CHAT-1204-WKP-26 の「決定」はすべてそのまま（案 (3a)、直近24時間の失敗を後で成功していても知らせる、案 (4) はいまは調べない、下の条件でのマージの承認）
- bot のコミットの見分け方は、WKP-26 のログ「代わりの案」の A にする: リポジトリの活動の API で、期間内に cloudflare へ push された先頭（`after`）のうち、コミットの committer が github-actions[bot] のものを選ぶ（actor で絞らず、先頭のコミットの作り手で絞る）
- 毎朝の運行の権限（GITHUB_TOKEN）で活動の API を引けなければ、案 C（bot のコミットを全部取り、scripts/check_build_failure.py と同じく Cloudflare のビルドの API〈Secret `CF_BUILDS_TOKEN`〉で本番〈ブランチ cloudflare〉かを確かめる）に切り替える

### 前提（チャット側。平野さんの決定ではない）
- WKP-26 の「前提」は、bot のコミットの見分け方の行を上の決定で置き換えたうえで、ほかはそのまま（置き場所・未完の扱い〈未完は失敗にせず実行サマリに出す〉・判定の関数・scripts/lib/ に置かない・手動実行の入力と dry_run・知らせ方・文書）
- 手順3 (a) の期間（2026-12-02 18:00〜12-03 06:00 UTC）の bot の push の先頭は 7c84e2bf0・d3424b3f3・00c214b7e の3件（WKP-26 のログ「決めてほしいこと」）
- bot の本番への push は約 5.7 件/日（WKP-26 のログ「WKP-25 の数値への影響」）。使用量の見込み（月 約30〜90分）は変わらない見込み

## 手順

1. WKP-26 のログ `## 経過` の「手順1の確かめ」「食い違い」「代わりの案」を読む。作業ブランチで、活動の API（`GET /repos/retroeater/mj/activity`、ref は cloudflare、activity_type は push）を GITHUB_TOKEN（見回りのジョブに与える権限と同じ）で引けるかを、最小のワークフローの手動実行か見回りの試作の手動実行で確かめる（引けたかと、使った権限をログに書く）。引けなければ決定どおり案 C で作る（`CF_BUILDS_TOKEN` を見回りのジョブにだけ渡す）
2. WKP-26 の手順2のとおり作る（見回りのワークフロー・スクリプト・テスト、run-daily.yml からの呼び出し、REST の再試行と「確かめられず」の扱い、文書、docs/decisions/automation.md に決定〈2026-12-04 の WKP-26・27 の分〉、`#711`・`check-build-failure` の語での洗い出しの表）
3. WKP-26 の手順3のとおり確かめ、止まる条件に当たらなければマージする。#711 には経過のコメント（入れたもの・選んだ見分け方〈A か C か〉・マージのコミット・最初の予約の起動）を書き、閉じない。マージ後の最初の予約の起動（run-daily）の日時と、そこで見回りがどう見えるか（実行サマリの形、dry_run 偽）を、コードを読んで報告に書く

## 止まる条件
- 他セッションの着手中コメントが #711 にある、または #711 が closed
- 活動の API も案 C もうまく作れない（両方の試した結果を書いて止まる）
- 次のマージの条件のどれかを満たさない（満たさなければマージせず止まり、結果をログに書く）:
  - テスト（`python3 -m unittest discover -s scripts/tests`）がすべて通る。自分の変更で落ちると分かっているテストは直してよい
  - 作業ブランチで見回りだけを手動実行（dry_run 真）し、期間を 2026-12-02 18:00〜2026-12-03 06:00 UTC にしたとき、d3424b3f3 の `Workers Builds: mj-ask`・`Workers Builds: mj` の failure の2件（check-run 143701871485・143723500387）をちょうど見つける（ほかの失敗も見つけたら、その check-run を表に書いて止まる）
  - 失敗の無い期間（直近24時間で、REST で事前に失敗が無いと確かめた期間）で、見つける件数が0件
  - 差分が、run-daily.yml・見回りのワークフローとスクリプトとテスト・scripts/check_build_failure.py（使うときの関数の切り出し）・見回りを説明する文書（docs/notes/github-actions.md・docs/notes/cloudflare.md の該当の項）・docs/decisions/automation.md・作業ログに収まる
- 手動実行で外の API の一時的な失敗（時間切れ・5xx）が出たら、失敗したジョブだけを1回再実行し、success なら止まらない
- 未マージの work/ ブランチが run-daily.yml の同じジョブの行・同じ文書の同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所なら止まらずログに書く。WKP-26 の表の origin/work/1115-rsc-autowrite・origin/work/1103-ryo5 は別の箇所と判定済み）。docs/decisions/automation.md の末尾の追記どうしの衝突は、両方を残して解いてよい（解いた後の該当箇所をログに引用する）
- マージ後の check-run の失敗: 今回の変更による失敗なら止まる。書く時点の mj-logs の actions/morning.md の1節に出ている失敗と同じジョブ・同じメッセージの失敗は無関係として止まらない。無関係と判断した失敗は原因を報告に書いて残りの手順を進める
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-WKP-27.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確かめ（2026-12-04）

- 0章: ログの「指示」欄の末尾が指示文の最後の行と一致する
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref のコミット: 全ブランチに無し
- 作業ブランチ: `origin/work/1204-wkp` はローカルと同じ 805883e6b（WKP-26 の判断待ち）。`git merge-base --is-ancestor origin/cloudflare HEAD` は真（取り込み不要）
- CHAT-1204-WKP-26 のログの状態に ` / 続き: CHAT-1204-WKP-27` を足した（最初のコミット e111c71fa）
- #711: open。他セッションの着手中なし（コメントは WKP-25・26 の分だけ）。着手中のコメントを書いた（issuecomment-7409121118）
- 未マージのブランチ: WKP-26 の表のとおり（origin/work/1115-rsc-autowrite は run-daily.yml の先頭のコメントの sokuho の行・`saikyo` の needs と permissions、docs/decisions/automation.md の末尾。origin/work/1103-ryo5 は docs/notes/github-actions.md の `fetch-x-posts.yml` の行）。この指示が変えたのは run-daily.yml の先頭のコメントの wayhome の次の行（1115 の変更は 12〜13 行目で隣り合わない）・末尾の `builds` と `logs` の needs、github-actions.md の `check-build-failure.yml` の行・run-daily.yml の節・権限の表で、別の箇所

### 置き場所と作り（手順1・2）

- **既存の `check-build-failure.yml` にジョブ `patrol` を足し、`workflow_call` で run-daily から呼ぶ**形にした。新しいワークフローのファイルは既定ブランチに無いと作業ブランチで手動実行できない（docs/notes/github-actions.md「ワークフローを変更したとき」）ので、マージ前に作業ブランチで (a)(b) を確かめられる形を選んだ。手動実行は入力 `check_run_id` を空にすると `patrol`（入力 `since`・`until`・`dry_run`、dry_run は既定真）。`check_run_id` を必須から任意に替えた（渡せば今までどおり `notify`）
- 呼ばれたとき（run-daily）は `github.event_name` が呼ぶ側の `workflow_dispatch` になるので、`notify` と `patrol` の `if:` は `github.workflow_ref` に `/check-build-failure.yml@` を含むか（自分が入口か）で見分ける（regenerate-page.yml と同じ形）
- **run-daily の置き場所: 新しいジョブ `builds` を `logs` の前に置いた**。`builds` は `logs` の今の needs（12本）をそのまま持ち、`!cancelled()` で動く。`logs` は `needs: builds`（`builds` を通して12本の後）。理由: bot の push をする本（live・sns・saikyo・images・logpage）がすべて終わった後に見る要があり、`logs` の前に置けば `builds` の結論が同じ朝の mj-logs の actions/morning.md（`logs` が起動する同期）の1節に載る。`logs` の起動が最長10分（未完の待ち）遅れるのは許容とみた
- スクリプト: `scripts/check_bot_builds.py`（scripts/ の直下）。判定は `check_build_failure.py` の `NAME_PREFIX`・`is_build_failure` を使う。REST の取り直しは `actions_status.py` と同じ形（5xx・接続の失敗・タイムアウトを 5 秒・10 秒を挟んで最大3回）
- **期間**: 知らせる失敗は「check-run の完了が期間内（既定は今から24時間）」。push は期間の始めの2時間前から拾う（期間の始めの前に push され、期間内に完了したビルドを拾うため）。前提の例の「26時間に重ねる」は採らなかった: push の時刻で26時間に重ねると、毎朝の運行のコミット（04 時台 JST）が翌朝の見回りにも入り、同じ失敗を2日続けて知らせる。完了の時刻で24時間に切れば重ならない。代わりに、見回りの時刻が前日より遅れた分だけ、その間に完了した失敗を見落とす（`簡略化:` のコメントに上限と次の一手を書いた）
- **見分け方（案 A）**: 活動の API（`GET /repos/retroeater/mj/activity?ref=refs/heads/cloudflare&activity_type=push&time_period=…`、Link の rel="next" でページを送る）の push の先頭（`after`）のうち、push した者が github-actions[bot] のもの、またはコミット（`GET /commits/<sha>`）の committer が github-actions[bot] のもの
- **check-run**: `commits/<sha>/check-runs?filter=all`。やり直す前の失敗も見る（d3424b3f3 の mj-ask は後のやり直し 144020752791 が success で、filter=latest では失敗 143701871485 が見えない）。filter=all には**完了しないまま残る古い in_progress の check-run**がある（d3424b3f3 に3件など）ので、未完は「Worker〈check-run の名前〉ごとの一番新しい check-run〈ID が最大〉が完了していない」で判定する
- **未完**: 30 秒ごとに取り直し、最長 600 秒（`WAIT_LIMIT`）待つ。残れば実行サマリの「未完」の表に出すだけで失敗にしない（前提の既定）。期間の終わりが今なら、待つ間に完了した失敗も数える
  - Code の案（チャット側の判断のため）: 未完は翌朝の見回りで、完了の時刻が期間内に入るので拾われる（失敗なら翌朝に知らせる）。ただし見回りの時刻が遅れた日は上の見落としに当たりうる。今は「未完は失敗にせず実行サマリに出す」のままでよいと考える。気になるなら、未完を `::warning::` の注釈にして morning.md の目に入る形にする案がある
- **確かめられず**: コミット・check-run を引けなかった push は「確かめられず」の表に出し、ジョブを失敗させる（dry_run でも）。活動の API を引けないときも失敗
- **後の成功の列**: 期間内に拾った push（人の push を含む）の先頭の check-run から、同じ名前の success で、失敗より後に完了した一番早いものを出す（期間の外は見ない）
- 簡略化（`簡略化:` のコメント2つ）: 期間を前回の見回りの時刻に合わせないこと、同じ SHA が先に作業ブランチへ push されているとプレビューの check-run も同じコミットに付くこと（2026-11 に0件、WKP-26）
- 1回の所要: (a) 25 秒、(b) 39 秒（ジョブの開始〜終了）。1日1回で月 約 30 回 × 1 分（切り上げ）≈ 30 分。未完を待つ日は最長 +10 分

### テスト

- `scripts/tests/test_check_bot_builds.py`（12件。ネットワークに出ない。固定値は d3424b3f3・00c214b7e の実物の check-run から）: time_period の選び方、bot の push の見分け（push した者・committer・削除の push）、古い in_progress を未完にしないこと、期間の境目、後の成功、人の push の失敗を数えないこと、確かめられずで dry_run でも失敗、未完を待って拾うこと、上限で未完に残すこと、実行サマリの表、活動の API のページ送りの打ち切り
- `python3 -m unittest discover -s scripts/tests`: `Ran 2628 tests` `OK`（実装の後）

### 手動実行（手順3、dry_run 真、作業ブランチ work/1204-wkp）

起動はセッションのトークンの `POST /repos/retroeater/mj/actions/workflows/check-build-failure.yml/dispatches`（ref work/1204-wkp、check_run_id 空）。

**活動の API は GITHUB_TOKEN で引けた**（ジョブ `patrol` の権限は `checks: read`・`contents: read`）。案 A のまま作った（案 C は要らない）。

(a) run 47319545909（570cf6a55、since 2026-12-02T18:00:00Z・until 2026-12-03T06:00:00Z）: patrol success（10:49:46〜10:50:11 UTC、25 秒）、notify skipped。実行サマリ（ジョブのログから）:

```
- 期間(check-run の完了): 2026-12-02T18:00:00Z 〜 2026-12-03T06:00:00Z(push は 2026-12-02T16:00:00Z から拾う)
- cloudflare への push: 25 件、うち先頭が bot のコミット: 3 件
- 失敗: 2 件 / 未完: 0 件 / 確かめられず: 0 件

| コミット | push | check-run | ID | 完了 | 後の同じ Worker の成功 |
|---|---|---|---|---|---|
| d3424b3f3 | 2026-12-02T19:06:41Z | Workers Builds: mj | 143723500387 | 2026-12-02T19:37:57Z | 00c214b7e の 143724038069(2026-12-02T19:38:43Z) |
| d3424b3f3 | 2026-12-02T19:06:41Z | Workers Builds: mj-ask | 143701871485 | 2026-12-02T19:09:34Z | d3424b3f3 の 144020752791(2026-12-03T04:53:22Z) |

- dry-run のため、失敗を見つけてもジョブは失敗させない
```

→ d3424b3f3 の失敗2件（143701871485・143723500387）をちょうど見つけた。bot の push の先頭3件は前提のとおり 7c84e2bf0・d3424b3f3・00c214b7e

(b) 事前の確かめ（REST、10:49:52 UTC）: 直近26時間に cloudflare へ push された先頭 36 件の「Workers Builds:」の check-run（filter=all）で、直近24時間に完了した failure は 595116a67 の `Workers Builds: mj`（144821897782、04:34:39 UTC）の1件だけ。これは Claude（人）の push で、notify が知らせた分（run 47267587051、WKP-25）。bot の push の先頭の失敗は0件。見回りはこれを数えないはず

(b) run 47319673444（570cf6a55、since・until 空）: patrol success（10:50:34〜10:51:13 UTC、39 秒）。実行サマリ:

```
- 期間(check-run の完了): 2026-12-03T10:50:38Z 〜 2026-12-04T10:50:38Z(push は 2026-12-03T08:50:38Z から拾う)
- cloudflare への push: 36 件、うち先頭が bot のコミット: 9 件
- 失敗: 0 件 / 未完: 0 件 / 確かめられず: 0 件
```

→ 見つけた件数0件（人の push の失敗 595116a67 は数えていない）

### 文書の洗い出し（`git grep -n '#711'`・`check-build-failure`、docs/logs を除く）

| 箇所 | 記述 | 扱い |
|---|---|---|
| docs/notes/github-actions.md「ワークフローの一覧」の `check-build-failure.yml` の行 | 起動・判定の説明（bot のコミットに触れていない） | ジョブ `patrol` と入口（run-daily の `builds`・手動）を足した |
| docs/notes/github-actions.md「run-daily.yml」 | `logs` が最後のジョブ | `builds` の項を `logs` の前に足した（見分け方・期間・未完・確かめられず・置き場所の理由・所要） |
| docs/notes/github-actions.md「権限と Secret の渡し方」の表 | `check-build-failure` の `notify` の行だけ | `run-daily` の `builds` の行を足した |
| docs/notes/cloudflare.md「ビルドが Cloning で失敗したとき」の失敗の通知の段 | `check_run` で起動する、とだけ | bot のコミットでは起動しないこと（GitHub の決まり）と、`builds` が見回ることを足した |
| docs/decisions/automation.md・operations.md の過去の節 | その時点の決定・申送り（「起動せず通知が出ない」など） | 決定の記録なので直さない |
| docs/decisions/cloudflare.md・docs/notes/cloudflare.md の `mj-builds-read`・`CF_BUILDS_TOKEN` の記述 | notify のトークン | 見回りはトークンを使わないので直さない |

「bot のコミットの失敗は知らされない」「#711 で検討中」と読める記述は docs/notes・handover・CLAUDE.md に無かった（`#711` の出現は docs/decisions だけ）。

## 報告

- 状態: 対応中
- ブランチ: work/1204-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1204-wkp/docs/logs/CHAT-1204-WKP-27.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-wkp
- 確認用URL: なし
- マージ: 未
- issue: #711
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 66d85d4a）: https://github.com/retroeater/mj-logs/tree/main/guide/66d85d4a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3a03d456.md

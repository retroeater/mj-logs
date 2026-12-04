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

ガイド文書（この版を写した時点の最新、mj 1d31f9aa）: https://github.com/retroeater/mj-logs/tree/main/guide/1d31f9aa

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3a03d456.md

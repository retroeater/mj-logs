# CHAT-1204-WKP-26

- 着手日時: 2026-12-04
- 対象issue: #711
- ブランチ: work/1204-wkp
- 着手時HEAD: 1d31f9aad

## 指示

【Claude作成】Claude Code 向け指示：#711 の手当て。毎朝の運行（run-daily）の最後に、直近24時間の bot のコミットの本番ビルドの失敗を見回るジョブを足す
Chat-Ref: CHAT-1204-WKP-26
マージ: 承認済み（チャットで。下の「止まる条件」の機械的な条件をすべて満たすときだけ。1つでも満たさなければマージせず止まる）
作業ブランチ: クラウドセッションで実行する。work/1204-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。
（続きの指示）CHAT-1204-WKP-25 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1204-WKP-26` を足す（docs/logs/CHAT-1204-WKP-25.md。この指示の最初のコミットで）。

## 目的

github-actions[bot]（GITHUB_TOKEN の push）のコミットでは、外部の check-run の `check_run` がワークフローを起動しないため、`check-build-failure.yml`（#561）がそのコミットの本番の Workers Builds の失敗を知らせない（#711。原因の確かめは CHAT-1204-WKP-25 のログ「2. GitHub の文書」「3. 実物」）。毎朝の運行の最後に、直近の bot のコミットのビルドを REST で見回り、失敗があればジョブを失敗させて今と同じ失敗通知メールで知らせる。

### 決定（2026-12-04、平野さん）
- #711 の手当ては、CHAT-1204-WKP-25 の案 (3a)「毎朝の運行の最後に、直近の bot のコミットの Workers Builds を見回るジョブ」にする
- 知らせるのは「直近24時間に失敗があったもの」。後で別のビルドが成功していても知らせる（cloudflare の先頭が失敗のままのものだけに絞らない）
- 案 (4)（Cloudflare の Workers Builds のイベント〈Queues〉で知らせる）は、いまは調べない。見回りを入れた後、1か月ほど様子を見てから要るかを決める（時機はチャット側がカレンダーと予約で持つ。この指示では issue を起こさない）
- マージは、下の「止まる条件」の機械的な条件をすべて満たすときに承認する

### 前提（チャット側。平野さんの決定ではない）
- run-daily.yml の今の最後のジョブは `logs`（`needs: [saikyo, images, dojo, branches, meibo, birthday, unregistered, xconvert, logpage, sokuho, xcyber, wayhome]`。cloudflare の .github/workflows/run-daily.yml 270行付近。チャット側が 2026-12-04 に REST で読んだ）。見回りのジョブの置き場所（`logs` の前か後か、並行か）は、bot の push をするジョブがすべて終わった後で、mj-logs の朝の報告への写し（`logs`）との順序を Code が決める。決めた理由をログに書く
- bot が cloudflare に push する箇所の一覧は CHAT-1204-WKP-25 のログ「4.」。見回りは push した箇所に手を入れず、cloudflare の first-parent の履歴から「直近24時間に cloudflare に入った、押した者が github-actions[bot] のコミット」を選び、各コミットの「Workers Builds:」で始まる check-run を見る（作り手の app は cloudflare-workers-and-pages。WKP-25 の「3.」）。境目の取りこぼしを避けるために期間を少し重ねるか（例 26時間）は Code が決め、理由を書く
- run-daily 自身が入れたコミットのビルドが見回りの時点で未完のことがある（bot のコミットのビルドの所要は中央値52秒・p90 86秒、WKP-25 の「4.」）。未完のものは上限を決めて待ち、上限を超えたら「未完」として報告する（失敗として知らせるか、未完のまま翌日に回すかは Code の案を経過に書き、チャット側が後で判断する。今回は「未完は失敗にせず、実行サマリに出す」を既定にする）
- 判定は既存の scripts/check_build_failure.py（`is_build_failure` など）を使えるなら使う（WKP-25 の「6.」）。新しく置くスクリプトは scripts/ の直下に置き、scripts/lib/ には置かない（scripts/lib/** の push は regenerate-page.yml を起動する〈要確認〉）
- 失敗を見つけたときの知らせは、ジョブの失敗（GitHub の失敗通知メール）。実行サマリに、コミット・check-run の名前・ID・完了時刻・後で同じ Worker のビルドが成功しているかを表で出す。issue には書かない
- 見回りは手動実行でも動かせるようにする（入力: 見る期間の始めと終わり〈または時間の長さ〉、dry_run〈既定は真: 失敗を見つけてもジョブを失敗させず、実行サマリに出すだけ〉）。予約の起動（run-daily からの呼び出し）では dry_run を偽にする
- Actions の使用量の見込みは月 約30〜90分（WKP-25 の「6.」）。実装後の1回の所要を測ってログに書く
- 新しいワークフローを足すなら docs/notes/github-actions.md「ワークフローを変更したとき」の新しいワークフローの扱いに従う（要確認）

## 手順

1. 同じ論点（#711・ビルドの失敗の通知）の他セッションの着手中コメントが無いことを確かめ、#711 に着手中のコメントを書く。`git branch -r --no-merged origin/cloudflare` で、変えるファイル（run-daily.yml・check-build-failure 系・新しいワークフローとスクリプト・下の文書）を変えている未マージのブランチを確かめる。上の前提の run-daily.yml の構造と、bot のコミットの見分け方（押した者・作り手の app）を実物で確かめ、食い違えば止まる
2. 見回り（ワークフロー〈run-daily から呼ぶ reusable か、run-daily のジョブか〉・スクリプト・テスト）を作り、run-daily.yml から呼ぶ。REST の一時的な失敗（時間切れ・5xx）は再試行し、確かめられなかったコミットは「確かめられず」として実行サマリに出し、ジョブを失敗させる（黙って通さない）。テスト（`python3 -m unittest discover -s scripts/tests`）を通す。変えたワークフローを説明する文書（docs/notes/github-actions.md の run-daily.yml・check-build-failure.yml・新しいワークフローの項、docs/notes/cloudflare.md のビルドの失敗の通知を書いた節〈あれば〉）を直す。docs/decisions/automation.md に上の決定を足す。文書の中で「bot のコミットの失敗は知らされない」「#711 で検討中」と読める記述を `git grep -n '#711'` と `check-build-failure` の語で洗い、直した箇所を表にする
3. 作業ブランチで見回りだけを手動実行（dry_run 真）し、次を確かめる: (a) 期間を 2026-12-02 18:00〜2026-12-03 06:00 UTC にしたとき、d3424b3f3 の `Workers Builds: mj-ask`・`Workers Builds: mj` の failure の2件を見つける（WKP-25 の「3.」の表の check-run 143701871485・143723500387）、(b) 失敗の無い期間（直近24時間で、REST で事前に失敗が無いと確かめた期間）で、見つける件数が0件。結果の実行サマリの表をログの `## 経過` に引く。止まる条件に当たらなければマージし、マージ後の最初の予約の起動（run-daily）がいつで、そこで見回りがどう見えるか（実行サマリの形、dry_run 偽）を、コードを読んで報告に書く（チャット側が翌朝に確かめる）。#711 には経過のコメント（入れたもの・マージのコミット・最初の予約の起動）を書き、閉じない（初回の確かめの後にチャット側が閉じる指示を出す）。本文・ラベルは変えない

## 止まる条件
- 他セッションの着手中コメントが #711 にある、または #711 が closed
- 手順1の前提の確かめで食い違いがある（run-daily.yml の構造、bot のコミットの見分け方）
- 次のマージの条件のどれかを満たさない（満たさなければマージせず止まり、結果をログに書く）:
  - テスト（`python3 -m unittest discover -s scripts/tests`）がすべて通る。自分の変更で落ちると分かっているテストは直してよい
  - 手順3 (a) で、d3424b3f3 の失敗2件（143701871485・143723500387）をちょうど見つける（ほかの失敗も見つけたら、その check-run を表に書いて止まる）
  - 手順3 (b) で、見つける件数が0件
  - 差分が、run-daily.yml・見回りのワークフローとスクリプトとテスト・scripts/check_build_failure.py（使うときの関数の切り出し）・上の手順2の文書・docs/decisions/automation.md・作業ログに収まる
- 手順3の手動実行で外の API の一時的な失敗（時間切れ・5xx）が出たら、失敗したジョブだけを1回再実行し、success なら止まらない
- 未マージの work/ ブランチが run-daily.yml の同じジョブの行・同じ文書の同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所なら止まらずログに書く）。docs/decisions/automation.md の末尾の追記どうしの衝突は、両方を残して解いてよい（解いた後の該当箇所をログに引用する）
- マージ後の check-run の失敗: 今回の変更による失敗なら止まる。書く時点の mj-logs の actions/morning.md の1節に出ている失敗と同じジョブ・同じメッセージの失敗は無関係として止まらない。無関係と判断した失敗は原因を報告に書いて残りの手順を進める
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-WKP-26.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確かめ（2026-12-04）

- 0章: ログの「指示」欄の末尾が指示文の最後の行と一致する
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref のコミット: 全ブランチに無し
- 作業ブランチ: ローカルの `work/1204-wkp` が `origin/cloudflare` の祖先（`origin/work/1204-wkp` もマージ済み）→ `git checkout work/1204-wkp` のうえ `git merge --ff-only origin/cloudflare`（Already up to date。起点 1d31f9aad）
- CHAT-1204-WKP-25 のログの状態に ` / 続き: CHAT-1204-WKP-26` を足した（最初のコミット 8fc67ce20）

### 手順1の確かめ

- #711: open。コメントは WKP-25 の着手中（09:26）と着手の解除（09:34）の2件だけで、他セッションの着手中は無い。実装の前に止まったので、着手中のコメントは書かず、判断待ち（着手していない）のコメントを1件だけ書いた
- 未マージのブランチ（`git branch -r --no-merged origin/cloudflare`）のうち、変えるファイルに当たるもの:

| ブランチ | 当たるファイル | 箇所 | 判定 |
|---|---|---|---|
| origin/work/1115-rsc-autowrite（最終 2026-12-01） | run-daily.yml・docs/decisions/automation.md | run-daily.yml の先頭のコメント（sokuho の行）・`saikyo` の `needs`・`saikyo` の permissions。automation.md は末尾の追記 | 見回りは末尾（`logs` の前後）なので別の箇所。止まらない |
| origin/work/1103-ryo5（最終 2026-11-03） | docs/notes/github-actions.md | `fetch-x-posts.yml` の行 | 別の節。止まらない |
| origin/work/1204-prp | scripts/tests/ の別のテスト | — | 関係なし |

- run-daily.yml の構造: 前提どおり。最後のジョブは `logs`（271行目付近、`needs: [saikyo, images, dojo, branches, meibo, birthday, unregistered, xconvert, logpage, sokuho, xcyber, wayhome]`、`if: ${{ !cancelled() }}`、mj-logs の `sync-from-mj.yml` を起動）。push するジョブ（live・sns・saikyo・images・logpage、branches はブランチの削除）はすべて `logs` の needs の下にある
- **bot のコミットの見分け方: 前提と実物が食い違う（止まる条件）**

### 食い違い: 「cloudflare の first-parent の履歴の、押した者が github-actions[bot] のコミット」は、本番でビルドされた bot の push と一致しない

前提は「cloudflare の first-parent の履歴から、直近24時間に cloudflare に入った github-actions[bot] のコミットを選ぶ」。実物では、人が作業ブランチで `origin/cloudflare` を取り込んだマージコミットを cloudflare へ fast-forward で push すると、cloudflare の first-parent は作業ブランチの側をたどり、その間に bot が cloudflare に直接 push したコミットは2番目の親の側に回る。逆に、作業ブランチの手動実行で bot がその作業ブランチに積んだコミット（プレビューでビルドされる）が first-parent に入る。

比べ方: リポジトリの活動の API（`GET /repos/retroeater/mj/activity?ref=refs/heads/cloudflare&actor=github-actions[bot]&activity_type=push&time_period=month`）で「bot が cloudflare に push した先頭（`after`）」を取り（2026-11-04〜12-04 で 175 件）、`git log origin/cloudflare --first-parent --author=github-actions[bot]` と 2026-11-05 以降で突き合わせた。

| | 件数（2026-11-05〜12-04） |
|---|---|
| bot が cloudflare へ push した先頭（活動の API） | 171 |
| first-parent の bot のコミット | 141 |
| 活動の API にあって first-parent に無い（**取りこぼす本番の push**） | 68 |
| first-parent にあって活動の API に無い（**作業ブランチの bot のコミット。プレビュー**） | 38 |

- 取りこぼす例: 388656308（2026-12-03 19:07 UTC、chore: regenerate live/ …）・26f41230e（同 19:15、chore: update broken image list）・02195513c（11-28、saikyo/）。どれも Cloudflare の check suite の head_branch は `cloudflare`（本番）。12-03 の毎朝の運行のコミットが first-parent に無いので、前提のままだと翌朝の見回りで run-daily のコミットを見落とす日が出る
- 余分に入る例: 026390e2e（work/1201-prp-pg）・030e53b5b（work/1125-lvp-top）・06e90857c（work/1130-prp-pre）。check suite の head_branch は作業ブランチ（プレビュー）。プレビューの失敗を本番の失敗として知らせる誤報になる（#634 で除いた誤報と同じ型）
- 補足: 同じ期間に人（Claude）が cloudflare に push した 584 件で、先頭が bot のコミットだった push は 0 件

**WKP-25 の数値への影響**: WKP-25 の「4.」の bot のコミットの件数（約 4.7 件/日）と「3.」の突き合わせ（bot 44 件）は first-parent で数えたので、作業ブランチの bot のコミット（プレビュー）を含み、cloudflare への直接の push の一部を落としている。bot が cloudflare に push した先頭は 171 件/30 日 ≈ **約 5.7 件/日**。「bot のコミットの check-run では check_run が起動しない」という結論は、プレビューの分も同じ決まり（head SHA が Actions に結び付く）に当たるので変わらない。(3a) の使用量の見込み（月 約 30〜90 分）は、1 日 1 回の実行で API を引く回数が少し増えるだけで変わらない見込み

### 代わりの案（チャット側の判断待ち）

| 案 | 選び方 | 良い点 | 気になる点 |
|---|---|---|---|
| A（推奨） | 活動の API で、期間内に cloudflare へ push された先頭（`after`）のうち、コミットの committer が github-actions[bot] のものを選ぶ（actor で絞らず、先頭のコミットの作り手で絞る。人の push の先頭が bot のコミットの場合も拾う） | 本番でビルドされる SHA（push の先頭）そのものを見る。作業ブランチの bot のコミットは入らない。push の箇所に手を入れない | GITHUB_TOKEN（`contents: read`）でこの API を引けるかは未確認（作業ブランチの手動実行で確かめる）。`time_period` は day・week・month などの粒度なので、期間は `timestamp` でスクリプトが絞る。1回の push に複数のコミットがあっても、ビルドされるのは先頭だけなので先頭だけ見る |
| B | cloudflare から届く bot のコミットを全部（`git log --author`、first-parent なし）取り、Cloudflare の check suite の head_branch が `cloudflare` のものに絞る | 活動の API を使わない | head_branch は「最初に push されたブランチ」で、本番かの判定としては間接的。コミットごとに check suite を引くので REST が増える |
| C | B の絞り込みを、`check_build_failure.py` と同じく Cloudflare のビルドの API（`CF_BUILDS_TOKEN`）でブランチを確かめる形にする | 本番かを Cloudflare の側で確かめる（#634 と同じ） | Secret を run-daily の新しいジョブにも渡す。API の呼び出しが増える |

### 決めてほしいこと

- bot のコミットの見分け方を A（活動の API の push の先頭）に替えてよいか（B・C でもよい）。決まれば、この指示の残り（手順2・3）をそのまま進められる。手順3 (a) の期間（2026-12-02 18:00〜12-03 06:00 UTC）の bot の push の先頭は 7c84e2bf0・d3424b3f3・00c214b7e の3件で、d3424b3f3 の失敗2件を見つける確かめはそのまま使える

## 報告

- 状態: 判断待ち / 続き: CHAT-1204-WKP-27
- ブランチ: work/1204-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1204-wkp/docs/logs/CHAT-1204-WKP-26.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-wkp
- 確認用URL: なし
- マージ: 未（止まる条件「手順1の前提の確かめで食い違いがある（bot のコミットの見分け方）」に当たったため。実装は始めていない）
- issue: #711（判断待ちのコメントだけ。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  - 前提の「cloudflare の first-parent の履歴の bot のコミット」は、本番でビルドされた bot の push と一致しない（30日で本番の push 171件のうち68件を落とし、作業ブランチの bot のコミット38件を含む。`## 経過` の「食い違い」）。見分け方を案 A（リポジトリの活動の API で、cloudflare への push の先頭のうち committer が github-actions[bot] のもの）に替えてよいか
  - WKP-25 の bot のコミットの件数（約 4.7 件/日）は first-parent で数えた値で、cloudflare への bot の push の先頭は約 5.7 件/日（結論・推奨は変わらない）
- 未確認の項目:
  - GITHUB_TOKEN（`contents: read`）でリポジトリの活動の API を引けるか（案 A を選んだら、作業ブランチの手動実行で確かめる）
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

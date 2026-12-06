# CHAT-1207-PCR-09

- 着手日時: 2026-12-07
- 対象issue: #668
- ブランチ: work/1207-pcr
- 着手時HEAD: 88e5c15c5

## 指示

【Claude作成】Claude Code 向け指示：upsert-issue と知らせの段を、書き込みのトークンを依存に渡さない形に直し、走査のテストで既定のトークンも数える（#668 の残り）
Chat-Ref: CHAT-1207-PCR-09
マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる
貼る時機: いつでも（CHAT-1205-PCR-06 は cloudflare にマージ済み〈ab7c0c8ee〉。run-weekly〈12-07〉で commit-push の push を確かめ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1207-pcr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1207-pcr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#668 の残りを片付ける。依存を入れる job の中で、既定でトークンを受け取る段（`actions/github-script`・共通の部品 `upsert-issue`）が書き込みの権限を持ったまま動いている所を、依存を入れない別の job に移し、走査のテストで既定のトークンも数えて例外を0にする。

### 決定（2026-12-05・12-07、平野さん）
- 2026-12-05: 残りは2本に分け、PCR-06（commit-push・abema、マージ済み）の後に、この指示で `upsert-issue`・知らせの5段（`regenerate-page.yml:regenerate` の2段・`update-live-channel.yml:update` の層2・層3の知らせ3段）・PCR-04 で当たった9つの job（`check-image-links.yml`: check・saikyo・sns_book、`check-meibo.yml`: meibo・ampai、`check-saikyo-unregistered.yml`: check、`check-wayhome.yml`: check、`sync-dojo-calendar.yml`: sync、`sync-yotei.yml`: sync）・`fetch-redirect-counts.yml:fetch` の #568 へのコメント（PCR-06 で足した）・既定のトークンも数える走査のテストの読み方を直す
- 2026-12-07: 直し方は PCR-01〜06 と同じ形で Code が案を出してそのまま進める（知らせの段を、依存を入れない別の job〈権限は最小。issue に書くなら `issues: write` だけ〉に移し、結果は job の出力で渡す）
- マージは条件付きで承認する。次をすべて満たせば Code がそのまま cloudflare へマージする
  1. テスト（CLAUDE.md の Python・Node すべて）が全部通る（例外なし）
  2. 変えたワークフローすべてで、作業ブランチを ref にした手動実行（書き込まない形）が success。書き込まない形の無い本は bare の確かめで代え、その旨をログに書く
  3. 分けた job を bare リポジトリの4通り（変更あり・変更なし・リモートが先行・横取り）で確かめる。job の出力の受け渡しと、issue に書く条件・文面が変わらないことを含む
  4. zizmor（`security-check.yml`）の指摘の件数が origin/cloudflare より増えない
  5. 差分が、`upsert-issue`・それを使うワークフロー・知らせの段のあるワークフロー・呼ぶ側（`run-daily.yml` など）の権限・テスト・説明の docs（`docs/notes/github-actions.md`・`docs/decisions/security.md`・このログ）だけ
  6. 既定のトークンも数える走査のテストで、例外が0。直す前のコード（origin/cloudflare）では、今回の対象で落ちる
  7. 呼ばれ方ごとの振る舞い（コミットするか、書く先、issue に書く条件と文面、入力の意味）が変わらない
  8. サブエージェントのレビューの指摘が残っていない

### 前提（チャット側。平野さんの決定ではない）
- 手本は PCR-05（`update-live-channel.yml` の `unused_prev`）・PCR-06（`regenerate-saikyo.yml` の `abema_notice`、`check-image-links.yml` の `gone_list`）の形と、走査のテスト `scripts/tests/test_push_credentials.py`。規則は `docs/notes/github-actions.md`「権限と Secret の渡し方」。後に回したものの一覧は `docs/decisions/security.md` の CHAT-1205-PCR-06 の節
- 対象の一覧は PCR-04・PCR-06 のログのもの（要確認）。走査のテストを既定のトークンも数える読み方にして origin/cloudflare で回し、当たる job・段を表にしてから直す。一覧に無いものが当たったら、それも直す対象に含めてよい（表に「一覧に無かった」と印を付ける）
- `regenerate-page.yml` は PRP の系列も触る（pro/ の公開の作業）。チャット側から PRP のチャットへ、この指示を出すことを伝えてある。未マージの PRP の作業ブランチ（例: work/1206-prp-mens・work/1206-prp-hdr〈要確認〉）との重なりを特に確かめる
- `update-live-channel.yml` の手動実行は `apply`・`yotei_apply`・`calendar_apply` をすべて外す（本番のシート・カレンダーに書かない。docs/notes/live-channel-write.md「チャット側の指示」）。ほかの本も書かない入力（dry_run など）で動かす
- 分けた job が本番で初めて動くのは、翌朝 04:00 の run-daily（知らせの段は書く条件を満たした日だけ）、`fetch-redirect-counts` は 2027-01-01 の run-monthly。チャット側が確かめる

## 手順
1. 確かめ: 走査のテストを既定のトークンも数える読み方にして origin/cloudflare で回し、当たる job・段（と、その段が受け取るトークンの権限）を表にする。未マージの work/ ブランチとの重なりを確かめる
2. 直す: 決定の形で直す。`docs/notes/github-actions.md`（`upsert-issue` の節・「今の渡し方」の表など、実物に合わせて）と `docs/decisions/security.md` に 2026-12-05・12-07 の決定を足し、#668 で直したものの一覧を仕上げる
3. 確かめてマージ: テスト、手動実行、bare の4通り、zizmor の比べ、サブエージェントのレビューを行い、マージの条件をすべて満たせばマージする。#668 に、直したもの・マージの SHA をコメントする（本文・状態・ラベルは変えない。閉じるかはチャット側が本番の確かめの後に決める）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 手順1の前提が実物と大きく食い違う（一覧より多い・少ないのは表に書いて進めてよい。走査のテストの読み方が作れないときは止まる）
- 未マージの work/ ブランチが、変えるファイルの同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く。外したものは走査のテストの例外として名前を挙げ、条件6は「例外は外したものだけ」と読む〉、全部が重なるときだけ止まる）
- 決定の形にすると、呼ばれ方ごとの振る舞いが変わる（変わる点を書いて止まる）
- 手動実行の失敗: 今回の変更による失敗は止まる。外のサイト・API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。今回の変更と無関係な失敗は、原因をログに書いたうえで、マージの条件2は満たさないものとして判断待ちで止まる
- 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手順1の表、手動実行の run の URL、bare の4通りの結果（分けた job ごと）、zizmor の件数（両方）、走査のテストの結果（origin/cloudflare で落ちたもの・作業ブランチの例外の一覧）、マージの条件1〜8の成否を表で書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-PCR-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致することを確かめた
- 同じ Chat-Ref のコミットは無い（`git log --all --grep`）。`PCR` は既存の系列。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- #668 は open。他のセッションの着手中コメントは無い（最後は CHAT-1205-PCR-06 のマージの報告）。着手中のコメントを書いた（issuecomment-7466984101）
- 作業ブランチ: `work/1207-pcr` はリモートにもローカルにも無かったので、`git checkout -b work/1207-pcr origin/cloudflare`（88e5c15c5）で作った

### 手順1: 既定のトークンも数える読み方と、origin/cloudflare で当たる job・段

`scripts/tests/test_push_credentials.py` に次を足した（読み方）:

- 既定でトークンを受け取る action の段も、トークンを受け取る段として数える。対象は `actions/github-script@…` と、`.github/actions/*/action.yml` が `actions/github-script@` を使うローカルの部品（今は `upsert-issue` だけ。読み方が壊れないよう一覧を確かめるテストも足した）。`actions/checkout`・`actions/setup-python` も既定でトークンを受け取るが、依存を入れる前に動く段なので数えない（簡略化として docstring に書いた）
- 依存を入れる job は `issues: write` を持たない（issue の読み書きは依存を入れない別の job に移すため）

origin/cloudflare のワークフローに当てた結果（2本のテストとも同じ12の job で落ち、一覧に無かったものは無い）:

| ワークフロー:job | 権限 | 既定でトークンを受け取る段 | 一覧 |
|---|---|---|---|
| check-image-links.yml:check | contents: read・issues: write | 今の issue の本文を読む（upsert-issue read）・結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-image-links.yml:saikyo | contents: read・issues: write | 結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-image-links.yml:sns_book | contents: read・issues: write | 今の issue の本文を読む・結果をissueに反映 | PCR-04 の9つ |
| check-meibo.yml:meibo | contents: read・issues: write | 結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-meibo.yml:ampai | contents: read・issues: write | 結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-saikyo-unregistered.yml:check | contents: read・issues: write | 結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-wayhome.yml:check | contents: read・issues: write | 前回の知らせを読む（upsert-issue read）・知らせを書く（upsert-issue notice） | PCR-04 の9つ |
| sync-dojo-calendar.yml:sync | contents: read・issues: write | 結果をissueに知らせる（github-script） | PCR-04 の9つ |
| sync-yotei.yml:sync | contents: read・issues: write | 予定表の変化をissueに知らせる・カレンダーの作成が止まった所をissueに残す（github-script） | PCR-04 の9つ |
| regenerate-page.yml:regenerate | contents: write・issues: write | 帰り道の前回の知らせを読む・帰り道の知らせを書く（github-script） | 知らせの5段のうち2段 |
| update-live-channel.yml:update | contents: write・issues: write | 層2 未登録の名前をissueに知らせる（github-script）・層3 掲載の保留を常設issueに書く（upsert-issue state）・層3 今日の保留をコメントする（upsert-issue comment） | 知らせの5段のうち3段 |
| fetch-redirect-counts.yml:fetch | contents: write・issues: write | '#568 にコメント'（upsert-issue comment） | PCR-06 で足した #568 へのコメント |

依存を入れない job（`cleanup-logs`・`run-daily` の `xconvert-issue`・`run-monthly` の `closed-issue`・`run-weekly` の `webanalytics`）と、依存を入れても権限が読むだけの job（`check-assets` の `check`）は当たらない。

### 未マージの work/ ブランチとの重なり

`git branch -r --no-merged origin/cloudflare` の7本（work/1207-pcr を除く）で、変えるファイル（上の9本のワークフロー・`upsert-issue`・`run-daily.yml`・`run-weekly.yml`・`run-monthly.yml`・走査のテスト・`docs/notes/github-actions.md`・`docs/decisions/security.md`）を変えているもの:

- `work/1115-rsc-autowrite`: `run-daily.yml` の `saikyo` の `needs` と `sokuho` の権限（`issues: write` を足す）。今回は `run-daily.yml` の呼ぶ側の権限を変えない見込みで、変えても別の箇所。止まらない。ただし、このブランチがマージされると `research-candidates.yml`（依存を入れる）を `issues: write` で呼ぶので、その時点で走査のテストが当たる可能性がある（その指示の側で確かめる）
- `work/1103-ryo5`: `docs/notes/github-actions.md` の一覧の表の `fetch-x-posts.yml` の行。別の箇所なので止まらない
- PRP の系列（指示文の例の work/1206-prp-mens・work/1206-prp-hdr）は未マージのブランチの一覧に無い（マージ済みか無い）。未マージの PRP のブランチ（1130-prp-pre・1203-prp-yt・1204-prp-nenpyo・1206-prp-docs3）は `regenerate-page.yml` を変えていない

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f268ac46）: https://github.com/retroeater/mj-logs/tree/main/guide/f268ac46

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f268ac46/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f268ac46/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f268ac46/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f268ac46/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f268ac46/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f268ac46/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f268ac46.md

# CHAT-1205-PCR-06

- 着手日時: 2026-12-05
- 対象issue: #668
- ブランチ: work/1205-pcr
- 着手時HEAD: 6c393be02

## 指示

【Claude作成】Claude Code 向け指示：共通の部品 commit-push と abema を、書き込みの資格情報を依存に渡さない形に直す（fetch-redirect-counts・fetch-youtube・abema を走査のテストの例外から外す）
Chat-Ref: CHAT-1205-PCR-06
マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる
貼る時機: いつでも（CHAT-1204-PCR-05 は cloudflare にマージ済み〈b169e6670〉）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-pcr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-pcr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#668 の続き。PCR-01〜05 で直した形（`fetch-gsc.yml`・`update-live-channel.yml`）を、共通の部品 `commit-push` と `regenerate-saikyo.yml:abema` に広げ、走査のテストの例外（`fetch-redirect-counts.yml:fetch`・`fetch-youtube.yml:fetch`・`regenerate-saikyo.yml:abema`）を0にする。

### 決定（2026-12-05、平野さん）
- 残りは2本に分ける。この指示（PCR-06）は `commit-push` とそれを通る `fetch-redirect-counts.yml`・`fetch-youtube.yml`、と `regenerate-saikyo.yml:abema`。`upsert-issue`・知らせの段（`regenerate-page.yml:regenerate` の2段・`update-live-channel.yml:update` の3段）・PCR-04 で当たった9つの job・既定のトークンを数える走査のテストの読み方は、このマージの後の別の指示（PCR-07）
- 直し方は PCR-01〜05 と同じ形で Code が案を出してそのまま進める（`commit-push`: checkout に資格情報を残さず、push の段だけにトークンを渡し、道具は絶対パスで呼ぶ。`abema`: issue への書き込みを依存を入れない別の job に移し、結果は job の出力で渡す）
- マージは条件付きで承認する。次をすべて満たせば Code がそのまま cloudflare へマージする
  1. テスト（CLAUDE.md の Python・Node すべて）が全部通る（例外なし）
  2. `commit-push` を使う全部のワークフロー（`git grep` で洗い出す）と `regenerate-saikyo.yml` で、作業ブランチを ref にした手動実行（書き込まない形）が success
  3. `commit-push` の push の段と、`abema` で分けた job が通ることを、bare リポジトリの4通り（変更あり・変更なし・リモートが先行・横取り）で確かめる。job の出力の受け渡しを含む
  4. zizmor（`security-check.yml`）の指摘の件数が origin/cloudflare より増えない
  5. 差分が、`commit-push`・それを使うワークフロー・`regenerate-saikyo.yml`・テスト・説明の docs（`docs/notes/github-actions.md`・`docs/decisions/security.md`・このログ）だけ
  6. 走査のテストの例外から3つ（`fetch-redirect-counts.yml:fetch`・`fetch-youtube.yml:fetch`・`regenerate-saikyo.yml:abema`）が消え、例外が0になる。直す前のコード（origin/cloudflare）では、この3つで落ちる
  7. 呼ばれ方ごとの振る舞い（コミットするか、書く先、`retry: rebase` などの入力の意味、issue に書く条件と文面）が変わらない
  8. サブエージェントのレビューの指摘が残っていない

### 前提（チャット側。平野さんの決定ではない）
- 手本は今の origin/cloudflare の `fetch-gsc.yml`・`update-live-channel.yml`・`regenerate-page.yml` と、走査のテスト（PCR-05 のログ）。規則は `docs/notes/github-actions.md`「権限と Secret の渡し方」の `actions/checkout` の行と、`commit-push` の節（入力・出力）
- `commit-push` は部品なので checkout の入力を持たない（要確認）。checkout は呼ぶ側の段にあるので、`persist-credentials: false` は使う側のワークフローに足し、push の段のトークンは部品の入力で受ける形などになる見込み。部品の入力の意味（`paths`・`message`・`retry` など）と出力（`committed`・`sha`）は変えない
- `commit-push` を使うワークフローには、依存を入れない本（例: `cleanup-logs.yml`）もある見込み。走査のテストの対象外でも、部品の形が変わるので同じ形にそろえる（手動実行で確かめる）。書き込まない形の手動実行ができない本は、bare の確かめで代え、その旨をログに書く
- 呼ぶ側（`run-daily.yml`・`run-weekly.yml`・`run-monthly.yml`）の job の権限が、分けた job の権限を含むか確かめる（足りなければ呼ぶ側も直してよく、差分の範囲に含める）
- `commit-push` を使う週次・月次の job が本番で初めて動くのは、次の月曜 03:00 の run-weekly と 2027-01-01 02:00 の run-monthly。`abema` は翌朝 04:00 の run-daily。チャット側が確かめる

## 手順
1. 確かめ: `commit-push` を使うワークフロー・job と、その checkout・依存のインストール・push の段を表にする。`regenerate-saikyo.yml:abema` のトークンの渡り方も書く。走査のテストを origin/cloudflare で回し、例外の3つの形が PCR-05 のログのとおりかを確かめる（食い違えば止まる）
2. 直す: 決定の形で直す。走査のテストの例外を消す。`docs/notes/github-actions.md`（`commit-push` の節・`actions/checkout` の行・「今の渡し方」の表など、実物に合わせて）と `docs/decisions/security.md` に、2026-12-05 の決定を足し、PCR-07 に回したものを一覧で書く
3. 確かめてマージ: テスト、手動実行、bare の4通り、zizmor の比べ、サブエージェントのレビューを行い、マージの条件をすべて満たせばマージする。#668 に、直したもの・PCR-07 に回したもの・マージの SHA をコメントする（本文・状態・ラベルは変えない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 手順1の前提が実物と食い違う
- 未マージの work/ ブランチが、変えるファイルの同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
- 決定の形にすると、呼ばれ方ごとの振る舞いが変わる（変わる点を書いて止まる）
- 走査のテストを当てると、新しい job・段が当たる（名前を書いて止まる）
- 手動実行の失敗: 今回の変更による失敗は止まる。外のサイト・API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。今回の変更と無関係な失敗は、原因をログに書いたうえで、マージの条件2は満たさないものとして判断待ちで止まる
- 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手動実行の run の URL、bare の4通りの結果（`commit-push` と分けた job ごと）、zizmor の件数（両方）、走査のテストの結果（origin/cloudflare で落ちたもの・作業ブランチの例外の一覧）、マージの条件1〜8の成否を表で書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PCR-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5a71b1e0）: https://github.com/retroeater/mj-logs/tree/main/guide/5a71b1e0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a71b1e0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a71b1e0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a71b1e0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a71b1e0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a71b1e0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a71b1e0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6c393be0.md

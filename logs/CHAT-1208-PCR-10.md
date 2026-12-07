# CHAT-1208-PCR-10

- 着手日時: 2026-12-08
- 対象issue: #619, #668
- ブランチ: work/1208-pcr
- 着手時HEAD: 7ee18d9796

## 指示

【Claude作成】Claude Code 向け指示：#619 の1（CI の Python の依存をハッシュ付きの requirements にし、Dependabot の対象に pip を足す）を直し、#619・#668 を閉じる
Chat-Ref: CHAT-1208-PCR-10
マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる
貼る時機: いつでも（CHAT-1207-PCR-09 は cloudflare にマージ済み〈66816859c〉。12-08 の run-daily で分けた job の本番の動きを確かめ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-pcr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1208-pcr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#619 の1（CI の Python の依存を版の指定なしで入れている）を直す。setup-python の後の `pip install` をすべてハッシュ付きの requirements から `--require-hashes` で入れる形にし、版上げは Dependabot の pip の PR で回す。これで #619 の1・2が済むので、#619 と #668 を閉じる。

### 決定（2026-12-06・12-08、平野さん）
- 2026-12-06: #619 は2を先に（PCR-07・08 で済み）、1は PCR の `upsert-issue`・知らせの段の指示（PCR-09）のマージの後に直す
- 2026-12-08: 版上げは `.github/dependabot.yml` に pip を足して回す（案A）。action と同じく月1回・マイナー版とパッチ版だけ・`cooldown` 7日。2026-11-04 の「`.github/dependabot.yml` に pip を足すことはこの指示ではしない」（Pillow の指示）はこれで置き換える
- 2026-12-08: requirements のファイルの分け方（目的ごとか、まとめるか）・作り方（`pip-compile --generate-hashes` など）・部品 `.github/actions/setup-python` の入力の形は、Code が案を出してそのまま進める。既存の `scripts/requirements-ogp.txt` の形（Pillow、`--require-hashes`）にそろえる
- 2026-12-08: #619 の3（`assets/houou_ask.js` の `image.src = thumb`、参考）は直さずに閉じる。#668 は PCR-01〜09 で直し終わったので閉じる（2027-01-01 の run-monthly の確かめ〈fetch-gsc・fetch-redirect-counts〉はチャット側が予約とカレンダーで追う。PCR-09 で見送ったレビューの提案4件は #668 のコメントに残っている）
- マージは条件付きで承認する。次をすべて満たせば Code がそのまま cloudflare へマージする
  1. テスト（CLAUDE.md の Python・Node すべて）が全部通る（例外なし）
  2. setup-python の後の `pip install`（部品と全ワークフロー）が、すべてハッシュ付きの requirements から `--require-hashes` で入れる形になる。部品と全ワークフローを走査するテストで確かめ、直す前のコード（origin/cloudflare）では落ちる
  3. 変えたワークフローすべてで、作業ブランチを ref にした手動実行（書き込まない形）が success
  4. 入る版が今（直す前の実行で入っている版）と同じかそれ以上で、pip-audit（`security-check.yml`）の指摘が0件
  5. zizmor（`security-check.yml`）の指摘の件数（抑止を除く）が origin/cloudflare より増えない
  6. 差分が、requirements のファイル・`.github/dependabot.yml`・部品 `.github/actions/setup-python`・それを使うワークフローと直に `pip install` するワークフロー・テスト・説明の docs（`docs/notes/github-actions.md`・`docs/decisions/security.md`・このログ）だけ
  7. サブエージェントのレビューの指摘が残っていない

### 前提（チャット側。平野さんの決定ではない）
- `pip install` する所は、#619 の 2026-12-06 のコメント（CHAT-1206-MCE-01）によると、部品 `.github/actions/setup-python/action.yml` と、直に使う8本（update-sns-book・sync-yotei・regenerate-saikyo・regenerate-page・sync-dojo-calendar・update-live-channel・fetch-gsc・security-check）と check-assets。その後の PCR-01〜09 で行の位置が変わっている（要確認。`git grep` で洗い出し、表にしてから直す）
- `security-check.yml` が入れる道具（zizmor・pip-audit など）もハッシュ付きにする。道具の版上げも Dependabot の pip の対象に入る
- Python の版は setup-python v7.1.0 で入る 3.14 系（#619 のコメント）。ハッシュはその版と ubuntu の runner で入る wheel に合わせる（手元と CI で入る wheel が違うと `--require-hashes` で落ちるので、作るときに気を付ける）
- `.github/dependabot.yml` の今の形（`directories: ["/", "/.github/actions/*"]`、`cooldown: default-days: 7`、メジャー版を対象外）は `docs/decisions/security.md` の SEC-04 の行と `docs/notes/github-actions.md`「Dependabot」。pip の requirements のある場所を `directories` に入れる
- `regenerate-page.yml` は PRP の系列も触る。チャット側から PRP のチャットへ、この指示を出すことを伝えてある。未マージの PRP の作業ブランチとの重なりを特に確かめる
- `update-live-channel.yml` の手動実行は `apply`・`yotei_apply`・`calendar_apply` をすべて外す（docs/notes/live-channel-write.md「チャット側の指示」）。ほかの本も書かない入力で動かす
- 変えたワークフローが本番で初めて動くのは、翌朝 04:00 の run-daily、次の月曜 03:00 の run-weekly、2027-01-01 の run-monthly。チャット側が確かめる

## 手順
1. 確かめ: setup-python の後の `pip install` の所と、今入っている版（直す前の実行のログから）を表にする。未マージの work/ ブランチとの重なりを確かめる
2. 直す: requirements（ハッシュ付き）を作り、部品とワークフローを直し、`.github/dependabot.yml` に pip を足す。走査のテストを足す。`docs/notes/github-actions.md`（「Dependabot」の節の pip の行・部品の入力など、実物に合わせて）と `docs/decisions/security.md` に 2026-12-06・12-08 の決定を足す
3. 確かめてマージ: テスト、手動実行、pip-audit と zizmor の比べ、サブエージェントのレビューを行い、マージの条件をすべて満たせばマージする
4. 閉じる: マージの後、#619 に直したこと・マージの SHA・3を直さずに閉じる旨をコメントして閉じる。#668 に、PCR-01〜09 で直し終わったこと・2027-01-01 の run-monthly の確かめはチャット側が追うことをコメントして閉じる（どちらも本文・ラベルは変えない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 手順1の前提が実物と大きく食い違う（所が増える・減るのは表に書いて進めてよい）
- 他のセッションの着手中コメントが #619・#668 にある
- 未マージの work/ ブランチが、変えるファイルの同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く。外したものは走査のテストの例外として名前を挙げ、条件2は「例外は外したものだけ」と読む。このときは #619 を閉じない〉、全部が重なるときだけ止まる）
- ハッシュ付きにすると入る版が今より下がる、または入らない依存がある（名前と理由を書いて止まる）
- 手動実行の失敗: 今回の変更による失敗は止まる。外のサイト・API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。今回の変更と無関係な失敗は、原因をログに書いたうえで、マージの条件3は満たさないものとして判断待ちで止まる
- 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手順1の表、作った requirements の一覧と版、手動実行の run の URL、pip-audit と zizmor の件数（両方）、走査のテストの結果、マージの条件1〜7の成否、#619・#668 を閉じたかを書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-PCR-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1208-pcr
- ログ: https://github.com/retroeater/mj/blob/work/1208-pcr/docs/logs/CHAT-1208-PCR-10.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-pcr
- 確認用URL: なし
- マージ: 未
- issue: #619, #668
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7ee18d97）: https://github.com/retroeater/mj-logs/tree/main/guide/7ee18d97

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ee18d97.md

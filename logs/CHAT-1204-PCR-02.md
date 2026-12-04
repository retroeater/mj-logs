# CHAT-1204-PCR-02

- 着手日時: 2026-12-04
- 対象issue: #668
- ブランチ: work/1204-pcr
- 着手時HEAD: c40fb5b0e

## 指示

【Claude作成】Claude Code 向け指示：PCR-01 の続き（トークンを使う段を依存を入れない job へ移す・week3 のテストを直す・全ワークフローを走査するテストを足す）してマージする Chat-Ref: CHAT-1204-PCR-02 マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる 貼る時機: いつでも（CHAT-1204-PCR-01 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1204-pcr を続けて使う（PCR-01 の変更の上に積むため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1204-PCR-01 の「判断が必要なこと」への平野さんの回答を入れ、`fetch-gsc.yml`・`update-live-channel.yml` で、入れた依存に書き込みのトークンが渡る経路を残りなく外してマージする。
決定（2026-12-04、平野さん）

* PCR-01 の判断待ちへの回答:
   1. `workers/ask/test/week3.test.mjs:111` の失敗は例外にせず、この指示でテストを直す（案B）
   2. push の段の外で同じ job の書き込みのトークンを渡している段（`fetch-gsc.yml`「robots.txtの差分を知らせる」、`update-live-channel.yml`「層2 使われていない登録を調べる」）も今回直す。トークンを使う段を、依存を入れない別の job に移し、権限は最小にし、結果は job の出力で渡す（`check-image-links.yml` の `gone_list` の形）（案A）
   3. 同じ形の残り2本（`fetch-redirect-counts.yml`・`fetch-youtube.yml`、共通の部品 `setup-python` の `packages:` と `commit-push` を通る）は、この指示では直さず、PCR-02 のマージの後に別の指示（PCR-03）で直す（案B）
   4. テストは全部のワークフローを走査する形にする。依存を入れる job について「checkout に資格情報を残さない」「`github.token`〈`GITHUB_TOKEN`・`GH_TOKEN` を含む〉を持つ段は push・pull の段だけ」を確かめる。PCR-03 で直す2本（`fetch-redirect-counts.yml`・`fetch-youtube.yml`）だけを名前を挙げた例外にする（PCR-03 で外す）（案A）
* マージは条件付きで承認する。次をすべて満たせば Code がそのまま cloudflare へマージする
   1. テスト（CLAUDE.md の Python・Node すべて）が全部通る（例外なし）
   2. 2本とも、作業ブランチを ref にした手動実行（書き込まない形。入力は PCR-01 の「前提」のとおり）が success
   3. push の段と、新しく分けたトークンを使う job が通ることを、bare リポジトリの4通り（変更あり・変更なし・リモートが先行・横取り）で確かめる。job の出力の受け渡しを含む
   4. zizmor（`security-check.yml`）の指摘の件数が origin/cloudflare より増えない
   5. 差分が、2本のワークフロー・`workers/ask/test/week3.test.mjs`・テスト・説明の docs（`docs/notes/github-actions.md`・`docs/decisions/security.md`・このログ・PCR-01 のログ）だけ
   6. 新しい走査のテストが、直す前のコード（origin/cloudflare）では落ち、作業ブランチでは通る。例外は上の2本だけ
   7. サブエージェントのレビューの指摘が残っていない

前提（チャット側。平野さんの決定ではない）

* PCR-01 の作業と確かめの結果は、PCR-01 のログ（`## 経過`・`## 報告`）のとおり。bare の確かめの道具（scratchpad の `pushtest/harness.py`）は残っていなければ作り直してよい
* week3 のテストの失敗の原因は、2026-12-03 の再生成（e7410ae9d）で WRC-R の第8期がデータに入り、期待値 7 が古くなったこと（PCR-01 のログ）。直し方はチャット側の案として、期待値を書き換えるより、データから最新の期を読む形にして、次の期が入っても落ちないようにするほうがよい（テストが確かめたいことを保てるなら。保てなければ期待値を直す。選んだ形と理由をログに書く）。`workers/ask` は AIC の系列の持ち物なので、テストの意図を変えない
* 分けた job が本番で初めて動くのは、`update-live-channel` は翌朝の run-daily、`fetch-gsc` は 1/1 の run-monthly。呼ぶ側（`run-daily.yml` の `live`、`run-monthly.yml` の `gsc`・`inspect`）の job の権限が、分けた job の権限を含むか確かめる（`docs/notes/github-actions.md`「権限と Secret の渡し方」の入れ子の規則。足りなければ呼ぶ側も直してよく、差分の範囲に含める）
* 呼ばれ方ごとの振る舞い（コミットするかしないか、書く先、issue に書く条件、入力の意味）は変えない

手順

1. 用意: 作業ブランチを用意し、PCR-01 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1204-PCR-02` を足す。未マージの work/ ブランチと、`week3.test.mjs`・2本のワークフロー・`run-daily.yml`・`run-monthly.yml` の重なりを確かめる
2. 直す: 決定の 1・2・4 を入れる。`docs/notes/github-actions.md`（`actions/checkout` の行・「今の渡し方」の表など、実物に合わせて）と `docs/decisions/security.md` に、2026-12-04 の決定（上の「決定」）を足す。PCR-01 で入れたコメント（「トークンはこの段だけに渡す」など）とテスト名を実物に合わせる
3. 確かめてマージ: テスト、2本の手動実行、bare の4通り、zizmor の比べ、サブエージェントのレビューを行い、「決定」のマージの条件をすべて満たせばマージする。#668 に、直した2本・PCR-03 に回した2本・マージの SHA をコメントする（本文・状態・ラベルは変えない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* 未マージの work/ ブランチが `week3.test.mjs`・2本のワークフロー・`run-daily.yml`・`run-monthly.yml` の同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
* 分けた job の形にすると、呼ばれ方ごとの振る舞いが変わる（変わる点を書いて止まる）
* 手動実行の失敗: 今回の変更による失敗は止まる。外のサイト・API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手動実行の run の URL、bare の4通りの結果（push の段と分けた job ごと）、zizmor の件数（両方）、走査のテストの結果（origin/cloudflare で落ちたワークフローと job の一覧・作業ブランチ）、マージの条件1〜7の成否を表で書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PCR-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 844ef82f）: https://github.com/retroeater/mj-logs/tree/main/guide/844ef82f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/26f41230.md

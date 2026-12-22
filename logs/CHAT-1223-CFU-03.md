# CHAT-1223-CFU-03

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-cfu-watch
- 着手時HEAD: 37307df2c10f26f33cea88c0b3aab4f95da0fae4

## 指示

【Claude作成】Claude Code 向け指示：mj-scheduler に本番ページの停止の見張りを足し、止まったら GitHub の失敗通知メールで知らせる

Chat-Ref: CHAT-1223-CFU-03

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-cfu-watch を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-cfu-watch の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-cfu-watch を使う（CHAT-1223-CFU-02 の work/1223-cfu-redir とは分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
本番のページが開けなくなったことに、平野さんが数分〜十数分で気づけるようにする。今は本番ビルドの失敗は知らされるが、ページが開けないこと自体を知らせる仕組みは見当たらない。

### 決定（2026-12-23、平野さん）
- `mj-scheduler` が主要ページを定期的に確かめ、止まっていたら知らせる
- 知らせ方は GitHub の失敗通知メール。止まったときだけ、わざと失敗するワークフローを Worker から起動する。このためのワークフローを1つ足す。issue #506 に書いて朝の報告に出す案は採らない
- Cloudflare 全体の障害では見張り自体が止まり、知らせが届かないことは承知のうえ

### 前提（チャット側。平野さんの決定ではない）
- 形の案（実物に合わなければ、目的が同じ別の形を選んでよい）:
  - 対象は `/`・`/pro/`・`/live/`・`/title/` の4ページ。5分おき。UA に `mj-internal` を含める。転送は追わない
  - 200 で、本文が最後（`</html>`）まであれば正常。外れたら同じ回の中で間を置いて2回確かめ直し、3回とも外れたページがあれば停止とみなす
  - 状態は持たない。知らせる前にそのワークフローの直近60分の実行を GitHub の API で引き、知らせた実行があれば起動しない（止まっている間のメールを1時間に1通までにする）。引けないときは知らせる側に倒す
  - ワークフローは、停止したページと状態コードを入力で受けて表示し、`dry_run` でなければ失敗する。入力は文字列としてだけ扱い、シェルに直接展開しない。権限は `permissions: {}`、`timeout-minutes` を付ける
  - 見張りの失敗で、予約の起動・埋め合わせ・朝の確かめ・mj-logs の同期を止めない・遅らせない（それらの後に動かし、例外を受け止める）
- 使うもの: Secret `GITHUB_TOKEN` は今のまま（mj の Actions: Read and write があり、起動と実行の一覧に足りる。docs/notes/scheduler-worker.md「トークン」）。新しい Secret・権限・npm の依存は足さない
- 同じゾーンの Worker への `fetch`（2026-12-23 にチャット側が公式の検索結果で読んだ。https://developers.cloudflare.com/workers/configuration/routing/custom-domains/ ・ https://developers.cloudflare.com/workers/observability/errors/ ）: Custom Domain の Worker には同じゾーンから `fetch` でき、Route の Worker（`/api/*` の mj-ask、`/hit` の mj-hit など）には既定ではできない（error 1042）。そのため `/api/ask/status` などは対象に入れない。サイトの Worker `mj` が `ryoei.pro` に Custom Domain で付いているかは（要確認。セッションからは見えないので、試しの段の結果で判断する）
- Rate limiting のルール（docs/notes/cloudflare.md「Rate limiting rules」、`/` で終わるパスに IP ごと1分30回）には、4ページ・確かめ直しを入れても届かない見込み
- 新しいワークフローは既定ブランチに入るまで手動実行できない（`.claude/rules/workflows.md`）。そのため2段でマージする
  - 1段目（試し）: Worker は確かめの結果を毎回 `dry_run` で起動して送る。セッションから Workers Logs は見えないので、実行のログで状態コードを確かめるため。知らせのメールは出ない
  - 2段目（本番）: 停止のときだけ `dry_run` なしで起動する。試しの起動は消す

## 手順
1. 見張りの判定・確かめ直し・知らせの間引きを `workers/scheduler/src/` に、受けるワークフローを `.github/workflows/` に作る。テストを `workers/scheduler/test/` に足す（正常・一時的な失敗・3回とも失敗・本文が途中・直近に知らせた・一覧を引けない・見張りの例外で起動の処理が影響を受けない）。1段目の形でマージする
2. `mj-scheduler` のビルドの後、試しの実行のログで4ページの状態コードが 200 で「正常」と判定されていることを2回分確かめる。確かめたら2段目の形に替えてマージし、その後に試しの実行が増えていないことを確かめる
   - ワークフローを `dry_run` ありで手動実行し、成功で終わり、表示が正しいことも確かめる。`dry_run` なしの手動実行は、Code は行わない（平野さんが行う。下の完了条件）
3. docs/notes/scheduler-worker.md・docs/notes/github-actions.md「ワークフローの一覧」・docs/notes/recovery.md（知らせのメールが届いたら最初に見る所）を今に合わせる

## 止まる条件
- 試しの結果が 200 にならない（error 1042・522 など）、または15分待っても試しの実行が現れない。1段目を取り消すマージをしてから、理由と代わりの案を報告する
- 新しい Secret・権限・依存・サイトの側の設定の変更が要ると分かった
- 同じ目的の open issue か未マージの work/ ブランチがある
- 未マージの work/ ブランチが `workers/scheduler/src/` の同じ関数か、docs/notes/github-actions.md「ワークフローの一覧」の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分が、`workers/scheduler/`・足すワークフロー1つ・手順3の文書・`docs/handover.md`（要るときだけ）・docs/decisions・docs/logs・ワークフローの一覧を持つ既存のテストや表の外に出る
- 既存の `mj-scheduler` のテストの期待を変えないと通らない
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- 決定を docs/decisions/cloudflare.md に足す
- 「## 報告」の「未確認の項目」に、平野さんが行うメールの確かめを書く: 足したワークフローの画面への直接リンク、入れる入力、正しいときに見える形（実行が失敗で終わり、GitHub から失敗のメールが届く）
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（2段とも）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-CFU-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は一致。同じ Chat-Ref のコミット・リモートの `work/1223-cfu-watch` は無し。雛形の行の欠けは無し。同じ目的の open issue は無し（見張り・死活・停止・通知で検索）。未マージの work/ で `workers/scheduler/` を変えるものは無し。work/1103-ryo5 が `docs/notes/github-actions.md`「ワークフローの一覧」の `fetch-x-posts.yml` の行を変えているが、こちらは別の行を足すだけ
- 作ったもの: `workers/scheduler/src/watch.mjs`（見張り）・`check-site-down.yml`（受けるワークフロー）。入口は起動 → 同期 → 朝の確かめの後に見張りを動かす。間引きは既存の `startedSince()`（題が `[scheduled]` の実行を引く）を使う。確かめ直しは 30秒おき（Rate limiting の期間が1分なので、2回で1分またぐ）。知らせの起動に失敗しても、前提の案のとおり #506 には書かない
- テスト: Python 4022件 OK（最初は `| tee` の前の `set -o pipefail` の決まりで1件失敗し、ワークフローを直した）、`workers/scheduler` 57件 pass（既存の期待は変えていない）。ワークフローのシェルを手元で動かし、入力の `$(id)`・改行と `::error::` が展開・解釈されず、dry_run で 0・なしで 1 で終わるのを見た
- 自己レビュー（新しい文脈のサブエージェント）: 要修正 0 件

| 提案 | 扱い |
|---|---|
| 知らせの `dry_run` が 'false' であること・正常時に起動しないことをテストする | 2段目で直す |
| 起動の処理が例外を投げても見張りが動くテスト | 2段目で足す |
| 間引きは全ページ共通であること、外の経路だけの障害は見つけられない可能性を文書に書く | 2段目で書く |
| recovery.md の「実行サマリ」の文言が実物と違う | 2段目で直す |
| 「Custom Domain なので読める」は試しの結果の後に確定の書き方にする | 2段目で直す |

- check-assets: success（実行 51196790120、Worker のテストを含む）
- 1段目のマージ: 99bb77511f。`Workers Builds: mj-scheduler` success。`check-site-down.yml` を cloudflare で `dry_run` ありで手動実行 → success、表示は「dry_run: true」「ページ: /pro/ HTTP 500（手動の確かめ）」（実行 51197428574）
- 試しの実行（Worker から、dry_run）: 08:30 JST（51198198914）・08:35 JST（51199125491）とも success、「正常 4/4: / HTTP 200、/pro/ HTTP 200、/live/ HTTP 200、/title/ HTTP 200」。error 1042・522 は出ず、サイトの `mj` は同じゾーンの Worker から読める
- 2段目: 試しの起動（`TRIAL`）を消し、停止のときだけ `dry_run: 'false'`・`scheduled: 'true'` で起動する。1回目のレビューの提案5件を反映した。cloudflare を取り込んだ後のテストは Python 4054件 OK・`workers/scheduler` 57件 pass。自己レビュー2回目（2段目の差分だけ）は要修正・提案とも 0 件。check-assets success（実行 51199240757）
- 2段目のマージ: 7a5f74f20d（1回目の push は、先に入った別の指示のマージで祖先の確かめが偽になり、行われなかった。取り込んで push した。衝突は無し）
- 2段目の後: `Workers Builds: mj-scheduler` success（08:38:59 JST）。その後の見張りの回（08:40・08:45 JST）を過ぎた 08:48 JST の時点で、`check-site-down.yml` の実行は 08:35 の試しから増えていない

## 報告

- 状態: 完了
- ブランチ: work/1223-cfu-watch
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-CFU-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-cfu-watch
- 確認用URL: なし
- マージ: 済（1段目 99bb77511f、2段目 7a5f74f20d）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目:
  - 失敗のメールが届くか（平野さんが1回行う。いつでもよい）
    1. https://github.com/retroeater/mj/actions/workflows/check-site-down.yml を開き、右の「Run workflow」を押す
    2. Use workflow from は `cloudflare` のまま、`pages` に `メールの確かめ` と入れ、`dry_run` のチェックを外す。`scheduled` は付けない（付けると、その後の1時間は本当の停止を知らせない）
    3. 緑の「Run workflow」を押す
    4. 正しければ、1分ほどで実行に赤い × が付き、開くと「本番のページが開けません: メールの確かめ」と出て、GitHub から失敗のメールが届く。この失敗への対応は要らない
    5. × が付いたのにメールが来なければ、https://github.com/settings/notifications の「Actions」で Email が選ばれているかを見る
  - 実際に止まったときの Worker からの知らせは、本番を止めて試していない（判定・確かめ直し・間引きはテスト、本番から読めることは試しの実行で確かめた）
  - 1ページの停止を知らせた後の1時間は、別のページが止まっても次のメールは届かない（1時間に1通までにするため。docs/notes/scheduler-worker.md「本番ページの見張り」）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

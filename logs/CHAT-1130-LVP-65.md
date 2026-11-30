# CHAT-1130-LVP-65

- 着手日時: 2026-11-30
- 対象issue: #362
- ブランチ: work/1129-lvp-promo
- 着手時HEAD: 840725828

## 指示

【Claude作成】Claude Code 向け指示：放送対局 live/ の告知の後片付け（告知動画の制作のスクリプトと記録を cloudflare へマージし、#362 を閉じる） Chat-Ref: CHAT-1130-LVP-65 マージ: 承認済み（チャットで） 貼る時機: 2026-11-30 18:00 の予約投稿が X に出たのを、平野さんが確かめてから 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1129-lvp-promo への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。CHAT-1130-LVP-64 の続きなので、リモートの work/1129-lvp-promo を使う（LVP-63・64 のログと `scripts/promo_video/live/` がある。マージ済みでないことを `git merge-base --is-ancestor origin/work/1129-lvp-promo origin/cloudflare` が偽であることで確かめる。真なら止まる）。origin/cloudflare を取り込んでから始める（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが告知動画の第2版（LVP-64）で確定し、2026-11-30 18:00 に X へ予約投稿した。docs/notes/page-announcement.md の進め方の 5.（確定したら制作のスクリプトと文書をマージする）を行い、投稿の実例を記録して、#362（/live の正式公開）を閉じる。投稿が出たので、告知の期間はこの指示の前に終わっている。
決定（2026-11-30、平野さん）

* 告知動画は第2版（LVP-64 の `live-promo-b.mp4`、32.5秒）で確定
* 制作のスクリプトと記録を cloudflare へマージし、#362 を閉じる
* 投稿は 2026-11-30 18:00 の予約投稿。入力した文は次のとおり（チャット側の案から平野さんが直した）:


```
「放送対局」をリニューアルしました。
https://ryoei.pro/live/

・連盟chの対局動画3600本以上を収録
・タイトル戦・選手・実況・解説で検索
・21のタイトル戦を期・ステージごとに
・最新のライブ・動画・決勝をひと目で

```

前提（チャット側。平野さんの決定ではない）

* 投稿の URL はチャット側は知らない。着手前に平野さんに投稿の URL を尋ねる（「不明な点」として）。答えが無ければ、URL の欄を「（未記入）」にして進め、報告の「判断が必要なこと」に挙げる
* 記録の場所は、page-announcement.md の「投稿文」の実例（入力したとおりの文・日時・URL・チャット側の案からの直し）と「## 実例」の表の行（長さ・流れ・版の数・投稿の日時・制作のスクリプトの場所）、ログ（log/）の告知の記録に倣う。/live のページの資料（docs/notes/live-page-design.md など）に「告知動画」の節があればそこにも足す
* #362 に残る作業（告知の後に回したもの）は、すでに別の issue にある（#690・#354・#693）。閉じるコメントにその3つを書く。それ以外に残る作業が見つかれば、閉じる前に起票する

手順

1. 平野さんから投稿の URL を受け取り（前提のとおり）、page-announcement.md の投稿文の実例と実例の表、/live の資料の告知の節、docs/decisions/live.md（告知動画の確定と投稿）を書く
2. テストと check-assets.yml を通し、制作のスクリプト（`scripts/promo_video/live/`）・README・記録を cloudflare へマージする（動画はリポジトリに入れない）
3. #362 に、公開から告知までの経過の要点（告知前の直し LVP-55〜62、告知動画 LVP-63〜65、投稿の URL）と、告知の後に回した issue（#690・#354・#693）を書いて閉じる

止まる条件

* 他セッションの着手中コメントが #362 にあり、まだ終わっていない
* 手順3の前に、#362 で決めたのにまだ入っていないこと（コード・規則の直しが要るもの）が見つかった。起票で済むものは起票して進める
* 未マージの work/ ブランチが page-announcement.md・docs/decisions/live.md の同じ節を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）
* テスト・check-assets.yml が落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-LVP-65.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj db1e9ab1）: https://github.com/retroeater/mj-logs/tree/main/guide/db1e9ab1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/db1e9ab1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/db1e9ab1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/db1e9ab1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/db1e9ab1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/db1e9ab1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/db1e9ab1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b7cae1a6.md

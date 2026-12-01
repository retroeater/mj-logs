# CHAT-1201-LVP-71

- 着手日時: 2026-12-01
- 対象issue: #400
- ブランチ: work/1130-lvp-27
- 着手時HEAD: 75bb20aaf

## 指示

【Claude作成】Claude Code 向け指示：LVP-69 の続き（【3】行3103 に4名が入った後に載せ、LVP-27 を完了にする） Chat-Ref: CHAT-1201-LVP-71 マージ: ドキュメントのみ（docs とログ）なので完了報告のうえ cloudflare へ入れてよい（LVP-69 のログも一緒に入れる） 貼る時機: 平野さんが【3】行3103 の P 列（対局者）に4名を入れてから 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-lvp-27 への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。CHAT-1130-LVP-69 の続きなので、リモートの work/1130-lvp-27 を使う（LVP-69 のログがある。マージ済みでないことを `git merge-base --is-ancestor origin/work/1130-lvp-27 origin/cloudflare` が偽であることで確かめる。真なら止まる）。origin/cloudflare を取り込んでから始める（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
LVP-69 の「判断が必要なこと」で平野さんが案A を選んだ。【3】行3103（`F4P_rk_yy2I`、第3回世界リーチ麻雀選手権 初日 Hanchan1）に4名が入った後、本番に載せ、CHAT-1116-LVP-27 の作業ログを完了にする。
決定（2026-12-01、平野さん）

* 行3103 は LVP-69 の案A: 平野さんが動画を見て、【3】の P 列（対局者）に4名を入れる。決まり（回戦は4名）は変えない
* 紅龍戦の「自動掲載」が Y だったので、LVP-27 の項目3は済んでいる（LVP-69 で確かめた）

前提（チャット側。平野さんの決定ではない）

* 4名が入れば、LVP-69 の見立てどおり live/wrc/3/q.html（予選）に回戦の動画として載る
* 今日（2026-12-01）の取り込みは、毎朝の運行が YouTube Data API の HTTP 500 で失敗したので、チャット側が 09:2x JST に手動で起動し済み（実行 46542468851、取り込み・再生成・予定表が成功、再生成 41618b6c9）。この指示の取り込みはその後の2回目になる
* シートを読む実行・取り込みは、ほかの読み書きの実行が無いことを見てから

手順

1. シートを読み、【3】行3103 の P 列が4名になっていること、掲載が Y であることを確かめてログに書く。4名でなければ止まる
2. 全ページの dry run で、行3103 が live/wrc/3/q.html に載り、ほかに変わるのがそのページとトップ・期のページ・検索の行・sitemap・pro/ の該当の選手だけであることを確かめる。説明できれば、取り込み（update-live-channel、apply=true）を起動し、本番の live/wrc/3/q.html に載ったことを確かめる（数ページまで、UA に `mj-internal`）
3. CHAT-1116-LVP-27 の作業ログを完了に直し（作業ログの規則に沿って）、#400 に行3103 を載せたことと LVP-27 を完了にしたことをコメントする。cloudflare へマージする

止まる条件

* 【3】行3103 の P 列が4名でない、または掲載が Y でない
* dry run で、上のほかに変わるページがあり、理由が説明できない（取り込みの前に止まる）
* ほかのシートの読み書き・取り込み・再生成の実行が動いていて、終わるのを待っても重なる
* 未マージの work/ ブランチが LVP-27 の作業ログの同じ行を変えていて、取り込みで衝突し、解き方に判断が要る
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-LVP-71.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 109cb79b）: https://github.com/retroeater/mj-logs/tree/main/guide/109cb79b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/109cb79b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/109cb79b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/109cb79b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/109cb79b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/109cb79b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/109cb79b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2902387f.md

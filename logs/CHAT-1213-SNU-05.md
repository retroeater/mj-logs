# CHAT-1213-SNU-05

- 着手日時: 2026-12-13
- 対象issue: なし
- ブランチ: work/1213-snu
- 着手時HEAD: 20e7812

## 指示

【Claude作成】Claude Code 向け指示：「最強戦」シートの更新（ファイナルトーナメント 1st Stage の結果・2nd Stage の卓組）を本番へ反映するため、regenerate-saikyo.yml を cloudflare で手動実行する
Chat-Ref: CHAT-1213-SNU-05
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが「最強戦」シートに、ファイナルトーナメント 1st Stage の結果と、次戦 2nd Stage の卓組を入れた。最強戦の再生成は予約の起動では月曜だけなので、手動実行で今日のうちに本番（saikyo/ と、それを読む pro/ の今後の予定・質問欄の予定のデータ）へ反映する。コード・文書は変えない（変わるのはワークフローがコミットする生成物と、このログだけ）。

決定（2026-12-13、平野さん）

* 最強戦「ファイナルトーナメント 1st Stage」の結果と、次戦「ファイナルトーナメント 2nd Stage」の卓組をシートに反映したので、再生成する

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 手順は docs/notes/github-actions.md の「`regenerate-saikyo.yml`: …「最強戦」シートを直した日は、依頼で cloudflare の ref・regenerate ありで手動実行する（abema は既定の update）」のとおり（2026-12-12 の決定、docs/decisions/automation.md「2026-12-12（CHAT-1212-WKP-63、#564）」）。入力の名前と既定値はワークフローの実物で確かめる
* 12月の Actions の使用量は 12/12 までで含まれる分の 178%（mj-logs の actions/morning.md）。手動実行は1回だけにする。作業ブランチでの試し・all の再生成はしない
* 平野さんがシートのどの行・どの列を直したかは聞いていない（要確認）。2nd Stage の行の「表示」の列の値も聞いていない。生成物に 2nd Stage の卓が出なければ、シートの読める値（「表示」など）から理由を確かめて報告に書く（シートは直さない）
* 2nd Stage の出場者に、「プロ」「連盟プロ以外」のシートから引けない名前・SNS ブックに写真の無い名前があるかは確かめていない（要確認）。あれば名前の一覧を報告に書くだけでよい（update-sns-book.yml・check-saikyo-unregistered.yml は動かさない）
* 今朝の毎日の更新（run-daily、04:00 JST 起動）は、平野さんの更新より前に終わっている見込み（要確認）

手順

1. `regenerate-saikyo.yml` を cloudflare の ref・再生成あり（abema は既定）で1回だけ手動実行する。run の ID・各ジョブの結論・コミット（無ければ「差分なし」）を書き、Workers Builds の成否を確かめる
2. 再生成のコミットで変わったファイルを全件、表に書く（ファイル・増減の行数・何が変わったか）。差分を種類に分け、1st Stage の結果（順位・通過／敗退など）と 2nd Stage の卓組・それに伴う個人成績・ランキング・対戦成績・pro/ の今後の予定・質問欄の予定のデータ・サイトマップで説明できない行は、全部書く
3. 本番（`?v=<未使用の値>` 付き）で、1st Stage の対局・卓のページに結果が出ていること、2nd Stage の卓組が出ていること、最強戦のトップ・2026年度の一覧に反映されていることを確かめ、確かめたページの URL と見た値（卓・対局者・順位・通過／敗退）を表に書く（平野さんが開いて見るページの URL を報告に並べる）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

止まる条件

* 手動実行のジョブが失敗した（失敗したジョブと理由を書く。saikyo/ だけコミットされて pro_pages・ask_data_schedule が失敗したときも、やり直さずに止まる）
* 再生成のコミットが無い（差分なし）: シートの変更が生成に届いていない見込みなので、シートの読める値で 1st Stage の結果・2nd Stage の行が入っているかを確かめ、分かったことを書いて止まる
* 手順2で、説明できない種類の行がある（想定外の行を全部書いて止まる。コミットは戻さない）
* Workers Builds が失敗した
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SNU-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ff1326a4）: https://github.com/retroeater/mj-logs/tree/main/guide/ff1326a4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff1326a4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff1326a4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff1326a4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff1326a4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff1326a4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff1326a4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

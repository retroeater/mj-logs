# CHAT-1213-SNU-08

- 着手日時: 2026-12-13
- 対象issue: なし
- ブランチ: work/1213-snu
- 着手時HEAD: f0f064ebb2

## 指示

【Claude作成】Claude Code 向け指示：最強戦ファイナルの日程の直し（1st Stage 12/12・2nd Stage 12/13）を本番へ反映するため、regenerate-saikyo.yml を cloudflare で手動実行して確かめる Chat-Ref: CHAT-1213-SNU-08 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1213-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-SNU-07 の一覧の順1〜4（平野さんの手作業）が済んだ。順5〜8（再生成で自動で直る所）を今日のうちに本番へ反映し、順10（本番の確かめ）を行う。コード・文書は変えない（変わるのはワークフローがコミットする生成物と、このログだけ）。消えるページの転送（順9）はこの指示に含めない（別の指示）。
決定（2026-12-13、平野さん）

* 「最強戦」シートの 1st Stage・2nd Stage の対局日（順1・2）、ABEMA ブック【3】（順3）、カレンダー「mj_竹書房」（順4）を修正済み
* 消えるページの転送は、1st Stage の C卓・D卓の2つだけ足す（案A）。大会終了後に転送を削除する（転送は別の指示で足す）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 2nd Stage は今日（12/13）なので、月曜 04:00 の予約の起動を待たず、今日のうちに手動実行する。手順は docs/notes/abema-book.md「「最強戦」シートの鍵の列を直すとき」と docs/notes/github-actions.md の regenerate-saikyo.yml の行のとおり（cloudflare の ref・abema: update・regenerate あり）
* 12月の Actions の使用量は含まれる分を超えている。手動実行は1回だけにする（abema: dry_run の試しはしない。【3】の鍵が合っているかは、実行の後にログと生成物で確かめる）
* 見込み（CHAT-1213-SNU-07 のログの手順3。コードを読んだ結果で、実行はしていない）:
   * できる: `saikyo/2026/20261212.html`・`20261212-s1-a`〜`-s1-d`（1st Stage）
   * 中身が入れ替わる: `saikyo/2026/20261213.html`・`20261213-s1-a`・`-s1-b`（1st Stage → 2nd Stage）
   * 消える: `saikyo/2026/20261213-s1-c`・`-s1-d`、`saikyo/2026/20261214.html`・`-s1-a`・`-s1-b`
   * あわせて変わる: 年度ページ・個人成績・ランキング・対戦成績・過去の卓のページの「他の対局」・sitemap-saikyo.xml、pro/ の今後の予定・plans.json・plans.ics・sitemap-pro.xml、workers/ask/data-schedule.json
* 平野さんが【3】で、2022年度のファイナル 1st Stage の4卓に付いていた 2026年度のライブ枠の URL（SNU-07 の「気づいたこと」）も直したかは聞いていない（要確認）。直っていれば `saikyo/2022/20221210-s1-a`〜`-s1-d` も変わる
* シートのほかの変更（「記事」シートなど）が同じ再生成で出ることがある（SNU-05 で pro/ の note の記事が出た）

手順

1. `regenerate-saikyo.yml` を cloudflare の ref・abema: update・regenerate ありで1回だけ手動実行する。run の ID・各ジョブの結論・コミット・Workers Builds の成否を書く。ジョブ abema・regenerate のログから、【2】の行数と「動画URLのある卓」の数・警告を、SNU-05 の run（49042978674）と並べて書く
2. 再生成のコミットで、できた・消えた・変わったファイルを全件、表に書き、上の見込みと比べる。見込みで説明できない行は全部書く（【3】の 2022年度の直しによる `saikyo/2022/20221210-s1-*` の変化と、「記事」シートなどほかのシートの表示の変化は、出どころを書けば進めてよい）
3. 本番（`?v=<未使用の値>` 付き）で次を確かめ、URL と見た値を表に書く
   * `20261212.html` と4卓: 200。対局日が 12月12日、対局者・順位・通過／敗退が SNU-06 のログの表と同じ
   * `20261213.html` と A卓・B卓: 200。対局日が 12月13日、2nd Stage の対局者
   * `20261213-s1-c`・`-d` と `20261214.html`・`-s1-a`・`-s1-b`: 404
   * ファイナルの6卓のページ: ABEMA のリンク（ライブ枠の URL）が出ている
   * 2026年度の一覧、2nd Stage の連盟の選手1人の pro/ のページ（今後の予定が 12月13日）
   * カレンダー「mj_竹書房」の公開の iCal: 1st Stage が 12/12、2nd Stage が 12/13（読むだけ）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* 手動実行のジョブが失敗した（やり直さずに、失敗したジョブと理由を書いて止まる）
* 再生成のコミットが無い、または `20261212*` ができていない・`20261214*` が残っている（シートの直しが届いていない見込み。生成物から読める今の対局日を書いて止まる）
* 1st Stage と 2nd Stage が1つの対局にまとまった（`20261213-s2-*` などができた。できたページを全部書いて止まる）
* ファイナルの6卓のどれかで ABEMA のリンクが消えた、または「動画URLのある卓」の数が SNU-05 の run より減った（【3】の鍵が合っていない見込み。消えた卓を書いて止まる。コミットは戻さない）
* 手順2で、見込みでも上の2つの出どころでも説明できない種類の行がある（全部書いて止まる。コミットは戻さない）
* Workers Builds が失敗した
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（平野さんが開いて見るページの URL を報告に並べる）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SNU-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a7bc10a1）: https://github.com/retroeater/mj-logs/tree/main/guide/a7bc10a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

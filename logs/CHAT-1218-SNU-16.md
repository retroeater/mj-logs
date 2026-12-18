# CHAT-1218-SNU-16

- 着手日時: 2026-12-18
- 対象issue: なし
- ブランチ: work/1218-snu
- 着手時HEAD: 19abde6d6c

## 指示

【Claude作成】Claude Code 向け指示：ABEMA ブックの更新（2026年度ファイナルの卓ごとの動画の公開）を本番へ反映するため、regenerate-saikyo.yml を cloudflare で手動実行して確かめる Chat-Ref: CHAT-1218-SNU-16 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1218-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが、ABEMA の動画の公開（2026年度の最強戦）をシートに反映した。次の予約の再生成（月曜 04:00 JST）を待たず、今日のうちに本番の最強戦のページへ出す。コード・文書は変えない（変わるのはワークフローがコミットする生成物と、このログだけ）。
決定（2026-12-18、平野さん）

* ABEMA の動画の公開を反映したので、再生成する。今年度（最強戦2026）はこれが最後

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 手順は docs/notes/github-actions.md「ワークフローを手動実行するとき」の regenerate-saikyo.yml の項のとおり（cloudflare の ref・abema は既定の update・regenerate あり）。手動実行は1回だけにする
* 平野さんがどのブックのどの行を直したかは聞いていない（要確認）。見込み: ABEMA ブックの【1】に新しい回（卓ごとの動画）を取り込み、【3】のライブ枠の行を消した（docs/notes/abema-book.md「新しい回の検知」の「取り込み（PC のスクリプトの CSV を【1】へ）と【3】のライブ枠の行を消すのは平野さん」）。「最強戦」シートの行（成績・対局名・対局日）を変えたかは聞いていない
* 再生成の前の本番（CHAT-1214-SNU-13 のログの手順3の表）: 2026年度のファイナルの7卓の ABEMA のリンクはライブ枠。1st Stage の4卓（`saikyo/2026/20261212-s1-a`〜`-s1-d`）は `slots/ARNd75STMgGpYP`、2nd Stage の2卓（`20261213-2-s1-a`・`-2-s1-b`）と決勝（`20261213-s1`）は `slots/ARNd8t5mACpDxs`
* 見込み（実行していない）: この7卓のうち動画が公開された卓のリンクが、ライブ枠から ABEMA の回（`https://abema.tv/video/episode/…`）へ替わる。あわせて、その卓のサムネイル・司会・実況・解説などの出演の表示、対局のページ・年度の一覧・個人成績などの動画の有無の表示、sitemap の lastmod が変わることがある。ページの名前（できる・消える）は変わらない見込み
* 7卓の全部に動画が出たか、一部だけかは聞いていない（要確認）。一部の卓がライブ枠のまま残っていても止まらず、どの卓が残ったかを報告に書く
* シートのほかの変更（「記事」「書籍」シートなど）が同じ再生成で出ることがある

手順

1. スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを、起動とは別のコマンドで先に確かめる。無いことを見てから、`regenerate-saikyo.yml` を cloudflare の ref・abema: update・regenerate ありで1回だけ手動実行する。run の ID・各ジョブの結論・コミット・Workers Builds の成否を書く。ジョブ abema のログの【1】【2】【3】の行数・「動画URLのある卓」「司会・実況・解説のある卓」の数・警告・新しい回の検知の1行を、前回の手動実行（run 49106576991、CHAT-1213-SNU-11）と並べて書く
2. 再生成のコミットで変わったファイルを全件、表に書く（できた・消えたファイルがあればそれも）。差分を種類に分け、ABEMA の回の取り込み（リンク・サムネイル・出演の表示・動画の有無の表示）とサイトマップで説明できない行は、全部書く（ほかのシートの表示の変化は、出どころを書けば進めてよい）
3. 本番（`?v=<未使用の値>` 付き）で、2026年度のファイナルの7卓のページを開き、卓ごとに ABEMA のリンク（回の URL か、ライブ枠のままか）・サムネイルの画像が HTTP 200 か・出演の表示を表に書く。`/saikyo/2026/` と、過去の年度の卓のページ1つ（2022年度の `20221210-s1-a`。CHAT-1214-SNU-13 で `…/episode/68-34_s1_p49` だった）が今までどおりであることも確かめる

止まる条件

* 手動実行のジョブが失敗した（やり直さずに、失敗したジョブと理由を書いて止まる）
* 再生成のコミットが無い（差分なし。ブックの変更が生成に届いていない見込み。ジョブ abema のログから分かることを書いて止まる）
* 2026年度のファイナルの7卓のどれかで、ABEMA のリンクが無くなった（回の URL でもライブ枠でもない。消えた卓を書いて止まる。コミットは戻さない）
* `saikyo/` のページの名前が変わった・増えた・消えた（できた・消えたページを全部書いて止まる。コミットは戻さない）
* 2026年度以外の年度の卓の ABEMA のリンクが変わった（変わった卓と前後の URL を全部書いて止まる。コミットは戻さない）
* 手順2で、説明できない種類の行がある（全部書いて止まる。コミットは戻さない）
* Workers Builds が失敗した
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（7卓のリンクの前後の表と、平野さんが開いて見るページの URL を報告に並べる。ライブ枠のまま残った卓・【3】に残った行があれば「判断が必要なこと」に書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-SNU-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 19abde6d）: https://github.com/retroeater/mj-logs/tree/main/guide/19abde6d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/19abde6d.md

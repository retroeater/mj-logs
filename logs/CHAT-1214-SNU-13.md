# CHAT-1214-SNU-13

- 着手日時: 2026-12-14
- 対象issue: #568
- ブランチ: work/1214-snu
- 着手時HEAD: b39c96c3a0

## 指示

【Claude作成】Claude Code 向け指示：最強戦 2026年度 1st Stage の C卓・D卓の期限つきの転送（20261213-s1-c・-d）を削除し、2022年度の ABEMA のリンクの直しが本番に出たかを確かめる Chat-Ref: CHAT-1214-SNU-13 マージ: 承認済み（チャットで） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-12-13 に足した期限つきの転送（CHAT-1213-SNU-09）を、大会（ファイナル）が終わったので削除する。あわせて、平野さんが 2026-12-13 の夜に直した ABEMA ブック【3】の 2022年度の行が、今朝の毎日の更新で本番に出たかを確かめる（確かめるだけ。再生成は動かさない）。
決定（2026-12-14、平野さん）

* この指示は、次の条件がすべて通ったら、プレビューで止めずに cloudflare へマージしてよい: 変わるのが `_redirects` の3行と、転送の一覧（docs/notes/redirects.md）の2行・決定の記録だけである／テストがすべて通る／マージの後、本番で古い2つの URL が 404 になり、1st Stage の C卓・D卓のページ（`20261212-s1-c`・`-d`）は今までどおり開ける

前提（チャット側。平野さんの決定ではない）

* 削除そのものの決定は 2026-12-13（docs/decisions/saikyo.md「2026-12-13（CHAT-1213-SNU-09）」: 1st Stage の C卓・D卓の転送は大会終了後に削除する）
* チャット側の判断: 大会は 2026-12-13 の決勝で終わったと見た（決勝の成績が入り、2026年度の最強位が本番に出ている。CHAT-1213-SNU-11 のログ）
* 消す行（CHAT-1213-SNU-09 のログの「手順2: 差分」のとおり。実物で確かめる）:
   * `_redirects`: コメント1行（「saikyo/ の 2026年度ファイナル 1st Stage の C卓・D卓の旧 URL…期限つき…（CHAT-1213-SNU-09）」）と、`/saikyo/2026/20261213-s1-c.html`・`-s1-d.html` の転送2行
   * docs/notes/redirects.md「棚卸しの対象」: 同じ転送元の2行
* 記録の案: docs/decisions/saikyo.md に「2026-12-14（CHAT-1214-SNU-13）」の節（削除したこと、古い URL は 404 になること）。「2026-12-13（CHAT-1213-SNU-12）」の節の「消えた名前と転送」の表の C卓・D卓の行（転送「あり」）は、過去の記録として直さず、新しい節で「2026-12-14 に削除」と書く案（README の置き換えの書き方に合わせる）
* 常設の issue #568（転送の棚卸し）に、着手と完了のコメントを残す（SNU-09 と同じ形）
* マージで動く自動の再生成の見込み: `_redirects` と docs だけの変更なので、再生成は動かない見込み（SNU-09 のマージのときは動かなかった）
* 2022年度の件: CHAT-1213-SNU-07・08 のログの「気づいたこと」のとおり、`saikyo/2022/20221210-s1-a`〜`-s1-d` の4卓に 2026年度のライブ枠（`slots/ARNd8t5mACpDxs`）が付いていた。平野さんは 2026-12-13 22:25 に【3】の該当の行を「修正しました」と知らせた（どう直したか〈行を消した・年度を直した〉は聞いていない。要確認）。2026-12-14 04:00 JST 起動の run-daily は success（mj-logs の actions/status.md、#83）。月曜なので最強戦の再生成がこの中で動いた見込み（要確認）
* 12月の Actions の使用量は含まれる分を超えている。この指示では regenerate-saikyo.yml・regenerate-page.yml を手動実行しない

手順

1. `_redirects` と docs/notes/redirects.md の上の行を実物で確かめ、食い違えば止まる。本番で、転送元の2つが 301、転送先の2つが 200 であることを確かめる。3行と2行を消し、docs/decisions/saikyo.md に決定の記録を足し、テストを全部流す（`test_redirects_inventory.py`・`test_saikyo_redirects.py` を含む）。差分のファイルと行をログに全部書く
2. 条件が通ればマージし、Workers Builds の成功の後、本番（`?v=<未使用の値>` 付き）で `/saikyo/2026/20261213-s1-c.html`・`-s1-d.html` が 404、`/saikyo/2026/20261212-s1-c.html`・`-s1-d.html`・`/saikyo/2026/20261213.html`・`20261213-s1.html`・`20261213-2.html`・`/saikyo/2026/` が 200 であることを確かめて表に書く
3. 2022年度の件を確かめる（読むだけ）: 2026-12-14 朝の run-daily で最強戦の再生成のジョブが動いたか・その結論・コミットを書く。本番の `saikyo/2022/20221210-s1-a`〜`-s1-d` から 2026年度のライブ枠（`slots/ARNd8t5mACpDxs`）が消えたか、今付いている ABEMA のリンクは何か、2026年度のファイナルの7卓（1st Stage の4卓・2nd Stage の2卓・決勝）にライブ枠のリンクが残っているかを表に書く。消えていなければ、理由（朝の再生成が動いていない・【2】の行に残っている、など）を分かる範囲で書く（直さない）

止まる条件

* 手順1の前提が食い違う（消す行が見当たらない・文面が違う・本番の今の状態が 301／200 でない）
* 他セッションの着手中コメントがある
* 変わるファイルが `_redirects`・docs/notes/redirects.md・docs/decisions・docs/logs のほかに出た（テストの直しが要るときを含む。直さずに、要る理由を書いて止まる）
* テストが1つでも通らない（マージせずに止まる）
* 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
* 未マージの work/ ブランチが `_redirects` の同じ行の近く、または docs/notes/redirects.md「棚卸しの対象」の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* マージの後、本番で古い2つの URL が 404 にならない、または今まで 200 だったページが 200 でない（分かったことを書いて止まる。取り消しは指示を待つ）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

手順3の結果（2022年度のリンクが消えていない・2026年度のリンクが欠けている）では止まらず、見えたことを「判断が必要なこと」に書いて完了にする。
完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SNU-13.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b39c96c3）: https://github.com/retroeater/mj-logs/tree/main/guide/b39c96c3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b39c96c3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b39c96c3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b39c96c3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b39c96c3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b39c96c3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b39c96c3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b39c96c3.md

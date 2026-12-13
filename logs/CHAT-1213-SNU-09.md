# CHAT-1213-SNU-09

- 着手日時: 2026-12-13
- 対象issue: #568
- ブランチ: work/1213-snu
- 着手時HEAD: 9628bde122

## 指示

【Claude作成】Claude Code 向け指示：最強戦 2026年度 1st Stage の C卓・D卓の古い URL（20261213-s1-c・-d）から新しい URL への転送を2つ足す（大会終了後に削除する期限つき）
Chat-Ref: CHAT-1213-SNU-09
マージ: 承認済み（チャットで）
貼る時機: CHAT-1213-SNU-08 の完了または判断待ちの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
最強戦ファイナルの日程の直し（CHAT-1213-SNU-08）で、1st Stage の C卓・D卓のページが `saikyo/2026/20261213-s1-c.html`・`-s1-d.html` から `20261212-s1-c.html`・`-s1-d.html` へ移り、古い URL が 404 になった。以前から公開していた URL なので、大会が終わるまで新しい URL へ転送する。

### 決定（2026-12-13、平野さん）
- 消えたページの転送は、1st Stage の C卓・D卓の2つだけ足す（案A。今朝できて消えた `20261214*` の3ページには足さない）
- 大会終了後に、この転送を削除する
- この指示は、次の条件がすべて通ったら、プレビューで止めずに cloudflare へマージしてよい: 変わるのが `_redirects` の2行と、転送の一覧（docs/notes/redirects.md）・決定の記録だけである／テストがすべて通る／マージの後、本番で古い2つの URL が `20261212-s1-c`・`-d` へ 301 で届く

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 「大会終了後」は、ファイナルの最終日（2026-12-13）が終わった後と読んだ。削除の確かめを 2026-12-14 06:00 JST に、カレンダー「ryoei.pro」と SNU のチャットへの予約に入れる（チャット側の作業。削除は別の指示）
- 足す行の案（実物の `_redirects` の書き方・並びに合わせる）:
  - `/saikyo/2026/20261213-s1-c.html` → `/saikyo/2026/20261212-s1-c.html`（301）
  - `/saikyo/2026/20261213-s1-d.html` → `/saikyo/2026/20261212-s1-d.html`（301）
- 一覧（docs/notes/redirects.md「棚卸しの対象」）の行の案: 仕組みは「`_redirects` 301。**期限つき: 大会終了後（2026-12-14 以降）に、この行と `_redirects` の行を一緒に消す**（2026-12-13 の決定、CHAT-1213-SNU-09）」、入れた日はマージの日、issue は #568。四半期の棚卸しを待たずに消す行なので、「最後の棚卸し」の欄はその旨が分かる書き方にする
- 一覧の形に合わせて 301 にした（すぐ消す転送だが、`scripts/tests/test_redirects_inventory.py` と一覧が 301 の行を前提にしているため。302 のほうがよい理由が実物にあれば、変えずに報告に書く）
- `/saikyo/2026/20261213.html`・`-s1-a`・`-s1-b` は、同じ URL のまま中身が 2nd Stage に替わったので転送しない。`:slug` などの書き換え（200）の行より上に置く必要があるかは実物で確かめる（要確認）
- マージで動く自動の再生成の見込み: `_redirects` と docs だけの変更なので、regenerate-page.yml の対象（`scripts/generate_*.py`・対応する `.js`・`scripts/lib/**`）には当たらず、再生成は動かない見込み（要確認）

## 手順
1. 本番で、転送先の2ページ（`/saikyo/2026/20261212-s1-c.html`・`-s1-d.html`）が 200、転送元の2つが 404 であることを確かめ、食い違えば止まる。転送の一覧と `_redirects` の今の内容を読む
2. `_redirects` に2行を足し、同じコミットで docs/notes/redirects.md「棚卸しの対象」に2行を足す。docs/decisions の分野のファイル（転送は cloudflare.md、最強戦は saikyo.md。README で確かめる）に今回の決定を足す。テストを全部流す（`test_redirects_inventory.py`・`test_saikyo_redirects.py` を含む）。差分のファイルと行をログに全部書く
3. 上の条件が通ればマージし、Workers Builds の成功の後、本番（`?v=<未使用の値>` 付き）で転送元の2つが 301 で、`Location` が新しい URL であること、転送先が 200 であること、`/saikyo/2026/20261213.html`・`-s1-a`・`-s1-b` と `/saikyo/2026/` が今までどおり 200 であることを確かめて表に書く

## 止まる条件
- 手順1の前提が食い違う（転送先が 200 でない・転送元が 404 でない）
- 同じ転送元の行が既にある、他セッションの着手中コメントがある
- 変わるファイルが `_redirects`・docs/notes/redirects.md・docs/decisions・docs/logs のほかに出た（テストの直しが要るときを含む。直さずに、要る理由を書いて止まる）
- テストが1つでも通らない（マージせずに止まる）
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- 未マージの work/ ブランチが `_redirects` の同じ行の近く、または docs/notes/redirects.md「棚卸しの対象」の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- マージの後、本番で転送元が 301 にならない・`Location` が違う・今まで 200 だったページが 200 でない（分かったことを書いて止まる。取り消しは指示を待つ）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SNU-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9628bde1）: https://github.com/retroeater/mj-logs/tree/main/guide/9628bde1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

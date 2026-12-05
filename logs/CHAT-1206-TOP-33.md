# CHAT-1206-TOP-33

- 着手日時: 2026-12-06
- 対象issue: #101
- ブランチ: work/1206-top
- 着手時HEAD: 7a59a9514

## 指示

【Claude作成】Claude Code 向け指示：ページの中の絞り込みのシートの幅も、≡ のメニューと同じ本文の列にそろえる（TOP-32 の続き、#101）
Chat-Ref: CHAT-1206-TOP-33
マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く）
貼る時機: CHAT-1206-TOP-32 の判断待ちの後（TOP-32 と同じセッションの続きで可）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-top への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1206-top を続けて使う（TOP-32 の ≡ のメニューの直しと一緒にマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページの衝突は取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。
   CHAT-1206-TOP-32 のログの `## 報告` の状態が「判断待ち」であることを確かめ（違えば何もせず止まる）、その状態の末尾に ` / 続き: CHAT-1206-TOP-33` を足す。

## 目的

TOP-32 で ≡ のメニューの幅を本文の列（`--mj-page-w`）にそろえたが、ページの中の絞り込みのシート（同じ `.mj-houou-sheet`）は最大 560px のままで、400px の列のページではメニューより広く開く。絞り込みのシートも同じ列にそろえ、TOP-32 と一緒にマージする。

### 決定（2026-12-06、平野さん。TOP 系列のチャットで）

- TOP-32 だけを先にマージせず、絞り込みのシートも本文の列にそろえてから、まとめてマージする
- 列を持たないページ（r/・番組の絵が画面いっぱいのページ）は今の 560px のまま（TOP-32 と同じ）

### 前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

- TOP-32 の報告で、400px の列のページで最大 560px の絞り込みのシート: 順位変動の回・最強戦の年度・live/ の番組・title/ の期・pro/ の絞り込み（`filter-*-1366-light.png`）。ほかにもあれば洗い出して表にする（ページ・シートの用途・今の幅・直した後の幅）
- 作り方の案: TOP-32 で ≡ のメニューにだけ当てた幅の決め方（`var(--mj-page-w, 560px)` の形）を、`.mj-houou-sheet` の共通の規則に移して、すべての用途に効かせる。値を2か所に書かない。列の幅が 560px より広いページ（960px など）では、シートの幅を広げずに 560px を上限のままにするか、列に合わせて広げるかは、見た目で選び、選んだ形と理由をログに書く（広がりすぎて読みにくくなるなら 560px を上限に残す）
- シートの幅を決めているのが共通の `style.css` ではなく、ほかの系列の担当のファイル（pro/ の `assets/pro.js`・`pro.css`、title/ の TTL 系列のファイル、r/ の `assets/ryoei/` 配下など）にあるときは、そのファイルは変えずに、表に「今のまま（担当の系列で直す）」と書いて進める。共通の `style.css` の規則を変えて、ほかの系列のページの見た目が変わるときは、そのページを表に挙げ、画面を撮る（変わることは平野さんの決定のとおりなので止まらない）
- 400px の列では、シートの中身（期・年度・番組の名前、絞り込みの選択肢）が収まる見込み。収まらないもの（折り返す・はみ出す）があれば、画面とともにログに書く（文言は変えない）
- 未マージの work/ ブランチ（work/1205-top〈新トップの公開〉・PRP 系列の work/1204-prp-nenpyo など・TTL・RYO 系列）が `.mj-houou-sheet` の同じ規則を変えているものを一覧にする

## 手順

1. 上の前提を実物で確かめ、表と未マージの work/ ブランチの一覧を `## 経過` に書く
2. 直し、検査（列を持つページですべての用途のシートが列の幅になる・持たないページは 560px のまま・広い列のページでの扱い）を足す。`docs/notes/design.md` と `docs/decisions/top.md`（上の決定）を直す
3. 自己レビュー（docs/notes/self-review.md）・`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝origin/cloudflare。差の出た生成物の一覧。楽天の書影の取り直しによる差は分けて書く）・画面の確かめ（表のシートと ≡ のメニューを 1366px と 1920px、明暗。360px と 430px では今と同じか TOP-32 と同じ）。ブランチ名の別名 URL でプレビューできる状態にし、TOP-32・33 を合わせた cloudflare との差分の一覧をログに書いて止まる

## 止まる条件

- TOP-32 が判断待ちでない、または work/1206-top がすでにマージ済み
- シートの作りが上の前提と違い、共通の規則で幅を変えられない（違いを書いて止まる）
- 未マージの work/ ブランチが `.mj-houou-sheet` の同じ規則を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 古い表のページ（黒地のナビ）の見た目が変わる
- #101 に他セッションの着手中コメントがある

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-TOP-33.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

（作業中）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 23db9b7e）: https://github.com/retroeater/mj-logs/tree/main/guide/23db9b7e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

# CHAT-1209-JBK-14

- 着手日時: 2026-12-09
- 対象issue: #576（公開）
- ブランチ: work/1209-jbk
- 着手時HEAD: b8a7d3d87

## 指示

【Claude作成】Claude Code 向け指示：女流勉強会 /study/ の公開（#576）の前の確かめと、公開の日の記録 Chat-Ref: CHAT-1209-JBK-14 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈決定の記録と確かめのログ〉 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-jbk の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-jbk を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。 このログと issue には、生徒の実名を1つも書かない（2026-10-16 の決定。件数だけ書く）。

目的
女流勉強会 /study/ の公開の日が 2026-12-23 に決まった。公開の指示（別の指示、12/23 に出す）の前に、生徒の名前が入っていない回の見え方・説明文・OGP と、公開の段で触るファイルの今の形を確かめ、公開の日を決定の記録に書く。この指示ではページ・ナビ・サイトマップ・`llms.txt` を変えない。
決定（平野さん）

* 2026-12-09（包括レビューのチャットで）: /study/（#576）の公開の日は 2026-12-23（水）。生徒の名前がそろうのを待たず、名前は入った回から順に出す（2026-10-16 の「生徒の名前がそろってから公開」を置き換える。記録は CHAT-1209-SRV-02、`docs/decisions/site-review.md`）
* 2026-10-16: メニュー「番組」での女流勉強会の位置は「Mつく」の下

前提（チャット側。平野さんの決定ではない）

* `/study/` は未公開（noindex、ナビ・サイトマップ・`llms.txt` に未掲載）で本番にある（包括レビューのチャットが cloudflare 9133c11 で確かめた。要確認）
* 2026-10 の作り（CHAT-1015-JBK-03・JBK-10）では、生徒の名前が無い回は「生徒」の節ごと出ない。その後に番組4つ共通の変更（日付の形 #592、VideoObject を外す #620・#629 など）が入っているので、今の形を確かめる（要確認）
* 説明文（meta description・og:description）は講師の名前で組んでいる（JBK-01 の仮置きのまま、要確認）。生徒の有無で文が崩れないかを確かめる
* ナビ（`navbar.js`・`assets/nav.js`、要確認）は新しいトップ（#101、TOP の系列）の受け持ち。#101 は 2026-12-09 に公開マージ済み（CHAT-1209-TOP-55）。公開の指示でナビに足すことは TOP に知らせる（チャット側で伝える）。この指示ではナビを変えない
* 生徒の名前の一覧が要るとき（写真入りの人が本人かの確かめ）は、別の指示で手元に出す（JBK-13 の決定）。この指示では件数だけを数える

手順

1. 同じ主題の issue（#576 のほか、クローズ済みも）と未マージの work/ ブランチを確かめる（`git branch -r --no-merged origin/cloudflare`。特に `navbar.js`・`assets/nav.js`・`sitemap.xml`・`llms.txt`・女流勉強会の生成を変えているもの）。#576 に着手中のコメントを書く（本文・状態は変えない）。 `docs/new-page-checklist.md`「段2」の着手前のとおり、`regenerate-page.yml` を cloudflare の ref・入力 `check`・`target_page` に女流勉強会のページ名で手動実行し、生成が止まらないことを確かめる（run の番号と結論をログに書く）
2. 本番（`?v=<未使用の値>` を付ける）と手元の生成で次を確かめ、ログの `## 経過` に表で書く:
   * タブで生徒の名前が入っている回の数と入っていない回の数（件数だけ。名前は書かない）
   * 名前の無い回の各話: 「生徒」の節が出ないか（見出しだけ残る・空の枠が出るなどがないか）、講師・MC の節と前後の回の見え方。一覧のカードの見え方（名前の無い回と入っている回で崩れないか）。375px と PC 幅で headless Chrome で見て所見を書く
   * 名前の無い回と入っている回の各話、一覧の、`<title>`・meta description・og:title・og:description・og:image・canonical の値（生徒の名前は伏せて書く）。文が欠けたり「生徒」「、」だけが残ったりしないか
   * 公開の段で触るものの今の形: noindex の付け方（定数名と、外すと変わるファイル）、ナビの「番組」の今の並びと女流勉強会を「Mつく」の下に足すときに変えるファイル・行、サイトマップ（専用の `sitemap-study.xml` の有無と `sitemap.xml` からの参照）、`llms.txt` の「番組」の節、`docs/notes/static-generation.md`「ページの一覧」・`docs/notes/video-study.md`・`docs/handover.md` の「未公開」の記述の場所 崩れ（空の節・欠けた文など）が見つかったら直さず、どこがどう崩れるかと直し方の案を「判断が必要なこと」に書く
3. `docs/decisions/study.md` に「2026-12-09（CHAT-1209-JBK-14）」の節を足し、上の決定（公開の日 2026-12-23、名前は入った回から順に出す〈SRV-02 を参照〉、メニューの位置は「Mつく」の下）を書く（今の内容を読み、同じ趣旨の記述があれば置き換え・拡張してよい。`docs/decisions/site-review.md` の SRV-02 と食い違えば止まる）。#576 に、公開の日と確かめの結果（件数と所見の要約）をコメントする

止まる条件

* `/study/` が本番に無い、または noindex が無い（もう公開されている）
* `regenerate-page.yml` の check が女流勉強会で失敗する（原因を書いて止まる。直さない）
* `docs/decisions/` に、公開の日・生徒の載せ方について、上の決定と食い違う記述がある
* 同じ主題の open issue（#576 以外）がある、または他のセッションの着手中のコメントがある
* 変更が `docs/decisions/study.md` と `docs/logs/` の外に及ぶ必要が出た（ページ・ナビ・サイトマップ・`llms.txt` は変えない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、名前の無い回の見え方・説明文・OGP で直す必要があるもの（あれば案と一緒に）と、公開の指示で変えるファイルの一覧（ナビは TOP の受け持ちのファイルであることを添えて）を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-JBK-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致することを確かめた。Chat-Ref の重複なし（`git fetch --unshallow` の後に `git log --all --grep`）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 作業ブランチ: work/1209-jbk はローカル・リモートとも無いので `git checkout -b work/1209-jbk origin/cloudflare` で作った

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b8a7d3d8）: https://github.com/retroeater/mj-logs/tree/main/guide/b8a7d3d8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ce6aa662.md

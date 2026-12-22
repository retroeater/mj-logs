# CHAT-1223-GDI-02

- 着手日時: 2026-12-23
- 対象issue: #565（#550 は読むだけ）
- ブランチ: work/1223-gdi-refs
- 着手時HEAD: 04cc1878

## 指示

【Claude作成】Claude Code 向け指示：文書の参照切れを検出するテストを足し、古い記述3か所を直す（ガイド文書の棚卸しの案3・案4、#565）

Chat-Ref: CHAT-1223-GDI-02

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi-refs を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi-refs の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-gdi-refs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

節の移動や改名で文書の参照が切れても、今は人が探すまで分からない。テストで見つかるようにし、棚卸しで見つけた古い記述を直す。

### 決定（2026-12-22・2026-12-23、平野さん）

（チャットで。docs/decisions には未記録なので、この指示で記録する）

- 2026-12-22: ガイド文書の棚卸しの改善案20件をすべて採用する。案3（参照切れのテスト）と案4（古い記述の直し）は、この指示で行う（20件の一覧の記録は CHAT-1223-GDI-01 が行う）
- 2026-12-23: この指示は、テストがすべて通り、範囲の外を変えていなければ、そのまま cloudflare へマージしてよい（ほかの問いと分けて伺った。差分を見てからにする案は採らない）

### 前提（チャット側。平野さんの決定ではない）

- 同じ系列の CHAT-1223-GDI-01 と並行する。識別子 GDI のコミット・ログ・work/1223-gdi があっても重複ではなく、止まる理由にしない。docs/handover.md は、GDI-01 が6章の表の1行だけ、この指示が5章の #550 の行と「最終更新」を変える
- #565 は open（2026-12-23 に確認）。本文に検査の案と、2026-10-14 の突き合わせがある。同じ日のコメント（2026-10-17）に「今の cloudflare で数え直すところから」とある
- チャット側が cloudflare 183fb842 で数えた参照（CLAUDE.md・docs/*.md・docs/notes・.claude/rules・.claude/skills の SKILL.md・docs/logs/_template.md。`docs/….md「見出し」` の形だけ。docs/decisions と handover-archive-2026.md は除く）: 見出しと一致しないものは 33 件。うち 27 件は参照先の本文に同じ語があり（太字の段落・項目の名前など）、本文にも無いものは次の 6 件。ワークフローのコメントと `同「…」` は数えていない（要確認）
  - docs/notes/cloudflare.md 634行目: handover.md「4-x」（移した記録）
  - docs/notes/design.md 174行目: chat-side-operations.md「見た目の決め方」（移した記録）
  - docs/notes/league-pages-compare.md 36行目: houou-race.md「例外（女流桜花の A）」（実物は「例外（女流桜花の A、`ouka/race/`、2026-10-19）」）
  - docs/notes/live-channel-write.md 64行目: birthday-calendar.md「5. …」（省略記号）
  - docs/notes/ogp.md 26行目: pro-pages.md「推しの1年（2026年のまとめ）」（実物の見出しは「推しの1年（2026年のまとめ、#776）」）
  - docs/notes/skills.md 230行目: CLAUDE.md「テスト・hook・ワークフローで確かめるようにした規則は…」（省略記号）
- テストの形の案（実物に合わなければ、同じ目的の別の形でよい）:
  - 落とすのは「参照先のファイルが無い」と「参照先の見出しにも本文にも、その語が無い」の2つだけにする。見出し以外を指す今の27件を許すため。見出しを消しても語が本文に残れば見逃すので、`簡略化:` のコメントで上限を書く
  - 比べるときは空白・`` ` ``・`*` を除き、見出しは番号と括弧の補足の違いを許す
  - 参照元: CLAUDE.md・docs/ 直下の .md・docs/notes/*.md・.claude/rules/*.md・docs/logs/_template.md・.github/workflows/*.yml。除く: docs/decisions/・handover-archive-2026.md・退役した docs/new-site-design.md・docs/logs/ の各ログへの参照（消えるのが正しいため）
  - `同「…」` は見ない（指す文書が曖昧なため。#565 の検討事項）
  - 「移した記録」の2件は、許可リストより先に、文を書き換えて参照の形を無くせないかを見る
- 古い記述（実物で確かめた）:
  - docs/notes/skills.md「rules（.claude/rules/）」の表に `webkit.md` の行が無い（ファイルはある。paths は style.css・assets/**/*.css・assets/marks.js）
  - docs/notes/cloud-sessions.md「作業ログ」の `ALLOWED_PATTERNS` の列挙に `.claude/rules/` 直下の .md が無い（`scripts/sync_guides.py` にはある）
  - docs/handover.md 5章の #550 の行が「アクセス解析の導入の検討」のまま。自ドメインの計測は本番で 2026-12-20 から数えている（docs/notes/hit-worker.md）。#550 は open で、Cloudflare Pro の要否などの検討は残っている見込み（要確認）
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 節を移す・改名すると、参照が切れたまま残る | 計算的センサー: `scripts/tests/` のテスト | 参照の形が決まっていて、機械で突き合わせられる。ガイド文の規則は足さない |

## 手順

1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、#565 のほかにあれば止まって報告する。#565 と #550 の本文・コメントを読む。#565 に着手中のコメントを書く（#550 は読むだけで、本文・状態・ラベルは変えない）。
2. 今の origin/cloudflare で参照を数え直し、一致しないものの全件をログの `## 経過` に表で書く。テストを作り、直す前の文書で落ちることと、作り物の「ファイルが無い」「見出しも本文も無い」で落ち、正しい参照で通ることを確かめる。落ちた参照を直す。
3. 古い記述の3か所を実物に合わせて直す。docs/handover.md の「最終更新」も `.claude/rules/guide-docs.md` のとおり直す（3行以内。期日は書かない）。
4. 自己レビュー（docs/notes/self-review.md）、テストの全件、作業ブランチでの check-assets の手動実行が通ったら、マージする。#565 に、作ったテスト・見ないと決めた形（`同「…」` など）・残りをコメントする。#565 は閉じない（閉じるかはチャット側が平野さんに伺う）。

## 止まる条件

- 前提が食い違い、どちらが正か平野さんかチャット側の判断が要る（参照の件数の違いだけでは止まらず、数え直した表をログに書く）
- #565 に他セッションの着手中コメントがある
- 差分が次の範囲を出る: scripts/tests/、CLAUDE.md・docs/（docs/gsc・docs/data などの記録を除く）・.claude/rules の参照の文言と上の古い記述、docs/decisions/、docs/logs/。ガイド文の規則の中身は変えない
- .github/workflows/ の参照が切れていた場合は、ワークフローを変えずに #565 に書き、テストではその件だけを理由つきの許可リストに入れて進める（止まらない）
- テストが1件でも落ちる、または check-assets が success にならない（この変更と無関係な失敗なら、原因を報告に書いて止まる）
- 新しいテストで落ちる参照が、直す前の数え直しで30件を超える（テストの形が合っていない見込みなので、一覧をログに書いて止まる）
- 未マージの work/ ブランチが、直す文書の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6074bfd2）: https://github.com/retroeater/mj-logs/tree/main/guide/6074bfd2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6074bfd2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6074bfd2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6074bfd2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6074bfd2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6074bfd2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6074bfd2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/808cb0c4.md

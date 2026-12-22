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

## 経過

### 着手前の確認

- 指示欄の末尾が指示文の最後の行と一致。同じ Chat-Ref のコミットなし。#565・#550 は open。#565 に他セッションの着手中コメントなし。着手中のコメント: https://github.com/retroeater/mj/issues/565#issuecomment-7958790787
- 同じ論点の issue の検索（「参照切れ」「文書 見出し テスト」「古い参照」、クローズ済みも含む）: #565 のほかに同じ目的のものなし（#718 は CSS のセレクタ名の検査で別、クローズ済み）
- 未マージの work/ との重なり: 直す文書の同じ行を変えているのは docs/handover.md の「最終更新」だけ（work/1223-ykw が日付の行と3行目を変える）。止まる条件どおり対象から外した。design.md・cloudflare.md・cloud-sessions.md・handover.md は、ほかのブランチが別の箇所を変えている（1221-top・1222-sim・1222-uix・1223-aiv・1223-uix・1223-gdi・1223-ykw）
- 1223-gdi・1223-ykw・1223-sim・1222-sim・1221-top を cloudflare に合わせた木（`git merge-tree`）でも新しいテストを回し、落ちるのは下の5件だけ（それぞれのマージで新しく落ちる参照はない）

### 数え直し（cloudflare 04cc187835、テストと同じ集め方）

参照元 105 文書・参照 517 件: 見出しと一致 339、番号か末尾の括弧の補足だけ違う 130、見出しの一部 19、本文だけにある 23、どちらにも無い 5、各ログへの参照（見ない）1。参照先のファイルが無いものは 0。`.github/workflows/` の参照は切れていない。

見出しと一致しないもの（本文だけ 23・無い 5）:

| 分類 | 参照元 | 行 | 参照先 | 語 |
|---|---|---:|---|---|
| 本文 | docs/notes/ask-worker.md | 8 | docs/notes/design.md | 共通ナビ（新しい形） |
| 本文 | docs/notes/ask-worker.md | 275 | docs/notes/design.md | 選手の部品（写真・名前の面・行・カード） |
| 本文 | docs/notes/chat-side-operations.md | 118 | docs/instruction-template.md | 作業ブランチ |
| 本文 | docs/notes/design.md | 51 | docs/notes/video-wayhome.md | ヒーローの字と濃色固定の理由 |
| 本文 | docs/notes/design.md | 52 | docs/notes/live-page-design.md | ラベルの色 |
| 本文 | docs/notes/design.md | 54 | docs/notes/top-page.md | ナビ |
| 本文 | docs/notes/design.md | 71 | docs/notes/site-findings.md | 表の背景色の方針 |
| 本文 | docs/notes/design.md | 97 | docs/notes/site-findings.md | 表の背景色の方針 |
| 本文 | docs/notes/design.md | 147 | docs/notes/ask-worker.md | 入力中の選手名の候補 |
| 本文 | docs/notes/dojo-guest-calendar.md | 65 | docs/notes/github-actions.md | Claude API のキーの Secret |
| 本文 | docs/notes/github-actions.md | 38 | docs/notes/log-page.md | place_id を Google マップの地図の URL から引く |
| 本文 | docs/notes/hit-worker.md | 98 | docs/new-page-checklist.md | 効果を何で見るか |
| 本文 | docs/notes/houou-top.md | 64 | docs/notes/design.md | 共通ナビ（新しい形） |
| 本文 | docs/notes/jwrc-top.md | 42 | docs/notes/design.md | 共通ナビ（新しい形） |
| 本文 | docs/notes/ouka-top.md | 37 | docs/notes/design.md | 共通ナビ（新しい形） |
| 本文 | docs/notes/pro-pages.md | 6 | docs/notes/design.md | 最小の画面幅 |
| 本文 | docs/notes/pro-pages.md | 204 | docs/notes/design.md | 共通ナビ（新しい形） |
| 本文 | docs/notes/saikyo-page-design.md | 419 | docs/notes/design.md | 共通ナビの帯の position |
| 本文 | docs/notes/sns-book.md | 21 | docs/notes/pro-pages.md | 写真のリンク切れ |
| 本文 | docs/notes/title-pages.md | 64 | docs/notes/design.md | 検索欄の消すボタン |
| 本文 | docs/notes/top-page.md | 16 | docs/notes/design.md | 共通ナビ（新しい形） |
| 本文 | docs/notes/top-page.md | 55 | docs/notes/design.md | 共通ナビ（新しい形） |
| 本文 | docs/notes/wrcr-top.md | 30 | docs/notes/design.md | 共通ナビ（新しい形） |
| 無い | docs/notes/cloudflare.md | 634 | handover.md | 4-x |
| 無い | docs/notes/design.md | 174 | docs/notes/chat-side-operations.md | 見た目の決め方 |
| 無い | docs/notes/league-pages-compare.md | 36 | houou-race.md | 例外（女流桜花の A） |
| 無い | docs/notes/live-channel-write.md | 64 | docs/notes/birthday-calendar.md | 5. … |
| 無い | docs/notes/skills.md | 230 | CLAUDE.md | テスト・hook・ワークフローで確かめるようにした規則は… |

- 前提の6件との違い: docs/notes/ogp.md 26行目「推しの1年（2026年のまとめ）」は、実物の見出しと括弧の補足だけが違うので通す（直していない）。残りの5件は同じ

### 作ったもの・直したもの

- `scripts/tests/test_doc_references.py`（7件）: 「参照先のファイルが無い」「見出しにも本文にも語が無い」の2つで落とす。許可リストは、要る参照が無かったので置いていない
- 参照の直し5件: cloudflare.md 634行目・design.md 174行目は「移した記録」なので、文を書き換えて参照の形を無くした。league-pages-compare.md・live-channel-write.md・skills.md は今の見出し・項目名に直した
- 古い記述3か所: skills.md の rule の表に `webkit.md`、cloud-sessions.md「作業ログ」の列挙に `.claude/rules/` 直下の .md、handover.md 5章の #550 の行（計測は本番で動いている。Pro の要否は #550 の本文の論点に残る）
- 決定を docs/decisions/operations.md「2026-12-23（CHAT-1223-GDI-02、#565）」に記録

### 検証

- 直す前の文書（origin/cloudflare の写し）に今のテストを当てる: 上の「無い」5件で落ちる。直した後は通る
- 作り物: ファイルが無い・見出しも本文も無い・自分の文面・引用だけの言及・年だけ違う見出しで落ち、正しい参照で通る
- 見逃しの実測（使い捨てのスクリプト。見出しを指す参照 209 種の見出しを1つずつ別名に変える）: 156 種は落ち、53 種（25%）は語が本文やほかの見出しに残るため通る（例: branch-operations.md「マージするとき」）。上限は `簡略化:` のコメントに書いた
- 全件: `python3 scripts/run_tests_parallel.py` → 3863 件 OK（21秒。取り込みの後のコミット 127ac6b088）

### 取り込みの衝突

`git merge origin/cloudflare`（4508355200 まで）で docs/decisions/operations.md の末尾だけが衝突（追記どうし）。両方を残した。解いた後の並び:

> ## 2026-12-23（CHAT-1223-SIM-02）（3項目、cloudflare の版のまま）
>
> ## 2026-12-23（CHAT-1223-GDI-02、#565）（3項目、この指示の分）

### 自己レビュー（general-purpose のサブエージェント、2往復）

| 回 | 指摘 | 扱い |
|---|---|---|
| 1 | 要修正: handover.md の「最終更新」が直っていない | 直さない。work/1223-ykw が同じ行を変えているため（2回目で取り下げ） |
| 1 | 要修正: ログの経過が未記入 | この節で書いた |
| 1 | 任意: 同じ文書の中の「…」の言及だけで通り、改名の見逃しが多い | 直した（引用だけの言及では通さない） |
| 1 | 任意: 年まで番号として落とす・括弧を最初から落としすぎる | 直した |
| 1 | 任意: `x.md の「…」` の形に、切れているらしい参照が1件（live-page-design.md → CLAUDE.md「依存は標準ライブラリのみ」） | 直さない。見ない形として #565 の残りに書く |
| 1 | 任意: check-assets の要らないパスだけの変更で切れると、次に検査を回したときに初めて落ちる | 直さない（hook は範囲外）。#565 の残りに書く |
| 1 | 好み: 参照の数の下限を上げる・使わない許可リストを消す | 直した |
| 2 | 要修正なし。任意: 「2026-12-15（CHAT-…）」の形は括弧を外すと日付だけになり、Chat-Ref が違っても同じ日付の節があれば通る | 直さない（2往復の後にコードを変えるとマージできないため）。#565 の残りに書く |

2回目のレビューの測り方（見出しを1つずつ変える）では、改名しても通るのは 209 種のうち 65 種（31%）。上の 53 種は、同じ語と一致する見出しをまとめて変えた数。

### check-assets

- 作業ブランチの手動実行: https://github.com/retroeater/mj/actions/runs/51110733122 （127ac6b088、success）

### マージ

- 1回目の push は、直前に CHAT-1223-SNR-25 が入って cloudflare が進んでいたため拒否された（non-fast-forward。上書きなし）。祖先の確かめの結果を見る前に push を続けて投げていた。取り込み（衝突なし）、全件 3866 件 OK、祖先を確かめてからやり直した
- check-assets の success は 127ac6b088。その後の差はこのログと cloudflare の取り込みだけ
- 2回目の push: `52785d3434..7001b196fa`
- #565 に結果をコメント: https://github.com/retroeater/mj/issues/565#issuecomment-7959022472

## 報告

- 状態: 完了
- ブランチ: work/1223-gdi-refs
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-GDI-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-gdi-refs
- 確認用URL: なし
- マージ: 済（7001b196fa。範囲 `52785d3434..7001b196fa`）
- issue: #565（open のまま。結果と残りをコメント）
- 判断が必要なこと: なし
- 未確認の項目:
  - 重なりで外した記述: docs/handover.md の「最終更新」。work/1223-ykw が同じ行を変えているため直していない。5章の #550 の行を直したことは「最終更新」に出ていない。work/1223-ykw のマージの後の指示で、チャット側が直させる
  - #565 を閉じるか: チャット側が平野さんに伺う。テストの残り（改名の約3割の見逃しなど）は #565 のコメントに書いた
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4c924aef）: https://github.com/retroeater/mj-logs/tree/main/guide/4c924aef

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md

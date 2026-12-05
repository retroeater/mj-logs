# CHAT-1205-PRP-92

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp-filter
- 着手時HEAD: 7bdedf1ba

## 指示

【Claude作成】Claude Code 向け指示：pro/ のトップの絞り込みの入口を、検索欄の段のアイコン（件数つき）に替える。あわせて #641 の公開後の確かめを2項目済みにする
Chat-Ref: CHAT-1205-PRP-92
マージ: 承認済み（条件つき。2026-12-05 の平野さんの決定「pro/ の中だけの文言・見た目の直しは承認済み〈条件つき〉を既定にしてよい」による。止まる条件のどれかに当たればマージせずに止まる）
貼る時機: いつでも（CHAT-1205-PRP-91 と並行してよい。作業ブランチを分けてあるので、別のセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-filter の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp-filter を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp-filter origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
pro/ のトップで、今の絞り込みの1行（既定は「すべて」。押すと下からシートが出る）を常に出すのをやめ、検索欄の段にフィルタのアイコンを置く。絞り込み中だけ、アイコンに件数を出し、何で絞っているかの1行と「解除」を出す。あわせて、#641 の「公開後の確かめ」の残りのうち2項目を済みにする。

### 決定（2026-12-05、平野さん）
- 絞り込みの入口は案 A（23:05）。チャットで見せた見本の中身:
  - 検索欄の段: 左から「選手を探す」の検索欄・フィルタのアイコン（横向きのスライダーの形。見本は Tabler の adjustments-horizontal）・今の VS のアイコン。アイコンの押せる大きさは VS と同じ
  - 絞り込みなし: アイコンだけ。今の「すべて」の1行は出さない
  - 絞り込み中: アイコンを強調の色（見本は淡いアクセントの地にアクセントの字の色）にし、右上に件数の丸（見本は「2」。絞り込みを掛けているカテゴリの数。見本の絞り込みは「所属: 東京・入会: 23期」）。検索欄の段の下に、何で絞っているかの1行（今の `filterSummary()` の文。見本「所属: 東京・入会: 23期」）と、右端に「✕ 解除」
  - アイコンを押すと、今と同じ絞り込みのシート（カテゴリの一覧から選ぶ B 案の形）が開く
- 今回は pro/ だけを変える。順位変動など、ほかのページの絞り込みの1行はそのまま（そろえるかは #696 で扱う）（23:05）
- #641 の「公開後の確かめ」の2項目を済みにする: 「親の issue・作る issue に、公開した日とマージの SHA をコメントする」は、親の issue が無く作る issue #219 に公開の日の SHA つきのコメントがあるので済みにしてよい（23:04、平野さん「よい」。CHAT-1205-PRP-90 の `## 報告` の (2)）。「平野さんの実機: navbar から開けて、見え方・操作が崩れていない」は、平野さんがスマホで本番を開いて OK（23:04、平野さん「OK」）

### 前提（チャット側。平野さんの決定ではない）
- 今の形は docs/notes/pro-pages.md「構成」「トップ」の節（検索欄の段の右端に VS〈`search_row()`〉、その下に最近見た選手、今の絞り込みの1行〈`filterSummary()`、既定「すべて」〉）。個別ページのチップ（誕生日など）から来たときの1行と「解除」の今の動きもその節にある。実物で確かめ、記述と違えば実物に合わせる
- 件数の数え方は「絞り込みを掛けているカテゴリの数」（見本の「所属: 東京・入会: 23期」が「2」）。★お気に入りと、チップから来た誕生日（月-日）も1カテゴリとして数える案（チャット側の案。見本に無い場合なので、数え方を変える必要が出たら止まる）
- 「✕ 解除」はすべての絞り込みを外す案（見本は1つの「解除」）。今の誕生日のチップの「解除」の動きと食い違うときは止まる
- アイコンは `scripts/lib/icons.py` の `line_icon()`（線で描くインラインの SVG。VS・カレンダーなどと同じ部品）に足す。読み上げの名前は「絞り込み」、件数があれば「絞り込み（2件）」の形（案）
- 絞り込みなしの読み上げの件数「N名」（`#pro_count`、見えない文）・0人のときの「該当する選手はいません」は今のまま
- 最小の画面幅 360px で折り返さない・はみ出さない（docs/notes/design.md「最小の画面幅」）。暗い配色でも見えること

## 手順
1. 上の決定の形に直す（`scripts/generate_pro_pages.py` の検索欄の段・`assets/pro.js` の絞り込みの1行と件数・`style.css`・`lib/icons.py`）。分岐（件数の数え方・1行を出す出さない）は `scripts/tests/` に検査を足す。docs/notes/pro-pages.md「トップ」の記述を直す
2. 確かめ: テスト。pro/ を作り直して差分が pro/ のトップ（と共通の CSS・JS）だけであることを見る。headless Chromium で 360px・400px・1280px、明るい・暗い配色の、絞り込みなし／絞り込み中（所属と入会期の2つ）／個別ページの誕生日のチップから来たときの画面写真をログのフォルダに残す。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする。本番の pro/ のトップで、アイコンが出て1行が出ないこと（UA に mj-internal）を確かめる（15分で反映されなければ「未確認の項目」に回して完了にする）。#641 の本文の2項目のチェックボックスを済みにし、証跡（上の決定の文）を書いたコメントを付ける（本文のほかの所・状態は変えない）

## 止まる条件（1つでも当たればマージせずに止まる）
- 決定に無い形を選ぶ必要が出た（見本に無い場合の数え方・解除の動き・アイコンの置き場所が入らない、など）。そこまでの形を作業ブランチに残し、画面写真と選択肢を報告に書く
- 360px で検索欄の段が折り返す・はみ出す
- pro/ のトップ以外のページの生成物が変わる（共通の CSS・JS の変更で、ほかのページの見え方が変わる）
- テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じ行・関数・節を変えている（work/1205-top は docs/notes/pro-pages.md を変えている）。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-92.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じチャットの続き（別のセッションに貼る想定の指示だが、このセッションに貼られた。PRP-91 は完了済みで並行の作業は無い）。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1205-prp-filter は無い → `git checkout -b work/1205-prp-filter origin/cloudflare`（7bdedf1ba）

## 報告
- 状態: 作業中
- ブランチ: work/1205-prp-filter
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp-filter/docs/logs/CHAT-1205-PRP-92.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c5ddeedf）: https://github.com/retroeater/mj-logs/tree/main/guide/c5ddeedf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c5ddeedf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c5ddeedf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c5ddeedf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c5ddeedf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c5ddeedf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c5ddeedf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md

# CHAT-1209-SRV-16

- 着手日時: 2026-12-09
- 対象issue: #702（出どころのコメントのみ）
- ブランチ: work/1209-srv
- 着手時HEAD: 4047670fc2（origin/cloudflare と同じ）

## 指示

【Claude作成】Claude Code 向け指示：ガイド文書の直しの2本目（design.md の方針の書き直し・退役した new-site-design.md からの移し・handover と CLAUDE.md の古い行の片付け・選択肢を出す前の検索の行の統合）
Chat-Ref: CHAT-1209-SRV-16
マージ: 判断待ちで止まる（ガイド文書の規則を変える・足す指示のため。平野さんが差分の要点を見てから、マージの指示を別に出す）
作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: CHAT-1209-SRV-15 のマージの後（cloudflare に ee03f378dd が入っていること）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。`git merge-base --is-ancestor ee03f378dd origin/cloudflare` が偽なら、何もせず止まる。

## 目的

包括レビューの後の決定（docs/decisions/site-review.md の CHAT-1209-SRV-02 の節の D4〜D9・D13、CHAT-1209-SRV-14 の節）のうち、ガイド文書に未反映の分を入れる。コード・生成物・テスト・hook・ワークフローは変えない。

### 決定（2026-12-09、平野さん）

- 「平野さんに選択肢を出す前に、主題の語で docs/decisions を検索する」の行（CHAT-1209-SRV-14 で docs/notes/chat-routines.md「指示の種類ごとの確かめ」に足した行）は、docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の既存の行「平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み…」に統合し、chat-routines.md の行は消す（案B。今のまま chat-routines.md に置く案A・両方に残す案C は採らない。選択肢を出すのは会話の途中なので、毎回読む文書に置くため）
- 次の既決は、この指示で文書に反映する（決定そのものは記録済み。重ねて記録しない）
  - docs/decisions/site-review.md の CHAT-1209-SRV-02 の節の D4（トーン）・D5（動き）・D6（押した手応えの方針。未実装）・D7（選手の一覧と写真）・D8（コントラストの表と handover の節の削除）・D9（`theme-color` を入れる方針。未実装）・D13（`gh-pages` ブランチの廃止）
  - 同じファイルの「カードの末尾の行の色（文字は本文の色、違いは矢印の向きだけ、青は文の中のリンクだけ）」（PRP のチャットの決定、2026-12-09）
  - 同じファイルの CHAT-1209-SRV-14 の節: 退役した docs/new-site-design.md から今も有効な決まりを移すこと、docs/handover.md 6章の退役の行を同時に消すこと

### 前提（チャット側。平野さんの決定ではない）

- CHAT-1209-SRV-14 の決定の文は「今も有効な4件」と言いながら、5つの決まり（URL の構造を保つ／ページごとに内容が分かるタイトル／スパークラインは使わない／画面設計の原則／`scripts/lib/sheets.py` の汎用性を保つ）を名指ししている。数え違いとみて、名指しの5つを移す（URL の構造は §7 と §9 の後半「URL 構造を変える改善は慎重に」を1つにまとめる）。「一度に描画する行数を抑える」は移さない。レーダーチャートは #702 に出どころ（docs/new-site-design.md の節の見出し）を1行コメントする（issue の本文・状態・ラベルは変えない）
- 移す先はチャット側の案。実物に合わせて変えてよい（変えたら報告に書く）: スパークライン・画面設計の原則 → docs/notes/design.md「1. トーンと方針」、ページごとのタイトル → docs/notes/design.md か docs/notes/ogp.md（`<title>` の段の規則は #283 で後に決めるので、ここは原則の一句だけ）、URL の構造 → docs/notes/redirects.md、`sheets.py` の汎用性 → docs/notes/static-generation.md
- design.md「1. トーンと方針」の表は、出典が `docs/new-site-design.md` の行を、決定の文面（D4・D5・D7・D9）に書き換え、出典を docs/decisions/site-review.md の節にする。D6 と D9 は「方針（未実装）」として書き、値（押した色・帯の色）は書かない（見本を並べてから決める）。「作り込み」の行は今のままでよい。カードの末尾の行の色は「4. 部品」に1行で足す
- D8 のコントラストの表は design.md「2. 色」に置く（面の上 7:1、地の上の灰色と濃色のページ 4.5:1、フォーカスの枠・境界 3:1。値は `style.css` の実物と今の表の行で確かめ、食い違えば直さずに報告）。docs/handover.md 4章「表の色とアクセシビリティ」の節は消す（参照している箇所を `grep` し、design.md へ付け替える）
- D13: docs/handover.md 2章の旧環境の行の「`gh-pages` ブランチは4章」、4章「gh-pages ブランチは触らない」の節、CLAUDE.md の「`gh-pages` ブランチに触らない」の行を消す（ブランチの削除は、マージの後に平野さんが手作業で行う）。`.claude/hooks/mj-git-guard.py` の `gh-pages` の判定と、それを説明する docs/notes/skills.md の表の行は、この指示では変えない（hook はブランチが消えた後も害が無い。外すかは報告に書いて後で伺う）
- docs/handover.md 3章「タスク管理」の「#296 の本文と今の子は1件ずつ振り直す（4章）」は済んだ（CHAT-1209-SRV-06）とみて、「#296 は閉じた。全体の直しの親は #734」の趣旨に直す（#296 が closed・#734 が open であることを REST で確かめ、食い違えば直さずに報告）
- B の統合の文面の案（chat-side-operations.md の既存の行を書き換える。理由の一句は残す）: 「平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み、主題の語で docs/decisions 全体も検索して、既決があれば示したうえで置き換えるかを伺う。選択肢の説明に平野さんが言っていない仕様を足さない。…（以下は今の行のまま）」
- 上限のある文書（CLAUDE.md・handover.md・chat-side-operations.md）は、足す前と後のバイト数を測る。chat-side-operations.md が `check-assets.yml` の純増の検知に当たるなら、同じ量を docs/notes/ の各文書へ移す（同文書の冒頭の規則）
- 知見 → 選んだ層 → 理由（docs/decisions/operations.md に、この指示の節として書く）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 選択肢を出す前の既決の検索は、会話の途中で行うので、指示を書く場面でしか読まない chat-routines.md では効かない | ガイド文: chat-side-operations.md の既存の行に統合 | 毎回読む文書の1行にまとめ、重なりを消す。会話の中の手順なので、テスト・hook では確かめられない |
| 退役した new-site-design.md の決まりのうち今も有効なものが、退役した文書にしか無い | 推論的センサー: 各分野の docs/notes/ の文書 | 作る・直す前に開く文書に置けば、退役した文書を読まずに済む。計算的センサー（テスト）に落とせる決まりではない |

## 手順

1. 範囲の文書（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/new-page-checklist.md・docs/logs/_template.md・docs/new-site-design.md〈読むだけ〉）の今の内容を読み、「前提」の書き換え先と、`new-site-design`・`gh-pages`・「表の色とアクセシビリティ」・「振り直す」を指している箇所を `grep` で洗い出してログに一覧で書く。`git branch -r --no-merged origin/cloudflare` の未マージの work/ ブランチと、変えるファイルの節の重なりを見る。上限のある3文書のバイト数を測る。
2. 直す（コミットはまとめてよい。ログとは分ける）:
   (1) design.md の方針の書き直し（D4〜D9・カードの末尾の行の色）と、handover.md 4章「表の色とアクセシビリティ」の削除
   (2) new-site-design.md の5つの決まりを移し、handover.md 6章の退役の行を消す。#702 に出どころのコメントを書く
   (3) handover.md 3章の #296 の行・`gh-pages` の行と節（handover.md・CLAUDE.md）の削除と、選択肢を出す前の検索の行の統合（chat-side-operations.md を直し、chat-routines.md の行を消す）
   `python3 -m unittest discover -s scripts/tests` を回す。docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-16）` の節で「決定」を、docs/decisions/operations.md に上の表を書く。
3. `## 報告` の「判断が必要なこと」に、直した節ごとの直す前と後の文面（全文）、移した5つの決まりの移し先の表、上限のある3文書のバイト数の前後、hook と skills.md の `gh-pages` の扱いを書く。マージせずに止まる。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に ee03f378dd が入っていない
- 書き換える行が、決定（docs/decisions/site-review.md の上の節）と食い違っていて、どちらが正か判断が要る（足さずに報告）。同じ趣旨の行があるだけなら、置き換え・拡張してよい（処理を報告に書く）
- D8 の基準と `style.css` の実物が食い違う（直さずに報告）
- 範囲の外（スクリプト・hook・ワークフロー・テスト・公開対象のファイル）の食い違いは直さずに報告に書く。範囲の内（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/new-page-checklist.md・docs/logs/_template.md・docs/decisions/・docs/logs/）の直しは進めてよい
- 未マージの work/ ブランチが、変える文書の同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。両方の変更が両立する衝突〈追記どうし・隣り合う行〉は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる）
- テストが落ちる

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（マージしない。ログと決定の扱いは docs/notes/branch-operations.md「マージするとき」に従う）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。ee03f378dd は origin/cloudflare の祖先。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1209-srv はローカル・リモートとも origin/cloudflare（4047670fc2）と同じ

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4047670f）: https://github.com/retroeater/mj-logs/tree/main/guide/4047670f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md

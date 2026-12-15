# CHAT-1215-FCS-33

- 着手日時: 2026-12-15（JST）
- 対象issue: #376・#758
- ブランチ: work/1215-fcs-close

## 指示

【Claude作成】Claude Code 向け指示：#376（昇降級予測の開発）・#758（公開）を閉じ、残りの作業を新しい issue に移す（docs だけ）
Chat-Ref: CHAT-1215-FCS-33
マージ: ドキュメントのみ（docs/decisions・docs/handover.md の issue の表・ログ。規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-fcs-close を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
昇降級予測（houou/forecast/）は 2026-12-15 に公開し、告知・直しも済んだ。開発の issue #376 と公開の issue #758 を閉じる。両方に残る作業は、新しい運用の issue に移してから閉じる。

### 決定（2026-12-15、平野さん）
- #376・#758 を閉じる作業に着手する

### 前提（チャット側。平野さんの決定ではない）
- 残る作業の見込み（確かめて、ほかにもあれば足す）:
  1. `import-houou-ampai.yml` を cloudflare で初めて手動実行して確かめる（第43期後期 第5節の取り込み、2027-01-14 の予定。カレンダー「ryoei.pro」に予定あり）。以後の節・期の取り込みの運用
  2. Search Console で houou/forecast/ のインデックス登録を確かめる（2026-12-22 の予定。カレンダーに予定あり）
  3. 女流桜花の昇降級予測の公開（バックテスト済み。来期に公開。A の決定戦の最終節の扱いが要る）
  4. 「canonical は既定で出さない（#113）」の古い記述の整理（`static-generation.md`・`title-pages.md`・`video-wayhome.md` など。CHAT-1215-FCS-22 の前提で別の指示にすると書いた）
  5. FCS-25〜27 の評価の文書（`docs/notes/houou-forecast-eval.md`）は済み。外に出すのは聞かれたときだけ（決定済み、残りではない）
- 移し先: 1・2・3 を「昇降級予測の運用（取り込み・女流桜花・確かめ）」のような運用の issue にまとめて起票する案。4 はサイト全体の文書整理なので、同じ論点の issue（canonical・#113 など）が開いていればそこへのコメント、無ければ別に起票する案。起票の前に、同じ論点の issue をクローズ済みとコメントまで含めて確かめる（docs/notes/chat-routines.md の起票の確かめ）
- #376・#758 の番号を指す docs（handover.md の表・docs/notes・docs/decisions の「残り」など）を検索し、受け皿として指されていれば新しい issue に付け替える（付け替えた場所を報告に書く）。過去の決定の記録は書き換えない
- ラベルは #376・#758 と同じ分野・対象のものを使う（新しいラベルは作らない）

## 手順
1. #376・#758 の本文とコメント、CHAT-1211-FCS-12〜CHAT-1215-FCS-32 のログの「判断が必要なこと」「未確認の項目」を読み、残る作業を一覧にしてログに書く。同じ論点の issue を確かめる
2. 運用の issue を起票し（本文に残る作業・経緯・#376・#758 へのリンク・カレンダーの予定の日付）、4 の受け皿を決める。#376・#758 に、残りを移した先と閉じる理由をコメントして閉じる
3. docs の #376・#758 を指す箇所を付け替え、docs/decisions/houou.md にこの指示の決定の節を足す。テストと公開対象の検査（check）を回し、ブランチの差が docs だけであることを確かめて cloudflare にマージする

## 止まる条件
- #376・#758 のどちらかが既に閉じている、または他のセッションの着手中のコメントがある
- 残る作業に、移し先が決められないもの（平野さんの判断が要るもの）がある（起票・クローズの前に止まり、一覧を書く）
- 同じ論点の開いた issue があり、新しく起票するかそこへ寄せるかの判断が要る
- ブランチの差が docs/ のほかに及ぶ
- テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（起票した issue の番号・URL、閉じた issue、付け替えた docs の場所を書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-33.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- Chat-Ref の重複: `git log --all --grep CHAT-1215-FCS-33` で該当なし
- 0章ゲート: 指示文の最後の行が「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、この「指示」欄の末尾と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: work/1215-fcs-close は無かったので origin/cloudflare から作った
- #376: Open（ラベル 状況: 保留・分野: データ・対象: houou_leagues・対象: ouka_leagues）。最後のコメントは FCS-27 の結果（7716895427）で、他セッションの着手中は無い
- #758: Open（分野: UI/UX・対象: houou_leagues）。最後のコメントは FCS-32 の結果（7725135052）で、他セッションの着手中は無い
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で件名に FCS・昇降級・forecast を含むもの: この指示の work/1215-fcs-close だけ（work/1215-fcs-tap は FCS-32 でマージ済み）

### 1. 残る作業の一覧

読んだもの: #376（本文と 47 件のコメント）・#758（本文と 20 件のコメント）、CHAT-1211-FCS-12〜CHAT-1215-FCS-32 のログの `## 報告` の「判断が必要なこと」「未確認の項目」（FCS-04〜11 の分は後の指示で答えが出ている）。

| # | 残る作業 | 出どころ | 移し先 |
|---|---|---|---|
| 1 | `import-houou-ampai.yml` を cloudflare で初めて手動実行して確かめる（第43期後期 第5節、2027-01-14 の予定）。以後の節・期の取り込みの運用。Ampai の名前は名寄せを通さない（今の登録名の前提。ずれたら CSV の経路の確かめや登録名の照合で分かる） | 指示文の前提1、#758 本文、FCS-13・FCS-18 | 新しい運用の issue |
| 2 | Search Console で houou/forecast/ のインデックス登録を確かめる（2026-12-22 の予定） | 指示文の前提2、#758 本文の段2「公開後の確かめ」 | 新しい運用の issue |
| 3 | 女流桜花の昇降級予測の公開（来期。A の決定戦の最終節の扱いが要る） | 指示文の前提3、#376 の題・ラベル（対象: ouka_leagues） | 新しい運用の issue |
| 4 | 「canonical は既定で出さない（#113）」の古い記述の整理（static-generation.md・title-pages.md・video-wayhome.md・saikyo-page-design.md・site-findings.md など） | 指示文の前提4、FCS-15 の「判断が必要なこと」 | #560（canonical をページの種類ごとに見直す。開いている）へのコメント |
| 5 | Safari の実機で、検索欄を全選択して IME で打ち直したときに絞り込みが解けないか（確定の入れ直しで欄が一瞬空になる実装なら解ける。未確認） | FCS-29 の「未確認の項目」 | 新しい運用の issue（確かめ） |
| 6 | Firefox で表の `overflow` が行のリンクの `::after` を切ること（Chromium と iPhone の実機〈FCS-32〉では確かめ済み） | FCS-31 の「未確認の項目」 | 新しい運用の issue（確かめ） |
| 7 | 行全体のリンクの言い方の小さな直し2件（test_table_row_link.py の docstring と design.md「行全体のリンク（表）」が pro/ も 2026-12-15 に再現したと読める／`簡略化:` の「結合子〈見逃す〉」に誤検出の例が抜ける） | FCS-32 で #758 に移した（7725135052） | 新しい運用の issue（小さな直し） |

残りでないもの（確かめた）:

- 評価の文書（docs/notes/houou-forecast-eval.md）は済み。外に出すのは聞かれたときだけ（決定済み）
- #758 本文の「公開の前に直すかを決める項目」（FCS-12 のレビューの任意の指摘2つ）は FCS-14 で直し済み（style.css の該当のコメントは `td.mj-fc-prob` の規則の上にある）
- FCS-15 の「cloudflare.md の canonical の列挙に forecast を足すか」は済み（docs/notes/cloudflare.md の canonical の節に `forecast/` がある）
- FCS-16 の「卓一覧」の確かめは、第1〜3節を CSV から取り込んだ（FCS-17〜19）ので要らない
- FCS-23 の X の投稿の URL は FCS-30 で記録済み。#758 の段2「公開後の確かめ」の質問欄は、昇降級予測に質問欄が無いので対象外（FCS-22）
- FCS-13 の「昇降級予測だけの対象のラベルを作るか」は、この指示の前提（新しいラベルは作らない）で作らない

移し先が決められないもの（平野さんの判断が要るもの）: なし

### 同じ論点の issue（search/issues、クローズ済みを含む）

- 「昇降級予測」: #758・#376 のほか、#587（open・保留。進行中の期の途中成績を houou/ のほかのページに出すかの検討。コメントで R_昇降級予測を出どころの候補に挙げている）・#735（closed。予測モデルの試し）。#587 は昇降級予測の運用とは別の論点（ほかのページに出すか）なので、新しい issue からは関連としてリンクするだけにする
- 「import-houou-ampai」「インデックス 登録 forecast」: #376・#758 だけ
- 「女流桜花 昇降級」: #369（open。昇降級のヒートマップ）・#712 など。女流桜花の予測の公開そのものの issue は無い
- 「Ampai」: #221（Ampai 取得基盤）・#223（速報再生成）・#587 など。取り込みの運用（import-houou-ampai.yml）の issue は無い
- 「canonical」: #560（open）が 4 の論点そのもの。指示文の前提のとおりそこへコメントする

### docs の #376・#758 を指す箇所

docs/logs・docs/decisions を除き `#376`・`#758` を検索した。docs の該当は docs/new-page-checklist.md（`term`・`group` の由来）・docs/notes/github-actions.md（import-houou-ampai.yml の由来）・docs/notes/houou-forecast-eval.md（対象のページ）・docs/notes/page-announcement.md（実例の表）・docs/notes/static-generation.md（ページの一覧）・docs/notes/houou-top.md（カードの由来）で、どれも由来の記録。残る作業の受け皿として指す箇所は無い（docs/handover.md にも無い）。コード（style.css・assets・scripts・ワークフロー）のコメントも由来だけで、この指示の範囲（docs だけ）の外。付け替える箇所なし

### 2. 起票・移し・クローズ

- 運用の issue を起票: #769「昇降級予測の運用（取り込み・確かめ・女流桜花の公開）」 https://github.com/retroeater/mj/issues/769 （ラベル 分野: データ・分野: UI/UX・対象: houou_leagues・対象: ouka_leagues。状況のラベルは付けていない）。本文に残る作業 1〜3・5〜7、経緯、#376・#758・#560・#587・#369 へのリンク、カレンダーの予定の日付（2026-12-22・2027-01-14）
- 4 の受け皿: #560 にコメント（7736633776）。当たった docs は static-generation.md・title-pages.md・video-wayhome.md・saikyo-page-design.md・site-findings.md。docs/new-page-checklist.md の段2 は今の基準（cloudflare.md）への参照に直っていたので除いた。投稿の後、直し方の見込みを「チャット側の前提」と書いていたのを「Code の案」に直した（PATCH）
- #376: 閉じる理由と移し先のコメント（7736644096）、「状況: 保留」のラベルを外して closed（completed）
- #758: 閉じる理由と移し先のコメント（7736644405）、closed（completed）。状況のラベルは元から無い

### 3. docs

- docs/decisions/houou.md にこの指示の節を足した（決定・チャット側の前提・Code の判断）
- 付け替えた docs: なし（「1」の「docs の #376・#758 を指す箇所」）
- テスト: Python OK（skipped 1）、JS 228 件 pass。ブランチの差（`git diff --stat origin/cloudflare...HEAD`）は docs/decisions/houou.md と このログだけ
- check-assets: run 49551928407 success（head de437f083e）
- push 前の再 fetch で cloudflare が進んでいた（SRV-59・60 のマージ）。`git merge --no-edit origin/cloudflare` で取り込み（衝突なし）、取り込み後の head 09049b7093 でテスト OK・check-assets run 49552397287 success
- `git merge-base --is-ancestor origin/cloudflare HEAD` が真、cloudflare との差は docs/decisions/houou.md とこのログだけ。`git push origin work/1215-fcs-close:cloudflare`: `7f1b1d0dca..09049b7093`

## 報告

- 状態: 完了
- ブランチ: work/1215-fcs-close
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1215-FCS-33.md
- 比較URL: https://github.com/retroeater/mj/compare/7f1b1d0dca...09049b7093
- 確認用URL: https://github.com/retroeater/mj/issues/769
- マージ: 済み `7f1b1d0dca..09049b7093`（docs のみ: docs/decisions/houou.md・このログ）。check-assets run 49552397287 success、テスト OK（Python〈skipped 1〉・JS 228 件）
- 起票した issue: #769「昇降級予測の運用（取り込み・確かめ・女流桜花の公開）」 https://github.com/retroeater/mj/issues/769 。移したもの: import-houou-ampai.yml の初めての手動実行（2027-01-14）と以後の取り込みの運用・Search Console のインデックス登録の確かめ（2026-12-22）・女流桜花の昇降級予測の公開（来期）・未確認の確かめ2件（Safari の IME の打ち直し、Firefox の `::after` の切れ方）・FCS-32 の小さな直し2件
- canonical の古い記述の整理: #560 にコメント（7736633776）
- 閉じた issue: #376（「状況: 保留」を外して closed。コメント 7736644096）・#758（closed。コメント 7736644405）
- 付け替えた docs の場所: なし（docs が #376・#758 を指す箇所はどれも由来の記録で、残る作業の受け皿として指す箇所は無かった）
- issue: #376・#758（closed）、#769（新規）、#560（コメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3fb30085）: https://github.com/retroeater/mj-logs/tree/main/guide/3fb30085

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3fb30085.md

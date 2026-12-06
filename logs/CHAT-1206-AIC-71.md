# CHAT-1206-AIC-71

- 着手日時: 2026-12-06
- 対象issue: #654
- ブランチ: work/1206-aic
- 着手時HEAD: 896387386

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の選手のカードの決定（AIC-70 の判断待ちの回答）を design.md・decisions に書き、TOP に頼む分を #654 にコメントする
Chat-Ref: CHAT-1206-AIC-71
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（変わるのは docs/notes/design.md・docs/notes/ask-worker.md・docs/decisions・docs/logs だけ。コード・画面・テストは変えない）
貼る時機: いつでも（CHAT-1206-AIC-70 は判断待ちで終わり、マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-aic を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1206-AIC-70 の「判断が必要なこと」(1)〜(7) に平野さんが答えた。AI 検索の選手のカードのうち、合わせずに残す違いを docs/notes/design.md の「選手の部品」の行に書き、「AI 検索のカード〈`workers/ask/`〉は未確認」の注記を外す。直すのは写真の大きさと検査で、どちらも画面（`assets/top_ask.js`）なので TOP 系列が受け持つ。この指示では直さず、#654 にコメントして TOP に回す。

### 決定（2026-12-06、平野さん。AIC のチャットで）
- 問1 (1) 押した先: 5大会に記録のある在籍者のカードは、答えた大会の個人成績（`/<大会>/players/?name=`）のままにする。選手の部品の「意図して残す違い」に足す（理由: 大会のチップの付いた「その大会での選手」のカードで、ランキングの行・最強戦の卓のページの出場者のカードと同じ例外）。予定の答え・記録の無い在籍者が pro/ の個別ページなのも今のまま
- 問2 (2) X・リンクなしの段: 個人成績のページの無い人は、今どおりカードを出さない。意図して残す違いに足す（答えの文には名前が出る）
- (4) カードの単位: 問1・問2 の結果、「選手×大会」で1枚の今の形のままにする（まとめない）
- 問3 (3) 写真の大きさ: 行の形の 40px の丸に合わせる。直すのは TOP（候補の一覧と同じクラス `.mj-houou-suggest-photo`〈32px〉を分け、`img` の属性 40 とのずれも消す）
- 問4 (5) 名前の上の大会のチップ（12px）と「3枚まで・4枚目から『ほか N件』」は、AI 検索のカードの意図して残す違いとして design.md の行に書く
- 問5 (6) 選手の部品の検査 `scripts/tests/test_player_parts.py` に AI 検索のカード（`assets/top_ask.js`）を入れる。40px に直す TOP の指示の中で足してもらう
- (7) 名前の一覧は要らない（数で足りる）。AIC-70 の判断で個人と結びつく一覧を公開ログに書かなかったのはそのままでよい

### 前提（チャット側。平野さんの決定ではない）
- design.md の行の書き方: 「意図して残す違い」の列挙の末尾に「AI 検索のカード（`workers/ask/` が押した先を、`assets/top_ask.js` が描画を受け持つ）は、答えた大会の個人成績へ（予定の答えと5大会に記録の無い在籍者は pro/ の個別ページ）・選手×大会で1枚・名前の上に大会のチップ（12px）・3枚まで、4枚目から「ほか N件」・個人成績のページの無い人はカードにしない」の形で足す。写真は「行の 40px（2026-12-06 の決定。TOP の直しまでは 32px、#654）」と書く。当てるページの欄の「（AI 検索のカード〈`workers/ask/`〉は未確認）」は外す。文面は実物の行の書き方に合わせて変えてよい
- docs/notes/ask-worker.md の `players` の行（カードの説明）に、design.md の「選手の部品」の行を正として指す一文と、この決定の日付を足す（同じ趣旨の記述があれば置き換え・拡張してよい）
- #654 に足すコメント（TOP 系列への依頼）の中身: 上の決定の問3・問5（40px に直す・クラスを分ける・属性とのずれを消す・`test_player_parts.py` に `assets/top_ask.js` を入れ、40px・行全体のリンクと ›・頭文字の丸・残す違い〈チップ・3枚〉を検査する）、AIC-70 の `## 経過` の表と実測（どの節から引用するかを書く）、問1・問2・問4 は AIC が design.md に書いたこと。TOP のチャットには平野さんが別に伝言で知らせる
- design.md は PRP など別のセッションも変える文書（要確認）

## 手順
1. 読む: design.md の「選手の部品」の行の今の内容、ask-worker.md の `players` の行、docs/decisions/pros.md の末尾（「2026-12-06（CHAT-1206-AIC-70）」の節）、#654 の最近のコメント。前提と食い違い、どちらが正か判断が要るときは止まる（同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい）
2. design.md の行と ask-worker.md の行を、上の決定と前提のとおりに直す。docs/decisions/pros.md の「2026-12-06（CHAT-1206-AIC-70）」の節の後に、この決定（問1〜5 と (7)）を足す。#654 に TOP 系列への依頼のコメントを足す（本文・状態・ラベルは変えない）
3. CHAT-1206-AIC-70 のログの `## 報告` の状態を「完了」に、「判断が必要なこと」を「なし（回答: (1) 大会の個人成績のまま・意図して残す違いに足す、(2) 出さない・残す違いに足す、(3) 40px に合わせる〈TOP〉、(4) 選手×大会のまま、(5) design.md に書く、(6) 検査に入れる〈TOP〉、(7) 一覧は不要。2026-12-06、平野さん。CHAT-1206-AIC-71）」に直す（#631）

## 止まる条件
- design.md の「選手の部品」の行・ask-worker.md の `players` の行が、決定と矛盾する形に変わっていて、どちらが正か判断が要る
- #654 に TOP 系列の着手中コメントがあり、AI 検索のカードの写真・検査を直している（止まらずに、そのコメントの URL をログに書き、依頼のコメントはそれを踏まえて書く。止まるのは、直しがすでに決定と違う形で進んでいるときだけ）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が design.md の「選手の部品」の行、ask-worker.md の `players` の行、pros.md の末尾を変えている。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（#654 のコメントの URL、design.md・ask-worker.md の直した後の該当箇所の引用を `## 経過` に書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-AIC-71.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9d4beca9）: https://github.com/retroeater/mj-logs/tree/main/guide/9d4beca9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9d4beca9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9d4beca9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9d4beca9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9d4beca9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9d4beca9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9d4beca9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d6dfc544.md

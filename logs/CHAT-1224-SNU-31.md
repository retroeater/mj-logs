# CHAT-1224-SNU-31

- 着手: 2026-12-24 16:43 JST
- セッション: https://claude.ai/code/session_01DckxMbkt6WdgNndgf3E7Xc
- 作業ブランチ: work/1223-snu-page
- 対象issue: #822・#824

## 指示

【Claude作成】Claude Code 向け指示：SNU-29（最強戦の関連動画・前後の対局・対局前の出場者）を今の cloudflare に合わせ直してマージし、使わなくなった「メンバー限定」の札を片付ける

Chat-Ref: CHAT-1224-SNU-31

マージ: 承認済み（チャットで）。範囲は CHAT-1223-SNU-29 の成果物（最強戦の 4・6・7）。手順3の片付けは条件つき承認

貼る時機: CHAT-1224-SNU-30 のマージの後（0章で、cloudflare に `saikyo/rows.json` があることを確かめる。無ければ何もせず、そう報告して止まる）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の作業ブランチを用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-snu-page への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1223-snu-page を続けて使う（CHAT-1223-SNU-29 の成果物をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない。取り込む前に手順1を行う）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。続けて、貼る時機の前提（cloudflare に `saikyo/rows.json` があること）を確かめる。

## 目的

判断待ちで止めた CHAT-1223-SNU-29 の成果物を本番に入れる。その後に cloudflare で部品の内部名の付け替え（#614）と CHAT-1224-SNU-30 が入ったため、合わせ直してからマージする。

### 決定（2026-12-24、平野さん）

- CHAT-1223-SNU-29 をマージしてよい（11:59 に「マージ可 CHAT-1223-SNU-29」と伝えた）

### 前提（チャット側。平野さんの決定ではない）

- 11:59 の「マージ可」は、Code の側で動いた跡（コミット・ログ）が無い。合わせ直しが要るため、この指示で行う
- チャット側の判断: CHAT-1223-SNU-29 の仮置き2件と、ベスト8 が終わり決勝の結果がまだの間は全卓の出場者を出す形は、報告の推奨どおり今の形のままにする（平野さんには推奨を伝えてあり、別の指定は無い）
- チャット側の判断: 手順3の片付けは、CHAT-1224-SNU-30 の報告が「マージの後に別の指示で消す（#824 に残す）」とした分。重なっていた CHAT-1224-SRV-101 はマージ済み

## 手順

1. 合わせ直し
   - docs/notes/branch-operations.md「houou の内部名の付け替えより前に分かれたブランチを取り込むとき」のとおり、付け替えの台本を先に流してから `origin/cloudflare` を取り込む（#822 のコメントにも同じ手順がある）
   - 最強戦のページは、取り込んだ後の生成スクリプトで再生成したものを正とする。CHAT-1224-SNU-30 が入れた有料の鍵・`saikyo/rows.json` と、CHAT-1223-SNU-29 の3つ（関連動画・前後の対局・対局前の出場者）が、どちらも残っていることを確かめる
2. 確かめてからマージする
   - cloudflare との差分を種類に分けて件数を書く。見込みは CHAT-1223-SNU-29 のログと同じ（対局のページ225に前後の対局、関連動画が空だった卓のページ18）
   - 390px の明・暗で、対局のページ1つ・ファイナルの決勝の卓のページ1つを見て、鍵・前後の対局・関連動画が崩れずに並ぶことを確かめる
   - `docs/logs/CHAT-1223-SNU-29/` の画像を消し、マージする
   - CHAT-1223-SNU-29 のログの `## 報告` の状態を「完了 / 続き: CHAT-1224-SNU-31」に、「マージ」を結果に、「判断が必要なこと」のマージの可否を「なし（回答: マージ可）」に直す。採用1（トップの現最強位と直近の結果）が残るので #822 は開いたままにし、残りが1だけであることをコメントに書く
3. 使わなくなった「メンバー限定」の札を片付ける（手順2のマージの後、別のコミットで）
   - `.mj-members` 系の CSS・`scripts/lib/members.py`・docs/notes の「ラベルの色」の説明のうち、生成物・JS・スクリプトのどこからも使われていないものを消す。使われているものは残し、何が使っているかをログに書く
   - 見た目と生成物の HTML が変わらないことを確かめてからマージし、残りが無ければ #824 を閉じる

## 止まる条件

- 貼る時機の前提が満たされていない
- #822・#824 に、他セッションの着手中コメントがある
- 差分に、手順2の見込み（シートの変化は除く。あれば行を書く）で説明できないものがある
- 手順3で、生成物の HTML か見た目が変わる（手順3だけを外し、手順2までで終える）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-SNU-31.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8b65b25d）: https://github.com/retroeater/mj-logs/tree/main/guide/8b65b25d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/989bb792.md

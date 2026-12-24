# CHAT-1224-JWI-02

- 着手日時: 2026-12-25
- 対象issue: #788（関係: #787）
- ブランチ: work/1224-jwi-jpml
- 着手時HEAD: 34af0ad15f

## 指示

【Claude作成】Claude Code 向け指示：JPMLリーグ jpml/ の公開の準備を、仮のデータで先に済ませる

Chat-Ref: CHAT-1224-JWI-02

マージ: 条件つき承認

貼る時機: CHAT-1224-JWI-01 のマージの後

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-jwi-jpml を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-jwi-jpml の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-jwi-jpml を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
2月の公開（#788）で行う作業を減らす。第1期の成績が入ったら、反映と公開の切り替えだけで済む状態にする。

### 決定（2026-12-24、平野さん）
- JPMLリーグの公開準備を1月中に仮データで済ませる。AI 検索・メニュー・pro/ の欄まで先に作り、2月は成績を入れて公開するだけにする。AI 検索と pro/ の欄を「公開のとき（#788）に足す」とした docs/decisions/houou.md「2026-12-18（CHAT-1218-WRT-06）」の節の時期を置き換える
- 公開は第1期の成績が入ってから、メニューの位置は「女流桜花」と「WRC」の間（docs/decisions/houou.md「2026-12-18（CHAT-1218-WRT-04）」の節のまま）

### 前提（チャット側。平野さんの決定ではない）
- この指示では公開しない。noindex・メニュー・サイトマップ・`llms.txt`・`first_term`・行数の下限0 は、今のまま cloudflare に残す
- チャット側の判断: 本番に入れるのは、「JPML」シートが空の間は訪問者から見える所が何も変わらないコードだけ。メニューの項目は、手元で足して見え方を確かめ、変更の中身を #788 に書くところまでにする（未公開のページを入口に載せないため）
- チャット側の判断: 仮のデータは手元だけで使い、コミットしない。実在の選手の名前と作り物の JPMLリーグの成績を並べた画像・表を、ログ・issue・コミットに載せない（公開の mj-logs に写り、事実と取り違えられるため）。画像を残すなら名前を「選手A」などにする
- 仮のデータは、通過者が56人以上の場合（通過回数・通過率の全員表示）と、途中敗退・同点を含める

## 手順
1. 仮のデータで、jpml/ の全ページ（トップ・個人成績・ランキング9部門・順位変動）・AI 検索のデータ・pro/ の欄・メニューを手元で一通り作り、#788 の「公開のときにすること」と「変更」を順にリハーサルして、止まる所・崩れる所を洗い出して直す。390px と 1280px で見え方を確かめる。
2. AI 検索（大会の文脈・検索データの生成・Worker の大会・規定なしの注記）と pro/ の個別ページの欄を作る。シートが空の間は、生成物と Worker の答えが今と変わらないことを、前後の比べとテストで示す。行が入ったときの動きもテストに残す。
3. #788 の本文を、済んだ項目と、公開の日に残る項目（成績の反映の後に変える所と順番）が分かる形に直す。docs/notes/jpml-top.md・docs/notes/league-pages-compare.md の「公開のとき」の記述も合わせ、決定を docs/decisions に記録する。

## 止まる条件
- #788 が open でない、または別のセッションの着手中コメントがある
- 「JPML」シートに、もう成績の行が入っている
- シートが空の状態で、公開済みのページの HTML・JSON や AI 検索の答えに変化が出る
- 費用が増える変更（新しい API・Worker・D1 の追加など）が要ると分かった
- 未マージの work/ ブランチが、この指示で変える関数・節の同じ行を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後。重なる対象だけ外して進められるなら外し、外したものと理由を報告に書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-JWI-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 904b83cc）: https://github.com/retroeater/mj-logs/tree/main/guide/904b83cc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/57d5a12b.md

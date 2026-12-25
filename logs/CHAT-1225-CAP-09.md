# CHAT-1225-CAP-09

- 着手日時: 2026-12-25
- 対象issue: #654
- ブランチ: work/1225-cap-fix
- 着手時HEAD: 0a0c99025c

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の誤った答え3種類（期の取り違え・優勝者の抜け・内部の指示の文）を直す
Chat-Ref: CHAT-1225-CAP-09
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-cap-fix の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-cap-fix を使う（work/1225-cap・work/1225-cap-prev はマージ済みなので、その時点の origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1225-CAP-08 の確かめで見つかった、AI 検索の前からの誤りを直す（#654 の CHAT-1225-CAP-08 の完了のコメント）。

* 「第43期前期のA2リーグの首位は？」に、第42期の結果を第43期のものとして書くことがある
* 「第21期女流桜花の優勝者は？」で、決勝の4人だけを挙げて優勝者を書かないことがある（6回のうち4回）
* 選手の成績の答えに、内部の指示の言い回し（「lead に続ける文だけを書きます…」）が出たことがある（1回）

決定（2026-12-25、平野さん）

* 上の3つの誤りの直しを進める
* 案11（新しい・変わったページだけ文字の点検。採用は docs/decisions/features.md「2026-12-23（CHAT-1223-CAP-01、Claude API を使った改善案20個への回答）」）は、今は作らない。ページが大きく増えたときに、これまでの全ページの点検（#682・#767 の形）をもう一度行う

前提（チャット側。平野さんの決定ではない）

* 進行中の期の A1・A2 は、1つ前の期の結果で答えて注記を付ける決まり（docs/decisions/houou.md「2026-12-21（CHAT-1221-AIC-141）」）。この決まりは変えない。直すのは、答えの本文が期を取り違えること
* 第21期女流桜花の決勝の順位は、AI 検索のデータ（`workers/ask/data-ouka.json` の `finals`）に入っている。優勝者を書かないのは、データの不足ではなく文の書き方とみられる（要確認）
* 数字・名前・期のような事実は、Claude への指示を強めるより、プログラムが書くか確かめる形を先に考える
* 「第15期女流桜花で3位だったのは？」が答えられない件は、12/28 に入れる予定の CHAT-1224-CAP-04 の形で直る見込みなので、触らない

手順

1. 3つの誤りを再現し、原因を確かめて直す
   * 同じ形の問い（ほかの大会の「第N期の優勝者は？」、進行中の期の A1・A2 の順位・首位・昇級など）にも同じ誤りが無いかを見て、同じ原因のものはまとめて直す
   * 内部の指示の言い回しは、答えに出たら作り直す仕組み（`internalWords()`）が拾えなかった理由を確かめて直す
2. 確かめる
   * 直す前のコードで落ちるテストを、誤りごとに足す
   * 本物の Claude で、上の2つの問いと同じ形の問いを合わせて10問ほど、5回ずつ試す
   * 点検の100問（`research-candidates.yml` の種別 V、docs/notes/ask-worker.md「答えの点検」）を1回流し、前の結果と比べる
   * 使う Claude API の費用は合計 $1.5 まで
3. 記録とマージ
   * docs/notes/ask-worker.md と docs/decisions（この直しは houou.md、案11 の決定は features.md）に書く
   * マージの後、本番で上の2つの問いと「佐々木寿人の成績は？」を送って確かめ、ログに書く（UA に `mj-internal` を含める）。#654 に、直した日をコメントする

止まる条件

* 実装へ進む条件: 3つのうち、再現できるか、コードから原因を説明できたものだけ直す。どちらもできないものは直さず、試したことを報告に書く
* 直した後の試しで、期の取り違え・優勝者の抜け・内部の言い回しが1回でも出る（原因を直して試し直してよい。費用の上限の中で直らなければ止まる）
* 点検で、直しが原因で悪くなった問いがある（答えの文が前と同じで判定だけ変わったもの・もう一度聞くと戻るものは除き、理由をログに書く）
* 正しい答えが、新しい確かめによって落とされるか「答えられません」に変わる
* 新しい Secret・依存、または1回の問いで Claude を呼ぶ回数の上限を増やすことが要る
* 費用が合計 $1.5 を超える見込み、API の支出の上限・クレジットの不足・認証で失敗した（別のキーを使わずに止まる）
* 未マージの work/ ブランチ（work/1224-cap を含む）が `workers/ask/src` の同じ行・関数を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後）
* 同じ目的の open issue、または #654 に他セッションの未完了の着手中コメントがある
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-CAP-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 03d8ec13）: https://github.com/retroeater/mj-logs/tree/main/guide/03d8ec13

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9cd44950.md

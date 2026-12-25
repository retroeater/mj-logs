# CHAT-1225-CAP-08

- 着手日時: 2026-12-25
- 対象issue: #654
- ブランチ: work/1225-cap-prev
- 着手時HEAD: bd35aa3c3a

## 指示

【Claude作成】Claude Code 向け指示：AI 検索で、直前の答えの選手を次の問いに引き継ぐ
Chat-Ref: CHAT-1225-CAP-08
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-cap-prev の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-cap-prev を使う（work/1225-cap はマージ済みなので、その時点の origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
AI 検索は1問ごとに独立していて、「白鳥翔の鳳凰戦の成績は？」の後に「最強戦は？」と聞いても、白鳥翔の話とは伝わらない。直前の答えが1人の選手についてのとき、次の問いにその選手を引き継ぐ。
決定（2026-12-25、平野さん）

* 案10（AI 検索で直前の問いを引き継ぐ。採用は docs/decisions/features.md「2026-12-23（CHAT-1223-CAP-01、Claude API を使った改善案20個への回答）」）で引き継ぐのは、選手だけにする。直前の答えが1人の選手についてで、次の問いに選手名が無いときに引き継ぐ。大会と期は引き継がない

前提（チャット側。平野さんの決定ではない）

* 引き継ぐのは直前の1問の答えの選手だけ。直前の答えが1人の選手についてでなければ、引き継がない。引き継いで答えた後は、その答えの選手がまた次に渡る
* 覚えるのは開いている画面の中だけにする。ページを移る・読み直すと消え、端末にもサーバーにも保存しない
* 連盟プロの個別ページで、ページの選手と直前の答えの選手が違うときは、直前の答えの選手を使う
* 引き継いだときは、誰について答えたかが答えの文で分かるようにする。答えられなかったときも同じ。新しい表示の部品は足さない
* 似た仕組みに、個別ページの選手を渡す `player` がある（docs/notes/ask-worker.md「ページの選手」）。指示の文は「ページの選手」用なので、そのままでは合わない
* 「最強戦は？」のような大会名だけの問いは、今は Claude を呼ぶ前にプログラムが案内を返す。引き継ぎがあるときは、その選手の成績の問いとして扱う
* 週次の判定（docs/notes/ask-worker.md「先週の質問の判定」）は問いと答えだけを見るので、引き継いだことが記録から分からないと、正しい答えを誤りと判定するおそれがある
* 画面（`assets/top_ask.js`）は TOP 系列、Worker は AIC 系列の受け持ちだが、両方がそろって初めて動くので、この指示でまとめて変える

手順

1. 画面と Worker を変える
   * 画面が直前の答えの選手を次の要求に付け、Worker が名簿で確かめてから使う。名簿に無い値は無視する
   * 選手について聞いていない問い（期の結果・ランキング・条件で選手を探す問いなど）には使わない
   * 引き継いだ選手が記録（D1 とブック）から分かるようにし、週次の判定にも渡す。D1 の表とブックの列は増やさない
2. 確かめる
   * 引き継ぎの無い要求は、Claude に送る中身と答えが今と同じであることをテストで確かめる
   * 2問続きの組を15組ほど作り（大会名だけ・「決勝は？」・「次の対局は？」・「段位は？」・別の選手名を書いた2問目・選手と関係の無い2問目 を含める）、本物の Claude で3回ずつ試す
   * 点検の100問（`scripts/ask_audit_questions.json`）に、関係の無い選手を引き継ぎとして付けて1回流し、選手名のある問いと選手と関係の無い問いで、答えがその選手に引きずられないかを見る
   * 使う Claude API の費用は合計 $1.5 まで
   * 画面は、2問続けて聞く流れ・次の問いの行を押す流れ・ページを移った後に消えることをブラウザで確かめる
3. 記録とマージ
   * docs/notes/ask-worker.md と docs/decisions/houou.md に書く
   * マージの後、本番で2問続きの組を3つ試し、ログに書く（UA に `mj-internal` を含める）。#654 に、引き継ぎが入ったことと、`assets/top_ask.js` を変えたこと（TOP 系列への知らせ）をコメントする

止まる条件

* 実装へ進む条件: 新しい Secret・依存・D1 の表の変更・Claude の呼び出しの回数を増やすことが要らないと、手順1の前に分かった。要るなら、作らずに報告して止まる
* 選手名を書いた問い、または選手と関係の無い問いの答えが、引き継いだ選手に引きずられる（同じ問いで3回のうち2回以上。1回だけのものはログに書く）
* 引き継ぎの無い要求の答えか、Claude に送る中身が変わる
* 答えの文のほかに、画面の見た目（部品・配置・色）を変えないと作れない
* 費用が合計 $1.5 を超える見込み、API の支出の上限・クレジットの不足・認証で失敗した（別のキーを使わずに止まる）
* 未マージの work/ ブランチが `workers/ask/src`・`assets/top_ask.js`・`assets/nav.js` の同じ行・関数を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後）
* 同じ目的の open issue、または #654 に他セッションの未完了の着手中コメントがある
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-CAP-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 365cc33f）: https://github.com/retroeater/mj-logs/tree/main/guide/365cc33f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9cd44950.md

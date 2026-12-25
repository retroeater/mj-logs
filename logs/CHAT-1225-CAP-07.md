# CHAT-1225-CAP-07

- 着手日時: 2026-12-25
- 対象issue: #654
- ブランチ: work/1225-cap
- 着手時HEAD: 26f297edbd

## 指示

【Claude作成】Claude Code 向け指示：AI 検索で、段位・所属・入会期・性別・出身地の条件から選手を探せるようにする
Chat-Ref: CHAT-1225-CAP-07
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-cap の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-cap を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
AI 検索で「関西本部の九段は？」「女性の八段は何人？」のように、選手の条件を組み合わせて聞けるようにする。今は誕生日か出身地のどちらか1つで聞いたときだけ、人数と連盟プロの一覧（pro/）の絞り込みへの案内を答える。
決定（2026-12-25、平野さん）

* 案9（AI 検索で条件から選手を探す。採用は docs/decisions/features.md「2026-12-23（CHAT-1223-CAP-01、Claude API を使った改善案20個への回答）」）の答え方は、人数と、条件で絞り込んだ連盟プロの一覧へのリンクにする。氏名は答えに並べない（docs/decisions/houou.md「2026-12-14（CHAT-1214-AIC-125）」の (1) と同じ形）

前提（チャット側。平野さんの決定ではない）

* 条件にするのは、段位・所属・入会期・性別・出身地。1つでも、2つ以上の組み合わせでもよい。鳳凰戦・女流桜花のリーグを組み合わせる問いは、今回は入れない（平野さんに伝えた案）
* 「九段のプロは誰？」を今のままにするとした 2026-12-24 の決定（docs/decisions/houou.md「2026-12-24（CHAT-1224-CAP-05…）」）は、紹介の行を出す直しの範囲を決めたもの。この指示で、この形の問いにも人数と一覧で答えるようになる
* 当てる問いの例: 「九段のプロは誰？」「関西本部の九段は？」「女性の八段は何人？」「北海道出身の五段は？」「30期生で東京本部の女流プロは？」
* 当てない問いの例（今の答えのまま）: 「23期生のプロは？」（入会期だけの問い。今の一覧の答えがある）「北海道出身のプロは？」（出身地だけ。今の答えがある）「荒正義の段位は？」「A1リーグの九段は？」「23期生で鳳凰位になった人は？」「女流桜花の優勝者は？」「女流プロで一番タイトルを獲ってるのは誰？」
* 答えはプログラムが作り、Claude は呼ばない（誕生日・出身地の答えと同じ仕組み。docs/notes/ask-worker.md「プログラムが答える問い」）
* `workers/ask/data-profile.json` に性別は無い。連盟プロの一覧の絞り込みには性別がある
* 出身地の登録が無い選手が多い。出身地を条件に含む答えには、今の答えと同じく「出身地の登録がある選手のうち」と書く

手順

1. 条件の読み取りと答えを作る
   * 問いから条件を読み、残りが人を聞く語だけのときに当てる。読めない語が残る問いは今までの流れに回す
   * 答えは、条件を日本語で言い直した文と人数、絞り込んだ一覧へのリンク1つ。0名ならリンクを付けず、いないことを書く
   * 性別は、連盟プロの一覧と同じ元の値を `data-profile.json` に足す
2. 確かめる
   * 当てる問い・当てない問い・0名の問いのテストを足す
   * 答えの人数と、リンクを開いた連盟プロの一覧に出る人数が一致することを、段位×所属×性別の全部の組み合わせと、入会期・出身地を含む組み合わせで確かめる
   * 点検の100問（`scripts/ask_audit_questions.json`）と当てない問いを、同じ応答を返す作り物の Claude で直す前後のコードに通し、答えが変わる問いを全部挙げる。Claude API を使う点検は回さなくてよい
3. 記録とマージ
   * docs/notes/ask-worker.md と docs/decisions/houou.md に書く
   * マージの後、本番に当てる問いの例5つを送り、答えの人数とリンク先を確かめてログに書く（UA に `mj-internal` を含める）。#654 に、この日から条件の問いの答え方が変わることをコメントする

止まる条件

* 実装へ進む条件: 手順1の前に、連盟プロの一覧の URL が、条件を2つ以上重ねた絞り込みで開けることと、値の書き方（所属・段位・入会期・性別・出身地）が `data-profile.json` の値から作れることを確かめた。食い違えば、作らずに報告して止まる
* 人数が一覧と一致しない組み合わせが残る
* 当てない問いの答えが変わる。点検の100問で、条件で選手を探す問いでないものの答えが変わる
* 性別を足したことで、`data-profile.json` と本番の `mj-ask` のほかの生成物・公開ページが変わる（毎日のデータの更新で変わる分は除き、ログに書く）
* 新しい Secret・ワークフロー・依存・Claude の呼び出しが要る
* 未マージの work/ ブランチが `workers/ask/src`・`scripts/generate_pro_pages.py` の同じ行・関数を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後）
* 同じ目的の open issue、または #654 に他セッションの未完了の着手中コメントがある
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-CAP-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 365cc33f）: https://github.com/retroeater/mj-logs/tree/main/guide/365cc33f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/26f297ed.md

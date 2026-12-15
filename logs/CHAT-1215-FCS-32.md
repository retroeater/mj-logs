# CHAT-1215-FCS-32

- 着手日時: 2026-12-15（JST）
- 対象issue: #758
- ブランチ: work/1215-fcs-tap

## 指示

【Claude作成】Claude Code 向け指示：work/1215-fcs-tap（行全体のリンクの直し）の言い方をそろえてマージする（#758） Chat-Ref: CHAT-1215-FCS-32 マージ: 承認済み（チャットで。この指示文を貼ることが承認。2026-12-15、平野さんが iPhone の実機でプレビューを確かめた） 貼る時機: いつでも（本番の不具合の直しなので早めに） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1215-fcs-tap を続けて使う（CHAT-1215-FCS-31 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1215-FCS-31 の判断待ちへの答え。平野さんが iPhone の実機でプレビューを確かめたので、原因の言い方をそろえる小さな直しを足して cloudflare にマージする。
決定（2026-12-15、平野さん）

* FCS-31 のプレビューを iPhone 12 mini（iOS 26.6.1）の Safari で確かめ、問題なし（操作1〜5: 選手を探す・節の送り・題名のボタンで個別ページへ移らない／行の順位・名前・右端で自分の行の個別ページへ移る／表の角・横のずれ／C2 でも同じ）。マージしてよい
* 不具合を再現した端末は iPhone 12 mini（iOS 26.6.1、機種番号 MG8R3LL/A）の Safari（2026-12-15 13:58 の画面収録）。新しい iOS でも起きるので、「古い iOS の Safari で起きる」という言い方はやめる。平野さんはこの端末を確かめ用に更新しないでおく

前提（チャット側。平野さんの決定ではない）

* 言い方の直し（FCS-31 の自己レビューの軽微な指摘）: `scripts/tests/test_pro_row_link.py` の docstring・style.css の pro/ の節のコメント・docs/notes/pro-pages.md・docs/notes/design.md「行全体のリンク（表）」・docs/decisions の PRP-145 の前提の書き方の「古い iOS の Safari／古い WebKit」を、「iOS の Safari（2026-12-15 に iPhone 12 mini・iOS 26.6.1 で再現。`tr` を基準にしない条件は分かっていない）」の趣旨にそろえる。docs/decisions の過去の節は書き換えず、この指示の節に「訂正」として書く
* `test_table_row_link.py` の `簡略化:` の行に、見逃しうる形（`display: table-row` と `position` が別の規則にある場合・セレクタの括弧の中のカンマ）を書き足す（検査の中身は変えない）
* push 済みの履歴（本文の無いコミット・ログが混ざったコミット）は書き換えない
* CSS だけの変更で生成物の作り直しは無い（FCS-31 の報告）

手順

1. CHAT-1215-FCS-31 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1215-FCS-32` を足す。#758 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 上の言い方の直しをし、docs/decisions/houou.md の FCS-31 の節に上の決定と訂正を足す。origin/cloudflare を取り込み、テストと公開対象の検査（check）を回し、止まる条件に当たらなければ cloudflare にマージする
3. 本番で、FCS-31 の確かめ方（Playwright で `tr` を static にして `elementFromPoint`）で昇降級予測の検索欄などの点が `INPUT` などのままであること、行の左・中・右が自分の行のリンクであることを 360px・1280px で確かめ、#758 に結果をコメントする（#758 は閉じない）

止まる条件

* #758 が Open でない、または他のセッションの着手中のコメントがある
* テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
* 差分が、FCS-31 の直しと上の言い方の直し（コメント・docstring・docs）のほかに及ぶ
* マージの後に本番で、検索欄などの点がリンクになっている（cloudflare を戻す変更はせず、直ちに報告する）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA、本番で確かめたことを書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-32.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- Chat-Ref の重複: `git log --all --grep CHAT-1215-FCS-32` で該当なし
- 0章ゲート: 指示文の最後の行が「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、この「指示」欄の末尾と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: work/1215-fcs-tap はリモートにあり、ローカルと同じ 7d1ae6e783。`merge-base --is-ancestor origin/cloudflare HEAD` は偽（後で merge で取り込む）
- #758: Open。他セッションの着手中コメントなし（直近は自分の FCS-31 の結果 7724632697）。着手中コメント 7724926813

### 1・2. 言い方の直しと取り込み

- CHAT-1215-FCS-31 のログの `## 報告` の状態を「判断待ち / 続き: CHAT-1215-FCS-32」にした
- 「古い iOS／古い WebKit」と「版は未確認」の洗い出し（docs/logs・assets/vendor・style.min.css を除く *.md・*.py・*.css・*.js）: style.css の pro/ の節（5064 行目付近）と昇降級予測の節、scripts/tests/test_pro_row_link.py・test_table_row_link.py の docstring、docs/notes/design.md「行全体のリンク（表）」。docs/notes/pro-pages.md は FCS-31 で design.md への参照に変えてあり該当なし。docs/decisions/pros.md の PRP-145 の節にも「古い」の書き方は無い
- 上のすべてを「iOS の Safari(2026-12-15 に iPhone 12 mini・iOS 26.6.1 で再現。tr を基準にしない条件は分かっていない)」にそろえた（39cc47957e・368e9d0905）。実機で再現し直ったので、「と推定」「iOS の実機では確かめていない」「iOS の実機では未確認の推定」も外した（design.md は「どちらも基準をセルに移して iPhone の実機で直った」）
- `test_table_row_link.py` の `簡略化:` の行に「括弧の中の結合子とカンマ・display: table-row と position が別の規則にある形」を足した（検査の中身は変えていない）
- docs/decisions/houou.md の FCS-31 の節に FCS-32 の決定・訂正・チャット側の前提を足した
- origin/cloudflare を merge で取り込んだ（衝突なし。入ったのは docs/decisions/site-review.md と docs/logs/CHAT-1215-ITJ-07.md）
- cloudflare との差（`git diff --stat origin/cloudflare...HEAD`）: docs/decisions/houou.md・docs/logs の2本・docs/notes/design.md・docs/notes/pro-pages.md・scripts/tests の2本・style.css・style.min.css。style.min.css の差は FCS-31 の昇降級予測の 5 規則だけ（コメントの直しは min に出ない）。止まる条件の「ほかに及ぶ」には当たらない
- 取り込み後のテスト: Python OK（skipped 1）、JS 228 件 pass。`build_style_min.py` で style.min.css に差が出ない

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5bf390d8）: https://github.com/retroeater/mj-logs/tree/main/guide/5bf390d8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md

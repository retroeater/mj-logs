# CHAT-1208-TOP-49

- 着手日時: 2026-12-08
- 対象issue: #726・#707・#101
- ブランチ: work/1208-top
- 着手時HEAD: 9fbb493b0f

## 指示

【Claude作成】Claude Code 向け指示：log/ の AI 検索の選手名の候補を「ログ」に投稿のあるプロだけにし、選ぶと log/ の投稿者の絞り込みにする（#726・#707・#101） Chat-Ref: CHAT-1208-TOP-49 マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く） 貼る時機: CHAT-1208-TOP-48 の判断待ちの後（TOP-48 と同じセッションの続きで可） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-top への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1208-top を続けて使う（TOP-48 の成果物に足すため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページの衝突は取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。 CHAT-1208-TOP-48 のログの `## 報告` の状態が「判断待ち」であることを確かめ（違えば何もせず止まる）、その状態の末尾に `/ 続き: CHAT-1208-TOP-49` を足し、「判断が必要なこと」の2つ目（log/ の候補）を下の決定への回答済みに直す。

目的
log/ の AI 検索の欄で入力中に出る連盟プロの選手名の候補（#707）を、log/ 向けにする。来訪者が投稿者の名前を打ったときに pro/ へ移ってしまわず、log/ の投稿者の絞り込みになるようにする。
決定（2026-12-08、平野さん。TOP 系列のチャットで、問いを分けて聞いた）

* log/ でも候補は消さない
* log/ の候補には、「ログ」に投稿のあるプロだけを出す（今は2名）
* log/ で候補を選んだときは pro/ の個別ページへ移らず、log/ の投稿者の絞り込みの条件にする
* 直したらプレビューで止める。マージは TOP-48 と一緒に、プレビューを見てから別に聞く

前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

* log/ には投稿者で絞る仕組みがすでにある: `assets/log.js` の15行目付近 `{ type: 'name', param: 'name', kind: '投稿者' }`、236行目付近で URL の `URLSearchParams` を読む（`/log/?name=<投稿者>` で投稿者のタグが付く見込み）。LOG 系列の担当のファイルなので、`assets/log.js` は変えずにこの仕組みを使う（候補を選んだら `/log/?name=<投稿者>` へ移る、など）。同じページの中でタグを付ける形のほうがよいときは、log.js を変えずにできる範囲で選び、ログに書く
* 「ログ」に投稿のあるプロの判定: log/ のデータの投稿者の一覧（`data.people` など、log/ の生成物）と、候補の元（`pro/search.json`）を名前で当てる見込み。当て方・データの読み方は既存の形に合わせ、件数（今の2名の見込み）をログに書く。選手名の一覧はログに書かず件数だけにする
* 候補の部品・照合（`assets/search_match.js`・`assets/nav.js` の候補）は今のまま使い、log/ のときだけ元の一覧と選んだときの動きを変える。log/ の判定は TOP-48 で足した `askContext()` の `log` を使う
* 候補を選ばずに送ったときは、今までどおり log/ の問い（`context: "log"`）として AI に聞く
* Worker（`workers/ask/`）・LOG 系列の担当のファイル（`assets/log.js`・`scripts/generate_log_pages.py`・log/ 配下）は変えない

手順

1. 上の前提を実物で確かめ、`## 経過` に書く（`/log/?name=` で絞れるか、投稿者の一覧の元、当たったプロの件数、未マージの work/ ブランチで `assets/nav.js` の候補の箇所を変えているもの）
2. 直し、検査を足す（log/ では候補が「ログ」に投稿のあるプロだけ・選ぶと log/ の投稿者の絞り込みになる・ほかのページの候補と動きは今のまま）。修正前のコードでは新しい検査が落ちることを先に確かめる。上の決定を `docs/decisions/top.md` に足す
3. 自己レビュー（docs/notes/self-review.md）。画面の確かめ: ブランチ名の別名 URL の `/log/` で AI 検索の欄を開き、投稿のあるプロの名前の一部を打って候補が出ること・選ぶと log/ が投稿者で絞られること・投稿の無いプロは候補に出ないこと。`/houou/`・`/pro/` の候補と動きが今のままであること。390px と 1280px。cloudflare との差分の一覧をログに書いて止まる

止まる条件

* `/log/?name=` で投稿者を絞れない、または絞るのに LOG 系列の担当のファイルを変える必要がある（書いて止まる）
* Worker（`workers/ask/`）を変える必要が出た
* 未マージの work/ ブランチが `assets/nav.js` の候補の箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-TOP-49.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1208-top
- ログ: https://github.com/retroeater/mj/blob/work/1208-top/docs/logs/CHAT-1208-TOP-49.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-top
- 確認用URL: なし
- マージ: 未
- issue: #726・#707・#101
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 33916ecc）: https://github.com/retroeater/mj-logs/tree/main/guide/33916ecc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/33916ecc/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

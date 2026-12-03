# CHAT-1203-TRP-05

- 着手日時: 2026-12-04
- 対象issue: #706
- ブランチ: work/1203-trp
- 着手時HEAD: b1d5bd23a

## 指示

【Claude作成】Claude Code 向け指示：title/・live/ の検索欄の自前の ✕ が iPhone の幅で見えない件を直し、プレビューで止まる（#706 の続き）
Chat-Ref: CHAT-1203-TRP-05
マージ: 判断待ちで止まる
貼る時機: CHAT-1203-TRP-04 の判断待ちの後（済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1203-trp を続けて使う（TRP-04 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成物と docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
TRP-04 のプレビューを平野さんが iPhone の Safari で見たところ、title/ の検索欄に「山田」と入れても自前の ✕ が出なかった（スクリーンショットで確認。saikyo/vs/ の左の欄には ✕ が出ていた）。iPhone の幅でも ✕ が欄の中に見えるように直し、プレビューで止まる。

### 決定（2026-12-03〜04、平野さん）
- TRP-04 の決定（books/ を除く7ページを `.mj-houou-clear` の自前の ✕ にそろえる・ブラウザの ✕ は消す・マージはプレビューを見てから）は変えない
- 平野さんの iPhone での確認: saikyo/vs/ は ✕ が出て問題なし。title/ は ✕ が出ない

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-04 に PC の Chrome（広い幅）で b6d4d8758 以降のプレビューを読んだ: title/ の `#title_filter_clear`（`.mj-houou-clear`）は `position: static` のまま input の後ろに並び（input の右端 972px・ボタンの左端 976px）、PC の幅では枠の中に見えた。`.mj-houou-clear` に位置を決める規則は `.mj-video-filter-search` と `.mj-saikyo-n-vs-card` の下にしか無く、title/・live/ の欄（`mj-saikyo-n-search-input` の親）には無い。live/ も同じく `position: static`。狭い幅では input が幅いっぱいを取り、ボタンが枠の外へ押し出されるか隠れていると見られる（要確認。原因は Code が実物で確かめる）
- TRP-04 で Code が確かめたのは Chromium と iPhone 13 のエミュレーション。今回は、エミュレーションの画面写真でも ✕ が見えることを確かめる（要素があること・display だけでなく、枠の中の位置と、ほかの要素に隠れていないこと〈`elementFromPoint`〉）
- 2026-12-03 の PRP 系列の伝言: TRP-01 で `title/search.json` の `p` の行が4つの値になり、`scripts/generate_ask_data.py` が落ちる不具合がある。直しは PRP 系列の CHAT-1204-PRP-55 が行う。今回はこのファイルに触らない

## 手順
1. TRP-04 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1203-TRP-05` を足す。原因を確かめて `## 経過` に書く。対象7ページ（title/・live/・wayhome/・mtsuku/・study/・exam/・saikyo/vs/）それぞれで、幅 360px・390px（iPhone のエミュレーション）と PC 幅で、文字を入れたときの ✕ の位置（欄の枠との関係）と `elementFromPoint` の結果を表にする
2. ✕ が欄の枠の中に見えない所を直す（title/・live/ の欄の構造に合った位置の規則を足す。ほかのページの見た目は変えない）。テストを回し、docs/notes/self-review.md のとおりレビューする（TRP-04 の 0b63ac33c を含む）。push してプレビューを用意し、手順1の表を直した後の版でもう一度作る。title/ で ✕ を押した後に「最近見た選手」が出ること、books/ が変わっていないことも書く
3. TRP-04 で直した docs に、今回の原因と直し方が要るなら足す（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる）。#706 に着手中のコメント（本文・状態・ラベルは変えない）

## 止まる条件
- 原因が上の前提と違い、直すのに TRP-04 の決定を変える必要がある
- 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分（TRP-04 からの増分）が、対象7ページの検索欄の HTML（生成スクリプトとテンプレート）・CSS・JS、テスト、生成物の対象ページ（読み込みの版の値だけが変わるほかのページは許す）、TRP-04 で直した docs、ログの範囲を超える。books/ の見た目や動きが変わる差分が出たら止まる。`scripts/generate_ask_data.py` は変えない
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない）
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-TRP-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1203-TRP-05` のコミットはどのブランチにも無い。`TRP` は TRP-01〜04 と同じ系列
- 作業ブランチ: ローカル・リモートとも `work/1203-trp` が b1d5bd23a で一致（未マージ）。origin/cloudflare は祖先でなく、260コミット進んでいる（取り込む）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- 手順1: TRP-04 のログの状態に `/ 続き: CHAT-1203-TRP-05` を足した（このログ先行の push に同梱）

## 報告

- 状態: 対応中
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1203-TRP-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: なし
- マージ: 未
- issue: #706
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a8f31210）: https://github.com/retroeater/mj-logs/tree/main/guide/a8f31210

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9a6ee9ac.md

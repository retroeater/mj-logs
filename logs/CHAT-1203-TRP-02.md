# CHAT-1203-TRP-02

- 着手日時: 2026-12-03
- 対象issue: #236
- ブランチ: work/1203-trp
- 着手時HEAD: 31dce9b50

## 指示

【Claude作成】Claude Code 向け指示：title/ の「最近見た選手」に node の検査を足し、キー操作を最強戦にそろえて、プレビューで止まる Chat-Ref: CHAT-1203-TRP-02 マージ: 判断待ちで止まる 貼る時機: CHAT-1203-TRP-01 の判断待ちの後（済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1203-trp を続けて使う（TRP-01 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1203-TRP-01（判断待ち）の「判断が必要なこと」への平野さんの回答を反映する。履歴の動きを node から確かめる検査を足し、キー操作を最強戦の「最近見た選手」にそろえて、プレビューまで作って止まる。
決定（2026-12-03、平野さん）

* 「最近見た選手」の名前を押したときも、その選手を履歴の先頭へ移す（今のまま）。TRP-01 の決定「写真カードを開き、期の一覧を出したときだけ」は「写真カードを開いたとき、または最近見た選手から開いたとき」と読む
* 履歴の行が `search.json` を読み終えてから入り、下の写真カードが後からずれるのは受け入れる（今のまま。場所を先に空けない）
* 履歴の分岐（重複・別名・上限・自動の展開で入れない）を node から確かめる検査を足す。そのために `assets/title.js` の形を変えてよい
* キー操作は最強戦の「最近見た選手」にそろえる（矢印キーで選ぶ・Delete で消すなど、最強戦にある操作）
* 行の右端は出場した最後の年（「2026年」の形）のまま（最強戦の「2025年度」にはそろえない）
* マージはプレビューを見てから決める

前提（チャット側。平野さんの決定ではない）

* チャット側が 2026-12-03 に作業ブランチの別名のプレビュー（769306f4d）を PC の Chrome で見た: 写真カードを開くと履歴に入り、1人に絞れて自動で開いたときは入らない。履歴の名前を押すとその名前で検索し写真カードと期の一覧が開く。今の検索データに無い名前は出ない。崩れは見ていない（360px 幅・明るい配色・実機は見ていない）
* 最強戦のキー操作の作り（`assets/saikyo.js` の該当の関数と行番号、検索欄を候補の部品〈combobox など〉にしているか）は Code が実物で確かめる（要確認）。title/ の検索欄にそのまま写せない所は、合わせ方と理由をログに書く
* node の検査の置き場所・回し方は既存のテスト（最強戦・league.js の JS の検査があればそれ）に合わせる（要確認）
* 769306f4d は TRP-01 でレビューを受けていない。今回の変更とまとめてレビューする

手順

1. TRP-01 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1203-TRP-02` を足す。確かめて `## 経過` に書く（食い違えば止まる）: 上の前提の各項／`git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変えるファイルの同じ関数・節を変えていないか
2. 決定のとおり作る（検査を足し、キー操作をそろえる）。テストを回し、docs/notes/self-review.md のとおりレビューする（769306f4d を含む）。作業ブランチに push してプレビューを用意し、キー操作（矢印キー・Enter・Delete・Esc・Tab）と、TRP-01 で確かめた端のデータの見え方が変わっていないことを `## 経過` に書く
3. docs を直す: docs/notes/title-pages.md「検索」の今回の節と、docs/decisions/title.md の TRP-01 の節に続けて上の決定を足す（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる。同じ趣旨の記述は置き換え・拡張してよい）。#236 に着手中のコメント（本文・状態・ラベルは変えない）

止まる条件

* 手順1の前提が実物と食い違う、#236 が Closed、他セッションの着手中コメントがある
* 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 差分（TRP-01 からの増分）が次の範囲を超える: `assets/title.js`、title/ の CSS、title/ を生成するスクリプト、テストとテストを回す設定、生成物の title/ のページ、docs/notes/title-pages.md、docs/decisions/title.md、ログ。生成物の差分は、入口の検索の部品と title/ の JS・CSS の読み込みの版の値で説明できるものだけ（ほかのページ・シートの変化による差分が出たら一覧を書いて止まる）。`assets/league.js`・`assets/saikyo.js`・docs/new-page-checklist.md は変えない
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-TRP-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1203-TRP-02` のコミットはどのブランチにも無い。CLAUDE.md は TRP-01 の着手時から変わっていない（`HEAD..origin/cloudflare -- CLAUDE.md` が0件）。識別子 TRP は TRP-01 で使ったもの（続き）
- 作業ブランチ: ローカル・リモートとも `work/1203-trp` が 31dce9b50 で一致。`git merge-base --is-ancestor origin/cloudflare HEAD` は真（origin/cloudflare 00c214b7e は TRP-01 の着手時から進んでいない）ので取り込みなし
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない（指示文は改行が詰まった1段落で貼られた。そのまま写した）
- 0. 「指示」欄の末尾は指示文の最後の行と一致

## 報告

- 状態: 対応中
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1203-TRP-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: なし
- マージ: 未
- issue: #236
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8e17f69e）: https://github.com/retroeater/mj-logs/tree/main/guide/8e17f69e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00c214b7.md

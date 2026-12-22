# CHAT-1222-SRV-85

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-404（CHAT-1222-SRV-84 の続き）
- 着手時HEAD: a71b2baa0d

## 指示

【Claude作成】Claude Code 向け指示：work/1222-srv-404（CHAT-1222-SRV-84、404 のページの「もしかして」と入口4つ）を cloudflare にマージする

Chat-Ref: CHAT-1222-SRV-85

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1222-srv-404 を続けて使う（CHAT-1222-SRV-84 の判断待ちの作業をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1222-SRV-84 の 404 のページ（「もしかして」〈P1〉と、よく使う入口4つ〈P3〉、docs の2か所）を本番に入れる。

### 決定（2026-12-22、平野さん）
- SRV-84 の「判断が必要なこと」の1つ目（「近く」の候補を確かめる HEAD の空振りが、P4 の 404 の件数に入る件）: (a) このままにし、数える側で HEAD を除く（`clientRequestHTTPMethodName`）。数える側（RDR・ANL）には、チャット側から伝言で知らせる
- 2つ目（「近く」の候補をパスのまま見せる件）: このままでよい（行き先のページの名前は読みに行かない）
- iPhone の Safari で SRV-84 のプレビューの5つの URL（選手・大会・`.html` の付け忘れ・上の階層・候補が出ない形）を開き、見え方を確かめた
- work/1222-srv-404 を cloudflare にマージする

### 前提（チャット側。平野さんの決定ではない）
- SRV-84 の差分は `404.html`・`404.js`（根）・`scripts/tests/js/not_found.test.js`・docs（ログ・docs/notes/title-pages.md・docs/notes/redirects.md の「404 のページ」の節）だけ（SRV-84 の報告。要確認）。`_headers`・style.css・`assets/suggest.js` は変えていない
- `404.js` は根に置く手書きの JS で、check-assets は最上位の `*.js` を許す（SRV-84 の経過）。マージの前に、作業ブランチで check-assets を流して通ることを確かめる（SRV-82 で `favicon.svg` が許可リストに無く落ちた例があるため）
- 本番の Web Analytics のビーコンと `404.js` が並んで動くかは、SRV-84 で未確認（その環境からビーコンのホストに届かなかった）。本番で 404 の URL を開き、`404.js` の読み込みと、コンソールに CSP の違反が出ないかを確かめる

## 手順
1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1222-SRV-84 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1222-SRV-85` を足す。work/1222-srv-404 の SRV-84 の報告の後のコミットがログだけかを確かめる
2. origin/cloudflare を merge で取り込み、テスト（Python・JS）を流し、作業ブランチで check-assets を手動実行して通ることを確かめる（run の番号を書く）。上の「決定」を docs/decisions/site-review.md に記録する
3. cloudflare へマージする（docs/notes/branch-operations.md「マージするとき」）。本番で、SRV-84 の5つの URL の形をそれぞれ1つ開き、HTTP の状態が 404 のままで、候補と入口4つが SRV-84 のプレビューと同じに出ること、`404.js` が読み込まれ、CSP の違反がコンソールに出ないことを確かめる。#734 に結果をコメントする（閉じない）

## 止まる条件
- #734 が閉じている、他セッションの着手中コメントがある
- work/1222-srv-404 に、SRV-84 の報告の後にログのほかのコミットがある
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 取り込んだ後の差分に、上の前提の範囲のほかの変更がある
- check-assets が通らない（ワークフローは変えずに止まる）
- テストが通らない
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- 本番で、404 のページが 404 以外の状態で返る、または CSP の違反が出る（cloudflare を戻さず、見たものを書いて止まる）
- 本番の反映が 15 分たっても古いままなら、判断待ちにせず「未確認の項目」に書いて完了にする

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-85.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。#734 は open、他セッションの着手中コメントなし（最後は SRV-84 の判断待ち）。指示欄の末尾は指示文の最後の行と一致。雛形の行は揃っている。work/1222-srv-404 のリモートの先頭は SRV-84 の報告のコミット a71b2baa0d で、その後のコミットは無い
- 貼られた指示文は先頭に `document:` の1行があった（貼り付けで付いたものとみなし、指示欄には入れていない）。指示文の中に `## 目的` などの見出しがあるため、ログの節を書き換えるときは最後の `## 報告` を相手にする

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d0c8ed85）: https://github.com/retroeater/mj-logs/tree/main/guide/d0c8ed85

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0c8ed85/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/58527901.md

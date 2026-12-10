# CHAT-1210-SRV-23

- 着手日時: 2026-12-10
- 対象issue: #734（段3②）
- ブランチ: work/1210-srv
- 着手時HEAD: cb7420441d（origin/cloudflare と同じ）

## 指示

【Claude作成】Claude Code 向け指示：全体の直しの段3②　Bootstrap の CSS（bootstrap.min.css）を全ページから外し、使っている規則を `style.css` へ移す
Chat-Ref: CHAT-1210-SRV-23
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1210-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: CHAT-1210-SRV-22 のマージの後（cloudflare に 50307073fd が入っていること）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1210-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。`git merge-base --is-ancestor 50307073fd origin/cloudflare` が偽なら、何もせず止まる。

## 目的

全体の直し（#734）の段3の2本目。全ページから Bootstrap の CSS を外し、ページが頼っている規則だけを `style.css` へ移す。見た目は変えない。

### 決定（2026-12-10、平野さん）

- この指示のマージは、下の「止まる条件」に当たらなければ承認済みとする（CHAT-1210-SRV-22 と同じ形。撮り比べでノイズのほかの違いが出たら止まる。ほかの問いと分けて伺った）
- 古いナビの片付けはこの指示ではしない（2026-12-10 の決定。docs/decisions/site-review.md の CHAT-1210-SRV-22 の節に記録済み。TOP の系列へは平野さんが伝言を渡す）

### 前提（チャット側。平野さんの決定ではない）

- チャット側の判断: 移す規則は CHAT-1210-SRV-21 のログの表 (b) のもの（Reboot・`:root` の変数〈`--bs-*`〉・`.visually-hidden(-focusable)`・`.navbar` と、古いナビの規則が頼る Bootstrap の規則）。Bootstrap の規則をそのまま写さず、ページが実際に当たっている宣言だけに絞ってよい（絞った結果で撮り比べが変わったら、絞り方を戻す）。移した規則には出どころ（Bootstrap 5.x の Reboot など）とライセンス（MIT）の一行コメントを付ける。ライセンスの表記の要否は「このサイトについて」のクレジットの表との兼ね合いを含めて報告に書く（直さない）
- `--bs-*` の変数を名前ごと残すか、`--mj-*` に替えるかは、置き換えの範囲が `style.css` と生成物の中で閉じるなら替えてよい。ほかの系列の受け持ちのファイル（TOP の `navbar.js`・`assets/nav.js` など）に及ぶなら、`--bs-*` のまま残して報告に書く
- 変えるのは、(1) bootstrap.min.css を読む箇所（生成スクリプト・テンプレート・手書きの HTML。CHAT-1210-SRV-21 の表 (d)）の削除と、それによる全ページの再生成 (2) `style.css` への規則の追加 (3) bootstrap.min.css を名指しするテスト・`_headers`・`.assetsignore`・docs の記述の直し (4) どこからも読まれなくなった `assets/vendor/bootstrap/` の削除（残るものが無いこと、`rh_links.html` の Bootstrap のリンク〈外部の公式サイト〉は別物であることを確かめる）
- ほかの系列の受け持ちのファイルは、読み込みの1行を消すことのほかは変えない。navbar.js の古いナビと `style.css` の古いナビの規則（`.navbar .nav-link`・ドロップダウン・`#searchBoxes` の開閉・`.mj-nav-new` の `--bs-navbar-*`）は残す
- `style.min.css`・`theme-color`・範囲の外に残った古い記述3つは、この指示ではしない（次の指示）
- 全ページの再生成は CLAUDE.md「判断・作業の原則」のとおり。再生成で変わる範囲をログに書く

## 手順

1. CHAT-1210-SRV-21 の表 (b)(d) を今の実物で確かめ直し、食い違いをログに書く。`git branch -r --no-merged origin/cloudflare` の未マージの work/ ブランチで、変えるファイルと重なるものを見る。
2. 外す前に、CHAT-1210-SRV-22 と同じ代表13ページを、同じ幅（390px・1280px）と配色（明・暗）でスクリーンショットに撮り、ブラウザのコンソールのエラーを控える。あわせて、キーボードで Tab を押して最初に出る「本文へ移る」のリンク（`.visually-hidden-focusable`）がフォーカスで見えることを、代表の3ページで撮る。
3. 「前提」の (1)〜(4) を行い、全ページを再生成する。`python3 -m unittest discover -s scripts/tests` を回す。
4. 外した後に、手順2と同じページ・幅・配色・フォーカスで撮り、前後を比べる（CHAT-1210-SRV-22 で分かった live/ のノイズは、同じコードで2回撮って差が同じなら、ノイズとして扱ってよい）。コンソールのエラーを前後で比べる。docs/notes/self-review.md のとおり、差分をサブエージェントに1回レビューさせる（観点: 移し漏れ・ページの見た目が変わる所・受け持ちの外の変更・コメントとライセンスの書き方）。要修正が出たら、直さずに止まる。
5. 確かめる: (a) テストがすべて通る (b) 前後のスクリーンショットで、ノイズのほかに違いが無い（フォーカスの見え方を含む） (c) コンソールに新しいエラーが無い (d) `git grep -n "bootstrap.min.css\|assets/vendor/bootstrap"` が、経緯の記録（docs/decisions・docs/logs・docs/notes の経緯の行）のほかで0件 (e) 差分が「前提」の (1)〜(4) と、再生成の生成物と docs/logs・docs/decisions だけ。すべて満たしたら、docs/decisions/site-review.md に `## 2026-12-10（CHAT-1210-SRV-23）` の節で「決定」を書き、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番の `/` と `/pro/` で bootstrap.min.css を読んでいないことと、そのファイルが 404 になることを確かめる。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に 50307073fd が入っていない
- 手順4のレビューで要修正が出た。手順5の (a)〜(e) のどれかを満たさない
- ほかの系列の受け持ちのファイルを、読み込みの1行を消すほかに変える必要が出た（変えずに止まる）
- 未マージの work/ ブランチが、変える同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。両方の変更が両立する衝突〈追記どうし・隣り合う行〉は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる）
- 再生成で、Sheets API の 429 などによりページが欠けた
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（前後のスクリーンショットを比べた結果の表と、`style.css` に足したバイト数・ページあたりの読み込みの減りを含める）
- マージは冒頭の「マージ:」の行のとおり。#734 に段3②の完了をコメントする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-SRV-23.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。50307073fd は origin/cloudflare の祖先。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1210-srv は origin/cloudflare の祖先だったので `git merge --ff-only origin/cloudflare` で進めた

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cb742044）: https://github.com/retroeater/mj-logs/tree/main/guide/cb742044

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2abef613.md

# CHAT-1223-PFM-10

- 着手日時: 2026-12-24
- 対象issue: #798（案10）・#280
- ブランチ: work/1223-pfm-nav
- 着手時HEAD: f83ca52ed6

## 指示

【Claude作成】Claude Code 向け指示：共通ナビの2本の JS を圧縮版に替え、ページを開いた時点で読み始める（#798 の案10）
Chat-Ref: CHAT-1223-PFM-10
マージ: 条件つき承認
貼る時機: work/1223-abt（「このサイトについて」、#740・#746）のマージの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-pfm-nav を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm-nav の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-pfm-nav を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。続けて、`navbar.js` の `mjNavBand()` を変えている未マージの work/ ブランチが無いことを確かめ、あれば（work/1223-abt のマージ前を含む）何もせず止まる。

目的
≡メニューと AI 検索のボタンは、`navbar.js` の後に `nav.js` が届くまで押せない。`nav.js`・`marks.js` を軽くし、続けて待つ読み込みを無くして、早く押せるようにする。見た目と動きは変えない。
決定（2026-12-23、平野さん）

* #798 の案10 は「軽くして、先に読み始める」。`navbar.js` が後から読む2本を圧縮版に替え、ページを開いた時点で読み始める。測って文字や写真の表示が遅れるなら、圧縮版に替えるだけにする
* CHAT-1223-PFM-09 で「未確認の項目」に残した iPhone の Safari での /live/ の表示と「戻る」は、次の3点を見て OK: 開いてすぐ「十段戦」と打って行が出る／行を押して戻ると語と行が残り、ほぼ同じ位置に戻る／絞り込みで年を選ぶとその年の行だけが出る

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 先に読み始める形は、`_headers` の `Link: </assets/nav.min.js>; rel=preload; as=script` のように、HTML を作り直さない形にする。`marks.js` も先に読むか、`nav.js` だけにするかは、測って Code が決める
* 2026-12-23 の cloudflare で測った大きさ（gzip -9）: `nav.js` 7,902 → 圧縮版 4,771、`marks.js` 4,067 → 2,351
* 平野さんには、遅い回線で 0.1〜0.2秒ほど早く押せる見込みと伝えてある（未測定）
* 圧縮版への切り替えは、docs/notes/static-generation.md「自前の JS の圧縮」に例外として残っているもの。圧縮前の JS の公開をやめる（切り替えから30日後）前に要る

手順

1. 直す前を測る（回線・CPU・幅は CHAT-1223-PFM-07 の「測り方」と同じ、390px、各7回以上、前後を交互。各回の値も表でログに書く）。ページは `/`・`/pro/`・選手の個別ページ・`/title/`・`/log/`・`/live/` の6つ。項目は、最初の表示（FCP・LCP）、最初の写真が出るまで、開いてから≡を押してメニューが出せるようになるまで。
2. 作る:
   * `navbar.js` が読む2本を圧縮版に替え、`scripts/tests/test_js_min.py` の例外（`NOT_YET`）と static-generation.md の例外の記述を無くす
   * `_headers` で先に読み始める。同じパスに2つの塊が当たるときの `Link` の重なり方（既にある preconnect が消えないか）と、二重に読まないこと、使わないページ（404 など）で無駄に読まないことを確かめる
   * 圧縮版に替えるだけの形と、先に読み始める形の両方を測る。先に読み始める形が下の基準に当たれば、その部分だけ外す
3. 確かめる・入れる:
   * ≡メニュー・AI 検索・先頭へ戻る・丸い写真のケーキと輪が、直す前と同じに動くこと（Chromium と WebKit）。前の版の `navbar.js` がブラウザに残っていても例外が出ないこと
   * テストを足し・直し、全件を流す。自己レビューを受ける
   * 条件を満たせばマージし、本番でヘッダと動きを確かめる。15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする（チャット側が後で確かめる）
   * #798 の表の案10 を直し、#798 と #280 に結果をコメントする（どちらも閉じない）

止まる条件

* 先に読み始める形で、6ページのどれかの FCP・LCP・最初の写真が、直す前より中央値で 50ms を超えて遅い: ばらつきが大きければ回数を増やして測り直し、それでも超えれば、先に読み始める部分をそのページの種類から外す。半分以上の種類で外れるなら全部外し、圧縮版への切り替えだけを入れる（止まらない）
* 圧縮版に替えるだけの形で、どれかの値が 100ms を超えて遅い
* HTML の作り直し・CSP の追加・ダッシュボードの操作が要る: 先に読み始める部分は作らずに報告し、圧縮版への切り替えだけを進める
* 画面の見た目が変わる: マージせずに判断待ちで止まる
* 未マージの work/ ブランチが `navbar.js` の `mjNavBand()`・`_headers` の同じ塊を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4a89d7f9.md

# CHAT-1210-SRV-22

- 着手日時: 2026-12-10
- 対象issue: #734（段3①）
- ブランチ: work/1210-srv
- 着手時HEAD: 2abef6139a（origin/cloudflare と同じ）

## 指示

【Claude作成】Claude Code 向け指示：全体の直しの段3①　Bootstrap の JS（bootstrap.bundle.min.js）を全ページから外す
Chat-Ref: CHAT-1210-SRV-22
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1210-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1210-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

## 目的

全体の直し（#734）の段3の1本目。実行時に使われていない Bootstrap の JS を全ページから外す（CSS はこの指示では外さない）。あわせて、CHAT-1210-SRV-21 の5つの問いへの平野さんの答えを記録する。

### 決定（2026-12-10、平野さん）

- Bootstrap の JS と CSS は指示を分けて外す（①JS → ②CSS。1本にまとめる案は採らない。壊れたときに原因を分けるため）
- 古いナビ（navbar.js が `document.write` で書く古いナビと、`style.css` の古いナビの規則〈`.navbar .nav-link`・ドロップダウン・`#searchBoxes` の開閉・`.mj-nav-new` の `--bs-navbar-*`〉）は、②では Bootstrap の規則を移すことだけをし、片付けは TOP の系列へ伝言して別の指示で行う（②で一緒に消す案・残す案は採らない）
- `style.min.css` は、`style.css` を変えた作業ブランチのセッションがスクリプトで書いてコミットし、テストで `style.css` との一致を確かめる。ワークフローは変えない（`regenerate-page.yml` の契機に `style.css` を足して Actions に書かせる案は採らない）。docs/decisions/site-review.md の CHAT-1209-SRV-02 の節の決定2「再生成のときに `style.min.css` を書いてコミット」は、この形に置き換える
- `style.min.css` に切り替えた後も `style.css` はしばらく配り続け、切り替えのマージから30日たち、Cloudflare の記録で `style.css` への要求がほぼ無くなったら `.assetsignore` で外す（すぐ外す案・期限を決めずに配り続ける案は採らない）
- `theme-color` は、ページの一番上の帯（ナビ）の地の色に合わせる（新サイト 明 `#ffffff`／暗 `#1c1c1e`、番組の系統 `#1e1e1e`、r/ `#15130f`。値は CHAT-1210-SRV-21 の報告のもの。ページの地の色に合わせる案は採らない）。iPhone のプレビューを見てからマージする既決（D9）は変えない
- この指示のマージは、下の「止まる条件」に当たらなければ承認済みとする（チャット側が変わる所と確かめの条件を示し、ほかの問いと分けて伺った）

### 前提（チャット側。平野さんの決定ではない）

- チャット側の判断: 変えるのは、(1) bootstrap.bundle.min.js を読む箇所（生成スクリプト・テンプレート・手書きの HTML。CHAT-1210-SRV-21 の表 (d) のもの）の削除と、それによる生成物の再生成 (2) `table.js` の `.bs.collapse` のリスナー（相手が無く使われていない）の削除 (3) bootstrap.bundle.min.js を名指しするテスト・`_headers`・`.assetsignore`・docs の記述の直し (4) 上の「決定」の docs/decisions/site-review.md への記録。`assets/vendor/bootstrap/js/` のファイルそのものは、どこからも読まれなくなったことを確かめたうえで消す
- ほかの系列の受け持ちのファイル（TOP の `navbar.js`・`assets/nav.js`、AIC の `workers/ask/`、各ページの系列の生成スクリプト）は、読み込みの1行を消すことのほかは変えない。navbar.js が書く古いナビの `data-bs-*` は残す（片付けは TOP）
- 全ページの再生成は CLAUDE.md「判断・作業の原則」のとおり。再生成で変わる範囲（無関係なページ・シート側の変更の反映を含む）をログに書く
- `style.css` はこの指示では変えない（範囲の外に残った古い記述3つと `style.min.css` は②・③で行う）

## 手順

1. CHAT-1210-SRV-21 のログの表 (c)(d) を今の実物で確かめ直し、食い違いをログに書く。`git branch -r --no-merged origin/cloudflare` の未マージの work/ ブランチで、変えるファイルと重なるものを見る。
2. 外す前に、代表のページ（`index.html`・`pro/index.html`・`pro/<1人>/index.html`・`title/index.html`・`live/index.html`・`houou/index.html`・`saikyo/index.html`・`log/index.html`・`calendar/index.html`・`wayhome/index.html`・`about/index.html`）を手元の配信で、幅 390px と 1280px、明と暗の配色でスクリーンショットに撮り、ブラウザのコンソールのエラーを控える。
3. 「前提」の (1)〜(4) を行い、全ページを再生成する。`python3 -m unittest discover -s scripts/tests` を回す。
4. 外した後に手順2と同じページ・幅・配色で撮り、前後を比べる（画素の差が出たページは、差のある所をログに書く）。コンソールのエラーを前後で比べる。docs/notes/self-review.md のとおり、差分をサブエージェントに1回レビューさせる（観点: 外し漏れ・動きが変わる所・受け持ちの外の変更）。要修正が出たら直さずに止まる。
5. 確かめる: (a) テストがすべて通る (b) 前後のスクリーンショットで見た目が変わっていない (c) コンソールに新しいエラーが無い (d) `git grep -n "bootstrap.bundle"` が、経緯の記録（docs/decisions・docs/logs・docs/notes の経緯の行）のほかで0件 (e) 差分が「前提」の (1)〜(4) と再生成の生成物・docs/logs だけ。すべて満たしたら、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない
- 手順4のレビューで要修正が出た。手順5の (a)〜(e) のどれかを満たさない
- ほかの系列の受け持ちのファイルを、読み込みの1行を消すほかに変える必要が出た（変えずに止まる）
- 未マージの work/ ブランチが、変える同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。両方の変更が両立する衝突〈追記どうし・隣り合う行〉は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる）
- 再生成で、Sheets API の 429 などによりページが欠けた
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（前後のスクリーンショットを比べた結果の表を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-SRV-22.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1210-srv はマージ済みで origin/cloudflare の祖先だったので `git merge --ff-only origin/cloudflare` で進めた
- 手順1: SRV-21 の (c)(d) を確かめ直した。bootstrap.bundle.min.js を読むのは `scripts/lib/page.py` の HEAD_TEMPLATE（112行）と `404.html`（13行）だけ（ほかは生成物）。`.bs.collapse` のリスナーは `table.js` だけで、相手の `#searchBoxes` はどのページにも無い。`_headers`・`.assetsignore`・`scripts/tests`・`workers/`・`.github/` に bootstrap.bundle・`bootstrap/js` の名指しは無い。未マージの work/ ブランチで page.py・404.html・table.js・`_headers`・`.assetsignore`・assets/vendor を変えるものは無い
- 手順2: 代表13ページ（index・pro/・pro/ayumu.shikata.39/・title/・live/・houou/・saikyo/・log/・calendar/・wayhome/・about/・404・rh_results）を 明暗×390/1280 で撮った（ローカルの http.server、外部への要求は止める、動きを減らす設定）。ノイズの基準に同じ条件で2回撮った（before・before2）。コンソールのエラーは外部への要求を止めた `Failed to load resource: net::ERR_FAILED` だけ
- 手順3: page.py と 404.html から読み込みの行（と、それだけを指していた `<!-- JavaScripts -->` のコメント）を消し、table.js の `.bs.collapse` のリスナーとコメントを消し、assets/vendor/bootstrap/js/bootstrap.bundle.min.js を消した（f3963feb7b）。テスト 2953 件 OK。全ページの再生成は作業ブランチで regenerate-page.yml（target_page=all）を回した
- docs: bootstrap.bundle を名指すのは docs/notes/perf-baseline.md（2026-12-09 の計測の記録。測った時点の値として残す）だけ。CLAUDE.md「構成」の「Bootstrap 5.3.8 をローカル配信」は CSS が残るので変えない
- 再生成: run 48493214595（成功、ジョブ regenerate・wayhome_prev・houou_seat_issue は success、wayhome_notice は skipped）。コミット 682a055684。変わったのは 3,793 枚の HTML の読み込みの行（と `<!-- JavaScripts -->` の行）の削除と、sitemap-*.xml 8本の lastmod（git から導く値。2026-12-10 へ）だけ。シート側の変更の反映・欠けたページは無い（HTML の差分に上の2行のほかの行が無い）
- 手順4: 後を撮った（after）。52組（13ページ×明暗×390/1280）のうち48組は before と画素まで一致。違いが出たのは live/ の4組だけで、違う場所（一覧の範囲、1280 は x456〜824・y207〜834、390 は x16〜374・同じ y）と量（0.46%・1.491%）は before と before2（同じコードで2回撮ったもの）の間の違いと同じ。コンソールのエラーは before・before2・after とも `Failed to load resource: net::ERR_FAILED` ×712（外部への要求を止めたもの）だけで、新しいエラーは無い
- 手順4のレビュー（新しい文脈のサブエージェント1回。観点: 消し漏れ・動きの変化・受け持ちの外の変更）: 要修正なし

| 指摘 | 扱い |
|---|---|
| 消し漏れ: 配信対象に bundle・`bootstrap/js` の参照なし（当たりは perf-baseline.md の計測の記録だけ）。HEAD の HTML で bundle を読むもの 0 枚、bootstrap.min.css は 3,794 枚のまま | 問題なし |
| `data-bs-*` の動きに頼る見える UI: 配信の HTML に `data-bs-` 0 件。navbar.js の分岐を全配信ページに当て、古いナビが残るページ 0 件 | 問題なし |
| 再生成の出力: HTML は読み込みの行とコメントの削除だけ（追加 0 行）。sitemap は lastmod だけ | 問題なし |
| 受け持ちの外: navbar.js・assets/nav.js・workers/・style.css・generate_*.py・_headers・.assetsignore・scripts/tests の差分なし | 問題なし |
| 提案: docs/lighthouse-baseline.md（2026-09-11 の計測の記録）・docs/new-site-design.md（設計の記録）に Bootstrap の collapse・dropdown が動く前提の文が残る | 見送り（当時の記録で、配信・動きに影響しない。範囲〈bootstrap.bundle を名指しする docs〉の外） |
| 提案: ログに `## 報告` がまだ無い | 完了時に足す（作業の途中だったため） |
- 手順5: (a) テスト 2953 件 OK (b) 見た目の違いはノイズだけ（上の表） (c) 新しいコンソールのエラーなし (d) `git grep -n "bootstrap.bundle"` の当たりは docs/logs・docs/decisions と docs/notes/perf-baseline.md（2026-12-09 の計測の記録）だけ (e) 差分は (1)〜(4)・生成物・docs/logs だけ（生成物でないファイルは page.py・404.html・table.js・bundle の削除・site-review.md・このログ）
- マージ: 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめ、`git push origin work/1210-srv:cloudflare`（2abef6139a..50307073fd）。check-runs は Workers Builds の mj・mj-ask・mj-pros-redirect・mj-scheduler が success、sync が success、「サイトマップの lastmod の同期」が success。cloudflare での regenerate-page.yml は走っていない（再生成は作業ブランチで済ませ、マージに含めた）
- 本番（mj-internal の UA で1回ずつ）: `/`・`/pro/`・存在しない URL（404 のページ）の HTML に `bootstrap.bundle` は 0 件。`/assets/vendor/bootstrap/js/bootstrap.bundle.min.js` は 404。古い HTML をキャッシュしたブラウザがこのファイルを求めても 404 になるだけで、使っていないので動きは変わらない
- 抜け: CLAUDE.md「issueの着手ルール」の #734 への着手中のコメントを書き忘れた。完了のコメントにその旨を書いた（#734 の issuecomment-7578516922）

## 報告

- 状態: 完了
- ブランチ: work/1210-srv
- ログ: docs/logs/CHAT-1210-SRV-22.md
- 比較URL: https://github.com/retroeater/mj/compare/2abef6139a...50307073fd
- 確認用URL: プレビューは見ていない（本番で確かめた: `/`・`/pro/`・404 のページに読み込みが無く、bundle のファイルは 404）。見た目の印は無い（見た目を変えない作業）
- マージ: 済み（50307073fd。Workers Builds の mj は success）
- issue: #734 に完了のコメント（段3①。着手中のコメントの書き忘れも書いた）。#734 は段3②以降が残るので開いたまま
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

前後のスクリーンショット（代表13ページ×明暗×390/1280、計52組。値は違う画素の割合）:

| ページ | before と before2（ノイズ） | before と after |
|---|---|---|
| live/ 明 1280 | 0.46% | 0 |
| live/ 暗 1280 | 0 | 0.46% |
| live/ 明 390 | 1.491% | 1.491% |
| live/ 暗 390 | 1.491% | 1.491% |
| ほかの12ページ（index・pro/・pro/ayumu.shikata.39/・title/・houou/・saikyo/・log/・calendar/・wayhome/・about/・404・rh_results）×4 | 0 | 0 |

live/ の違いはどれも同じ範囲（一覧の部分）で、同じコードで2回撮ったときにも出る。コンソールのエラーは前後とも外部への要求を止めた `net::ERR_FAILED` ×712 だけ。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 50307073）: https://github.com/retroeater/mj-logs/tree/main/guide/50307073

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/50307073/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/50307073/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/50307073/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/50307073/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/50307073/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/50307073/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2abef613.md

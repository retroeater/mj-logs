# CHAT-1209-SRV-10

- 着手日時: 2026-12-09
- 対象issue: #734（起票する issue）
- ブランチ: work/1209-srv
- 着手時HEAD: 0009b4b5eb

## 指示

【Claude作成】Claude Code 向け指示：全体の直しの前の「基準」を測って記録する（ページの重さ・Bootstrap の使われ方・一覧の1件あたりの内訳。計測と文書だけ） Chat-Ref: CHAT-1209-SRV-10 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1209-SRV-09 のマージの後（cloudflare に 9d8bc3d908 が入っていること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。`git merge-base --is-ancestor 9d8bc3d908 origin/cloudflare` が偽なら、何もせず止まる。

目的
全体の直し（#734）で Bootstrap を外す・CSS/JS を軽くする・重い入口を削る前に、今の値を測って残す。直した後に同じ測り方で比べられるようにする。あわせて、後の段の手間を見積もる材料（Bootstrap がどこでどう使われているか、一覧の1件が何バイトで何に使われているか）を出す。コード・生成物・ガイド文書は変えない。
決定（2026-12-09、平野さん）

* 全体の直しは、基準の計測から始める（CHAT-1209-SRV-01・02 の決定。docs/decisions/site-review.md）
* 仮想スクロールは採らない。一覧は全件を HTML に入れたまま、1件あたりのマークアップを削る。内訳は計測で出す

前提（チャット側。平野さんの決定ではない）

* issue: #734 の段1は「基準の計測（#262）」と書いてあるが、#262 は「Web Analytics の Core Web Vitals の実測値を月次で記録する」（平野さんの手作業、#304 の月次）で、この計測とは別のもの（チャット側の書き誤り）。この指示で「全体の直しの基準の計測」の issue を新しく起票して #734 の子にし、#734 の段1の行を「基準の計測（#新番号。実測値の月次の記録は #262）」に直す。#262 は #734 の子のままでよい。同じ主題の issue が既にあれば起票せず、その issue を使う
* 結果の置き場所の案: `docs/notes/perf-baseline.md` を新しく作る（ログは寿命で消えるため。既に同じ役目の文書〈`docs/lighthouse-baseline.md` など〉があり、今も使われているなら、そこに節を足す形でよい。古くて使われていないなら触らず、新しい文書から1行で指す）。docs/handover.md・CLAUDE.md の関連文書の表への追加は、この指示ではしない（報告の「判断が必要なこと」に書く）
* 測るのに書いたスクリプトは、リポジトリの `scripts/` に入れない（コードの変更になるため）。直した後に同じ測り方ができるよう、スクリプトの全文を結果の文書のコードブロックに載せる。標準ライブラリと、セッションに既にあるものだけを使う。新しい依存をリポジトリに足さない
* 測るもの（足りない観点があれば足してよい。足したものは報告に書く）
   1. ページの型ごとの重さ（リポジトリの生成物）: docs/notes/static-generation.md「ページの一覧」の型ごとに代表のページを1〜2枚選び（トップ、pro/ の一覧と個別、title/・live/ の入口と個別、houou/ 系、saikyo/、log/、calendar/、動画系の一覧と各話、rh_results、リソースの手書きのページ）、HTML のバイト数（そのまま・gzip・brotli）、読み込む CSS・JS のファイルごとのバイト数（同じ3通り）、`<head>` で表示を止める CSS・JS の合計、DOM の要素数、画像の数を表にする。HTML が重い順の上位 20 ページも出す（全公開ページから）
   2. Bootstrap の使われ方: `assets/vendor/bootstrap` の CSS・JS を読むページの数（型ごと）。HTML・JS・生成スクリプトに出てくる Bootstrap 由来のクラスの一覧と出現数（型ごと。`style.css` が自前で定義しているクラスと分ける）。`data-bs-*` の属性と Bootstrap の JS の API（`bootstrap.Modal` など）を使う箇所の一覧（ファイルと行）。Bootstrap の CSS 変数（`--bs-*`）に頼る箇所。「この型は Bootstrap を外すと何を自前で書く必要があるか」を型ごとに1〜3行
   3. style.css の内訳: 全体のバイト数（そのまま・gzip・brotli）、コメントと空白を落とした場合の同じ値、節（系統）ごとのバイト数、どのページからも使われていないと静的に言えるセレクタの数とバイト数（JS が動的に付けるクラスは「未判定」に分ける。判定の方法と限界を書く）
   4. 重い入口の内訳: /pro/ の一覧と /live/ の入口（ほかに1件あたりが重い一覧があれば足す）について、1件（1行・1枚）のバイト数の平均と、その内訳（タグと閉じタグ、クラス名、`data-*` の属性、URL、画像の属性、本文の文字、空白と改行）。同じ文字列の繰り返しで削れそうなものを、削れる見込みのバイト数（gzip の前と後）と一緒に並べる。削る案は出すだけで、決めない
   5. 本番の配信: 1 の代表のページと CSS・JS について、本番の転送量（`Accept-Encoding: br` と `gzip`）と `Cache-Control`・`ETag`・`Content-Type` を表にする。要求には UA に `mj-internal` を含め、まとめて送りすぎない（CLAUDE.md「判断・作業の原則」）。リポジトリの値と食い違えば、その差を書く
   6. ラボの計測（できる範囲で）: セッションで Lighthouse か Playwright が既に使えるなら、代表の5ページ（トップ、/pro/、pro/ の個別、/live/、/title/）をモバイルの条件で3回ずつ測り、中央値（LCP・CLS・TBT・転送量・未使用の CSS/JS の見積もり）を出す。使えなければ入れずに「未確認」と書き、過去の測り方（`docs/lighthouse-baseline.md`・docs/notes/cloudflare.md の Synthetic monitoring の記述）を報告に引く
   7. 実測値（フィールド）: #304 の月次のコメントから、いちばん新しい Core Web Vitals の記録（月と値）を引用する。新しく取りには行かない
* 数は名前の一覧と一緒に書く（代表のページの URL、ファイル名）。表は略さない
* 実データに依存する値（ページ数・行数）は、測った時点の cloudflare の SHA と日時を文書の頭に書く

手順

1. 同じ主題の issue（クローズ済みを含む）と、同じ役目の文書を確かめる。issue を起票して #734 の子にし（REST）、#734 の段1の行を直し、着手中のコメントを書く。
2. 「前提」の 1〜7 を測り、結果の文書を作る（測り方・スクリプトの全文・表・限界）。`## 経過` には要点の表（型ごとの重さ、Bootstrap を読むページ数、style.css の3通りの値、一覧の1件あたりのバイト数）を書く。
3. 文書の末尾に「後の段への材料」を1ページ以内でまとめる（段3〈Bootstrap を外す〉で型ごとに要る作業の見立て、段6〈重い入口〉で削れる見込みの大きい順）。見立てであって決定ではないと明記する。issue にコメントで要点と文書への参照を書き、docs/decisions/site-review.md に、この指示での決定（無ければ「なし」）を記録する。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に 9d8bc3d908 が入っていない
* 同じ役目の文書が今も使われていて、足す場所の判断がつかない（測るのは進め、置き場所だけ報告で伺う）
* 変更が、新しい結果の文書・docs/decisions/・docs/logs/・issue（起票とコメント、#734 の本文の1行）の外に及ぶ必要が出た（コード・生成物・`scripts/`・ガイド文書は変えない）
* 新しい依存をリポジトリに足さないと測れない項目がある（その項目は測らず「未確認」と書いて進める）
* 本番への要求が拒否される・制限に当たる（その項目は止め、取れた分だけ書く）
* 未マージの work/ ブランチが、同じ文書を変えている、または取り込みで衝突する
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`## 指示` 欄の末尾は指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。`git merge-base --is-ancestor 9d8bc3d908 origin/cloudflare` は真。`origin/work/1209-srv` はマージ済み、ローカルは cloudflare の祖先なので `git merge --ff-only origin/cloudflare`（aa7b41b420..0009b4b5eb）で進めた
- 手順1: 同じ主題の issue の検索（REST の search/issues、クローズ済みを含む。語は「基準 計測」「ベースライン」「baseline」「Bootstrap 使われ方」「ページの重さ」「Lighthouse」）: 全体の直しの基準を測る issue は無い。近いものは #262（Core Web Vitals の実測値の月次の記録、別もの）・#125（Observatory、closed）・#256（data-info の重複をやめて HTML を削る、open。段6の材料）
- 同じ役目の文書: `docs/lighthouse-baseline.md`（2026-09-11 の Lighthouse の計測、最後の変更は 2026-09-12、対象のページは jpml_pros などの退役したページ）。handover の関連文書の表と static-generation.md・video-wayhome.md から参照されるが、中身は退役したページの記録で、今の計測には使われていないと判断した。触らず、新しい `docs/notes/perf-baseline.md` から1行で指す
- 起票: #737「全体の直しの基準を測って記録する（ページの重さ・Bootstrap の使われ方・一覧の1件あたりの内訳）」 https://github.com/retroeater/mj/issues/737 （ラベル: 分野: パフォーマンス・対象: 全ページ・状況: 対応中）。REST で #734 の子に登録（#734 の子は #262・#271・#415・#227・#220・#417・#529・#642・#251・#283・#737）。#734 の本文の段1を「1. 基準の計測（#737。実測値の月次の記録は #262）」に直した（書き換える直前に updated_at を取り直して一致を確かめた）。着手中のコメント https://github.com/retroeater/mj/issues/737#issuecomment-7541935269
- 道具: Lighthouse は入っていない（`which lighthouse` なし）。Python の brotli も無いので、圧縮の値は Node の zlib（gzip level 9・brotli quality 11）で測る。ラボの計測は Playwright（セッションに既にある）で行う。リポジトリに依存は足していない

- 計測（cloudflare 0009b4b5eb、2026-12-09）: 前提の 1〜7 をすべて測った。6 は Lighthouse が無いので Playwright で、Lighthouse のモバイルに寄せた条件をブラウザに掛けて測った（Lighthouse のスコアではない）。本番への要求は 5 が 94 本（1秒ずつ空けた）、6 が 15 回の読み込み、中身の一致の確かめが2本。どれも UA に `mj-internal`。拒否・制限は無かった
- 足した観点: 2-5（手元のサーバで Playwright の CSS カバレッジを取り、Bootstrap の CSS のうち読み込み時に当たる規則を25ページで洗い出した）、2-6（型ごとに自前で書く必要があるもの）、全ページが新しいナビに置き換わることの確かめ（Bootstrap の JS が実行時に使われない根拠）、埋め込みの JSON の割合（saikyo/players・saikyo/vs）、本番の中身とリポジトリの一致（style.css と /live/ を SHA-256 で比べて一致）
- 結果の文書: 指示文の案の `docs/notes/perf-baseline.md` に置くと `scripts/tests/test_handover_notes_table.py` の `test_every_note_is_listed` が落ちた（docs/notes/ の全ファイルが handover.md 6章の表に載っていることを確かめるテスト）。この指示では handover.md を変えないので、`docs/lighthouse-baseline.md` と同じ `docs/perf-baseline.md` に置いた（テストの対象外。`docs` は `.assetsignore` で公開されない）。テスト: 置き場所を移した後 OK（2905 件）。成果物のコミット 9c83034b5a
- 前提の食い違い（置き場所）があったので、成果物は cloudflare へマージしていない（docs/notes/branch-operations.md「マージするとき」の「前提が崩れた」に当たると判断）。未マージの成果物があるので、ログと決定も cloudflare へ入れていない
- #737 に要点と置き場所の件をコメントし、「状況: 対応中」を「状況: 待ち」に替えた https://github.com/retroeater/mj/issues/737#issuecomment-7542205829
- docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-10）` の節を足した（決定の2つはどちらも SRV-01・02 の再掲）
- コード・生成物・ワークフロー・配信設定は変えていないので、サブエージェントのレビューは行っていない

要点の表（詳細は docs/perf-baseline.md）

型ごとの重さ（代表のページ。そのまま / gzip / brotli、Node の zlib で gzip -9・brotli q11）:

| ページ | HTML | 表示を止める CSS・JS | DOM の要素数 | 画像 |
|---|---|---|---|---|
| `index.html` | 160,973 / 15,619 / 11,712 | 452,001 / 90,610 / 70,811 | 1,775 | 167 |
| `pro/index.html` | 802,500 / 88,600 / 65,763 | 448,676 / 88,953 / 69,448 | 12,044 | 846 |
| `pro/hisato.sasaki.22/index.html` | 37,979 / 6,144 / 4,854 | 448,676 / 88,953 / 69,448 | 420 | 21 |
| `title/index.html` | 27,436 / 4,789 / 3,628 | 448,676 / 88,953 / 69,448 | 272 | 21 |
| `live/index.html` | 1,314,980 / 128,871 / 84,996 | 448,676 / 88,953 / 69,448 | 11,733 | 1,006 |
| `houou/ranking/total/index.html` | 61,525 / 8,580 / 6,537 | 448,676 / 88,953 / 69,448 | 759 | 91 |
| `saikyo/players/index.html` | 339,207 / 64,610 / 49,019 | 448,676 / 88,953 / 69,448 | 46 | 0 |
| `log/index.html` | 16,981 / 4,013 / 3,163 | 448,676 / 88,953 / 69,448 | 246 | 30 |
| `calendar/index.html` | 39,176 / 4,420 / 3,383 | 450,456 / 89,998 / 70,281 | 405 | 0 |
| `wayhome/index.html` | 46,146 / 6,653 / 4,865 | 448,676 / 88,953 / 69,448 | 523 | 48 |
| `rh_results_detail.html` | 140,416 / 16,580 / 12,839 | 448,676 / 88,953 / 69,448 | 3,832 | 300 |

（代表の27ページの全件は docs/perf-baseline.md の 1-1）

| 項目 | 値 |
|---|---|
| Bootstrap の CSS・JS を読むページ | 3,791 / 3,791（全型。型ごとの数は docs/perf-baseline.md の 2-1） |
| Bootstrap の CSS で読み込み時に当たる範囲 | 6,932〜7,494 / 232,065 バイト（代表の25ページ） |
| style.css | 216,611 / 58,352 / 46,701。コメントと空白を落とすと 107,066 / 18,881 / 16,060 |
| /pro/ の1件（表の1行） | 701.5 バイト（1,098 行） |
| /live/ の1件（一覧の1枚） | 1,319.5 バイト（970 枚） |

- CHAT-1209-SRV-11 で、結果の文書を `docs/notes/perf-baseline.md` へ移し、handover.md 6章の表に載せた（平野さんの決定）。この経過の `docs/perf-baseline.md` は移す前のパス

## 報告

- 状態: 判断待ち / 続き: CHAT-1209-SRV-11
- ブランチ: work/1209-srv
- ログ: https://github.com/retroeater/mj/blob/work/1209-srv/docs/logs/CHAT-1209-SRV-10.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-srv
- 確認用URL: なし（docs のみ）
- マージ: 未（結果の文書の置き場所が指示文の案と違うため、平野さんの判断待ち）
- issue: #737（起票、#734 の子、状況: 待ち）、#734（本文の段1の行を直した）
- 判断が必要なこと:
  - 結果の文書の置き場所: 今は `docs/perf-baseline.md`。指示文の案どおり `docs/notes/perf-baseline.md` に移すなら、handover.md 6章の表に1行足す必要がある（`test_handover_notes_table.py` が確かめる）。このまま `docs/` に置くか、移して行を足すか
  - handover.md・CLAUDE.md の関連文書の表に、この文書を載せるか（指示文のとおり、この指示では足していない）
  - 置き場所が決まった後の cloudflare へのマージ（成果物・ログ・決定）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bf673f79）: https://github.com/retroeater/mj-logs/tree/main/guide/bf673f79

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf673f79/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf673f79/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf673f79/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf673f79/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf673f79/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bf673f79/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md

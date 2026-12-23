# CHAT-1224-SRV-99

- 着手日時: 2026-12-24
- 対象issue: #734・#713
- ブランチ: work/1224-srv
- 着手時HEAD: 2379e90bfa

## 指示

【Claude作成】Claude Code 向け指示：共通化の後片付け3件（日が進むと落ちる Worker の検査・候補の写真の 1x の読み直し・足りない検査と使われない残り）（#734・#713）
Chat-Ref: CHAT-1224-SRV-99
マージ: 条件つき承認
貼る時機: いつでも（前提の CHAT-1224-SRV-98 はマージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1224-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1224-SRV-98（JS の小さい部品の共通化）で見つかって残したものを片付ける。
決定（平野さん）

* なし（新しい決定は無い）

前提（チャット側。平野さんの決定ではない）
Worker の検査（#713）

* `workers/ask/test/next.test.mjs` の「決定戦・リーグ・ランキング →…」は、実物の `data-schedule.json` に女流桜花の次の決定戦がある前提で書かれている。日付が 2026-12-24 に進んだデータで落ちることを、CHAT-1224-SRV-98 が確かめた。Worker のコードは壊れていない
* 直し方の案: この検査の予定を、実物のデータでなく作りのデータにする。確かめたいこと（段の呼び方が大会ごとに変わる）は保つ
* 同じ `data-schedule.json` を読む検査が `workers/ask/test/` にほかにもある（direct・lead・members・next-contest・profile・title-outside・titles・unanswered・variants-index・variants）。日が進んで予定が減ると落ちるものがほかに無いかも調べる

候補の写真

* 番組の一覧4ページでは、候補の写真の 2x だけが読めないとき、1x を試さずに頭の1字の丸になる（`assets/photo.js` の `watch()` の「簡略化:」のコメント）。ほかのページと同じく、1x を読み直す動きにする
* 直し方は、今ある `dataOnly` の動きを全ページの動きにする形を勧める。ほかのページの写真の差し替えが変わらないことを確かめる。変わるページがあれば、番組の一覧4ページだけを直す形にする
* 見た目が変わるのは、2x が読めなかったときに丸でなく写真が出ることだけ。不具合の直しなので、「公開済みのページの見た目の変化」とは見なさない

#734 に移した残り

* live・league_race・houou_forecast の面の開閉の検査を足す。`assets/league.js` の `imageFailed()` など、検査だけが使っている残りを消す（CHAT-1224-SRV-98 のログ「レビュー」）

やらないこと

* #614（内部の名前の付け替え）は、この指示では行わない
* ★の名前の無い項目の扱いの違い（カレンダーだけが捨てる）は、このまま残す
* 続きの指示の本数の知らせへの回答: この系列は #734 の段を順に進めているもので、同じ論点の往復ではない。進め方は変えない

手順

1. Worker の検査。 `data-schedule.json` を先の日付のデータ（予定が減った状態と、予定が無い状態）に置き換えて Worker のテストを回し、落ちる検査を洗い出して、日が進んでも落ちない形に直す。実物のデータでも通ることを確かめる
2. 候補の写真。 1x の読み直しを直し、検査を足す。直す前のコードで、その検査が落ちることを確かめる。写真が読めないとき（1x だけ・2x だけ・両方・JS より先に失敗）を、写真を使うページの種類ごとの代表で前後に比べる
3. 残りとまとめ。 面の開閉の検査を足し、使われない残りを消す。圧縮版を作り直す。CLAUDE.md「判断・作業の原則」のとおりレビューさせ、check-assets を作業ブランチで通し、「マージ:」の行のとおりマージして本番を確かめる

止まる条件

* 前提の事実が実物と食い違い、上のとおりに直せない（検査の数や名前の違いだけでは止まらない）
* Worker の検査が、データの進みでなく Worker のコードの不具合で落ちている（その1件は直さずに報告する。ほかは進める）
* 写真の差し替えのほかに、公開済みのページの見た目か動きが変わる（同じコードどうしでも出る揺れを除く。その直しだけ取り消して、残りを進める）
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
* 新しい依存・ワークフローの変更が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。直した検査の一覧と、消した残りの一覧を入れる
* #713 と #734 に結果をコメントする。どちらも閉じない
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-SRV-99.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の末尾と一致。Chat-Ref の重複・ほかのセッションの着手中は無し。#734・#713 は open
- 未マージのブランチとの重なり: `assets/league.js` の書き出しの行(`module.exports`)を work/1223-tds が変えている。検査だけが使う残りを消すにはこの行を変えるので、止まる条件のとおり外した。ほかに同じ行・関数の重なりは無い(1223-gmf の `video_wayhome.js`、1221-top の `top.js` は別の箇所)

### 手順1: Worker の検査(#713)

`data-schedule.json` を先の日付に進めた写しを作り(その日より前の `events`・`plans` を落とす)、これを読む11ファイル 115 件を回した。直す前:

| 状態 | 落ちた数 |
|---|---|
| 2026-12-23(実物) | 0 |
| 2026-12-24 〜 2027-03-04 の7つの日付 | 1 |
| 2027-03-29(予定が1件も無い)・`events` だけ空 | 2 |
| `plans` だけ空 | 0 |

| 落ちた検査(どちらも `workers/ask/test/next.test.mjs`) | 原因 |
|---|---|
| 決定戦・リーグ・ランキング →「歴代の〈タイトル〉は？」… | 4大会とも次の決定戦・決勝がある前提。女流桜花は 12-24 に無くなる |
| 予定の答え →「歴代の〈タイトル〉は？」… | この先の予定が1件以上ある前提。予定が無くなると落ちる |

- 直し: このファイルの大会の予定(`events`)だけを作りのデータ(5件)にした。大会名・名簿・選手の予定は実物のまま。検査の文と期待する値は変えていない
- 直した後: 上の11の状態で 0 件。加えて、予定を使う7ファイルは、日付を1つずつ進めた全部の状態(79)で 0 件
- Worker のコードの不具合は見つからなかった

### 手順2: 候補の写真

- 原因: 見張り(`mjPhoto.watch()`)が先に srcset を外し、続けて画像の受け手が「もう読み直した」とみなして頭の1字の丸にしていた
- 直し: 印(`data-initial`・`data-fallback`)の無い画像に見張りが触らない動きを、全ページの動きにした。`dataOnly` の指定は無くした
- 変わるページの洗い出し: srcset 付きで印の無い画像は、焼き込みの HTML 4,458 ページに 0 個。JS で作るのは `mjPhoto.avatar()` だけで、見張りのあるページで使うのは /live/(前から `dataOnly`)と番組の一覧4ページだけ
- 検査: `photo_pages.test.js` の「2x だけ読めないとき 1x を読み直す」(1x も失敗したら頭の1字の丸)を、live・title・トップの3ページから全7ページの JS に広げた。直す前の `photo.js` では番組の一覧の分が落ちることを確かめた
- 前後の比べ(Chromium 390px): 写真を使う20ページ(トップ・live 2・title 2・pro 2・最強戦 2・鳳凰戦 4・各話・番組の一覧4・カレンダー・更新履歴)× 失敗のしかた6通り(1x だけ〈等倍・2倍の画面〉・2x だけ・両方・JS より先に両方・JS より先に 2x だけ)。検索欄のあるページは語を打って候補も出した。120 の場面で例外 0 件
  - 違いは /wayhome/・/mtsuku/・/exam/ の「2x だけ」の候補だけで、頭の1字の丸 → 1x の写真(読めている)。/study/ は「さ」の候補に写真が無かったので「か」で別に見て、同じ結果
  - はじめの比べでトップの1枚に差が出たが、同じ版どうしでも出る遅延読み込みの揺れだった(3回ずつ繰り返して確かめた)

### 手順3: 残りとまとめ

- `sheet_pages.test.js` に live・league_race・houou_forecast を足した(面ごとに3件、計9件)。Esc の処理を壊すと、対象の6ページとも落ちることを確かめた
- 消した残り: `photo.js` の `dataOnly` の指定と、それを渡していた live・title・トップの3か所、「簡略化:」のコメント
- 消さなかった残り: `league.js` の `imageFailed()` と、`retryWithoutSrcset()`・`srcset2x()` の書き出し(上の重なり。`srcset2x()` はページでも使う)

### レビューと検査

- レビュー(新しい文脈のサブエージェント、1回): 要修正なし

| 指摘 | 扱い |
|---|---|
| 足した写真の検査が `photo_pages.test.js` と重なる | 直した。はじめに `photo_srcset.test.js` へ足した分を消し、既存の検査の対象を広げた |
| `league.js` のコメント「下の2つは検査だけが使う」は実物と違う(今はどの検査も呼ばない) | 残した。関数を消すときに一緒に消える |
| 新しいページの JS と前の版の photo.js が組み合わさる短い間、live・title・トップの候補も 1x を試さない | 承知のうえ。例外は出ず、キャッシュが入れ替われば直る |
| 面の検査の 20ms の待ち | 残した。待ちを 0ms にしても通ることをレビューが確かめている |

- check-assets は run 51394984531 が success(Worker のテストを含む)。上の直しの後にもう一度回す

### マージと本番の確かめ

- `origin/cloudflare` の取り込みは3回(衝突なし)。最後の回で、12-24 に進んだ本物の `data-schedule.json` が入った。女流桜花の決定戦が無いこのデータで、Worker のテスト 417 件が通った
- 取り込んだ後のテスト(JS 566 件・Python 4,413 件)と check-assets(run 51396766582)が success。`check_before_merge.py merge` を通し、`git push origin work/1224-srv:cloudflare` で 36dfb56efb..0f9a1fd596
- 本番のビルド(17:41 UTC 開始の check-run「Workers Builds: mj」)は success。はじめに見た success は、同じコミットのプレビューのビルドだった
- 本番(UA に mj-internal)の photo・live・title・top の圧縮版は手元と sha1 が一致(17:46 UTC。ビルドの直後は、photo だけ前の版が返る回があった)
- 本番のブラウザ(390px・2倍の画面)で 2x の写真だけを止めて候補を出した。/wayhome/ 3・/mtsuku/ 9・/study/ 1・/exam/ 2・/live/ 9 件とも写真が出る(/mtsuku/・/live/ に残る丸1つずつは写真の無い選手)。例外 0 件

## 報告

- 状態: 完了
- ブランチ: work/1224-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1224-SRV-99.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1224-srv
- 確認用URL: https://ryoei.pro/wayhome/ (ふだんの見た目は変わらない。候補の写真の 2x だけが読めないときに、丸でなく写真が出る)
- マージ: 済(0f9a1fd596)
- issue: #713・#734 にコメントした(どちらも開いたまま)
- 判断が必要なこと: なし
- 未確認の項目:
  - `assets/league.js` の使われない残り(`imageFailed()`・`retryWithoutSrcset()` とその書き出し)は消していない。未マージの work/1223-tds が同じ書き出しの行を変えているため、止まる条件のとおり外した。work/1223-tds が片付いた後に消せる(#734 に書いた)
  - 実機の iPhone・Android での見え方
- エラー: なし

直した検査(どちらも `workers/ask/test/next.test.mjs`。大会の予定を作りのデータにした):

- 「決定戦・リーグ・ランキング →…」: 12-24 のデータから落ちていた
- 「予定の答え →…」: この先の予定が1件も無くなると落ちる。今回見つけた

予定を先へ進めた全部の状態と、予定が無い状態で、`data-schedule.json` を読む検査は落ちなくなった。Worker のコードの不具合は無かった。

足した検査: 面の開閉(live・league_race・houou_forecast)、2x だけ読めないときの 1x の読み直し(3ページ → 7ページの JS)。

消した残り: `assets/photo.js` の `dataOnly` の指定と「簡略化:」のコメント、live・title・トップの `dataOnly` を渡す3か所。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4a89d7f9.md

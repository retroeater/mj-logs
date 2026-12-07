# CHAT-1207-FLT-03

- 着手日時: 2026-12-07
- 対象issue: 未定（手順1で検索・起票）
- ブランチ: work/1207-flt-live
- 着手時HEAD: a537713de

## 指示

【Claude作成】Claude Code 向け指示：放送対局の題名のプルダウンをやめ、トップの検索欄の右に pro/ と同じ絞り込みのアイコン（★お気に入り・タイトル戦・年・公開・配信・ステージ）を置いてプレビューで止まる Chat-Ref: CHAT-1207-FLT-03 マージ: 判断待ちで止まる（見た目の変更なので、平野さんがプレビューを見てから決める） 貼る時機: いつでも（CHAT-1207-FLT-01・FLT-02 とは作業ブランチを分けてあるので、別のセッションに貼る） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-live の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-flt-live を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
放送対局（live/）のトップ・タイトル戦・期のページで、題名を兼ねたプルダウン（「放送対局 ▾」「十段戦 ▾」「第43期十段戦 ▾」、`build_picker()` と下からのシート）をやめる。トップには、連盟プロ（pro/ のトップ）と同じ絞り込みのアイコンを検索欄の右に置き、6つの条件で対局の一覧を絞れるようにする。
決定（2026-12-07、平野さん）

* 連盟プロで採用した、検索欄の右の「絞り込み」アイコンを放送対局にも採用する。題名から選ぶ形（題名のプルダウン）はやめる（12:01）
* タイトル戦・期のページ（検索欄が無いページ）は、題名の ▾ をやめて題名を文字だけにする（案 A、12:44。横の移動はパンくずとトップの絞り込みで行う）
* トップの絞り込みの条件は「★お気に入り」「タイトル戦」「年」「公開」「配信」「ステージ」（12:44〜12:51）
   * 「公開」の値は「無料」「メンバー限定」（12:47）
   * 「配信」の値は「ライブ」「動画」（12:47）
   * 「ステージ」の値は「決勝」1つ（12:51。トップの段「決勝」と同じ対局）

前提（チャット側。平野さんの決定ではない）

* 今の形は docs/notes/live-page-design.md の「トップ・タイトル戦・期」の節と「2-8」（検索の動き）、`scripts/generate_live_pages.py`（`build_picker()`・`build_search()`・`build_top_rows()`・`build_top()`）、`assets/live.js`（`bindSheet()`・`readParams()`・`matchesEntry()`、`?q=`・`?player=`・`?staff=`）。トップは 題名のボタン → 検索欄 → 段（ライブ・動画・決勝）→ 全件の行（検索したときだけ出る `#live_list`）。実物で確かめ、記述と違えば実物に合わせる
* pro/ のトップの形（手本）: 検索欄の段に検索欄・絞り込みのアイコン（`#pro_filter`、`scripts/lib/icons.py` の `line_icon()` の横向きのスライダー）。絞り込みなしはアイコンだけ。絞り込み中はアイコンを強調の色にして右上に件数の丸（掛けているカテゴリの数）、検索欄の段の下に何で絞っているかの1行と右端の「✕ 解除」。アイコンを押すとカテゴリの一覧のシート（B 案。行を押すとそのカテゴリの値のチップ、「‹ 戻る」、右上の ✕ で閉じる）。カテゴリの中は複数選択、カテゴリの間は AND。docs/notes/pro-pages.md「トップ」と `assets/pro.js`。同じ部品（CSS の class・アイコン）を使い、JS は `assets/live.js` に写す案（pro/ の生成物・`assets/pro.js` を変えずに共通化できるなら、それでもよい）
* トップの題名: 見える h1 を「放送対局」にする（今の読み上げ用の h1 と同じ語）。シートの「すべての放送対局」の行はなくなる
* 絞り込み中は、検索したときと同じく段（`#live_home`）を隠し、全件の行（`#live_list`）から当たる行だけを出す（今の件数の文 `#live_count` もそれに合わせる）。検索の語と絞り込みは AND
* 条件ごとの当て方（行は対局のページ1つ。1つのページに動画が複数あることがある）:
   * 「タイトル戦」: 値はトップの今のシートの大会の並び（表示順、22大会）。行の大会で当てる
   * 「年」: 値は行の日付の年の新しい順。案は「その対局の動画のどれかの日付がその年」（年をまたぐ対局は両方の年で当たる）。年をまたぐ行の件数と例を報告に書く
   * 「公開」: 「無料」はメンバー限定でない動画が1本でもある行、「メンバー限定」はメンバー限定の動画が1本でもある行（両方に当たる行がある）。件数を報告に書く
   * 「配信」: 「ライブ」は段「ライブ」と同じ判定（`is_live`）の動画が1本でもある行、「動画」は段「動画」と同じ判定の動画が1本でもある行
   * 「ステージ」: 「決勝」は段「決勝」と同じ判定（`p.slug == FINAL_SLUG`）
   * 「★お気に入り」: 値は「お気に入りの選手」1つ（pro/ と同じ）。pro/ の★（localStorage の `mj:favorites`、値は `[{"slug", "name"}]`、`assets/pro.js` の `FAV_KEY`）を読むだけで書かない。行の対局者（実況・解説は含めない案）に★の `name` が入っている行だけを出す。URL には載せない。localStorage が使えない・★が0人のときの出し方は pro/ のトップにそろえる
   * 当て方に要る値は、行の `data-info` の文字から推さず、行に専用の data 属性で焼き込む案（生成の段で判定が決まっているため）
* URL: `?q=`・`?player=`・`?staff=` は今のまま働かせる（pro/ の個別ページ・AI 検索からのリンクがある）。新しい条件は pro/ の絞り込みの URL と同じ考え方で、カテゴリごとのキーに値を「,」でつなぐ形（キーの名前は Code の案）
* タイトル戦・期のページ: `build_picker()` の ▾・シート・スクリム・JS の結び付けを外し、題名を同じ文字の見出しにする（パンくずは今のまま）。個別ページは今もプルダウンが無いので変えない
* 0件のときは今の検索の0件と同じ出し方
* 最小の画面幅 360px で検索欄の段が折り返さない・はみ出さない（docs/notes/design.md「最小の画面幅」）。暗い配色でも見えること
* `.mj-saikyo-n-picker`・`.mj-saikyo-n-sheet` は最強戦の年度ページも使う。CSS を消さず、live/ から使わなくなるだけにする
* docs/notes/live-page-design.md の「トップ・タイトル戦・期」と「2-8」の節、docs/notes/design.md の該当行を、新しい形に直す

手順

1. 関係する issue（「放送対局」「絞り込み」「#362」「#695」で、クローズ済みを含む）を検索し、同じ論点の open issue があれば着手中のコメントを書いてそこで扱う。無ければ起票してから着手する。未マージの work/ ブランチとの重なりを `git branch -r --no-merged origin/cloudflare` で確かめる
2. 上の決定と前提の形に直す（`scripts/generate_live_pages.py`・`assets/live.js`・`style.css`）。分岐（6つの条件の当て方・年をまたぐ行・公開の両方に当たる行・★の一致・URL の読み書き・今の `?player=`・`?staff=`・`?q=`）は `scripts/tests/`（`scripts/tests/js/live.test.js` を含む）に検査を足す。docs を直す
3. 確かめ: テスト。live/ を作り直して、差分がトップ・タイトル戦・期のページ（と共通の CSS・JS）だけで、個別ページ・最強戦・pro/・title/ の生成物が変わらないことを見る。条件ごとの当たる件数の表（6条件の値ごと）を報告に書く。headless Chromium（UA に mj-internal）で 360px・1280px、明るい・暗い配色の、トップの絞り込みなし／「タイトル戦: 十段戦」と「ステージ: 決勝」／「公開: 無料」と「年: 2025」／★お気に入り（テスト用に localStorage へ2人を入れる）／シートを開いたところ／タイトル戦のページ／期のページ、の画面写真をログのフォルダに残す。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行い、プレビューで止まる

止まる条件

* 決定に無い形を選ぶ必要が出た（6つの条件以外を足す・値を変える・タイトル戦や期のページに検索欄や絞り込みを置く、など）。そこまでの形を作業ブランチに残し、画面写真と選択肢を報告に書く
* live/ のトップ・タイトル戦・期のページ以外（個別ページ、最強戦の年度ページなど `.mj-saikyo-n-*`・`.mj-houou-sheet` を使うページ、pro/・title/）の生成物や見え方が変わる
* `?q=`・`?player=`・`?staff=` のリンクの動きが変わる
* 360px で検索欄の段が折り返す・はみ出す
* テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/generate_live_pages.py`・`assets/live.js`・`style.css` の同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1207-flt-live
- ログ: https://github.com/retroeater/mj/blob/work/1207-flt-live/docs/logs/CHAT-1207-FLT-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-flt-live
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a537713d）: https://github.com/retroeater/mj-logs/tree/main/guide/a537713d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a537713d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a537713d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a537713d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a537713d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a537713d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a537713d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

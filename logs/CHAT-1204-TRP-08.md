# CHAT-1204-TRP-08

- 着手日時: 2026-12-04
- 対象issue: 起票する（title/ の検索結果を行の形にそろえる）
- ブランチ: work/1203-trp
- 着手時HEAD: 70cb1e085

## 指示

【Claude作成】Claude Code 向け指示：title/ の検索結果を、ほかの検索と同じ「行」の形に作り替え、プレビューで止まる
Chat-Ref: CHAT-1204-TRP-08
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1203-trp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-trp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
title/ の入口の検索の結果は、大きな写真のカード（2列）で出ていて、最強戦 対戦成績（saikyo/vs/）や鳳凰戦などの個人成績の検索の「行」の形と違う。検索結果だけを行の形にそろえ、プレビューまで作って止まる。
決定（2026-12-04、平野さん）

* title/ の検索結果を、最強戦 対戦成績や鳳凰戦などの個人成績の検索と同じ「行」の形にそろえる
* 行の形にするのは検索結果だけ。入口の現タイトルホルダーと、年を選んだときの優勝者は写真カードのまま（2026-11-04 の TTL の決定を保つ）
* 行は「丸い写真・名前（所属・期）・右端の値・開く印」。右端は決勝の出場回数（例「決勝12回」）
* 行を押したら、今と同じくその行の下に出場した期の一覧を開く（「最近見た選手」に入れる条件〈開いたとき・最近見た選手から開いたとき〉、検索の結果が1人のときに自動で開く動き、キー操作、✕ は今のまま）
* マージはプレビュー（PC と iPhone）を見てから決める
* この作り替えの issue を起票する（起票の前に同じ論点の issue を検索する）

前提（チャット側。平野さんの決定ではない）

* 行の部品は、鳳凰戦などの個人成績・saikyo/vs/ の検索結果の行の実物（HTML・CSS の class と場所）を Code が確かめて写す（要確認）。title/ と最強戦・鳳凰戦の JS・CSS は共通化していない（docs/notes/title-pages.md「検索」）ので、今回も共通化しない案。写せない所は合わせ方と理由をログに書く
* 名前の後ろの所属・期は、title/ の「最近見た選手」の行（TRP-01）と同じ出し方に合わせる。連盟の外の選手の出し方も同じ
* 決勝の出場回数は、今の検索データ（`title/search.json`）から数えられる見込み（要確認）。`title/search.json` の形を変えるときは、読む側（`git grep` で `search["p"]`・`["m"]` など、`scripts/generate_ask_data.py` を含む）も一緒に直し、テストで確かめる（TRP-01 で形を変えて ask_data の生成が落ちた件の再発防止。PRP 系列からの依頼）
* 「最近見た選手」の行（右端は最後の出場年）はこのまま。検索結果の行と並ぶので、見た目の違いがあればログに書く

手順

1. 確かめて `## 経過` に書く（食い違えば止まる）: 写す行の部品（ページ・class・HTML・CSS の場所と行番号）／`assets/title.js` の検索結果の描画と期の一覧を開く関数／決勝の出場回数の数え方（どのデータの何を数えるか、同じ期に2回出ることがあるか）／`git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変えるファイルの同じ行・関数・節を変えていないか
2. 起票する（題は「title/ の検索結果を行の形にそろえる」の趣旨。本文に上の決定を書く）。決定のとおり作る。テスト（TRP-02 で足した node の検査を含む）を回し、docs/notes/self-review.md のとおりレビューする。push してプレビューを用意し、次の見え方を `## 経過` に書く: 結果が1人（自動で開く）・2〜4人・多いとき（「佐々木」「山田」など）／いちばん長い名前／決勝の出場回数がいちばん多い選手／連盟の外の選手／写真の無い選手。幅 360px・390px と PC 幅、明るい配色と暗い配色
3. docs を直す: docs/notes/title-pages.md「検索」の検索結果の節を、行の形に書き換える（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる。同じ趣旨の記述は置き換え・拡張してよい）。docs/decisions/title.md に上の決定を足す。起票した issue に着手中のコメント

止まる条件

* 手順1の前提が実物と食い違う、他セッションの着手中コメントがある
* 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 差分が次の範囲を超える: `assets/title.js`、title/ の CSS、title/ を生成するスクリプトとそのテスト、生成物の title/ のページと `title/search.json`、`title/search.json` を読む側（形を変えたときだけ）とそのテスト・生成物、docs/notes/title-pages.md、docs/decisions/title.md、ログ。入口の現タイトルホルダー・年を選んだときの優勝者の写真カードの見た目が変わる差分が出たら止まる
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない。起票した issue の番号を書く）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-TRP-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。同じ Chat-Ref のコミットなし
- 作業ブランチ: origin/work/1203-trp（70cb1e085）は origin/cloudflare の祖先（マージ済み）。ローカルの work/1203-trp も祖先なので、cloud-sessions.md「作業ブランチの用意」の「ローカルにあり origin/cloudflare の祖先」のとおり `git merge --ff-only origin/cloudflare`（すでに最新）で続けた
- 同じ目的の issue: `search/issues` で「検索結果 行」「title 検索 カード」「title/ 検索結果」を検索し、無し（#667〈title/ の告知動画の撮影スクリプトが今の部品を見ていない〉は関係する。下の「読む側」）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の12本。自分の work/1203-trp を除く）: コミットの件名とログに title/ の検索の作り替えは無い。この指示で触る予定のファイル（`assets/title.js`・`style.css`・`scripts/generate_title_pages.py`・title/ の生成物・`docs/notes/title-pages.md`・`docs/decisions/title.md`）を変えるブランチは無い（`scripts/lib/` を変えるのは work/1115-rsc-autowrite〈`candidates_book.py`・`sheets_write.py`〉と work/1204-prp〈`other_book.py`〉で、触らないファイル）

### 手順1: 実物の確かめ

- 写す行の部品（saikyo/vs/ の選手名の候補）:
  - 入れ物: `saikyo/vs/index.html` の `<ol id="saikyo_vs_suggest" class="mj-saikyo-n-match mj-saikyo-n-rows mj-saikyo-n-champions mj-saikyo-n-suggest">`（`generate_saikyo_pages.py` が書く）
  - 行: `assets/saikyo.js` の `applySuggest()`（561〜595行）が `<a class="mj-saikyo-n-row mj-saikyo-n-row-link">` に `buildAvatar()`（351行、写真 40px。無ければ頭の1字の丸 `.mj-saikyo-n-avatar.is-initial`）・`nameWithSub()`（374行、`.mj-saikyo-n-name`）・右端の値 `.mj-saikyo-n-place`（「12人」「3回」）・`chevron()`（57行、`.mj-saikyo-n-chev` の ›）を並べる
  - CSS（`style.css`）: `.mj-saikyo-n-match`（1895行、面）・`.mj-saikyo-n-chev`（1936行）・`.mj-saikyo-n-rows`（1968行、行の間の線）・`.mj-saikyo-n-row`（1978行、高さ 56px・間 12px・左右 16px）・`.mj-saikyo-n-avatar`（2024行）・`.mj-saikyo-n-name`（2039行）・`.mj-saikyo-n-place`（2065行、13px 灰色）・`a.mj-saikyo-n-row-link`（2137行、押したときの地・フォーカスの枠）・`.mj-title-rows > li:first-child`（2156行、先頭の線を消す）。開閉の印 `.mj-saikyo-n-toggle`（2197行、▾、開くと180度回す）もある（最強戦トップの検索の結果の見出しの行 `.mj-saikyo-n-hit-toggle` 用。今はどの JS・HTML からも使われていない）
  - title/ の大会ページの行（`title/houou/index.html` など）はすでに同じ面と行（`mj-saikyo-n-match mj-saikyo-n-rows mj-title-rows`・`.mj-saikyo-n-row`）を使っている。body の `.mj-title-n-page` も `a.mj-saikyo-n-row-link` の規則の対象に入っている
  - 鳳凰戦などの個人成績（`assets/league.js` の `render()`、340〜366行）の候補の行は `.mj-houou-suggest-item`（写真 32px・名前と「（東京・30期）」・右端の値。開く印は無い）。title/ の最近見た選手はこちらの形（`assets/title.js` の `recentItem()`、388行）
- `assets/title.js` の検索結果の描画と期の一覧: `applyFilter()`（465行）が当たった選手ごとに `buildPlayer()`（306行）を呼ぶ。`buildPlayer()` はボタン `.mj-title-result-toggle` に `buildPhoto()`（267行、名前入りの写真カード）と画面外の名前を入れ、直後に `buildEntries()`（246行、期の一覧 `ol.mj-title-result-periods`、期1件が横長のカード `a.mj-title-result-period`）を置く。開閉は `setOpen()`（301行）、ほかを閉じて写真の位置を保つのが `closeOthers()`（285行）。押して開いたときだけ `remember()`（最近見た選手）。結果が1人のとき・最近見た選手から開いたときは `openTarget()` で開く（513行）。並びは名前の完全一致 → 前方一致 → それ以外、同じ組は当たった期の多い順
- CSS（title/）: `style.css` の「検索結果(#364)」の節（2903〜3105行ごろ）。`.mj-title-results-list` は入口の写真カードの並び `.mj-title-holders` とグリッドの規則を共有（2745行）、名前の帯 `.mj-title-result-name` は `.mj-title-holder-name` と共有（2822行）
- 決勝の出場回数: `title/search.json` の `p` の3つ目（`[[m の添字, 順位], ...]`）の件数。`build_search_data()`（`generate_title_pages.py` 1130行）が「タイトル」シートの1行1名の決勝結果から作る（1件＝決勝に1回出た）。今の生成物で、同じ選手が同じ期に2回入っているものは0件（583人・366期）。いちばん多いのは荒正義の33回。`title/search.json` の形は変えずに数えられる（読む側〈`scripts/generate_ask_data.py` など〉は直さない）
- 「決勝N回」の N: 当たった期の数（開いたときに並ぶ期の数）にする。名前だけで探したときは決勝の出場回数そのもの。「鳳凰 佐々木」のように大会名などを足して絞ったときは、開いて並ぶ期の数と合わせる（並びの「当たった期の多い順」とも合う）
- 読む側: `scripts/promo_video/title/capture.mjs`（#667 の告知動画の撮影）が `.mj-title-result-toggle` と `a.mj-title-result-period` を見ている。この2つのクラスは残す
- 0件・読み込みの失敗の知らせ・大会名のリンク（`.mj-title-results-taikai`）は変えない

## 報告

- 状態: 対応中
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1204-TRP-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fa2dd83e）: https://github.com/retroeater/mj-logs/tree/main/guide/fa2dd83e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

# CHAT-1203-LVP-75

- 着手日時: 2026-12-03
- 対象issue: #695
- ブランチ: work/1203-lvp
- 着手時HEAD: 00c214b7e

## 指示

【Claude作成】Claude Code 向け指示：live/ のトップの行と個別ページの「他の対局」を、最後の動画の日付の順・最初〜最後の日付の表示にする（#695 の live/ 側）
Chat-Ref: CHAT-1203-LVP-75
マージ: 判断待ちで止まる（プレビューで日付の見え方を確かめてから決める）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1203-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#695（放送対局の日付の並びを live/・pro/ でそろえる）のうち、live/ の2か所を案 D に直す。pro/ の個別ページの「放送対局」の欄は PRP 系列の別の指示で直すので、この指示では変えない。
決定（2026-12-03、平野さん）

* #695 は案 D にする。並びは最後の動画の日付（今の「更新」の日付）の新しい順にし、日付は最初と最後の両方を出す。最初と最後が違うときは「2026年5月2日〜5月18日」の形、同じ日なら日付は1つにする
* 対象は3か所（live/ のトップ・live/ の個別ページの「他の対局」・pro/ の個別ページの「放送対局」の欄）で、3か所を同じ規則にそろえる。pro/ から live/ に移っても、順と日付が変わらないようにする
* 判断の材料は CHAT-1203-PRP-48 の比べの表（公開の965対局のうち68%で、最初と最後の動画の日付が違う）
* マージはプレビューを見てから決める（判断待ちで止まる）

前提（チャット側。平野さんの決定ではない）

* 日付の幅の書き方はチャット側の案で、プレビューで平野さんが確かめる
   * 同じ年なら、「〜」の後ろの年を省く。同じ月でも月は残す（例「2026年5月2日〜5月18日」）
   * 年をまたぐときは、両方とも年から書く（例「2025年12月28日〜2026年1月5日」）
   * 最初と最後が同じ日なら、日付は1つ（例「2026年5月2日」）
   * 書き方は live/ の既存の日付の形（「2026年8月27日」、判断 LP-09）に合わせ、関数は1つにまとめる。pro/ も後で同じ形にするので、pro/ の生成からも呼べる場所に置く（置き場所は Code が決めてよい。報告に書く）
* トップの行に今付いている「更新」（例「2026年1月31日更新」）は外す。範囲を出せば最後の日付が分かるため
* 「最初」と「最後」の日付は、今の「ページの日付」（ページ内で最も早い動画の日付）と「更新」の日付（最も新しい動画の日付）をそのまま使う。ライブは配信日、それ以外は公開日（docs/notes/live-page-design.md の判断 LP-09 の節。要確認）
* 今の形（docs/notes/live-page-design.md。要確認）: トップの行は「更新」の日付の降順で、日付は「〜更新」。個別ページの「他の対局」（最新4件＋「すべて見る」）は、ページの日付（最初の日付）の降順
* 対象外（今のまま）: トップの段（ライブ・動画・決勝）のカード、タイトル戦・期のページの行（「〜更新」）、個別ページのヒーロー、検索に入れる日付。対象外の箇所で同じ関数を使っていて、一緒に変わってしまうときは、対象外の側を今のままに保つ
* pro/ の生成（`pro_pages`）が live/ と同じ並びや日付の関数を使っているかは確かめていない（要確認）。共用していても、pro/ の出力はこの指示では変えない

手順

1. `assets/live.js` と live/ の生成（`scripts/generate_live_pages.py`・`scripts/lib/live.py`。要確認）で、トップの行・「他の対局」の並びと日付の今の作り（関数名と行番号）を確かめ、ログの経過に書く。前提の「今の形」と食い違えば止まる。pro/ の生成と共用している関数があれば、関数名を書く
2. 決定と前提のとおりに直す。日付の幅の書き方にテストを足す（同じ日・同じ年・年をまたぐ）。全件で生成し直し、変わった対局ページの数と、最初と最後の日付が違う対局の数を報告する。後者は CHAT-1203-PRP-48 の比べの表の数（そのログの `## 報告` か経過から引用する）と比べる。直した後の表示の例を、同じ日・同じ年・年をまたぐの3種類について1件ずつ、URL の path と表示で書く
3. docs/notes/live-page-design.md（並び・ページの日付・2-8 のトップ・「他の対局」の節）と docs/decisions/live.md に、この決定を書く。追記先の今の内容を読み、同じ趣旨の古い記述は置き換える。矛盾していて、どちらが正しいか判断が要るときだけ止まる。#695 に、この指示の Chat-Ref・決定・live/ 側の直しと、pro/ 側が残っていることをコメントする（本文・状態・ラベルは変えない）。作業ブランチのプレビューを用意して止まる

止まる条件

* 前提の「今の形」が実物と食い違う
* 同じ論点（#695・live/ の日付の並び）について、ほかのセッションが着手中のコメントを書いている
* 生成し直した差分に、対象外の箇所（段のカード・タイトル戦と期の行・ヒーロー・pro/ のページ）の変更が含まれる。ただし生成時刻など、毎回変わる行は除く
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* 未マージの work/ ブランチが、`assets/live.js`・live/ の生成・docs/notes/live-page-design.md の同じ関数や節を変えている、または取り込みで衝突する。同じファイルの別の箇所の変更なら止まらず、ログに書く

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-LVP-75.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- Chat-Ref の重複: `git log --all --grep="CHAT-1203-LVP-75"` は0件。`LVP` は既存の系列（LVP-74 まで）で、最初の指示ではない
- 作業ブランチ: work/1203-lvp はローカル・リモートとも無し → `git checkout -b work/1203-lvp origin/cloudflare`
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0. 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- #695: open。最後のコメントは CHAT-1203-PRP-48 の「判断待ち」（比べの表）。live/ の日付の並びについて他セッションの着手中コメントは無い
- 0章ゲート（未マージの work/ ブランチ）: `assets/live.js`・`docs/notes/live-page-design.md`・`docs/decisions/live.md` を変えているブランチは無い。
  `scripts/generate_live_pages.py` は `work/1101-prp-pub` と `work/1203-prp-yt` が同じ差分（選手のカードの行き先を pro/ に、`build_player_card`・`staff_cards`・`build_individual` の引数 `slugs`・`page_outputs`）を持つ。
  今回変える関数（`build_page_card`・`build_page_row`・`page_date_order` の隣・`build_top`）とは別。`build_individual` は両方が触るが、向こうは引数と対局者・実況解説のカードの行、こちらは「他の対局」の並びの1行で別の箇所（コードのコミットを試しに作って `git merge-tree` で確かめ、両ブランチとも scripts は衝突なし）。
  `work/1203-prp-yt` との衝突は `houou/results/小笠原樹.json` で、origin/cloudflare との間に元からある（今回の変更と無関係）
- 手順1（今の作り、origin/cloudflare 00c214b7e の `scripts/generate_live_pages.py`）。前提の「今の形」と一致:
  - トップの行: `build_top()`（1192 行付近）が `sorted(pages, key=(p.updated, p.key), reverse=True)` で並べ、`build_page_row()`（788 行）が `date_label(page.updated)` に「更新」。`Page.updated`（199 行）は動画の `sort_date` の最大
  - 「他の対局」: `build_individual()` の `page_date_order()`（919 行。`(p.date, p.key)` の降順）で並べ、`build_page_card()`（738 行）が `date_label(page.date)`。`Page.date` は `dated_video`（`sort_date` の最小）の日付
  - `sort_date` はライブが配信日、ほかは公開日（Video の定義）。`assets/live.js` は並べ替え・日付の表示をしない（絞り込みだけ）
  - pro/ と共用: `generate_pro_pages.py` が `live_pages.page_date_order()`・`live_pages.date_label()`・`search_text()`・`load()` を使う。`build_page_card`・`build_page_row` は使わない
  - `build_page_row()` は期のページの行（「更新」のまま残す側）でも使う。`page_date_order()` はタイトル戦のページの期の行（最新の対局の選び）でも使う
- 手順2（実装）: `page_date_order()`・`date_label()` は pro/ とタイトル戦のページが使うので変えず、次を足した
  - `date_span_label(first, last)`: 日付の幅の書き方。置き場所は `scripts/generate_live_pages.py` の `date_label()` の隣（pro/ の生成は既に `live_pages.date_label()` を呼んでいるので、同じく `live_pages.date_span_label()` で呼べる）
  - `updated_order(pages)`: `(p.updated, p.key)` の降順。トップ（`build_top()` の並び）と「他の対局」で使う
  - `build_page_row()` に `span`（既定は偽）を足し、トップだけ真にして「更新」の代わりに幅を出す。期のページの行は今のまま
  - `build_page_card()`（「他の対局」だけが使う）の日付を幅に
  - 対象外: 段のカード（`page_tile`、`video.sort_date`）・ヒーロー（`page.date`）・検索に入れる日付（`search_text`）・タイトル戦の期の行・`date_range()` は変えていない
- テスト: `DateSpanTest`（同じ日・同じ年・年をまたぐ・並び）と `RowDateTest.test_top_row_and_card_span` を足した。全体 2448 件 OK。
  修正前の `generate_live_pages.py`（origin/cloudflare）に差し替えると新しい5件が落ちることを確かめた
- docs: `docs/notes/live-page-design.md` の 2-6（並び・ページの日付）・2-8（トップの行）・2-10（行の日付）の記述を案 D に置き換えた（古い「他の対局はページの日付の順」「トップの行は〜更新」を消した。矛盾で判断が要るものは無し）。`docs/decisions/live.md` に決定を足した
- 生成（シートの鍵はこの環境に無いので `regenerate-page.yml` で実行。起動前に実行中のワークフローが無いことを確かめた。生成はシートを読むだけで書かない）
  - 1回目の dry_run は `compare_ref=cloudflare` が無効な参照で失敗（`fatal: invalid reference: cloudflare`。checkout に `cloudflare` のローカルブランチが無いため）。`origin/cloudflare` で再実行して成功
  - 新旧のコード（origin/cloudflare 00c214b7e と作業ブランチ）を同じデータで生成した比べ: 中身の違うファイル 936 件 = `live/index.html` と個別ページ 935。期・タイトル戦のページは 0 件
  - 本実行（fa8dba1cf `chore: regenerate live/ …`）: 937 ファイル = 個別ページ 935・`live/index.html`・`sitemap-live.xml`（lastmod が 2026-12-03 に。生成が導出したもの）
  - 個別ページの差分は「他の対局」のカード（`mj-video-card-*`・`<li>`・`<a>` の並び替えと日付）だけ。ヒーロー・対局者・実況解説・動画のカード・段は変わっていない（差分の行を種類ごとに数えて確かめた。見出し「〇〇の他の対局」の行は同じ内容が並びの都合で -/+ に出るだけ）
  - `live/index.html` の差分は `data-info` の行（965）だけ。段は変わらず、「更新」は 0 件
  - 変わった対局ページ: 935（公開 965 のうち。残りは他の対局が無い・並びと日付が同じページ）
  - 最初と最後の日付が違う対局: 658 / 965。CHAT-1203-PRP-48 の比べの表（D-12 の「規模」: 公開の965対局のうち658（68%））と同じ数。うち年をまたぐもの 30
  - 表示の例（トップの行）:
    - 同じ日: `/live/oui/51/f.html` 「2026年11月29日」
    - 同じ年: `/live/ourai/12/b8-a.html` 「2026年8月29日〜12月2日」
    - 年をまたぐ: `/live/joryu-nihon-series/2024/f.html` 「2024年3月31日〜2026年4月4日」
- レビュー（新しい文脈のサブエージェント、1回目）: 対象は scripts と設計メモ・決定の差分。観点は正しさ・対象外の箇所・テスト・文書と実装の食い違い
  - 中: 新しいテストが部品だけで、つなぎ込み（`build_individual` の並び・`build_top` の `span=True`・期のページの行が「更新」のまま）を押さえていない（mutation 3件で全件が通った）→ `TopRowsTest.test_wiring_updated_order_and_span` を足した。同じ3件の mutation がどれも落ちることを確かめた
  - 低2件（設計メモの「期の行」の語・参照先 2-8→2-6）→ 直した
  - 情報: `updated_order` の「同じならキー」は時刻まで同じときだけ効く（`updated` は時刻付き）。差分の前からトップの並びが同じ性質で、退行ではないので変えていない。`generate_pro_pages.py` の docstring「live/ のトップの「更新」の順」は pro/ をそろえる指示で直す対象
  - 2回目のレビューは行っていない（指摘は全て対応し、検証の証跡がそろったため）
- テスト: `python3 -m unittest discover -s scripts/tests` 全体 OK（2449 件）
- `work/1203-prp-yt`・`work/1101-prp-pub` とは: scripts は衝突なし。`live/` の生成物はこのブランチと向こうの両方が作り直しているので、後からマージする側は生成ページの衝突になる（branch-operations.md の「生成物を含む作業ブランチを取り込む」で再生成して解く型）
- #695 にコメント（Chat-Ref・決定・live/ 側の直し・pro/ 側の残り。本文・状態・ラベルは変えていない）
- 日付の幅の関数の置き場所: `scripts/generate_live_pages.py` の `date_span_label()`（`date_label()` の隣）。pro/ の生成は既に `generate_live_pages` を `live_pages` として読んでいるので `live_pages.date_span_label()`・`live_pages.updated_order()` で呼べる
- 雛形の行の欠け: なし

## 報告

- 状態: 判断待ち / 続き: CHAT-1203-LVP-76
- ブランチ: work/1203-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1203-lvp/docs/logs/CHAT-1203-LVP-75.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-lvp
- 確認用URL: プレビューあり（URL は最終報告）。確認したページ: live/ のトップ（検索したときの行）と個別ページの「他の対局」。この版で見える印: live/ のトップで「加護優愛」と検索すると、`ourai/12/b8-a.html` の行の日付が「2026年8月29日〜12月2日」で「更新」が付かない（版ごとのプレビューの HTML で確かめた。`/live/ourai/12/f.html` の「他の対局」のカードにも同じ日付）
- マージ: 未（平野さんの判断待ち。プレビューで日付の見え方を見てから決める）
- issue: #695（コメントのみ）
- 判断が必要なこと:
  - プレビューで日付の幅の書き方（同じ年は「〜」の後ろの年を省き月は残す・年をまたげば両方とも年から・同じ日は1つ）を見て、マージしてよいか
  - 並びの同点: 「最後の動画の日付」は時刻まで比べる（今のトップと同じ）。日単位で同じならキー順にしたいかは未決（今のままにした）
- 未確認の項目: 本番での見え方（マージ前のため）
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

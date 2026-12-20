# CHAT-1204-PRP-70

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp（マージ済みのローカルを origin/cloudflare へ fast-forward）
- 着手時HEAD: 868c83bff（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の比較ページの見出し・表の見せ方・値の行き先を直し、Google カレンダーの追加を案Bにし、PRP-53 のレビューの残りを直してマージする Chat-Ref: CHAT-1204-PRP-70 マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、公開中のページの生成物が変わらず〈差は pro/ の中だけ〉、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること） 貼る時機: いつでも（CHAT-1204-PRP-69 は完了・マージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開の前に入れると決めていた残りのうち、比較ページの直し・Google カレンダーの追加の直し・CHAT-1203-PRP-53 のレビューの残りを入れる（2026-12-04 の平野さんの決定の順の3つ目）。pro/ は未公開のまま。
決定（平野さん）
比較ページ（2026-12-04）

* 見出しは「選手比較」（今の「選手を比べる」から替える）
* 選んだ後のカードの「変更」のボタンは残す（CHAT-1204-PRP-69 で残したまま）
* 表で値の大きい方（良い方）の太字の強調はやめる
* 値のリンクの青字はやめ、ふつうの文字の色のままにする（押して移れる動きは残す）
* 「役職」の行は比べる項目から外す
* 表の見出しの「項目」の文字は外す
* 値を押したときの行き先: 所属は「連盟プロ」をその所属で絞り込んだ一覧、入会はその入会期で絞り込んだ一覧、段位はその段位で絞り込んだ一覧（ほかの行の行き先は今のまま） Google カレンダー（2026-12-04）
* 個別ページの「出演予定をカレンダーに追加（自動更新）」の「Google カレンダー（PCのみ）」の行は、`https://calendar.google.com/calendar/render?cid=` の後ろにその選手の `webcal://ryoei.pro/pro/<slug>/plans.ics` を URL 符号化して付けたリンクにする（案B）。今の空の追加画面（`…/r/settings/addbyurl`）へのリンクは置き換える。新しいタブで開く今の動きと、行の文言・並びは今のまま。平野さんが PC で白鳥翔の URL を開き、Google カレンダーの「カレンダーを追加」の確かめに `webcal://ryoei.pro/pro/sho.shiratori.23/plans.ics` が出ることを確かめた PRP-53 のレビューの残り（2026-12-04）
* 公開の前にマージできるものとして、PRP-53 の所見のうち「第1弾の中で直してよい」ものを直す このマージは承認済み（上の条件つき。2026-12-04）

前提（チャット側。平野さんの決定ではない）

* 「選手比較」は、比較ページの h1・ページのタイトル・パンくず・`COMPARE_TITLE` を使う所すべてにそろえる。個別ページ・トップの入口（VS のアイコン）の読み上げの名前・title も「選手比較」にする。description（`COMPARE_DESCRIPTION`）の文は変えなくてよい
* 所属・入会・段位の行き先は、個別ページの名前の面のチップ（`generate_pro_pages.py` の `face_chips()`）と同じクエリ（`?place=`・`?joined=`・`?rank=`）の pro/ のトップにする。値の書き方の違い（入会の「23期」とクエリの期の数など）は face_chips() と同じ作り方で合わせ、書き写しを増やさない（JS で作るなら、compare.json に行き先のクエリを載せるなど、生成側の1か所から出す形を選んでよい）
* 「役職」を外したら、compare.json の `posts` と、使われなくなるコード・テスト・CSS も外す
* PRP-53 の所見（ログ `docs/logs/CHAT-1203-PRP-53.md` の「所見の表」F-1〜F-29）は、1件ずつ今の cloudflare で直っているかを確かめ、表にしてログに書く（直っている・今回直した・直さない〈理由〉）
   * 今回直すのは、区分が「第1弾」「第1弾（残りの作業）」「第1弾（同上）」のもので、まだ直っていないもの
   * 直さないもの: 区分が「第2弾（年表）」（F-7・F-12・F-28）と「公開の段」（F-4・F-14・F-15・F-16）のもの
   * F-24（英字が変わったときの予定の URL）は、仕様の文（`docs/notes/pro-pages.md`）に「slug が変わると旧 URL は 404 になる」と一言足すだけにし、転送の表に .ics を載せるかは「判断が必要なこと」に書く
   * F-26 は、`check_unused_names.py` の説明に利用先（役職・書籍・道場部）を足すだけにする（動きは変えない）
   * 直すと公開中のページの生成物が変わるもの・決定と食い違うものは直さずに書く
* 記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-70）の節を足し、`docs/notes/pro-pages.md` を直す。#641 にコメントする

手順

1. 比較ページと Google カレンダー: 上の決定を入れる。テストを直す・足す（行き先の URL・「役職」の行が無いこと・強調の class が付かないこと・Google カレンダーのリンクの URL）
2. PRP-53 の残り: 所見の表を作り、直すものを直す。所見ごとにテストを足す（表の「直しの案」にテストがあるもの）
3. 確かめとマージ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）。作業ブランチの ref で pro/ を作り直し、公開中のページの生成物が変わらないことを確かめる（サイトマップの `<lastmod>` の揺れが出たら、origin/cloudflare の版に戻すコミットで消す）。比較ページを 390px の明るい配色で1枚スクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-70/` に置く。条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の pro/ が noindex のままかを確かめる

止まる条件

* 上の手順3 のテストの止まる条件
* 公開中のページの生成物に差が出た
* 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。所見の表は `## 経過` に全件で書き、「判断が必要なこと」には平野さんの判断が要るものだけを書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-70.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。指示欄の末尾は指示文の最後の行と一致。PRP（3文字）は既存の識別子の続き
- 作業ブランチ: work/1204-prp はマージ済み（origin/cloudflare の祖先）。ローカルを `git merge --ff-only origin/cloudflare` で 868c83bff へ
- 着手コメント: #641 に他セッションの着手中のコメントが無いこと・open であることは確かめたが、着手中のコメントを出し忘れた（完了の時点で気づき、完了のコメントだけを出した）
- 0章ゲート: 触る予定のファイルを変える未マージの work/ ブランチは `origin/work/1115-rsc-autowrite`（2026-12-01、判断待ちの RSC-31）だけで、`scripts/check_unused_names.py`（`NAME_RESOLVERS` に3行）。F-26 はこのファイルの説明を足す所見なので、今回は触らずに「判断が必要なこと」へ回した（ほかの所見・比較ページ・カレンダーは重ならない）
- 指示文と実物の食い違い: 指示文は所見を「F-1〜F-29」とするが、PRP-53 のログの所見の表は F-1〜F-39 まである。区分の規則で直すのは F-1〜F-29 の範囲だけにし、F-30〜F-39 は今の状態だけを下の表に書いた（直すかは「判断が必要なこと」）
- 指示文の前提「個別ページ…の入口（VS のアイコン）」: 個別ページには比較ページの入口が無い（2026-12-04 の決定で外した。`test_entries` が確かめている）。トップの VS のアイコンの説明と読み上げの名前を「選手比較」にした（`COMPARE_TITLE` の1か所）
- 手順1（6f6f78a32）
  - 比較ページ: `COMPARE_TITLE` を「選手比較」（h1・`<title>`・パンくず・トップの VS のアイコンの title と aria-label）。表の見出しの「項目」は見えない文字に（`visually-hidden`。列の見出しの読み上げを保つ）。太字の強調（`.is-more`、`compareRows()` の `more`・`compareCell()` の score）を外し、値のリンクは `color: inherit`。「役職」の行と `compare.json` の `posts` を外した（個別ページの役職の行は変えていない）
  - 所属・入会・段位の行き先: 生成が `compare.json` の各選手に `filters`（`face_chips()` のクエリから place・joined・rank だけ。`COMPARE_FILTERS`）を書き、`pro.js` の `compareHref()` が `/pro/?<クエリ>` を付ける。値の書き方の写しは増やしていない。入会期は全員にあるので、`compare.json` には全員が入る
  - Google カレンダー: `ICS_GOOGLE_URL = "https://calendar.google.com/calendar/render?cid="` に `urllib.parse.quote(webcal, safe="")`。新しいタブ・文言・並びは同じ
  - テスト: `test_filters_are_the_face_chip_queries`・`test_office_joined_rank_link_to_top_filter`・`test_rows_drop_empty_without_more_mark`・`test_link_is_plain_text_without_more_mark`・見出しの名前と「項目」・Google の URL（`test_sheet_with_and_without_plans`）。origin/cloudflare のコードに新しいテストを当てると 8件が落ちることを確かめた
- 手順2（c5dd75571）: 所見の表（PRP-53 のログの所見の表。状態は今の作業ブランチ）

  | # | 区分 | 状態 | 内容 |
  |---|---|---|---|
  | F-1 | 第1弾（残りの作業） | 直っている | PRP-68 で `_redirects` の pro の区画に `/pro/compare` の行（`RedirectsTest`） |
  | F-2 | 第1弾（同上） | 直っている | PRP-68 で `regenerate.py` の pro_pages の出力に `_redirects` |
  | F-3 | 第1弾（同上） | 直っている | 生成の上限の検査（`count_redirects`）と実物の `_redirects` の並びのテスト（`test_committed_file_has_no_static_line_after_dynamic`） |
  | F-4 | 公開の段 | 直さない（区分） | |
  | F-5 | 第1弾 | 直っている | `load_posts`・`load_books` が `FilteredSheetError` で止める |
  | F-6 | 第1弾（残りの作業） | 直っている | PRP-68 で役職をシートの値のまま |
  | F-7 | 第2弾（年表） | 直さない（区分） | |
  | F-8 | 第1弾 | 今回直した | UID のハッシュに行き先を足し、`merge_plans()` でまったく同じ予定を1つに。テスト `test_uids_are_unique_and_text_is_escaped`・`test_merge_drops_identical_plans`（前のコードで落ちる） |
  | F-9 | 第1弾 | 直っている | 表紙は https だけ |
  | F-10 | 第1弾 | 直っている | 本人ごとに ISBN の集合で重複を見る |
  | F-11 | 第1弾（残りの作業） | 直っている | `check_isbns()` が13桁の数字でない行を飛ばして警告 |
  | F-12 | 第2弾（年表） | 直さない（区分） | |
  | F-13 | 第1弾 | 今回直した | トップの検索欄から絞るときは件数の読み上げを `COUNT_DELAY`（1秒）遅らせ、打つたびに読ませない |
  | F-14・F-15・F-16 | 公開の段 | 直さない（区分） | |
  | F-17 | 第1弾 | 今回直した | 古い HTML のタブのボタンが動かないことを `簡略化:` で残した |
  | F-18 | 第1弾 | 今回直した | トップの `writeUrl()` に `location.hash` |
  | F-19 | 第1弾 | 今回直した | storage のイベントで `e.key === null`（別のタブの `localStorage.clear()`）も読み直す（トップ・☆） |
  | F-20 | 第1弾 | 今回直した | 同姓同名がいない前提を `簡略化:` で残した（`addRecent()`） |
  | F-21 | 第1弾 | 今回直した | コピーのたびに状態の文を一度空にしてから入れる（前は開いたときだけ空にしていた） |
  | F-22 | 第1弾 | 今回直した | `ICS_TZID`・`ICS_OFFSET` |
  | F-23 | 第1弾 | 直さない（理由） | 表紙は大きさの決まった箱（40×58px）の中にあり、読み込みでレイアウトはずれない。`<img>` に width・height を付けると `max-width`・`max-height` と合わせて縦横比の違う表紙が歪む（下の「判断が必要なこと」） |
  | F-24 | 第1弾 | 今回直した（文書） | `docs/notes/pro-pages.md` に「slug が変わると旧 URL は 404」と一言。転送の表に .ics を載せるかは判断 |
  | F-25 | 第1弾 | 今回直した | `read_saikyo_data()` を `functools.lru_cache(maxsize=1)` で1回の生成につき1度だけ読む（予定・「順位を見る」・年表の3か所。呼ぶ側は値を書き換えない）。止める・警告するの扱いは各呼び出しのまま |
  | F-26 | 第1弾 | 直さない（0章ゲート） | 未マージの work/1115-rsc-autowrite が同じファイルを変えている（上の0章ゲート） |
  | F-27 | 第1弾 | 今回直した | `test_pro_books.py`・`test_pro_compare.py` に tests の `sys.path`。直す前は `python3 -m unittest scripts/tests/test_pro_compare.py` が `No module named 'test_pro_favorites'` で落ちることを確かめた |
  | F-28 | 第2弾（年表） | 直さない（区分） | |
  | F-29 | 第1弾 | 今回直した（テスト） | 題の「,」「;」が実際のファイルで逃がされることを `CalendarTest` で（F-8 と同じテスト） |
  | F-30 | 第1弾（文書） | 範囲外・直っていない | `docs/notes/pro-pages.md` の個別ページの面の並びに「年表」が無い |
  | F-31・F-32 | 公開の段 | 範囲外 | |
  | F-33 | 第1弾（決定で先に出す） | 範囲外・直っていない | `assets/top_ask.js` は公開中のトップが読むので、直すと公開中のページの動きが変わる |
  | F-34 | 公開の段（9行は第1弾） | 範囲外・直っていない | `docs/notes/ask-worker.md` 9行の「ほか N名」 |
  | F-35 | 第1弾 | 範囲外・直っていない | `fetch_rakuten_books.py` が前回の JSON を API の後に読む |
  | F-36 | 第1弾 | 範囲外・直っていない | `FETCH_HEADERS` のコメントが「books.check_rows() が見る列」のまま |
  | F-37・F-38 | 別のブランチ | 範囲外 | |
  | F-39 | 第1弾（残りの作業） | 直っている | PRP-68 で転送の Worker の分岐を外した |

  - テスト（手順1・2の後）: Python 2653件 OK。Node ask 243・pros-redirect 7・scheduler 47、失敗 0（AI 検索の player・redo の失敗は無し）
- 記録: `docs/notes/pro-pages.md`（比較ページ・カレンダー・UID・F-24）、`docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-70）の節
- 作り直し: 作業ブランチの ref で `regenerate-page.yml`（target_page `pro_pages`）。success、コミット 2a1ceb9d9（pro/ だけの 1,205ファイル。`_redirects`・`workers/pros-redirect/data.json` は変わらず）。origin/cloudflare との差は pro/・docs/・scripts/・`assets/pro.js`・`style.css` だけで、公開中のページの生成物の差は無い。サイトマップの揺れも無し。style.css の差は `.mj-pro-compare-table` の2つの規則だけ
  - `pro/compare.json` は 169,664 バイト（全員に `filters` が入ったため。前は約 98KB）
  - 2a1ceb9d9 の `Workers Builds: mj`（作業ブランチ）: success
- ブラウザ（Playwright、ローカルの静的サーバ）: 比較ページの `<title>`・h1・パンくずが「選手比較」、表の見出しに見える「項目」は無い、所属・入会・段位のリンクは `/pro/?place=…`・`?joined=42`・`?rank=…` で文字の色・太さ 400、行き先で開くとトップが絞られる（所属: 北陸 → 34名）。トップの検索欄で打つと件数の文は直後は変わらず 1秒後に変わる、`#x` は `?q=` を書いた後も残る。ページのエラー 0
- スクリーンショット: `docs/logs/CHAT-1204-PRP-70/compare-390-light.png`（390px・明るい配色・2人を選んだ状態）
- レビュー（新しい文脈のサブエージェント、2回）
  - 1回目（868c83bff..2a1ceb9d9）: 重要0・軽微5
    - 検索欄の ✕ でも件数の読み上げが1秒遅れる → ✕ はすぐ更新
    - コピーに失敗する経路では空にする書き込みと文の書き込みが同じタスクで1回にまとまる → 文は `setTimeout(0)` で次のタスクに
    - UID は役割を入れないのに、`merge_plans()` は Plan の全部の欄で重複を見るので、役割だけ違う2件の UID が重なりうる → `plan_key()`（日付・種類・時刻・題・行き先）を UID の元と重複の判定の両方に使う（役割が変わっても同じ UID という既存の `test_stable` の考えを保つ）。ハッシュの入力の文字列は前と同じで、生成物の UID は変わらない
    - `.is-more` の検査が style.css 全体 → `.mj-pro-compare-table .is-more` に
    - `compare.json` が約2倍（約 170KB・gzip 約 20KB）→ `docs/notes/pro-pages.md` に値を書いた
    - 直したコミット: c589e34c4（pro/ の生成物は変わらない。UID の入力が同じで、今の予定に UID の重なりが0件のため。作り直しはしていない）
  - 2回目（c589e34c4）: 軽微3（直さない。往復の上限）
    - 役割だけ違う重複は「先の1つ」を残すので、放送の役割の優先（対局者 > 実況 > 解説）と合わない場合がある（今は重複0件）
    - 前からある: コピーの結果を待つ間にシートを閉じて開き直すと、前の結果が出ることがある
    - `.is-more` の検査を絞ったので弱くなった（今の style.css に `.is-more` は無い）
  - テスト（直した後）: Python 2653件 OK、Node ask 243・pros-redirect 7・scheduler 47、失敗 0。c589e34c4 の `Workers Builds: mj`（作業ブランチ）success
- マージ: 1回目の push は cloudflare が先へ進んでいて（abf75f101、別のセッションのログだけ）fast-forward にならず拒否された（何も入っていない）。origin/cloudflare を取り込み（衝突なし、docs/logs だけ）、再 fetch で祖先を確かめて 783c5ec9e を cloudflare へ
  - マージの後の「ページの再生成」「サイトマップの lastmod の同期」は success でコミットは増えていない。本番の `Workers Builds: mj` は success（本番ビルド失敗の検知は skipped）
  - 本番: pro/・pro/<slug>/・pro/compare/ は noindex のまま。本番の比較ページの h1 が「選手比較」、個別ページの Google カレンダーのリンクが `render?cid=webcal%3A%2F%2F…`、本番の pro.js が新しい版であることを確かめた（ブラウザでの見え方は本番では見ていない）

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - F-24: 退会・英字の変更で slug が変わったとき、旧 `pro/<旧slug>/plans.ics` を転送の表に載せるか（今は 404。仕様に一言足しただけ）
  - F-26: `check_unused_names.py` の説明に利用先（役職・書籍・道場部）を足す件は、未マージの work/1115-rsc-autowrite（判断待ち）が同じファイルを変えているので触っていない。そのブランチの扱いが決まった後に入れるか
  - F-23: 書籍の表紙の `<img>` に width・height を付けない（箱の大きさが決まっていてずれない。付けると縦横比の違う表紙が歪む）でよいか
  - 指示文の所見の範囲（F-1〜F-29）の外の F-30・F-33・F-34・F-35・F-36（区分は第1弾など。直っていない）を直すか。F-33 は公開中のトップの `assets/top_ask.js` を変えることになる
  - 放送の予定で、日付・時刻・題・行き先が同じで役割だけ違う2件が来たときに、どの役割を残すか（今は先の1つ。今のデータでは0件）

- エラー: #641 への着手中のコメントを出し忘れた（完了のコメントのみ）

## 報告

- 状態: 完了
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1204-PRP-70.md
- 比較URL: https://github.com/retroeater/mj/compare/abf75f101...783c5ec9e
- 確認用URL: なし
- マージ: 済（783c5ec9e）
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: Google カレンダーの `cid=` のリンクの PC での動き（平野さんの申告値のみ。ここからは検証できない）。読み上げソフトでの件数・コピーの読み上げ（F-13・F-21）。本番のブラウザでの見え方
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md

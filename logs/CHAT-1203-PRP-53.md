# CHAT-1203-PRP-53

- 着手日時: 2026-12-03
- 対象issue: #641
- ブランチ: work/1203-prp
- 着手時HEAD: 6979de9cd

## 指示

【Claude作成】Claude Code 向け指示：pro/ の公開のブランチの差分全体のレビュー（読むだけ。直さない。変わるのはログだけ） Chat-Ref: CHAT-1203-PRP-53 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-prp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開のブランチ work/1101-prp-pub のコードを、cloudflare に入れる前に一度通してレビューする（2026-12-03 の決定「公開のマージとは別に、差分全体のレビューだけの指示を先に出す」）。見つけたことは直さずにログに書き、次の指示（第1弾の組み立て）で直す。公開のブランチには push しない。
決定（2026-12-03、平野さん）

* 第1弾は、CHAT-1203-PRP-52 の案1で入れる（cloudflare から分けたブランチに公開のブランチを merge し、公開の段だけを戻すコミットを1つ足す。公開の日はその戻しを revert する）
* AI 検索のカードの写真と「ほか N件」（`assets/top_ask.js`）は第1弾で先に入れる（PRP-52 の判断の1つ目への回答）
* `/pro/*/plans.ics` には `_headers` で `X-Robots-Tag: noindex` を付ける。公開の後も外さない
* 差分全体のレビュー（この指示）を先に済ませてから、第1弾を組み立てる
* pro/ のトップの「きょう」（今日の誕生日・今日の対局・放送）は外す。サイト全体のトップ（top/）で扱う（同日の「pro/ のトップに乗せる」を置き換え）
* 比較ページ（pro/compare/）への導線は pro/ のトップに置かず、個別ページの「ほかの選手と比べる」からだけにする
* （この指示では上の決定を実装しない。docs/decisions への記録も次の指示〈第1弾の組み立て〉で行う）

前提（チャット側。平野さんの決定ではない）

* 対象: `git diff $(git merge-base origin/cloudflare origin/work/1101-prp-pub) origin/work/1101-prp-pub` のうち、生成物（pro/<slug>/ ほかワークフローが書くページ・JSON・サイトマップ）と docs/logs を除いたもの（PRP-52 では 106 ファイル）。docs/notes・docs/decisions は、コードの説明と食い違う所だけ見る
* 特に見る5コミット（レビュー未済）: a84986e11・3de9e8846・2bae40d82・d166e869e・0b323c0a2（PRP-52 の表1の区分を参照）
* 観点（チャット側の案。足してよい）: (1) 動きの誤り・境界の扱い（空・重複・改名・退会・予定の無い選手・1語の名の選手） (2) 生成する HTML・JSON・.ics・`_redirects` のエスケープと、外から来る値（シート・楽天・YouTube）の扱い (3) 公開中のページ（houou/・ouka/・jwrc/・wrcr/・saikyo/・title/・live/・帰り道・ナビの AI 検索）の動きが変わる所。案1で戻す「公開の段」の箇所（PRP-52「手順2 (a)」の一覧）が漏れなく1つのコミットで戻せるか (4) ワークフロー（`regenerate-page.yml` の楽天の取得・Secret の扱い・push の段）と Sheets API の読み取りの回数 (5) テストが本番のデータに依存していないか・足りないテスト (6) CLAUDE.md「コード規約」に外れる所（`簡略化:` の書き忘れ・後のための抽象化など）
* 重さの分け方: 「マージ前に直す」（誤り・安全・公開中のページの見え方）／「第1弾の中で直してよい」（未公開の pro/ の中だけ）／「後でよい」（体裁・文書）
* 見つけたことの直しの案は、第1弾の組み立ての指示に入れられる大きさ（ファイルと関数、行番号）で書く

手順

1. 公開のブランチ（origin/work/1101-prp-pub）をローカルの別の作業ツリーか detached で取り出し、CLAUDE.md に書かれたテスト（Python・Node とも）を全部回して、件数・失敗・飛ばしたものを表にする。失敗があれば原因を書く（直さない）
2. 上の対象を観点 (1)〜(6) でレビューし、見つけたことを「重さ・ファイル:行・関数・何が起きるか（入力の例）・直しの案・PRP-52 の区分（第1弾／公開の段／別のブランチ）」の表に全件書く。特に見る5コミットは、1件ずつ「見た・問題なし／問題あり」を書く
3. 案1で戻す「公開の段」の箇所の一覧（PRP-52「手順2 (a)」）を実物と照らし、漏れ・余分・戻すと壊れる依存があれば書く。戻しの対象のファイルと関数の確定した一覧を表にする（次の指示でそのまま使う）

止まる条件

* origin/work/1101-prp-pub がリモートに無い、または PRP-52 の時点（1d99c8686）から変わっていて、変わった分がこの指示の対象を大きく変える（docs だけの変更なら止まらず、ログに書く）
* 対象の issue（#641）に他セッションの着手中コメントがある（そのときもログだけのレビューは進め、報告に書く）
* ログのほかに変更が要ると分かった（変えずに報告する）
* 本番・外部の API（Sheets・楽天・YouTube・Anthropic）を呼ぶ実行が要ると分かった（費用と書き込みを避けるため。呼ばずに、呼べば分かることとしてログに書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。表は `## 経過` に全件で書き、「判断が必要なこと」には「マージ前に直す」の件数と、平野さんの判断が要るものだけを書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-53.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾: 指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は4行とも有る
- 同じ Chat-Ref のコミット: 無し
- 作業ブランチ: origin/work/1203-prp はマージ済み、ローカルの work/1203-prp も origin/cloudflare の祖先 → `git checkout work/1203-prp`（既に上）のうえ `git merge --ff-only origin/cloudflare`（6979de9cd）
- origin/work/1101-prp-pub は 1d99c8686 のまま（PRP-52 の時点から変わっていない）
- #641: 最後のコメントは PRP-52 の判断待ち（このセッション）。他セッションの着手中は無し。着手中のコメント: https://github.com/retroeater/mj/issues/641#issuecomment-7368949061
- 公開のブランチは scratchpad の別の作業ツリー（`git worktree add --detach`）で取り出した。外部の API を呼ぶ実行（生成・ワークフロー）はしていない

### 手順1: テスト（公開のブランチ 1d99c8686）

| テスト | 件数 | 成功 | 失敗 | 飛ばした |
|---|---|---|---|---|
| `python3 -m unittest discover -s scripts/tests` | 2,583 | 2,583 | 0 | 0 |
| `node --test 'workers/ask/test/*.test.mjs'` | 243 | 242 | 1 | 0 |
| `node --test 'workers/pros-redirect/test/*.test.mjs'` | 8 | 8 | 0 | 0 |
| `node --test 'workers/scheduler/test/*.test.mjs'` | 47 | 47 | 0 | 0 |

- 失敗の1件: `workers/ask/test/members.test.mjs` がファイルの読み込みの時点で `TypeError: Cannot convert undefined or null to object`（24行 `Object.keys(schedule.members)`）。コミット済みの生成物 `workers/ask/data-schedule.json` に `members` が無い（キーは version・asof・contests・aliases・events・plans だけ。cloudflare と同じ）。公開のブランチに cloudflare を取り込んだとき、cloudflare の毎日の再生成（members を書かない古い生成）の `data-schedule.json` が入ったため。テストが本番の生成物に依存している（下の所見の表）

### 手順2: レビューの進め方

- 対象: `git diff 00c214b7e 1d99c8686` から生成物と docs/logs を除いた 106 ファイル。4つに分けて、新しい文脈のサブエージェントに観点 (1)〜(6) で読ませた（pro/ の生成と Python のテスト／`assets/pro.js`・`style.css` と JS のテスト／AI 検索〈`workers/ask`・`assets/top_ask.js`・予定のデータ〉／ワークフローとスクリプト〈楽天・リンク切れ・転送の Worker・`regenerate.py`〉）。公開中のページへのリンク（成績・title/・live/・帰り道・順位変動・最強戦）と手順3 は自分で読んだ
- 返ってきた所見のうち重いものは自分で実物を確かめた（`FilteredSheetError` が `ValueError` の子であること・0b323c0a2 の `_redirects` に `/pro/compare` が無いこと〈0件〉・Worker のルートが `ryoei.pro/jpml_pros.html*` だけであること・`.mj-houou-player-link:active` の出どころ〈8a033ba88 の merge〉）
- 外部の API は呼んでいない。生成・ワークフローは動かしていない
- cloudflare（6979de9cd）と公開のブランチを `git merge-tree` で合わせると、衝突は生成物の `sitemap-live.xml` 1つだけ（コードの衝突なし）

### 特に見る5コミット

| SHA | 判定 | 内容 |
|---|---|---|
| a84986e11 | 見た・問題なし | 名簿の人で答えるのを、名前の表記の完全一致のときだけにした。修正前のコード（a84986e11^）では足したテストが落ち、修正後は通ることを確かめた（サブエージェント） |
| 3de9e8846 | 見た・問題なし | `currentName()` が記録の無い在籍者の名前を、その名前を含む別の人に直さなくなった。修正前のコードではテストが落ちる |
| 2bae40d82 | 見た・問題なし | `assets/top_ask.js` の大域の `put` を `putPhoto` に改名しただけ。参照はすべて置き換わっている |
| d166e869e | 見た・問題なし | 古い HTML（#pro_cats も「‹ 戻る」も無い）と新しい `pro.js` の組で出ていた TypeError が出なくなる。`check_image_links.py` の警告文も実際の動き（壊れた一覧は急増を見ずに書き直す）と合う。残るのは、キャッシュの入れ替わりの間に古いタブを押しても切り替わらないことだけ（所見 F-17） |
| 0b323c0a2 | 見た・問題あり | Cloudflare の `_redirects` の扱い（最初の動的な行より後ろの静的な行は動的に数える・静的 2,000／動的 100・先頭に置けば約 1,243／12 で上限内・`/pro/` と `/pro/:slug/` の行とぶつからない）は正しい。ただし区画に `/pro/compare` の行が無い（F-1）。区画は 202 で外れたので今は効いていないが、残りの作業で 301 を `_redirects` に戻すときはこの形を使うので、戻す指示で直す |

### 所見の表（全件）

区分は PRP-52 の表1の区分。重さ: マージ前に直す＝誤り・安全・公開中のページの見え方／第1弾の中で直してよい＝未公開の pro/ の中だけ／後でよい＝体裁・文書。行番号は公開のブランチ（1d99c8686）。

| # | 重さ | ファイル:行 | 関数 | 何が起きるか（入力の例） | 直しの案 | 区分 |
|---|---|---|---|---|---|---|
| F-1 | マージ前に直す | `scripts/generate_pro_pages.py`（0b323c0a2 の `redirects_content()`。今は無い） | `redirects_content` | 301 の区画は在籍者の slug だけ（1,098行）で、`/pro/compare  /pro/compare/  301` が無い。Worker の分岐（abb0b3882）はルートが `jpml_pros.html*` だけなので本番では動かない。`/pro/compare` と `/pro/compare?a=..&b=..` は 404 になる | 301 を `_redirects` に戻すとき、比較ページの行も区画に書く（`COMPARE_DIR`）。`RedirectsTest` に compare の行の確かめを足す | 第1弾（残りの作業「301 を _redirects に戻す」） |
| F-2 | マージ前に直す | `scripts/regenerate.py:93` | `OUTPUT_OVERRIDES["pro_pages"]` | c3229e826 が出力から `_redirects` を外したまま。区画を戻しても、pro_pages だけを作り直す実行（`regenerate-saikyo.yml` の pro/ など）では `regenerate-page.yml` の `git add` に `_redirects` が入らず、新しい在籍者の 301 がコミットされない（その間 `/pro/<新しい slug>` は 404） | `"pro/ _redirects workers/pros-redirect/data.json"` に戻す（e1ad665b2 の形）。`test_regenerate.py` に確かめを足す | 第1弾（同上） |
| F-3 | 第1弾の中で直してよい | 0b323c0a2 の `redirects_content()` の上限の検査 | `redirects_content` | 検査は「コメント以外の行が 2,000 以下」だけで、静的・動的を分けず、最初の動的な行より後ろの静的な行（動的に数えられる）も見ない。誰かが `:slug` の行を先頭の近くに足すと区画の 1,098行が捨てられ、ビルドが落ちる（0b323c0a2 の直した事象の再発） | 実物の `_redirects` に「最初の `:`・`*` の行より後ろに静的な行が無い」「静的 ≤ 2,000・動的 ≤ 100」を見るテストを1本（`scripts/check_asset_limits.py` の `count_redirects()` の数え方に合わせる） | 第1弾（同上） |
| F-4 | 第1弾の中で直してよい | `workers/ask/test/members.test.mjs:16,24` | （テストの前提） | テストがコミット済みの生成物 `data-schedule.json` の `members` を前提にしている。生成コードが本番に無いので、本番の毎朝の再生成と取り込みで `members` が消え、node のテストが読み込みで落ちる（今の状態。CI では回っていない）。`pro/search.json` から名簿を組んで回すと 14件すべて通る（サブエージェントが写しで確かめた） | テストの中で `pro/search.json` から `{名前: [読み, ローマ字, slug]}` を組む（`schedule.members ?? 組んだ名簿`）。案1 では members は公開の段として戻すので、戻すときはこのテストごと外し、公開の日に直して戻す | 公開の段 |
| F-5 | 第1弾の中で直してよい | `scripts/generate_pro_pages.py:477-484`・`516-522` | `load_posts`・`load_books` | 「役職」「書籍」シートにフィルタ・非表示の行があると `lib/sheets.FilteredSheetError`（`ValueError` の子、`scripts/lib/sheets.py:216`）が `except ValueError` に捕まり、警告1行で全員の役職・書籍の面が消えたページを書く。#432 の「隠れた行があれば止める」と逆 | 両関数で `except sheets.FilteredSheetError: raise` を先に置く（2行×2か所）。テストを1本 | 第1弾 |
| F-6 | 第1弾の中で直してよい | `scripts/generate_pro_pages.py:487-490`・`499-503` | `post_kind`・`post_table` | 「副」の付く値を捨てる（警告して出さない）・名前だけで役職が空の行で警告が出る。決定（役職はシートの値のまま）と食い違う | 残りの作業「役職をシートの値のまま」で `post_kind`・`POSTS`・`POST_VICE` を消し、空の役職は黙って飛ばす | 第1弾（残りの作業） |
| F-7 | 第1弾の中で直してよい | `scripts/generate_pro_pages.py:791-795・829・854-860` | `title_milestones`・`saikyo_milestones`・`safe_milestones` | 年が `int()` できない行（例: title/search.json の年が「2025年」）が1件でもあると `ValueError` が `safe_milestones` まで上がり、全在籍者の年表が消える（警告1行）。今のデータで起きるかは未確認 | `int()` できない行は飛ばして警告する（関数ごとに数行）。年表は見本1の形に直す作業（第2弾）と一緒に | 第2弾（年表） |
| F-8 | 第1弾の中で直してよい | `scripts/generate_pro_pages.py:1452・1465` | `ics_event` | UID は日付・slug・種類・時刻・題から作り、行き先を入れない。同じ日に同じ人の同じ予定が2件（カレンダーの重複）あると UID の同じ VEVENT が2つになり、購読側が1件にまとめるか取り込みに失敗する（確度: 中） | digest に `plan.href` を足すか、`merge_plans` で同じ Plan を除く（1行）。`test_pro_ics.py` に1本 | 第1弾 |
| F-9 | 第1弾の中で直してよい | `scripts/generate_pro_pages.py:567` | `book_table` | `safe_url` は http も通す。楽天の image が http:// だと CSP の `img-src https:` に止められて壊れた画像になる（今の `data/rakuten_books.json` は全部 https なので今は起きない） | 表紙は scheme が https のときだけ使う（1行） | 第1弾 |
| F-10 | 第1弾の中で直してよい | `scripts/generate_pro_pages.py:578` | `book_table` | 重複の除き方が Book 全体の一致。同じ ISBN の行が2つあり題や発売日の表記が少し違うと、同じ本が2行出る（確度: 中） | 本人ごとに ISBN の集合で重複を見る（数行） | 第1弾 |
| F-11 | 第1弾の中で直してよい | `scripts/fetch_rakuten_books.py:87-102` | `check_isbns`・`fetch_book` | 空と重複だけを見て桁数を見ない。12桁の打ち間違いや1つのセルに2冊があると楽天の API が 400 を返し、週次の取得が全部止まる。続くと `fetched_on` が古いまま 89日を過ぎ、pro/ の全書籍の表紙とリンクが消える | 残りの作業「ISBN の13桁の検査」で、13桁の数字でない行を飛ばして警告する（決定どおり）。テストを1本 | 第1弾（残りの作業） |
| F-12 | 第1弾の中で直してよい | `scripts/generate_pro_pages.py:808` | `league_milestones` | `contest.league_order[1]`（いちばん上のリーグ）が意味のある添字の直書き（コード規約） | `contest.leagues[0]` にするか定数に名前を付ける。年表の作業と一緒に | 第2弾（年表） |
| F-13 | 第1弾の中で直してよい | `assets/pro.js:578・594・790` | `apply`（検索欄の input） | 検索欄に1字打つたびに `#pro_count`（role=status・aria-live）が「N名」に変わり、スクリーンリーダーが候補の読み上げに重ねて件数を読む（実機の読み上げは未確認、確度: 中） | 検索欄からの `apply` では件数の更新を遅らせて最後の1回だけ読ませる | 第1弾 |
| F-14 | 第1弾の中で直してよい（手順） | 47bf36720・c1061a3e5 | — | 先に出す `assets/top_ask.js`（決定）と戻す `workers/ask/src/ask.mjs` が 47bf36720 の中で混ざり、c1061a3e5 は戻す側のコミットが写真と「ほか N件」の説明を `docs/notes/ask-worker.md` に足している。コミット単位の revert では先に出す分まで消える | 戻しはコミット単位でなくファイル・ハンク単位で（下の手順3の表）。`ask-worker.md` は写真と「ほか N件」の文を残す | 公開の段 |
| F-15 | 後でよい | `style.css:4206` | `.mj-houou-player-link:active > *` | pro/ に限らない規則（8a033ba88 の merge で入り、cloudflare に無い）。houou/ ほか4大会・saikyo/ の名前の面で写真を押した瞬間に薄くなる（決定 S11）。この class は写真から pro/ へのリンク（公開の段）にだけ付くので、リンクを戻せば何も当たらない | 案1 では残してよい（当たる要素が無い）。公開の日に効く | 公開の段 |
| F-16 | 後でよい | `style.css:5583` | `.mj-pro-sns` | cf6f3f215 で SNS のアイコンをやめた後、どこからも使っていない（最強戦の上書きの規則からは消えた） | 案1 で 129 を戻すなら残す（戻した後は使う）。公開の日に消す | 公開の段 |
| F-17 | 後でよい | `assets/pro.js:555-557・657-662` | `showFacet`・cats の click | 古い HTML（タブの形）と新しい `pro.js` の組で、古いタブのボタンは `.mj-pro-cat` でないので押しても何も起きない（例外は出ない）。キャッシュの入れ替わりの間だけ | 受け入れて `簡略化:` を1行足す | 第1弾 |
| F-18 | 後でよい | `assets/pro.js:547-550` | `writeUrl`（トップ） | `#…` を付けて開いても最初の操作で replaceState が hash を落とす（比較ページの `writeUrl` は残す） | `+ location.hash` を足してそろえる | 第1弾 |
| F-19 | 後でよい | `assets/pro.js:739-745・1079-1083` | storage のイベント | 別のタブで `localStorage.clear()` されると `e.key === null` で、★の絞り込み・最近見た選手・☆を読み直さない | `e.key === null` も同じ扱いに | 第1弾 |
| F-20 | 後でよい | `assets/pro.js:1069-1075・56` | `initFavorite`・`addRecent` | 同じ名前で slug の違う項目を「改名の前」と見なして書き換える。同姓同名の在籍者が出ると★・最近見た選手が別の人に移る（今の search.json に同名は0組） | `簡略化:` で上限（同名なしの前提）を1行残す | 第1弾 |
| F-21 | 後でよい | `assets/pro.js:1001-1006` | `setupIcs` | コピーに2回続けて失敗すると status に同じ文を入れ直すので2回目は読み上げられない（確度: 中） | 失敗のときも一度空にしてから入れる | 第1弾 |
| F-22 | 後でよい | `scripts/generate_pro_pages.py:1457・1474・1476` | `ics_event`・`plans_ics` | "Asia/Tokyo" と "+0900" の直書きが4か所（繰り返し使う値） | `ICS_TZID` などの定数を1つ | 第1弾 |
| F-23 | 後でよい | `scripts/generate_pro_pages.py:1071-1072` | `book_row` | 表紙の `<img>` に width・height が無く、読み込みでレイアウトがずれる（ほかの画像には付いている） | 楽天の `_ex=200x200` に合わせた定数で付ける | 第1弾 |
| F-24 | 後でよい | `scripts/generate_pro_pages.py:1504-1511` | `remove_stale` | 退会・英字の変更で slug が変わると `pro/<旧slug>/plans.ics` が消え、購読の URL が 404 になる。仕様の「購読の URL を 404 にしない」は予定が尽きた場合だけ | 仕様に一言足す。直すなら転送の表に .ics も載せる（判断） | 第1弾 |
| F-25 | 後でよい | `scripts/generate_pro_pages.py:428-439・843` | `read_saikyo_data` | saikyo/players/index.html を予定と年表で2回読み解析する（ローカルのファイル。API ではない） | `prepare()` で1回読んで渡す | 第1弾 |
| F-26 | 後でよい | `scripts/check_unused_names.py:62` | `NAME_RESOLVERS` | `current_name` の利用先の説明が放送対局の説明欄だけ。役職・書籍・道場部でも呼ぶので、役職のシートでしか使っていない別名が未使用と報告されうる（確度: 中） | 説明に利用先を足すか、利用先に加えるかを決める | 第1弾 |
| F-27 | 後でよい | `scripts/tests/test_pro_books.py:13-16`・`test_pro_compare.py:14-17` | import | tests を `sys.path` に足しておらず、ファイルを直接指すと `No module named 'test_pro_pages'` で落ちる（discover では通る） | `test_pro_ics.py:11` と同じ1行 | 第1弾 |
| F-28 | 後でよい | `scripts/tests/test_pro_pages.py:702-712` | `TimelineTest` | `load_milestones` は失敗の経路しか試していない（期の解析・results の読み合わせに検査が無い） | 一時ディレクトリに leagues.json・results・saikyo/players を置いて1本。年表の作業で | 第2弾（年表） |
| F-29 | 後でよい | `scripts/tests/test_pro_ics.py` | — | UID の重複（F-8）と、題に「,」「;」を含む予定が実際のファイルで逃がされるかの検査が無い（`ics_text` 単体はある） | `CalendarTest` に1本 | 第1弾 |
| F-30 | 後でよい（文書） | `docs/notes/pro-pages.md:13` | — | 個別ページの面の並びに「年表」が無い（コードは獲得タイトル → 年表 → 放送対局、`render_player:1197-1199`） | 表の行に足す | 第1弾 |
| F-31 | 後でよい | `workers/ask/src/ask.mjs` `memberNamesIn()`（`NAME_MIN = 3`） | `memberNamesIn`・`crossAsk` | 記録の無い在籍者で2文字の名前の人（実データで1人）を、個別ページの質問欄で名前として拾えない（大会の `namesIn()` と同じ割り切り） | 2文字も正規化した完全一致に限って拾う。直さないなら `簡略化:` | 公開の段 |
| F-32 | 後でよい | `workers/ask/src/ask.mjs` `memberReply()` | `memberReply` | 候補の答えの文は `NAMES_MAX`（10人）で切るが、カードは全員分（今の実データで最大4人なので影響なし） | `names.slice(0, NAMES_MAX)` にそろえる | 公開の段 |
| F-33 | 後でよい | `assets/top_ask.js:126-137・233` | `loadPhotos`・`showCards` | 写真の索引を待ってからカードを出し、待ち時間に上限が無い。`/pro/search.json` の読み込みが止まると、答えの文は出てもカードが出ない（既存の `簡略化:` は遅れと失敗には触れているが止まったときには触れていない） | 頭文字で先に出して写真に替える（既存の `簡略化:` の次の一手）か、数秒で打ち切る | 第1弾（決定で先に出す） |
| F-34 | 後でよい（文書） | `docs/notes/ask-worker.md:9・249` | `pagePlayer()` | 249行は「5大会の名簿の名前か別名にそのまま当たるときだけ受け」だが、コードは在籍者の名簿の名前も受ける（293行とも食い違う）。9行は「ほか N名」のまま | 249行に members を足し、9行を「ほか N件」に | 公開の段（9行は第1弾） |
| F-35 | 後でよい | `scripts/fetch_rakuten_books.py:156` | `main` | 前回の JSON を読むのが API を約4分呼んだ後。`data/rakuten_books.json` が壊れていると取得をすべて終えてから落ち、取得の結果も捨てられる | 前回の値を読むのをループの前へ（壊れていれば警告して None） | 第1弾 |
| F-36 | 後でよい | `scripts/fetch_rakuten_books.py:51-53` | `FETCH_HEADERS` | コメントが「books.check_rows() が見る列」のまま（もう呼んでいない）。「タイトル」は読むだけで使わず、見出しが変わると取得が無駄に止まる | コメントを直す。読む列を ISBN13 だけにしてもよい | 第1弾 |
| F-37 | 後でよい（安全。#668 の要件は満たす） | `.github/workflows/regenerate-page.yml:274-304` | regenerate の「変更をコミット・push」 | pip install の間に書き込みのトークンが無いこと（#668 の要件）は満たす。残る経路: `GH_TOKEN` が段の env にあり、前の段の pip のコードが `.git/config` に filter を置くなどすれば `git add`・`commit` の子プロセスから読める。`簡略化:` で「塞げない」と明記済み | 安い対策: `AUTH_B64` を作った直後に `unset GH_TOKEN`。根本の対策: push だけのジョブ（pip なし）へ artifact で渡す（`check-image-links.yml` の gone_list と同じ形） | 別のブランチ（#668） |
| F-38 | 後でよい | `scripts/lib/broken_images.py:71`・`scripts/check_image_links.py:66` | `load_gone`・`plan_gone_file` | `checked_at` が未来の日だと日数が負になり、古いとも書き直すべきとも判定されず使われ続ける（楽天の `stamped` は未来の日を書き直すので扱いがそろっていない） | 負なら古いのと同じ扱いに。テストを1本 | 別のブランチ（#257） |
| F-39 | 後でよい | `workers/pros-redirect/src/redirect.mjs:18-31` とテストの最後の1件 | `targetPath` の `PRO_PAGE` の分岐 | `_redirects` の形に戻すと、本番で動かない分岐が残り規則の正本が2つになる | 残りの作業どおり分岐とテストを外す（abb0b3882） | 第1弾（残りの作業） |

- 見て問題の無かったこと（サブエージェントと自分で確かめた）: pro.js・top_ask.js に innerHTML 系で外の値を入れる所は無い（値は textContent、href は safeHref・sameOrigin、写真は https の URL だけ）／生成の HTML・.ics のエスケープ（予定の題・役職・書名・楽天の URL・slug。.ics は CRLF・75 オクテットの折り返し・TEXT のエスケープ）／Sheets の読み取りは `lib/sheets` の lru_cache で同じシートを二度読まない／`run-daily.yml` の images の `contents: write` は `check-image-links.yml` の中で gone_list のジョブだけが使い、pip を入れない／楽天の Secret は run-weekly → fetch-youtube → regenerate-page の経路だけで渡り、出力に出ない／転送の Worker の行き先は `SITE_ORIGIN` 固定で開いたリダイレクトにならない（`?name=` は `Object.hasOwn` の完全一致）／JS の if は全部波括弧付き／`pro/search.json`・`pro/plans.json` の形は cloudflare と同じで、未公開の top/・r/ の読み取り（`generate_top_page.py`・`generate_ryoei_pages.py` の slug は添字 8）は変わらない／`assets/top_ask.js` だけを先に出しても今の本番の Worker の応答で動き、`/pro/search.json` が 404・HTML のときは頭文字の丸になる（CSP の変更は要らない）
- 「きょう」とトップの比較の入口（決定で外す）は、読んだ範囲で誤りは無い。外すときに一緒に消すもの: `scripts/generate_pro_pages.py` の `TODAY_HTML`（147-152）と `render_top()` の2行（1293・1296）、`assets/pro.js` の `setupToday`・`liveItem`（307-366・839-933）、`style.css` の `.mj-pro-today*`・`.mj-pro-compare-entry`、`test_pro_favorites.py` の `TodayJsTest`、`test_pro_compare.py:66-69` などのトップの入口の検査

### 手順3: 案1 で戻す「公開の段」の確定した一覧

PRP-52「手順2 (a)」の一覧を実物と照らした結果。戻しはコミット単位の revert でなく、ファイル・ハンク単位で cloudflare（00c214b7e 以降）の形に戻す1つのコミットにする（F-14）。行番号は公開のブランチ。

| # | 領域 | ファイル | 関数・箇所 | 戻し方 | 依存・注意 |
|---|---|---|---|---|---|
| R-1 | noindex | `scripts/generate_pro_pages.py` | `head()`（1186）・`NOINDEX_TAG`（104 のコメント）・`render_compare()`（1387） | `head()` で全ページに `NOINDEX_TAG` を足す形に戻す | **漏れ**: `render_compare()` が `head("../../", NOINDEX_TAG)` で自前に足すので、`head()` を戻すと比較ページに noindex が2つ入る。`render_compare()` の引数を外す |
| R-2 | canonical | 同上 | `render_player()`（1202）・`render_top()`（1307）の `canonical=` | 外す | `test_pro_pages.py` の公開の段の検査（noindex なし・canonical・索引の位置）を cloudflare の形に戻す |
| R-3 | サイトマップ | 同上・`sitemap.xml`・`sitemap-pro.xml`・`scripts/update_sitemap_lastmod.py`・`.github/workflows/regenerate-sitemap.yml`・`.github/workflows/regenerate-page.yml`・`docs/notes/sitemap-lastmod.md`・`llms.txt` のサイトマップの行 | `SITEMAP_PATH`（58）・`build_sitemap()`（1391）・`main()` の書き出し（1525）・`run_check()` の「サイトマップ」、`sitemap.xml` の項と注記、`SITEMAP_PRO` と `sitemap_for()`・`sync_from_git()`、ワークフローの確かめの一覧とコメント | 外す。生成物の `sitemap-pro.xml` は削除 | **余分にしない**: `regenerate-sitemap.yml` の同じ行の sitemap-mtsuku・exam・live（84 で一緒に入った、公開に固有でない）は残し、`sitemap-pro.xml` だけ外す |
| R-4 | 入口 | `navbar.js:30`・`index.html:76`・`llms.txt:16` | 「連盟プロ」の行き先と llms の行 | `/jpml_pros.html` と旧の行に戻す | `llms.txt:3` の「約1,100名」は 2026-11-04 の決定（公開に固有でない）なので戻さない（余分） |
| R-5 | 順位変動 | `assets/league_race.js:65` 前後・`scripts/generate_houou_pages.py` | `playerUrl()` とチップの aria、`add_pro_slugs()`（925）と呼び出し（1222） | X の形に戻す | — |
| R-6 | 成績ページの写真 | `scripts/generate_houou_pages.py`・`assets/league.js`・`scripts/generate_saikyo_pages.py`・`assets/saikyo.js` | `result_files()` の `slugs`（1041・1264）、`playerPhoto()`（668）のリンク、`players_data()` の slug（1652・1772）、`renderPlayer()`（955）のリンク | リンクなしの形に戻す | R-7 と同じコミットで（下） |
| R-7 | SNS のアイコン（129・132） | `assets/league.js`（`SNS_LINKS`・`snsIcons()`・`renderPlayer()` のアイコン・`module.exports`）・`scripts/generate_houou_pages.py`（`load_profiles()` の SNS の読み取り・`houou_sns` の JSON・import）・`scripts/lib/results.py`（`Profile` の x・note・youtube、`player_data()` の `sns`）・`scripts/generate_saikyo_pages.py`（`load_sns_ids()`・`players_data()` の SNS の欄と `data.s`・`build_new_top_body()` の `p[8]` → `p[9]`）・`assets/saikyo.js`（`SNS_LINKS`・`snsIcons()`・行の分解の添字）・テスト（`test_houou_pages.py`・`test_saikyo_menu.py`・`test_saikyo_vs.py`・`test_saikyo_check.py`・`test_hidden_pros.py`・`test_canonical.py`）・文書 | cloudflare の形（アイコンあり）に戻す | **依存**: 最強戦の行の添字（SNS の欄 8・slug 11）は `players_data()` と `saikyo.js` の分解と `build_new_top_body()` を同時に戻す。pro/ の生成は最強戦のデータの添字 0・2・3 だけを読む（`saikyo_plans()`・年表）ので壊れない。`assets/league.js` の `module.exports` の行は 212（別のブランチ、鳳凰戦のキー）の `moveRecent` 等と同じ行なので、`snsIcons` を足して両方を残す。Sheets の読み取りが1つ戻る（`sns.fetch_pros` の note・YouTube） |
| R-8 | title/ の決勝メンバー | `scripts/generate_title_pages.py` | `member_link()`（847）・`member_holder()`・`period_body()`・`pages()` の `slugs`（1308） | X の形に戻す | cloudflare に入った TRP（title/ の最近見た選手）と同じファイルだが、`git merge-tree` で衝突なし |
| R-9 | live/ の選手のカード | `scripts/generate_live_pages.py` | `build_player_card()`（859）・`staff_cards()`・`build_individual()`・`slugs`（1339） | X の形に戻す | — |
| R-10 | 帰り道 | `scripts/lib/wayhome.py`（`PlayerLinks` の slug・`with_pro_slugs()`〈444〉・`build_player_name_html()`・`build_player_links_html()` の slug の分岐）・`scripts/generate_video_wayhome.py`・`scripts/generate_wayhome_episodes.py`・テスト（`test_wayhome_links.py`・`test_wayhome_player_links.py`・`test_live_pages.py`） | 写真・名前のリンク | X の形に戻す | — |
| R-11 | AI 検索 | `workers/ask/src/ask.mjs`（members・`proCard()`・`memberNamed()`・`memberNamesIn()`・`memberReply()`・`pagePlayer()` の名簿・`currentName()` の変更。145・147・148・153・155 の ask の部分・157）・`workers/ask/src/query.mjs`・`workers/ask/test/members.test.mjs`（外す）・`workers/ask/test/schedule.test.mjs`・`scripts/generate_ask_data_schedule.py`（`build()` の `members`・`load_members()` の呼び出し）・`scripts/tests/test_ask_data_schedule.py`・`docs/notes/ask-worker.md`（members の文だけ）・`llms.txt:16` の AI 検索の句 | 戻す | **残すもの（決定）**: `assets/top_ask.js` と `scripts/tests/test_top_page.py`（写真・「ほか N件」）、`ask-worker.md` の写真と「ほか N件」の文（F-14）。`lib/pro_search.py` は残してよい（`load_members()` を呼ぶ側が無くなるだけ。`load_slugs()` は pro/ の生成の索引の説明にも出る） |
| R-12 | 「未公開」の語 | `.github/workflows/check-assets.yml`・`navbar.js:87`・`scripts/regenerate.py` のコメント・`assets/pro.js:1`・`style.css` の pro/ の見出し・`docs/handover.md`・`docs/notes/static-generation.md`・`docs/notes/cloudflare.md`・`docs/notes/pro-pages.md` の「公開した」書き方 | コメント・文書 | 「未公開」に戻す | PRP-52 の一覧に無かった（**漏れ**）。動きは変わらないが、未公開のまま「公開は #641」「公開した」と書くと次の作業者が誤る |
| R-13 | OGP の画像の場所 | `img/ogp/pro/index-white.png`・`jpml_pros.html`・`scripts/generate_jpml_pros.py`・`scripts/generate_pro_pages.py` の `OGP_IMAGE`・`scripts/tests/test_og_image.py`・`docs/notes/ogp.md` | — | **戻さない案（余分）** | 画像の中身は同じで、`jpml_pros.html` の og:image の URL が変わるだけ。pro/ は noindex のまま。戻すと公開の日に同じ移動をもう一度することになる |
| R-14 | 転送の Worker | `workers/pros-redirect/`・`scripts/regenerate.py` の出力の `workers/pros-redirect/data.json`・`redirect_table()`・転送の集計のテスト・文書 | — | **戻さない案（余分）** | `.assetsignore` の `workers` で配信されず、ルートは P1 まで無いので動かない。abb0b3882 の分岐を外すのは残りの作業（F-39） |

- 戻した後に作り直す生成物: 成績（houou/・ouka/・jwrc/・wrcr/・saikyo/ の players と results の JSON）・title/ の期ページ・live/ の対局ページ・帰り道・順位変動・`workers/ask/data-schedule.json`。作業ブランチで `regenerate-page.yml` の all を回し、公開の段の生成物が cloudflare と同じに戻る（JSON の `slug` が消える・リンクが X に戻る・SNS のアイコンが戻る）ことを比べる
- 案1 の merge で一緒に入るもの: 別のブランチに分ける予定のもの（#668 の 167・195、#257/#139 の 16・19・191・192・196、鳳凰戦のキーの 212）も公開のブランチに載っているので、戻さなければ第1弾と一緒に cloudflare に入る（下の「判断が必要なこと」）

## 報告

- 状態: 判断待ち / 続き: CHAT-1203-PRP-54
- ブランチ: work/1203-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1203-PRP-53.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-prp
- 確認用URL: なし
- マージ: 済（`git push origin work/1203-prp:cloudflare`。ドキュメントのみ〈ログ〉。マージの SHA はこのログを含むコミット）
- issue: #641（着手中・判断待ちのコメント）。所見の関係: #668・#257・#432・#494・#646
- 判断が必要なこと:
  - 「マージ前に直す」は2件（F-1・F-2）。どちらも残りの作業「301 を `_redirects` に戻す」の中で直すもの（`/pro/compare` の行が区画に無い・`regenerate.py` の pro_pages の出力に `_redirects` が無い）。公開のブランチの今のコードに、公開中のページを壊す誤りは見つからなかった
  - 案1 の merge では、別のブランチに分ける予定のもの（#668・#257/#139・鳳凰戦の最近見た選手のキー）も第1弾と一緒に cloudflare に入る。一緒に入れるか、戻しのコミットでこれらも外して別のブランチで入れるか
  - 戻さない案の2つ: OGP の画像の場所の移動（R-13）と転送の Worker のコード（R-14）。どちらも入れても見えない
  - 「役職」「書籍」シートにフィルタ・非表示の行があるとき（F-5）: 止める（#432 の形）か、警告だけで面を出さないか
  - slug が変わった選手の .ics の購読の URL（F-24）: 404 のままでよいか、転送の表に載せるか
- 未確認の項目:
  - F-7（年が数でない行で年表が全員分消える）が今のデータで起きるか（生成を動かしていない）
  - F-13（検索欄の打鍵ごとの件数の読み上げ）の実機での聞こえ方
  - F-8（.ics の UID の重複）が今のカレンダーで起きるか
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 27f09489）: https://github.com/retroeater/mj-logs/tree/main/guide/27f09489

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md

# CHAT-1212-TSF-04

- 着手日時: 2026-12-12
- 対象issue: #734
- ブランチ: work/1212-tsf
- 着手時HEAD: 8055509ea0

## 指示

【Claude作成】Claude Code 向け指示：title/ の検索を読み・ローマ字でも当たるようにし、結果の件数に上限を設ける（プレビューで止まる）
Chat-Ref: CHAT-1212-TSF-04
マージ: 判断待ちで止まる
作業ブランチ: クラウドセッションで実行する。work/1212-tsf を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
貼る時機: CHAT-1212-TSF-03 のマージの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-tsf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-tsf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1212-TSF-03 のログの `## 報告` を読み、work/1211-tsf が cloudflare へマージ済みであることを確かめる。マージされていなければ何もせず止まる。

## 目的
CHAT-1211-SRV-32 の `## 報告` (b) の 9（title/ の検索は読みを持たず、ひらがなで探せない）と 20（打つたびに最大583人を作り直して重い）を直す。

### 決定（2026-12-12、平野さん）
- title/search.json の選手に、読みとローマ字を足す。pro/ の search.json と同じ形にする（案A、19:23）
- 検索結果に出す件数に上限を設け、続きは「さらに N 人を表示」のような操作で出す（案A、19:23）
- マージはプレビューを見てから決める（案A、19:24）

### 前提（チャット側。平野さんの決定ではない）
- 読みの出どころは、pro/ の search.json と同じ選手の情報の見込み（（要確認）。違う出どころしか無ければ止まる）。読みやローマ字の無い選手は、今のまま名前などで当たればよい
- 上限の数は Code が計測して提案し、仮置きする（例は 50人。CPU を6倍遅くした計測で、「2」と打ったときの時間が十分短くなる数）。ボタンの文面と形は、サイト内に同じ働きの部品があればそれにそろえ、無ければ仮置きする。仮置きはすべて「判断が必要なこと」に書く
- 上限は TSF-01〜03 で入れた絞り込みの後の結果に掛ける（絞り込み中の人数・0件の案内の動きは変えない）
- 右端の「決勝N回」・行を開く動き・最近見た選手・1人のとき自動で開く動き・キー操作は今のまま
- (b)27（最近見た選手の blur 直後の作り直し）は #752（系列 SUG）が受け持つので触らない

## 手順
1. 今の作りを確かめる。title/search.json の選手の key と、それを作る生成（`scripts/generate_title_pages.py` など。（要確認））、pro/ の search.json の読み・ローマ字の形と出どころ、title.js の結果の作り（`replaceChildren`）を読む。前提と食い違えば止まる。`git branch -r --no-merged origin/cloudflare` で、同じファイルの同じ関数を変えている未マージの work/ ブランチがないかを見る。
2. 直す。title/search.json に読み・ローマ字を足し、検索がそれにも当たるようにする。結果の件数に上限と「さらに表示」を入れる。テストを足し（ひらがな・ローマ字で当たる、上限で切れる、さらに表示で続きが出る）、確かめる対象を外すと落ちることを確かめる。docs/decisions/title.md に今日の決定を、docs/notes/title-pages.md に仕様を書く。生成物の差分（search.json）は、足した key の分だけであることを確かめる。
3. 確かめる。プレビューで次を確かめ、撮った幅とページを報告に書く：ひらがな（例「いしざき」）・変換中・ローマ字・1文字・絞り込みとの組み合わせで当たる人数（pro/ の検索で同じ語を打ったときの人数と並べた表）／上限で切れることと、さらに表示で続きが出ること（指〈touch〉でも）／CPU を6倍遅くした計測で、「2」と打ったときの時間を直す前後で並べる／search.json の大きさを直す前後で並べる。iPhone の実機で平野さんに見てもらうページ（プレビュー）と操作を「判断が必要なこと」に書く。#734 に着手中と判断待ちのコメントを書く（本文・状態・ラベルは変えない）。

## 止まる条件
- 手順0・1の前提が食い違う
- 未マージの work/ ブランチが、title.js・title/ の生成・title/ のテストの同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分が title/ の入口の動き（title.js・その CSS）・title/ の生成と search.json・テスト・docs（docs/decisions/ を含む）の外に出る必要がある
- 上限より少ない件数で済む検索の結果が、直す前と1件でも違う（読み・ローマ字で新しく当たるようになった分は除く。除いた分は表に書く）
- search.json の差分に、足した key のほかの変化がある（シートの変化で説明できるものは除き、その分を報告に書く）
- テストが通らない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-TSF-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- CHAT-1212-TSF-03 のログ `## 報告` は「マージ: 済（f543d71776）」。`git merge-base --is-ancestor f543d71776 origin/cloudflare` は真 → work/1211-tsf はマージ済み
- 同じ Chat-Ref のコミット・ログなし。TSF は既存の系列（この指示は4本目）。#734 は open
- 0章ゲート（指示文の 0.）を満たす。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- work/1212-tsf は無かったので `git checkout -b work/1212-tsf origin/cloudflare`（8055509ea0）で作った
- #734 に着手中のコメント（https://github.com/retroeater/mj/issues/734#issuecomment-7651635803）

### 手順1: 今の作り
- title/search.json の選手は `p:[[名前, 画像, [[期の番号, 順位]], 補足]]`（ほかに `t`・`m`・`a`）。583人・366期。作るのは `scripts/generate_title_pages.py` の `build_search_data`
- pro/search.json の行は `[名前, 読み, ローマ字, "", 鳳凰位, 所属, 入会, 画像, slug]`。読みは名簿（`meibo.fetch_members()` の `kana`）、ローマ字は名簿の英字（`meibo.fetch_english_names()` の「姓 名」）。title/ の生成も名簿は読んでいる（`search_extras`）ので、同じ出どころで足せる → 前提どおり
- title/search.json の `p` を読むのは title.js のほか `generate_pro_pages.py`（`title_wins`・`title_finals`）と `generate_ask_data.py`。どれも位置 0・2 だけを使うので、末尾に足しても影響しない
- title.js の結果は `applyFilter` が毎回 `list.replaceChildren()` してから当たった全員を `buildPlayer` で作る（上限なし）。照合は title.js の `normalize`（NFKC・空白除去・小文字。カタカナ→ひらがなはしない）で、名前と期の表記だけに当てる
- pro/ の照合は `assets/search_match.js`（mjSearch。ひらがな化・ローマ字の姓名逆順を含む）
- 同じ働きの部品: 最強戦の「もっと見る」（`button.mj-saikyo-n-more`、`assets/saikyo.js` の `VS_MORE_TEXT`）。style.css の規則は `body.mj-saikyo-n-page` だけに掛かる
- 未マージの work/ ブランチで、title.js・title/ の生成・title/ のテスト・search_match.js を変えているものは無い。style.css は work/1204-prp-nenpyo（年表の節の追加）と work/1212-fcs-pub（昇降級予測の節）が変えているが、`mj-saikyo-n-more` とは別の箇所 → 止まらない

### 手順2: 直す
- 生成（100cd55cce）: `search_readings()` が「プロ」にいて名簿にいる選手に [読み, ローマ字] を作り、`build_search_data()` が選手の行の末尾に足す（無い選手は今の4つのまま）。入口の検索結果の入れ物の後に `assets/search_match.js` を defer で読む（title.js は head の defer で先に動くが、使うのは DOMContentLoaded の後）。手元の生成は `SHEETS_READER_SA_KEY` が無く止まる（設計どおり）ので、regenerate-page.yml を work/1212-tsf で手動実行した
  - 1回目は target_page=title で失敗（「生成スクリプトがありません: scripts/generate_title.py」。名前は `title_pages`）。2回目 target_page=title_pages で成功し、ae8d695a61（chore: regenerate title/）が入った
  - 生成物の差分: title/search.json・title/index.html（search_match.js の1行）・sitemap-title.xml（lastmod 2026-12-11 → 12-12、生成の書く値）の3ファイル。search.json は `t`・`m`・`a` が同じ、選手583人の先頭4つが全員同じ、末尾に [読み, ローマ字] が付いたのが298人（残り285人は4つのまま。ローマ字の空は0人）。シートの変化による差は無い
- 検索（20e1a9a4aa、assets/title.js）: 選手ごとに読み・ローマ字の引く語（`readingKeys`、pro/ と同じ `mjSearch.keys`）を持ち、`searchHits` は語ごとに「名前・読み・ローマ字」か「期」のどちらかに当たればよいとした（名前・期の照合は今のまま足すだけ。並びの `rank` は変えない）。search_match.js の無いページ（大会・期）では読みを使わない
- 上限: `RESULTS_STEP = 50`。結果は50人ずつ作り、残りがあれば一覧の下に「もっと見る」（最強戦の対戦ページ saikyo/vs/ の同じ働きの部品 `.mj-saikyo-n-more` と文面 `VS_MORE_TEXT`「もっと見る」にそろえた）。押すと次の50人を足し、足した最初の行のボタンへフォーカスを移す（saikyo.js の `vsRevealMore` の後と同じ）。最近見た選手から開く選手が上限の先にいればそこまで出す（`nextPage`）。style.css の `.mj-saikyo-n-more` の3つの規則を `body:is(.mj-saikyo-n-page, .mj-title-n-page)` に広げ、`build_style_min.py` で style.min.css を作り直した
- テスト（test_title_js.py）: `test_readings_and_romaji`（実データ。いしかわ・イシカワ・ishikawa・ishi・「2 いし」・しらとりしょう・shoshiratori が、Python で組んだ期待〈名前・読み・ローマ字・姓名逆・期〉と一致し、0件でない。名前だけでは ishi に当たる人がいない。taikai=houou との組み合わせ）、`test_reading_fixture`（読みの無い選手は名前・期で当たる、語ごとの組み合わせ）、`NextPageTest`（50人ずつ・端数・0件・開く行が上限の先）。test_title_years.py・test_ask_data.py は6つの行を読む側（generate_pro_pages・generate_ask_data は位置0・2だけ）を確かめる
  - 対象を外すと落ちる: 読みの照合を外す（`return player.key.includes(w)` に戻す）→ `test_reading_fixture`・`test_readings_and_romaji` が FAIL。`nextPage` の「開く行まで」を外す → `test_open_row_is_shown` が FAIL。上限を外す（`[shown, total]`）→ `test_steps`・`test_open_row_is_shown` が FAIL。戻して OK
  - 全件: `python3 -m unittest discover -s scripts/tests` → Ran 3228 tests、OK (skipped=1)（生成物のコミットの後に流した）
  - 「いしざき」（指示文の例）は title/ では0人: 石崎洋 は search.json にいるが名簿にいない（読みが無い）。pro/ の検索でも0人

### 手順3: 確かめる（手元 python3 -m http.server とプレビュー。プレビューは 20e1a9a4aa の Workers Builds、title.js と search.json がワーキングツリーと同じことを cmp で確かめた）
撮った幅とページ: 390×844 の /title/（Chromium）と、iPhone 13 の端末の型（指）の /title/。saikyo/vs/ の「もっと見る」は 390 幅で本番とプレビューを撮って比べた。

当たる人数（絞り込みなし。title/ は「もっと見る」を押し切った人数〈最初に出る人数〉。pro/ は在籍者1,098人の表の絞り込みの人数で、語の空白を詰めて1語で見る）:

| 語 | 直す前 | 直した後 | pro/ |
|---|---|---|---|
| いしざき | 0 | 0 | 0 |
| いしか（変換中の未確定） | — | 2 | 6 |
| いしかわ | 0 | 2 | 6 |
| イシカワ | 0 | 2 | 6 |
| ishikawa | 0 | 3（西川淳 を含む。ローマ字 nishikawa の部分一致、pro/ と同じ規則） | 8 |
| ishi | 0 | 22 | 79 |
| shiratori sho | 0 | 1 | 1 |
| ゆうき | 0 | 6 | 21 |
| し（1文字） | 2 | 92（50） | 329 |
| s（1文字） | 2 | 181（50） | 667 |
| い（1文字） | 2 | 66（50） | 307 |
| 石川 | 3 | 3 | 6 |
| 2 | 519（全員） | 519（50） | 0 |

絞り込みとの組み合わせ（直した後）: taikai=houou で「いし」1・「ishi」3・「し」11、year=2025 で「し」20・「ゆうき」0（「該当する選手はいません。絞り込みを外すと6人います」と「絞り込みを解除」）、taikai=houou&year=2010 で「しらとり」0（外すと1人）。直す前はどれも0（「し」の2人は鳳凰戦・2025年に当たらない）

- 直す前の結果との比べ（snap.js、21語。手元の origin/cloudflare〈8055509ea0〉と作業ツリー）: 2・2025・石川・石・鳳凰・鳳凰 2025・第42期・十段・多井・zzz・王位 石・女流桜花・プロ・いしざき は名前・決勝N回・並び・大会リンク・状態の文が同じ（全件を出したとき）。いしかわ・ゆうき・イシカワ・ishikawa・ishi・し・shiratori sho は直す前の人が全員同じ順・同じ回数で残り、読み・ローマ字で当たる人だけが増えた（し: 前2 → 後92、追加90）。プレビューの結果は手元と同じ（JSON が一致）
- 上限と「もっと見る」: 「2」で最初50人・ボタンあり → 押すと100人、フォーカスは51行目の行のボタン（Enter で開く）→ 押し切ると519人（10回）でボタンが消える。「20」と打ち直すと50人に戻り、空にすると消える。指（iPhone 13 の型、tap）: 「し」で50人 → タップで92人、ボタンが消える
- 変換中: CDP の `Input.imeSetComposition` で未確定の「いしか」を入れると2人（石川正明・石川遼）、確定「いしかわ」でも2人
- CPU 6倍・「2」と打ってから一覧が描かれるまで（入力の120msの待ちを含む、7回の中央値）: 直す前 本番 682ms・手元 688/647ms → 直した後 プレビュー 245ms・手元 255/276ms。上限の候補: 30人 230ms・50人 255〜276ms・100人 286ms（手元）。残りの多くは待ちと照合で、50より下げても縮みは小さいので50を仮置き
- search.json の大きさ: 78,824 → 90,537 バイト（+11,713、+14.9%）
- 最強戦の saikyo/vs/ の「もっと見る」: 本番とプレビューで計算済みのスタイル（block・358px・44px・白地・紺の字・角12px・16px）が同じ、撮った画像がバイト単位で同じ。title/ の「もっと見る」も同じ値で、フォーカスの枠は紺の 2px
- 大会ページ（/title/houou/）・期ページ（/title/houou/42）: ページのエラー・4xx なし（search_match.js を読まないページ）


### 自己レビュー（新しい文脈のサブエージェント、2回）
1回目（8055509ea0..20e1a9a4aa、docs/logs を除く）: 要修正なし。レビュー側の証跡: 全件 3228 OK、style.min.css が minify の出力と一致、search.json の [読み, ローマ字] が pro/search.json と298人とも一致、旧版と新版の searchHits を3291通りの語×絞り込み3通りで比べて旧の当たりが消えた例は0件、Playwright で50人以下の語の行・0件の案内・大会リンクが旧版と同じ・「2」は押し切ると旧版の全件と順まで一致、変異4つでテストが落ちる。

| 指摘 | 扱い |
|---|---|
| 宣言順（applyFilter が後で宣言の pending・moreButton を使う）・search_match.js の読み込み順・openTarget と上限・bfcache・CSS の詳細度・読む側（generate_pro_pages・generate_ask_data） | 意図どおり（問題なしの確認） |
| scripts/generate_ask_data.py:156 のコメントが行の形（4つ）のまま | 見送り（コメントだけで動きは変わらない。指示の差分の範囲〈title/ の入口・生成・テスト・docs〉の外で、自分の変えた箇所でもないため触らない。「判断が必要なこと」に書いた） |
| test_title_js.py の「読みのある選手が半数を超える」の閾値が近い（298 > 291）・重なった assert | 直した（28b3a92554。1人以上に緩め、重なった assert を外した） |
| カタカナ名で読みの無い選手（例「ポロリ」）がひらがなで当たらない（pro/ は名前も keys に入れる）／読みで当たった人の並び（rank は名前だけ） | 見送り（名前を入れると読み・ローマ字の外で新しく当たる分が出て、決定の「1件も違わない」の例外から外れる。並びは今のままと決めてある。「判断が必要なこと」に書いた） |
| 大会名の打ちかけ（「W」「リ」）・ローマ字1字で、読み・ローマ字に当たる選手が全期・通算の決勝N回で新しく出る | 意図どおり（読み・ローマ字で新しく当たる分。「判断が必要なこと」に例として書いた） |

2回目（28b3a92554 だけ）: 要修正なし。読みの照合を外す・語を normalize しない・ローマ字を外す変異で今も落ちる。提案「コメントの根拠〈期の key に ishi が無い〉も assert する」は見送り（今の期の key は日本語の大会名・期の表記・年だけで0件と実測。2回目の後にコードを変えない）。

最後に `python3 -m unittest discover -s scripts/tests` → OK (skipped=1)（28b3a92554 で）。#734 に判断待ちのコメント（https://github.com/retroeater/mj/issues/734#issuecomment-7651957887）

## 報告

- 状態: 判断待ち / 続き: CHAT-1212-TSF-06
- ブランチ: work/1212-tsf
- ログ: https://github.com/retroeater/mj/blob/work/1212-tsf/docs/logs/CHAT-1212-TSF-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1212-tsf
- 確認用URL: プレビューあり（URL は最終報告）。確かめたページは /title/・/title/houou/・/title/houou/42・/saikyo/vs/。この版の印: /title/ で「2」と打つと50人で切れ、下に「もっと見る」が出る
- マージ: 未（指示どおりプレビューで止まる）
- issue: #734
- 判断が必要なこと:
  - マージするか（プレビューを見てから）
  - 仮置き: 上限50人（CPU 6倍・「2」で直す前 682ms → 245ms。30人 230ms・100人 286ms）。ボタンは最強戦の対戦ページと同じ部品・文面「もっと見る」（決定の例「さらに N 人を表示」と違い、人数は出さない）
  - iPhone の実機で見てほしいところ（プレビューの /title/）: ①「いしかわ」「ishikawa」「しらとり」と打って当たる（変換中の「いしか」でも当たる）②「2」や「し」と打ち、一覧の下の「もっと見る」を押して続きが出て、押し切るとボタンが消える ③ 絞り込みで鳳凰戦にして「し」（11人）、年 2025 で「ゆうき」（0件の案内と「絞り込みを解除」）④「もっと見る」の後に足した行を押して期の一覧が開く
  - 読みのある選手は583人中298人（「プロ」にいて名簿にいる選手だけ）。指示文の例「いしざき」の 石崎洋 は名簿にいないので、ひらがなでは当たらない（pro/ でも0人）。名簿外の選手の読みを足すなら別の出どころが要る
  - 読み・ローマ字は名前の部分一致と同じく短い語でも当たるので、大会名の打ちかけ（「W」「リ」）やローマ字1字で、読みに当たる選手が全期（決勝N回は通算）で出るようになった。並び（完全一致 → 前方一致 → それ以外）は名前だけで見るため、読みで当たった人は「それ以外」の組に入る
  - カタカナ名で読みの無い選手（例「ポロリ」）はひらがなでは当たらない（pro/ は名前もひらがなに寄せて当てる）。合わせると読み・ローマ字の外で新しく当たる分が出るため入れていない
  - scripts/generate_ask_data.py の title/search.json の行の形のコメントが4つのまま（動きには影響なし。指示の範囲外なので触っていない）
  - CHAT-1212-TSF-03 の決定のコミット（work/1211-tsf だけにある）を cloudflare へ入れるかは、TSF-03 で尋ねたまま（この指示では触っていない。docs/decisions/title.md の同じ末尾に足すので、入れるときは並びの衝突を直す）
- 未確認の項目: iPhone の実機での見え方・指の操作（Playwright の iPhone 13 の型では確かめた）
- エラー: regenerate-page.yml の1回目を target_page=title で起動して失敗（名前は title_pages）。2回目で成功

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dd31f346）: https://github.com/retroeater/mj-logs/tree/main/guide/dd31f346

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dd31f346.md

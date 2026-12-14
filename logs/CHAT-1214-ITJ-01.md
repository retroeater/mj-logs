# CHAT-1214-ITJ-01

- 着手日時: 2026-12-14
- 対象issue: #415
- ブランチ: work/1214-itj
- 着手時HEAD: a06857d173

## 指示

【Claude作成】Claude Code 向け指示：選手名の字体をそろえる表を1か所に作り、サイトの検索（全ページ）に入れてマージする（#415 の1本目。Worker は次の指示） Chat-Ref: CHAT-1214-ITJ-01 マージ: 承認済み（チャットで）。ただし「止まる条件」のマージの条件を1つでも満たさなければマージせずに止まる（機械で合否を確かめられる直しなので、平野さんがこの条件でのマージを単独の問いで認めた。docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の #372 の例外） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1214-itj を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-itj の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-itj を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手名の検索で、字体の違い（髙・﨑などの異体字、嶋・澤などの旧字体、边・岛などの簡体字）で見つからない件をなくす（#415）。字体をそろえる表を1か所に作ってサイトのすべての選手名の検索に入れ、マージまで行う。AI 検索（Worker mj-ask）は次の指示で、この表を写して使う。
決定（2026-12-14、平野さん）

* AI 検索の「字体の違う名字が見つからない」件（CHAT-1214-AIC-124 の (3)）は AIC の系列では直さず、#415 で扱う
* そろえる範囲: 狭い表（髙→高、﨑→崎、邊・邉→辺、齋→斎、齊→斉、濵・濱→浜 など、同じ字の別の形）に、旧字体（嶋→島、澤→沢、櫻→桜、廣→広 など）と簡体字（边・齐・泽・岛・樱・滨・广 など）を加え、1つの表にする
* 表を置く場所: 正本はサイト側の1か所。Worker へは生成のときに `workers/ask/` へ写し（`data-*.json` と同じ流れ）、写しが正本と同じことをテストで確かめる（写すのは次の指示）
* 入れる順: サイトが先（この指示）、Worker が後（次の指示）
* Worker の照合（次の指示で入れる。この指示では表の印だけを用意する）: 今の照合で見つからないときだけ、表で比べ直す。狭い表の字は今と同じ当て方、旧字体・簡体字の字は名前全体が完全に一致したときだけ当てる。今当たっている答えは変えない（2026-12-07 の「名字だけで1人に決まる問いを変えない」を守る）
* この指示のマージは「止まる条件」のマージの条件ですべて確かめられたら行う

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 表の各行に「狭い」と「旧字体・簡体字」の区別の印を付けさせる。サイトはどちらの行も使い、次の指示の Worker は印で当て方を分ける
* 今の照合（チャット側が 70742b1 の時点の mj で読んだ。着手時に確かめ直し、食い違えば止まる）: `assets/search_match.js` の `normalize()`（NFKC・空白の除去・小文字・カタカナをひらがな）と、`scripts/lib/results.py` の `normalize()`（53行。コメントで「同じ」としている）。どちらも字体はそろえていない。pro/・houou 系・ouka・wrcr などのリーグのページと live/ が `search_match.js` を使う
* `search_match.js` を使わずに自前で照合しているページの JS（チャット側の grep で、`normalize('NFKC')` か `toLowerCase()` を含むもの）: `table.js`・`video_wayhome.js`（どちらもリポジトリの最上位）、`assets/saikyo.js`・`assets/title.js`・`assets/live.js`・`assets/log.js`。このうち選手名を照合しているものは要確認（#415 本文の表は 2026-09-19 の計測で、その後ページが変わっている。`jpml_pros.js`・`jpml_titles` は今は無い）。店名などの選手名でない照合は範囲の外
* 生成で `results.py` の `normalize()` を使うのは、`scripts/generate_pro_pages.py` の1044行（読みの頭文字）だけと見ている（要確認）。読みはかななので、表を足しても生成される HTML の中身は変わらない見込み。再生成で変わるのは、照合を寄せたページで `search_match.js` を読む行が増えることと、JS の版の印くらいと見ている（要確認）
* 正本の置き方（`search_match.js` の中か、JS と Python の両方が読める JSON か）は実物に合わせて選んでよい。ページで新しい通信を増やさない形を優先する。JS と Python が同じ結果を返すことをテストで確かめる
* CHAT-1214-AIC-124 のログ（mj-logs の logs/CHAT-1214-AIC-124.md「(3) 字体の違う名字」）: データ側（5大会の名前と別名・名簿・profiles・titles の表記 2,081個）で、髙 9・﨑 5・邊 3・邉 6・齋 9・齊 1・濱 5（参考: 嶋 18・澤 27・櫻 3）。狭い表・広い表とも、そろえても別の2人が同じ表記になる組は0。別名シートに異体字を手で吸収している行が12ある（この指示では消さない。表で要らなくなる行の数を報告に書くだけ）
* live/ のデータの表記ゆれ（同じ人が「高」「髙」の両方で載っている）を寄せるのはシート側の直しで、この指示の範囲の外（#415 本文）
* 書く前にチャット側が見た時点では、未マージの work/ ブランチのうち2本が `assets/pro.js`・`assets/saikyo.js` を変えていた（着手時に下の止まる条件のとおり確かめ直す）

手順

1. #415 の state と、ほかのセッションの着手中のコメントを確かめ、着手中のコメントを残す（本文・状態・ラベルは変えない）。上の「前提」の今の照合と、選手名を照合している箇所（ページの JS・生成の Python）を洗い出してログに表で書く（ファイル・関数・行・選手名かどうか）。
2. 表を1か所に作り（各行に「狭い」「旧字体・簡体字」の印）、`search_match.js` と `results.py` の `normalize()` から使う。手順1で選手名を照合していた自前の箇所は、`search_match.js` の照合に寄せる。テストを足す（表の各字で、異体字のデータを通常の字体で引け、逆も引ける／JS と Python が同じ結果を返す／今の5大会の名前と別名・名簿・profiles・titles の表記で、そろえた結果に別の2人が同じ表記になる組が0）。足したテストは、修正前のコードでは落ちることを確かめる。
3. 全ページを再生成して差分を種類ごとに数え、CLAUDE.md の自己レビューの後、下の条件を満たせばマージする。報告に、平野さんが iPhone で確かめるページ（リンク）と打つ語の例（「髙」「高」「嶋」「岛」を含む形。実在の選手名でよい）を書く。docs/notes/ の照合の記述（`docs/notes/design.md` の #415 の行、`docs/notes/site-findings.md` の表記ゆれの行など、`search_match` と `#415` で docs 全体を検索して出た所）を、実物に合わせて直す。

止まる条件

* #415 が閉じている、またはほかのセッションの着手中のコメントがある
* 「前提」の今の照合（`search_match.js`・`results.py` の `normalize()` の作り）が実物と違う
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が、この指示で変える関数の同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* 表でそろえた結果、別の2人が同じ表記になる組が1つでも出た（マージせず、その字と組の数を報告する）
* テストが1つでも落ちる（自分の変更で落ちると分かっているテストは直してよい）
* 全ページを再生成した差分に、見込みの種類（照合を寄せたページで `search_match.js` を読む行・JS の版の印・シートの変化で説明できる行）のほかが出た（想定外の行を全部書いて止まる）
* `workers/` の下を変える必要が出た（変えずに報告する。Worker は次の指示）
* 範囲の外（ワークフロー・hook・選手名でない照合）を変える必要が出た（変えずに報告するか issue に書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* マージ後の check-run の失敗・push 検知の再生成の失敗は、今回の変更によるものなら止まる。無関係なら原因を報告に書いて残りを進めてよい。push 検知の再生成を待つのは、同じセッションで合計45分まで延長してよい。本番の反映が15分で確かめられなければ「未確認の項目」に回して完了にする

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（決定は docs/decisions の分野のファイルへ）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-ITJ-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-14）

- Chat-Ref の重複: `git log --all -E --grep 'CHAT-[0-9]{4}-ITJ-'`・`docs/logs/CHAT-*-ITJ-*.md` の履歴ともに 0 件
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: すべてある。指示欄の末尾は指示文の最後の行と一致（手順0）
- #415: open。コメント3件はどれも着手中ではない。着手中のコメントを残した（https://github.com/retroeater/mj/issues/415#issuecomment-7685013600 ）
- 作業ブランチ: work/1214-itj はローカル・リモートとも無し → `git checkout -b work/1214-itj origin/cloudflare`（a06857d173）
- 「マージ: 承認済み（チャットで）」は条件つき（承認済み（条件つき））の行ではないので、範囲の例外の確かめは当たらない

### 今の照合（前提との突き合わせ）

- `assets/search_match.js` の `normalize()`: NFKC → 空白の除去 → 小文字 → カタカナ（ァ〜ヶ）をひらがな。字体はそろえない（前提どおり）
- `scripts/lib/results.py` の `normalize()`（53行）: 同じ4段。docstring は「assets/league.js の normalize() と同じ」（#705 で分ける前の名のまま）。字体はそろえない（前提どおり）
- 前提の「自前で照合しているページの JS」は今は形が違う: `table.js` は17行で画像の差し替えだけ（照合なし）。`video_wayhome.js` は既に `search_match.js` の `normalize()` を使う

### 選手名を照合している箇所（cloudflare a06857d173）

| ファイル | 関数・行 | 照合のしかた | 選手名か | この指示で |
|---|---|---|---|---|
| assets/search_match.js | `normalize()` 9〜12行 | 正本 | ― | 表を足す |
| scripts/lib/results.py | `normalize()` 53〜56行 | JS の写し | 読み（かな）の頭文字だけ | 表を足す |
| scripts/generate_pro_pages.py | 1044行 `normalize(kana)[:1]` | results.normalize | 読み（かな） | 変えない（読みはかなで、表の字を含まない） |
| assets/league.js | 78・244・255・310・313行 | mjSearch | 選手名（鳳凰戦・女流桜花・WRC・WRC-R・最強戦のランキング） | 変えない（mjSearch で自動で入る） |
| assets/pro.js | 107・108行 | mjSearch | 選手名（pro/） | 同上 |
| assets/live.js | 261・289・326・408〜410行 | mjSearch | 人名の候補・カードの全文 | 同上 |
| assets/calendar.js | 116・147行 | mjSearch | 選手名 | 同上 |
| assets/top_ask.js | 125・145行 | mjSearch（読み込みは loadGlobal） | 選手名 | 同上 |
| video_wayhome.js | 23〜26行 | mjSearch があれば | 動画の全文（出演者を含む） | 同上 |
| assets/title.js | 340〜347行（入口の `normalize()`）・215行（`searchRules()`） | 自前（NFKC・空白・小文字）＋読みは mjSearch | 選手名・期・大会名 | 自前の `normalize()` に表を通す |
| assets/saikyo.js | 51〜53行 `normalize()`・761〜763行 `playerKey()` | 自前（mjSearch と同じ4段の写し） | 選手名（個人成績・対戦成績） | `playerKey()` を mjSearch に寄せる（個人成績だけ。下の重なり） |
| assets/log.js | 28〜31行 `normalize()` | 自前 | 店名・駅・品書き・投稿者（2人: 谷岡育夫・平野良栄） | 変えない（投稿者は表の字を含まず、照合の大半は店名。選手名でない照合として範囲の外） |
| scripts/research_candidates.py | 1285行（簡略化の注記） | NFKC | 引用文の名前 | 変えない（検索ではない調べ物のスクリプト） |

### 未マージの work/ ブランチとの重なり

`git branch -r --no-merged origin/cloudflare` のうち、この指示で触るファイルを変えているのは origin/work/1214-sug（CHAT-1214-SUG-08、判断待ち）だけ。

- `assets/saikyo.js`: SUG-08 は対戦成績の候補（applySuggest → vsHits など）を変える。`normalize()`・`playerKey()` は変えていない → 別の箇所なので進める
- `scripts/generate_saikyo_pages.py`: SUG-08 は `main()` の `vs_head` の行（対戦成績のページの `<script>`）を変える。対戦成績に `search_match.js` を読ませるには同じ行を変える → **saikyo/vs/ は重なる対象として外す**（#277）。個人成績の `players_head`（`write_menu()`）は SUG-08 が変えていないので進める
- `scripts/tests/test_saikyo_vs.py`: SUG-08 は `JS_FUNCTIONS` の行と末尾のテストを変える。こちらは `JS_FUNCTIONS` の行を変えずに済ませる（`run_js()` と照合のテストだけ変える）
- `assets/log.js`: SUG-08 が変えているが、この指示では変えない

### 表と実装（ff278ec1b5・77884cbf66）

- 表の置き場所: `assets/search_match.js` の `VARIANTS`（`[字, 寄せる先, 印]`、33行）。`scripts/lib/results.py` は `load_variants()` で同じ配列を JSON として読む（JSON ファイルを別に置かず、ページの通信を増やさない形）。`mjSearch` に `VARIANTS`・`fold` を足した
- 中身（データ〈下の 2,080 個〉に出る字と、決定の例の字）:
  - 狭い（9）: 髙→高・﨑→崎・嵜→崎・邊→辺・邉→辺・齋→斎・齊→斉・濵→浜・濱→浜
  - 旧字体・簡体字（24）: 嶋→島・嶌→島・澤→沢・櫻→桜・廣→広・會→会・榮→栄・壽→寿・將→将・條→条・眞→真・當→当・藏→蔵・瀧→滝・萬→万・證→証、简体の边→辺・齐→斉・斋→斎・泽→沢・岛→島・樱→桜・滨→浜・广→広
  - 入れなかった字: データに出るが別の字として使われることのある冨（富）・凜（凛）・渕（淵）・龍（竜）・𠮷（データに無い）。決定の「など」の範囲の判断なので足していない
- `normalize()`（JS・Python）: 今の4段の後に表で寄せる。寄せる先は表の字にしない（続けて寄せない）
- `assets/title.js` の入口の `normalize()`: 表の `fold()` を通す（期・大会名にも掛かるが、両方をそろえるので当たりが増えるだけ）。読み・ローマ字の引く語は前から `mjSearch.keys` なので自動で入る
- `assets/saikyo.js` の `playerKey()`: `mjSearch` があればその `normalize()`。個人成績（`players_head`）に `search_match.js` を足した。対戦成績（saikyo/vs/）は上の重なりで外し、`簡略化:` を残した
- league.js・pro.js・live.js・calendar.js・top_ask.js・video_wayhome.js は `mjSearch.normalize()` を通るので変えていない

### 別の2人が同じ表記になる組

- 数え方: workers/ask の data*.json（5大会の players・people・別名）、data-profile.json の profiles・titles、data-schedule.json の members の名前 2,080 個
- 出所ごと（1つの大会〈別名でつないだ同じ人は1人〉・profiles・titles・members・サイトの索引 houou/ouka/jwrc/wrcr/pro〈旧名は同じ人〉・title の search.json）: どれも **0 組**。テスト `scripts/tests/test_search_variants.py` の `NoCollisionTest`
- 出所をまたいで1つにまとめると（別名でつながる名前を同じ人とし、ほかは名前ごとに別の人とみなす）1組: `髙橋健次`（data.json の鳳凰戦 17期 C2）と `高橋健次`（data-profile.json の titles、第9期新人王戦）。別名でつながっていないだけで同じ人と見られる（年代が合う）が、ここからは確かめられない。サイトの検索は索引ごとに引くので、この組は検索の結果を変えない（タイトル戦の索引には `高橋健次` だけ、鳳凰戦の索引〈houou/search.json〉には `髙橋健次` が無い）。出所をまたいで名前を引く Worker（次の指示）で効く
- 字体をそろえない今の normalize() では、出所ごと・まとめても 0 組

### 別名の行で表があれば要らなくなるもの

- シート「別名」はこの環境から読めない（SHEETS_READER_SA_KEY が無い）。写し（workers/ask の data*.json の aliases・title/search.json の a・saikyo/players の saikyo_aliases、計 41 行）で数えた
- 表の字を含む行は5。表で要らなくなるのは3（日髙志穂→日高志穂・松嶋桃花→松島桃花・髙橋信夫→高橋信夫）。残る2は江嵜晋之介→江崎しんのすけ（字体のほかも違う）・齋藤匡蔵→齊藤匡蔵（斎と斉は別の字）
- CHAT-1214-AIC-124 の「12 行」はシートの全行で数えたもの（写しに出ない行を含む）と見られる。この指示では行を消していない

### テスト

- 自分の変更で落ちると分かっていた既存のテストを直した: `test_search_match.py`（まとめる前の照合の写しを基準にしていたので、基準の normalize() に同じ表を足した。直す前は houou・jwrc・wrcr・pro の索引で「中島」「渡邉」「高橋」など15語が違うと出た）、`test_saikyo_vs.py`（search_match.js の normalize() を正規表現で切り出していたのを require に。`run_js()` で mjSearch を先に置く。`JS_FUNCTIONS` の行は変えていない）、`test_title_js.py`（prepare() の写しと Python の norm() に表を足した）
- 足したテスト `scripts/tests/test_search_variants.py`（7本）: 表の形／Python で両方向／JS と Python が同じ／JS の表と Python の表が同じ／`mjSearch.rank` と title.js の `readingKeys` で各字の両方向で引ける／出所ごとにぶつかる組が0（ワーカーのデータ・サイトの索引）
- 修正前のコードで落ちることの確かめ: origin/cloudflare の作業ツリーに新しいテストだけを置くと 7本中5本がエラー（表が無い）。表だけを置いて寄せない形（`fold` を外した search_match.js・title.js・results.py）にすると `test_search_hits_both_ways`（`['髙<-高', '高<-髙', '﨑<-崎', …]`）と `test_python_folds_both_ways`（`'髙田一郎' != '高田一郎'`）が落ちる。ぶつかる組の2本は守りのテストで、修正前でも通る（`collisions()` が作った組〈髙橋A・高橋A〉を拾うことは別に確かめた）
- 全体: `python3 -m unittest discover -s scripts/tests` → Ran 3309 tests, OK (skipped=1)。`node --test scripts/tests/js/*.test.js` → pass 180 fail 0（再生成のコミットを取り込んだ後にも同じ結果）

### docs（77884cbf66）

`search_match` と `#415` で docs を検索し、照合の記述を直した: docs/notes/design.md（#415 の行）・site-findings.md（表記ゆれの行）・pro-pages.md（照合の規則）・title-pages.md（入口の検索）・live-page-design.md（全文検索の正規化）。perf-baseline.md（計測の記録）・new-site-design.md（退役した文書）・ask-worker.md（Worker は次の指示）は変えていない

### 全ページの再生成（regenerate-page.yml、all、run 49196313047、success、1d1acbb0e8）

| 種類 | ファイル | 行 | 見込みか |
|---|---|---|---|
| 照合を寄せたページで search_match.js を読む行 | saikyo/players/index.html | +1 | 見込み |
| 上の変更による lastmod | sitemap-saikyo.xml | 1 | 見込み（生成物の変化に伴う） |
| 書籍の節（「書籍」シートの読み込み） | pro/ の37ページ・index.html（トップの書籍・今日は何の日の書籍の行）・workers/ask/data-profile.json（37人の books） | pro/ 434行・index.html 168行など | シートの変化で説明できる（CHAT-1214-SUG-07 の時点で書籍のシートの見出しが重複して読めず、本番の書籍の節が消えていた。今回の生成では読めて戻った） |

- title/ のページは変わらない（入口は前から search_match.js を読む）。JS の版の印はページに無い（search_match.js の Cache-Control は `public, max-age=0, must-revalidate`、perf-baseline.md）
- 見込みの外の行: なし

### 自己レビュー（サブエージェント、2回）

1回目（ff278ec1b5〜1d1acbb0e8 の差分。テスト 3309 OK・JS 180 pass を再現）:

| 指摘 | 扱い |
|---|---|
| 要修正: test_saikyo_vs の `run_js` が常に mjSearch を置き、本番の saikyo/vs/ が通る写しの分岐を検査しなくなった | 直した（f656188955。`run_js(search=False)` と `test_player_key_without_search_match`） |
| 要修正: title.js の入口の `normalize()` に足した fold をどのテストも見ていない（戻しても42件が通った） | 直した（f656188955。最上位の `searchKey()` に出して export、`test_variant_inside_name`。fold を外すとこの検査が落ちることを確かめた） |
| 提案: title.js で search_match.js が無いと `searchRules().fold` が例外 | 直した（f656188955。無ければそろえない） |
| 提案: saikyo/players の読み込みの順の検査が無い | 直した（f656188955。`test_search_variants.LoadOrderTest`） |
| 提案: saikyo/vs/ はそろえないまま残る | 意図どおり（#277 の重なり）。続きの作業として #415 に移した |
| 提案: 冨→富・凜→凛 は「狭い」の候補 | 範囲は平野さんの判断。#415 に移した |
| 提案: results.py が assets/search_match.js に依存することをコメントに | 直した（f656188955） |
| 軽微: saikyo.js の `簡略化:` が2行 | 直した（f656188955） |
| 軽微: test_search_match.py の docstring | 直した（f656188955） |

2回目（f656188955 の差分だけ。3312 OK・180 pass。戻すと足した検査が落ちることを写しで確かめた）: 要修正なし。

| 指摘 | 扱い |
|---|---|
| 提案: 新しい `LoadOrderTest` は test_search_match.py の既存の `LoadOrderTest` に寄せられる | 見送り（書き方の提案。#415 に移した https://github.com/retroeater/mj/issues/415#issuecomment-7685541321 ） |
| 軽微: test_search_match.py の docstring の1文の食い違い | 見送り（同上） |

残りの論点（saikyo/vs/、表に入れなかった字、出所をまたぐ1組、レビューの提案）は #415 のコメントに移した。

### マージの前

- check-assets.yml の手動実行: run 49198455525（b1c3bc2a49）success
- origin/cloudflare が進んでいた（e40414a9d8）ので `git merge origin/cloudflare`（7c0169f883）。生成物（pro/・index.html など）は自動で合わさり、衝突は docs/decisions/site-review.md だけ。両側が末尾に節を足した衝突なので両方を残し、日付・番号の順に並べた（`## 2026-12-14（CHAT-1214-ITJ-01）` → `## 2026-12-14（CHAT-1214-RSC-61）`）。両側の最後の行（`- 作業中の回答: なし`）が衝突の外に出てこちらの節から抜けたので、こちらの節に戻した。衝突の印は 0、origin/cloudflare・origin/work/1214-itj のどちらに対しても削除の行は無い
- 取り込みの後のテスト: unittest OK (skipped=1)、node --test fail 0
- cloudflare への push は mj-git-guard が止めた（取り込みのコミットに check-assets の success が無い）。check-assets を取り込みの後の先頭でもう1回手動実行した

### マージと本番の確かめ

- cloudflare が docs だけで2コミット進んでいた（86b760ce7f、CHAT-1214-AIC-128 のログ・決定）ので取り込み（衝突なし）、`git merge-base --is-ancestor origin/cloudflare HEAD` が真を確かめて push: `86b760ce7f..eee45ef0fd  work/1214-itj -> cloudflare`
- check-runs（eee45ef0fd）: Workers Builds: mj success・Workers Builds: mj-ask success
- push 検知の再生成: regenerate-page.yml run 49199079314 success（02:36 UTC。生成物の差は無く、コミットなし）
- 本番（UA に mj-internal）: `/assets/search_match.js` に表と `fold`、`/assets/title.js` に `searchKey`、`/assets/saikyo.js` に `mjSearch.normalize`、`/saikyo/players/` は search_match.js → suggest.js → saikyo.js の順に読む
- 本番の pro/（Playwright）: `mjSearch.VARIANTS` は33行、`normalize('中岛 髙橋')` は `中島高橋`。検索欄に「髙橋」→ 高橋慧・髙橋聡志・髙橋悟志・高橋大輔…、「岛」→ 島口椋多・島崎涼・嶋田卓也・嶋津雄介…が候補に出た
- 平野さんの iPhone の確かめ用の語（今の索引で当たることを node で確かめた）: pro/ で「高橋」（髙橋聡志・髙橋悟志も出る）・「髙橋」（高橋慧なども出る）・「中嶋」（中島寿太郎なども出る）・「岛」（島・嶋の24人）。houou/players/ で「渡辺」（渡邉準也・渡邊悠も出る）。title/ で「嶋」（松島桃花・中島寿太郎なども出る）。saikyo/players/ で「岛」（飯嶋ひとみ・高島芽衣など）

## 報告

- 状態: 完了
- ブランチ: work/1214-itj
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1214-ITJ-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1214-itj
- 確認用URL: プレビューは見ていない（マージの後に本番で確かめた。`## 経過`「マージと本番の確かめ」）。見た目は変えていない
- マージ: 済（eee45ef0fd）
- issue: #415（着手のコメントと、残りの論点〈saikyo/vs/ の続き・表に入れなかった字・出所をまたぐ1組・レビューの提案〉のコメント。閉じていない）
- 判断が必要なこと: なし（#415 に移した）
- 未確認の項目: 平野さんの iPhone での確かめ。ページと打つ語: https://ryoei.pro/pro/ で「高橋」「髙橋」「中嶋」「岛」、 https://ryoei.pro/houou/players/ で「渡辺」、 https://ryoei.pro/title/ で「嶋」、 https://ryoei.pro/saikyo/players/ で「岛」（字体の違う選手も候補・結果に出る。詳しくは `## 経過`）。saikyo/vs/ はまだそろわない（#415）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj eee45ef0）: https://github.com/retroeater/mj-logs/tree/main/guide/eee45ef0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a06857d1.md

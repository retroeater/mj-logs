# CHAT-1223-QIZ-12

- 着手日時: 2026-12-24
- 対象issue: #279
- ブランチ: work/1223-qiz
- 着手時HEAD: 860be6aeb9

## 指示

【Claude作成】Claude Code 向け指示：今日の一問のヒントの選び方を「①で一気に絞れる」形に直す（未公開のまま）
Chat-Ref: CHAT-1223-QIZ-12
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-qiz を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-qiz の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-qiz を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
「今日の一問」/quiz/（#279、未公開）のヒントの選び方と並べ方を変える。詳しいファンが①で「いきなり分かった」と喜べるようにし、「段位: 二段」のような、ほとんど絞れないヒントを無くす。
決定（2026-12-23、平野さん）

* 低い段位はヒントにしない。最初の方のヒントは、詳しい人ならかなり絞り込めるものにする
* 決勝2〜4位・役職・著書のような、その人だけに近い「一撃」のヒントが無い選手は、①を2つの値の組み合わせにする（例「入会22期で、鳳凰戦A2リーグ」）（決定45、案a）

2026-12-20 に平野さんがチャットで述べ、まだ docs/decisions に無いもの（今回あわせて記録する）:

* 段位は六〜七段以上でないとヒントにならない。①には置かない
* 所属は、東京本部以外ならヒントになり、序盤でよい
* 鳳凰戦・女流桜花の今のリーグはヒントに入れてよい
* 期つきの獲得タイトルは大きなヒントなので⑤に向く。決勝2〜4位は詳しい人向けの一撃で、序盤に置きたい

docs/decisions/quiz.md の 2026-12-17（CHAT-1218-QIZ-05）の「強さは人数。⑤は常に誕生日、①〜④は強い順に4つを選び、弱い順に並べる」と「正解にできるのは、使えるヒントが5つ以上ある在籍者」を置き換える。30%の線・ヒント5つ・答え5回・誕生月を使わないこと（決定24）はそのまま。
前提（チャット側。平野さんの決定ではない）

* 選び方の細部（チャット側の判断）:
   * 段位は六段以上だけを使う。所属は東京本部を使わない。どの種類も、在籍者の30%を超える人が持つ値は使わない
   * ①（一撃）: 同じ値の在籍者が3人以下のもの。優先順は、タイトル戦の決勝の2〜4位（「第37期新人王戦 2位」の形。複数あれば上の順位、同じなら新しい期）→ 役職 → 著書（書名）→ 決勝に出た回数 → 最強戦の出場回数 → 鳳凰戦リーグの在籍期数
   * ①（一撃が無い人）: 入会・鳳凰戦のリーグ・女流桜花のリーグ・出身・所属・段位のうち2つの組み合わせで、両方が同じ在籍者が5人以下になるもの。最も少ない組を使い、残りで②〜④が足りなければ次に少ない組にする。表示は「入会: 22期 × 鳳凰戦: A2リーグ」の形
   * ②〜④: ①に使わなかった入会・鳳凰戦・女流桜花・出身・所属・段位から3つ（多ければ持つ人の少ない3つ）。足りなければ決勝の回数・最強戦の出場回数・鳳凰戦リーグの在籍期数、⑤がタイトルの人は誕生日で補う。持つ人の多い順（だんだん絞れる順）に並べる
   * ⑤: 獲得タイトル（期つき、複数あれば新しいもの）。無ければ誕生日
   * 5つを全部開いても1人に絞れない人と、5つそろわない人は正解にしない
* データの出所: 決勝の順位は title/search.json の `p`（名前ごとの [対局番号, 順位]）と `m` にある。回数・期数は pro/json/compare.json の `finals`・`saikyo_times`・`houou_seasons`。新しいデータの入力・シートの読み取りは要らない
* この決まりをチャット側が試したところ（2026-12-23 の cloudflare のデータ）、正解にできるのは在籍 1,097人のうち 417人で、①が一撃の人は 281人、組み合わせの人は 136人だった
* 再生成の日より前の日の出題・ヒントは変えない（平野さんの端末の結果とそろえるため）。再生成の当日の分は、この1回だけ新しい決まりで作り直す（未公開で、当日まで古いヒントが残るのを避けるため）。そのための例外の処理はコードに残さない
* `LAUNCH_DAY` は None のまま（公開は平野さんの明示の指示まで待つ。2026-12-20 の決定39）
* 日ごとのページ・トップのカードにはヒント①が出る。①が今までより長くなる（書名で30字を超えるものがある）

手順

1. `scripts/generate_quiz_pages.py` のヒントの選び方・並べ方と、正解にできる人の決まりを上のとおりに変え、テスト（`scripts/tests/test_quiz_pages.py`）を今の決まりに合わせる。少なくとも、五段以下の段位と東京本部がどのヒントにも出ないこと、①が3人以下の一撃か5人以下の組み合わせであること、5つで1人に絞れることを、実データの全員で確かめる検査を入れる。title/search.json を読むようになるので、title の再生成で quiz も作り直す対象に入るかを確かめ、入らなければ理由と影響をログに書く
2. quiz/ を再生成する。日ごとのページ・OGP 画像・トップのカードで、いちばん長い①（書名・組み合わせ）が、幅 360px で切れない・はみ出さないことを確かめる。崩れれば直す（公開後のトップの枠の高さが①の行数で変わらないことも、公開の状態を手元で作って確かめる。cloudflare には未公開のまま入れる）
3. docs/decisions/quiz.md に決定を足し、置き換えた行に「置き換え」の注記を付ける。スクリプトの冒頭の説明とヒントの決まりを書いた文書の記述を今の決まりに直す。マージ後、本番の /quiz/ と当日の日ごとのページで新しいヒントが出ることを確かめる（15分で本番が古いままなら「未確認の項目」に回して完了にする）

報告には、正解にできる人数、①の種類ごとの人数、⑤の種類ごとの人数を書く（選手の名前と結びつけた値の一覧は書かない）。
止まる条件

* 正解にできる人数が 380〜450人の外になる（数え方の違いを調べ、理由をログに書いて止まる）
* 必要なデータが前提の場所に無い
* quiz/・scripts/generate_quiz_pages.py・そのテスト・assets/quiz.*・トップの今日の一問のカードの部分・docs のほかを変える必要が出た（手順1で再生成の対象の一覧に行を足すのはよい）。トップの公開中の見た目が変わる場合も止まる
* `LAUNCH_DAY` が None でない、または noindex が外れる
* 再生成の日より前の日の出題・ヒントが変わる
* 同じ論点の open issue（#279・#772 を除く）や、他セッションの着手中コメントがある
* 未マージの work/ ブランチが scripts/generate_quiz_pages.py の同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-QIZ-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0: `## 指示` の末尾の行が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref: `git log --all --grep="CHAT-1223-QIZ-12"` は0件。QIZ はこのセッションの最初の指示でないので `XXX` の重複は見ない
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: `origin/work/1223-qiz` はあり、`origin/cloudflare` にマージ済み。ローカルの work/1223-qiz（e820dc3056）は `origin/cloudflare` の祖先 → `git merge --ff-only origin/cloudflare`（着手時 860be6aeb9）
- issue: #279・#772 とも open。最後の着手中のコメントは CHAT-1223-QIZ-11（このセッション、完了のコメントあり）。ほかのセッションの着手中は無い
- 同じ論点の open issue: `search/issues` で「ヒント クイズ」「今日の一問」を引いた。#279・#772 のほかに無い
- 「マージ: 条件つき承認」: docs/notes/branch-operations.md「条件つき承認の条件と止めるもの」で見る。変えるのは未公開の quiz/ の生成と docs の記録で、「止めるもの」（公開・公開済みのページの見た目・費用・データの削除・ガイド文の規則・権限）に当たる見込みは無い。マージの前に改めて見る
- 続きの指示ではない（新しい論点）。「決定」の欄の行はどれも平野さんの判断と読める
- 前提のデータの場所: `title/search.json` に `m`（367件の [題, URL, 年, タイトルの番号]）と `p`（583人の [名前, 写真, [[m の番号, 順位], …], …]）、`pro/json/compare.json` の `players` に `finals`（298人）・`saikyo_times`（158人）・`houou_seasons`（689人）がある。`LAUNCH_DAY = None`
- 未マージの work/ ブランチの重なり（`git branch -r --no-merged origin/cloudflare` と `git diff --name-only origin/cloudflare...<branch>`）:
  - `scripts/generate_quiz_pages.py`・`scripts/tests/test_quiz_pages.py`・`assets/quiz.*`・`quiz/`: 変えているブランチ無し
  - `work/1223-abt`: `docs/decisions/quiz.md` の 2026-12-19 の節の /about/ の行、`docs/notes/static-generation.md` の「ページの一覧」の2行（冒頭の列挙・about の行）、`scripts/regenerate.py` の about_page の行 → どれもこの指示で直す行と別（ログに書くだけ）
  - `work/1221-top`・`work/1223-uix-entry`: トップ（`assets/top.*`・`scripts/generate_top_page.py`）。この指示でトップを変えることになったら改めて見る

### 再生成の対象（手順1の確かめ）
- quiz は `scripts/regenerate.py` の `SHARED_GENERATORS`（生成スクリプトを借りるページ）に無く、`pages_for_changes()` は生成スクリプトの変化でだけ選ぶ。title を作り直す呼び出し（update-live-channel.yml の `target_page: live_pages title_pages pro_pages ryoei_pages top_page ask_data_schedule`）では quiz は作り直さない
- quiz は今も pro/ の生成物（シートの変化で変わる）を同じ形で読んでおり、`all`（update-sns-book.yml・fetch-youtube.yml。`quiz/json/days.json` の履歴では 12-21〜12-23 に毎日5回ほど）の最後（`RUN_LAST`）で title/・pro/ の後に作り直される
- 影響: title の決勝の順位が変わっても、次の `all` までの間は先の日の出題・ヒントが古いまま。今日までの日は前の値を残す決まりなので、どのみち変わらない。行は足さない（足すなら `SHARED_GENERATORS` でなく、読む生成物の依存の仕組みが要る）

### 実装（274ec35deb）
- `scripts/generate_quiz_pages.py`: ヒントの部分を書き直した（`facts_of()`・`holders_index()`・`hints_for()`・`final_places()`・`title_finals()`）。`title/search.json` を `TITLE_SEARCH` で読む。定数 `STRIKE_MAX = 3`・`PAIR_MAX = 5`・`RANK_MIN = 6`・`TOKYO_OFFICE`・`FINAL_PLACES`・`NOT_FIRST`。前の `HINT_KINDS`・`value_counts()`・`title_name()`・`TITLE_PERIOD` は使わなくなったので消した
- 指示文の記述同士の食い違い: 前提（チャット側）は①の組み合わせの種類に段位を含むが、2026-12-20 の平野さんの発言は「段位は①には置かない」。CLAUDE.md の「個別の指定より前提・ルールの側を優先」に従って平野さんの側を取り、①の組み合わせに段位を使わない（`NOT_FIRST`。2026-12-23 のデータでは2人が該当し、別の組になった）
- ⑤の獲得タイトルは data-profile.json の `titles` の先頭（新しい順）。title/search.json の優勝の期を年の降順に並べたものと、在籍者全員で一致することを確かめた（検査 `test_fifth_title_is_newest_win`）
- 正解にできる人: 418人（在籍 1,097人。380〜450 の内）。チャット側の試しの 417人との差は1人で、一撃の側（282 対 281）にある。原因は特定していない（段位を①の組み合わせから外しても人数・内訳は変わらない。レビューで確かめた）
- 検査（`scripts/tests/test_quiz_pages.py`）: 作り物のデータの単体の検査7本と、今のデータの全問を `check_question()` で確かめる検査（五段以下の段位・東京本部が無い、どの値も 30% 以下、①は3人以下の一撃か5人以下の組〈段位なし〉、②〜④は①と別の種類で持つ人の多い順、⑤は獲得タイトルか誕生日、5つで1人）。人数の上限は検査の側に数で書いた（生成の定数を写すと定数の変更を見逃すため）
- 変異の確かめ（生成を1か所ずつ壊して検査が落ちるか）: 段位を五段から・東京本部を出す・一撃を4人まで・組を6人まで・1人に絞る確かめを外す・②〜④を少ない順・決勝の順位を下から・30% を外す・⑤を古いタイトル・組を大きい順・段位を①に、の11通りすべて FAIL（一撃と組の人数は、初めは検査が生成の定数を読んでいて見逃したので、数で書き直した）
- 再生成: 着手時の `quiz/json/days.json` から再生成の日（JST 2026-12-24）の行だけを除いて生成し、この1回だけ今日の分を新しい決まりで作り直した（コードに例外は残さない）。2026-12-16〜12-23 の行は前の値と同じ（`d`・`n`・`id`・`h` と答えのカードの値のすべて）。今日と先の日の行は新しい決まりの `question_pool()` と一致。`format`・`first` は変わらない。今日の前の OGP 画像（`quiz/ogp/2026-12-24-5e0c4d11.png`）は「過去の日の分は消さない」の決まりで残る（どのページも指さない）
- title の再生成で quiz を作り直すか: 上の「再生成の対象」のとおり行は足さない。`scripts/regenerate.py` の RUN_LAST のコメント（quiz は pro/ の生成物を読む）は title/search.json を挙げていないが、指示の範囲の外のファイルなので直さず、生成スクリプトの冒頭と static-generation.md に書いた

### 幅 360px の確かめ
- 日ごとのページ（Chromium、360px、ライト・ダーク）: 今日のページの①の札に、正解にできる人の①すべて（415通り）を入れ、はみ出し（札の横・ページの横）が無いことを確かめた。いちばん長い書名（著書の32字）で3行に折り返す
- OGP 画像: いちばん長い①で、今の `fit_size()`（72px から幅 1040px に入るまで縮める）が 30px にして1行に収まる。切れ・はみ出しなし（手元で描いて目で見た）。直していない
- トップのカード: 公開の形（`quiz_panel(True)` と open の top.json）を手元で作って確かめた。前の CSS（題と①を1行に収め、収まらなければ「…」）では、360px で書名・組み合わせの①が「…」で切れた（1920px でも長い書名は切れた）→ 直した: 題は1行のまま、①は2行まで折り返し、1行でも2行分の高さ（`min-height: 3em`）を取る（`assets/top.css` の今日の一問のカードの規則だけ）。
  - Chromium 360px: ①415通りすべて2行に収まり、カードの高さは 83px で一定（答えた後のマスの1行も 83px）。中身が入る前後で下の「道場部ゲスト」の位置が変わらない（307px → 307px）
  - 幅の広い字体（IPA P ゴシック・WenQuanYi Zen Hei、docs/notes/design.md「字体の見込み」）でも415通りすべて2行に収まる
  - WebKitGTK（`.claude/rules/webkit.md`）の 390px・360px でも同じく415通りすべて2行、高さ 83px で一定、横のはみ出しなし
  - 未公開の今のトップは節ごと hidden なので、公開中の見た目は変わらない
  - 検査 `scripts/tests/test_top_page.py` のカードの規則の確かめ（前の1行の決まり）を新しい規則に合わせた（トップの今日の一問のカードの部分）
- 未マージのブランチとの重なり: `assets/top.css` は work/1221-top が 95〜109 行（`@media` の中に1行ずつ足す）、この指示は 128〜141 行で別の所。`scripts/tests/test_top_page.py` は work/1223-uix-entry が 108 行の後に足し、この指示は 130〜139 行で別の所

### 自己レビュー（新しい文脈のサブエージェント、1回目）
- 渡したもの: 指示文の目的・決定・前提の抜き書き、`git diff origin/cloudflare...274ec35deb 以降のログ`（scripts・assets・docs・days.json・今日のページ）、CLAUDE.md「コード規約」
- 結果: 要修正なし。レビューの側でもテスト（Python 4411 件 OK・skip 1、JS 545 件 pass）と実データの当て（418人、①の内訳・⑤の内訳が上と同じ。2026-12-23 以前の days.json は cloudflare と全件同じ、今日の分は「12-24 を除いて schedule()」の結果と一致、23 ページの og:image がすべて実在）を行った

| 指摘 | 扱い |
|---|---|
| 今日の前の OGP 画像 `quiz/ogp/2026-12-24-5e0c4d11.png` がどこからも指されずに残る | 意図どおり（今日までの画像は消さない決まり。公開時に公開の日より前の画像として消える。消すと一回限りの例外の処理になる） |
| ②〜④に「鳳凰戦: 鳳凰位」「女流桜花: 桜花」が入り⑤より前に分かる人が2人、①が決勝で②〜④に「決勝に出た回数: 1回」が続く人が31人 | 意図どおり（決まりどおり）。見直しの材料として #279 に移した |
| ログの 417/418 の差の見立て（段位を外した分）が実データで当たらない | 直した（ログのみ。上の「実装」の行） |
| 提案: regenerate.py の RUN_LAST のコメントに title/search.json が無い | 見送り（#279 に移した。範囲の外のファイル） |
| 提案: ①の組の `continue` の分岐と、②〜④の種類の優先の単体検査が無い | 見送り（#279 に移した） |
| 提案: `NOT_FIRST` は1要素の定数で直に書く方がよい | 見送り（#279 に移した） |
| 提案: `people_from()` の `finals=None` の既定値 | 見送り（#279 に移した） |
| 提案: top.css のコメントの「決定45」はカードの2行の決定ではない（Code の判断） | 見送り（#279 に移した。報告の「未確認の項目」に書く） |

- #279 へのコメント: https://github.com/retroeater/mj/issues/279#issuecomment-8001590662

### マージ前
- cloudflare が進んでいた（37 コミット。work/1223-uix-entry のトップの入口のタイルなど、`assets/top.css`・`scripts/generate_top_page.py`・`scripts/tests/test_top_page.py` を含む）→ `git merge origin/cloudflare`（0822102cbb）。衝突なし（top.css は先頭への追加で、今日の一問のカードの規則と別の所）
- 取り込み後: `python3 -m unittest discover -s scripts/tests` OK（skip 1）、`node --test scripts/tests/js/*.test.js` 545 pass。公開の形のトップを取り込み後の index.html から作り直し、Chromium 360px で①415通りが2行・カード 83px 一定（中身の入る前後で下の欄の位置 388px のまま）
- check-assets（作業ブランチの手動実行）: 274ec35deb の後の 78e1c61be7 で success（run 51388766541）、取り込み後の 0822102cbb で success（run 51390046719）
- 「止めるもの」（docs/notes/branch-operations.md「条件つき承認の条件と止めるもの」）: 公開・メニュー・サイトマップ なし（`LAUNCH_DAY = None`・noindex のまま、llms.txt・navbar・sitemap は触れていない）、公開中のページの見た目 変わらない（トップの今日の一問の節は未公開の間 hidden で、カードの要素が無いので規則が当たらない）、費用 なし、データの削除 なし（消えるのは先の日の OGP 画像の差し替えだけ）、ガイド文の規則 なし（static-generation.md はページの説明の置き換え、decisions は記録）、hook・権限・鍵 なし → 当たらない
- `check_before_merge.py merge` が「origin/cloudflare が HEAD の祖先でない」で止めた（work/1223-abt の /about/ の公開など 37 コミット）→ 2回目の `git merge origin/cloudflare`（71042eb717）。衝突は `docs/notes/static-generation.md` の「ページの一覧」の隣り合う2行（相手は「このサイトについて」の行、こちらは「今日の一問」の行。今日の一問の行は相手の側では変わっていない）。両立する衝突として両方を残した。解いた結果は次の2行の順（相手の about の行のあと、こちらの今日の一問の行）:
  - `| ビルド時生成（サブディレクトリ、「このサイトについて」） | 1 | `about/index.html`（URL は `/about/`、…）。運営者・情報の扱い・クレジットの1枚（連絡先は載せない。2026-12-24 の決定）。…`（cloudflare のまま）
  - `| ビルド時生成（サブディレクトリ、「今日の一問」） | 2＋日ごとのページ … `scripts/generate_quiz_pages.py` が pro/・title/ の生成物（…`title/search.json`〈決勝の順位〉…）を読み、「今日の選手は誰？」（ヒント5つ。①は3人以下の一撃…）…`（この指示のまま）
  - `docs/decisions/quiz.md`・`scripts/regenerate.py`・`scripts/tests/test_top_page.py` は自動で合わさった
- 取り込み後: Python のテスト OK（skip 1）、JS 545 pass。quiz を作り直して差分なし（書き直した 0・描いた 0）
- 3回目の取り込み（e46c2e9c8b、ワークフロー・update_sns_book.py などを含む。衝突なし）の後、`check_before_merge.py merge` は通ったが、hook が「送るコミットに check-assets の success が無い」で push を止めた → 手動実行（run 51392500453、success）。その間に cloudflare がまた進んだ（pro/ の絞り込みのシートなど）→ 4回目の取り込み（4a89d7f972、衝突なし）、テスト OK・JS 0 fail、check-assets（run 51393615035）success

### マージ
- `python3 scripts/check_before_merge.py merge` 通った（送るコミット 10 件・ファイル 52 件）→ `git push origin work/1223-qiz:cloudflare`: `f83ca52ed6..4a89d7f972`
- check-runs（4a89d7f972）: Workers Builds: mj success（ほか regenerate・sync・check も success）
- 本番（UA に mj-internal、2026-12-24 JST）: `/quiz/json/days.json` 200 でリポジトリと同じ、12-24 の行のヒントは「入会: 39期 × 出身: 岡山県」「最強戦の出場: 1回」「鳳凰戦: C3リーグ」「鳳凰戦リーグの在籍: 7期」「誕生日: 10月23日」。Playwright（360px）で `/quiz/` と `/quiz/2026-12-24/` のヒント①が「入会: 39期 × 出身: 岡山県」、robots は noindex、横のはみ出しなし。`/quiz/json/top.json` は `{"open":false,"days":[]}`、`/assets/top.css` に新しい規則（`min-height: 3em`）
- #279 に完了のコメント（issuecomment-8002137167）

## 報告

- 状態: 完了
- ブランチ: work/1223-qiz
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-QIZ-12.md
- 比較URL: https://github.com/retroeater/mj/compare/f83ca52ed6...4a89d7f972
- 確認用URL: なし（マージ済み。本番で確かめた）。平野さんが見る本番の未公開の URL と正しい見え方:
  - https://ryoei.pro/quiz/ と https://ryoei.pro/quiz/2026-12-24/: ヒント①が「入会: 39期 × 出身: 岡山県」。開いていくと ②「最強戦の出場: 1回」→ ③「鳳凰戦: C3リーグ」→ ④「鳳凰戦リーグの在籍: 7期」→ ⑤「誕生日: 10月23日」
  - 12月23日までの日のページのヒントは前のまま
  - 人数（在籍 1,097人）: 正解にできる人 418人。①の種類は 決勝の2〜4位 254・2つの組み合わせ 136・役職 15・著書 8・鳳凰戦リーグの在籍期数 4・最強戦の出場回数 1。⑤の種類は 誕生日 300・獲得タイトル 118
  - Code が決めた仮置き:
    - 平野さんの「段位は①に置かない」（2026-12-20）とチャット側の前提（①の組み合わせに段位を含む）が食い違ったため、平野さんの側に従った。①の組み合わせに段位は使わない（今のデータで2人の①が別の組になる）
    - 公開後のトップのカードは、①を2行まで折り返し、1行でも2行分の高さを取る（前の決まりの1行では、360px で書名・組み合わせの①が「…」で切れた）。カードの高さは 64px から 83px になり、①の長さにかかわらず一定
    - 種類の表示名は「決勝」「役職」「著書」（書名は『』で囲む）「決勝に出た回数」「最強戦の出場」「鳳凰戦リーグの在籍」
- マージ: 済み（`f83ca52ed6..4a89d7f972`。check-assets.yml は 4a89d7f972 で success）
- issue: #279（完了のコメント）
- 判断が必要なこと: なし（レビューの提案5件と見直しの材料2件を #279 に移した）
- 未確認の項目:
  - 418人とチャット側の試しの 417人の1人の差の原因（一撃の側の差。特定していない）
  - 今日の前の OGP 画像 `quiz/ogp/2026-12-24-5e0c4d11.png` が、どのページからも指されずに残っている（今日までの画像は消さない決まりのため。公開時に消える）
  - iPhone の実機での見え方（Linux の Chromium と WebKitGTK で確かめただけ）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4a89d7f9.md

# CHAT-1208-AIC-87

- 着手日時: 2026-12-08
- 対象issue: 起票予定（#654 にコメント）
- ブランチ: work/1208-aic
- 着手時HEAD: 15451b7f

## 指示

【Claude作成】Claude Code 向け指示：log/ を AI 検索（mj-ask）で聞けるようにする件の起票と、段階A（log/ の自前のデータだけで答える）の調べ Chat-Ref: CHAT-1208-AIC-87 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示。変えてよいのは docs/logs と docs/decisions だけ〉 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
log/（飲食店のログ）を、今のデータ・コンシェルジュ（Worker `mj-ask`、共通ナビの AI 検索）で聞けるようにする。この指示では issue を起票し、段階A の作りを決めるための材料（今の作り・変えるファイル・受け持ち・選択肢）を調べてログに書く。コードは変えない。段階A の形は、この調べの結果を見て平野さんが決める（次の指示）。
決定（2026-12-08、平野さん。MAP のチャットで）

* log/ の AI コンシェルジュ（MAP の検討の「案8」）に着手する（2026-12-07〈CHAT-1207-MAP-01〉の「案8 は後回しにする」を置き換える）
* 担当は AIC の系列にする（`workers/ask/` を2つの系列が並行して変えないため）。issue の起票から AIC の系列で行う
* 段階A を先に行う: log/ の自前のデータだけで答える（駅・投稿者・店名・メニュー・投稿日）。Google マップは呼ばない
* 段階B は段階A の実装の後に行う: Google マップ（Maps Experience agent tools）をつなぎ、徒歩の時間・営業中かどうかを答えられるようにする。無料の枠の範囲内に収まる制限をかけた形にする
* 段階B の1日の上限は、「無料の枠の残りの件数 ÷ 月の残りの日数」で毎日決め直す形（月の前半に使わなければ後半に緩む）にしたい。できなければ均等割（無料の枠 ÷ 月の日数）でよい

前提（チャット側。平野さんの決定ではない）

* 今のコンシェルジュは log/ を扱っていない（docs/notes/ask-worker.md に log/ の記述が無い。チャット側が mj-logs の guide 15451b7f の写しで確かめた）
* log/ のデータは `log/search.json`（`{"people", "shops", "prefs", "areas"}`。店の1件と投稿の1件の形は docs/notes/log-page.md「データの持ち方」）。生成は `scripts/generate_log_pages.py`（`log_pages`）で、毎朝の run-daily のジョブ `logpage` が作り直す。コンシェルジュの `workers/ask/data.json` は週次の `all` と生成スクリプトの push で作り直す（ask-worker.md「データ（data.json）」）。作り直しの時機が違う（要確認）
* 店の数は 1,593、すべて place_id を鍵に持ち、ジャンルはすべて空（CHAT-1208-MAP-05 のログ「今の log/ の作り」、2026-12-07 UTC の `log/search.json`）。「ラーメン」のような問いは、ジャンルでなくメニューの文字から探すことになる
* Google から保存するのは place_id だけ（2026-10-29 の決定、log-page.md「目的」）。段階A でもこれは変えない
* log/ のナビは白地の `navbar.js`（log-page.md「構成」の「白地のナビ」）で、共通ナビ（`assets/nav.js`）の AI 検索のアイコンが log/ に出ているかは未確認（要確認）。画面（`assets/top_ask.js`・`assets/nav.js`）は TOP 系列、Worker（`workers/ask/`）は AIC 系列の受け持ち（ask-worker.md「運用の学び」）
* 段階B について MAP のチャットが残した見立てと未確認の点（決定ではない。issue の本文に「チャット側の見立て」として写してよい）: 動的な上限は、Worker が Google への要求の数を D1 に数え（今の1日の上限と同じ仕組み）、月の合計から残りを出して残りの日数で割れば作れる見込み。数えるのは Worker 自身の数で請求の数ではないので、無料の枠いっぱいでなく少なめ（例: 9割）を元にする。無料の枠が戻る時刻が JST でない可能性がある。1問で複数の要求が出るので、問いの数でなく要求の数で止める。Google 側の1日の割り当ては最後の歯止めとして動的な上限の最大より上に置く。REST で呼び、得た事実をプログラムが答えに書く形なら Google の内容を Claude に渡さずに済む可能性がある（規約の読みとして未確認）。Claude API（Haiku）が Google の「LLM の条件」に合うかは未確認。鍵は GitHub の Secret にあり Worker の Secret には無い。経緯と値は CHAT-1207-MAP-01・CHAT-1208-MAP-02 のログ（値は使う前に公式の文書で確かめ直す）
* 本番の `/api/ask` には問いを送らない（全体で1日200問・IP ごと10問の枠を PRP の撮影と共有しているため、ask-worker.md の冒頭）。調べは読むことと、手元の node・python での試し（Claude・Google を呼ばない）だけにする（費用と枠のため）

手順

1. 同じ論点の issue を、クローズ済みとコメントまで含めて検索する（検索語の例: log/ のコンシェルジュ・AI 検索・mj-ask と log・案8・#654・#665・#723・#725）。同じ論点の open issue があれば起票せずに止まって報告する。無ければ issue を起票する: 題は「log/ を AI 検索（mj-ask）で聞けるようにする（段階A・段階B）」、本文に上の「決定」、段階A・B の範囲、段階B のチャット側の見立てと未確認の点（上の前提の行）、関係する issue（#654・#665・#723・#725 と手順1で見つけたもの）を書き、#654 にこの issue へのリンクをコメントする。ラベルは #654 と同じものを付け、無ければ付けずに報告に書く。新しい issue には着手中のコメントを書き、この指示では本文を起票のときの内容から変えない
2. 段階A の材料を調べて、ログの `## 経過` に表で書く（コードは変えない）:
   * (a) Worker の作り: 大会を足すときに変わる所（`generate_ask_data.py`・`data.json` の形・`query.mjs` の型・`ask.mjs` の1回目の検索条件〈`planSchema()`〉と横断〈`crossAsk()`〉・答えの文をプログラムが書く所・週次の書き出し・テスト）。関数名と行番号を添える
   * (b) データ: `log/search.json` の今の大きさ（bytes と gzip の bytes）、人・店・投稿の数、`data.json` に足すときの大きさの見込み、作り直しの時機の違い（毎朝の `logpage` と週次の `ask_data`）と、それをそろえる案
   * (c) 問いの型の案: 駅の店・投稿者の店・店名・メニューの語・投稿日（年・月）・件数、と出典の URL（log/ の URL パラメータ。log-page.md「URL パラメータ」）。投稿者の名前が5大会の選手名と同じ人の数と名前の一覧（名前は在籍している麻雀プロの公の名前なので書いてよい。在籍・記録の有無など氏名と結びつく属性の一覧は書かない）
   * (d) 画面: log/ に共通ナビの AI 検索のアイコンがあるか（`navbar.js`・`nav.js` と生成のコード、本番の `https://ryoei.pro/log/?v=<任意の値>`）。無ければ、入口を置く案（log/ に共通ナビを入れる・log/ の中に欄を置く・ほかのページの AI 検索で log/ も答える）と、それぞれで変わるファイルと受け持ちの系列（TOP・LOG など）
   * (e) 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で、`workers/ask/`・`scripts/generate_ask_data*.py`・`scripts/generate_log_pages.py`・`assets/nav.js`・`assets/top_ask.js`・`navbar.js`・`log/` を変えているもの
3. 手順2 の結果をもとに、段階A の形の選択肢（入口・問いの型の範囲・データの持ち方）を、選択肢ごとに得・損と変わるファイル・指示の本数の見込みを付けて、ログの「判断が必要なこと」に書く。チャット側の推奨は書かない（推奨はチャットで平野さんに出す）。上の「決定」を docs/decisions の分野のファイル（docs/decisions/README.md で決める）に記録し、2026-12-07（CHAT-1207-MAP-01）の節の「案8 … は後回しにする」の行に置き換えの印（→ 置き換え: 2026-12-08〈CHAT-1208-AIC-87〉）を付ける

止まる条件

* 手順1 で同じ論点の open issue があった、またはほかのセッションの着手中のコメントがある
* 前提の事実が実物と食い違い、どちらが正かでこの調べの範囲が変わる（食い違っても範囲が変わらないものは止まらず、ログに書いて進める）
* 差分が docs/logs と docs/decisions の外に出る
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-87.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章: `## 指示` 欄の末尾は指示文の最後の行（「不明な点があれば…この行が指示文の最後の行です。」）と一致した
- 指示文は改行の一部が落ちた形で貼られた（冒頭の題・Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・作業ブランチの片付けが1行につながっている）。`## 指示` には受け取ったまま写した。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 同じ Chat-Ref のコミット: なし（`git fetch --unshallow` の後に `git log --all --grep`）。`AIC` は既存の系列の続き（最初の指示ではない）
- 0章ゲート: 調べだけの指示（実装を含まない）なので対象外
- issue の state: #654 は open（コメントの対象）。#665 open、#723・#725 closed（経緯の参照だけ）
- 洗い出させる対象と差分の範囲: 調べは読むだけ、差分は docs/logs と docs/decisions だけで食い違いなし
- 指示文の「決定」の欄: 5行とも平野さんの判断と読める（「〜にしたい」も平野さんの希望）。前提の欄はチャット側の前提として分けて書かれている
- 作業ブランチ: `work/1208-aic` はローカル・リモートとも無かったので `git checkout -b work/1208-aic origin/cloudflare`（着手時 HEAD 15451b7f）。ログだけのコミットを先に push した

### 手順1: issue の検索と起票

- 検索（`gh api search/issues`、`is:issue in:title,body,comments`。語: 「コンシェルジュ log」「mj-ask log」「案8」「AI検索 log」「AI 検索 ログ」「コンシェルジュ ログ」「search.json ask」「log/ 質問」）。log/ をコンシェルジュで答える issue は open・closed とも無かった
  - 近いもの: #654（質問欄の統合。本文・コメントに log/ の記述なし）、#693（live/ の全タイトルに答えるかの検討。対象を広げる同じ型なので関係する issue に足した）、#665（ジャンル）
  - #654 の最後のコメントは 2026-12-04 の TOP 系列向けの所見で、ほかのセッションの着手中のコメントは無い
- 起票: #726「log/ を AI 検索（mj-ask）で聞けるようにする（段階A・段階B）」。本文に決定・段階A と B の範囲・段階B のチャット側の見立てと未確認の点・関係する issue（#654・#665・#723・#725・#693）を書いた
- ラベル: #654 にラベルが無いので付けていない
- #726 に着手中のコメント、#654 に #726 へのリンクのコメントを書いた（どちらも末尾に `Chat-Ref:`）。コメントの本文は printf（単一引用符）でファイルに書いて `gh api -F body=@` で渡した。展開の起きない形だが、CLAUDE.md「文章をシェル経由で書かない」には沿っていない（本文に `$`・バッククォートの展開は起きていないことを投稿後に確かめた）

### 手順2: 段階A の材料

#### (a) Worker の作り（大会を足すときに変わる所。log/ は大会でないので、近い先例は横断の型 `schedule`）

| 所 | 今の形（関数・行は 15451b7f の時点） | log/ を足すときに変わること |
|---|---|---|
| データの読み込み | `workers/ask/src/index.mjs` 3〜15行: data.json・4大会の data-*.json・`data-schedule.json`・`data-profile.json` を import して `deps` に入れる | `data-log.json`（仮の名前）を import し `deps.log` に足す。大会（`deps.contests`）には入れない（`contestOf()`・`typesOf()`・名簿の作りが大会の形を前提にしているため） |
| データの生成 | `scripts/generate_ask_data.py`（`build()` 196行・`main()` 247行）と大会ごとの薄い `generate_ask_data_<大会>.py`。先例として `generate_pro_pages.py` が pro/ と一緒に `workers/ask/data-profile.json` を書く（`regenerate.py` の `OUTPUT_OVERRIDES` 107行の `pro_pages`） | 案1: `generate_log_pages.py` が log/ と一緒に `workers/ask/data-log.json` を書く（`OUTPUT_OVERRIDES` の `log_pages` 115行に足す。毎朝の `logpage` で作り直る）。案2: `generate_ask_data_log.py` を足し `regenerate.py` の `SHARED_GENERATORS`・`OUTPUT_OVERRIDES`・`RUN_LAST`（137行）に足す（下の (b)） |
| `data.json` の形 | `{aliases, asof, finals, live, people, players, rankings, urls, version}`（大会） | 大会の形には合わない。別の形 `{version, asof, people, shops}` を持つ（`data-schedule.json` と同じく別ファイル） |
| 検索（`query.mjs`） | `TYPES`（5行）の6型＋`entry`、`HANDLERS`（595行）、`runQuery()`（604行）。大会のデータだけを引く | log/ の検索は `query.mjs` に足さず、`schedule.mjs` と同じく別のモジュール（仮 `log.mjs`）に置く案が近い（`scheduleAnswer()` 123行の形） |
| 1回目の検索条件（`planSchema()` 51〜78行、`plan()` 425行） | 型の enum は `typesOf(c)`＋`schedule` のときだけ `SCHEDULE`。`schedulable()`（1389行）が問いの語（`asksSchedule()`、schedule.mjs 9〜10行）で予定の型と `SCHEDULE_PLAN_LINE` を足す | 型 `log` と引数（駅・投稿者・店名・語・年・月・件数）を足すなら、`planSchema()` の `args`（`required` と `properties`）と system の行を足す。または Claude を呼ばずプログラムが問いから駅名・店名・投稿者を拾う（下の (c)・選択肢） |
| 横断（`crossAsk()` 1463行） | 最初に「予定だけの問い」をプログラムで判定して `scheduleReply()`（1412行）へ（1465〜1469行）。次に `crossContests()`（1277行）で大会を選び、大会ごとに `settle()`（829行）→ 過半が予定なら `scheduleReply()`（1503〜1512行） | 「log/ の問い」を同じ位置（1466行の前後）で見分けて `logReply()`（仮）へ。5大会の流れには入れない。`crossContests()` は名前に記録がある大会を選ぶので、投稿者2人（下の (c)）の名前を含む問いは今は大会の記録へ流れる。見分けの順が要る |
| 答えの文 | プログラムが書く先例: `scheduleAnswer()`（schedule.mjs 123行）と `scheduleReply()`（記録の型 `all:<範囲>:schedule`、時点・出典もプログラム）。Claude が書く先例: `write()` 693行・`writeMany()` 1309行 | 段階A の答え（店の並び・件数・投稿日）は事実だけなので、`scheduleReply()` と同じくプログラムが書ける（2回目の Claude を呼ばない）。ask-worker.md「運用の学び」の「事実はプログラムの文へ」に合う |
| 応答の形 | `{status, lead, answer, notes, asof, sources, remaining, contests, players}`（`scheduleReply()` 1422行） | `contests: []`・`players: []` のままで画面（`top_ask.js`）は変えずに出る見込み（出典のリンクは `sources` の `{label, href}`）。店のカードを出すなら画面の変更（TOP 系列） |
| 記録・週次の書き出し | `record()`（915行）が D1 `questions` に型の文字列を入れる。`weekly.mjs` は型を解釈せずそのまま書く（152行） | 型 `all:log:<型>` を書けば週次の書き出しは変えずに済む |
| 回数の上限 | `ask()`（940行）で1問を数える（全体 200・IP 10） | 段階A は Claude を呼ばない形なら費用は増えない。数え方は今のまま（1問1回） |
| テスト | `workers/ask/test/schedule.test.mjs`（予定の先例）・`cross.test.mjs`・`all.test.mjs`・`route.test.mjs`。生成は `scripts/tests/test_ask_data*.py`・`test_log_pages.py` | `log.test.mjs`（仮）と、生成の検査（案1 なら `test_log_pages.py` に足す）。「log/ の問いでない問いが今までの答えのまま」の検査（`crossAsk()` の分岐の両側） |
| ビルド | mj-ask は `workers/ask/**` を変える push でビルド（ask-worker.md 403行） | 案1 では毎朝の `logpage` のコミットに `workers/ask/data-log.json` が入り、差分がある朝は mj-ask が作り直る（`data-schedule.json` も既に毎朝の作り直しがある） |

#### (b) データ

| 項目 | 値（2026-12-08、作業ブランチの `log/search.json`〈6dddebd3ca、2026-12-07 19:02 UTC の作り直し〉） |
|---|---|
| `log/search.json` の大きさ | 895,089 bytes、gzip 234,649 bytes |
| 人（people） | 2（谷岡育夫 1,665投稿、平野良栄 637投稿） |
| 店（shops） | 1,593（すべて place_id の鍵。`p<投稿ID>` の鍵は0）。駅は296、駅の座標が null の店10、都道府県が空の店10、東京都の外の店63、同じ店名の別の店47組、投稿2件以上の店279 |
| 投稿 | 2,302（年ごと: 2021 67・2022 316・2023 420・2024 526・2025 508・2026 465）。メニューが空の投稿0 |
| ジャンル | 全店空（前提のとおり） |
| `data.json` 系に足す大きさの見込み | 答えに要る列だけ（鍵・店名・駅・都道府県・別名・投稿〈人・日付・メニュー・X の URL〉）で 391,362 bytes・gzip 126,630。X の URL も除くと 268,719・gzip 92,440。今の `workers/ask/*.json` の合計は 1,471,748 bytes・gzip 311,654 なので、gzip で 3〜4割増え 0.4〜0.44 MB 前後（試算は手元の python。Worker の大きさの上限・起動の時間は確かめていない） |
| 作り直しの時機 | `log/search.json`: 毎朝 04:00 JST の run-daily のジョブ `logpage`（`run-daily.yml` 233行、`regenerate-page.yml` で `log_pages`）と週次の `all`。`workers/ask/data.json`: 週次の `all` と生成スクリプトの push（ask-worker.md「データ（data.json）」）。最後の作り直しは log/ が 2026-12-07 19:02 UTC、data.json が 2026-12-01 00:18 UTC。前提の「時機が違う」は実物と一致 |
| そろえる案 | 案1: `generate_log_pages.py` が log/ と同じ実行で `workers/ask/data-log.json` も書く（`pro_pages` が `data-profile.json` を書く先例）。毎朝そろう。log/ の生成を変えるので LOG 系列の受け持ちに触る。案2: `ask_data_log` を別の生成にし、`regenerate.py` で log_pages の後に作る。毎朝そろえるには `run-daily.yml` の `logpage` の `target_page` に並べる（ワークフローの変更）。週次だけなら最大7日ずれる。案3: Worker が本番の `https://ryoei.pro/log/search.json` を読む（ずれは無いが、Worker から自分のサイトへの取得・キャッシュ・失敗時の扱いが増える） |

#### (c) 問いの型の案と出典の URL

log/ の URL パラメータ（log-page.md「URL パラメータ」・`assets/log.js` の `readParams()` 234行）: `tag`（検索語。店名・別名・駅・メニュー・投稿者の名前に部分一致、`log.js` 62行）・`station`・`name`（完全一致）・`store`・`year`（西暦4桁）・`genre`・`pref`・`shop`（店の鍵）。月のパラメータは無い。

| 型 | 例 | 引くデータ | 出典の URL |
|---|---|---|---|
| 駅の店 | 「神保町の店は？」 | 店の駅（突き合わせ用の駅）。駅の一覧は296駅 | `/log/?station=神保町` |
| 投稿者の店 | 「谷岡さんが行った店」 | 投稿の人 | `/log/?name=谷岡育夫`（駅などと組み合わせ可） |
| 店名 | 「〇〇は載っている？」「〇〇に誰が行った？」 | 店名・別名（同名の別店47組に注意） | `/log/?shop=<place_id>`（1店に決まるとき）か `/log/?store=<店名>` |
| メニューの語 | 「ラーメンの店は？」 | 投稿のメニュー・店名の部分一致。例: ラーメン 228投稿・177店、そば 209投稿・161店（「焼きそば」も当たる）、カレー 84投稿・70店 | `/log/?tag=ラーメン` |
| 投稿日（年・月） | 「2024年に行った店」「先月の投稿」 | 投稿の日付 | 年は `/log/?year=2024`。月は URL で絞れない（年の URL か、付けない） |
| 件数 | 「池袋の店は何軒？」「谷岡さんの投稿は何件？」 | 上の型の数 | 上の型の URL |
| 最近・多い店 | 「最近の投稿」「よく行く店」 | log/ のカテゴリ（新着・投稿回数の多い店）と同じ並び | `/log/`（カテゴリ） |

- 投稿者は2人で、2人とも5大会のデータの選手名と同じ名前（谷岡育夫・平野良栄）。大会ごとの内訳（在籍・記録の有無）はここに書かない
- そのため「谷岡育夫の〜」の問いは今 `crossContests()` が記録のある大会へ流す。log/ の問いと大会の問いを、名前ではなく語（店・食べた・行った・ログ・駅名・メニューの語など）で見分ける必要がある

#### (d) 画面

- コード: `navbar.js` 72〜73行が `/log/` で `newNavCurrent = 'リソース'` を立て、141行の `if (newNavCurrent)` で白地の帯を作り、AI 検索のボタン（`#mj_nav_ask`）と `assets/nav.js` の読み込みを足す（172〜193行。174行の id、192行の読み込み）。`assets/nav.js` の `ASK_CONTEXTS`（19行）に `/log/` は無いので、log/ では `context` は null（5大会の横断）、入力欄の例は既定の「例：現鳳凰位は？」（`ASK_PLACEHOLDER` 37行）
- 本番: `https://ryoei.pro/log/?v=aic87` を Playwright で1回開いた（UA に `mj-internal`、問いは送っていない）。HTTP 200、`#mj_nav_ask`（aria-label「AI に質問」）あり、`/assets/nav.js` を読み込み、押すと欄が開き例は「例：現鳳凰位は？」
- 前提の「アイコンが出ているかは未確認」→ 出ている（範囲は変わらないので止まらずに進めた）
- 入口の案と変わるファイル・受け持ち:

| 案 | 変わるファイル | 受け持ち |
|---|---|---|
| E1: 今のアイコンのまま、log/ では context を log にする（`ASK_CONTEXTS` に `'/log/': 'log'`、例文を log/ 向けに） | `assets/nav.js`（＋ `scripts/tests/js/` の nav の検査）、Worker の `ask()` が `context: "log"` を受ける（今は知らない値で 400、`contestData()` 1000行） | 画面 TOP、Worker AIC |
| E2: context は付けず、どのページの AI 検索でも log/ の問いに答える（Worker が問いの語で見分ける） | Worker だけ（`workers/ask/`） | AIC |
| E3: log/ の中に専用の欄を置く（検索欄の横・下など） | `scripts/generate_log_pages.py`・`assets/log.js`・`style.css`（＋ Worker） | LOG（＋ AIC）。2026-11-04 にページの中の質問欄をやめて共通ナビに一本化した決定（ask-worker.md 冒頭）と逆向き |
| E1＋E2 | 上の2つの和 | TOP・AIC |

#### (e) 未マージの work/ ブランチ

`git branch -r --no-merged origin/cloudflare`（`git fetch --prune` の後）を、対象のパス（`workers/ask/`・`scripts/generate_ask_data*.py`・`scripts/generate_log_pages.py`・`assets/nav.js`・`assets/top_ask.js`・`navbar.js`・`log/`）で三点の差分を見た。

| ブランチ | 対象のパスの変更 | 中身 |
|---|---|---|
| `work/1205-top` | `navbar.js` | CHAT-1206-TOP-38（判断待ち）。`/top/` の分岐を `/` と `/index.html` に替える（新トップを index.html に）。`/log/` の分岐は変えていない |
| ほか9本（1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1208-aic・1208-gdv-rules・1208-map-quota・1208-mwg・1208-snb） | なし | `work/1208-map-quota`（CHAT-1208-MAP-07）はログだけ。段階B の枠に関わる可能性があるので段階B の前に見る |

### 手順3

- 選択肢は `## 報告` の「判断が必要なこと」に書いた（推奨は書かない）
- 決定を `docs/decisions/operations.md` に「2026-12-08（CHAT-1208-AIC-87）」として足した（log/ の決定と、置き換える案8 の行がこのファイルにあるため）。2026-12-07（CHAT-1207-MAP-01）の節の案8 の行末に「→ 置き換え: 2026-12-08（CHAT-1208-AIC-87）」を付けた
- docs/logs・docs/decisions だけの差分なので、冒頭の「マージ:」の行のとおり cloudflare へ入れる

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-AIC-93
- ブランチ: work/1208-aic
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-AIC-87.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-aic
- 確認用URL: なし
- マージ: ログと決定のみ（docs/logs・docs/decisions だけ。a8a9694797。取り込みの衝突は docs/decisions/operations.md の末尾の追記どうし〈CHAT-1208-MAP-07 と本指示〉で、両方の節を残して解いた）
- issue: #726（起票・着手中のコメント）、#654（#726 へのリンクのコメント）
- 判断が必要なこと:
  - 段階A の形（材料は `## 経過`「手順2」）。3つの軸を1つずつ選ぶ。指示の本数は実装・自己レビューまでで、本番の確かめの往復は含めない見込み
  - 入口:
    - E1 log/ では今の AI 検索のアイコンに `context: "log"` を付ける。得: log/ を開いた人の問いを log/ で答えると決め打てる・例文を log/ 向けにできる。損: 画面（`assets/nav.js`、TOP 系列）と Worker（`ask()` が `"log"` を受ける）の2系列。ほかのページからは答えない。本数: TOP 1本＋AIC 1本
    - E2 context は付けず、どのページの AI 検索でも Worker が問いの語で log/ の問いを見分ける。得: Worker だけ（AIC 1系列）。トップなどからも聞ける。損: 見分けの誤り（投稿者の2人は5大会の選手名と同じ名前、駅名・「そば」など一般の語）で今の大会の答えが変わるおそれ。log/ の例文は「現鳳凰位は？」のまま。本数: AIC 1本（例文を変えるなら TOP 1本）
    - E3 log/ の中に専用の欄を置く。得: log/ の検索と並べて見せられる。損: 2026-11-04 にページの中の質問欄をやめ共通ナビに一本化した形と逆向き。LOG（生成・`assets/log.js`・`style.css`）と AIC の2系列。本数: LOG 1本＋AIC 1本
    - E1＋E2: log/ では context で決め打ち、ほかのページでは語で見分ける。損得は両方の和。本数: TOP 1本＋AIC 1本
  - 問いの型の範囲:
    - Q1 駅・投稿者・メニューの語・件数だけ（出典の URL は `station`・`name`・`tag` で組める）。得: 小さく出して週次の書き出しで実際の問いを見られる。損: 決定の5項目のうち店名・投稿日が後回し
    - Q2 決定の5項目（駅・投稿者・店名・メニュー・投稿日〈年・月〉）と件数。得: 決定の範囲どおり。損: 月は log/ の URL で絞れない（出典は年の URL か付けない）。同名の別店47組の扱いが要る
    - Q3 Q2 に組み合わせ（駅×メニュー×年）と「最近」「よく行く」を足す。得: 言葉の問いの幅が広い。損: 見分け・引数が増え、検査が増える。本数は Q1・Q2 より +1 本の見込み
  - 問いの読み方（Q の範囲と組み合わせて選ぶ）:
    - R1 プログラムが問いから駅名（296駅）・店名・投稿者・メニューの語・年を拾い、Claude を呼ばずに答える（`scheduleReply()` の先の「予定だけの問い」と同じ形）。得: 費用0・答えの事実はすべてプログラム。損: 言い換え（「谷岡さん」「ラーメン屋」「去年」）の読みを語の一覧で持つ。拾えない問いは「答えられません」
    - R2 1回目（`planSchema()`）に型 `log` と引数を足して Claude に読ませ、答えはプログラムが書く。得: 言い換えに強い。損: 5大会の1回目の指示が変わり、今の答えが変わらないことの検査が要る。1問の Claude の呼び出しは今と同じ数
  - データの持ち方:
    - D1 `generate_log_pages.py` が log/ と一緒に `workers/ask/data-log.json`（答えに要る列だけ。gzip 約 0.09〜0.13 MB）を書く。得: 毎朝の `logpage` で log/ とそろう。`pro_pages` が `data-profile.json` を書く先例がある。損: log/ の生成（LOG 系列）に触る。差分のある朝ごとに mj-ask が作り直る。本数: D1 は Worker の指示に含められる（生成と Worker を1本で）か LOG 1本
    - D2 生成 `ask_data_log` を別に足す（`regenerate.py` の表）。得: log/ の生成に触らない。損: 毎朝そろえるには `run-daily.yml` の変更（ワークフローの手動実行の確かめが要る）、週次だけなら最大7日ずれる。本数: AIC 1本（ワークフローを変えるならその確かめ込み）
    - D3 Worker が本番の `/log/search.json` を取る。得: 生成を変えない・ずれ無し。損: Worker から自分のサイトへの取得・キャッシュ・失敗時の扱いが増え、テストで差し替えが要る。本数: AIC 1本
- 未確認の項目:
  - Worker の大きさの上限と、data-log.json を足したときの起動の時間（手元の試算は gzip で 0.4〜0.44 MB 前後の合計。Workers のプランは docs/notes/cloudflare.md で見つからず、Cloudflare のダッシュボードで平野さんが見れば分かる）。段階A の実装の指示で、wrangler の build の大きさを見て確かめる
  - 段階B のチャット側の見立てと未確認の点は #726 の本文に写した（この指示では確かめていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1b895f94）: https://github.com/retroeater/mj-logs/tree/main/guide/1b895f94

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b895f94/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b895f94/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b895f94/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b895f94/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b895f94/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b895f94/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

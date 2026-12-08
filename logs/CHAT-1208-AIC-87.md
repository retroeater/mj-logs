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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fc74a414）: https://github.com/retroeater/mj-logs/tree/main/guide/fc74a414

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fc74a414.md

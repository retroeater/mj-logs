# CHAT-1207-AIC-76

- 着手日時: 2026-12-07
- 対象issue: #654
- ブランチ: work/1207-aic
- 着手時HEAD: 9961f55d25

## 指示

【Claude作成】Claude Code 向け指示：AI 検索で「タイトルを取ったのは何回？」をタイトル戦のデータ（title/search.json）で答える（N3）。AIC-74 の残りを持ち越しの一覧に足す Chat-Ref: CHAT-1207-AIC-76 マージ: 承認済み（チャットで。条件つき。下の「マージの条件」をすべて満たしたときだけ。2026-12-07 に平野さんがこの条件でのマージを単独の問いで認めた。PRP の告知動画の初版の指示が着手済みでも、この変更のマージはこの承認で足りる）。本番で外れたら、マージのコミットを revert して cloudflare へ入れ、止まる（下の手順5） 貼る時機: CHAT-1207-AIC-75 のマージの後（`workers/ask/` の AIC-75 の変更が origin/cloudflare に入り、そのコミットの `Workers Builds: mj-ask` が success）。0章で確かめ、満たされなければ何もせず止まる 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-aic を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。「貼る時機」の条件（AIC-75 のマージと `Workers Builds: mj-ask` の success）を確かめる。

目的
週次の書き出し（12-01 08:31）で「こばりしんのタイトルを取ったのは何回？」が「【鳳凰戦】答えられません。」になった（CHAT-1207-AIC-73 の N3）。タイトルの回数・獲得タイトルを聞く問いに、サイトのタイトル戦のデータ（`title/search.json`）で答えるようにする。あわせて、AIC-74 で残った名前の混ざり2つを持ち越しの一覧に足す。
決定（2026-12-07、平野さん）

* タイトルの回数・獲得タイトルを聞く問いは、タイトル戦のデータ（`title/search.json`。区分＝連盟・状態＝継続のタイトル戦の決勝）で答える
* 優勝の無い人は「〈名前〉さんの獲得タイトルはありません。」と言い切る（「0回」は使わない。範囲の括弧書き〈ryoei.pro のタイトル戦に載る大会、など〉は付けない）
* 優勝のある人は、獲ったタイトルと期を並べる
* AIC-74 の報告の残り2つ（1つの大会で答える問いでは今までどおりその大会で名前を決め、記録の無い人が候補に残りうること／どれかの大会で完全一致する名前で、別の大会の部分一致の別の人に当たる混ざり〈今のデータで5つの名前〉）は、持ち越しの一覧に入れ、週次の書き出しで実際に聞かれたら直す
* この指示のマージは「マージの条件」をすべて満たしたときに Code が行ってよい（単独の問いで承認）

前提（チャット側。平野さんの決定ではない）

* 獲ったタイトルの並べ方・値は、pro/ の個別ページの「獲得タイトル」（docs/notes/pro-pages.md「個別ページ」5.。`title/search.json` の決勝の行のうち優勝の期を、期の名前〈「第42期鳳凰戦」。title/ の期のページの名前を正式名称〉で新しい順にすべて）と同じにする。同じ関数・同じ値で作り、ずれないようにする（Worker のデータに足す形は実物に合わせてよい）
* 文はプログラムが書く（Claude に書かせない）。答えの形の例: 「白鳥翔さんの獲得タイトルは2つです。第42期鳳凰戦、第41期鳳凰戦。」（文面は実物に合わせてよい。多い人の並べ方は、pro/ の個別ページと同じくすべてを想定）
* 今は champions の型で、名前で1人に決まっても1位の行が0件なら `found` が false になり「答えられません。」になる（AIC-73 の `## 経過`「N3」）。「白鳥翔の…」は「鳳凰位は2回です」と答えていた。この問いの見分け（タイトル・獲った・何冠 などの語）と、既存の champions の型（鳳凰位の一覧・入会期で絞った問い〈「23期生の鳳凰位は？」〉）との分け方は実物に合わせて決めてよい。既存の champions の答え（「現鳳凰位は？」「23期生の鳳凰位は？」）は変えない
* 名前が候補（2人以上）のときは、今の候補の答えのまま
* 持ち越しの一覧は docs/notes/ask-worker.md「持ち越しの一覧（週次の書き出しで実際に聞かれたら直す候補）」。AIC-74 の報告の2つの文面（5つの名前を含む）をそのまま足す
* 本番の AI 検索の枠は IP ごとに1日10問・全体で1日200問。PRP も同じ枠を使う。本番で確かめる前に `GET /api/ask/status` で残りを見る

手順

1. champions の型・横断の流れ・pro/ の個別ページの獲得タイトルを作る関数を読み、前提と食い違えば止まる
2. タイトルの問いの答えを入れ、テストを足す: 「こばりしんのタイトルを取ったのは何回？」が「こばりしんさんの獲得タイトルはありません。」、「白鳥翔のタイトルを取ったのは何回？」が獲ったタイトルと期を新しい順に並べる（値は pro/ の個別ページと同じ）、「現鳳凰位は？」「23期生の鳳凰位は？」と、タイトル以外の問い（「白鳥翔の成績は？」「白鳥翔について知りたい」「内藤」）の答えが変わらない。テストはデータから読む形（期待値をデータから計算して作る形は採らない）
3. docs/notes/ask-worker.md（タイトルの問いの答え方。「次の週次の確認（2026-12-14）で見ること」の「直す候補」から N3 を外す。持ち越しの一覧に AIC-74 の残り2つを足す）と docs/decisions/operations.md（AIC-75 の節の後に、この決定）を直す。ローカルで作った2つの例の問いの答えの全文を `## 経過` に書く
4. マージの条件をすべて満たしたら cloudflare へ入れる（push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめる）。そのコミットの `Workers Builds: mj-ask` の check-run が success になるまで待つ。データの生成を足したなら、マージ後の作り直しの run の成功とデータのコミットの `Workers Builds: mj-ask` の success も待つ
5. 本番で確かめる: `GET /api/ask/status` で残りが10問以上あるのを確かめてから、「こばりしんのタイトルを取ったのは何回？」と「白鳥翔のタイトルを取ったのは何回？」の2問だけを本番に送る。決定の形どおりなら完了。外れたら、マージのコミットを revert して cloudflare へ入れ、revert のコミットの `Workers Builds: mj-ask` の success を待って止まる（判断待ち）。残りが10問未満なら本番では送らず、未確認の項目に書く

マージの条件

* `workers/ask/` のテストと、足したデータの生成の検査がすべて通る
* 「こばりしんのタイトルを取ったのは何回？」の答えが「こばりしんさんの獲得タイトルはありません。」になる（ローカルの再現）
* 「白鳥翔のタイトルを取ったのは何回？」の答えの獲得タイトルが、pro/ の個別ページ（`pro/<slug>/` の生成物）の「獲得タイトル」と同じ並び・同じ値になる（獲得タイトルの多い人をもう1人選んで同じく突き合わせ、ログに書く）
* タイトル以外の問いと、既存の champions の問いの答えが今と変わらない
* 決定に無い答えの形を選ぶ必要が出たら、マージせずに「判断待ち」で止まる

止まる条件

* 「貼る時機」の条件が満たされない
* 前提（champions の型の流れ・獲得タイトルの関数）が食い違い、どちらが正か判断が要る
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が `workers/ask/src/` の同じ関数（champions・横断の答えの組み立て）や、pro/ の生成の獲得タイトルの関数を変えている、または取り込みで衝突する。ask-worker.md・operations.md の衝突は、両方の変更が両立するとき（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA、`Workers Builds: mj-ask` の check-run の URL、本番の2問の答えの全文を `## 経過` に書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-AIC-76.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj df5c79d9）: https://github.com/retroeater/mj-logs/tree/main/guide/df5c79d9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/df5c79d9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/df5c79d9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/df5c79d9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/df5c79d9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/df5c79d9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/df5c79d9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

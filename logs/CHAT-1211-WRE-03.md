# CHAT-1211-WRE-03

- 着手日時: 2026-12-11
- 対象issue: なし
- ブランチ: work/1211-wre-2
- 着手時HEAD: 1276789db3

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の答えの2点を調べる（WRC-R 第8期の通過ボーダーを答えられない／得点の小数点以下 .0 が落ちる） Chat-Ref: CHAT-1211-WRE-03 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1211-wre-2 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが本番の wrcr/ の質問欄（AI 検索、Worker mj-ask）で試した答えに2つの問題があった。原因を調べ、直し方の案を出す（この指示ではコードを変えない）。
決定（2026-12-11、平野さん）

* 問い「第8期の通過ボーダーは何位でしたか？」に、答えは「通過ボーダーの順位が直接示されていない。上位10人の順位と得点で、いずれも『通過』」と返した。正しくは「通過」は29位まで
* 答えの「266ポイント」は「266.0」と書きたい。得点はすべて小数点以下1桁で書く（「すべからく」）

前提（チャット側。平野さんの決定ではない）

* 本番の答え（平野さんの画面写し、2026-12-11 16:32）: 出典「第8期 予選の順位変動」、データ「WRC-Rリーグ 第8期終了時点」。答えの下のカードは児玉佳宏・松本京也
* チャット側の見立て（要確認）: (1) 選手の並ぶ結果を上位10人（`NAMES_MAX`）に切って渡すため（docs/notes/ask-worker.md の `answerInput()` の項）、11位以下の「通過」が渡らず、通過の人数・最下位の通過者が分からない。(2) 得点が JSON の数で渡り 266.0 が 266 になるか、答えの文を書く Claude が整えている
* 「得点はすべて」の範囲は、まず AI 検索の答え（4大会と横断）と見ている。サイトのページの表示で .0 が落ちている所があるかは未確認（要確認）
* AI 検索は Chat-Ref 系列 AIC の担当。AIC の未マージの作業ブランチが `workers/ask/` を変えていることがある（要確認）

手順

1. 同じ論点の issue（AI 検索の答えの得点の書き方・通過ボーダー・上位10人の切り方。クローズ済みも）を検索し、あればログに書く。`git branch -r --no-merged origin/cloudflare` の各ブランチで `workers/ask/` と `scripts/generate_ask_data*.py` の差を見て、重なりをログに書く。
2. (1) について、問い「第8期の通過ボーダーは何位でしたか？」（context wrcr）を、本番の API を呼ばずにコード（`ask.mjs` の plan の型・検索・`answerInput()`、`workers/ask/data-wrcr.json` の中身）とテストの道具で追い、どの段で「通過」の範囲（29位まで・29人）が答えに渡らないかを、関数名と行番号つきでログに書く。jwrc/・houou/（昇級・降級）・ouka/ で同じ型の問い（「第○期の通過（昇級）ボーダーは何位？」）が同じく答えられないかも、同じ方法で確かめて表にする。
3. (2) について、答えに渡る得点の値の形（数か文字か、小数点以下の桁）と、`ANSWER_SYSTEM`・`answerSystem` の得点の書き方の指示を、4大会と横断で洗い出して表にする。サイトの生成物（houou/・ouka/・jwrc/・wrcr/・saikyo/・pro/ の得点の表示）で .0 が落ちる所があるかも grep と本番の数ページで確かめて書く。そのうえで、(1)(2) それぞれの直し方の案を2つ程度、メリット・デメリット・変わるファイル・テストと、推す案とその理由つきでログに書く。

止まる条件

* 同じ論点の open issue があり、他セッションの着手中コメントがある（ログに書いて止まる）
* 本番の mj-ask の API を呼ぶ必要が出た（呼ばずに止まり、理由を書く。1日の上限があるため）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WRE-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1276789d）: https://github.com/retroeater/mj-logs/tree/main/guide/1276789d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1276789d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1276789d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1276789d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1276789d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1276789d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1276789d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

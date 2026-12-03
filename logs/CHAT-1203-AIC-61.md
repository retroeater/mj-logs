# CHAT-1203-AIC-61

- 着手日時: 2026-12-03
- 対象issue: #654
- ブランチ: work/1203-aic
- 着手時HEAD: 6979de9cd

## 指示

【Claude作成】Claude Code 向け指示：player の答えで、最強戦以外の大会でも最初の文の言い直し（出場の数・直近の期の結果）を落とし、AIC-59・60 で止めた起票と記録を行う（CHAT-1203-AIC-60 の続き） Chat-Ref: CHAT-1203-AIC-61 マージ: 承認済み（チャットで、2026-12-03、平野さん。条件: テストが通る・`Workers Builds: mj-ask` が success・本番の3問で答えがデータと一致し、最初の文と同じ中身の言い直しが無い）。本番の3問で外れたら、戻す指示を待たずにこの指示の src のマージを revert して cloudflare へ push して止まる。本番の要求は、この指示で3問まで使う 貼る時機: 本番の AI 検索の1日の残りが3問以上あるとき（0章で確かめる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-aic を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-aic origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。識別子 `AIC` はこのチャットの系列（AIC-01〜60 で使用。AIC-17・24・31 は欠番）。`GET /api/ask/status` で本番の1日の残りを確かめ、3問に満たなければ何もせず止まる（残りの数をターミナルに書く）。

目的
CHAT-1203-AIC-60 の本番の3問で、白鳥翔の WRC リーグの欄に、最初の文と同じ中身の言い直し（「WRCリーグには第4期と第6期の2回出場し、第6期は予選を通過しました。」）が残った。AIC-57 の直しは「直近」の語と最強戦の出場の数しか見ていないので、5大会で同じ形を落とす。あわせて、AIC-59・60 で止めた起票と記録を行う。
決定（2026-12-03、平野さん）

* 782b0966c（AIC-57 の直し）は revert しない
* 最強戦以外の大会でも、最初の文の言い直し（出場の数と、直近の期・年度の結果）を `playerTextProblems()` で落とす。落とすのは Claude の続ける文だけで、最初の文は残す
* 止めた手順（候補を出す課題の起票、AIC-57・58 のログを完了にする、持ち越しの一覧の写し、記録）もこの指示で行う
* 起票の中身は CHAT-1203-AIC-60 の指示文の「決定」のとおり（ナビの AI 検索の欄で、入力中に選手名の候補を出す。AIC が引き取る。入れるのは pro/ の公開〈#641〉の後。候補の行き先は pro/ の個別ページ。候補の出どころは `pro/search.json`〈Worker のデータは増やさない〉。AI 検索が上限・停止で使えないときに限らず、常に出す。候補を選べばその選手のページへ移り、選ばずに送れば今のとおり AI に聞く。この指示では課題を起こすだけで、作らない）
* マージは冒頭の「マージ:」の行の条件で承認

前提（チャット側。平野さんの決定ではない）

* 直し方の案（どちらも入れてよい。どう入れたかと理由をログに書く）: (a) 出場の数の検査（今の `SAIKYO_TIMES` の「N回出場」「出場数」「1〜3桁のN年度」）を5大会に掛け、「N期出場」も足す (b) 最初の文が書いた直近の期・年度（例「第6期」「2026年度」）を続ける文がもう一度書き、結果の語（通過・敗退・残留・昇級・降級・決定戦・位 など）を伴うなら落とす
* タイトルの期の文（「第41期・第42期の鳳凰位です。」など。`withTitle()` がプログラムで付ける見込み〈要確認〉）や、直近でない期の結果（例「第32期にはA1リーグで1位」）、通算の値（例「最強位は2回で、ファイナルトーナメントに出た年度は9回です。勝率は.556です。」）は落とさない。AIC-60 のログ `## 経過` の表の続ける文を、落ちる・落ちないのテストに使う
* 本番に入ったかは、src のマージのコミットに `Workers Builds: mj-ask` の check-run が success で付いたかで見る（mj-ask は `workers/ask/**` を変えるコミットでビルドする。CHAT-1203-AIC-59 のログ）。空のコミットは使わない
* ログの直し: AIC-60 のログの状態の末尾に `/ 続き: CHAT-1203-AIC-61` を足す。CHAT-1202-AIC-57・58 のログは、状態を「完了」に、「判断が必要なこと」を「なし（回答: CHAT-1203-AIC-60・61 で本番を確かめた）」に直す（#631）。持ち越しの一覧の正は、AIC-57 のログの「未確認の項目」から、このログの「未確認の項目」に全文で写す

手順

1. 実物で確かめ、直す: `workers/ask/src/ask.mjs` の `playerTextProblems()`・`SAIKYO_TIMES`・`LATEST_WORD`・`withTitle()` と、AIC-60 のログ `## 経過` の表を読む。前提の案のとおり直し、テストを足す（AIC-60 の白鳥翔の WRC リーグの文が落ち、表の「言い直し 無し」の文は落ちない。直す前の src では落とす側のテストが fail し、直した後は pass する、#310）。`node --test 'workers/ask/test/*.test.mjs'` と `python3 -m unittest discover -s scripts/tests` を通す。自己レビュー（docs/notes/self-review.md）を受ける
2. マージと本番: cloudflare へマージし、src のマージのコミットに `Workers Builds: mj-ask` が success で付くのを15分まで待つ。付いたら、pro/ の個別ページと同じ形 `{"question":"これまでの成績は？","contest":"all","context":null,"player":<名前>}` で3問聞く（白鳥翔と、WRC リーグか女流桜花の出場がある選手2人。Code がデータで選び、理由を書く）。問い・データの答え・本番の答えを表にし、言い直しが無いこと、事実がデータと一致することを見る。外れたら冒頭の「マージ:」の行のとおり revert して止まる
3. 起票と記録: 同じ論点の open issue を検索し（クローズ済みも含める。#235 は除く）、無ければ候補を出す課題を起こす（本文に決定の中身を全部、#641 を待つこと、`assets/top_ask.js` は PRP の公開のブランチ work/1101-prp-pub でも変えていること〈CHAT-1202-PRP-46〉を書く。ラベルは既存の分け方に合わせる）。前提のログの直しと、持ち越しの一覧の写しを行う。#654 に結果をコメントする（本文・状態・ラベルは変えない）。docs/notes/ask-worker.md（「答えの事実を誰が書くか」の player の行、「運用の学び」に、mj-ask のビルドの見方〈`workers/ask/**` を変えるコミットでビルドする。Cloudflare の Deployments の左の列は版の ID でコミットの SHA ではない〉と、この直し）と docs/decisions/operations.md に「2026-12-03（CHAT-1203-AIC-61）」として、上の決定と結果を書く（追記先の今の内容を読んでから）

止まる条件

* 0章で、本番の1日の残りが3問に満たない
* 手順1で、実物が AIC-60 のログの表と食い違う
* 手順2で、15分待っても `Workers Builds: mj-ask` が付かない、または failure になった（3問は聞かない。付いた check-run の表を書き、平野さんが Cloudflare の画面で見る所〈mj-ask の Deployments の一番下の View build history〉を「判断が必要なこと」に書く）
* 手順3で、同じ論点の open issue がある（起こさずに、番号を報告に書く。ほかの記録は行う）
* 追記先が上の決定と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張して報告に書く）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧。PRP の work/1101-prp-pub を含む）が `playerTextProblems()`・`SAIKYO_TIMES`・`LATEST_WORD` か同じテストを変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで生成物でない文書が衝突した。ただし、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* 2回目のレビューの後に直した（マージせず判断待ち、docs/notes/self-review.md「収束」）
* 手順2の本番の確かめで外れた（revert して止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。起こした issue の番号を「issue:」の行に書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-AIC-61.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6979de9c）: https://github.com/retroeater/mj-logs/tree/main/guide/6979de9c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md

# CHAT-1203-AIC-60

- 着手日時: 2026-12-03
- 対象issue: #654
- ブランチ: work/1203-aic
- 着手時HEAD: 891ded866

## 指示

【Claude作成】Claude Code 向け指示：6a3314656 を土台に、AIC-57 の直しを本番の3問で確かめ、ナビの AI 検索の欄に選手名の候補を出す課題を起こす（CHAT-1203-AIC-59 の続き） Chat-Ref: CHAT-1203-AIC-60 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい。本番の3問で、答えがデータと合わない、または最初の文と同じ中身の言い直しが残るなら、AIC-57 の src のマージ（782b0966c）の revert を cloudflare へ push して止まる（2026-12-02、平野さんが AIC-57 で承認済みの戻し方）。本番の要求は、この指示で3問まで使う 貼る時機: 本番の AI 検索の1日の残りが3問以上あるとき（0章で確かめる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-aic を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-aic origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。識別子 `AIC` はこのチャットの系列（AIC-01〜59 で使用。AIC-17・24・31 は欠番）。`GET /api/ask/status` で本番の1日の残りを確かめ、3問に満たなければ何もせず止まる（残りの数をターミナルに書く）。

目的
CHAT-1203-AIC-59 は、チャット側が Cloudflare の版の ID（a3f6fbdf）をコミットの SHA と取り違えて止まった。AIC-59 のログで確かめた 6a3314656 を土台に、AIC-59 の手順2・3 を行う。
決定（2026-12-03、平野さん）

* 6a3314656 を前提のコミットとして、AIC-59 の手順2（本番の3問）と手順3（起票・ログの直し・持ち越しの一覧の写し・記録）を行う
* AIC-59 の指示文の「決定（2026-12-03、平野さん）」はそのまま有効（ナビの AI 検索の欄で、入力中に選手名の候補を出す。AIC が引き取る。入れるのは pro/ の公開〈#641〉の後。候補の行き先は pro/ の個別ページ。候補の出どころは `pro/search.json`〈Worker のデータは増やさない〉。AI 検索が上限・停止で使えないときに限らず、常に出す。候補を選べばその選手のページへ移り、選ばずに送れば今のとおり AI に聞く。この指示では課題を起こすだけで、作らない）

前提（チャット側。平野さんの決定ではない）

* AIC-59 のログ `## 経過` の表のとおり: 6a3314656 は 782b0966c を含み、`Workers Builds: mj-ask` が success。その後で `workers/ask/` を変えた d3424b3f3 にも、2026-12-03 04:53 UTC に `Workers Builds: mj-ask` の success が付いた（平野さんが Cloudflare の画面でやり直したビルド。版 3314b405）。今の本番の mj-ask は AIC-57 の直しを含む見込み
* a3f6fbdf は Cloudflare の版の ID で、コミットの SHA ではない（Cloudflare の Deployments の画面の左の列は版の ID）。docs/notes/ask-worker.md「運用の学び」に1行書く
* AIC-59 のログの状態の末尾に `/ 続き: CHAT-1203-AIC-60` を足す。CHAT-1202-AIC-57・58 のログは、状態を「完了」に、「判断が必要なこと」を「なし（回答: CHAT-1203-AIC-60 で本番の3問を確かめた）」に直す（#631）。持ち越しの一覧の正は、AIC-57 のログの「未確認の項目」から、このログの「未確認の項目」に全文で写す

手順

1. 本番の3問: pro/ の個別ページと同じ形 `{"question":"これまでの成績は？","contest":"all","context":null,"player":<名前>}` で、白鳥翔・二階堂亜樹・瀬戸熊直樹を聞く（データの最初の文は CHAT-1202-AIC-57 のログの `## 経過`。今の cloudflare のデータで最初の文が変わっていれば、今のデータを正とし、変わった点を表に書く）。問い・データの答え・本番の答えを表にし、最初の文と同じ中身の言い直しが無いこと、事実がデータと一致することを見る。外れたら冒頭の「マージ:」の行のとおり revert して止まる
2. 起票: 同じ論点の open issue を検索し（クローズ済みも含める。#235 は除く）、無ければ「ナビの AI 検索の欄で、入力中に選手名の候補を出す」を起こす（本文に上の決定を全部、#641 を待つこと、`assets/top_ask.js` は PRP の公開のブランチ work/1101-prp-pub でも変えていること〈CHAT-1202-PRP-46〉を書く。ラベルは既存の分け方に合わせる）
3. 記録: 前提のログの直しと、持ち越しの一覧の写しを行う。#654 に結果をコメントする（本文・状態・ラベルは変えない）。docs/notes/ask-worker.md「運用の学び」に、mj-ask は `workers/ask/**` を変えるコミットでビルドすること（ただし 6a3314656 のように変えないコミットにも付くことがある。本番に入ったかは、そのコミットか後のコミットの mj-ask の check-run で見る）と、前提の版の ID の1行を足し、docs/decisions/operations.md に「2026-12-03（CHAT-1203-AIC-60）」として上の決定と結果を書く（追記先の今の内容を読んでから）

止まる条件

* 0章で、本番の1日の残りが3問に満たない
* 手順2で、同じ論点の open issue がある（起こさずに、番号を報告に書く。手順3は行う）
* 追記先が上の決定と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張して報告に書く）
* 取り込みで生成物でない文書が衝突した。ただし、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* 手順1の本番の確かめで外れた（revert して止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。起こした issue の番号を「issue:」の行に書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-AIC-60.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 90b8ac0e）: https://github.com/retroeater/mj-logs/tree/main/guide/90b8ac0e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md

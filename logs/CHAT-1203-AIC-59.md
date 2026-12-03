# CHAT-1203-AIC-59

- 着手日時: 2026-12-03
- 対象issue: #654
- ブランチ: work/1203-aic
- 着手時HEAD: 00c214b7e

## 指示

【Claude作成】Claude Code 向け指示：mj-ask の本番に入った AIC-57 の直しを本番の3問で確かめ、ナビの AI 検索の欄に選手名の候補を出す課題を起こす（CHAT-1202-AIC-58 の続き） Chat-Ref: CHAT-1203-AIC-59 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい。本番の3問で、答えがデータと合わない、または最初の文と同じ中身の言い直しが残るなら、AIC-57 の src のマージ（782b0966c）の revert を cloudflare へ push して止まる（2026-12-02、平野さんが AIC-57 で承認済みの戻し方）。本番の要求は、この指示で3問まで使う 貼る時機: 本番の AI 検索の1日の残りが3問以上あるとき（0章で確かめる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-aic を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-aic origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。識別子 `AIC` はこのチャットの系列（AIC-01〜58 で使用。AIC-17・24・31 は欠番）。`GET /api/ask/status` で本番の1日の残りを確かめ、3問に満たなければ何もせず止まる（残りの数をターミナルに書く）。

目的
CHAT-1202-AIC-57 の直し（782b0966c）は、mj-ask の本番に入った見込みになった（下の前提）。本番の3問で確かめて、AIC-57・58 の判断待ちを閉じる。あわせて、2026-12-03 に決めた課題を起こす。
決定（2026-12-03、平野さん）

* AIC-58 の空のコミットはやめた（Code の規則に当たったため）。本番に入ったかは、平野さんが Cloudflare の画面で見た結果（下の前提）で判断する
* ナビの AI 検索の欄で、入力中に選手名の候補を出す（PRP のチャットからの伝言。#235 は PRP の側で閉じる）。AIC が引き取る。入れるのは pro/ の公開（#641）の後。候補の行き先は pro/ の個別ページ。候補の出どころは `pro/search.json`（Worker のデータは増やさない）。AI 検索が上限・停止で使えないときに限らず、常に出す。利用者が候補を選べばその選手のページへ移り、選ばずに送れば今のとおり AI に聞く。この指示では課題を起こすだけで、作らない

前提（チャット側。平野さんの決定ではない）

* 平野さんが 2026-12-03 13:50 JST に Cloudflare の mj-ask の画面で見たこと:
   * Active deployment は a3f6fbdf（その時点で12時間前）。コミットの件名は「docs: record the 2026-12-03 decision for CHAT-1202-TOP-25 …」（by Claude、ブランチ cloudflare）。このコミットは 782b0966c より後の cloudflare なので、AIC-57 の直しを含む見込み（手順1で git で確かめる）
   * その後の最新のビルド（9時間前、件名「chore: regenerate live/ _redirects data/live_pages.json …」、by github-actions[bot]）は Failed。ログは `npx wrangler deploy` で「Total Upload: 1930.01 KiB / gzip: 303.27 KiB」の後に「Failed: error occurred while running deploy command」で終わり、原因の行は無い（2026-12-02T19:09:31Z）
   * Settings の Builds: Git は retroeater/mj、本番のブランチは cloudflare、Root directory は /workers/ask、Build watch paths の Include は `workers/ask/**`。mj-ask は `workers/ask/` を変えるコミットでだけビルドする。 AIC-58 の指示の前提（docs だけのコミットでもデプロイする）は誤りで、AIC-57 のログの見立てが正しかった
* 失敗したビルドのやり直しは平野さんが Cloudflare の画面で行う（この指示の範囲外。結果はログに書かなくてよい）
* AIC-57・58 のログの状態を「完了」に直し、AIC-58 のログの状態の末尾に `/ 続き: CHAT-1203-AIC-59` を足す。持ち越しの一覧の正は、AIC-57 のログの「未確認の項目」から、このログの「未確認の項目」に全文で写す

手順

1. 確かめる: `git log --oneline origin/cloudflare --grep 'CHAT-1202-TOP-25'` で a3f6fbdf で始まるコミットを探し、`git merge-base --is-ancestor 782b0966c <そのコミット>` が真かを見る。偽、またはコミットが見つからなければ止まる（3問は聞かない）。同じ同期の範囲で、a3f6fbdf の後に `workers/ask/` を変えたコミット（失敗したビルドの分を含む）を全件、件名と SHA の表に書く
2. 本番の3問: pro/ の個別ページと同じ形 `{"question":"これまでの成績は？","contest":"all","context":null,"player":<名前>}` で、白鳥翔・二階堂亜樹・瀬戸熊直樹を聞く（データの最初の文は CHAT-1202-AIC-57 のログの `## 経過`）。問い・データの答え・本番の答えを表にし、最初の文と同じ中身の言い直しが無いこと、事実がデータと一致することを見る。外れたら冒頭の「マージ:」の行のとおり revert して止まる
3. 起票と記録: 同じ論点の open issue を検索し（クローズ済みも含める。#235 は除く）、無ければ「ナビの AI 検索の欄で、入力中に選手名の候補を出す」を起こす（本文に上の決定を全部、#641 を待つこと、`assets/top_ask.js` は PRP の公開のブランチ work/1101-prp-pub でも変えていること〈CHAT-1202-PRP-46〉を書く。ラベルは既存の分け方に合わせる）。前提のログの直しと、持ち越しの一覧の写しを行う。#654 に結果をコメントする（本文・状態・ラベルは変えない）。docs/notes/ask-worker.md「運用の学び」に、mj-ask は `workers/ask/**` を変えるコミットでだけビルドすること（本番に入ったかは、そのコミットの後の mj-ask の check-run で見る）を1行足し、docs/decisions/operations.md に「2026-12-03（CHAT-1203-AIC-59）」として上の決定と結果を書く（追記先の今の内容を読んでから）

止まる条件

* 0章で、本番の1日の残りが3問に満たない
* 手順1で、a3f6fbdf のコミットが見つからない、または 782b0966c を含まない
* 手順3で、同じ論点の open issue がある（起こさずに、番号を報告に書く）
* 追記先が上の決定と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張して報告に書く）
* 取り込みで生成物でない文書が衝突した。ただし、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* 手順2の本番の確かめで外れた（revert して止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。起こした issue の番号を「issue:」の行に書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-AIC-59.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8e17f69e）: https://github.com/retroeater/mj-logs/tree/main/guide/8e17f69e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00c214b7.md

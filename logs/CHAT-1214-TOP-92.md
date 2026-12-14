# CHAT-1214-TOP-92

- 着手日時: 2026-12-14
- 対象issue: #748
- ブランチ: work/1214-top
- 着手時HEAD: a06857d173

## 指示

【Claude作成】Claude Code 向け指示：「R_更新情報」に自動で足す行を表示 N にし、一番上（日時の新しい順）に入れる Chat-Ref: CHAT-1214-TOP-92 マージ: 承認済み（チャットで）。下の「止まる条件」をすべて満たさなければ cloudflare へマージしてよい（平野さんがマージの可否を単独で聞いた問いで認めた。#372 の例外） 貼る時機: いつでも（2026-12-15 04:00 JST の毎朝の運行より前にマージできるとよい。間に合わなくても害は無い〈今の作りのまま表示 Y で一番下に足されるだけ〉） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-top を新しく作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#748 のデータ側（CHAT-1213-TOP-89・CHAT-1214-TOP-91 でマージ）の書き足しを、平野さんの運用に合わせて直す。自動で足す行は表示 N にし（平野さんが Y に替えたものだけをトップに出す）、新しい行はシートの一番上（見出しのすぐ下）に入れて、シート全体を日時の新しい順に保つ。
決定（2026-12-14、平野さん）

* 自動で足す行の「表示」は N にする（平野さんが Y に替えたものだけを出す。CHAT-1213-TOP-89 の「自動の行の表示は Y」を置き換える）
* 「R_更新情報」は日時の新しい順に並べる。新しい行は一番上に入れる
* 出したくない行はシートから消さずに N のまま残す（シートの行を正とする今の作りのまま。消した行は翌朝また足されることを承知のうえ。一度書いた URL を仕組みの側で覚える案は採らない）
* 下の「止まる条件」をすべて満たさなければ cloudflare へマージしてよい（マージの可否を単独で聞いた答え）

前提（チャット側。平野さんの決定ではない）

* 平野さんが 2026-12-14 にシートを手で直した（チャット側が書き出しの .xlsx で確かめた）: 333 行（ID・日時・種類・題・URL・表示・更新者）、表示 Y は7行（記事3・書籍2・番組2）、ほかの 326 行は N、日時の新しい順（先頭 2026-12-13 22:59:56、末尾 1978-12-01）。この指示はシートの既存の行の値・並びを変えない（新しい行を入れるときだけ一番上に足す）
* 対象（cloudflare で見た。要確認）: `scripts/feed_updates.py`・`scripts/lib/updates_book.py`・`.github/workflows/update-sns-book.yml` の job `updates`・docs/notes/updates-feed.md
* `top/updates.json` は表示 Y の行だけを出す作りの見込み（要確認。違えば Y だけにする）。この指示の後は、平野さんが Y にするまで新しい行は JSON に出ない
* 「一度に10件以下は見つけた時刻、11件以上は元の日付」の `簡略化:` はそのまま
* 一番上に入れる書き方の例: Sheets API の insertDimension で2行目に空行を入れてから書く、など。既存の行を読み直して並べ替えて全体を書き直す形は、平野さんの手の直しと競合しうるので避ける（どちらにしたかと理由をログに書く）
* 未マージの work/ との重なり（2026-12-14 10:50、チャット側が未マージの各ブランチの親が1つのコミットの変更ファイルを REST で確かめた）: `scripts/lib/sheets_write.py` を work/1115-rsc-autowrite が変えている。`feed_updates.py`・`updates_book.py`・`update-sns-book.yml` を変えているものは無い。着手時に確かめ直す
* CHAT-1214-TOP-91 のログの「判断が必要なこと」は「なし」で直すものは無い

手順

1. #748 に着手中のコメントを書く。前提の対象を実物で確かめ、食い違えば止まる
2. 自動で足す行の表示を N に、入れる位置を一番上（見出しのすぐ下、複数なら日時の新しい順のまま一番上に）に直す。テストを足す・直す（表示 N・更新者「自動」・一番上・既存の行の値と並びを変えない・`top/updates.json` は表示 Y だけ）。docs/notes/updates-feed.md の運用の説明（自動の行は N で入る・出すときは Y に替える・出したくない行は消さずに N）を直す
3. `.claude/rules/workflows.md` を読み、作業ブランチで job を手動実行して、今のシートが壊れないこと（新しいものが無ければ0行、あればそれが N で一番上に入ること）と、`top/updates.json` が表示 Y の行だけであることを確かめる（書いた行の題・URL はログに写さず件数だけ）。差分のレビュー（docs/notes/self-review.md）の後、止まる条件をすべて満たさなければ cloudflare へマージする。docs/decisions/top.md にこの指示の「決定」節を足す。#748 に結果をコメントする（本文・状態は変えない）

止まる条件

* 前提が食い違う（シートの列・並びが見込みと違う、#748 が Open でない、他セッションの着手中コメントがある 等）
* テストで、新しい行が表示 N・更新者「自動」で一番上に入り、既存の行の値と並びが変わらないことを確かめられない
* 作業ブランチの手動実行が通らない、既存の行の値か並びが変わる、`top/updates.json` に表示 Y 以外の行が出る
* 差分が `scripts/feed_updates.py`・`scripts/lib/updates_book.py`・`.github/workflows/update-sns-book.yml`・`scripts/tests/` の下・docs・docs/logs・docs/decisions の外に及ぶ（共有の `scripts/lib/sheets_write.py` を変える必要が出たら止まる）
* `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-TOP-92.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a06857d1）: https://github.com/retroeater/mj-logs/tree/main/guide/a06857d1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a06857d1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a06857d1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a06857d1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a06857d1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a06857d1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a06857d1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2a7e7ac3.md

# CHAT-1223-PFM-09

- 着手日時: 2026-12-23
- 対象issue: #798
- ブランチ: work/1223-pfm-live
- 着手時HEAD: 368a5537f2

## 指示

【Claude作成】Claude Code 向け指示：/live/ のトップで、検索のときだけ出す行を HTML から外して別ファイルにする（#798 の案14）
Chat-Ref: CHAT-1223-PFM-09
マージ: 条件つき承認
貼る時機: いつでも（CHAT-1223-PFM-08 とは別の作業ブランチを使う。同時に動かすときは別のセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-pfm-live を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm-live の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-pfm-live を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
/live/ のトップの HTML の大半は、検索・絞り込みのときだけ出す隠れた行が占めている。これを別ファイルに分け、開いたときの表示を軽くする。検索・絞り込みの結果と見た目は変えない。
決定（2026-12-23、平野さん）

* #798 の案14 は、最初の60件だけ HTML に置く元の形ではなく、隠れている行を全部 HTML から外し、別ファイルにする。docs/notes/live-page-design.md にある「トップは全件の行を埋め込む」（2026-11-04 の決定）を置き換える
* #798 の案7（最初に見える写真の遅延読み込みを外す）の実装は、SRV の系列（#734）に頼む。PFM では作らない
* #798 の案12 のうち、CHAT-1223-PFM-07 が仮置きで先読みを付けなかった長い一覧（/pro/・/live/・/mtsuku/・/wayhome/・/study/）には、先読みを入れない（今のまま）

前提（チャット側。平野さんの決定ではない）

* 2026-12-23 の cloudflare で数えた値: `live/index.html` は 983,746 バイト（gzip -6 で 77,336）。`hidden` の付いた行が 975 あり、除くと 36,142 バイト（gzip 6,177）
* 975 行のリンク先は、どれも `live/index.html` のほかの公開ページ（noindex を除く）からリンクされている。行を外しても、検索エンジンがたどるリンクは残る
* チャット側の判断: 読む時機は、開いた後の手の空いた時間。検索欄に触れたとき、絞り込みを開いたとき、URL に検索・絞り込みの条件が付いているときは、待たずに読む。読み終わるまでと、読めなかったときの文は、今の `live/search.json` の文と同じにする。`live/search.json` と1つにまとめるか分けたままにするかは、Code が測って決める
* 似た形の前例: CHAT-1223-PFM-05（/log/ の2つ目のデータ、/saikyo/players/ の別ファイル化）
* 長い一覧に先読みを入れない理由としてチャット側が平野さんに示したもの: 効き目が /pro/ で約0.14秒と小さい。Cloudflare の公式の表では、Rate limiting rules の条件に要求ヘッダを使えるのは Enterprise だけで、docs/notes/cloudflare.md の「先に回数制限の条件式から先読みの要求を外す」は今の Pro では選べない見込み。ほかの設定で外しても、先読みを装った要求が回数制限を通り抜ける
* 公開済みのページの見た目は変えない見込みなので、「止めるもの」には当たらない見立て

手順

1. 直す前を測る（回線・CPU・幅は CHAT-1223-PFM-07 の「測り方」と同じ、各5回以上の中央値。各回の値も表でログに書く）: 最初の表示（FCP・LCP）、最初の写真が出るまで、開いてすぐ1字打ってから行が出るまで、開いて数秒たってから1字打って行が出るまで、`?player=` 付きと絞り込みの条件付きで開いて行が出るまで
2. 作る:
   * 隠れた行を HTML から外して別ファイルにする。JS が動かないときに、今と比べて失われるものが無いかを確かめ、あればログに書く
   * 開いたままの古い画面や、前の版の JS がブラウザに残っているときに、新しい形の HTML・データを読んで例外が出ないようにする（データが先に届かない場合も含む）
   * 公開するファイルが増える・変わるので、`.assetsignore`・`_headers`・`scripts/check_asset_limits.py` の目安・`scripts/regenerate.py` の対象と、`live/index.html` の行を読んでいるほかのスクリプト・テストを確かめて直す
   * docs/notes の該当の節（live-page-design.md の全件を埋め込む記述、cloudflare.md の先読みを付けない一覧の「付けるなら」の記述を上の決定と理由に合わせる）と #798 の表（案7・12・14）を直す。ガイド文の規則は変えない
3. 確かめる・入れる:
   * 語・人・大会・年・公開・配信・ステージ・お気に入りを合わせて 30通り以上で、出る行の並び・文字・リンク・写真の URL が、直す前と全件一致すること。0件のときの文と候補も同じこと
   * 行を押して「戻る」で、欄の語・絞り込み・行・位置が残ること（Chromium と WebKit）。iPhone の実機は「未確認の項目」に書く
   * 直した後を手順1と同じ条件で測り、並べてログに書く
   * テストを足し（データの形・読み込みの失敗・読み終わる前の検索）、全件を流す。自己レビューを受ける
   * 条件を満たせばマージし、本番で表示・検索・転送量を確かめる。15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする（チャット側が後で確かめる）。#798 に結果をコメントする（閉じない）

止まる条件

* 直した後のどれかの値（手順1の項目）が、直す前より中央値で 100ms を超えて遅い。例外は「開いてすぐ1字打ってから行が出るまで」で、300ms まで許す
* 最初の表示（FCP・LCP）と最初の写真のどれも速くならない
* 検索・絞り込みの結果に、元のシートの更新では説明できない差がある
* 画面の見た目が変わる（読み込み中の一時的な文を除く）: マージせずに判断待ちで止まる
* 未マージの work/ ブランチが `scripts/generate_live_pages.py`・`assets/live.js` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* マージの後の自動再生成は、生成スクリプトを変えるので動く。その時点までのシートの更新がほかのページに一緒に出るのは見込みどおり。生成が失敗したら、直しを足さずに状況をログに書いて止まる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md

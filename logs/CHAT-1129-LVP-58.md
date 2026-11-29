# CHAT-1129-LVP-58

- 着手日時: 2026-11-29
- 対象issue: #362
- ブランチ: work/1129-lvp
- 着手時HEAD: 4148a56db

## 指示

【Claude作成】Claude Code 向け指示：A・B 卓を続けて配信した動画で、卓ごとのページ・行・カードにその卓の対局者だけを出す方法を調べて案を出す（調査と決定の記録だけ）
Chat-Ref: CHAT-1129-LVP-58
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい〈調査だけの指示〉
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1129-lvp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1129-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1129-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1129-LVP-57 の「判断が必要なこと」への平野さんの答えを記録し、そのうち「A 卓と B 卓のページが同じ8人の動画だけを持つとき、B 卓の行・カードにも A 卓の4人が出る」件の直し方を調べて案を出す。**この指示ではコード・生成物・シートを変えない**（docs/decisions/live.md への決定の追記とログだけ。読むためのシートの読み取りはよい）。

### 決定（2026-11-29、平野さん）
- 6人以上の行の「先頭の4人」は、シートの「対局者」の並び（概要欄の順）のままでよい。基本的に A 卓から先の認識で合っているが、必須ではなく、違う4人が出ても問題ない
- A・B 卓などを続けて配信した動画では、**概要欄に基づいて、各卓のページ・行・カードにその卓だけの情報（対局者など）が出るようにしたい**。手段は【3】での上書きなど（方法は案を見て決める）
- 番組の入口で、375px の端末を 200% にズームしたときに動画のカードが横にはみ出す件は、直さない（200% にするのは稀）

### 前提（チャット側。平野さんの決定ではない）
- LVP-57 の経過では、6人以上の行は約160件あり、ほとんどが A・B 卓を続けて配信した8人（若獅子戦・WRC・WRC-R・RANWA のベスト16/8、日本シリーズの節など）。日本シリーズの節のように卓に分かれない6人以上もある（要確認）
- 1本の動画が A 卓と B 卓の両方のページに載る仕組み（【3】のまとめ単位・並び、`live_layer3.py`・`live_candidate.py`・`generate_live_pages.py` のどこで2ページに分かれるか）は、チャット側は確かめていない（要確認）
- 卓ごとの対局者を得る元の候補（チャット側の案。実物に合わせて足し引きしてよい）: (a) 概要欄（【1】の説明文）に卓ごとの名前が書かれていれば、取り込みで自動に分ける (b) 【3】に卓ごとの対局者を平野さんが入れる（「入力用」シート〈A列は書式なしテキスト・VLOOKUP・値のみ貼り付け、【3】の末尾に行を足さない〉の形に乗るか）(c) 対局者の並びを4人ずつに割り、卓の記号の順（A＝1〜4人目、B＝5〜8人目）で選ぶ（概要欄の順が卓の順という前提に依る。決定の1つめのとおり必須ではない）
- 卓ごとに分けたとき、H の「〇〇の他の対局（N件）」の件数・`data-players`・検索での当たり方（`?q=`・`?player=`）がどう変わるかも、案ごとに書く
- 本番の読み取りは数ページまで、UA に `mj-internal`。シートを読む実行は、ほかの読み書きの実行が無いことを見てから

## 手順
1. 上の決定を docs/decisions/live.md に足す（LVP-57 の節の後。200% のはみ出しを直さないことも書く）
2. 1本の動画が複数の卓のページに載る仕組みを、コードと生成物で確かめる。該当する動画・ページの一覧（タイトル戦・期・段階・卓・対局者の人数・概要欄に卓ごとの名前があるか）を表にし、件数をまとめる。概要欄は【1】（または取り込みの生データ）で、卓ごとの名前の書き方の型（「A卓:…」など）がいくつあるかを数える
3. 卓ごとの対局者を出す案（前提の (a)〜(c) と、ほかにあれば）を、手間（小・中・大）・平野さんの入力の手間（行数）・自動で保てるか（新しい動画への効き方）・H と検索への影響・既存の規則（【3】の扱い、決定 LVP-47・48 など）との食い違い で比べ、チャット側の案としておすすめを1つ挙げる（平野さんの決定ではないことを明記する）。平野さんに決めてもらうことを「判断が必要なこと」に挙げる

## 止まる条件
- 他セッションの着手中コメントが #362 にあり、まだ終わっていない
- docs/decisions/live.md の追記先が上の決定と矛盾していて、どちらが正か判断が要る
- 手順2の該当の動画が300本を超える（表を書く前に、件数とタイトル戦ごとの内訳だけ書いて止まる）
- 読むだけで確かめられず、変える操作（コミット・シートの書き込み・ワークフローの apply）が要る（その項目は「未確認の項目」に回して進め、全部がそうなら止まる）
- 未マージの work/ ブランチが docs/decisions/live.md の同じ節を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（docs/decisions/live.md とログだけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1129-LVP-58.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4a7da177）: https://github.com/retroeater/mj-logs/tree/main/guide/4a7da177

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4a7da177/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4a7da177/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4a7da177/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4a7da177/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4a7da177/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4a7da177/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6591c16c.md

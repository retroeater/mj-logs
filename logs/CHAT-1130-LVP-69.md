# CHAT-1130-LVP-69

- 着手日時: 2026-12-01
- 対象issue: #400
- ブランチ: work/1130-lvp-27
- 着手時HEAD: 402b42531

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1116-LVP-27 の残り2項目を片付ける（紅龍戦の「自動掲載」の値を読む、第3回世界リーチ麻雀選手権の行3103 を載せる） Chat-Ref: CHAT-1130-LVP-69 マージ: ドキュメントのみ（docs とログ）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: 平野さんが【3】の行3103 の「掲載」を Y にしてから 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-lvp-27 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1130-lvp-27 を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-lvp-27 origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1130-LVP-67 の「判断が必要なこと」に残った CHAT-1116-LVP-27 の2項目を片付け、LVP-27 の作業ログを完了にする。
決定（2026-11-30、平野さん）

* 第3回世界リーチ麻雀選手権の【3】行3103（`F4P_rk_yy2I`、題「【麻雀】第３回世界リーチ麻雀選手権初日Hanchan1」、概要欄に対局者が無い）は Y にして載せる。「掲載」を Y にするのは平野さんがシートで行う（この指示の貼る時機の前に済ませる）
* 「タイトル戦」シートの紅龍戦の「自動掲載」が Y かは、平野さんは覚えていない。Code がシートを読んで確かめる

前提（チャット側。平野さんの決定ではない）

* 行3103 の対局者は概要欄から取れない。対局者の無い行・ページの扱い（対局者の節を出さない、など）は今の生成の決まりに従う。対局者を【3】に入れるかは、載る先のページを見てから平野さんが決める（この指示では入れない）
* 載る先（まとめ単位・ページ）は今の決まりで決まる。dry run で、載る先のページと、ほかに変わるページを確かめる
* 紅龍戦の「自動掲載」が N なら、Y にする時機（LVP-27 の項目3）は平野さんの判断なので、値を書いて「判断が必要なこと」に挙げる（シートには書かない）
* シートを読む実行は、ほかの読み書きの実行が無いことを見てから。取り込み（update-live-channel、apply=true）を起動するのは、平野さんが頼んだ時（この指示で頼んでいる）に限り、ほかの実行と重ならないようにする
* CHAT-1130-LVP-68（work/1130-lvp-354）が並行で動いているかもしれない。docs/decisions/live.md を触るなら取り込みの衝突に注意する

手順

1. シートを読み、【3】行3103 の「掲載」が Y になっていること、「タイトル戦」シートの紅龍戦の「自動掲載」の値を確かめてログに書く。行3103 が Y でなければ止まる
2. 全ページの dry run で、行3103 の載る先と、ほかに変わるページを確かめる（変わるのが載る先のページとそのトップ・期のページ・検索の行・sitemap だけであること）。説明できれば、取り込み（update-live-channel、apply=true）を起動して本番に載せ、載る先のページを本番で確かめる（数ページまで、UA に `mj-internal`）
3. CHAT-1116-LVP-27 の作業ログの状態を、作業ログの規則に沿って直す（紅龍戦が Y なら完了。N なら、項目3 の判断が残ることを書いて判断待ちのまま）。cloudflare へマージする

止まる条件

* 【3】行3103 の「掲載」が Y でない（平野さんの作業がまだ）
* dry run で、行3103 の載る先のほかに変わるページがあり、理由が説明できない（取り込みの前に止まる）
* 行3103 が載る先が、第3回世界リーチ麻雀選手権のどのページにも決まらない（まとめ単位が空・重なるなど。案を書いて止まる）
* ほかのシートの読み書き・取り込み・再生成の実行が動いていて、終わるのを待っても重なる
* 未マージの work/ ブランチが LVP-27 の作業ログ・docs/decisions/live.md の同じ節を変えていて、取り込みで衝突し、解き方に判断が要る
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-LVP-69.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj efb6e9d9）: https://github.com/retroeater/mj-logs/tree/main/guide/efb6e9d9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/efb6e9d9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/efb6e9d9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/efb6e9d9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/efb6e9d9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/efb6e9d9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/efb6e9d9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c9a0b786.md

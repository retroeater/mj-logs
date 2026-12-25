# CHAT-1225-JWI-09

- 着手日時: 2026-12-25
- 対象issue: なし（関連 #788）
- ブランチ: work/1225-jwi-seasons
- 着手時HEAD: 929170eb8a

## 指示

【Claude作成】Claude Code 向け指示：WRC・WRC-R・JPMLリーグのランキングで、「期平均」を「出場期数」に入れ替える
Chat-Ref: CHAT-1225-JWI-09
マージ: 判断待ちで止まる
貼る時機: CHAT-1225-JWI-06 のマージの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-jwi-seasons を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-jwi-seasons の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-jwi-seasons を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
長く出続けている選手がランキングで分かるようにする。部門の数は9のまま（3列×3段）にする。CHAT-1225-JWI-08 は貼る前に差し替えたため欠番。
決定（2026-12-25、平野さん）

* ランキングに「出場期数」の部門を足し、代わりに「期平均」を外す。docs/decisions/houou.md「2026-10-18（CHAT-1018-WRC-07）」の「ランキングは9部門: 通算・期平均・…」を置き換える

前提（チャット側。平野さんの決定ではない）

* 対象は WRC・WRC-R・JPMLリーグ。鳳凰戦・女流桜花の「期平均」は変えない
* 出場期数の数え方は、個人成績の名前の面の「出場 15期」と同じにする
* チャット側の判断: 並びは「期平均」のあった2番目。値は「20期」の形。1期だけの人は載せない（連続の部門で1回以下を外すのと同じ考え）。上限は今のまま（50位まで、50位の同点は55人まで）
* チャット側が 2026-12-24 の生成物（在籍者）で数えた値: WRC は20期が3名（第1〜20期の全期）、10期以上が52名。WRC-R は8期（全期）が13名、5期以上が52名。どちらも55人に収まる。第1期の JPMLリーグは全員が1期なので、該当者なしになる
* 期平均を使っている所: ランキングのページ（`total-per-term/`）、個人成績の「部門別」、質問欄・AI 検索のランキングの部門、`llms.txt` の説明、サイトマップ、`_redirects`。漏れは実物で洗い出す
* チャット側の判断: `jwrc/`・`wrcr/` の `ranking/total-per-term/` は公開中でサイトマップにもあるので、通算（`ranking/total/`）への 301 にし、docs/notes/redirects.md の一覧に足す。`jpml/` は未公開なので転送は足さない
* AI 検索で WRC・WRC-R の期平均を聞かれたときは、部門が無いことを答えて、今ある部門を案内する形（今ある仕組みのとおり）でよい
* レーダーチャート（#702。女流桜花のチャット〈OKK〉が作る）の軸に、期平均は入っていない（docs/decisions/houou.md「2026-12-25（CHAT-1225-OKK-02…）」の節の19）。WRC・WRC-R で期平均の計算を使う所が残らなければ消してよい
* ランキングには前の期からの順位の動き（「↑1」「新」など、CHAT-1225-OKK-02・03）が付いている。出場期数にも、ほかの部門と同じ決まりで付ける
* docs/decisions/houou.md に「ランキングは成績の優れた人を表彰するメニュー」という考え（「2026-10-19（CHAT-1019-WRR-03）」の節）がある。出場期数はそれと違う種類の部門だが、今回の決定が新しい

手順

1. 部門を入れ替え、上の「使っている所」と文書（大会ごとの notes・docs/notes/league-pages-compare.md・jpml/ の公開の issue #788）を合わせる。計算と、1期の人を外す所の検査を残す。
2. 見込みの人数と、ほかの8部門の順位・値が変わらないことを確かめる。AI 検索で「出場期数の1位は？」と、期平均の問いの答えをテストで確かめる。
3. ランキングの「出場期数」と、個人成績の「部門別」の画像（WRC・WRC-R、360px・390px・1280px、明・暗）を作業ブランチの `docs/logs/CHAT-1225-JWI-09/` に置き、決定を docs/decisions に記録して止まる。

止まる条件

* 鳳凰戦・女流桜花の生成物に差分が出る
* ほかの8部門の順位か値に、シートの更新で説明できない差分が出る
* 同点が多く、WRC か WRC-R で載る人数が55人を超える
* 未マージの work/ ブランチが、この指示で変える関数・節の同じ行を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後。重なる対象だけ外して進められるなら外し、外したものと理由を報告に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-JWI-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 03d8ec13）: https://github.com/retroeater/mj-logs/tree/main/guide/03d8ec13

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9cd44950.md

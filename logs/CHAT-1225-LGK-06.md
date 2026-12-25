# CHAT-1225-LGK-06

- 着手日時: 2026-12-25
- 対象issue: #826
- ブランチ: work/1225-lgk
- 着手時HEAD: 1ac74552bc

## 指示

【Claude作成】Claude Code 向け指示：谷岡育夫・平野良栄の個別ページの「ログ」の行に、直近の投稿の写真を1枚入れる
Chat-Ref: CHAT-1225-LGK-06
マージ: 条件つき承認（見た目の変化は pro/ の中だけで、docs/notes/pro-pages.md「マージの可否」の例外に当たる）
貼る時機: CHAT-1225-LGK-05 のマージの後（同じ作業ブランチを使うため）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-lgk の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-lgk を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて CHAT-1225-LGK-05 が cloudflare にマージ済みかを確かめ、まだなら何もせず止まる。

目的
CHAT-1225-LGK-04 で足した個別ページの「ログ」の面が文字だけでさみしいので、写真を足す（#826 の案6 の続き）。
決定（2026-12-25、平野さん）

* 「ログ」の行に、直近の投稿の写真を1枚入れる（見本の A。写真を4枚並べる B、直近の3件を行で並べる C は採らない）

前提（チャット側。平野さんの決定ではない）

* 平野さんが見た見本の A: 行の左に写真の枠、右に題「谷ろぐ」と、下に小さい字の「1,305店・1,682件」、右端に ›。写真の枠の大きさ・角丸・切り抜きは、すぐ上の「記事」の行の左の画像と同じ。行は1つのままで、押した先（その人で絞った log/）も今のまま
* 写真は、その投稿者の投稿のうち、写真のあるいちばん新しいもの。同じ日の中の新旧は log/ の並びと同じ決め方。新しい投稿が入れば、次に pro/ を作り直したときに入れ替わる
* 写真が無い・読めないときは、「記事」の行と同じ灰色の枠を見せる
* 写真は飾りとして扱う（題が隣にあるので alt は空）。店名・日付は出さない

手順

1. 写真を足し、2人のページだけが変わることと、選ばれる投稿が log/ をその人で絞ったときの最も新しい投稿と同じことを検査で確かめる。読む画像は、表示の大きさに対して大きすぎないものを選ぶ
2. 390px（Chromium と WebKitGTK）と 360px で、明るい・暗い配色の両方を撮り、枠が「記事」の行とそろうこと、写真が読めないときの枠、画面のずれ（CLS）が前と変わらないことを確かめる。撮った画像はログのフォルダ（docs/logs/CHAT-1225-LGK-06/）に置き、マージの前にフォルダを消してログに SHA 付きのリンクを残す
3. 条件を満たせばマージし、本番の2人のページで写真が出ること（画像の URL が HTTP 200）を確かめる（15分で本番が古いままなら「未確認の項目」に回して完了にする）。選んだ投稿の日付と店名を報告に書き、#826 にコメントする

止まる条件

* 決定に無い形を選ぶ必要が出た（マージせずに止まる）
* 再生成の差分に、2人の個別ページ・この変更で説明できる生成物・シートやデータの更新の反映のほかの変化がある
* 外部ドメインの許可（CSP）を足さないと写真が出ない
* 未マージの work/ ブランチが個別ページの「ログ」の面の同じ行・関数を変えていて、実装の直後に試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* テスト・check-assets が、この変更が原因で落ちて直せない（無関係な失敗は原因を報告に書いて進める）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-LGK-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed118d6a）: https://github.com/retroeater/mj-logs/tree/main/guide/ed118d6a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/1ac74552.md

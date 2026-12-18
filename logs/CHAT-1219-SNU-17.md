# CHAT-1219-SNU-17

- 着手日時: 2026-12-19
- 対象issue: #754
- ブランチ: work/1219-snu
- 着手時HEAD: 0b2fe63893

## 指示

【Claude作成】Claude Code 向け指示：最強戦の卓の選手の写真が粗い件（#754）で、大きい写真に差し替えられるかを調べる（調査だけ。何も直さない）
Chat-Ref: CHAT-1219-SNU-17
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
最強戦の卓のページの選手の写真が粗い（#754）。大きい写真に差し替えられるか、手作業が要るかを調べて、全体の直しの系列（SRV）が続きを決められる材料を出す。この指示では何も直さない（コード・生成物・シート・文書を変えない。ワークフローは動かさない。変わるのはログと #754 のコメントだけ）。
決定（2026-12-19、平野さん）

* #754 は案A: 最強戦の卓の選手の写真だけ、大きい写真に差し替えられるかを、最強戦の系列で調べる
* title/ の入口の写真（元が 298px）と動画のヒーローは、このままにする
* 採らなかった案: 3つともこのままにして #754 を閉じる案B、保留のまま残す案C

前提（チャット側。平野さんの決定ではない）

* 上の決定は、SRV のチャットからの伝言（2026-12-19、平野さん経由）に書かれていたもの。docs/decisions への記録の有無はチャット側は確かめていない（docs/decisions/site-review.md の 670行目あたりには、2026-12-11 の「このままにして記録を残す。代替は後で平野さんが検討する（#754）」がある）
* #754 の state は、チャット側からは REST で読めなかった（このセッションに GitHub の権限が無い。要確認）
* 分かっていること（CHAT-1211-SRV-31 のログの表）: 例は `/saikyo/2019/20190223-s1-a.html` の選手の写真（9件）。URL は X の `_400x400` だが、元の写真が 110×110 しかなく、表示に必要な大きさの 0.22〜0.41。URL を変えても直らない。`/saikyo/2019/`・`/saikyo/ranking/games/` は 0件
* 写真の値の出どころの見込み: ページの生成は SNS の値を `lib/sns.py` から読み、X の画像の URL は SNS ブックの【3】に【4】を重ねたもの。大きさは生成スクリプトの定数と `lib/x_images.with_size()` で決まる（docs/notes/sns-book.md）。卓のページの写真がどの関数・どの大きさで出ているかは読んでいない（要確認）
* クラウドセッションはシートを読めない見込み（CHAT-1213-SNU-07 のログ）。写真の URL は生成物（saikyo/ の HTML）に出ているので、まず生成物から洗う。シートを読まないと分からないこと（【3】の取得日・状態、【4】の入力の有無、note・YouTube の画像の有無）は、読めた範囲と読めなかった所を分けて書く
* 画像の実寸を測るには、X の画像の配信元（pbs.twimg.com）から画像を取る必要がある。毎日の更新（update_sns_book）も同じ配信元を HEAD で確かめている。ページではなく画像のファイルだけを、ゆっくり（1秒に2件まで）取る。測る対象が 500件を超えるときは、測る前に件数を報告に書いて止まる
* 12月の Actions の使用量は含まれる分を超えている。ワークフローは手動実行しない

手順

1. #754 の本文・コメント・state を読む（closed なら、調べずに止まって報告する）。卓のページの選手の写真の出し方をコードで読む: 写真の出どころ（SNS ブックの X の画像の URL か、別の取得元か）、ページに出す大きさ（CSS の表示の px と、URL に付ける大きさ、`srcset` の有無）、「表示に必要な大きさ」の出し方（SRV-31 の 0.22〜0.41 が何を何で割った値か）。docs/notes の該当の節も読む
2. 生成物（cloudflare の saikyo/ の卓のページ）から、選手の写真の URL を重複なく洗い、件数を書く。例のページの9件から先に、`_400x400` と原寸（末尾の大きさなし）の実寸（幅×高さ）を測り、元が小さい理由を確かめる（X のアカウントの今のアイコンそのものが小さい・古い URL のまま・既定のアイコン・X でない画像、など。X API でそのアカウントの今の `profile_image_url` を引けるなら引いて、シートの値と同じかを見る。引けなければ、その旨を書く）。続けて全件の実寸を測り、表示に必要な大きさに足りない選手の数と一覧（名前・ページの数・今の実寸・原寸の実寸）を書く
3. 大きい写真を自動で取り直せるかを書く: 原寸の URL に替えれば足りる選手の数／毎日の更新で X から取り直せば直る選手の数／X の元が小さく、SNS ブック【4】手動補正への入力（平野さんの手作業）か別の写真が要る選手の数。別の取得元の候補（同じ選手の note・YouTube の画像が SNS ブックにあるか、ABEMA の回の出演者の画像など）があれば、使える・使えない理由を添える。直すとしたらどこを変えるか（シートだけ・コードも）と、手間の見積もりを書く
4. 結果を #754 にコメントで残す（調べた日・結論〈差し替えられる・られない〉・足りない選手の数・自動で直る数と手作業が要る数・ログの名前。選手の一覧は長ければ件数と上位だけにして、全件はログに置く）。issue は閉じない・ラベルは変えない

止まる条件

* #754 が closed になっている、他セッションの着手中コメントがある
* 測る対象の写真が 500件を超える（件数を書いて止まる）
* 画像の配信元から続けて拒まれた（403・429 が3回続いた。測れた所までを書いて止まる）
* 調べるためにシート・コード・生成物・ワークフローを変える・動かす必要が出た（変えずに、分かった所までを書いて止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（伝言の4つの問い〈写真の出どころ・元が小さい理由・自動で取り直せるか手作業が要るか・当たる選手の数〉への答えを、報告の先頭に並べる）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SNU-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0b2fe638）: https://github.com/retroeater/mj-logs/tree/main/guide/0b2fe638

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b2fe638/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b2fe638/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b2fe638/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b2fe638/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b2fe638/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b2fe638/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0b2fe638.md

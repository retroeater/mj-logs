# CHAT-1219-SNU-18

- 着手日時: 2026-12-19
- 対象issue: #754
- ブランチ: work/1219-snu
- 着手時HEAD: 1adc08ee8d

## 指示

【Claude作成】Claude Code 向け指示：最強戦の卓の写真（#754）で、平野さんが SNS ブック【4】に入れる 26 件の手順書の材料を作る（調査だけ。何も直さない）
Chat-Ref: CHAT-1219-SNU-18
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1219-SNU-17 で、最強戦の卓の選手の写真はパソコン（幅 1280・倍率2）で 26 件が足りないと分かった。平野さんが X の今のアイコンを確かめて SNS ブックの【4】手動補正に入れるための、1件ずつの一覧と手順をログに出す。チャット側がそれを手順書（.md）にして平野さんへ渡す。この指示では何も直さない（コード・生成物・シート・文書を変えない。ワークフローは動かさない。変わるのはログだけ）。
決定（2026-12-19、平野さん。SRV のチャットからの伝言による）

* #754 は D: SNU-17 の続きの案の、案1（コードで srcset に原寸の URL を 3x で足す）と案2（26 件を【4】に入れる）の両方を行う（記録だけ直して閉じる案A、案1だけの案B、案2だけの案C は採らない）
* 案2: パソコンで足りない 26 件について、平野さんが X の今のアイコンを確かめて、SNS ブックの【4】に入れる。手順書は、1件ずつ X のプロフィールへの直接のリンクと【4】に入れる値の形を書き、ページの多い順（小山剛志 591・馬場裕一 87・白鳥翔 46 …）に並べる。入れた後に、生成と同じ経路で読んで反映を確かめる手順も入れる
* #754 の本文と docs/decisions の記録の直しは、SRV の指示（CHAT-1219-SRV-69）で行う（この指示では触らない）

前提（チャット側。平野さんの決定ではない）

* この指示は案2 の手順書の材料だけ。案1（コードの直し）は、マージの可否を平野さんに伺ってから別の指示で出す
* 26 件の名前・ページの数・今の実寸・原寸の実寸・写真の登録の時期は、CHAT-1219-SNU-17 のログの表にある（測り直さなくてよい。表から写す）
* クラウドセッションはシートを読めない見込み。X の ID は、生成物（pro/ の個別ページ・saikyo/ のページなどの X へのリンク）から拾う。生成物から拾えない選手は、名前だけ書いて「SNS ブックの【2】で ID を見る」と書く（ID を推測で書かない）
* 「小山剛志」は SNU-17 で2つの名前（司会・実況のカードの alt）で数えている。【4】は名前で引くので、入れる行の名前がどれになるかを書く（要確認）
* 【4】の列の並び・入れる値の形（X画像URL は `_400x400`、名前で引く、空のセルは上書きしない）は docs/notes/sns-book.md にある見込み。列の名前は文書とコード（見出しの定義）から取り、推測で書かない
* 平野さんが X の画面から今のアイコンの画像の URL を得る操作（Windows のブラウザ）は、チャット側は確かめていない。Code も X を開けない見込みなので、分かる範囲（画像の URL の形〈pbs.twimg.com/profile_images/<番号>/<名前>_400x400.<拡張子>〉、今の【3】の URL の番号と違えば写真が替わっていると分かること）を書き、確かめていない操作は「未確認」と書く
* 【4】を直しただけの日は再生成されない（docs/notes/sns-book.md）。最強戦のページへの反映は「最強戦の再生成」が要る。12月の Actions の使用量は含まれる分を超えているので、この指示ではワークフローを動かさない（案1 の指示の再生成とまとめる見込み）

手順

1. docs/notes/sns-book.md と、【4】を読むコード（`lib/sns.py` ほか）を読み、次を書く: 【4】に入れる行の形（どの列に何を入れるか、名前の書き方、備考）、入れた値がページに出るまでの経路、【4】に入れずに【3】を取り直させる方法があるか（あれば、平野さんの操作と、どちらが手間が少ないか。決定は【4】への入力なので、案として書くだけ）、【4】に X 以外の画像の URL を入れたときの出方（srcset・大きさの書き換え）
2. SNU-17 の 26 件を、ページの多い順に表にする: 名前（【4】に書く名前）・ページの数・今の実寸・写真の登録の時期・X のプロフィールへのリンク（https://x.com/<ID>）・今ページに出ている画像の URL（`_400x400`）。今のアイコンに替えても足りないままになりうる見分け方（新しい画像の実寸が 348px 以上か。平野さんが確かめる方法）も添える
3. 入れた後の確かめの手順を書く: 平野さんが自分で見られる確かめ（どのページのどこを見るか）と、Code が生成と同じ経路で読んで確かめる方法（シートを読めるのはどの実行か。どのワークフロー・どのモードなら反映と確かめを1回で済ませられるか。案1 のマージ後の再生成とまとめられるか）

止まる条件

* SNU-17 の表の 26 件と、生成物から数え直した件数・名前が食い違う（食い違いを書いて止まる）
* 調べるためにシート・コード・生成物・ワークフローを変える・動かす必要が出た（変えずに、分かった所までを書いて止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（26 件の表と、【4】に入れる値の形、入れた後の確かめの手順を、報告の中にそのまま手順書へ写せる形で置く）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SNU-18.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1adc08ee）: https://github.com/retroeater/mj-logs/tree/main/guide/1adc08ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1adc08ee/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eb30465d.md

# CHAT-1130-LVP-70

- 着手日時: 2026-12-01
- 対象issue: #690
- ブランチ: work/1130-lvp-690
- 着手時HEAD: 74107e1a2

## 指示

【Claude作成】Claude Code 向け指示：title/ と live/ の期ページを両方向にリンクする（#690、案③）。プレビューで止まり、反映は 12/1 の URL 検査の後 Chat-Ref: CHAT-1130-LVP-70 マージ: 判断待ちで止まる 貼る時機: いつでも（CHAT-1130-LVP-69 と並行でよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-lvp-690 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1130-lvp-690 を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-lvp-690 origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#690 の案③（title/ の期ページと live/ の期ページを、生成で両方向にリンクする）を作り、プレビューで止まる。やることと経緯は #690 の本文を正とする。
決定（平野さん）

* 2026-11-23: 案③（両方向のリンクを生成で足す。どちらかにしか無い期はリンクを出さない）
* 2026-11-30: #690 に着手する。本番への反映（マージ）は 2026-12-01 の月次の URL 検査の後にする。この指示ではマージしない。マージは、URL 検査の結果を見てから別の指示で出す

前提（チャット側。平野さんの決定ではない）

* 12/1 の URL 検査を待つのは、もともと #690 の着手の時機が「12/1 の月次の URL 検査で、子サイトマップの個別送信の効き目を比べた後」だったため（#690 の経緯、#458）。この指示では、リンクを足すことが 12/1 の検査の比べ方に響くかの見立てを書くだけにする（検査そのものには触らない）
* 期の対応（title/ の期と live/ の期の表記・記号、例 `title/judan/43.html` と `live/judan/43.html`）は生成の中で決める。対応の規則・合わない期（どちらかにしか無い・記号が違う）の数を表にする
* リンクの置き場所と文言は、それぞれのページの今の部品（パンくず・関連のリンク・ボタンなど）と、docs/notes/design.md・ほかのページの同じ役のリンクに合わせて Code が案を選ぶ。選んだ形と理由をログに書く
* 2026-11-04 に live/ の期の「決勝結果（タイトル戦）」のリンクを外した経緯（#362 の公開の作業）があるので、そのときの決定（docs/decisions/live.md）と食い違わない形にする
* SEO 系列の案B（title/ の期ページから同じ期の live/ の対局へのリンク）は同じ主題（#690 の経緯）。今の SEO の決定（docs/decisions/seo-bing.md・aio.md、内部リンク）と食い違わないかを確かめる
* 未マージの work/1101-prp-pub（pro/ の公開）は `scripts/generate_live_pages.py` の対局ページの選手のカードの行き先を変えている。期ページの生成と重なるかを確かめる

手順

1. title/ と live/ の期ページの対応を、生成物（`data/live_pages.json`・title/ の生成のデータ）で数えて表にする（両方にある期の数、片方にしか無い期の数とタイトル戦ごとの内訳、記号の違い）。リンクの置き場所と文言の案を、両方のページの今の部品から選ぶ
2. 生成（title/ と live/ の両方）にリンクを足し、テスト（両方にある期だけにリンクが出る、片方にしか無い期には出ない、リンク先が実在する）を足してテストを通す。docs/notes/ の両ページの資料と docs/decisions/live.md・title.md（LVP-70 の決定）を直す
3. 全ページの dry run で変わるページの数を数え（期ページだけであること）、作業ブランチで title/ と live/ を生成する。プレビューで、2〜3のタイトル戦の期ページで両方向のリンクが出て、行き来できることを headless Chrome（375px と 1280px）で確かめ、表にする。平野さんに見てもらう URL をログの「確認用URL」に書く。12/1 の URL 検査への響き方の見立てを書く。#690 に進み具合をコメントする

止まる条件

* 他セッションの着手中コメントが #690 にあり、まだ終わっていない
* 期の対応が単純な規則で決まらず、手で対応表を持つ必要がある期が全体の1割を超える（表を書いて止まる）
* 2026-11-04 の live/ の決定、または SEO の決定と食い違い、どちらが正か判断が要る
* 未マージの work/ ブランチが title/・live/ の期ページの生成の同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。work/1101-prp-pub の対局ページの選手のカードの行き先は、期ページの生成と重ならない限り止まる理由にしない）
* dry run で、期ページのほかに変わるページがあり、理由が説明できない
* テスト・check-assets.yml が今回の変更で落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい。自分の変更で落ちると分かっているテストは直してよい）
* 生成物が `git diff --stat` で +10% を超えて大きくなる

完了条件

* プレビューの確かめが済んだら、判断待ちで止まる（マージしない）。マージは 12/1 の URL 検査の結果と、平野さんがプレビューを見た後に、別の指示で出す
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-LVP-70.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 74107e1a）: https://github.com/retroeater/mj-logs/tree/main/guide/74107e1a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3f9ebd3e.md

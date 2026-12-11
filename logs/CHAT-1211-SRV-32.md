# CHAT-1211-SRV-32

- 着手日時: 2026-12-11
- 対象issue: #734
- ブランチ: work/1211-srv
- 着手時HEAD: a9c25bb799

## 指示

【Claude作成】Claude Code 向け指示：放送対局（live/）の検索に不具合が重なった原因を調べ、同じ原因がサイト全体にないかを洗い出す（調査だけ。変わるのはログだけ） Chat-Ref: CHAT-1211-SRV-32 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1211-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

目的
CHAT-1211-SRV-31 で、live/ の検索に不具合がいくつも重なっていることが分かった。それぞれがなぜ入り、なぜ公開まで気づかれなかったのかを調べる。次に、同じ原因がサイトのほかの場所にもないかを洗い出す。直し方と、次から防ぐ案を平野さんに伺う材料にする。ファイル（ログと docs/decisions のほか）は変えない。
決定（2026-12-11、平野さん）

* live/ の検索になぜ複数の不具合が起きたかを調べ、同じ原因がないかをサイト全体で調べる
* 同じ日の決定（CHAT-1211-SRV-31 への答え）: 直す順は「候補の見た目 → live/ の 0件と押せない件 → 動画の一覧の画像 → 選手の小さい写真 → 残り」（案A）。候補の見た目は SRV が `style.css` で直す（案A）。LVP には live/ の4点（0件は読みが無いため・候補の件数が絞り込みを無視する・押せない件は iPhone の実機で切り分ける・再描画が重い）を伝える（案A。チャット側が伝言を渡した）

前提（チャット側。平野さんの決定ではない）

* 調べる不具合（CHAT-1211-SRV-31 の「(b) 検索の表」から）:
   1. 候補が候補に見えない（`.mj-houou-suggest` の影と枠を、新しい見た目の上書きで消した）
   2. ひらがなで打つと 0件になり、0件の文も出ない（全文検索が読みを持たない、#715）
   3. 候補の件数が絞り込みを無視する
   4. 指で押しても選べない（iPhone のみの申告。原因は未確定）
   5. 打つたびの再描画が重い
* 直すのは LVP（2〜5）と SRV（1）。この指示では直さず、原因と広がりだけを調べる
* 原因の分け方の案（実物に合わせて変えてよい）: 仕様に無かった（決定・docs に書かれていない）／作ったときの確かめ方に抜けがあった（実機・指での操作・ひらがな・絞り込みとの組み合わせ・遅い端末を試していない）／別の作業の変更が後から壊した（共通の CSS・部品の上書き）／部品を写して作ったので直しが行き渡らない／テストが無い
* 次から防ぐ案を出すときは、ガイド文書には書かない（この指示は調べるだけ）。案ごとに「知見 → 選んだ層 → 理由」の表の形で書く（CLAUDE.md の規則を足すときの決まり、#492）

手順

1. 原因を調べる。前提の1〜5のそれぞれについて、`git log`・`git blame`・docs/logs の作業ログ・docs/decisions・issue を読み、次を表にする: 入ったコミットと日付・入れた指示の Chat-Ref と系列・その指示の確かめ方（撮ったページ・幅・操作・テスト）・仕様（決定や docs）にその動きが書かれていたか・公開の前のレビューで見たか・原因の分け方のどれに当たるか。4（押せない）は原因が確定していないので、候補の作り（live/・pro/・league.js・top_ask.js）のイベントの扱い（`mousedown`・`click`・`touchstart`・`blur` の順、`compositionend`）を読んで、iPhone の Safari で選べなくなりうる箇所の見立てを書く（確かめられない旨を添える）。
2. 同じ原因がほかにないかを洗い出す。手順1で分かった原因ごとに、サイト全体で同じ形の箇所を探す。例: 新しい見た目の上書きで、ほかの部品の影・枠・色を消している規則（`style.css` の後ろの方の上書きを、上書きされる側の部品ごとに）／写して作った部品（候補・絞り込み・モーダル・タブなど）の一覧と、直しが行き渡っていない差／ひらがな・絞り込みとの組み合わせ・指での操作・遅い端末で試していない入力の部品／索引に読みを持たない検索（SRV-31 の表の saikyo/vs・title/ を含む）。CHAT-1211-SRV-31 の表で済んでいるものは、その表を指して重ねて測らない。
3. まとめる。`## 報告` に、(a) 原因の表（不具合ごと）(b) 同じ原因の箇所の表（場所・原因の分け方・受け持ちの系列・直し方の案・急ぎかどうか）(c) 次から防ぐ案（「知見 → 選んだ層 → 理由」の表の形で。例: 共通の部品の見た目を上書きするときは、その部品を使う全ページを撮る／入力の部品を作る指示の確かめ方に、ひらがな・指・絞り込みとの組み合わせを入れる／候補の部品を1つにまとめる）を書く。「判断が必要なこと」に、どれを直すか・どの系列に伝言するか・防ぐ案のどれを入れるかを1件ずつ、選択肢と推奨を添えて書く。#734 に着手中のコメントを書く（本文・状態・ラベルは変えない）。ログを CLAUDE.md「ブランチ運用」の手順で cloudflare へ入れる。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない
* ログと docs/decisions のほかのファイルを変える必要が出た（変えずに報告する）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（同じ原因の箇所の表は全件で書き、「略」にしない）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-32.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0. 指示欄の末尾が指示文の最後の行と一致することを確かめた
- 着手前の確認: 同じ Chat-Ref のコミット 0件。SRV は既存の系列。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし（貼られた文面では冒頭の行が改行なしで1行につながっていた。そのまま写した）
- 作業ブランチ: origin/work/1211-srv はあり、cloudflare にマージ済み（`git merge-base --is-ancestor` が真）。ローカルに無いので `git checkout -b work/1211-srv origin/cloudflare`
- #734 は open。最後のコメントは CHAT-1211-SRV-31 の判断待ち（他セッションの着手中は残っていない）
- このセッションは直前に CHAT-1211-LVP-108（#751、live/ の検索欄にタイトル戦の候補を足す。未マージで判断待ち、work/1211-lvp）を行った。調べる対象の assets/live.js と重なるので、その差分は「未マージ」と分けて書く
- #734 に着手中のコメント: https://github.com/retroeater/mj/issues/734#issuecomment-7612360801
- CHAT-1211-SRV-31 のログ（「2. 検索・候補・絞り込みの測定」と `## 報告` の (b) の表）を読んだ。測定（候補の見た目・0件・件数・指での選択・遅い端末・Esc・↑↓・かなの読み）はその表を指し、重ねて測らない
- 調べ方: 範囲が広い（コミット履歴・消えた作業ログ・style.css・候補を持つ各ページの JS）ので、互いに重ならない3つの調べを、作業の文脈を持たない新しいサブエージェントに並行で頼んだ（どれも読むだけ。ファイルと git の状態は変えない）。① 不具合1の CSS の上書きの出どころと、同じ形の上書きの洗い出し ② 不具合2・3・5 の出どころと、読みを持たない検索・絞り込みを無視する件数・重い再描画の洗い出し ③ 不具合4 のイベントの読み比べと見立て、写して作った部品と直しが行き渡っていない差。返ってきた結果は、要の箇所を私が実物（コミット・行）で確かめてから表に入れる

## 報告

- 状態: 対応中
- ブランチ: work/1211-srv
- ログ: https://github.com/retroeater/mj/blob/work/1211-srv/docs/logs/CHAT-1211-SRV-32.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-srv
- 確認用URL: なし
- マージ: 未
- issue: #734
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a9c25bb7）: https://github.com/retroeater/mj-logs/tree/main/guide/a9c25bb7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

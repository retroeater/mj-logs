# CHAT-1211-SRV-31

- 着手日時: 2026-12-11
- 対象issue: #734
- ブランチ: work/1211-srv
- 着手時HEAD: 4c5b8a0763（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：サイト全体で「画像が粗い」「検索の候補が押せない・分かりにくい」と同じ問題を洗い出す（調査だけ。変わるのはログだけ） Chat-Ref: CHAT-1211-SRV-31 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1211-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1211-SRV-30 のマージの後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。CHAT-1211-SRV-30 のマージが origin/cloudflare に入っていなければ、何もせず止まる。

目的
平野さんが iPhone で見て気づいた2つの問題（帰り道の一覧のサムネイルが粗い、放送対局の検索欄の候補が押せず・出ていることも分かりにくい）と同じ問題が、サイトのほかの場所にもないかを洗い出す。直し方の案と受け持ちの系列を表にして、平野さんに伺う材料にする。ファイル（ログと docs/decisions のほか）は変えない。
決定（2026-12-11、平野さん）

* 画像の粗さと検索の作りの問題について、同じ問題がないかをサイト全体で確かめる
* 既に決めた扱い（CHAT-1211-SRV-30 の「決定」と「前提」）: 帰り道のサムネイルは段4の画像の測定で扱う。放送対局（live/）の検索欄は LVP に伝言済み（LVP が直す）

前提（チャット側。平野さんの決定ではない）

* 帰り道のサムネイルの粗さは、YouTube の小さいサムネイル（`hqdefault` 480×360 など）を、表示の幅×画面の倍率（iPhone は 3倍）より小さいまま引き伸ばしているためとみている（要確認）
* 放送対局の検索欄は、タイトル戦の絞り込みと打った文字が両方かかって 0件になる・候補を指で押しても選べない、の2つが重なっているように見える（要確認）。live/ は LVP が直すので、この指示では表に載せるだけにする
* この調べは、段4の最初の測定（JS の minify・YouTube のサムネイルを WebP にしたときの減り）の材料にもなる。画像の表に、ファイルの大きさも書いておく

手順

1. 画像を洗い出す。代表のページ（系統ごとに一覧と個別を少なくとも1つずつ。帰り道・プロテスト・Mつく・女流勉強会・live/・最強戦・pro/ と個別・houou/・ouka/・jwrc/・title/・log/・トップ・r/・about/ など、画像を出すページすべての系統）を、幅 390（倍率3）と 1280（倍率2）で開き、`<img>` と背景の画像ごとに次を測る: 元の画像の大きさ（naturalWidth×naturalHeight）・表示の大きさ（CSS の幅×高さ）・表示に要る大きさ（表示の幅×倍率）・元が要る大きさに足りる割合・画像の出どころ（YouTube の `i.ytimg.com` のどの大きさか、X、自前の `assets/`、OGP など）・ファイルの大きさ（バイト）。足りる割合が 1 未満のものを「粗い候補」にする。YouTube のサムネイルは、同じ動画でより大きい版（`sddefault`・`maxresdefault`）と WebP 版（`vi_webp`）があるかを、代表の 20 本で確かめる（外部への要求が止められていれば、そのことを書く）。
2. 検索と候補を洗い出す。サイトにある検索欄・候補（サジェスト）・絞り込みのすべて（共通のナビの検索、AI 検索、live/・pro/・title/・houou/ など各ページのもの）について、次を表にする: 置き場所・作っているファイル（共通か各ページか）・受け持ちの系列・指で押して候補を選べるか（Playwright のスマホの設定〈`hasTouch`・`isMobile`、幅 390〉で `tap` して確かめる）・候補が出ていることが目で分かるか（スクリーンショットを1枚ずつ）・絞り込みと打った文字が両方かかって 0件になる組み合わせがあるか・キーボード（↑↓・Enter・Esc）で選べるか。live/ も同じ方法で測り、原因の見立てを書く（直さない）。
3. まとめる。`## 報告` に、(a) 画像の表（系統ごとに、粗い候補の数と代表の例、直し方の案〈大きい版に替える・`srcset` を足す・WebP にする など〉、受け持ちの系列）(b) 検索の表（問題ごとに、当たる場所と原因、直し方の案、共通の部品で直せるか、受け持ちの系列）を書く。「判断が必要なこと」に、直す順と、どの系列に何を伝言するかの案を1件ずつ、選択肢と推奨を添えて書く。#734 に着手中のコメントを書く（本文・状態・ラベルは変えない）。ログを CLAUDE.md「ブランチ運用」の手順で cloudflare へ入れる。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。SRV-30 のマージが origin/cloudflare に入っていない
* ログと docs/decisions のほかのファイルを変える必要が出た（変えずに報告する）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（画像の表は系統ごとに全件で書き、「略」にしない。粗い候補の数は、ページの名前の一覧と一緒に書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-31.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3d5ee8bf）: https://github.com/retroeater/mj-logs/tree/main/guide/3d5ee8bf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/92d81afb.md

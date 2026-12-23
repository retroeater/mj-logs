# CHAT-1223-SRV-94

- 着手日時: 2026-12-23
- 対象issue: #411・#528・#529
- ブランチ: work/1223-srv
- 着手時HEAD: 7b85ae0089

## 指示

【Claude作成】Claude Code 向け指示：写真の取りこぼし（#411）の確かめと、デザインの不ぞろいの表（#528・#529）の作り直し（読むだけ）
Chat-Ref: CHAT-1223-SRV-94
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#411 の直しが済んでいるかを実測で決着させ、#528・#529 の未決の行を今のサイトの値で作り直して、平野さんが残りを決められる表にする。サイトのファイル・生成スクリプト・ワークフローは変えない。
決定（2026-12-23、平野さん）

* 年末年始に進める全ページの直しの案（朝のチャットの20個）のうち、案16（写真の取りこぼし、#411）と案17（デザインの不ぞろいの未決の行、#528・#529）を進める。担当は SRV のチャット。答えは番号だけで、値や形は決まっていない

前提（チャット側。平野さんの決定ではない）

* #411 の表の JS には、壊れた画像を拾う処理が入っている見込み（コードを見ただけで、動きは測っていない。要確認）
* #528 の表は 2026-10-06 の計測で、その後のページの作り直しや Bootstrap の片付けで古い行がある。#270・#417 は閉じている（決まった内容は docs/decisions と docs/notes/design.md で確かめる）
* #528 の G1-10（写真の上の名前）は UIX の系列が直した（CHAT-1223-UIX-02）。マージ済みかを確かめ、済みなら表から外す
* 測るのは手元の配信（ローカルの Chromium と WebKitGTK）でよい。GitHub Actions の再生成は起動しない

手順

1. #411・#528・#529 に着手のコメントを書く（本文・状態・ラベルは変えない）。#411 の本文の測り方で、写真に 404 を返し、JS の応答を遅らせて、壊れた画像の印のまま残る写真の数を数える。対象は、写真かサムネイルを出す公開のページの種類すべて（live/・title/・saikyo/・houou/・ouka/・jwrc/・wrcr/・pro/・帰り道・Mつく・女流勉強会・プロテスト・トップ・log/・quiz/・calendar/・start/ など。種類ごとに1〜2ページ）で、390px と 1280px。残ったページは、どの JS・どの画像かまで書く。#529 の G3-04（ヒーローとサムネイルの代わりの絵が無い）も同じ測り方で確かめる
2. #528 の4つの表と、#529 の要件の全行について、今の値を同じページの種類で測り直し、1行ずつ「解消済み（いつ・どの決定で）」「決まっている（決定の節）」「未決」に分けた表を作る。未決の行には、ページの種類ごとの今の値・そのままでも困らないか・そろえるならどの値か（既決の値と design.md の表を優先）・変わるページの種類を書く
3. 未決の行を「値をそろえるだけで済む」「見本を並べて平野さんに見てもらう」「そのままでよい」に分け、それぞれおすすめを書く。#411・#528・#529 に結果をコメントする

止まる条件

* 3件のどれかに、他セッションの着手中コメントがある（その issue だけ外して進め、外したものを報告に書く）
* `docs/logs/`・`docs/decisions/` のほかのファイルを変える必要が出た（直すものが見つかっても、直さずに報告に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、#411 を閉じてよいか（残りがあれば直す範囲）と、手順3の分け方を書く。表は全行をログに書き、「略」にしない
* 撮った画像はコミットしない（選手の名前が写るため）
* 決定を docs/decisions/site-review.md に記録する
* マージは冒頭の「マージ:」の行のとおり（入るのはログと決定だけ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SRV-94.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/994aeef7.md

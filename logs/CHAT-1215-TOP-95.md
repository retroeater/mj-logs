# CHAT-1215-TOP-95

- 着手日時: 2026-12-15
- 対象issue: #748
- ブランチ: work/1215-top
- 着手時HEAD: 5bf390d8c7

## 指示

【Claude作成】Claude Code 向け指示：#748 の更新情報の直し（Y に替えた自動の行の日時・種類の検査・札の読み上げの区切り） Chat-Ref: CHAT-1215-TOP-95 マージ: 判断待ちで止まる 貼る時機: CHAT-1215-TOP-94 のマージの後（work/1215-top が cloudflare に入っていること。入っていなければ何もせず止まる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1215-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1215-TOP-93 の報告で判断待ちだった点を直す。Y に替えた自動の行に新着の札が出るようにし、種類の打ち間違いが「お知らせ」の面に出ないようにし、札の読み上げに区切りを入れる。
決定（2026-12-15、平野さん）

* 自動の行の「日時」は仕組みで合わせる: 朝の運行が「表示」が N から Y に替わった行を見つけたら、その行の「日時」を見つけた朝の時刻に書き直す（シートの「日時」は「出した時刻」の意味になる）
* 札の色・大きさは今のまま（種類のチップと同じ形・地が紺・12px）
* 札と題の読み上げの間に、読み上げ用の区切りを入れる（見た目は変えない）
* URL の無い行に札が付かないのは今のまま（`簡略化:` のコメントを残す）
* 種類の打ち間違いは仕組みで防ぐ: 前後の空白は取り除き、決まった種類に当たらない行は JSON に出さず朝の運行の警告に出す。シートの「種類」の列のプルダウンは平野さんが付ける
* この指示のマージは判断待ちで止まる（dry run の結果を見てから決める）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 日時を書き直すのは「更新者」が自動の行だけ。手で書いた行の「日時」は平野さんが書いた値を残す
* チャット側の判断: 決まった種類は 記事・番組・書籍・ページ・成績 の5つ（平野さんにはチャットで伝え、プルダウンも同じ5つで頼んだ）。今の docs/notes/updates-feed.md の「決まった値に限らない」は、この指示で書き換える
* 2026-12-15 朝の時点で、REST で未マージの work/ ブランチと scripts/feed_updates.py・scripts/lib/updates_book.py・scripts/tests/test_feed_updates.py・.github/workflows/update-sns-book.yml・docs/notes/updates-feed.md・assets/top.js の重なりを見た。重なりは無かった
* 「N から Y に替わった」を見分けるには、前の状態の記録が要る（シートには残らない）。案: 「Y で出したことのある自動の行の ID」の記録を持ち、記録に無い ID が Y になっていたら書き直して記録に足す。記録の置き場（リポジトリのファイル・今の top/updates.json から作る等）は実物に合わせて決めてよい。守ること:
   * JSON の直近の日数（`JSON_DAYS`）を過ぎて JSON から落ちた Y の行を、毎朝書き直し続けない
   * 初めて動かすときに、今 Y の行（2026-12-15 朝の時点で7件〈要確認〉）を書き直さない（記録の初期値にする）
   * 新しいファイルを置くなら、公開してよいか確かめ、公開しないものは `.assetsignore` に足す。新しい依存・新しいワークフローは足さない
   * 書き直した行はシートの新しい順から外れる。並べ替えるか `簡略化:` で残すかは実物に合わせて決め、報告に書く
* 札の読み上げの区切りは assets/top.js の札（`NEW_LABEL` まわり）。既にある `visually-hidden` の形を使う（要確認）

手順

1. docs/notes/updates-feed.md・docs/notes/top-page.md「新着の印とお知らせ」・docs/decisions/top.md の #748 の節を読み、上の決定と食い違えば止まる。決まった種類を定数にし、JSON に出す前に種類の前後の空白を取り、5つに当たらない行は出さずに警告（行の番号と値）を出す。assets/top.js の `FEED_KINDS` との関係を崩さない
2. Y に替わった自動の行の日時の書き直しを作る（前提の守ること）。`--dry-run` でも、書き直す行（ID・前の日時・新しい日時）を出す。検査（scripts/tests/test_feed_updates.py・scripts/tests/js/）を足し、確かめる対象を外すと落ちることを確かめる（CLAUDE.md「判断・作業の原則」#310）。札の読み上げの区切りを足し、JS の検査で確かめる
3. 作業ブランチで本物のシートに書かない形（dry run）で update-sns-book.yml の updates を動かし（`.claude/rules/workflows.md` と docs/notes/github-actions.md「ワークフローを手動実行するとき」のとおり）、書き直す行・足す行・JSON の件数・警告をログに表で書く。docs/notes/updates-feed.md・top-page.md を直す。差分のレビューは CLAUDE.md「判断・作業の原則」のとおり

止まる条件

* CHAT-1215-TOP-94 のマージが cloudflare に無い
* 決定と docs/decisions・docs/notes の記述が食い違い、どちらが正か判断が要る
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所なら止まらずログに書く）
* dry run で、今 Y の行（前提の7件〈要確認〉）のどれかを書き直す見込みになった
* dry run で、5つに当たらない種類の行が見つかった（止まらずにログに行の番号と値を書き、平野さんの判断に回す）
* 記録の置き場に、公開のディレクトリ・新しい依存・新しいワークフローが要る
* 本物のシートに書く操作が要る（この指示では書かない）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-TOP-95.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5bf390d8）: https://github.com/retroeater/mj-logs/tree/main/guide/5bf390d8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md

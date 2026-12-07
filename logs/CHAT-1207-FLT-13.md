# CHAT-1207-FLT-13

- 着手日時: 2026-12-07
- 対象issue: #722（閉じている。手順1で扱いを決める）
- ブランチ: work/1207-flt-deps
- 着手時HEAD: abd7047bd

## 指示

【Claude作成】Claude Code 向け指示：作り直しの判定（pages_for_changes）が SHARED_GENERATORS の依存を最後までたどるようにし、条件を満たせば cloudflare へマージする Chat-Ref: CHAT-1207-FLT-13 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。2026-12-07 18:41 に平野さんが、この条件でのマージをほかの問いと分けて認めた） 貼る時機: いつでも（CHAT-1207-FLT-12 は完了。FLT-12 と同じセッションでよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-deps の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-flt-deps を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1207-FLT-12 の報告の「判断が必要なこと」への回答。`scripts/regenerate.py` の `pages_for_changes()` は `SHARED_GENERATORS` を1段しかたどらないため、間接の依存（例: title/ → saikyo_pages → houou_pages）の元が変わっても、そのページが push の時点で作り直されない。依存を最後までたどるようにし、表には直接借りている元だけを書く形にする。
決定（2026-12-07、平野さん）

* 案 A: `pages_for_changes()` が `SHARED_GENERATORS` の依存を最後までたどるようにする。表には直接借りている元だけを書き、top_page に手で並べた間接の依存は整理する（18:40）
* テストが通り（依存を最後までたどること、依存が輪になっていても止まることの検査を足す）、差分が `scripts/regenerate.py`（と docs・テスト）だけで、各生成スクリプトを変えたときに作り直すページの一覧の前後の表で、後が前を必ず含めば（作り直すページが減らなければ）マージしてよい。見た目・生成物が変わらない変更なのでプレビューは見ない（18:41）

前提（チャット側。平野さんの決定ではない）

* 今の形（cloudflare の `scripts/regenerate.py`、行番号は目安）: `SHARED_GENERATORS` の定義は 40 行目付近〜、`pages_for_changes()` は 154 行目付近で、180 行目付近の1段だけの照合（`SHARED_GENERATORS.get(page, ())` の元の生成スクリプトと変更されたパスの比較）をしている。`top_page` の値に `"video_wayhome"`・`"mtsuku"`・`"exam"` のようにページ名と違う生成スクリプトの名前も入っている。実物で確かめ、記述と違えば実物に合わせる
* たどり方の案: ページごとに、`SHARED_GENERATORS` をたどって借りている元の生成スクリプトの名前の集合（自分を含む）を求め、変更されたパスがその中の `scripts/generate_<元>.py` に当たれば選ぶ。輪があっても止まるように、たどった名前を覚えて二度たどらない
* top_page の整理: 値のうち、ほかの値をたどれば届く元（例: pro_pages をたどれば houou_pages に届くなら houou_pages）は外す。外した後も、たどった結果の集合が整理の前と同じであることを検査で確かめる
* FLT-12 の報告で未登録とされた直接の依存（ask_data・ask_data_schedule などが読む元）は、各生成スクリプトの `import generate_<名前>`（`from generate_<名前> import` を含む）を `grep` で洗い出し、表に無い直接の依存だけを足す。足したものと根拠の行を報告に書く。`scripts/generate_pro_pages.py` の `books_pages` の `簡略化:` コメントの件も、この洗い出しで直接の依存に当たれば足し、コメントを消す
* 前後の表: 全生成スクリプトそれぞれについて「そのスクリプトだけが変わったとき `--changed` が選ぶページ」を、変更の前（origin/cloudflare）と後で出し、増えたページに印を付けてログに載せる
* マージ後の自動の作り直し（regenerate-page.yml）は、`scripts/regenerate.py` の変更で選ばれるページがあれば動く（シートを読む）。その差分は止まる条件に当てない（今回の変更による差分かどうかで見る）

手順

1. #722（閉じている）にこの指示の着手をコメントする（再び開かない。新しい issue を起票するかは Code の判断。起票するなら #722 への参照を書く）。未マージの work/ ブランチとの重なりを `git branch -r --no-merged origin/cloudflare` で確かめる。変更の前の表を作る
2. 上の前提の形に直す（`pages_for_changes()` のたどり方・top_page の整理・直接の依存の追加・docs/notes の該当の記述〈`SHARED_GENERATORS` を説明している所があれば〉）。検査を足す（最後までたどる・輪で止まる・top_page の整理の前後で集合が同じ）。テスト。変更の後の表を作り、前の表と比べる
3. 止まる条件に当たらなければ、スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする（読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。マージ後、関係する issue に SHA と `Chat-Ref: CHAT-1207-FLT-13` をコメントする（起票したなら閉じる。「状況:」ラベルがあれば外す）

止まる条件（1つでも当たればマージせずに止まる）

* 前後の表で、変更の後に選ばれなくなるページが1つでもある
* 差分に、`scripts/regenerate.py`・`scripts/generate_pro_pages.py` の `簡略化:` コメントの削除・docs・テスト以外が入る
* 直接の依存の洗い出しで、表に足すと全ページが選ばれるほど広がるもの（例: 1つの生成スクリプトが変わると全体の半分以上のページが選ばれる）が出た（足さずに表と選択肢を報告に書く）
* 決定に無い形を選ぶ必要が出た
* テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/regenerate.py` の同じ行・関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。取り込んだ後はテストと前後の表の確かめをやり直す
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-13.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1207-flt-deps
- ログ: https://github.com/retroeater/mj/blob/work/1207-flt-deps/docs/logs/CHAT-1207-FLT-13.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-flt-deps
- 確認用URL: なし
- マージ: 未
- issue: #722
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c1128f4b）: https://github.com/retroeater/mj-logs/tree/main/guide/c1128f4b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

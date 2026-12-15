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

### 着手前の確認

- 同じ Chat-Ref のコミット: 0件。#748 は open、他セッションの着手中なし（最後は CHAT-1215-TOP-94 の2件）
- CHAT-1215-TOP-94 のマージ（d11817bce2）は origin/cloudflare にある。work/1215-top はマージ済みで、ローカルは origin/cloudflare の祖先 → `git merge --ff-only origin/cloudflare`（5bf390d8c7）で続けて使った
- 指示欄の末尾は指示文の末尾と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 決定と docs の食い違い: docs/notes/updates-feed.md の「決まった値に限らない」と top-page.md の「Y に替えるときに日時も直す」は、指示文がこの指示で書き換えると明記している箇所。ほかに食い違いなし
- 未マージの work/ との重なり: 変えたファイルでは無し。`scripts/lib/sheets_write.py` を origin/work/1115-rsc-autowrite が変えているが、この指示では sheets_write.py を変えていない（`update_cells` を呼ぶだけ）

### 作ったもの

| 項目 | 中身 |
| --- | --- |
| 種類 | `scripts/lib/updates_book.py` に `KINDS`（記事・番組・書籍・ページ・成績）。前後の空白は `parse_rows()` が前から取っている（全角空白も。検査を足した）。「表示」が Y で5つに当たらない行（空も）は JSON に出さず、`::warning::` に行番号と値を出す（N の行は警告しない） |
| 日時の書き直し | `scripts/feed_updates.py` の `turned_shown()`・`redate()`。今 Y・更新者が自動・ID があり、記録に無い行の「日時」のセルだけを運行の時刻に書く（`sheets_write.update_cells`）。行番号は書く直前に読み直し、書いた後にもう一度読んで照合する |
| 記録 | `data/updates_shown.json`（`{"shown": [ID…]}`。`data` は `.assetsignore` 済みで公開されない。bot が JSON をコミットする先例のある置き場）。`top/updates.json` と同じ job `updates_json` が push する。新しい依存・新しいワークフローなし |
| 札の読み上げ | `assets/top.js` の `newBadge()` が札の中の後ろに `visually-hidden` の「、」を持つ（「新着、題」と読む） |

選んだこと（理由）:

- 記録の意味は「前の回に Y だった自動の行の ID」（指示文の案「Y で出したことのある ID」から変えた）。決定の「N から Y に替わった行」の字のとおりで、記録が増え続けず、消した行も残らない。違いは、Y → N → Y と替えた行をもう一度書き直すこと（出し直した時刻になる）
- 直近90日を過ぎて JSON から落ちた Y の行は、Y の間は記録に残るので書き直さない（検査あり）
- 記録のファイルが無い回（最初の回）は、今 Y の行を初期値にして書き直さない。ファイルは置かず、cloudflare の最初の書く回が作る
- 書き直した行は動かさない（`簡略化:`）。シートの新しい順から外れるが、JSON は日時で並べるのでトップには出方が変わらない。行を動かすと平野さんの手の直しと競合しうる（CHAT-1214-TOP-92 と同じ理由）
- 書き直すのと記録を書くのは cloudflare の実行だけ（レビュー1回目の指摘で足した。下）

### 確かめたこと

- `python3 -m unittest discover -s scripts/tests`: Ran 3350 OK（skipped=1）。`node --test scripts/tests/js/*.test.js`: 228 pass
- 対象を外すと検査が落ちるか（一時的に書き換えて都度戻した）: 札の区切りなし・種類の検査なし・最初の回も書き直す・手の行も書き直す・記録を見ない・dry-run でも書き直す・dry-run でも記録を書く・警告なし・N の行も警告・`--no-redate` を見ない、の10通りすべてで落ちた
- 札の見た目: ローカル（wrangler dev）のトップを Playwright で開き、区切りの有無で札・親・行の位置と寸法が同じ（札 36×20px、PC 1280px・スマホ 390px。横スクロールなし）

### dry run（update-sns-book.yml、mode: updates・dry_run: true、作業ブランチ。本物のシートには書いていない）

| run | 版 | シートの行 | 足す行 | 書き直す行 | 今 Y の自動の行 | JSON | 種類の警告 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 49475011717 | 9ac78dc669 | 333件（自動 333） | 0件 | 0件 | 7件（記録の初期値になる） | 7件 | なし |
| 49475759417 | dfb86b8500 | 333件（自動 333） | 0件 | 0件 | 7件（記録の初期値になる） | 7件 | なし |

- 今 Y の行は前提どおり7件で、どれも書き直す見込みにならなかった。5つに当たらない種類の行も無かった
- ほかの警告は前からある名前の辞書の「別名」の3件（この指示と関係なし）
- job `updates_json`（記録と JSON の push）は dry run では動かない。動かすには書く実行が要り、この指示では本物のシートに書かないので実行していない（未確認の項目）

### 差分のレビュー（新しい文脈のサブエージェント、2回）

- 1回目（9ac78dc669）: 要修正1件 — 記録はブランチごと、シートは1つ。作業ブランチの dry_run なしの実行が、そのブランチの古い記録で、出し済みの行の日時を書き直しうる。→ dfb86b8500 で、ワークフローが cloudflare のほかのブランチでは `--no-redate` を付ける（書き直さず記録も書かず、見込みだけを出す）形にした。提案から直したもの: 記録を読むのをシートに書く前へ（壊れた記録は書く前に止まる）・記録を書かない回は push のパスから外す（無いパスを `git add` に渡すと失敗する）・冒頭の説明と dry-run の文言・`簡略化:` を1行に・検査の追加（同じ回に足して書き直す、行の短い行と日付のセル、壊れた記録）・同じ ID の重複行の注記
- 1回目の提案で直していないもの: `scripts/lib/sheets_write.py` のコメント（`update_cells` の「予定IDの記入だけに使う」、書いてよい先の「既にある行は書き換えない」）が合わなくなった（このファイルは変えていない。判断が必要なこと）
- 2回目（dfb86b8500 と 9ac78dc669 を合わせて）: 要修正なし。1回目の指摘は解消。提案4件は直していない（2回目の後にコードを直すと未レビューになるため。判断が必要なこと）: (a) 書き直しの直前の読みと書いた後の読みの間（数秒）に別の行が Y に替えられると、その行は書き直されないまま記録に入る（照合の警告は出る）(b) 記録が無く書かない回（dry-run・作業ブランチ）でも「記録の初期値になる」と出る (c) ワークフローの job `updates` の上のコメントに「書き直しと記録は cloudflare だけ」が無い（段の中のコメントと docs にはある）(d) ログに出す書き直しの対象は1回目の読み、実際に書く対象は直前の読み直し（件数は後の行に出る）
- レビューが確かめた事項: YAML は読める。run-daily からの呼び出しでは実行ブランチは cloudflare。push のパスの受け渡し。cloudflare の最初の回 → 2回目の流れ。文書3つはコードと合う。Actions 上の出力の受け渡しと実際のシートへの書き込みは、読みと単体の検査だけで見た（実走していない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1215-TOP-97
- ブランチ: work/1215-top
- ログ: https://github.com/retroeater/mj/blob/work/1215-top/docs/logs/CHAT-1215-TOP-95.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-top
- 確認用URL: プレビューあり（URL は最終報告）。トップ。この版で見えるはずの印: 「新着」の札の中に、見えない読み上げ用の「、」がある（見た目は今の本番と同じ。札 36×20px）
- マージ: 未（平野さんの判断待ち）
- issue: #748（open のまま）
- 判断が必要なこと:
  - マージの可否。dry run の結果: シート 333行・足す行 0件・書き直す行 0件・今 Y の自動の行 7件（記録の初期値になる）・JSON 7件・種類の警告なし（今 Y の行は書き直す見込みにならなかった。5つに当たらない種類の行は無かった）（回答: マージする。CHAT-1215-TOP-97）
  - 記録の意味を指示文の案から変えた: 「Y で出したことのある ID」ではなく「前の回に Y だった自動の行の ID」。Y → N → Y と替えた行は、もう一度書き直す（出し直した時刻になる）。これでよいか（回答: 記録は「前の回に Y だった自動の行の ID」でよい。Y → N → Y の行はもう一度書き直す）
  - 書き直すのと記録を書くのは cloudflare の実行だけにした（作業ブランチの書く実行は見込みを出すだけ。レビューの指摘）。このため書き直しの実走はマージの後の朝の運行が初めてになる。これでよいか（回答: cloudflare の実行だけでよい）
  - 最初の回の扱い: 記録のファイルは置いていない。マージ後の最初の書く回が、その時点で Y の自動の行を初期値にする。それまでに Y に替えた行は書き直されない（印を出したい行は、最初の回の後に Y に替える）。これでよいか（回答: それでよい。最初の回は、その時点で Y の自動の行を記録の初期値にし、書き直さない）
  - 書き直した行はシートで動かさない（`簡略化:`。シートの新しい順から外れる。トップの並びには影響しない）。これでよいか（回答: それでよい）
  - 種類の警告は「表示」が Y の行だけに出す（N の行の打ち間違いは、Y に替えた朝に警告になり JSON に出ない）。これでよいか（回答: 表示が Y の行だけでよい）
  - `scripts/lib/sheets_write.py` のコメント2か所（`update_cells` の「予定IDの記入だけに使う」、書いてよい先の「既にある行は書き換えない」）が実際と合わなくなった。このファイルは変えていない（origin/work/1115-rsc-autowrite も同じファイルを変えている）。直すならどの指示でか（回答: このファイルを次に変える指示で直す）
  - レビュー2回目の提案4件（経過の (a)〜(d)）を直すか。(a) は数秒の競合で、照合の警告は出る（回答: 4件とも直さない）
  - CHAT-1215-TOP-94 の未回答のうち「検査用の版の URL」は、この指示の決定に含まれていない（未回答のまま）（回答: TOP-93 のマージが済んだので対応しない）
- 未確認の項目:
  - job `updates_json` が記録（data/updates_shown.json）を push する流れと、実際のシートの「日時」の書き直し（RAW で書いた文字列がそのまま読み戻るか）は実走していない（dry run では動かない。この指示では本物のシートに書かない）。マージ後の最初の朝の運行（04時台）の実行ログで、「記録の初期値になる」の件数と data/updates_shown.json のコミットを Code かチャット側が確かめる。書き直しは、その後に平野さんが自動の行を Y に替えた次の朝のログ（「日時を書き直す行: 1件」「「日時」だけが替わり、ほかは同じ」）で確かめる
  - 読み上げの区切りは実機の読み上げソフトでは聞いていない（DOM と寸法だけを確かめた）。平野さんが VoiceOver などで「新着、題」と読むかを聞けば済む
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dc2bd9f7）: https://github.com/retroeater/mj-logs/tree/main/guide/dc2bd9f7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc2bd9f7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc2bd9f7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc2bd9f7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc2bd9f7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc2bd9f7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc2bd9f7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dc2bd9f7.md

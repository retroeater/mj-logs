# CHAT-1206-WKP-38

- 着手日時: 2026-12-06
- 対象issue: #716
- ブランチ: work/1206-wkp
- 着手時HEAD: b98b7ee44

## 指示

【Claude作成】Claude Code 向け指示：#716 を片付ける（マージしない指示のログ・押し忘れの検知・test_git_guard の検査・書き方の直し）
Chat-Ref: CHAT-1206-WKP-38
マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たしたときだけ。2026-12-06 に平野さんがこの条件でのマージを単独の問いで認めた）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#716（最終ログの追いの push〈案B〉の後に残る点）の 1〜4 を片付ける。正は #716 の本文（CHAT-1206-LVP-91 が書いた）とコメント（CHAT-1206-LVP-93）。

### 決定（2026-12-06、平野さん）
- #716 は LVP の系列から WKP の系列に全部渡す（期日なし。live/ のコードに触れず、1 がワークフロー・スクリプトの直しで、4 は 2 の決定で変わるため1つの系列で続けて扱う）
- 2（マージしない指示のログ）: 作業ブランチと cloudflare の差が docs/logs だけで終わる指示（調査だけ・起票だけ・取り下げ・判断待ちで成果物の無いもの）は、状態（完了・判断待ち・取り下げ）に関わらず、指示の最後にログを cloudflare へ入れる（手順は今の追いの push と同じ）
- 2 の続き: 未マージのコードを残したまま判断待ちで終わる指示は今のまま（続きの指示のマージで一緒に入る）。コードごと取り下げる指示は、ログのファイルだけを cloudflare へ入れ、作業ブランチは削除する（削除はその取り下げの指示で平野さんに可否を伺う。Code は伺わずに消さない）
- 1（押し忘れの検知）: 週次の作業ログの片付け（cleanup-logs.yml、#357 の通知）に、docs/logs だけが未マージで残ったブランチを列挙する。見つけたブランチを cloudflare に取り込む手順（`git merge` で取り込む形。CHAT-1206-LVP-91 で行ったもの）を文書に書く
- 3: scripts/tests/test_git_guard.py に `git fetch --prune` を通す検査を足す
- 4（書き方）: #716 の本文の5点を直す。中身を決める3点はチャット側の案のとおり: ① 追いの push の前に祖先の確かめがまた偽になったら、やり直すのは push の拒否と同じく1回だけ ② 「マージする指示ではマージより前のコミットに決定を入れる」は、承認の行が無いドキュメントのみの変更のマージにも当てる ③ 押し忘れたログを写すときの写し元は、そのログのヘッダの「ブランチ:」の行のブランチ（`origin/` を付ける）にする。残りの2点（「ドキュメントのみの変更は完了を報告したうえでマージしてよい」と「最終報告は追いの push の後」の字面の食い違い、送る分の確かめを `git diff --no-renames --name-only origin/cloudflare...HEAD` と書く）は文言を直す
- 下の「止まる条件」をすべて満たしたら、Code が cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 規則の置き場所（LVP の伝言、2026-12-06 に cloudflare 13391c1ce で確かめたもの）: CLAUDE.md「作業ログ」の追いの push の行（123行あたり）、docs/notes/branch-operations.md「docs/logs だけが未マージのブランチ」（45行あたり）・「マージするとき」（97行あたり）・「作業ログの寿命」の「#357 の通知」（183行あたり）、docs/notes/cloud-sessions.md「作業ブランチの用意」、docs/instruction-template.md。決定の記録先は docs/decisions/operations.md（「2026-12-06（CHAT-1206-LVP-91）〜（CHAT-1206-LVP-93）」の節の後）
- #357 の通知を作るのは scripts/cleanup_logs.py（テストは scripts/tests/test_cleanup_logs.py、ワークフローは .github/workflows/cleanup-logs.yml）。ブランチを列挙するには、cleanup-logs.yml の checkout が作業ブランチの refs を取れるか（fetch の深さ・refs）を確かめる（要確認）。「docs/logs だけが未マージ」の判定は cloud-sessions.md「作業ブランチの用意」の三点の diff の判定にそろえる。列挙の形（表か件数か、どの種類の後に置くか）は今の #357 の通知の形に合わせて Code が決め、ログに書く
- scripts/delete_merged_branches.py・cleanup-branches.yml・scripts/sync_all_logs.py は #716 の「要らないと判断したもの」のとおり変えない（変える必要が出たら止まる）
- 今の時点の docs/logs だけが未マージのブランチ: LVP の伝言では work/1206-top の1本（CHAT-1206-TOP-36 のログ）。実行中の指示のブランチかもしれないので、この指示では取り込まない（列挙に出ることだけ確かめる）
- #716 のコメントの追跡（work/1009-swp-526・1011-swp-hnd・1011-swp-nav・1206-lvp が cleanup-branches で消えるか）は、チャット側が 2026-12-08 04:30 JST の予約で確かめる。この指示では見ない
- これはガイド文書の規則を変える指示なので、古い記述の洗い出しと直しの範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md のすべて

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、#716 以外にあれば止まって報告する。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、手順2で変えるファイルがあるかを見てログに書く。#716 の本文とコメント、上の「前提」の置き場所を読み、実物と違えば実物に従ってログに書く。`git grep -n -E '追いの ?push|docs/logs だけ'`（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md）の結果を全件の表（ファイル・行・中身・処理）でログに書く
2. 決定のとおり、文書（2・4・1 の手順）を直し、scripts/cleanup_logs.py に列挙を足してテストを足し、test_git_guard.py に検査を足す。既存の記述と同じ趣旨なら置き換え・拡張してよい（処理をログに書く）。決定を docs/decisions/operations.md に記録する（LVP から WKP へ渡した決定を含む）。Python・node のテストを全部回す
3. 確かめ: 作業ブランチで `python3 scripts/cleanup_logs.py` を書き込まない形（`--dry-run` など、実物の引数に合わせる）で動かし、#357 の通知の本文に、今の docs/logs だけが未マージのブランチ（チャット側の見込みは work/1206-top。動いていれば違ってよい）が列挙されることを確かめ、本文をログに引用する。cleanup-logs.yml を変えたときは、docs/notes/github-actions.md「ワークフローを変更したとき」に従い、作業ブランチで書き込まない形の手動実行をして success を確かめる。止まる条件を満たしたらマージし、#716 に片付けた内容を短くコメントして閉じる（1〜4 がすべて済んだとき。残るものがあれば閉じずに残りを書く）

## 止まる条件
- 同じ論点の open issue が #716 以外にある、他セッションの着手中コメントがある
- 差分に、CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・scripts/cleanup_logs.py とそのテスト・cleanup-logs.yml（変えるときだけ）・scripts/tests/test_git_guard.py・docs/decisions/operations.md・このログ以外が入った。範囲の外（ほかのスクリプト・hook・ワークフロー）の食い違いは直さずに報告に書く。範囲の内の直しはマージしてよい
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めずに置き換え・拡張してよい）
- delete_merged_branches.py・cleanup-branches.yml・sync_all_logs.py を変える必要が出た
- テストが1件でも落ちる
- 手順3の確かめで列挙が出ない、または docs/logs だけでないブランチ（成果物の差があるもの）が列挙に混ざる
- 未マージの work/ ブランチが手順2で変えるファイルの同じ節・関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-WKP-38.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1206-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1206-wkp/docs/logs/CHAT-1206-WKP-38.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-wkp
- 確認用URL: なし
- マージ: 未
- issue: #716
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f9afa044）: https://github.com/retroeater/mj-logs/tree/main/guide/f9afa044

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f9afa044/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f9afa044/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f9afa044/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f9afa044/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f9afa044/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f9afa044/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f9afa044.md

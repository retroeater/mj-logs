# CHAT-1206-PRP-99

- 着手日時: 2026-12-06
- 対象issue: なし
- ブランチ: work/1206-prp-hdr
- 着手時HEAD: 1148aa716

## 指示

【Claude作成】Claude Code 向け指示：シートの見出しと「表示」の件数を読めるようにして、読まれていない列と行を名前で洗い出す（CHAT-1205-PRP-94 の #9・#10）
Chat-Ref: CHAT-1206-PRP-99
マージ: 判断待ちで止まる
貼る時機: CHAT-1206-PRP-97 の完了の後（同じセッションに続けて貼ってよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-prp-hdr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-prp-hdr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-prp-hdr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1205-PRP-94 の表の #9（実物の列数とコードが使う列の数が合わない列、15列ほど）と #10（「最強戦」「良栄」の「表示」が Y でない行）は、今の読み取りの点検では見出しの名前と件数が取れず、名前で突き合わせられなかった。読み取りの点検（`scripts/check_sheets_reader.py`）に、見出しの行と「表示」の値ごとの件数を書き出す機能を足し、作業ブランチの手動実行で一覧を取り、どこからも読まれていない列と行を名前で表にする。スプレッドシートには書き込まない。

### 決定（2026-12-06、平野さん）
- #9・#10 は、Code に読み取りを足させて、見出しの名前と件数を出させる（08:28）。平野さんがシートを1つずつ開いて見比べる形ではない
- 同じ洗い出しのほかの項目の決定（記録のため。この指示で何かをするものではない）: #1 タブ「対局」・#2 タブ「リーグ」は平野さんが消す（07:42）。#3「プロ」の「出身地」は pro/ で表示して残す（07:42、CHAT-1206-PRP-95・96）。#4「鳳凰」「桜花」の「リーグキー」はコードの必須を外してから平野さんが消す（08:13、CHAT-1206-PRP-97）。#5「所属」の「英語」の列は消す（08:23）。#6「【3】予定ID列の記録」のタブは消す（08:24）。#7 は `saikyo_mens.html` をページごと退役し、ブック「mj_saikyo_mens」はマージの後に平野さんが消す（08:25・08:26、CHAT-1206-PRP-98）。#8「孤立牌」の比較のブックは残す（08:27）。これらを docs/decisions に書く

### 前提（チャット側。平野さんの決定ではない）
- CHAT-1205-PRP-94 の `## 報告`: 今の読み取りの手段（`check_sheets_reader.py` と、それを動かすワークフローの run 47576654786）は、タブ名と列数は出すが、見出しの名前と値を出さない。取るにはスクリプトかワークフローの変更が要る
- 足すのは読み取りだけ。書き出すのは各シートの1行目（見出し）と、「表示」の列がある場合はその値ごとの行数だけ。人の名前・ほかのセルの値は書き出さない（ログとワークフローの出力は公開の mj-logs に写りうる）。スプレッドシートの ID は書かない（ブックの名前で書く）
- 毎朝などの定期実行でこのスクリプトが動いているなら、出力が増えないように、新しい書き出しは引数（または入力）を付けたときだけにする案（チャット側の案。今の形に合わせてよい）
- `.github/workflows/` を変えるなら、CLAUDE.md「ブランチ運用」のとおり手動実行で確かめる。新しいワークフロー・Secret は作らない
- 突き合わせの相手は、コードが見出しの名前で読む列（`scripts/lib/` の各モジュールの見出しの定数）と、列の文字で読むもの。手で使う・決定で残す列（例:「役職」の「出典」、「書籍」の「表示」N の行）は「残す（決定）」にする

## 手順
1. `check_sheets_reader.py` に、見出しの行と「表示」の値ごとの件数を書き出す機能を足し、`scripts/tests/` に検査を足す（書き出すのが見出しと件数だけであることを含む）。作業ブランチの ref でワークフローを手動実行し（書き込まない形）、一覧を取る
2. PRP-94 の #9 に挙がったシート（桜花・JWRC・WRCR・最強戦・良栄・Ampai・辞書）を中心に、全シートの見出しとコードが読む列を名前で突き合わせ、ログの `## 経過` に表（ブック・シート・列の名前 → 読む使い手〈無ければ「なし」〉→ 処理の案〈消す候補・残す（決定）・要判断〉→ 理由）を書く。消すとコードが止まる列（必須の見出し）・列の文字で読むシートで位置がずれる列は、その旨を書く。#10 は「表示」の値ごとの件数を表にする（行の中身は書かない）
3. CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行い、上の決定を docs/decisions に書く。`## 報告` の「判断が必要なこと」に、消す候補・要判断の件数と、平野さんが手で消すときの順番の注意を書き、判断待ちで止まる（このスクリプトの変更をマージするかは平野さんに聞く）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 見出しを読むのに、書き込む実行・新しいワークフロー・新しい Secret・新しい依存が要る（足さずに止まる）
- 見出しの行に人の名前などの値が入っていて、書き出すと個人の情報がログに写る（書き出さずに止まり、報告に書く）
- テスト・手動実行が通らない（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。変更と無関係な失敗は原因を報告に書いて止まらない）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `check_sheets_reader.py` の同じ関数を変えている（CHAT-1206-PRP-98 の work/1206-prp-mens が同じファイルの `saikyo_mens` の行を消す見込み。別の箇所なら止まらず、ログに書く）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PRP-99.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1206-prp-hdr は無い → `git checkout -b work/1206-prp-hdr origin/cloudflare`（1148aa716）

## 報告
- 状態: 作業中
- ブランチ: work/1206-prp-hdr
- ログ: https://github.com/retroeater/mj/blob/work/1206-prp-hdr/docs/logs/CHAT-1206-PRP-99.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1148aa71）: https://github.com/retroeater/mj-logs/tree/main/guide/1148aa71

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1148aa71/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1148aa71/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1148aa71/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1148aa71/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1148aa71/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1148aa71/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

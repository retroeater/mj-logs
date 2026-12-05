# CHAT-1205-PRP-94

- 着手日時: 2026-12-06
- 対象issue: なし
- ブランチ: work/1206-prp-sheets
- 着手時HEAD: 0afac1119

## 指示

【Claude作成】Claude Code 向け指示：もう読まれていないスプレッドシートのブック・シート・列・行を洗い出す（読むだけ。消すのは平野さん）
Chat-Ref: CHAT-1205-PRP-94
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1205-PRP-93 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-prp-sheets の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-prp-sheets を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-prp-sheets origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
旧 jpml_pros.html の退役（#645）とコードの片付け（CHAT-1205-PRP-86〜89）の後に、ryoei.pro のコード・ワークフロー・Worker がもう読んでいない（書いてもいない）スプレッドシートのブック・シート・列と、消してよい行を洗い出し、平野さんが手で消すための表を作る。この指示ではスプレッドシートを変えない。

### 決定（2026-12-05、平野さん）
- すべてのレビューが終わった後に、消してよいブック・シート・列・行を教えてほしい（21:41）

### 前提（チャット側。平野さんの決定ではない）
- スプレッドシートの ID・タブ名・列名はコードの定数（`scripts/lib/` の各モジュール・`generate_*.py`・`check_*.py`・`fetch_*.py`・`update_*.py`・`workers/` の取り込み）にある。正の一覧は docs/notes/static-generation.md・docs/notes/sns-book.md・docs/decisions/pros.md 等（要確認）。識別子（スプレッドシートの ID）はログに書かない（ブックの名前で書く）
- CHAT-1205-PRP-84・88 で、旧ページだけが読んでいたシート（`lib/pro_stats.fetch_sources()` が読んでいたリーグ・旧「対局」・最強戦・鳳凰の組など）を読まなくなった。CHAT-1205-PRP-86 の表の #29 にその一覧がある
- 平野さんが手で使うシート（入力用・控え・履歴として残すもの。例: 「書籍」の「表示」N の行は消さずに履歴として残す〈2026-12-04 の決定〉、「役職」の「出典」の列は画面に出さず控えとして残す〈2026-12-03〉）は、コードが読んでいなくても「消す」に数えない。docs/decisions に残すと決めた記録があれば「残す（決定）」と書く
- 実物のブックのシート・列の一覧を読むには、サービスアカウントの読み取りが要る。今ある読み取りだけの手段（例: `scripts/check_sheets_reader.py` と、それを動かすワークフローの check・dry_run の入力）があれば、それを作業ブランチで手動実行して一覧を取ってよい。書き込む実行・新しいワークフローは使わない。手段が無ければ、コードの側から分かる範囲（コードが読む・書くブック・シート・列の一覧）だけで表を作る
- 行の候補は、コードが読み飛ばす行（例: 退会者・「表示」N・非表示の行）で、決定で残すと決まっていないもの。行は件数とシート名・条件で書き、人の名前は書かない

## 手順
1. コード・ワークフロー・Worker・docs の手順（手で使うスクリプト）から、読む・書くブック・シート・列を全部洗い出し、ログの `## 経過` に表にする（ブックの名前・シート・列 → 読む／書く使い手〈ファイルと関数〉）
2. 読み取りだけの手段がある場合は、作業ブランチで実行して実物のシート・列の一覧を取り、手順1の表と突き合わせる。どの使い手も無いブック・シート・列を「消す候補」、決定で残すものを「残す（決定）」、判断がつかないもの（手で使っていそう・ほかのサイトや連盟の作業が使っていそう）を「要判断」にする
3. `## 報告` の「判断が必要なこと」に、消す候補と要判断の件数と、平野さんが手で消すときの順番の注意（先に消すと止まる生成があれば）を書く。表への参照でよい

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 実物の一覧を取るのに、書き込む実行・新しいワークフロー・新しい Secret が要る（使わずに、コードの側の表だけを書いて止まる）
- 同じ論点の open issue に他セッションの着手中コメントがある（`gh issue list --state all --search` で「シート」「列」「片付け」「削除」を探す）
- 1つのセッションで全部を調べ切れない（調べた範囲の表を書き、残りを報告に書いて止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（変わるのは docs/logs と docs/decisions だけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-94.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1206-prp-sheets は無い → `git checkout -b work/1206-prp-sheets origin/cloudflare`（0afac1119）

## 報告
- 状態: 作業中
- ブランチ: work/1206-prp-sheets
- ログ: https://github.com/retroeater/mj/blob/work/1206-prp-sheets/docs/logs/CHAT-1205-PRP-94.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2a4ba750）: https://github.com/retroeater/mj-logs/tree/main/guide/2a4ba750

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

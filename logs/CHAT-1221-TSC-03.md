# CHAT-1221-TSC-03

- 着手日時: 2026-12-21
- 対象issue: #796（コメントのみ）
- ブランチ: work/1221-tsc
- 着手時HEAD: 35747fdfdd

## 指示

【Claude作成】Claude Code 向け指示：#796 に AI 検索（mj-ask）への影響をコメントで足す
Chat-Ref: CHAT-1221-TSC-03
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-tsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-tsc を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

目的
AIC のチャットから伝言を受けた（2026-12-21）。AI 検索（Worker `mj-ask`、#654）は、2026-12-21 から5大会の外のタイトル戦の優勝者も答える（CHAT-1221-AIC-152・153、マージ済み）。#796 で掲載対象を変えると AI 検索の答えも変わるので、その論点を #796 にコメントで足す。コード・シート・docs は変えない。
決定（YYYY-MM-DD、平野さん）

* なし

前提（チャット側。平野さんの決定ではない）

* 伝言の要点（AIC のチャットの申告。Code が確かめるまで未確認）:
   * Worker が持つ `titles`（`workers/ask/data-profile.json`。選手から獲得タイトルへの対応で、pro/ の獲得タイトルと同じもの）を、大会・期から逆に引いて答える。5大会（鳳凰戦・女流桜花・WRCリーグ・WRC-Rリーグ・麻雀最強戦）と重なる大会は5大会のデータで答え、逆引きは外の大会だけ（12/21 時点で17大会）。年で聞く問いや決勝の顔ぶれは、title/ のその大会のページへ案内する
   * `titles` に入る大会が増減すると、AI 検索が答える大会も増減する見込み（`titles` を何から作っているかは要確認）
   * 表示 N の大会が `titles` に残ると、AI 検索がその大会を答え、title/ に無いページへ案内するおそれがある。`titles` も表示 Y の大会だけにそろえるのが安全（AIC のチャットの考え）
   * 生成の仕組みを変える指示では、`node --test workers/ask/test/*.test.mjs` も回すとよい
* TSC-01 の手順2の表（#796 の本文の「区分・状態・自動掲載を読む箇所」）では、`generate_pro_pages.py` と `generate_ask_data*.py` は `title/search.json` を読む「間接の依存」になっている。`data-profile.json` の `titles` がそこから作られているかは確かめていない（要確認）
* 参照: mj-logs の logs/CHAT-1221-AIC-152.md・CHAT-1221-AIC-153.md、#654・#773

手順

1. #796 の state と本文を REST で読む。閉じていれば止まる。CHAT-1221-AIC-152・153 のログと docs/notes/ask-worker.md を読み、`data-profile.json` の `titles` を作るスクリプトと関数を確かめる（`title/search.json` から作るのか、別の読み元か。ファイルと関数・行番号）
2. #796 にコメントを1件書く。中身: AI 検索（#654）が2026-12-21 から外の大会の優勝者も答えるようになったこと、`titles` の作り元（手順1で確かめたもの）、論点2点（載せる大会を変えると AI 検索が答える大会も変わる／表示 N の大会が `titles` に残ると title/ に無いページへ案内するおそれ。そろえるかは #796 の検討で決める）、生成の仕組みを変える指示で `node --test workers/ask/test/*.test.mjs` も回すこと、参照（AIC-152・153、#654・#773）。「伝言の申告」と「Code が確かめた事実」を分けて書き、Chat-Ref の行を付ける。#796 の本文・状態・ラベルは変えない

止まる条件

* #796 が閉じている
* 手順1で、伝言の内容と実物が食い違う（例: AI 検索が外の大会を答えていない、`titles` を5大会だけから作っている）。食い違いはログに書き、コメントを書かずに止まる
* コード・シート・docs を変える必要が出た（この指示ではログだけ）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。コメントの URL を書く
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-TSC-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致する
- 同じ Chat-Ref: `git log --all --grep CHAT-1221-TSC-03` 0件。識別子の重複確認は TSC-01 で済み
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: `origin/work/1221-tsc` は cloudflare の祖先（TSC-02 で入れた）。ローカルも祖先なので `git merge --ff-only origin/cloudflare`（HEAD 35747fdfdd。AIC-153 のマージを含む）
- 続きの指示の本数: TSC-01 → TSC-02 に続く3本目と数えても4本目以降ではない
- 「決定」の欄: なし

### 手順1

- #796: open、ラベル「分野: データ」「対象: title」
- CHAT-1221-AIC-152・153 のログ（cloudflare の docs/logs）: AIC-153 の報告は「完了（マージした）」「3702d5f190..969cdd4a13」「切り替えの日は 2026-12-21」。AIC-152 の確かめの表に「5大会の外は17大会」
- `titles` の作り元（cloudflare 35747fdfdd）:
  - `scripts/generate_pro_pages.py` の `load_titles()`（423行）が `title/search.json` を読み、`title_wins()`（1159行）で優勝の期の名前にし、`ask_profiles()`（1931–1946行）が `workers/ask/data-profile.json` に書く（2123行）
  - 大会の一覧は `scripts/generate_ask_data_schedule.py` の `build()`（129行〜）が `title/search.json` の `t` から `data-schedule.json` の `contests` を作る（130行）。`麻雀最強戦` は `/saikyo/` を足す（137行）
  - Worker: `workers/ask/src/direct.mjs` の `winnersOf()`（124–148行）は、大会が `schedule.contests` にある期の名前だけを使う（132行）。`outsideTitleAsked()` 174行・`outsideTitleAnswer()` 221行、ページの URL は 225–226行。`ask.mjs` 1711–1713行が呼ぶ
- 手元の生成物で数えた: `title/search.json` の大会21のうち5大会と重ならないもの17、`data-schedule.json` の `contests` 22（21＋麻雀最強戦）、`data-profile.json` の `titles` 201人・期の名前366件で、すべて `search.json` の期にある
- 伝言と実物の食い違い: 無い（外の大会を答えている、`titles` は5大会だけでなく `title/search.json` の全大会から作っている）。伝言の3点目（表示 N の大会が `titles` に残るおそれ）は、今は `titles`・`contests` とも `title/search.json` から作るので起きない形。読み元を変えたときに起きうる、とコメントに書いた（AIC のチャットの考えは「申告」として分けて書いた）

### 手順2

- #796 にコメント: https://github.com/retroeater/mj/issues/796#issuecomment-7913088457
  - 節: 伝言の申告／Claude Code が確かめた事実／論点2点（そろえるかは #796 で決める）／回すテスト／参照（AIC-152・153、#654・#773、ask-worker.md）。末尾に Chat-Ref の行
  - 論点2の補足として、麻雀最強戦を title/ に載せたときに `contests` の URL が `/saikyo/` のまま上書きされる点を足した（`generate_ask_data_schedule.py` 137行）
- #796 の本文・状態・ラベルは変えていない（コメントの後に REST で open・ラベル2つを確かめた）
- コード・シート・docs は変えていない

## 報告

- 状態: 完了
- ブランチ: work/1221-tsc
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-TSC-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-tsc
- 確認用URL: なし
- マージ: ログと決定のみ（ログだけ）
- issue: #796（コメント https://github.com/retroeater/mj/issues/796#issuecomment-7913088457 ）
- 判断が必要なこと: なし（#796 に移した）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 35747fdf）: https://github.com/retroeater/mj-logs/tree/main/guide/35747fdf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b221798f.md

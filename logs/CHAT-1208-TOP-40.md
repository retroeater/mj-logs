# CHAT-1208-TOP-40

- 着手日時: 2026-12-08
- 対象issue: #101
- ブランチ: work/1208-top
- 着手時HEAD: 59f0c88d78

## 指示

【Claude作成】Claude Code 向け指示：トップ top/ の顔写真と ★ の注記の直し（TOP-39）を cloudflare へマージする（#101）
Chat-Ref: CHAT-1208-TOP-40
マージ: 承認済み（チャットで）。条件: (1) origin/cloudflare を取り込んだ後にテスト（`python3 -m unittest discover -s scripts/tests`）が通る (2) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が TOP-39 の変更（`assets/top.css`・`assets/top.js`・`docs/decisions/top.md`・`docs/notes/design.md`・`docs/notes/top-page.md`・`scripts/generate_top_page.py`・`scripts/tests/test_player_parts.py`・`scripts/tests/test_top_page.py`・`top/index.html`）とログ・画面・決定だけ (3) 最初の取り込みの後の `regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝その時点の origin/cloudflare）で、中身の違う生成物が `top/index.html` だけ。楽天の書影の取り直しによる差（`data/rakuten_books.json` と、書籍の面のある pro/ の個別ページ）は、同じコードどうしの比べでも出るなら除いてよい（除いたファイルと理由をログに書く）。2回目からの取り込み直しでは、下の「手順」2 のとおり (3) を省けるときがある。1つでも満たさなければマージせずに止まる
貼る時機: CHAT-1208-TOP-39 の判断待ちの後（TOP-39 と同じセッションの続きで可）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-top への push と cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1208-top を続けて使う（TOP-39 の成果物をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページの衝突は取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。
   CHAT-1208-TOP-39 のログの `## 報告` の状態が「判断待ち」であることを確かめ（違えば何もせず止まる）、その状態の末尾に ` / 続き: CHAT-1208-TOP-40` を足す。

## 目的

TOP-39（未公開のサイトのトップ top/ の誕生日・お気に入りの予定の顔写真を行の 40px の部品 `.mj-saikyo-n-avatar` にそろえ、末尾の説明文に ★ の保存の注記を置く）を cloudflare へマージする。

### 決定（2026-12-08、平野さん。TOP 系列のチャットで）

- TOP-39 を cloudflare へマージしてよい（マージの可否はほかの問いと分けて聞いた。条件は冒頭の「マージ:」の行）
- ★ の注記の文面は TOP-39 の形のまま（pro/ の文から「最近見た選手」を外した「お気に入り（★）は、この端末のブラウザにだけ保存されます（ほかの端末には引き継がれません）。」）
- 取り込み直しは5回まで。2回目からは、取り込みで入ってきたコミットが生成スクリプト・`assets/`・`style.css` に触れていなければ (1)(2) の確かめだけで push する（TOP-35・37 と同じ扱い）

### 前提（チャット側。平野さんの決定ではない）

- チャット側が TOP-39 のプレビュー（`/top/`、お気に入りに3人を入れた状態）で、誕生日とお気に入りの予定の丸が 40×40px の `mj-saikyo-n-avatar`（写真・頭の1字とも）であること、`mj-houou-suggest-photo`・`mj-top-photo` がページに残っていないこと、末尾の「お気に入りの保存」の注記の文を確かめた
- 「生成スクリプト」は `scripts/` 配下で生成に使うもの（`scripts/generate_*.py`・`scripts/lib/`・`scripts/regenerate.py` など）。入ってきたコミットの変更ファイル（`git diff --name-only <前回の取り込みの origin/cloudflare> <今回の origin/cloudflare>`）で判断し、判断と変更ファイルをログに書く。`docs/`・ログ・生成されたページ（`chore: regenerate` のコミット）だけなら (3) を省く
- 新しいトップの公開のブランチ work/1205-top との重なり（`scripts/generate_top_page.py`・`docs/notes/top-page.md` の衝突が増える）は、この指示では扱わない。公開の指示で取り込む

## 手順

1. origin/cloudflare を取り込み、マージの条件 (1)〜(3) を確かめる（確かめた一覧をログに書く）
2. `git push origin work/1208-top:cloudflare` でマージする。push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら、取り込み直して上の決定のとおり確かめ直し、もう一度 push を試す。取り込み直しは5回まで（各回の取り込んだコミットの範囲・変更ファイル・(3) をやり直したかをログに表で書く）。5回目も追いつけなければ止まる
3. 本番で確かめる（15分で反映されなければ「未確認の項目」に回す。UA に `mj-internal`）: `https://ryoei.pro/top/?v=<未使用の値>` の HTML の誕生日の行の写真が `mj-saikyo-n-avatar` で、末尾に「お気に入りの保存」の注記があること、`https://ryoei.pro/assets/top.js?v=<…>` が `mj-houou-suggest-photo` を使っていないこと。#101 にマージと確かめをコメントし、着手中を解除する。上の決定を `docs/decisions/top.md` に足す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件

- TOP-39 が判断待ちでない、または work/1208-top がすでにマージ済み
- マージの条件のどれかを満たさない（満たさなかった条件と中身を書く）
- 上の扱いで解けない衝突が出た
- 未マージの work/ ブランチ（work/1205-top を除く）が `assets/top.js` の写真の部分・`assets/top.css`・`generate_top_page.py` の誕生日の行と説明文・`test_player_parts.py` の同じ検査を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込み直しが5回を超えた
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-TOP-40.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

（作業中）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7ee18d97）: https://github.com/retroeater/mj-logs/tree/main/guide/7ee18d97

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dbc0886d.md

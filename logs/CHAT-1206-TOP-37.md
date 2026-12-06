# CHAT-1206-TOP-37

- 着手日時: 2026-12-06
- 対象issue: #101
- ブランチ: work/1206-top
- 着手時HEAD: 3419f82d2

## 指示

【Claude作成】Claude Code 向け指示：AI 検索のカードの写真の丸の直し（TOP-36）を cloudflare へマージする（#101）
Chat-Ref: CHAT-1206-TOP-37
マージ: 承認済み（チャットで）。条件: (1) origin/cloudflare を取り込んだ後にテスト（`python3 -m unittest discover -s scripts/tests`）が通る (2) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が TOP-36 の変更（`assets/top_ask.js`・`scripts/tests/test_player_parts.py`・`docs/decisions/top.md`）とログ・画面・決定だけ (3) 最初の取り込みの後の `regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝その時点の origin/cloudflare）で差分なし。楽天の書影の取り直しによる差（`data/rakuten_books.json` と、書籍の面のある pro/ の個別ページ）は、同じコードどうしの比べでも出るなら除いてよい（除いたファイルと理由をログに書く）。2回目からの取り込み直しでは、下の「手順」2 のとおり (3) を省けるときがある。1つでも満たさなければマージせずに止まる
貼る時機: CHAT-1206-TOP-36 の判断待ちの後（TOP-36 と同じセッションの続きで可）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-top への push と cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1206-top を続けて使う。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込む（rebase しない）。リモートに無ければ止まる（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページの衝突は取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。
   CHAT-1206-TOP-36 のログの `## 報告` の状態が「判断待ち」であることを確かめ（違えば何もせず止まる）、その状態の末尾に ` / 続き: CHAT-1206-TOP-37` を足す。

## 目的

TOP-36（AI 検索の答えの選手のカードの写真の丸を、行の 40px の丸〈`.mj-saikyo-n-avatar`〉にし、選手の部品の検査に `assets/top_ask.js` を入れる）を cloudflare へマージする。

### 決定（2026-12-06、平野さん。TOP 系列のチャットで）

- TOP-36 を cloudflare へマージしてよい（マージの可否はほかの問いと分けて聞いた。条件は冒頭の「マージ:」の行）
- 取り込み直しは5回まで。2回目からは、取り込みで入ってきたコミットが生成スクリプト・`assets/`・`style.css` に触れていなければ (1)(2) の確かめだけで push する（TOP-35 と同じ扱い）

### 前提（チャット側。平野さんの決定ではない）

- チャット側が TOP-36 の画面（390px 明・直す前と後、1280px 暗）を見て、写真と頭文字の丸が 40px で行の高さが変わらないことを確かめた。ブランチ名の別名 URL での実物の AI 検索は見ていない（Worker への問い合わせになるため）
- 「生成スクリプト」は `scripts/` 配下で生成に使うもの（`scripts/generate_*.py`・`scripts/lib/`・`scripts/regenerate.py` など）。入ってきたコミットの変更ファイル（`git diff --name-only <前回の取り込みの origin/cloudflare> <今回の origin/cloudflare>`）で判断し、判断と変更ファイルをログに書く。`docs/`・ログ・生成されたページ（`chore: regenerate` のコミット）だけなら (3) を省く
- docs/notes/design.md の「選手の部品」の行の「TOP の直しまでは 32px」「AI 検索のカードは TOP の直しで足す」は、AIC 系列が CHAT-1206-AIC-71 で書き直す。この指示では直さない（AIC-71 がまだ書いていなければ、#101 のマージのコメントに1行書く）

## 手順

1. origin/cloudflare を取り込み、マージの条件 (1)〜(3) を確かめる（確かめた一覧をログに書く）
2. `git push origin work/1206-top:cloudflare` でマージする。push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら、取り込み直して上の決定のとおり確かめ直し、もう一度 push を試す。取り込み直しは5回まで（各回の取り込んだコミットの範囲・変更ファイル・(3) をやり直したかをログに表で書く）。5回目も追いつけなければ止まる
3. 本番で確かめる（15分で反映されなければ「未確認の項目」に回す。UA に `mj-internal`）: `https://ryoei.pro/assets/top_ask.js?v=<未使用の値>` が `mj-saikyo-n-avatar` を使っていること。AI 検索に実際に問い合わせることはしない。#101 にマージと確かめをコメントし、着手中を解除する。上の決定を `docs/decisions/top.md` に足す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件

- TOP-36 が判断待ちでない、または work/1206-top がすでにマージ済み
- マージの条件のどれかを満たさない（満たさなかった条件と中身を書く）
- 上の扱いで解けない衝突が出た
- 未マージの work/ ブランチ（work/1205-top を除く）が `assets/top_ask.js` の `initialMark()`・`photoMark()`・`playerCard()`、`.mj-saikyo-n-avatar` の規則、`test_player_parts.py` の同じ検査を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込み直しが5回を超えた
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-TOP-37.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

（作業中）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 13391c1c）: https://github.com/retroeater/mj-logs/tree/main/guide/13391c1c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d6dfc544.md

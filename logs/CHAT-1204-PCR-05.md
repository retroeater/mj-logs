# CHAT-1204-PCR-05

- 着手日時: 2026-12-04
- 対象issue: #668
- ブランチ: work/1204-pcr
- 着手時HEAD: f401fdefd

## 指示

【Claude作成】Claude Code 向け指示：PCR-04 の続き（例外は3つで確定・注記は本文ごと渡す形で確定。取り込んで確かめ直し、マージする）
Chat-Ref: CHAT-1204-PCR-05
マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる
貼る時機: いつでも（CHAT-1204-PCR-04 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1204-pcr を続けて使う（PCR-01〜04 の変更の上に積むため）。origin/cloudflare を merge で取り込む（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。`workers/ask/test/week3.test.mjs` が衝突したら origin/cloudflare の版をそのまま採る（PCR-04 の決定）。ほかの生成物でない文書の衝突は、両方の変更が両立するもの（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1204-PCR-04 の判断待ちへの平野さんの回答を入れ、origin/cloudflare を取り込んで確かめ直し、マージする。

### 決定（2026-12-04、平野さん）
- PCR-04 の判断待ちへの回答:
  1. 走査のテストは、今は書かれたトークンだけを見る（Code の案B、今のブランチの形）。例外は3つ（`fetch-redirect-counts.yml:fetch`・`fetch-youtube.yml:fetch`・`regenerate-saikyo.yml:abema`）。既定でトークンを受け取る action（`actions/github-script`・`upsert-issue`）を数える読み方は、共通の部品 `upsert-issue` を直す後の指示で、知らせの5段（PCR-03 の決定2）と PCR-04 で当たった9つの job と一緒に入れる。PCR-03 の「知らせの5段を走査のテストの例外にする」はこれで置き換える
  2. #475 の前回の注記は、bot のコメント本文ごと job の出力で渡し、取り出しは Python のまま（今のブランチの形）
- マージは PCR-03 の「決定」のマージの条件1〜8のとおり（条件付きで承認。PCR-04 で `week3.test.mjs` を条件5の範囲から外した点も含む）。条件6の例外の一覧は上の1の3つと読む。取り込みの後のコミットで、次を取り直す:
  - 条件1（テストを全部）
  - 条件2（2本の手動実行）は、取り込みで2本のワークフロー・`check_unused_names.py`・それらが呼ぶものが変わったときだけ取り直す（変わっていなければ PCR-04 の run を使い、その旨を書く）
  - 条件4（zizmor）は、取り込みで `.github/` が変わったときだけ取り直す
  - 条件6（走査のテストが origin/cloudflare で落ち、作業ブランチで通る）
  - 条件8（レビュー）は、取り込みで新しく入った差分と PCR-04 の後の変更だけを見せる

### 前提（チャット側。平野さんの決定ではない）
- PCR-04 のログの「条件の表」のとおり、条件1〜5・7・8 は満たし、条件6は知らせの5段の扱いだけが残っていた（上の決定1で解消）
- docs（`docs/notes/github-actions.md`・`docs/decisions/security.md`）に、上の決定1・2と、後の指示に回したものの一覧（共通の部品 `commit-push`・`upsert-issue`、`fetch-redirect-counts.yml`・`fetch-youtube.yml`、`regenerate-saikyo.yml:abema`、知らせの5段、PCR-04 で当たった9つの job、既定のトークンを数える読み方）を足す
- 分けた job が本番で初めて動くのは、`update-live-channel` は翌朝の run-daily、`fetch-gsc` は 1/1 の run-monthly。チャット側が確かめる

## 手順
1. 用意: 作業ブランチを用意し、PCR-04 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1204-PCR-05` を足す。origin/cloudflare を取り込み、未マージの work/ ブランチと、変えるファイルの重なりを確かめる
2. 直す: 上の「前提」の docs を足す。テストの docstring の `簡略化:` に、後の指示に回したことを合わせる
3. 確かめてマージ: 「決定」のとおり取り直し、マージの条件をすべて満たせばマージする。#668 に、直したもの・後の指示に回したもの・マージの SHA をコメントする（本文・状態・ラベルは変えない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- PCR-03 の「止まる条件」のとおり（取り込みの衝突は上の「作業ブランチ」の行に従う。「例外の一覧に無い job・段が新しく当たる」は、上の決定1の読み方〈書かれたトークンだけ〉で当たるものに限る）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。取り直したものと使い回したもの、マージの条件1〜8の成否を表で書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PCR-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 03128b7e）: https://github.com/retroeater/mj-logs/tree/main/guide/03128b7e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/03128b7e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

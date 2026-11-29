# CHAT-1128-LVP-56

- 着手日時: 2026-11-29
- 対象issue: #362・#589
- ブランチ: work/1128-lvp-fix
- 着手時HEAD: b9efa7ac6

## 指示

【Claude作成】Claude Code 向け指示：LVP-55 の続き（llms.txt のサイトマップの行は案2。live/ の直し A〜G・H・I・J を入れてプレビューで止まる）
Chat-Ref: CHAT-1128-LVP-56
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1128-lvp-fix への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。CHAT-1128-LVP-55 の続きなので、リモートの work/1128-lvp-fix を使う（LVP-55 のログがある。マージ済みでないことを `git merge-base --is-ancestor origin/work/1128-lvp-fix origin/cloudflare` が偽であることで確かめる。真なら止まる）。origin/cloudflare を取り込んでから始める（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1128-LVP-55 は、未マージの work/1101-prp-pub（pro/ の公開、CHAT-1104-PRP-20）が llms.txt のサイトマップの行と scripts/generate_live_pages.py の build_individual の近くを変えているため、直しに入る前に止まった。平野さんが案2を選んだので、LVP-55 の指示（docs/logs/CHAT-1128-LVP-55.md の「指示」欄、作業ブランチにある）の「決定」「前提」「手順」1〜3 をそのまま行う。この指示に書いたことが LVP-55 の指示と食い違えば、この指示を正とする。

### 決定（2026-11-29、平野さん）
- LVP-55 のログの案2: この指示で llms.txt のサイトマップの行に sitemap-live.xml を足す（決定 A の 4-2 の前半を含め、A をすべて入れる）。work/1101-prp-pub を後でマージするときに、その行の衝突を「両方の追記を残す」形で解く
- LVP-55 の指示の決定（2026-11-28、A〜G・H・I・J、#589 を閉じる、AI コンシェルジュのデータの範囲を起票、5-7 は扱わない、「告知の後でよい」は直さない）はそのまま

### 前提（チャット側。平野さんの決定ではない）
- work/1101-prp-pub はこの指示で変えない（取り込まない・リベースしない・コメントしない）。衝突を解くのは、pro/ の公開の指示（PRP 系列）のマージのときにその指示の側で行う
- build_individual は、H の直しに要る範囲だけ変え、work/1101-prp-pub が変えた行（写真カードの行き先）に触れないようにする。衝突しうる行を、ログの `## 経過` に書く（後で pro/ の公開の指示を作るときの材料にする）
- LVP-55 の止まる条件の「未マージの work/ ブランチが…同じ箇所を変えている」は、work/1101-prp-pub の llms.txt のサイトマップの行と build_individual の近くに限り、この指示では止まる理由にしない。ほかのブランチ・ほかの箇所は LVP-55 の止まる条件のまま

## 手順
1. LVP-55 の指示の手順1（A〜G・H・I・J を直し、再生成・テスト・docs）を行う
2. LVP-55 の指示の手順2（プレビューでの確かめ、確認用URL）を行う。あわせて、work/1101-prp-pub と衝突しうる行（llms.txt・build_individual）を `## 経過` に書く
3. LVP-55 の指示の手順3（#589 を閉じる、AI コンシェルジュのデータの範囲の起票、#362 へのコメント）を行う

## 止まる条件
- LVP-55 の指示の止まる条件（上の前提の例外を除く）

## 完了条件
- プレビューの確かめが済んだら、判断待ちで止まる（マージしない）。マージは平野さんがプレビューを見た後に、別の指示で出す
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1128-LVP-56.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4f43e7bd）: https://github.com/retroeater/mj-logs/tree/main/guide/4f43e7bd

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6591c16c.md

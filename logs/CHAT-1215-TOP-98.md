# CHAT-1215-TOP-98

- 着手日時: 2026-12-15
- 対象issue: #275
- ブランチ: work/1215-top
- 着手時HEAD: b90cda88e0

## 指示

【Claude作成】Claude Code 向け指示：#275 RSS（CHAT-1215-TOP-96）に /feed.xml の noindex を足し、work/1215-top を cloudflare へマージする
Chat-Ref: CHAT-1215-TOP-98
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1215-TOP-96 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-top の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1215-top を続けて使う（CHAT-1215-TOP-96 の成果物を直してマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1215-TOP-96 の RSS（/feed.xml）に検索結果に出さない指定を足し、本番に入れる。ほかの変更は足さない。

### 決定（2026-12-15、平野さん）
- CHAT-1215-TOP-96 の報告の「判断が必要なこと」を次のとおりにする:
  - URL の無い行は載せ、行き先をトップにする（今のまま）
  - ID の無い手書きの行はフィードに載せない（フィードに流したい知らせには ID を書く運用）
  - サイトマップ・llms.txt・navbar・static-generation.md「ページの一覧」には載せない
  - 本番の /feed.xml に `X-Robots-Tag: noindex` を付ける（予定の .ics と同じ扱い）。この指示で直す
  - レビュー2回目の要修正（ID の孤立サロゲート）は直さない（JSON の書き出しが先に落ち、今の経路に届かない）
  - レビュー1回目の提案3件（コミットの件名・URL の空白と日本語・古い項目の題の直しで updated が変わらない）は直さない
  - フィードの題は「ryoei.pro の更新情報」、項目は題・リンク・日時・種類だけ（今のまま）
- noindex を足したうえで、work/1215-top を cloudflare へマージする（単独の問いで承認。条件は下の止まる条件）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: noindex は `_headers` の `/feed.xml` の規則に1行足す形を想定する。.ics の付け方（`_headers` の該当の規則）に合わせ、実物に合わせて変えてよい
- docs/notes/updates-feed.md（と、あれば docs/notes/cloudflare.md の _headers の説明）に noindex を書き足す
- 未マージの work/ ブランチとの重なりは、手順2で確かめる（2026-12-15 午後の TOP-96 の前提の時点では無かった）

## 手順
1. CHAT-1215-TOP-96 のログの `## 報告` の状態を「判断待ち / 続き: CHAT-1215-TOP-98」に直し、「判断が必要なこと」の各項目の末尾に上の決定の回答を「（回答: …）」で書く（ほかの欄は変えない）
2. `git branch -r --no-merged origin/cloudflare` の各ブランチと、この作業ブランチの差分のファイルの重なりを確かめる（止まる条件のとおり）。origin/cloudflare を merge で取り込む。`_headers` に /feed.xml の `X-Robots-Tag: noindex` を足し、文書を直す。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。トップのページを再生成し（ページ名は `python3 scripts/regenerate.py --list` で確かめる）、差分がシートの変化による行だけか確かめる。差分のレビューを CLAUDE.md「判断・作業の原則」のとおり行う（対象は noindex の直しと取り込みの結果）
3. プレビューで /feed.xml のレスポンスヘッダーに `Content-Type: application/atom+xml; charset=utf-8` と `X-Robots-Tag: noindex` の両方があり、トップの `<head>` に link rel が1つあることを確かめる。CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージし、check-runs（Workers Builds）を確かめる。#275 にマージしたことをコメントで書く（閉じない。マージ後の最初の朝の運行で feed.xml のコミットを確かめてから閉じる）

## 止まる条件
- work/1215-top がリモートに無い、または TOP-96 の報告のコミットが作業ブランチに無い
- 未マージの work/ ブランチが、この作業ブランチの差分のファイルの同じ行・関数・節を変えている（同じファイルの別の箇所なら止まらずログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突〈生成物〉はそれに従う）
- 差分のレビューに要修正が残る（往復は CLAUDE.md のとおり2回まで）
- テストが1件でも落ちる
- 再生成の差分に、シートの変化で説明できない行がある
- プレビューの /feed.xml のヘッダーに Content-Type と noindex のどちらかが無い
- noindex のほかにコード（assets/・scripts/ の .py・.js・ワークフロー）を直す必要が出た（直さずに止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-TOP-98.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3fb30085）: https://github.com/retroeater/mj-logs/tree/main/guide/3fb30085

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3fb30085.md

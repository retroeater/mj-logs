# CHAT-1223-YKW-02

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-ykw-morning
- 着手時HEAD: 4c924aef30

## 指示

【Claude作成】Claude Code 向け指示：朝の報告に「続きの無い判断待ち」と「指示の週の集計」を足し、指示文の送る前の確認をスクリプトにする（判断待ちで止まる）

Chat-Ref: CHAT-1223-YKW-02

マージ: 判断待ちで止まる

貼る時機: いつでも（CHAT-1223-YKW-01 とは別のセッションに貼る。並行してよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-ykw-morning を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-ykw-morning の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-ykw-morning を使う（YKW-01 と並行するため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。識別子 YKW は CHAT-1223-YKW-01 が同じチャットから出ているので、重複として止まらない。

## 目的
平野さんの答えを待っている件を1か所で見えるようにし、マージの規則の変更（CHAT-1223-YKW-01）の効果を数で比べ、指示文の誤りで止まる件を減らす。

### 決定（2026-12-22、平野さん）
- 続きの無い判断待ちを全系列から拾い、`morning.md` に並べる（改善案12）
- 指示の本数・判断待ちの割合・マージだけの本数を、自動で毎週数える（改善案20）
- 指示文を送る前の確認（issue の開閉・識別子の重複・必須の行）をスクリプトにする（改善案11）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が cloudflare の 183fb842 で読んだもの:
  - `scripts/morning_report.py` の `render()` が節を並べ、`unreported_logs()` が mj-logs に写したログを読む。節は12まである
  - `scripts/cleanup_logs.py` に、報告の読み取り（`parse_report()`・`status_head()`・`continuation_of()`）と判断待ちの判定（`judge()`）がある。写さずに使えるかを見てほしい
- 判断待ちの節の案: 状態が「判断待ち」で続きの無いログを、系列ごとに Chat-Ref・題・「判断が必要なこと」の1行目・公開ログの URL で出す。平野さんが読むので、長い行は切る。12/22 時点で 12/15 以降のログに3本あった（CHAT-1221-EKS-15・CHAT-1221-TOP-116・CHAT-1222-SRV-93）
- 集計の案: 直近7日と、その前の7日を並べる。完了のログは7日で消えるので、後から数え直せない。消える前の値を控える形が要る（控えの置き場は、11節・12節の `actions/*-seen.json` と同じ形が候補）。「マージだけ」は、判断待ちのログの続きの指示の題で見分ける案（正確でなくてよい。数え方をログに書く）
  - **比べる基準が消えるので、今あるログから 12/15〜12/21 の値を最初の控えとして入れる**。チャット側の数えは、12/15〜12/22 で指示310本・判断待ち127本・続きが主にマージ約50本・「承認済み」で判断待ち40本
- 送る前の確認の案: `scripts/` に、指示文の .md を1つ受け取って読むだけのスクリプトを足す。見るのは、雛形の必須の行、最後の確認文、同じ Chat-Ref のログの有無、手順・決定に出る issue の state（閉じていれば警告）、メールアドレス・シートの ID の形。結果は「止める」と「警告」に分ける。チャットのセッションは mj を読み取りで取得し、`gh api`（REST）が使える
- 形・関数名・置き場は Code が選んでよい

## 手順
1. 同じ目的の issue と未マージの work/ ブランチを確かめる（関係: #790・#700 は別の論点）。上の3つの作り方を実物で決め、理由をログに書く
2. 3つを実装し、それぞれ検査を1本以上足す。今あるログで `morning.md` を手元に作り、足した節の全文をログに貼る。送る前の確認は、CHAT-1221-SNU-26 の指示欄（閉じた issue への指示で止まった例）と、完了した指示1本で試し、結果をログに貼る
3. 使い方を、該当の docs/notes に1か所だけ書く。自己レビューと check-assets を通してから止まる

## 止まる条件
- 新しいワークフロー・Secret・依存が要ると分かった
- 控えを置くのに、mj-logs のワークフロー（`sync-from-mj.yml`）を変える必要がある（変えずに、要る変更を報告に書く）
- 未マージの work/ ブランチが `scripts/morning_report.py`・`scripts/cleanup_logs.py` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。#277）
- CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md を変える必要が出た（YKW-01 が変えている。変えずに報告に書く）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-YKW-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4c924aef）: https://github.com/retroeater/mj-logs/tree/main/guide/4c924aef

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md

# CHAT-1221-SNR-09

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-survey
- 着手時HEAD: 36bbe5330f

## 指示

【Claude作成】Claude Code 向け指示：X の数値を性別・入会期・所属で分けたときの数字を出し、X の規約で数値の履歴を持てるかを調べる（調査だけ。X API は呼ばない）

Chat-Ref: CHAT-1221-SNR-09

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも（CHAT-1221-SNR-08 とは別のセッションで並行してよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-survey の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-snr-survey を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手「SNS」ページ（#792）で、区分ごとのランキングと、長い期間の増加のランキングを載せるかを決める材料を出す。コード・ワークフロー・生成物は変えない。

### 決定（2026-12-21、平野さん）
- 区分ごとのランキング（性別ごと・入会期ごと・本部と支部ごと）は、載せる方向で、実際の数字を見てから決める
- 3か月・1年の増加のランキングを載せる。そのために数値の履歴を持つ方向で検討する（2026-12-19 の「前回の値だけを持つ」〈docs/decisions/sns.md の CHAT-1219-SNR-02 の節〉の見直しの候補。この指示では置き換えない）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: X API は呼ばない（理由: 費用。数字は今ある【5】X数値〈2026-12-21 の取得〉で足りる）。区分ごとの数字は、氏名と結びつく属性の一覧にならないよう、名前を出さずに数だけで書く
- 区分の値（所属・入会期・性別）は、`scripts/generate_pro_pages.py` の絞り込み（`FACETS`、118行目。所属・入会期・性別があり、支部・入会期は名簿から読む〈8行目・76行目のコメント〉）と同じ読み方で取れる見込み（要確認）
- X の規約の既存の調べは CHAT-1219-SNR-01 のログの経過の「(d) 規約」と、docs/decisions/sns.md の CHAT-1219-SNR-02 の節の「X の履歴」の行にある

## 手順
1. 確かめ
   - #792 の state を REST で引く。【5】X数値を読み、取得日・状態ごとの件数（名前は不要）をログに書く。CHAT-1221-SNR-08 が先に取り直していたら、どちらの日の値を使ったかを書く
   - 区分の値の読み方を `scripts/generate_pro_pages.py` の実物で確かめる。読めない区分はその区分だけ外して進める
2. 区分ごとの数字（性別・入会期・所属〈本部と支部〉）
   - 区分の値ごとに表で書く: X が取得済みの人数、フォロワー数の上位5人の値（名前は書かない）、中央値、全体のフォロワー数の上位50位に入る人数
   - 入会期は人数が少ない期が多い見込みなので、期ごとの表に加えて、1期あたりの取得済みの人数の分布（5人未満の期の数など）を書く
   - 区分ごとに上位を出すと、全体の上位50位と顔ぶれがどれだけ変わるか（全体の上位50位に1人も入らない区分の値の数）を書く
3. X の規約で数値の履歴を持てるか
   - X の Developer Agreement・Developer Policy（Content compliance・データの保存・削除の義務・Restricted uses の「tracking」「Individual profiling」）を読み、月ごとの数値を13か月分持ち、3か月・1年の増加を出すことが許されるかを、条文の場所と原文（短く）を添えて書く。決まらない点は「条文からは決まらない」と書く
   - 持つ場合の形の案（置き場・持つ期間・消えた・非公開になったアカウントの過去の値の扱い）を2〜3案、得・損を添えて書く。推奨を1つ
   - 平野さんに伺うことを「判断が必要なこと」に書く。#792 に、ログの `## 経過` の2と3の節を指してコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- #792 が閉じている、または他のセッションの着手中のコメントがある
- 【5】X数値が読めない（シートが無い・見出しが違う）
- X の文書が取得できない（3だけ外して2を進め、取得できなかったページと理由を報告に書く）
- コード・ワークフロー・生成物を変える必要が出た（変えずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b179dd8e）: https://github.com/retroeater/mj-logs/tree/main/guide/b179dd8e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/559e40eb.md

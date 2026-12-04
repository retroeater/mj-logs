# CHAT-1204-PRP-61

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: aaf2a0ddc（origin/cloudflare は 15件先）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の個別ページのカレンダー・VS・☆のアイコンを、名前の右から X・YouTube の行の右端へ移す（プレビューで止まる） Chat-Ref: CHAT-1204-PRP-61 マージ: 判断待ちで止まる 貼る時機: いつでも（CHAT-1204-PRP-60 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、作業ブランチ work/1204-prp への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を続けて使う（CHAT-1204-PRP-60 の続き。リモートにあり未マージのはず）。リモートに無い、またはマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら止まる。origin/cloudflare が先に進んでいれば取り込んでから始める。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1204-PRP-60 で名前の面の右上にカレンダー・VS・☆を並べた結果、名前の右を 120px 空けたため、5字以上の名前が途中で折り返す（例「二階堂亜 / 樹」）。名前をどの長さでも1行に収める。pro/ は未公開のまま。
決定（2026-12-04、平野さん）

* カレンダー・VS・☆の3つのアイコンは、名前の右上ではなく、X・YouTube などの SNS のアイコンの行の右端に置く。名前の行には何も置かず、名前の右の余白（120px）は外す（2026-12-03 の「名前の面の右上〈☆の隣〉」を置き換え）
* SNS のアイコンの無い選手も、同じ行の右端に3つを置く（行は3つのアイコンだけになる）

前提（チャット側。平野さんの決定ではない）

* 並びはカレンダー・VS・☆（PRP-60 の仮置きのまま）。押せる大きさは 44px 以上。SNS のアイコンと3つのアイコンの間は、左右に分かれて見える形（左詰めと右詰め）
* 名前の文字の大きさは変えない。7字の名前でも 390px で1行に収まるかを確かめ、収まらない選手がいれば数と最長の字数をログに書く（名前を小さくはしない。報告だけ）
* 決定の記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-61）の節を足し、置き換えの印を付ける。`docs/notes/pro-pages.md` も直す。前のログ `docs/logs/CHAT-1204-PRP-60.md` の `## 報告` の状態の末尾に `/ 続き: CHAT-1204-PRP-61` を足す

手順

1. 個別ページの名前の面で、3つのアイコンを SNS のアイコンの行の右端へ移し、名前の右の余白を外す。SNS のアイコンの無い選手の行も作る。テストを直す・足す
2. 確かめ: テストを全部回す。作業ブランチの ref で pro/ を作り直し、pro/ 以外の生成物が変わらないことを確かめる。プレビューを headless Chrome で、390px と PC の幅・明るい配色と暗い配色で、個別ページ（名前が5字以上の選手・3字の選手・SNS のアイコンの無い選手）をスクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-61/` に置く（選手の名前と属性を結び付けた一覧はログに書かない）

止まる条件

* 既存のテストが落ちる（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）
* pro/ 以外の公開中のページの生成物に差が出た
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（cloudflare へは入れない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-61.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-61.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c1d708a6）: https://github.com/retroeater/mj-logs/tree/main/guide/c1d708a6

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

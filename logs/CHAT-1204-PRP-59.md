# CHAT-1204-PRP-59

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: 6dd91f05f（origin/cloudflare 70cb1e085）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の書籍の面の直し（work/1204-prp）を cloudflare にマージする Chat-Ref: CHAT-1204-PRP-59 マージ: 承認済み（条件: 落ちるテストが `workers/ask/test/week3.test.mjs:111` の1件だけで、ほかのテスト〈CLAUDE.md の Python・Node すべて〉が通り、pro/ と `data/` 以外の公開中のページの生成物が変わらないこと） 貼る時機: いつでも（CHAT-1204-PRP-58 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、作業ブランチ work/1204-prp への push と cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を続けて使う（CHAT-1204-PRP-58 の続き。リモートにあり未マージのはず）。リモートに無い、またはマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら止まる。origin/cloudflare が先に進んでいれば取り込んでから始める。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1204-PRP-58 で仕上げた書籍の面の直し（「表示」N の行を外す・「、」で分ける・「別名」で直す・隠れた行で止める・ISBN の13桁の検査）を、12/7（月）の週次の楽天の取り直しより前に本番へ入れる。pro/ は未公開のまま。
決定（2026-12-04、平野さん）

* `workers/ask/test/week3.test.mjs:111`（WRC-R の最新の期をテストは 7、データは 8。12/3 の作り直し e7410ae9d の後から cloudflare でも落ちる）の失敗を置いたまま、この直しをマージしてよい。テストの直しは AI 検索の系列（AIC）に伝言で頼む（このマージでは直さない）

前提（チャット側。平野さんの決定ではない）

* 書籍の面の実装は PRP-58 で条件を満たした（当たらない値 0、Python のテストは通る、pro/ 以外の生成物の差 0）。この指示ではコードを変えない（cloudflare の取り込みで要る直しだけ）

手順

1. origin/cloudflare が先に進んでいれば取り込み、テストを全部回して、落ちるのが上の1件だけであることを確かめる。前のログ `docs/logs/CHAT-1204-PRP-58.md` の `## 報告` の状態の末尾に `/ 続き: CHAT-1204-PRP-59` を足す
2. cloudflare へマージし、マージの push で動く作り直しが success か、pro/ の書籍の面の出る選手の数（数だけ）が PRP-58 と同じかを確かめる

止まる条件

* 上の1件のほかにテストが落ちる
* pro/ と `data/` のほかの公開中のページの生成物に差が出た
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（未確認の項目に、12/7 の週次の楽天の取り直しで「表示」の列と ISBN の検査が動くかを書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-59.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。同じ Chat-Ref のコミットなし。origin/work/1204-prp は 6dd91f05f で未マージ。#641 は open
- 取り込み: origin/cloudflare（70cb1e085）が2件進んでいた（TRP のログ・AI 検索のデータの作り直し）。merge で衝突なし（70cf86b70）。コードは変えていない
- テスト（取り込み後）: Python 2,605 件 OK。Node は pros-redirect 8・scheduler 47 が pass、ask は 243 件中 1 件 fail。落ちたのは `workers/ask/test/week3.test.mjs:111`（「データに無い期: 5大会とも最新の期はデータから取り…」）だけで、決定のとおり置いたまま進めた
- `docs/logs/CHAT-1204-PRP-58.md` の状態に「 / 続き: CHAT-1204-PRP-59」を足した

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-59.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fa2dd83e）: https://github.com/retroeater/mj-logs/tree/main/guide/fa2dd83e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/26f41230.md

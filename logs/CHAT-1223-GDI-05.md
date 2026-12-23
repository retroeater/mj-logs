# CHAT-1223-GDI-05

- 着手日時: 2026-12-23
- 対象issue: #492
- ブランチ: work/1223-gdi-reviews
- 着手時HEAD: c2ac3526

## 指示

【Claude作成】Claude Code 向け指示：docs/decisions/operations.md から、振り返り・申送りの記録だけの節を別ファイルへ移す

Chat-Ref: CHAT-1223-GDI-05

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi-reviews を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi-reviews の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-gdi-reviews を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

ガイド文書の棚卸しの改善案（#492）の案8。docs/decisions/operations.md に平野さんの決定と振り返りの長い記録が混ざっていて、決定を探しにくい。振り返り・申送りの記録だけの節を別のファイルへ移す。

### 決定（2026-12-23、平野さん）

- 振り返り・申送りの記録だけの節を、文面を変えずに新しいファイルへ移す。決定が混ざる節は動かさない。今後の振り返りの記録も新しいファイルに書く
- 移す前後で全文が一致し（1行も失われない）、テストと検査がすべて通れば、そのまま cloudflare へマージしてよい（ほかの問いと分けて単独で伺った。移す節の一覧を見てから決める案は採らない）

### 前提（チャット側。平野さんの決定ではない）

- 実物は 2026-12-23 09:40 ごろの origin/cloudflare（25ab4cbbf）で読んだ。operations.md は 582 節・約 828 KB。見出しは `## YYYY-MM-DD（Chat-Ref）` の1段だけで、同じ見出しは無い
- チャット側の判断: 新しいファイルは `docs/decisions/operations-reviews.md`
- 量の見込み（語で数えた目安）: 節の大半が振り返り・申送りの記録の節は 95 節（約 326 KB）。そのうち、平野さんの決定を示す語が無いものは 67 節（約 187 KB）。残りの 28 節には、「平野さんの決定」という語が振り返りの文中に出るだけのものと、本当に決定が入っているものの両方がある。語だけでは分けられないので、Code が節を読んで決める
- 移す節の基準（次をすべて満たす。迷う節は移さない）:
  - 節の中身が、振り返り・レビュー・申送りの記録（経過・知見の表・約束・約束の照合・指示ごとの結果）だけ
  - 平野さんの決定・回答が1つも無い。「決定（平野さん）」の項目がある節、「作業中の回答」に「なし」以外がある節は移さない。例: 「2026-12-18（CHAT-1218-PCR-13）」と「2026-12-08（CHAT-1208-FLT-19）」は、決定の項目があるので移さない。「振り返り・申送りを指示した」だけの項目でも移さない
  - 「チャット側の判断」「チャット側の前提」で、今も効く決まり・方針を書いた項目が無い
  - 「→ 置き換え」「→ 取り下げ」「→ 見送り」の注記が付いた項目が無い（決定として扱われている印）
- 移した節を「operations.md の〜の節」と指す文は、記録・メモリー・プロジェクトの文書に多く残る。文面は直さず、両方のファイルの先頭の1行で行き先が分かるようにする
- operations.md の節を見出しで指している参照は、docs/logs を除くと 6 か所（docs/decisions/features.md・houou.md・top.md、docs/notes/ask-worker.md・branch-operations.md・handover-archive-2026.md）。どの節も移さない見込みだが、移したら参照を直す。docs/decisions/ と handover-archive-2026.md の参照は `scripts/tests/test_doc_references.py` が見ないので、検索で確かめる
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 決定と振り返りの記録が同じファイルに混ざり、決定を探しにくい | ガイド文（書く先を1行直す） | 振り返りの記録かどうかは語では決めきれず、検査に落とせない（上の量の見込みのとおり）。規則は増えず、書く先が変わるだけ |

## 手順

1. 上の基準で operations.md の節を分け、当たる節を、文面を変えずに日付の順のまま `docs/decisions/operations-reviews.md` へ移す。分け方は語で候補を絞ってよいが、移す節は1つずつ中身を読んで決める。一度きりのスクリプトを使うときは、コミットせずにログの経過に写す。移した節の見出しの一覧（全件）と、候補に挙がったが移さなかった節の見出しと理由（全件、理由は語1つでよい）をログに書く。
2. 書く先と案内を直す。
   - docs/notes/chat-routines.md「申送り」の振り返りの記録の行と、docs/decisions/README.md「書き方」の振り返りの行の書く先を operations-reviews.md に替える。決定が出た振り返りでは、決定を operations.md などの分野のファイルに、記録を operations-reviews.md に分けて書く、と読める文にする（量の上限は変えない）
   - docs/decisions/README.md「分野の一覧」に operations-reviews.md の行を足す
   - operations.md と operations-reviews.md の先頭に、互いを指す1行を置く（例: 「振り返り・申送りの記録だけの節は operations-reviews.md へ移した。ここに見出しが無ければそちらを見る」）
   - ほかに、振り返りの記録の書く先として operations.md を挙げている文を CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・`.claude/rules/` で検索し（docs/notes/handover-archive-2026.md は除く）、あれば直す
3. 全文の一致を機械で確かめる。移す前の operations.md と、移した後の2ファイルを `## ` の見出しで節に分け、(a) 節の集まりが過不足なく同じ (b) どの節も1文字も違わない (c) 同じ節が両方に無い (d) どちらのファイルも節の順番が元の順番どおり、の4点を見る（先頭の案内と、この指示の決定の節は除く）。結果と、2ファイルの前後のバイト数・節の数をログに書く。その後、決定を operations.md に記録し（CHAT-1223-GDI-01 の節の案8に「→ 済」の注記）、テストの全件と作業ブランチの check-assets を通してマージする。マージの直前に cloudflare を取り込んだら、上の4点を取り込んだ後の版でもう一度確かめる。マージの後、#492 に案8の結果をコメントする（閉じない）。

## 止まる条件

- 前提が食い違う、#492 に、作業中の着手中コメントがある（CHAT-1223-GDI-01〜04 のものを除く）
- 全文の一致の4点のうち1つでも満たさない
- 移す節が 40 節より少ない、または 95 節より多い（基準の読み方がチャット側とずれている見込みなので、一覧を書いて止まる）
- origin/cloudflare との差分が次の範囲を出る: docs/decisions/operations.md、docs/decisions/operations-reviews.md、docs/decisions/README.md、docs/notes/chat-routines.md（書く先の行）、手順2の検索と参照の直しで見つけた行、docs/logs/。範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しは「マージ:」の行のとおり進める
- 書く先のほかに、規則を足す・変える必要が出た
- テストが1件でも落ちる、または check-assets が success にならない（この変更と無関係な失敗なら、原因を報告に書いて止まる）
- 未マージの work/ ブランチが、移す節の中身を変えている（その節だけ移さずに進め、報告に書く。末尾への追記だけなら止まらない）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。cloudflare 側で operations.md に足された節は、振り返りの記録でもそのまま operations.md に残す。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c2ac3526.md

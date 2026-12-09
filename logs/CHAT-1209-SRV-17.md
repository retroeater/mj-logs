# CHAT-1209-SRV-17

- 着手日時: 2026-12-09
- 対象issue: なし（ドキュメントのみ）
- ブランチ: work/1209-srv
- 着手時HEAD: 28be5d05e3

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1209-SRV-16 の続き（AIC の一文を chat-side-operations.md へ統合して衝突を解く・コントラストの基準の表を design.md に置き handover の節を消す・決定の記録）
Chat-Ref: CHAT-1209-SRV-17
マージ: 判断待ちで止まる（ガイド文書の規則を変える・足す指示のため。平野さんが差分の要点を見てから、マージの指示を別に出す）
作業ブランチ: クラウドセッションで実行する。未マージの work/1209-srv を続けて使う（CHAT-1209-SRV-16 の判断待ちの直しに続けるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。work/1209-srv に ea12ca14ad（CHAT-1209-SRV-16 の直し）が含まれていなければ止まる。

## 目的

CHAT-1209-SRV-16 の「判断が必要なこと」の3件に平野さんが答えたので、その答えのとおりに直しを足す。コード・生成物・テスト・hook・ワークフローは変えない。

### 決定（2026-12-09、平野さん）

- AIC が docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「平野さんに選択肢を出す前: …」の行の末尾に足した一文（選択肢がコードやデータの作りに依るときは担当の文書でも確かめ、無ければ「（要確認）」と添える。CHAT-1209-AIC-121 で cloudflare にマージ済み）は、SRV が docs/notes/chat-side-operations.md に統合し、chat-routines.md の行は丸ごと消す（案A。SRV-16 を先にマージして AIC に移させる案B・chat-routines.md に独立の行として残す案C は採らない。「選択肢を出す前」の規則を毎回読む文書の1か所にそろえるため）
- コントラストの基準（CHAT-1209-SRV-02 の D8）は、実物に合わせて段に分けて書き直す（案A）: 本文と灰色の字は 7:1。色の付いた字・ピル・ラベル・濃色のページは 4.5:1。大きい文字は 3:1。フォーカスの枠と操作に要る境界は 3:1、装飾の線は対象外。表は docs/notes/design.md に置き、docs/handover.md 4章「表の色とアクセシビリティ」の節は消す（D8 の「面の上は 7:1」を置き換える。D8 のまま合わない色を直す案B・表を入れず handover の節を残す案C は採らない）
- `.claude/hooks/mj-git-guard.py` の `gh-pages` への push の判定は、平野さんが gh-pages ブランチを削除した後に、判定ごと外す（hook・`scripts/tests/test_git_guard.py`・docs/notes/skills.md の表の行。案A。理由の文言だけ直して残す案B・そのままの案C は採らない）。外すのは別の指示で、この指示では変えない

### 前提（チャット側。平野さんの決定ではない）

- 統合の文面の案（chat-side-operations.md「平野さんの判断とマージの許可」の、SRV-16 で書き換えた「平野さんに選択肢を出す前に…」の行の末尾に一句足す。実物に合わせて変えてよい）: 「選択肢がコードやデータの作りに依るときは、担当の docs/notes/ の文書でも確かめ、無ければ「（要確認）」と添える（事例は handover-archive-2026.md）」。同じ文書の「平野さんに判断を求める前提…は、先に Claude Code に照合させるか「未確認」と明記する」の行と重なるなら、どちらかに寄せて重複を消してよい（処理を報告に書く）
- chat-side-operations.md は上限のある文書。足す前と後のバイト数を測り、`check-assets.yml` の純増の検知のしきい値を超えるなら、超えた分と同じ量を docs/notes/ の各文書へ移す（同文書の冒頭の規則）
- コントラストの表は docs/notes/design.md「2. 色」に置く。各段の値は `style.css` の実物で確かめ、段に当てはまらない色があれば直さずに報告する（色は変えない）。今ある「表の文字」「濃色のコントラスト」の行と重なる記述は、表へ寄せて重複を消してよい。handover.md 4章の節を消す前に、節を指している箇所（`grep -rn "表の色とアクセシビリティ"`）を design.md の表へ付け替える
- docs/decisions/site-review.md の CHAT-1209-SRV-02 の節の D8 の行の末尾に「→ 置き換え: 2026-12-09（CHAT-1209-SRV-17）」を足す（ほかの置き換えの行と同じ形）

## 手順

1. 未マージの work/1209-srv を用意し、origin/cloudflare を取り込む。docs/notes/chat-routines.md「平野さんに選択肢を出す前: …」の行の衝突は、行ごと消す形で解く（AIC の一文は手順2で chat-side-operations.md へ移す）。ほかの文書の衝突で両方の変更が両立するもの（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）。
2. 直す: (1) chat-side-operations.md に AIC の一文を統合する (2) design.md にコントラストの表を置き、handover.md 4章「表の色とアクセシビリティ」の節を消して参照を付け替える (3) docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-17）` の節で「決定」を書き、D8 の行に置き換えの印を足す。docs/logs/CHAT-1209-SRV-16.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1209-SRV-17` を足す（`## 指示` 欄は変えない）。`python3 -m unittest discover -s scripts/tests` を回す。
3. `## 報告` の「判断が必要なこと」に、直した箇所の前と後の文面（全文）、コントラストの表の全文、上限のある文書（CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md）のバイト数の前後、SRV-16 と合わせた差分の全体（`git diff origin/cloudflare...HEAD --stat`）を書く。マージせずに止まる。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1209-srv がリモートに無い、または ea12ca14ad を含まない
- 取り込みで、上の手順1で解き方を決めていない衝突が出た
- 統合する一文・コントラストの表が、docs/decisions の既決と食い違い、どちらが正か判断が要る（足さずに報告）。同じ趣旨の行があるだけなら、置き換え・拡張してよい（処理を報告に書く）
- 範囲の外（スクリプト・hook・ワークフロー・テスト・公開対象のファイル）の食い違いは直さずに報告に書く。範囲の内（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/new-page-checklist.md・docs/logs/_template.md・docs/decisions/・docs/logs/）の直しは進めてよい
- 未マージの work/ ブランチ（work/1209-srv のほか）が、変える文書の同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- テストが落ちる

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（マージしない。ログと決定の扱いは docs/notes/branch-operations.md「マージするとき」に従う）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。origin/work/1209-srv（28be5d05e3）はリモートにあり ea12ca14ad を含む。同じ Chat-Ref のコミットなし。雛形の行の欠けなし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2788820a）: https://github.com/retroeater/mj-logs/tree/main/guide/2788820a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md

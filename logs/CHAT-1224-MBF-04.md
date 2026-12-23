# CHAT-1224-MBF-04

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1223-mbf-back
- 着手時HEAD: 934b7821c3

## 指示

【Claude作成】Claude Code 向け指示：連盟プロの絞り込みを「戻る」で閉じる直し（CHAT-1223-MBF-02）を cloudflare へマージする
Chat-Ref: CHAT-1224-MBF-04
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-mbf-back を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-mbf-back への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1223-mbf-back を続けて使う（CHAT-1223-MBF-02 の直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
連盟プロのトップの絞り込みで、「戻る」を押すと開いたシートだけが閉じる直しを本番に入れる。CHAT-1223-MBF-02 が止まった後に、ページが圧縮版の JS（`*.min.js`）を読む形に変わったので、「マージ可」の1行でなく、圧縮版の作り直しを含むこの指示にする。
決定（2026-12-24、平野さん）

* CHAT-1223-MBF-02 の直しを iPhone のプレビューで試して OK（左端からのスワイプと Safari の戻るボタンの両方で、シートだけが閉じた）。cloudflare へマージする
* ほかの2つの実機の確かめも OK: 佐々木寿人の個人成績の「通算」のグラフの左上が「+1729.9」と読める（CHAT-1223-EKS-21 の直し）／成績詳細のいちばん上の行の着順「23214」が1行に収まっている（CHAT-1223-EKS-19 の一覧の B）

前提（チャット側。平野さんの決定ではない）

* 平野さんの答えは、チャット側が示した選択肢を選んだもの。1つずつの操作（A1 を選んで戻る、✕ で閉じて戻る）の結果は、個別には聞いていない。機械の確かめは CHAT-1223-MBF-02 の表にある
* チャット側の判断: 成績詳細の着順（EKS-19 の B）は、実機で折れていないので直さない
* チャット側が 2026-12-24 に試しに合わせてみると、docs/decisions/site-review.md だけが衝突し、assets/pro.js は自動で合わさった

手順

1. cloudflare を取り込み、`python3 scripts/build_js_min.py` で圧縮版を作り直す
2. ページが読む圧縮版で、CHAT-1223-MBF-02 の動きの確かめの表を Chromium（360px）と WebKit（390px）でもう一度流し、前の結果と並べる。cloudflare 側で新しく入った動き（見出しの並べ替え・「先頭へ戻る」のボタン・検索欄）と、シートの開閉・「戻る」を組み合わせても食い違わないことを確かめる
3. 記録を直す: 前のログ（docs/logs/CHAT-1223-MBF-02.md）の `## 報告` の状態の末尾に「 / 続き: CHAT-1224-MBF-04」を足し、上の決定を docs/decisions に書く。マージする

止まる条件

* 差分が、assets/pro.js・assets/pro.min.js・検査・docs の外に出る（圧縮版を読む仕組みで HTML の版の印が変わるなら、それだけは範囲に入れてよい）
* 表の動きのどれかが、CHAT-1223-MBF-02 の結果と変わる
* 圧縮版の作り直しで、pro.min.js のほかのファイルの中身が変わる
* 未マージの work/ ブランチが、assets/pro.js の同じ関数・同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「確認用URL」に、本番の `/pro/` で見る操作と「正しいときに見える形」を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-MBF-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 69678b17）: https://github.com/retroeater/mj-logs/tree/main/guide/69678b17

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/69678b17/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/69678b17/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/69678b17/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/69678b17/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8fc4deec.md

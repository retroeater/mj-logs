# CHAT-1224-MBF-05

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1223-mbf-back
- 着手時HEAD: 47f3c0256c

## 指示

【Claude作成】Claude Code 向け指示：連盟プロの絞り込みを「戻る」で閉じる直し（CHAT-1223-MBF-02）を、CHAT-1224-SRV-98 が入った cloudflare へマージする（CHAT-1224-MBF-04 の続き）
Chat-Ref: CHAT-1224-MBF-05
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-mbf-back を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-mbf-back への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1223-mbf-back を続けて使う（CHAT-1223-MBF-02 の直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
連盟プロのトップの絞り込みで、「戻る」を押すと開いたシートだけが閉じる直しを本番に入れる。CHAT-1224-MBF-04 は、作業中だった CHAT-1224-SRV-98 が assets/pro.js の同じ関数 `initTop()` を変えていたので止まった。その SRV-98 は 2026-12-24 01:42 に cloudflare へマージ済みになったので、その上に合わせて入れる。
決定（2026-12-24、平野さん）

* CHAT-1223-MBF-02 の直しを cloudflare へマージする（iPhone のプレビューで試して OK。CHAT-1224-MBF-04 で docs/decisions/site-review.md に記録済み）

前提（チャット側。平野さんの決定ではない）

* CHAT-1224-MBF-04 の「判断が必要なこと」（どちらを先に入れるか）への答え: SRV-98 が先に入ったので、案B の形になった。平野さんには問い直していない
* チャット側が 2026-12-24 02:00 過ぎに、cloudflare の c51ce8687c と作業ブランチの 47f3c0256c を試しに合わせた: 衝突は docs/decisions/site-review.md だけで、assets/pro.js は自動で合わさった。合わせた版で `pro_sheet_back.test.js` は8件とも通った。圧縮版の作り直しとブラウザの確かめはしていない
* CHAT-1224-SRV-98 は、pro.js の `sheetToggle()` を、このブランチが変えているので共通の部品（assets/parts.js）へ移さずに残した。この指示では移さない（ほかのシートへ広げる指示で扱う）

手順

1. cloudflare を取り込み、`python3 scripts/build_js_min.py` で圧縮版を作り直す
2. ページが読む圧縮版で、CHAT-1223-MBF-02 の動きの確かめの表を Chromium（360px）と WebKit（390px）でもう一度流し、前の結果と並べる。cloudflare 側で新しく入った動き（SRV-98 の共通の部品を使う絞り込みと URL・★、見出しの並べ替え、「先頭へ戻る」のボタン、検索欄）と、シートの開閉・「戻る」を組み合わせても食い違わないことを確かめる
3. 記録を直す: 前のログ（docs/logs/CHAT-1224-MBF-04.md）の `## 報告` の状態の末尾に「 / 続き: CHAT-1224-MBF-05」を足す（docs/logs/CHAT-1223-MBF-02.md の「 / 続き: CHAT-1224-MBF-04」はそのまま）。SRV-98 の後に入れたことを docs/decisions の CHAT-1224-MBF-04 の節に続けて書く。マージする

止まる条件

* 差分が、assets/pro.js・assets/pro.min.js・検査・docs の外に出る（圧縮版を読む仕組みで HTML の版の印が変わるなら、それだけは範囲に入れてよい）
* 表の動きのどれかが、CHAT-1223-MBF-02 の結果と変わる
* 圧縮版の作り直しで、pro.min.js のほかのファイルの中身が変わる
* 未マージの work/ ブランチが、assets/pro.js の同じ関数・同じ行を変えていて、試しに合わせると（`git merge-tree`）assets/pro.js が衝突するか、`pro_sheet_back.test.js` が落ちる（同じ関数でも、自動で合わさって検査が通るなら止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。docs/decisions/site-review.md の CHAT-1223-MBF-01 の節の箇条書き2行は、「採用」の行は cloudflare 側、「検討」の行は作業ブランチ側（案4 に「同じ日に採用、下の CHAT-1223-MBF-02」と添えたもの）を採って解いてよい。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「確認用URL」に、本番の `/pro/` で見る操作と「正しいときに見える形」を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-MBF-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a0e053f9.md

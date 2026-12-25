# CHAT-1225-JSY-02

- 着手日時: 2026-12-25
- 対象issue: #550、#535
- ブランチ: work/1225-jsy
- 着手時HEAD: 1ac74552bc6c7180d499b3f2013b5ad3c8a5aa74

## 指示

【Claude作成】Claude Code 向け指示：辞書の2語の読みの直しを本番に入れ、ダウンロードを形式ごとに数え、`llms.txt` に Gboard を足す（CHAT-1224-JSY-01 の続き）
Chat-Ref: CHAT-1225-JSY-02
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-jsy を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-jsy の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-jsy を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1224-JSY-01 は「辞書」シートに64行が無いため止まった。64行は待たずに、済んでいる読みの直しと、シートに関係しない2件（計測・`llms.txt`）を本番に入れる。
決定（平野さん）

* 2026-12-24: 辞書の改善案の採否は、CHAT-1224-JSY-01 の指示の「決定」のとおり（まだ docs/decisions に無ければ、この指示で features.md に足す）
* 2026-12-24: 案14（iPhone 対応、#535）で、連絡先（vCard）を使う方法は使わない
* 2026-12-25: 三色同刻・ABEMAS の読みはシートで直した（案1）
* 2026-12-25: 64行（案2〜5の語）をシートに貼るのは、中身のチェックが必要なのでいったん保留

前提（チャット側。平野さんの決定ではない）

* 直した読みの見込み: 三色同刻「さんしょうどうこう」→「さんしょくどうこう」、ABEMAS「あべます」→「あべまず」
* チャット側の判断: 数えるのは形式のボタンを押した回数で、名前は `dic-msime`・`dic-google`・`dic-gboard`。送る値の種類は今と同じ（名前・系統・画面幅の区分）で、新しい種類の値は足さない
* チャット側の判断: `llms.txt` の行の形式の並びは「Microsoft IME・Google 日本語入力・Gboard」
* 計測のファイルを変えている未マージのブランチは、2026-12-25 17時台に work/1221-top と work/1225-ttk があった。work/1224-whi の分は cloudflare に入っている

手順

1. `regenerate-page.yml` を作業ブランチの ref・入力 `check`・`target_page: resource_dictionary` で手動実行し、止まる理由が無いことを確かめてから、作業ブランチで `resource_dictionary` を再生成する。`dic/` の差分は、足した行・直した行を全部ログに書く（連盟プロの差分は人数だけ）
2. 自ドメインの計測に、辞書の形式のボタンを押した数を足す。やり方は docs/notes/hit-worker.md「名前の足し方」のとおりで、同じ文書の「数えるもの」の表と、月次のコメント（形式ごとの数）にも足す。`resource_dictionary.js` の動き（保存と、保存の後の手順の表示）は変えない。#550 に、足した名前をコメントする（本文・状態・ラベルは変えない）
3. `llms.txt` の辞書の行の対応形式に Gboard を足す。#535 に、案14 の回答（iPhone に対応したい、Gboard でもよい、連絡先を使う方法は使わない）をコメントする（本文・状態・ラベルは変えない）。CHAT-1224-JSY-01 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1225-JSY-02` を足す

止まる条件

* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* `dic/` の差分に、上の2語の読みの直しと在籍者の増減のほかの変更がある: 語が増えただけなら（平野さんがチェックの済んだ行を貼った場合）、足された語をログに書いて進む。語が減った・ほかの語の読みが変わったときは、再生成だけを外して手順2・3を進め、`## 報告` の「判断が必要なこと」に書く
* 2語の読みが直っていない: 再生成だけを外して手順2・3を進め、`## 報告` の「判断が必要なこと」に書く
* 同じ論点の issue がある、#550 か #535 に他セッションの着手中コメントがある（CHAT-1224-JSY-01 の着手中コメントは数えない）
* 未マージの work/ ブランチが `assets/hit.js`・`workers/hit/`・`scripts/fetch_hit_counts.py`・`llms.txt` の同じ行・関数・節を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* 計測の検査（JS・Worker・`scripts/tests/`）が通り、形式のボタン3つを押したときに名前が1つずつ送られ、ほかの場所を押しても送られないことを検査で確かめている
* マージの後、本番の受け口が新しい名前を受け取ることと、直した読みが本番の辞書のデータに出ることを、記録を残さない形で確かめられる範囲で確かめる。15分で本番が古いままなら「未確認の項目」に回して完了にする
* 決定は docs/decisions/features.md（`llms.txt`・計測に関わる分は当たる分野のファイル）に足す
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-JSY-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed118d6a）: https://github.com/retroeater/mj-logs/tree/main/guide/ed118d6a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/1ac74552.md

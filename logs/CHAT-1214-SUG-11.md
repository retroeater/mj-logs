# CHAT-1214-SUG-11

- 着手日時: 2026-12-14
- 対象issue: なし（指示文に issue の指定なし。CHAT-1214-SUG-10 の続き）
- ブランチ: work/1214-sug
- 着手時HEAD: dd83090e3d

## 指示

【Claude作成】Claude Code 向け指示：SUG-10 で残した小さなもの（写真の関数の検査2件と x_images.py の古い注釈）を直して cloudflare へマージする Chat-Ref: CHAT-1214-SUG-11 マージ: 承認済み（チャットで） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-sug を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない。CHAT-1214-SUG-10 の成果物は cloudflare へマージ済み〈a8088e6415〉） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1214-SUG-10（写真の srcset の関数を assets/photo.js にまとめた）で直さずに残した3つを片付ける。ページの見た目と動きは変えない。
決定（2026-12-14、平野さん）

* SUG-10 で残した小さなもの（`## 経過` の 4 の提案2件と、5 の x_images.py の古い注釈）は、指示を出して直す（23:26）
* この指示のマージは条件つきで承認済み（23:26）。テストがすべて通り、足した検査が確かめる対象を外すと落ちれば、そのままマージする。外れたらマージせずに止まる

前提（チャット側。平野さんの決定ではない）

* 直すもの（CHAT-1214-SUG-10 の `## 経過` の 4・5 のとおり）:
   1. pro.js の、生成時に入れた（焼き込んだ）写真を forEach で読み直す分岐を見る検査を足す（その行は photo.js を呼ぶだけになっている。呼んでいることと、2x が読めないときに読み直されることを確かめる）
   2. 生成スクリプトの `head()`（など、photo.js の `<script>` の行を出す箇所）が photo.js の行を出すことを見る検査を足す（今の「読む順」の検査はコミットした HTML だけを見るので、生成スクリプトから行を消しても再生成までは落ちない）
   3. scripts/lib/x_images.py の `srcset_2x()` の注釈「読めないときに srcset を外すのは assets/league.js（サイトのトップは assets/top.js の写し）」を、今の置き場所（assets/photo.js）に直す
* 置き場所は今の検査に合わせる（JS は scripts/tests/js/、生成は scripts/tests/ の Python の検査）。新しい検査のファイルを作るより、既存の photo_srcset の検査・生成の検査に足すのを先に考え、選んだ理由を報告に書く
* この指示では HTML・JS・CSS の動くコードは変えない（変える必要が出たら止まる）。再生成の差分は出ない見込み

手順

1. 着手前の確かめ:
   * `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、この指示で変えるファイル（scripts/tests/・scripts/lib/x_images.py）が入っているかを表にする
2. 直す:
   * 前提の 1〜3。足した検査は、確かめる対象を外すと落ちる（1 は photo.js を呼ぶ行を外す、2 は生成スクリプトから photo.js の行を外す）ことを確かめ、戻す
   * 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は「収束」の上限まで。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは直さずに止まる）
3. 確かめてマージする:
   * テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る
   * docs/decisions に、この指示の「決定」を足す（SUG-10 の節に続けてよい）
   * 止まる条件に当たらなければ、docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする

止まる条件

* 未マージの work/ ブランチが、この指示で変える検査のファイル・x_images.py の同じ箇所を変えている（同じファイルの別の箇所なら止まらずログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* テストが1つでも落ちる、または足した検査が確かめる対象を外しても落ちない
* レビューの要修正が生成物・画面・データを変える、または往復の上限を超えた
* 変える範囲が、scripts/tests/・scripts/lib/x_images.py（注釈だけ）・docs/decisions・docs/logs の外に出た
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SUG-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a8088e64）: https://github.com/retroeater/mj-logs/tree/main/guide/a8088e64

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8088e64/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8088e64/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8088e64/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8088e64/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8088e64/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8088e64/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/db5848b7.md

# CHAT-1214-SUG-10

- 着手日時: 2026-12-14
- 対象issue: なし（指示文に issue の指定なし。#752 の段4の「残したもの」）
- ブランチ: work/1214-sug
- 着手時HEAD: 6d5a2878d7

## 指示

【Claude作成】Claude Code 向け指示：写真の srcset の関数（pro.js・league.js・calendar.js・top.js の4つの写し）を assets/photo.js にまとめ、全ページを再生成して確かめてから cloudflare へマージする Chat-Ref: CHAT-1214-SUG-10 マージ: 承認済み（チャットで） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-sug を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない。CHAT-1214-SUG-09 の成果物は cloudflare へマージ済み〈88252c8846〉） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
X の `_80x80` の写真に「`_80x80` 1x, `_200x200` 2x」の srcset を付ける関数（`srcset2x`）と、2x だけ読めないときに srcset を外して読み直す処理が、assets/pro.js・league.js・calendar.js・top.js の4か所に同じ形で写されている。これを1つのファイル `assets/photo.js` にまとめ、4つの写しを消す。見た目と動きは変えない。
決定（2026-12-14、平野さん）

* この指示のマージは条件つきで承認済み（20:10）。条件は下の「止まる条件」のとおり（テストがすべて通る・全ページの再生成の差分が見込みの範囲・写真の出方〈1x・2x・2x が読めないときの読み直し〉が今と同じ・レビューに要修正が無い）。1つでも外れたらマージせずに止まる
* 扱いを SUG に任せる（2026-12-13、LVP のチャットからの伝言。平野さんがこの件を SUG に伝えるよう決めた）

前提（チャット側。平野さんの決定ではない）

* まとめ方は CHAT-1213-SUG-04 の `## 経過`「写真の srcset の関数のまとめる案」のとおり:
   * 置き場所は新しい小さなファイル `assets/photo.js`（`globalThis.mjPhoto = { srcset2x, retryWithoutSrcset }`、node では `module.exports`）。search_match.js・suggest.js と同じ形で、使うページの JS より先に読む
   * calendar.js・top.js（pro.js・league.js を読まないページ）は、生成の `<script>` の行に photo.js を足す（calendar/・トップ）。古い HTML（キャッシュ）への手当は SUG-03 と同じ形（photo.js が無ければ srcset を付けないだけ）
   * saikyo.js（大きさ違い〈1x が `_200x200`、src が `_400x400`〉で、外した後に代わりの画像へ替える2段）は入れない
   * 検査は scripts/tests/js/photo_srcset.test.js を photo.js に向ける
* 写しの行（369e40b9cf の時点。その後に変わっているので実物で確かめる）: `srcset2x` と `X_80` が pro.js:442〜448・league.js:31・180〜182・calendar.js:119・195〜197・top.js:198・202〜204。外す処理は league.js:169〜176（`retryWithoutSrcset`）・pro.js:848〜849・calendar.js:224〜225・top.js:207〜213
* 規則の元は scripts/lib/x_images.py の `srcset_2x()`（生成の側）。JS の側をこれに合わせ、生成の側は変えない
* 受け持ち: calendar.js は LVP、top.js は TOP、pro.js の表は PRP の受け持ち。この指示では写真の関数の部分だけを変え、ほかの箇所に触れない
* 全ページの再生成の差分の見込み: calendar/ とトップのページで `<script>` の行（photo.js）が増える。pro/・houou 系など league.js・pro.js を読むページでも photo.js の `<script>` の行が増える。それ以外のページ・行に差が出たら見込みの外（再生成の時点のシートの変更による差は、ページ名と行数を書いて見込みの内とする）
* 未マージの作業ブランチ: 着手時に確かめる（2026-12-14 夜の時点で、pro.js・league.js・calendar.js・top.js に触れる未マージのブランチは mj-logs からは見当たらない。要確認）

手順

1. 着手前の確かめ（食い違いはログに書いて進め、止まるのは「止まる条件」に当たったときだけ）:
   * `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、この指示で変えるファイル（assets/photo.js・pro.js・league.js・calendar.js・top.js・それらを読み込む生成スクリプト・scripts/tests/）が入っているかを表にする
   * 4つの写しの今の行を実物で確かめ、4つが同じ動きか（大きさ・外し方・外した後の読み直し）を表にする。違う写しがあれば、違いを書く
2. まとめる:
   * `assets/photo.js` を作り、4つの写しを消して photo.js を使う形にする（前提のとおり）
   * 生成スクリプトで photo.js を読み込ませ、対象のページを再生成する
   * scripts/tests/js/photo_srcset.test.js を photo.js に向ける。足したテストは、確かめる対象を外すと落ちることを確かめる
   * 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は「収束」の上限まで。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは直さずに止まる）
3. 確かめてマージする:
   * テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る
   * ヘッドレス Chromium（390×844・deviceScaleFactor 2・hasTouch）で、pro/・houou/players/・calendar/（選手の予定）・トップについて、写真の `<img>` の srcset・読まれた画像（`currentSrc`）がまとめる前と同じこと、2x の URL をわざと読めなくしたとき（route で 404 を返す）に srcset が外れて 1x が出ることを確かめる。結果をページ × 確かめの表で書く
   * 作業ブランチで regenerate-page.yml を all で1回手動実行し（docs/notes/github-actions.md「ワークフローを手動実行するとき」）、差分が前提の見込みの範囲か確かめる
   * 写真の関数の記述を docs/notes の当たる文書（例: docs/notes/static-generation.md のページ側の JS の項）で直す。新しい文書は作らない
   * docs/decisions に、この指示の「決定」を足す
   * 止まる条件に当たらなければ、docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする。マージ後に本番で pro/ とトップの写真が出ていることを確かめる

止まる条件

* 未マージの work/ ブランチが4つの写しのどれかの箇所を変えている（同じファイルの別の箇所なら止まらずログに書く）
* 4つの写しの動きが同じでなく、まとめると見た目か動きが変わるものがある（変えずに止まる。違いを書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* テストが1つでも落ちる
* 写真の出方（srcset・読まれた画像・2x が読めないときの読み直し）がまとめる前と違う
* 全ページの再生成の差分が前提の見込みの外に出た
* レビューの要修正が生成物・画面・データを変える、または往復の上限を超えた
* 変える範囲が、assets/photo.js・pro.js・league.js・calendar.js・top.js（写真の関数の部分だけ）・それらを読み込む生成スクリプトと再生成されたページ（`<script>` の行）・scripts/tests/・docs/notes の当たる文書・docs/decisions・docs/logs の外に出た
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SUG-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6d5a2878）: https://github.com/retroeater/mj-logs/tree/main/guide/6d5a2878

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d5a2878/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d5a2878/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d5a2878/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d5a2878/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d5a2878/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d5a2878/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/db5848b7.md

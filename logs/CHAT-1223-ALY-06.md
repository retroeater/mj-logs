# CHAT-1223-ALY-06

- 着手日時: 2026-12-23
- 対象issue: なし（#642 にマージの後で1件コメント）
- ブランチ: work/1223-aly-axe
- 着手時HEAD: c0ae215c21

## 指示

【Claude作成】Claude Code 向け指示：順位変動の「入替戦」の帯の字の色を直し、アクセシビリティの自動検査を週次の運行に入れる（CHAT-1223-ALY-05 の続き）
Chat-Ref: CHAT-1223-ALY-06
マージ: 承認済み（チャットで）。ただし、作業ブランチでの run-weekly の手動実行（手順3。平野さんが画面で起動する）の成功を見てからマージする
貼る時機: いつでも（CHAT-1223-ALY-05 が判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aly-axe を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aly-axe の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1223-aly-axe を続けて使う（CHAT-1223-ALY-05 で作った検査のスクリプトがあるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1223-ALY-05 の判断待ちへの回答。検査で見つかった本物の違反1件を直し、残りの検査の作業（除く書き方・テスト・run-weekly への追加）を終える。
決定（2026-12-23、平野さん）

* 女流桜花の順位変動の「入替戦」の帯は、字を黒に直す。上側の入替戦の帯も一緒に直す。帯の字の色の変化を含めて、確認が通ったら Code がマージしてよい（チャット側が作った直す前と後の画像を見て決めた）
* 案11 の自動検査は週1回、週次の運行（run-weekly）で動かす。検査の道具は axe-core だけを足す。費用が月 $0.1 ほど増える変更として、確認が通ったら Code がマージしてよい（CHAT-1223-ALY-05 の決定のまま）

前提（チャット側。平野さんの決定ではない）

* 直し方は CHAT-1223-ALY-05 の報告の推奨のとおり、帯の字を #0e1116 に固定する（`.play-down` と `.play-up` の2つ）。明るい配色の字も #1d1d1f から #0e1116 に変わる。見た目の違いはわずかで、平野さんに伝えてある
* 誤検知の扱い（平野さんには伝えただけ）: 同じ報告の 2・3 の推奨のとおり、検査から除く
   * 順位変動の4ページの節のボタン（`label-content-name-mismatch`）
   * 最強戦の卓の選手のカード（`label-content-name-mismatch`）。順位はリンクのすぐ後ろの読み上げ用の字で伝わる
* 検査の作り（ページの選び方・Chrome の動かし方・axe-core の置き場）は、CHAT-1223-ALY-05 で作ったもののまま続けてよい。検査に求めること（手順1・2）と範囲は、同じログの「指示」欄の手順1・2 が今も有効

手順

1. 帯の字の色を直し、圧縮した CSS を作り直す。順位変動の4ページ（/houou/race/・/ouka/race/・/jwrc/race/・/wrcr/race/）を前後で撮り比べ（幅 390・1280px、明暗）、変わったのが入替戦の帯の字の色だけであることを確かめる。上側の帯は、出るデータの画面が今あれば撮り、無ければ計算値で確かめる
2. 検査を仕上げる: 誤検知の除き方（規則とページの種類と要素で絞る。規則ごと切らない）、テスト、run-weekly のジョブ、文書。直した後の版で、除いたもののほかに違反が0件になることを確かめる
3. レビューと check-assets まで済んだら、マージせずに「判断待ち」で最終報告を出す。`## 報告` の「判断が必要なこと」には次の1件だけを書く: 「平野さんが https://github.com/retroeater/mj/actions/workflows/run-weekly.yml の Run workflow で、ブランチに work/1223-aly-axe を選び、scheduled は付けずに起動する。成功を確かめたらマージしてよいか」。その後、同じセッションに `マージ可 CHAT-1223-ALY-06` が届いたら、その手動実行で足したジョブが成功していることと所要時間を確かめてから、docs/notes/branch-operations.md「「マージ可」の1行を受けたとき」のとおりマージする
4. マージの後に、#642 に「順位変動の入替戦の帯の字を #0e1116 に固定した（暗い配色で 1.53:1 だった）」ことを1件コメントする（SRV の系列から、暗い色のページの色を変えたら残すよう頼まれている。#642 の本文・状態・ラベルは変えない。着手中のコメントは書かなくてよい）。CHAT-1223-ALY-05 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1223-ALY-06` を足す（こちらは最初のログの push の後ならいつでもよい）

止まる条件

* 撮り比べで、入替戦の帯の字の色のほかに見た目が変わる（docs/notes/design.md の「描画の揺れ」は除く）
* 直した後の版で、「前提」で除くと書いた2種類のほかに違反が残る（取り込みで新しく入ったページの違反を含む。ページ・配色・規則・要素を報告に書く）
* axe-core のほかに新しい依存（npm・pip のパッケージ、CDN、新しい action）が要る
* 足したジョブの所要時間が、準備を含めて5分を超える
* axe-core などのファイルが公開の対象に入る
* 差分が、`style.css`・`style.min.css`（帯の2つの規則とそのコメント）、`scripts/`（検査・axe-core とライセンス・テスト）、`.github/workflows/run-weekly.yml`、docs の外に出る
* 未マージの work/ ブランチが、帯の2つの規則か run-weekly.yml の同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* 手動実行で、足したジョブが失敗した。ほかのジョブの失敗は、今回の変更と無関係だと確かめられれば、原因を報告に書いて進めてよい
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* 上の「決定」を docs/decisions/site-review.md に記録する。「前提」の内容は決定と分けて書く
* 本番の反映が15分で確かめられなければ、「未確認の項目」に書いて進む
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ALY-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md

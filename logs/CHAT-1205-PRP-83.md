# CHAT-1205-PRP-83

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp
- 着手時HEAD: 924085f99

## 指示

【Claude作成】Claude Code 向け指示：PRP のチャットの申送り（振り返りの知見と平野さんの決定を、チャット側の手順に足す。docs のみ）
Chat-Ref: CHAT-1205-PRP-83
マージ: ドキュメントのみなので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1205-PRP-82 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
PRP のチャット（2026-12-03〜05、pro/ の公開まで）の振り返りと Fable 5.2 のレビューで出た知見のうち、手順に落とせるものと、平野さんの決定1件を、チャット側の文書に規則として足す。事例は archive へ。変更は docs のみ（`docs/decisions/` を含む）。

### 決定（平野さん、2026-12-05）
- マージの問いの既定: pro/ の中だけの文言・見た目の直しは、チャット側が毎回マージの可否を聞かずに「承認済み（条件つき）」を既定にしてよい。そのかわり、その指示文には必ず「決定に無い形を選ぶ必要が出たら、マージせずに止まる」を止まる条件に入れる（仮置きの形を公開に出さない）
- PRP のチャットはここまでとし、申送りの後、新しいチャットでリニューアルの告知の準備をする

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 「未完了の指示」の一覧に、判断待ちで終わったが、その判断に平野さんが答え、答えを入れた続きの指示が完了した指示を残し続けた（2026-12-05 に20件近く。平野さんに「なぜ多いのか」と聞かれた） | ガイド文（`docs/notes/chat-side-operations.md`「Claude Code とのやり取り」の「未完了の指示」の項に統合） | チャット側が返答に書く一覧の定義で、Code・テストからは見えない。既存の項の語（「完了報告をまだ受けていない」）を補う一句で足りる |
| 平野さんの言った前提（「ほかのページと同じに」「ほかでは〜」）を確かめずに指示へ渡し、前提が違って Code が両立できず判断待ちになった（PRP-79 の書籍の「もっと見る」。ほかのページも同じ色だった） | ガイド文（`docs/notes/chat-routines.md`「指示の種類ごとの確かめ」）。中身は「確かめる」ではなく「確かめずに渡すときは、前提が違っていた場合の扱いを指示文に書く」 | 「推奨の根拠にした事実は、問いの前に確かめる」という心得は 2026-12-01・12-03・12-05 と3回守れなかった。指示文に分岐（違っていたら変えずに報告、など）が書いてあるかは、指示文を読めば確かめられ、Code も止まらずに済む |
| マージを先に承認した指示の4本（PRP-76・79・80・81）が、仮置きの形を本番に出した後に判断待ちで終わった | 推論的センサー（Code が読む止まる条件）＋ガイド文（上の決定の記録）。`docs/instruction-template.md` の止まる条件の例か、`docs/notes/chat-side-operations.md` のマージの項の例外（#372 の例外の並び）に、既定の承認と「決定に無い形を選ぶ必要が出たら、マージせずに止まる」を組で書く | 止まる条件に書けば Code が守る（CLAUDE.md は止まる条件を満たさなければマージしない）。チャット側の規則だけでは仮置きのマージを防げない |
| 指示文の手順が CLAUDE.md の禁止事項に当たった（PRP-73 でリモートのブランチの削除、PRP-74 で #276 と食い違う比較ページの noindex） | 足さない | 2件とも既存の仕組み（mj-git-guard・Code の着手前の決定との突き合わせ）が止めた。ガイド文を足すと重複になる |

- 足す規則の文面の案（実物の書き方に合わせて直してよい。規則と理由の一句だけを書き、事例は `docs/notes/handover-archive-2026.md` へ）:
  - 未完了の指示: 「判断待ちの指示は、その判断に答えをもらい、答えを入れた続きの指示が完了したら一覧から外す」
  - 前提の分岐: 「平野さんの言った前提（ほかのページの状態など）を実物で確かめずに指示に入れるときは、前提が違っていた場合の扱い（変えずに報告する、など）を指示文に書く」
  - マージの既定: 「pro/ の中だけの文言・見た目の直しは、マージの可否を毎回聞かずに『承認済み（条件つき）』としてよい（2026-12-05、平野さんの決定）。その指示文の止まる条件に『決定に無い形を選ぶ必要が出たら、マージせずに止まる』を必ず入れる」。今の「指示文を作る前にマージの可否を平野さんに確かめ…」の項の例外として書く（#372 の例外と同じ並び）
- 追記先の残り容量を測る（`check-assets.yml` の上限と警告域。作業ブランチの上で測る）。`chat-side-operations.md` は純増したら同じ量を `docs/notes/` へ移す決まり（同文書の冒頭）に従う。警告域に入るなら、足す前に報告して止まる
- 同じ趣旨の記述が既にあれば、足さずに既存の記述を置き換え・拡張する（処理を報告に書く）
- 守られなかった前回の約束: 2026-12-03（CHAT-1203-PRP-51）の節の「次の PRP のチャットは『今の状態』を書く前に REST・Chrome で実物を見る」は、このチャットでも守れなかった（上の表の2行目・4行目のほか、PRP-71 の識別子〈CHAT-1115-RSC-31 を 1201 と書いた〉、Google カレンダーの追加の行き先〈addbyurl が空の画面〉、P1 の案内〈Domains のタブにルートが出ると案内したが出なかった〉、振り返りの報告〈#710 が起票済みなのに「lastmod の issue は未起票」と書いた〉）。守れた約束: 見本の中身を前提に書き写す（PRP-72 の年表）。事実として `docs/decisions/operations.md` のこの指示の節に残す。規則は上の表の2行目の形（分岐を書く）に替える
- 記録: `docs/decisions/operations.md` に 2026-12-05（CHAT-1205-PRP-83）の節を足す（決定2件・知見の表の処理・守られなかった約束）。`docs/notes/handover-archive-2026.md` に「2026-12-05 の申送り〈PRP〉」の節を足し、事例を置く。#641 にコメントする（申送りが済んだこと。#641 は閉じない。残りは旧ページの退役 #645 と告知）

## 手順
1. 追記先（`chat-side-operations.md`・`chat-routines.md`・`instruction-template.md`）の今の内容と残り容量を確かめ、表をログに書く
2. 上の3つの規則を足す（統合・置き換えを優先）。`operations.md` と archive に記録する
3. テスト（文書の検査を含む）を回し、cloudflare へマージする。マージの後のガイドの同期（mj-logs の guide/）が動いたかを確かめる

## 止まる条件
- 追記で `check-assets.yml` の警告域に入る（足す前に報告して止まる）
- 足す規則が既存の規則・決定と食い違う（食い違いを書いて止まる）
- docs 以外を変える必要が出た

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足した行の文面と場所、移した記述があればその行き先）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-83.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。ガイド文に規則を足す指示で「知見 → 選んだ層 → 理由」の表がある。#641 は open
- 作業ブランチ: origin/work/1205-prp は origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた
- 追記先の容量（作業ブランチ 924085f99、`check-assets.yml` の値）:

| 文書 | 着手時 | 警告域 / 上限 | 扱い |
|---|---|---|---|
| docs/notes/chat-side-operations.md | 22255 | 25600 / 27648（純増の警告は 23552 超で純増のとき） | 2行を足し、場面限定の4行を chat-routines.md へ移して 22229（-26） |
| docs/notes/chat-routines.md | 35317 | 上限なし | 1項目と移した4行を足して 36492 |
| docs/instruction-template.md | 12105 | 12288 / 14336 | 警告域まで183バイトのため足さない（マージの既定は chat-side-operations.md の #372 の例外の並びに書いた。前提の表が示す2つの置き場所のうちの1つ） |

- 同じ趣旨の記述: 「未完了の指示」は既存の項の括弧の中に一句を足して統合。前提の分岐は、chat-side-operations.md の「平野さんに判断を求める前提…は、先に Claude Code に照合させるか『未確認』と明記する」（判断を求める前の前提）と近いが、指示文に入れる平野さんの前提と分岐の扱いは無いので新しい項目にした。マージの既定は「プレビューを見て決める変更は『判断待ちで止まる』」の pro/ の中だけの例外になる（#372 の例外と同じ並びで、平野さんの決定として書いたので食い違いとは見なしていない）
- 規則（e1c52b8ec）: 足した文面は `## 報告` のとおり。移した4行は chat-routines.md「指示の種類ごとの確かめ」の「指示文の書き方のうち場面限定のもの」の先頭に置いた（ほかの文書からの参照は無いことを grep で確かめた）
- 記録（e1c52b8ec）: `docs/decisions/operations.md` に 2026-12-05（CHAT-1205-PRP-83）の節（決定2件・知見の表の処理・守られなかった約束と守れた約束）、`docs/notes/handover-archive-2026.md` に「chat-side-operations.md・chat-routines.md の未完了の一覧・前提の分岐・マージの既定の事例（2026-12-05 の申送り〈PRP〉、CHAT-1205-PRP-83）」の節（2026-12-05 の WKP の申送りの節の後）
- テスト: `python3 -m unittest discover -s scripts/tests` OK。サイズ: CLAUDE.md 23328・handover.md 24098・chat-side-operations.md 22229・instruction-template.md 12105（どれも警告域の外）
- マージ: push 直前に HEAD = origin/work/1205-prp と `merge-base --is-ancestor origin/cloudflare HEAD` を確かめ `git push origin HEAD:cloudflare`（924085f99..c10510937）。作業ブランチの c10510937 の「公開対象の検査」success（文書の容量は4文書とも警告域の外、chat-side-operations.md の純増の検査は 22255 → 22229 で警告なし）
- ガイドの同期: mj-logs の sync コミット 3c0a238（「sync: mj c1051093」）で `guide/c1051093/docs/notes/chat-side-operations.md`・`chat-routines.md` に足した規則が入っていることを、mj-logs を clone して確かめた
- #641 にコメント（7433722145。申送りが済んだこと、閉じないこと、残りは #645 と告知）

## 報告
- 状態: 完了
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-83.md
- 比較URL: https://github.com/retroeater/mj/compare/924085f99...c10510937
- 確認用URL: なし（docs のみ）
- マージ: 済（c10510937）
- issue: #641（申送りが済んだことをコメント。閉じない）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

足した行の文面と場所:
1. `docs/notes/chat-side-operations.md`「Claude Code とのやり取り」の「未完了の指示」の項の括弧の中（統合）: 「判断待ちの指示は、その判断に答えをもらい、答えを入れた続きの指示が完了したら外す〈残すと残る作業が埋もれる〉」
2. `docs/notes/chat-side-operations.md`「平野さんの判断とマージの許可」の #372 の例外の次の行: 「例外（2026-12-05、平野さんの決定）: pro/ の中だけの文言・見た目の直しは、マージの可否を毎回聞かずに『承認済み（条件つき）』としてよい。そのかわり止まる条件に『決定に無い形を選ぶ必要が出たら、マージせずに止まる』を必ず入れる（仮置きの形を本番に出さない。止まる条件なら Code が守る）。」（`docs/instruction-template.md` は警告域まで残り183バイトのため足していない）
3. `docs/notes/chat-routines.md`「指示の種類ごとの確かめ」の見本の項目の次: 「平野さんの言った前提（『ほかのページと同じに』など、ほかのページの状態）を実物で確かめずに指示に入れるとき: 前提が違っていた場合の扱い（変えずに報告する、など）を指示文に書く（『確かめてから書く』は3回守れなかった。分岐が書いてあれば指示文を読んで確かめられ、Code も止まらずに済む。事例は handover-archive-2026.md の 2026-12-05 の申送り〈PRP〉の節）」

移した記述: `chat-side-operations.md`「指示文の書き方・渡し方」「止まる条件と検証の指定」「平野さんの判断とマージの許可」の場面限定の4行（新しいセッションで貼る検証・添付ファイル〈CSV 等〉・「通知が出ること」の条件・「添付した」の確かめ）を `chat-routines.md`「指示文の書き方のうち場面限定のもの」の先頭へ移した（純増 -26 バイト）。事例は `handover-archive-2026.md` の新しい節へ置いた

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cff709f4）: https://github.com/retroeater/mj-logs/tree/main/guide/cff709f4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md

# CHAT-1218-ITJ-12

- 着手日時: 2026-12-18
- 対象issue: 手順1で立てる（または足す）issue、#415（記録の訂正の出典）
- ブランチ: work/1218-itj
- 着手時HEAD: b74fb7af68

## 指示

【Claude作成】Claude Code 向け指示：ITJ のチャットの申送り（docs/decisions の「決定（平野さん）」の誤り3か所を直し、振り返りを記録し、「読めなくても success で終わる」ワークフローを洗い出す issue を立てる）

Chat-Ref: CHAT-1218-ITJ-12

マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈記録の置き換え・決定の記録〉

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-itj を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-itj の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1218-itj を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
ITJ のチャット（2026-12-14〜12-18、CHAT-1214-ITJ-01〜CHAT-1217-ITJ-11。#415 の字体そろえと後始末の #777）の振り返りとレビューの知見のうち、機械的に確かめられる形に落とせるものだけを残す。ガイド文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md・chat-routines.md）には何も足さない（今回の誤りに当たる規則は、どれも既にある）。

### 決定（2026-12-18、平野さん）
- 振り返り（チャット側）とレビュー（Fable 5.2）を受けて「申送り」を指示した

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 知見ごとの行き先は下の表のとおり。ガイド文に足すものは無い

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| docs/decisions に、平野さんが決めていないことが「決定（平野さん）」として3か所残っている | 記録の訂正（docs/decisions） | 事実の誤り。次の系列が既決と読み違える |
| check-sheets-reader は読めないブックがあっても success で終わり、不完全な走査を見落とした（ITJ-09 で `--variants` だけ直した） | 計算的センサーの候補を洗い出す issue | 同じ形（一部が失敗しても終了コード0）がほかのワークフロー・スクリプトにあるかは未確認。あれば検査や終了コードで止められる |
| 既にある規則をチャット側が守らなかった（issue の state を見ずに指示を書いた、予約の文面の1行目、日付つきの手作業のカレンダー、待ちの予約、ガイドの版の確かめ） | 足さない（次の振り返りで確かめる約束として記録だけ） | 規則は chat-side-operations.md・chat-routines.md・指示文の skill に既にある。足すと重複になる |
| 「待てば直る」と書く前にそのコードを読む | 足さない | 指示文の skill の「実物で見てから書く」に含まれる。抽象的な心得は書かない |

- 直す3か所（チャット側が cloudflare b74fb7af の `docs/decisions/site-review.md` で読んだ。着手時に確かめ直す）:
  - 「## 2026-12-16（CHAT-1215-ITJ-08）」の「決定（平野さん、2026-12-15）: SNS ブックの残り2セル…は手で直さず、毎朝の更新で【1】から写るのを待つ」。平野さんの返答は無く、チャット側が選んで指示文の「決定」欄に書いた
  - 同じ節の「決定（平野さん、2026-12-15）: ITJ-07 で書いた「やらない」の理由は、提案ごとに分けて書き直す」。同じく、チャット側が ITJ-07 の報告を読んで決めた
  - 「## 2026-12-15（CHAT-1215-ITJ-07）」の「次の提案は「やらない」」のうち「ITJ-04 の1回目の自己レビューの提案3」。平野さんが選んだ（2026-12-15）のは「saikyo のコメント2件は直し、Worker の提案2・3・4・6 は理由とともに『やらない』と決めて #415 を閉じる」までで、この1件はチャット側が指示文で足した
- 訂正の書き方（チャット側の案。`docs/decisions/README.md` の書き方に合わせて変えてよい）: 行を消さず、「決定（平野さん）」を「チャット側の判断（平野さんの決定ではない。CHAT-1218-ITJ-12 で訂正）」に直す。ITJ-07 の1件は、その小項目にだけ同じ注記を付ける
- 振り返りの記録の置き場: `docs/decisions/operations.md` に、ほかの系列の申送り（例: 「## 2026-12-18（CHAT-1218-PCR-13）」）と同じ形で節を足す。中身は下の「記録する内容」。チャット側の報告とレビューの写しで、平野さんが1件ずつ承認したものではないと書く
- docs/decisions は容量制限のある4文書に入らない（要確認。入るなら残り容量を測ってログに書く）
- B1733 と B1895 の食い違い: ITJ-07 の報告は【2】ID・【3】画像取得の残りを B1733 と書き、ITJ-08 の走査では B1895 だった。行がずれたのか、ITJ-07 の報告の誤りかは未確認（ITJ-07 の走査は run 49435998995）

### 記録する内容（operations.md の節に書く。チャット側の報告の写し）
- うまくいかなかったこと:
  - (i) SNS ブックの【2】【3】に残った名前を「明朝の更新で【1】から写る」と、`update_sns_book.py` を読まずに書いた。実際は名前を書き換えない「一覧に無い」の行で、#415 を閉じるのが1日遅れた（ITJ-07・08）
  - (ii) ITJ-07 の走査は5ブックと3タブを HTTP 429 で読めていなかったが run は success で、Code の報告にもチャット側の確かめにも出なかった（ITJ-08 で判明、ITJ-09 で `--variants` を直した）
  - (iii) 閉じた #415 を対象に実装の指示を書き、着手前の確認で止まった（ITJ-10 は欠番、#777 を立てて ITJ-11）。規則は chat-side-operations.md に既にあった
  - (iv) ITJ-03 の「マージ:」に `git revert -m 1` と書いたが、マージは fast-forward だった（ITJ-04 から branch-operations.md「マージを戻すとき」を指す形にした）
  - (v) 指示文の「決定」欄にチャット側の判断を3か所書いた（この指示で訂正）
  - (vi) 予約2件の文面の1行目に読み直しの行を書かず、届いたときも読み直さなかった。シートの手作業（12/16）をカレンダーに入れなかった。saikyo/vs/ の「別のブランチのマージ待ち」に予約を入れなかった
  - (vii) ガイドの版を毎回は確かめなかった（確かめたのは ITJ-02・07・10。浅い clone の `git log` で見て、2026-12-16 の chat-side-operations.md の変更を拾えなかった）
  - (viii) 振り返りの1回目の報告に誤りと漏れがあった（「issue の state を確かめる規則がチャット側に無い」は誤り。(v) の記録の誤り・(vi)・(vii) が漏れていた）
- 前回の約束: ITJ は新しい系列で、前回の振り返りは無い
- 次の ITJ（またはこのチャットを継ぐ系列）の振り返りで確かめる約束（チャット側の案）:
  - (a) 予約の文面の1行目に、ガイド・preferences の読み直しの行を書いたか
  - (b) 「〜待ち」と返答に書いたとき、同じ返信で予約を入れたか
  - (c) ガイドの版を、mj-logs の `guide/HISTORY` の最後の行で毎回確かめたか
  - (d) 指示文の「決定」欄の各行が、平野さんのどの返答に当たるかを書く前に確かめたか
- チャット側の予約・確かめの残り: なし（AI 検索の本番での当たり方は、AIC の 2026-12-21 の週次の確認で見る。#654 に ITJ-03 のコメントがある）

## 手順
1. 同じ論点（一部の読み込み・要求が失敗しても success で終わるワークフローやスクリプト）の issue を、閉じたものを含めて REST の `search/issues` で検索する。無ければ新しい issue を立てる（題は「一部が失敗しても success で終わるワークフロー・スクリプトの洗い出し」程度。本文に、ITJ-07 の事例〈check-sheets-reader、ITJ-09 で `--variants` だけ直した〉、洗い出す範囲〈`.github/workflows/` と、そこから呼ぶ `scripts/` で、失敗を表や注釈に書くだけで終了コード0を返すもの〉、決めること〈見つけたものを失敗で終わらせるか・通知にするか〉を書く。ラベルは同じ種類の issue に合わせる。状態は開いたまま）。あれば立てずに、その issue にコメントで足す。
2. `docs/decisions/site-review.md` の3か所を「前提」のとおり確かめて直す。B1733 と B1895 の食い違いを、ITJ-07 の走査の run のログ（読めれば）と `sns_book.merge_ids()` で確かめ、分かったことを ITJ-08 の節に1行足す（分からなければ「未確認」と書く）。
3. `docs/decisions/operations.md` に「記録する内容」の節を足す（手順1の issue の番号も書く）。ログと決定をマージする。

## 止まる条件
- 3か所のどれかが実物と違う（その件は直さずに書いて、残りを進めてよい）
- 追記先（operations.md・site-review.md）の今の内容と「記録する内容」が矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい。処理を報告に書く）
- ガイド文書（CLAUDE.md・handover.md・docs/notes/）やコード・ワークフローを変える必要が出た（変えずに報告する。差分の範囲は `docs/decisions/`・`docs/logs/` だけ）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が、site-review.md の ITJ-07・ITJ-08 の節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-ITJ-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b74fb7af）: https://github.com/retroeater/mj-logs/tree/main/guide/b74fb7af

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b74fb7af.md

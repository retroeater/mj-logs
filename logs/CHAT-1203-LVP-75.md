# CHAT-1203-LVP-75

- 着手日時: 2026-12-03
- 対象issue: #695
- ブランチ: work/1203-lvp
- 着手時HEAD: 00c214b7e

## 指示

【Claude作成】Claude Code 向け指示：live/ のトップの行と個別ページの「他の対局」を、最後の動画の日付の順・最初〜最後の日付の表示にする（#695 の live/ 側）
Chat-Ref: CHAT-1203-LVP-75
マージ: 判断待ちで止まる（プレビューで日付の見え方を確かめてから決める）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1203-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#695（放送対局の日付の並びを live/・pro/ でそろえる）のうち、live/ の2か所を案 D に直す。pro/ の個別ページの「放送対局」の欄は PRP 系列の別の指示で直すので、この指示では変えない。
決定（2026-12-03、平野さん）

* #695 は案 D にする。並びは最後の動画の日付（今の「更新」の日付）の新しい順にし、日付は最初と最後の両方を出す。最初と最後が違うときは「2026年5月2日〜5月18日」の形、同じ日なら日付は1つにする
* 対象は3か所（live/ のトップ・live/ の個別ページの「他の対局」・pro/ の個別ページの「放送対局」の欄）で、3か所を同じ規則にそろえる。pro/ から live/ に移っても、順と日付が変わらないようにする
* 判断の材料は CHAT-1203-PRP-48 の比べの表（公開の965対局のうち68%で、最初と最後の動画の日付が違う）
* マージはプレビューを見てから決める（判断待ちで止まる）

前提（チャット側。平野さんの決定ではない）

* 日付の幅の書き方はチャット側の案で、プレビューで平野さんが確かめる
   * 同じ年なら、「〜」の後ろの年を省く。同じ月でも月は残す（例「2026年5月2日〜5月18日」）
   * 年をまたぐときは、両方とも年から書く（例「2025年12月28日〜2026年1月5日」）
   * 最初と最後が同じ日なら、日付は1つ（例「2026年5月2日」）
   * 書き方は live/ の既存の日付の形（「2026年8月27日」、判断 LP-09）に合わせ、関数は1つにまとめる。pro/ も後で同じ形にするので、pro/ の生成からも呼べる場所に置く（置き場所は Code が決めてよい。報告に書く）
* トップの行に今付いている「更新」（例「2026年1月31日更新」）は外す。範囲を出せば最後の日付が分かるため
* 「最初」と「最後」の日付は、今の「ページの日付」（ページ内で最も早い動画の日付）と「更新」の日付（最も新しい動画の日付）をそのまま使う。ライブは配信日、それ以外は公開日（docs/notes/live-page-design.md の判断 LP-09 の節。要確認）
* 今の形（docs/notes/live-page-design.md。要確認）: トップの行は「更新」の日付の降順で、日付は「〜更新」。個別ページの「他の対局」（最新4件＋「すべて見る」）は、ページの日付（最初の日付）の降順
* 対象外（今のまま）: トップの段（ライブ・動画・決勝）のカード、タイトル戦・期のページの行（「〜更新」）、個別ページのヒーロー、検索に入れる日付。対象外の箇所で同じ関数を使っていて、一緒に変わってしまうときは、対象外の側を今のままに保つ
* pro/ の生成（`pro_pages`）が live/ と同じ並びや日付の関数を使っているかは確かめていない（要確認）。共用していても、pro/ の出力はこの指示では変えない

手順

1. `assets/live.js` と live/ の生成（`scripts/generate_live_pages.py`・`scripts/lib/live.py`。要確認）で、トップの行・「他の対局」の並びと日付の今の作り（関数名と行番号）を確かめ、ログの経過に書く。前提の「今の形」と食い違えば止まる。pro/ の生成と共用している関数があれば、関数名を書く
2. 決定と前提のとおりに直す。日付の幅の書き方にテストを足す（同じ日・同じ年・年をまたぐ）。全件で生成し直し、変わった対局ページの数と、最初と最後の日付が違う対局の数を報告する。後者は CHAT-1203-PRP-48 の比べの表の数（そのログの `## 報告` か経過から引用する）と比べる。直した後の表示の例を、同じ日・同じ年・年をまたぐの3種類について1件ずつ、URL の path と表示で書く
3. docs/notes/live-page-design.md（並び・ページの日付・2-8 のトップ・「他の対局」の節）と docs/decisions/live.md に、この決定を書く。追記先の今の内容を読み、同じ趣旨の古い記述は置き換える。矛盾していて、どちらが正しいか判断が要るときだけ止まる。#695 に、この指示の Chat-Ref・決定・live/ 側の直しと、pro/ 側が残っていることをコメントする（本文・状態・ラベルは変えない）。作業ブランチのプレビューを用意して止まる

止まる条件

* 前提の「今の形」が実物と食い違う
* 同じ論点（#695・live/ の日付の並び）について、ほかのセッションが着手中のコメントを書いている
* 生成し直した差分に、対象外の箇所（段のカード・タイトル戦と期の行・ヒーロー・pro/ のページ）の変更が含まれる。ただし生成時刻など、毎回変わる行は除く
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* 未マージの work/ ブランチが、`assets/live.js`・live/ の生成・docs/notes/live-page-design.md の同じ関数や節を変えている、または取り込みで衝突する。同じファイルの別の箇所の変更なら止まらず、ログに書く

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-LVP-75.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- Chat-Ref の重複: `git log --all --grep="CHAT-1203-LVP-75"` は0件。`LVP` は既存の系列（LVP-74 まで）で、最初の指示ではない
- 作業ブランチ: work/1203-lvp はローカル・リモートとも無し → `git checkout -b work/1203-lvp origin/cloudflare`
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0. 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致

## 報告

- 状態: 作業中
- ブランチ: work/1203-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1203-lvp/docs/logs/CHAT-1203-LVP-75.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-lvp
- 確認用URL: なし
- マージ: 未
- issue: #695
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8e17f69e）: https://github.com/retroeater/mj-logs/tree/main/guide/8e17f69e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00c214b7.md

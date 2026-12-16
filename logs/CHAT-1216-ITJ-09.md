# CHAT-1216-ITJ-09

- 着手日時: 2026-12-17
- 対象issue: #415
- ブランチ: work/1216-itj
- 着手時HEAD: 0dea176a25

## 指示

【Claude作成】Claude Code 向け指示：表記ゆれの走査を「読めないブックがあれば失敗で終わる」形に直し、R_候補を走査から外し、走査し直して #415 を閉じる
Chat-Ref: CHAT-1216-ITJ-09
マージ: 承認済み（チャットで）。ただし「止まる条件」のマージの条件を1つでも満たさなければマージせずに止まる（ワークフローとスクリプトの変更。平野さんがこの条件でのマージを単独の問いで認めた。#372 の例外）。報告の「マージ」の項に、入れた範囲（`<前>..<後>`）を書く
貼る時機: 12/17 の毎朝の運行（run-daily。SNS ブックの更新を含む）が成功した後（平野さんが【2】ID の B1895 の行を消した後の更新で、【3】画像取得の行も消えるのを待つため）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1216-itj を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1216-itj の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1216-itj を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#415 を閉じる。CHAT-1215-ITJ-08 の報告で分かった3点に手を当てる。
- 走査（`check-sheets-reader.yml` の入力 `variants`）が、混み合い（HTTP 429）でブックやタブを読めなくても success で終わり、ITJ-07 の走査が不完全なまま見落とされた
- SNS ブックの「一覧に無い」古い行（B1895）に「桜井良輔」が残っていた
- R_候補「鳳凰_連盟ニュース」の E 列（紙面の名前）に、字体違いの表記が残る

走査を直してから走査し直し、残る組が見込みどおりなら #415 を閉じる。

### 決定（2026-12-16、平野さん）
- SNS ブックの【2】ID の B1895 の行（「一覧に無い」の古い「桜井良輔」）は、平野さんが手で消す。【3】画像取得の行は、次の朝の更新で【2】に合わせて消えるのを待つ
- R_候補は出典の写し（Claude API の Web 検索で作った候補と、紙面のままの名前）なので、表記ゆれを直す対象にしない。走査の見込みから外す
- `variants` 付きの走査で、読めないブック・タブがあれば、間を置いて読み直す。それでも読めなければ失敗で終わる（入力なしのふだんの確かめの動きは変えない）。この直しは #415 を閉じるこの指示に含める
- この指示のマージは「止まる条件」のマージの条件ですべて確かめられたら行う

### 前提（チャット側。平野さんの決定ではない）
- 今の作り（チャット側が cloudflare cf5fc3b2 で読んだ。着手時に確かめ直し、食い違えば止まる）: `scripts/check_sheets_reader.py` の `main()` は、どのブックが読めなくても最後に `return 0` を返す（認証の失敗だけ `return 1`）。`check_book()`（278行）は、ブックやタブの読み込みの失敗を「失敗: …」として表に書くだけ。`VARIANTS_SKIPPED` に3冊（AIボット・R_検証・孤立牌の比較）がある
- チャット側の判断: R_候補は `VARIANTS_SKIPPED` に足して、`variants` の走査では読まない（ITJ-02 の外すブックと同じ扱い）。理由を1行コメントに書く。入力なしの確かめでは今までどおり読む
- チャット側の判断: 読み直しの回数と間隔は、Sheets API の上限（1分あたりの読み取り）に合わせて Code が決めてよい。読めなかったブック・タブの名前は表と終わりの一覧に出す。`variants` のときだけ、1つでも読めなければ 0 でない終了コードで終える
- 走査の見込み: 字体違いの表記の組は、「別名」の3行（日髙志穂・松嶋桃花・髙橋信夫。2026-12-14 に残すと決めたもの）の3組だけ。「桜井良輔」の組は消える（「タイトル」F2769・「連盟プロ以外」A534・SNS【1】は直し済み、【2】【3】の B1895 は消えたはず、R_候補は読まない）
- 平野さんが【2】の B1895 の行を消したかは、チャット側では確かめていない（着手時に走査の結果で確かめる）
- ITJ-08 のログと決定は cloudflare に入っている（work/1215-itj-close は差0）

## 手順
1. #415 に着手中のコメントを残す（本文・状態・ラベルは変えない）。12/17 の run-daily の SNS ブックの更新が成功したことを確かめる。「前提」の今の作りを確かめる。
2. `check_sheets_reader.py` に、`variants` のときの読み直しと失敗での終了を入れ、R_候補を `VARIANTS_SKIPPED` に足す。テストを足す（読めないブックがあれば読み直す／読み直しても読めなければ 0 でない終了コード／入力なしなら今までどおり 0 で終わる／R_候補は `variants` で読まない）。足したテストは、変更前のコードでは落ちることを確かめる。`docs/notes/github-actions.md` と `docs/notes/sheets-reader.md` の check-sheets-reader の記述を直す。
3. 作業ブランチで手動実行を2回（入力なし・`variants` あり）行い、結果をログの `## 経過` に表で全部書く。CLAUDE.md の自己レビューの後、下の条件を満たせばマージする。`variants` の結果が見込みどおりなら、#415 に締めのコメントを書く（入れた Chat-Ref の一覧 ITJ-01〜09、残した別名の3行、R_候補を外した理由、「やらない」にした提案と理由へのリンク）。`状況:` のラベルがあれば外してから閉じる（CLAUDE.md「issueの着手ルール」）。

## 止まる条件
- 「前提」の今の作りが実物と違う
- 12/17 の run-daily の SNS ブックの更新が成功していない
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が、`check_sheets_reader.py`・`check-sheets-reader.yml` の同じ関数・同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- セッションからの手動実行が 403 で拒まれた: 平野さんに https://github.com/retroeater/mj/actions/workflows/check-sheets-reader.yml の「Run workflow」（ブランチは work/1216-itj、入力は手順3の2通り）を頼む文を報告に書いて止まる
- `variants` の走査で、読み直しても読めないブック・タブが残った: マージせず、読めなかったものを書いて止まる（#415 は閉じない）
- `variants` の走査で、「別名」の3組のほかに字体違いの組が残った（【2】【3】の B1895 の「桜井良輔」を含む）: コードの直しは条件を満たせばマージしてよい。ただし #415 は閉じずに、残った組を全部書いて止まる
- マージの条件（1つでも外れたらマージせずに止まる）:
  - `python3 -m unittest discover -s scripts/tests` がすべて通る
  - 入力なしの手動実行の出力の形と終了コードが、変更前と同じ（タブごとの行数が2回の実行で食い違ったら、件数を書いて止まる）
  - `variants` ありの手動実行で、走査の対象のブック・タブがすべて読めた
  - 差分の範囲が `scripts/check_sheets_reader.py`・`.github/workflows/check-sheets-reader.yml`・`scripts/tests/`・`docs/notes/github-actions.md`・`docs/notes/sheets-reader.md`・`docs/decisions/`・`docs/logs/` に収まる
- シートの値を直す必要が出た（直さない。シートは読むだけ）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- マージ後の check-run の失敗は、今回の変更によるものなら止まる。無関係なら原因を報告に書いて残りを進めてよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（決定は docs/decisions の分野のファイルへ）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-ITJ-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ff6a684e）: https://github.com/retroeater/mj-logs/tree/main/guide/ff6a684e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff6a684e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff6a684e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff6a684e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff6a684e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff6a684e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ff6a684e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0dea176a.md

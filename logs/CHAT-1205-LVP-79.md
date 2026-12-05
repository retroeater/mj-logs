# CHAT-1205-LVP-79

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-lvp
- 着手時HEAD: 9e1d2b2

## 指示

【Claude作成】Claude Code 向け指示：live/ に実況・解説だけの絞り込み `?staff=<名前>` を足す
Chat-Ref: CHAT-1205-LVP-79
マージ: 承認済み（チャットで）。ただし下の「止まる条件」の機械的な確かめがすべて通ったときに限る。1つでも通らなければマージせず判断待ちで止まる（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の例外 #372）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
pro/ の個別ページの「すべての実況・解説（N件）」の行き先で、その人が実況・解説として出た行だけを出せるようにする（今は `?q=<名前>` の全文検索で、対局者として出た回も混ざり、N と行の数が合わない）。

### 決定（2026-12-05、平野さん）
- live/ に実況・解説だけの絞り込みを今足す（PRP〈#641〉のチャットからの相談への答え）
- URL の形は `?staff=<名前>`（対局者の `?player=<名前>` と対にする）。以前に廃止した `?staff=` の名前を、この意味で使い直す
- マージは、下の機械的な確かめがすべて通ればしてよい

### 前提（チャット側。平野さんの決定ではない）
- 今の `?player=<名前>&from=<ページ>` の作り（行の `data-players`、トップで絞り、`from` のページを除く、検索欄を書き換えると全文検索に戻る。docs/notes/live-page-design.md の「他の対局」の節と検索欄の節）を、そのまま実況・解説に写す形を想定している。`?staff=` も `?from=` を同じに受ける（pro/ からのリンクは `from` を付けない）
- 行に持たせる実況・解説の名前は、個別ページの「実況・解説」の節・pro/ の放送対局の役と同じ元（複数の卓を続けて配信した動画は卓ごとの実況・解説〈`split_table_staff()`〉、別名は現在名）にする想定（要確認。`data-players` と同じ名前の持ち方にそろえる）
- 件数の文・0件の文・見出しなど見た目は `?player=` のときの形にそろえ、新しい見た目は作らない
- 決まったら PRP（pro/ の担当）がリンクを `?staff=` に替える。pro/ はこの指示では変えない

## 手順
1. 今の `?player=` の実装（生成・トップの JS・テスト・docs）を読み、上の前提が実物と合うかを確かめる。食い違い（例: 実況・解説の名前を行に持たせる元が卓ごとと別、`?staff=` が今もどこかで使われている）があり、どちらに寄せるか判断が要るときは止まる。#695 に着手のコメントは不要。#641 に、この指示の Chat-Ref と「live/ に `?staff=` を足す」旨の着手のコメントを書く（本文・状態・ラベルは変えない）
2. `?staff=<名前>`（と `?from=`）を実装する。テストを足す（実況だけ・解説だけ・同じ動画で対局者と実況を兼ねる・卓ごとの実況・解説・`from` の除外・`?player=` と `?q=` と `?name=` が変わらない）。作業ブランチで live/ を作り直し、下の確かめをする
   - 実況・解説として出る全員について、`?staff=<名前>` で出る行の数と、生成側で数えたその人の実況・解説の件数（pro/ の放送対局の役と同じ元）が一致する。全員分を表（名前・件数・行の数）でログに書く（「略」にしない）。PRP-80 がマージ済みなら、pro/ の「すべての実況・解説（N件）」の N とも突き合わせ、ずれた人を表に書く
   - `?player=`・`?q=`・`?name=` の結果（何人かの見本で行の数）が変更の前後で同じ
3. docs/notes/live-page-design.md（検索欄の節・URL のパラメータの行「古い `?title=` `?staff=` は廃止した」を含む）と docs/decisions/live.md（この Chat-Ref の節）に書く。追記先の今の内容を読み、同じ趣旨の古い記述は置き換える。矛盾していて、どちらが正しいか判断が要るときだけ止まる。確かめが全部通れば cloudflare へマージし、マージの後に cloudflare で live/ を作り直す。#641 に、行き先の URL の形（`../../live/?staff=<名前>` など pro/ から使う形）をコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件（1つでも当たればマージせず判断待ちで止まる）
- 手順1の前提の食い違い、同じ論点の open issue、他セッションの着手中コメント
- 手順2の件数の表で、1人でも行の数と件数が合わない（ずれの理由が分かっていても止まる）
- `?player=`・`?q=`・`?name=` の結果が変わった
- テスト、check-run、`Workers Builds: mj` のどれかが失敗
- 作業ブランチでの生成の差が live/ の外に出た、または live/ の中でも行を持つページ（トップなど）・JS・テスト・docs で説明できない差がある（差のあるファイルの数と種類をログに書く）
- 未マージの work/ ブランチが同じ生成の関数・トップの JS の同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所なら止まらずログに書く。特に未マージの work/1205-prp〈PRP-80〉）。両方の変更が両立する衝突（追記どうし・隣り合う行）の docs は、両方を残して解いてよい。解いた後の該当箇所をログに引用する
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- マージの後の自動の再生成（regenerate-page.yml）で、live/ 以外のページに差が出るのは、ほかのシート側の変更の反映なら止まらずログに書く

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-LVP-79.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: 無し（`git fetch --unshallow` の後に `git log --all --grep`）。LVP は既存のチャットの79番で、識別子の重複の確認は対象外
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: work/1205-lvp はローカル・リモートとも無かったので `git checkout -b work/1205-lvp origin/cloudflare`（9e1d2b2）
- 0: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- #641: open。最後のコメントは PRP-80 のマージ（2026-12-05T05:20）で、他セッションの着手中は無い。着手コメントを書いた
- 同じ論点の open issue: 無し。近いのは #705（live/ の検索欄に人名の候補を出すか検討）で、候補の出し方の検討。`?player=` を実況・解説に広げる案が論点の1つに挙がっているだけで、絞り込みの URL を決めたものではない
- PRP-80: cloudflare にマージ済み（9e1d2b266）
- 未マージの work/ ブランチ: `scripts/generate_live_pages.py`・`assets/live.js`・`scripts/tests/test_live_pages.py`・`scripts/tests/js/`・`docs/notes/live-page-design.md`・`docs/decisions/live.md` を変えているものは無い（各ブランチの `git diff --stat origin/cloudflare...<branch>`）

### 手順1: 今の `?player=` の実装と前提の突き合わせ

- 生成（`scripts/generate_live_pages.py`）: トップの行は `build_page_row(with_data=True)` が `data-info`（全文検索）と `data-players`（`page.people("players")` の現在名、「、」区切り）を持つ。個別ページの「すべて見る」は `player_search_href()` で `?player=<名前>&from=<ページ>`
- JS（`assets/live.js`）: `?player=` があれば `playerFilter = {name, from}`、行の `data-players` に名前があり、行の href が `from` でない行だけを出す。欄を書き換える・Esc・消すボタンで全文検索に戻る。0件の文は全文検索と同じ「該当する対局はありません」。URL は `replaceState` で `?player=&from=` を保つ
- pro/ の役（`generate_pro_pages.page_roles()`）: 実況・解説は `page.people("casters")`・`page.people("commentators")` の現在名。`Page.people()` は `video_people()` を通り、複数の卓を続けて配信した動画は `split_table_staff()` の卓ごとの実況・解説（`video.table_people`）を使う。別名は現在名（`Resolved.current`）。`data-players` と同じ `Page.people()` なので、行に持たせる実況・解説の名前を同じ元にできる（前提のとおり）
- pro/ の「すべての実況・解説（N件）」は今 `/live/?q=<名前>`、N は全文検索の件数（`live_cards()` の `count`）。「すべての放送対局」は `/live/?player=<名前>`（`from` なし）。`from` が空なら JS は除くページが無い（`entry.href !== ''`）ので、`?staff=` も `from` なしで全件になる
- `?staff=` の今の使い道: リポジトリ（docs/logs を除く）で `staff=` は docs/notes/live-page-design.md の「古い `?title=` `?staff=` は廃止した」の1行だけ。workers/・`_redirects` にも無い。使い直してぶつかるものは無い
- テスト: 生成は `scripts/tests/test_live_pages.py`（`data-players` は `TopRowsTest.test_row_players_and_data`）。`assets/live.js` のテストは無い。JS のテストは `scripts/tests/js/*.test.js`（node --test、check-assets.yml で回る。今は log.js だけ）
- この環境にシートの鍵は無いので、live/ の作り直しは `regenerate-page.yml` の手動実行（作業ブランチ）で行う
- 前提との食い違い: 無し

## 報告

- 状態: 対応中
- ブランチ: work/1205-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1205-lvp/docs/logs/CHAT-1205-LVP-79.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-lvp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9e1d2b26）: https://github.com/retroeater/mj-logs/tree/main/guide/9e1d2b26

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e1d2b26/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e1d2b26/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e1d2b26/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e1d2b26/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e1d2b26/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e1d2b26/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md

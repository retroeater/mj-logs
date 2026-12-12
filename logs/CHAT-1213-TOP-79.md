# CHAT-1213-TOP-79

- 着手日時: 2026-12-13
- 対象issue: #756
- ブランチ: work/1213-top
- 着手時HEAD: 5a09204de5

## 指示

【Claude作成】Claude Code 向け指示：#756 の項目 13（道場部ゲストの「もっと見る」を押し切るまでの DOM の検査を足し、残った文字列の検査2行を外す）
Chat-Ref: CHAT-1213-TOP-79
マージ: 承認済み（条件つき）。差分が scripts/tests/ の下（とログ・決定）だけの指示のため（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の 2026-12-08 の例外。docs/notes/branch-operations.md「「マージ: 承認済み（条件つき）」の範囲」）。下の「止まる条件」に1つでも当たればマージせずに止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。work/1213-top は CHAT-1213-TOP-78 で使いマージ済み（要確認）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#756 の項目 13（CHAT-1213-TOP-77 のコメント 7661441760）を片付ける。道場部ゲストの「もっと見る」を最後まで押し切る件を `scripts/tests/js/top_days_info.test.js` に足し、`scripts/tests/test_top_page.py` の `test_dojo_more_adds_later_days` に残っている、top.js のソースの文字列の `assertIn` 2行を外す。

### 決定（2026-12-13、平野さん）
- #756 の項目 13 を進める（同じ論点の続きが4本を超えることを承知のうえで。チャット側は「進めない」を推奨した）
- 以前の決定: docs/decisions/top.md の 2026-12-12（CHAT-1212-TOP-73）の節（top.js の DOM の動きは fake_dom.js で検査してよい）、2026-12-11（CHAT-1211-TOP-68・69）の節（道場部ゲストの「もっと見る」は次回より後のゲストのいる日を3日ずつ、尽きたらボタンを消す）

### 前提（チャット側。平野さんの決定ではない）
- 未マージの work/ との重なり（2026-12-13 08:20、チャット側が REST の compare で確かめた）: `scripts/tests/test_top_page.py`・`scripts/tests/js/top_days_info.test.js`・`scripts/tests/js/fake_dom.js`・`assets/top.js` を変えている未マージのブランチは無い（前回まであった work/1212-srv は一覧に無かった）。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直す
- 続きの指示の本数: #756 の検査の続きは CHAT-1213-TOP-75 → 76 → 77 → 78 → この指示（79）で5本目。チャット側の回答: 平野さんが進めると決めた（上の決定）。この指示で打ち切れるよう、2行を外せなかったときも足した検査はマージしてよいことにした（下の止まる条件）
- 足す件（#756 のコメント 7661441760 の項目 13 のとおり。要確認）: data-step を 3 にして、(i) 次回より後が12日の件（押すたびに出ている日の数とボタンの状態を最後まで並べて比べる: 1→4→7→10→12、最後にボタンが消える） (ii) 次回より後が8日の件（1→4→7〈ボタンあり〉→8〈ボタンが消える〉）
- 落とすべき変え方（同じコメントのレビューの例）: (a) `count += count < 4 ? Number(list.dataset.step) : 2`（2回目から2日ずつ） (b) `… .length <= (count > 1 ? count + 1 : count)`（押した後に1日だけ残るときにボタンが消える）。TOP-76・77 で見つかった `count += 3` 固定・`<= count + 1` も引き続き落ちること
- 外す対象: `test_dojo_more_adds_later_days` の `assertIn` 2行（`count += Number(list.dataset.step)`・`more.hidden = !next || laterDayKeys(today, rowKeys).length <= count`）と、2行を残す理由のコメント。`laterDayKeys`・`nextDayKeys` の `run_js` の確かめは残す
- 進め方の提案（Code が実物に合わせてよい）: 押すたびの日数とボタンの状態を、件ごとに1つの配列で期待値と比べる形にする（押した回数ごとの穴を残さないため）

## 手順
1. 上の前提を実物（`top_days_info.test.js`・`test_top_page.py`・`assets/top.js` の道場部ゲストの「もっと見る」、#756 のコメント 7661441760）で確かめ、食い違えば止まる
2. (i)(ii) の件を足す。足す前に、`assets/top.js` を (a)(b) と `count += 3` 固定・`<= count + 1` にそれぞれ一時的に変えたときの今の検査の結果を、足した後に同じ変え方で落ちることを確かめる（4つの変え方と結果を表にしてログの `## 経過` に書く。変えた top.js はコミットしない）。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す
3. 差分のレビュー（docs/notes/self-review.md）で、2行が固めていた箇所に足した後の検査でも落ちない、本番の動きが変わる変え方が無ければ、2行と理由のコメントを外す。見つかれば2行は残し、理由のコメントをその穴に合わせ、穴を #756 に新しい項目として書く。どちらの場合も、#756 に済んだこと・残ったことをコメントする（本文・状態・ラベルは変えない。issue は閉じない）

## 止まる条件
- 前提が食い違う（足す件・外す対象が見込みと違う、#756 が Open でない、他セッションの着手中コメントがある 等）
- 差分が scripts/tests/ の下・docs/logs・docs/decisions の外に及ぶ、または本体のコード（assets/・生成スクリプト・生成物）を変える必要が出た: マージせずに止まる
- `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
- 足した検査が、手順2の4つの変え方のどれかで落ちない
- （止まらない）手順3で2行を外せなかったとき: 足した検査と書き直したコメントはマージしてよい（2行は残す）。状態は「完了」とし、外せなかった理由と穴を「判断が必要なこと」に書く
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-79.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5a09204d）: https://github.com/retroeater/mj-logs/tree/main/guide/5a09204d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/335a729d.md

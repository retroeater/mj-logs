# CHAT-1213-TOP-81

- 着手日時: 2026-12-13
- 対象issue: #756
- ブランチ: work/1213-top
- 着手時HEAD: c678d41e5e

## 指示

【Claude作成】Claude Code 向け指示：#756 の項目 14（道場部ゲストの「もっと見る」を日数の表と年またぎで検査し、残った文字列の検査2行を外す） Chat-Ref: CHAT-1213-TOP-81 マージ: 承認済み（条件つき）。差分が scripts/tests/ の下（とログ・決定）だけの指示のため（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の 2026-12-08 の例外。docs/notes/branch-operations.md「「マージ: 承認済み（条件つき）」の範囲」）。下の「止まる条件」に1つでも当たればマージせずに止まる 貼る時機: CHAT-1213-TOP-80 のマージの後（同じ作業ブランチ work/1213-top を使うため。0章で、TOP-80 のマージのコミットが origin/cloudflare にあることを確かめ、無ければ何もせず止まる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1213-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。CHAT-1213-TOP-80 でマージ済みになっている見込み（要確認） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#756 の項目 14（CHAT-1213-TOP-79 のコメント 7662152783）を片付ける。道場部ゲストの「もっと見る」の DOM の検査を、日数の表と年をまたぐ件で広げ、`scripts/tests/test_top_page.py` の `test_dojo_more_adds_later_days` に残っている top.js のソースの文字列の `assertIn` 2行を外す。#756 の検査の続きはこの指示で終える。
決定（2026-12-13、平野さん）

* #756 の項目 14 を進める。一度だけ試す（チャット側は「ここで打ち切る」を推奨した）

前提（チャット側。平野さんの決定ではない）

* 未マージの work/ との重なり（2026-12-13 09:02、チャット側が REST の compare で確かめた）: 変えるファイルを変えている未マージのブランチは work/1213-top（CHAT-1213-TOP-79・80。この指示の前にマージされる見込み）だけ。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直す
* 続きの指示の本数: #756 の検査の続きは CHAT-1213-TOP-75 → … → 80 → この指示（81）で7本目。チャット側の回答: 平野さんが一度だけ試すと決めた。この指示で打ち切れるよう、2行を外す基準を下のとおり有限にし、外せなかったときも足した検査はマージしてよいことにした
* 足す件（#756 のコメント 7662152783 の項目 14 の案。要確認）: (i) 次回を含めて 0〜20 日と、今日のゲストの有無の組の表で、押すたびに出ている日の数が min(1+3k, 日数) になり、日数 <= 1+3k で「もっと見る」が消えること (ii) 年をまたぐ件（今日 12-30、次回以降が 12-31・01-02〜01-05 → 1→4→5 で消える。日付は Code が実物に合わせてよい） (iii) 今日0人の面で最後まで押す件
* 2行を外す基準（チャット側の判断）: 「残した2行が捕まえる変え方のうち、次回を含めて 0〜20 日・年をまたぐ面・今日0人の面のどこかで本番の動きが変わるものを、足した後の DOM の検査がすべて捕まえる」こと。20日より多い面でだけ変わる変え方は対象外とし、その上限を `test_dojo_more_adds_later_days` か足した件のどちらかに `簡略化:` の1行で残す（道場部ゲストの予定は3週間ほど先までなので、docs/notes/top-page.md「道場部ゲスト」。要確認）。行の末尾に条件を足す変え方のように、残した2行でも落ちないものは基準の外（2行を外しても検査は弱くならない）
* 外す対象: `test_dojo_more_adds_later_days` の `assertIn` 2行と、2行を残す理由のコメント。`laterDayKeys`・`nextDayKeys` の `run_js` の確かめは残す

手順

1. 上の前提を実物（`top_days_info.test.js`・`test_top_page.py`・`assets/top.js` の道場部ゲストの「もっと見る」、docs/notes/top-page.md「道場部ゲスト」、#756 のコメント 7662152783）で確かめ、食い違えば止まる
2. (i)〜(iii) の件を足す。#756 のコメント 7662152783 と CHAT-1213-TOP-76・77・79 のログに出た変え方（`count += 3` 固定・`<= count + 1`・(a)(b)・閾値 7 と 10 の変え方・年をまたぐ `Set(…filter(k > todayKey))` の変え方）を `assets/top.js` に一時的に入れ、足す前と足した後の結果を表にしてログの `## 経過` に書く（変えた top.js はコミットしない）。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す
3. 差分のレビュー（docs/notes/self-review.md）で、上の基準に当たる捕まえ損ねが無ければ、2行と理由のコメントを外し、20日の上限を `簡略化:` の1行で残す。基準に当たる捕まえ損ねが見つかれば2行は残し、理由のコメントを `簡略化:` の1行（穴と次の一手）に短くする。どちらの場合も、#756 に済んだこと・残ったことをコメントする（本文・状態・ラベルは変えない。issue は閉じない）

止まる条件

* 前提が食い違う（足す件・外す対象・道場部ゲストの予定の範囲が見込みと違う、#756 が Open でない、他セッションの着手中コメントがある 等）
* 差分が scripts/tests/ の下・docs/logs・docs/decisions の外に及ぶ、または本体のコード（assets/・生成スクリプト・生成物）を変える必要が出た: マージせずに止まる
* `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
* 足した検査が、手順2の変え方のうち基準に当たるもの（0〜20 日・年をまたぐ面・今日0人の面で本番の動きが変わるもの）のどれかで落ちない
* （止まらない）手順3で2行を外せなかったとき: 足した検査と短くしたコメントはマージしてよい（2行は残す）。状態は「完了」とし、外せなかった理由と穴を「判断が必要なこと」に書く
* （止まらない）レビューの上限（self-review.md「収束」）の後の直しが、コメントの文言だけのとき: レビューを受けていない旨をログに書いたうえでマージしてよい（TOP-79・80 の繰り返しを避けるため）。検査の中身・期待値を変える直しなら止まる
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-81.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態:
- ブランチ:
- ログ:
- 比較URL:
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3683778d）: https://github.com/retroeater/mj-logs/tree/main/guide/3683778d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3683778d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

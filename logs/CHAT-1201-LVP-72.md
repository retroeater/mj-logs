# CHAT-1201-LVP-72

- 着手日時: 2026-12-01
- 対象issue: #690
- ブランチ: work/1130-lvp-690
- 着手時HEAD: d9b15f457

## 指示

【Claude作成】Claude Code 向け指示：LVP-70 の続き（#690 の title/ と live/ の期ページの相互リンクを cloudflare へマージし、live/・title/ を作り直して本番で確かめる）
Chat-Ref: CHAT-1201-LVP-72
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-lvp-690 への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。CHAT-1130-LVP-70 の続きなので、リモートの work/1130-lvp-690 を使う（LVP-70 のログがある。マージ済みでないことを `git merge-base --is-ancestor origin/work/1130-lvp-690 origin/cloudflare` が偽であることで確かめる。真なら止まる）。origin/cloudflare を取り込んでから始める（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
平野さんが LVP-70 のプレビューを見てマージを認め、12/1 の月次の URL 検査も取り終えた。#690 の直しを cloudflare へマージし、live/ と title/ を作り直して本番で確かめ、#690 を閉じる。

### 決定（2026-12-01、平野さん）
- LVP-70 の直し（両ページの末尾の節。title/ 側「…の放送対局」、live/ 側「…の決勝結果」）でマージしてよい
- マージの前提だった 12/1 の月次の URL 検査は取り終えた（SEO 系列 CHAT-1201-SEO-26。fetch-gsc の実行 46559361625 が success、結果は cloudflare の docs/gsc/inspect/2026-12-01.csv〈b1334f2e0〉）
- 作業ブランチの確かめ用の生成物（d62ec4e12・d1f5492fa）は戻し、マージの後に cloudflare で live/ と title/ を作り直す（LVP-70 の報告のとおり）

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-01 15:0x JST に REST で見た状態: work/1130-lvp-690 は cloudflare より8コミット先、78コミット後れ。進行中の実行は無かった
- 取り込みで衝突したら、cloudflare の今の形を土台に LVP-70 の変更を通し直す（LVP-71 の取り込み〈4dac4eeff〉・LVP-66 の代わりの画像などが入っている）
- 内部リンクの効き目は、次の月次の URL 検査（1/1 の予定）で見る（SEO 系列の伝言）。この指示では触らない
- #690 に残る作業が無ければ閉じる。SEO 系列の案B のうち #690 で済まない部分（前後の期・決勝メンバーへのリンクなど）は SEO 系列が扱うので、閉じるコメントにそう書く（起票はしない）

## 手順
1. origin/cloudflare を取り込み、確かめ用の生成物（d62ec4e12・d1f5492fa）を戻す。テストと check-assets.yml を通し、cloudflare へマージする
2. cloudflare で live/ と title/ を作り直す（Workers Builds の成功まで）。全ページで変わったのが期ページ（と、その日のデータの変化）だけであることを差分で確かめる。本番で title/judan/43.html の「放送対局」の節から live/judan/43.html へ、live/judan/43.html の「決勝結果」の節から title/judan/43.html へ行けること、片方にしか無い期（title/judan/1.html・live/tatsujin/4.html）にリンクが出ないことを確かめる（数ページまで、UA に `mj-internal`）
3. #690 に結果を書いて閉じる（前提のとおり）。docs/decisions/live.md・title.md に、12/1 の URL 検査の後にマージしたことを足す

## 止まる条件
- 他セッションの着手中コメントが #690 にあり、まだ終わっていない
- 取り込みの衝突の解き方に判断が要る（cloudflare の今の形と LVP-70 の変更のどちらを取るか決まらない）
- 作り直しで、期ページのほかに変わるページがあり、その日のデータの変化として説明できない
- 未マージの work/ ブランチが title/・live/ の期ページの生成の同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。work/1101-prp-pub の対局ページの選手のカードの行き先は、期ページの生成と重ならない限り止まる理由にしない）
- テスト・check-assets.yml が今回の変更で落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい。自分の変更で落ちると分かっているテストは直してよい）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-LVP-72.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 040ca336）: https://github.com/retroeater/mj-logs/tree/main/guide/040ca336

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/040ca336/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

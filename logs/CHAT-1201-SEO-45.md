# CHAT-1201-SEO-45

- 着手日時: 2026-12-01
- 対象issue: なし
- ブランチ: work/1201-seo-hnd2
- 着手時HEAD: 4ebe46c09

## 指示

【Claude作成】Claude Code 向け指示：SEO 系列（2026-11-13〜12-01 のチャット）の申送り。時機を待つ指示・予約の文面・長い run の指示の分け方の3件を chat-routines.md に足す
Chat-Ref: CHAT-1201-SEO-45
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい〈変えるのは docs/notes/chat-routines.md・docs/notes/handover-archive-2026.md・docs/decisions/operations.md・docs/logs だけ〉
貼る時機: いつでも（CHAT-1201-SEO-43 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/1201-seo-hnd2〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-seo-hnd2 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-seo-hnd2 を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-seo-hnd2 origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで docs/decisions/*.md・docs/logs/・docs/notes/handover-archive-2026.md の末尾の追記どうし、または両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SEO 系列のチャット（2026-11-13〜12-01、CHAT-1113-SEO-28〜CHAT-1201-SEO-43）の振り返りの知見のうち、手順に落とせる3件を docs/notes/chat-routines.md に足し、事例を archive に書く。CHAT-1201-SEO-44 は送る前に差し替えた（振り返りのレビューで知見が増えたため。欠番）。

### 決定（2026-12-01、平野さん）
- このチャットはここで終える。申送りの後、SEO 系列は新しいチャットで続ける（1/1 の URL 検査の確認も新しいチャットで行う）

### 知見 → 選んだ層 → 理由（チャット側の案）

| # | 知見（起きたこと） | 選んだ層 | 理由 |
|---|---|---|---|
| 1 | 12/1 に貼る CHAT-1201-SEO-26 を 11/13 に前もって作り、引継ぎ文に「発行済み」と書いて新しいチャットへ渡した。12/1 には平野さんの手元にも新しいチャットにもファイルが無く、作り直した（雛形の版も進んでいた） | ガイド文（docs/notes/chat-routines.md「期日とカレンダー」の予約の項目） | 計算的センサー（テスト・hook・ワークフロー）は、チャット側がいつ指示文を作り、どのチャットが持っているかを見られない。推論的センサー（Code の着手前の確認）は貼られた後にしか働かず、ファイルが無いことは Code の手前で起きる。予約が届いたときに作る、という順序の規則として予約の項目に書くのが唯一の置き場 |
| 2 | 予約が届いたとき（12/1 10:00・14:45）に、最新のガイド・preferences・カレンダーの予定の説明を読み直さなかった（同じ日に足された規則。予約の文面の「(1) mj-logs を git pull し…」から始めた）。結果、12/1 10:00 の予定「SEO-26 を貼る」を【済】にせず、2027-01-01 の予約を 10:00 に置き、カレンダーにも作らなかった（振り返りのレビューで気づいて直した） | ガイド文（同じ予約の項目。予約の文面の書き方の規則にする） | 計算的センサーは予約（チャット側のツール）の文面も届いた後の動きも見られない。推論的センサー（Code）も同じ。読み直しの規則は既にあるのに同じ日に守られなかったので、規則の内容ではなく書き方を変える（chat-routines.md「申送り」の「規約が守られないときは書き方を疑う」）: チャットが届いたときに実際に読むのは予約の文面なので、文面の1行目に読み直しを書かせる |
| 3 | 約3.3時間かかる run（fetch-gsc の inspect-monthly）を起動する指示に、終わった後のまとめまで入れ、平野さんに「所要は約3.3時間」と伝えた。Code の待機の上限は15分なので、まとめは必ず次の指示に回る形だった（実際に SEO-26 は判断待ちで止まり、SEO-42 を出した） | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」の待機の項目の近く） | 計算的センサーは指示文の中身（run の所要の見込みと待機の上限の関係）を見られない。推論的センサー（Code）は上限で止まって「未確認の項目」に回す今の動きで足りているが、平野さんへの見込みの伝え方と指示の分け方はチャット側でしか直せない |

### 前提（チャット側。平野さんの決定ではない）
- 文案（チャット側の案。実物に合わせて変えてよい。同じ趣旨が既にあれば統合し、足さない）:
  - #1: 「時機を待つ指示文は前もって作らず、予約が届いたときに最新の雛形で作る。引継ぎ文には、まだ貼られていない指示を『発行済み』と書かず、作り直す前提で目的・決定・前提の要点を書く（CHAT-1201-SEO-26 を 12/1 に作り直した）」
  - #2: 「予約（send_later）の文面は、1行目に『最初に、最新のガイド（chat-side-operations.md・chat-routines.md）・メモリーの preferences・対応するカレンダーの予定の説明を読み直す』と書いてから、確かめること・伝えることを書く（届いたチャットが実際に読むのは文面で、文面の手順から始めて読み直しを飛ばした。2026-12-01、SEO 系列）」。今の「届いたらほかの作業より先に…読み直し」の文の直後に置く
  - #3: 「待機の上限（15分）を超えると分かっている run を起動する指示は、起動と内訳の記録までを範囲にし、結果を読む・まとめる指示は run が終わる時刻の予約が届いてから作る。平野さんには『Code は起動して15分ほどで戻り、run は約◯時間続く』と伝える（CHAT-1201-SEO-26 は 3.3時間の run にまとめまで入れ、判断待ちで止まった）」。今の「待機の上限15分の例外」の項（全ページの再生成などを45分まで延ばす）の近くに置き、食い違わないこと（45分に収まるものは延長、収まらないものは分ける）
- 足さなかった知見（申送りの記録に1行書く。規則は足さない）: CHAT-1114-SEO-29 で、ガイド文に規則を足す指示に「知見 → 選んだ層 → 理由」の表を入れ忘れ、Code が着手前に止まった（SEO-30 で出し直し）。今の仕組み（表が無いと Code が止まる、#492）が働いたので足さない
- 事例の書き先は docs/notes/handover-archive-2026.md（過去の申送りの事例の節と同じ書き方）
- 申送りの記録は docs/decisions/operations.md に `## 2026-12-01（CHAT-1201-SEO-45）` の節を、過去の申送りの節（例 `## 2026-11-13（CHAT-1113-SEO-27）`）と同じ書き方で足す（足したもの・足さなかったものと理由）

## 手順
1. docs/notes/chat-routines.md「申送り」「期日とカレンダー」「指示の種類ごとの確かめ」を読み、上の3つの文案と同じ趣旨の記述が無いかを確かめる。足す前のバイト数を測る
2. 上の前提のとおり足し、事例を archive へ書き、docs/decisions/operations.md に節を足す。足した後のバイト数を測り、ログに前後を書く
3. ログを仕上げ、`git push origin work/1201-seo-hnd2:cloudflare` で入れる（push 直前の確かめは CLAUDE.md「ブランチ運用」）。`## 報告` に、知見ごとの「足した場所／足さなかった理由」を表で書く

## 止まる条件
- 上の文案と食い違う既存の規則・決定が見つかった（その知見は足さずに、食い違いを報告に書いて進める。2つ以上あれば止まる）
- 作業ブランチの差分（cloudflare との）に、冒頭の「マージ:」の行に挙げたファイル以外がある
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧）が chat-routines.md の「期日とカレンダー」の予約の項目・「指示の種類ごとの確かめ」の待機の項目を変えている（同じファイルの別の節の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-SEO-45.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは全ブランチに無し。`SEO` は最初の指示ではないため識別子の重複確認は対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し。ガイド文に規則を足す指示で「知見 → 選んだ層 → 理由」の表はある
- 作業ブランチ: `work/1201-seo-hnd2` はローカル・リモートとも無く、`git checkout -b work/1201-seo-hnd2 origin/cloudflare` で作成
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- 1. chat-routines.md「申送り」「期日とカレンダー」「指示の種類ごとの確かめ」を読んだ。3つの文案と同じ趣旨の記述は無し。近い既存の記述: 予約の項目の「届いたらほかの作業より先に…読み直し」（読む規則。#2 はその書き方を文面に移すもので食い違わない）、例の「12/1 10:00 以降に貼る CHAT-1201-SEO-26 を 11/14 に予約した」（予約の例で、指示文を前もって作れとは書いていない。#1 と食い違わない）、「待機の上限15分の例外」（45分まで延長。#3 は「収まらないものは分ける」として例外の項の直後に置いた）。docs/decisions/operations.md の CHAT-1201-LVP-74 の節（preferences を読む約束をプロジェクトの指示へ移した）は、chat-side-operations.md の冒頭の行を「同じ向きで矛盾しない」と残しており、予約の文面に preferences を含める #2 とも同じ向き
- 未マージの work/ ブランチで docs/notes/chat-routines.md を変えているものは無し
- 2. 足した場所: #1・#2 は「期日とカレンダー」の「時機を待つものは、すべて…予約（send_later）を入れる」の項の末尾（読み直しの文の直後に #2、続けて #1）に続けて書いた。#3 は「指示の種類ごとの確かめ」の「指示文の書き方のうち場面限定のもの」の「待機の上限15分の例外」の直後の子項目。事例は handover-archive-2026.md の CHAT-1116-ACF-49 の節の後ろに新しい節。operations.md の末尾に「2026-12-01（CHAT-1201-SEO-45）」の節
- バイト数（前 → 後）: docs/notes/chat-routines.md 30,465 → 31,702（+1,237）、docs/notes/handover-archive-2026.md 133,254 → 135,079（+1,825）、docs/decisions/operations.md 376,605 → 378,434（+1,829）。chat-routines.md は check-assets.yml の上限の対象外（対象は CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）
- 差分の範囲: `git diff --stat origin/cloudflare` は docs/decisions/operations.md・docs/notes/chat-routines.md・docs/notes/handover-archive-2026.md・docs/logs/CHAT-1201-SEO-45.md の4件のみ
- 指示文の決定（このチャットで終え、SEO 系列は新しいチャットで続ける）は operations.md の節に書いた

## 報告

- 状態: 完了
- ブランチ: work/1201-seo-hnd2
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-SEO-45.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-seo-hnd2
- 確認用URL: なし
- マージ: 済（work/1201-seo-hnd2 を fast-forward で cloudflare へ push。SHA はこのログを含むコミット）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

| # | 知見 | 足した場所／足さなかった理由 |
|---|---|---|
| 1 | 時機を待つ指示文を前もって作り「発行済み」と引き継いだ | docs/notes/chat-routines.md「期日とカレンダー」の予約の項目（#2 の直後） |
| 2 | 予約が届いたとき、読み直しを飛ばして文面の手順から始めた | 同じ予約の項目の、読み直しの文の直後（文面の1行目に読み直しを書く） |
| 3 | 3.3時間の run の指示にまとめまで入れた | docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「待機の上限15分の例外」の直後の子項目 |
| — | SEO-29 で「知見 → 選んだ層 → 理由」の表を入れ忘れた | 足していない。表が無いと Code が止まる仕組み（#492）が働いたため（operations.md・archive に記録） |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f1bc2892）: https://github.com/retroeater/mj-logs/tree/main/guide/f1bc2892

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

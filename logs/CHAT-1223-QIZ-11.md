# CHAT-1223-QIZ-11

- 着手日時: 2026-12-23
- 対象issue: #279
- ブランチ: work/1223-qiz
- 着手時HEAD: 4508355200

## 指示

【Claude作成】Claude Code 向け指示：今日の一問に、直近7日の過去の問題の一覧と「次の問題まであと◯時間◯分」を足し、後から答えた分を日数に数えない形にしてマージする（#279、未公開のまま）

Chat-Ref: CHAT-1223-QIZ-11

マージ: 承認済み（チャットで。2026-12-23、下の「止まる条件」に当たらなければマージしてよい。変わるのは未公開〈noindex・メニュー未掲載〉の /quiz/ と日ごとのページだけ。公開〈LAUNCH_DAY を書く〉はこの指示ではしない）

貼る時機: いつでも（CHAT-1220-QIZ-10 は完了・マージ済み）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-qiz を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-qiz の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-qiz を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
見逃した日の問題を後から解けるようにし、答え終えた人に次の問題の時機を伝える。あわせて、後から解いた分が「答えた日数」と計測の「前の日も答えた」を押し上げないようにする。

### 決定（平野さん。40 の前の段の採用と 40〜44 は 2026-12-23）
- ゲーミフィケーションの改善案の案4「過去の問題への入口と『次の問題まであと◯時間』」を採用する
39. 公開（#772）は、平野さんが改めて明示的に指示するまでしない（2026-12-20。docs/decisions/quiz.md に無ければ記録する）
40. 過去の問題への入口は、直近7日の一覧にする
41. 「答えた日数」には、その日のうちに答えた分だけを数える。後から解いた分は、一覧に結果だけを残す
42. 「次の問題まであと◯時間◯分」は、今日の問題を答え終えた後だけに出す
43. この3つは、公開の前に、ヒントの決まりの直しとは別に先に入れる
44. 止まる条件に当たらなければマージしてよい

### 前提（チャット側。平野さんの決定ではない）
一覧（決定40。平野さんに伝えただけの細部）
- 置き場所は /quiz/ の問題のカード（#quiz_card）の下。見出し「過去の問題」。昨日から前へ7日、新しい順。1行は「#N 1月8日（金）」と、右に端末の記録の結果（「ヒント③で正解」「外れ」「途中」「まだ」）。行を押すと日ごとのページへ。答えの選手名は出さない
- 今日と明日以降の日は出さない（日ごとのページは先の14日分も置かれている）。初日（days.json の first）より前の日も出さない。出す日が0件なら見出しごと出さない
- 8日より前へは、日ごとのページに足す「前の問題」のリンクで1日ずつ戻る。初日のページには出さない。「次の問題」のリンクは作らない（明日の問題へ行けてしまうため）

日数（決定41）
- 端末の記録（localStorage の mj:quiz-days）の1日分の印に、後から答えたことを表す項目を1つ足す。答え終えた時点の日本時間の日付が、問題の日付と違えば後からとする（ページを開いたまま0時を過ぎた場合を含む。今の play() は読み込んだときの today を使い続ける）
- 項目の無い今までの印は、その日に答えたものとして扱う。今ある記録は消さない・書き換えない
- answeredInMonth()・dayInMonth()・answeredDayBefore() は、後から答えた印を数えない。answeredDayBefore() は計測の「前の日も答えた」（決定32）に使われていて、今は昨日の問題を今日解くと「はい」になる
- 後から答えた問題の投稿文では「 · 今月 N日目」（ほかの月なら「 · M月 N日目」）を省く。その日に答えた分の投稿文は変えない
- /about/ の文面は変えない（「答えた日と結果」を端末に保存すると既に書いてある）。計測で送る名前・区分も増やさない

次の問題まで（決定42）
- 答えの選手カードと共有のボタンの下に1行。/quiz/ と、今日の日ごとのページで、今日の問題を答え終えたとき（開き直したときも）だけ出す。過去の問題では出さない
- 日本時間の0時までを分の単位で減らし、秒は出さない。1時間を切ったら「あと◯分」。0時を過ぎたら「新しい問題が出ました」の /quiz/ へのリンクに変える。スマホで画面を戻したときにも時間が合うようにする
- 毎分の書き換えを読み上げさせない（#quiz_result は aria-live="polite" なので、その外に置くなどする）

そのほか
- 文言の細部・余白・色は、今の quiz.css と docs/notes/design.md に合わせて Code が決めてよい（仮置きとしてログに書く）
- ヒントの選び方・出題・OGP 画像・LAUNCH_DAY は変えない（ヒントの決まりは別に見直し中）
- 未マージの work/1221-top と work/1222-uix が assets/top.js などトップの側を変えている（2026-12-23 に見た時点）。この指示ではトップを変えない

## 手順
1. 前提の確かめ: origin/cloudflare の scripts/generate_quiz_pages.py の LAUNCH_DAY が None であること、assets/quiz.js の answeredInMonth()・dayInMonth()・answeredDayBefore()・announceAnswered() が上の説明のとおりであることを確かめ、食い違えば止まる。未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）と、変えるファイルの重なりを見る
2. 決定40〜42 を入れ、テストを足す（scripts/tests/js/quiz.test.js・scripts/tests/test_quiz_pages.py。直しを外すと落ちることを、決定ごとに1本以上で確かめる）。少なくとも次を確かめる: 一覧が最大7日で、今日・明日以降・初日より前を含まない / 0件なら見出しも無い / 後から答えた印が日数・N日目・前の日の判定に入らない / 項目の無い今までの印が読めて、日数に入る / 残り時間（0時の前後、日本時間でない端末）/ 初日のページに「前の問題」が無い。画面は Playwright で、390×844 と 1920×1080、ライトとダークで、/quiz/（答える前・当てた後・外れた後・一覧0件・一覧7件）と過去の日ごとのページ（後から答えた後）を画面写真に撮って見る
3. 記録とマージ: 決定39〜44 を docs/decisions/quiz.md に、仕様と端末の記録の形を docs/notes の /quiz/ の仕様と docs/new-page-checklist.md の localStorage の一覧（mj:quiz-days の行）に書く。#279 にコメントする。self-review（docs/notes/self-review.md）の後、止まる条件に当たらなければマージし、本番の未公開の /quiz/ と昨日の日ごとのページで動きを確かめる

## 止まる条件
- 手順1の前提が食い違う。#279・#772 にほかのセッションの着手中のコメントがある（完了のコメントがあるものは除く）
- テストのどれかが落ちる、作業ブランチでの check-assets.yml の手動実行が success にならない
- quiz/ の外の生成物に、シートの変化で説明できない差分が出る。または quiz/json/days.json の出題・ヒントが、シートの変化で説明できない形で変わる
- 明日以降の問題への入口が画面のどこかに出る
- 今までの形の端末の記録が読めない・消える・書き換わる
- トップ・/about/・共通の部品・計測の受け口（workers/hit/）・ワークフロー・配信の設定を変える必要が出る
- self-review の要修正で、直すと決定40〜42 と違う見え方・数え方になるもの、または上限（self-review.md「収束」）を超えるもの
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。平野さんが iPhone で見る本番の未公開の URL（/quiz/ と昨日の日ごとのページ）と、それぞれの正しい見え方、Code が決めた仮置きの一覧を書く
- マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映を確かめ、15分で本番が古いままなら「未確認の項目」に回す
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-QIZ-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 52785d34）: https://github.com/retroeater/mj-logs/tree/main/guide/52785d34

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md

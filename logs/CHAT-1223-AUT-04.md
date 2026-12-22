# CHAT-1223-AUT-04

- 着手日時: 2026-12-23
- 対象issue: #580・#577・#700
- ブランチ: work/1223-aut-notice
- 着手時HEAD: efc2fe3818

## 指示

【Claude作成】Claude Code 向け指示：女流勉強会の新しい回を知らせ（#580）、最強戦の卓に当たらない【3】の行を朝の報告に出す（#577 の一部）

Chat-Ref: CHAT-1223-AUT-04

マージ: 条件つき承認

貼る時機: いつでも（CHAT-1223-AUT-03 は 2026-12-23 03:39 JST に cloudflare へ入った。origin/cloudflare に `scripts/count_waiting.py` があることを0章の後に確かめ、無ければ止まる）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aut-notice を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aut-notice の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aut-notice を使う（マージ済みの work/1223-aut・work/1223-aut-wait は使わず、origin/cloudflare から新しく分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
平野さんの手入力が要るのに、今は何も知らせが出ない2つを知らせる。女流勉強会の新しい回（シートに1行足す）と、最強戦の ABEMA ブック【3】手動補正の、鍵が卓に当たらない行（ページから「▶ 再生」が欠けたまま気づけない）。

### 決定（2026-12-23、平野さん）
- 自動化の改善案20個の7番「女流勉強会の新しい回を知らせる（#580）」と9番「最強戦のライブ枠が卓に当たらないときに警告する（#577）」を採る（CHAT-1223-AUT-03 で docs/decisions/automation.md に記録済み。重ねて書かない）

### 前提（チャット側。平野さんの決定ではない）
事実（2026-12-23 に cloudflare の bbbc2f2 と REST で確かめた）:
- 知らせの形は 2026-10-16 の決定（docs/decisions/study.md の CHAT-1016-JBK-08）のとおり: 層1（`data/live_channel_raw.jsonl`）でタブに無い「女流勉強会」の動画を見つけたら常設 issue で知らせ、平野さんがタブに1行足す（帰り道と同じ形）
- 帰り道の知らせは `scripts/check_wayhome.py`・`scripts/lib/wayhome_intake.py`・`check-wayhome.yml`（ジョブ prev・check・notice。run-daily.yml のジョブ `wayhome` が `live` の後に呼ぶ）
- タブの読み方は `scripts/lib/study.py` の `fetch_tab_rows()`（列は 動画ID・回・MC・講師・生徒）、層1は `load_layer1()`、配信予定・配信中は `L1_UNFINISHED_STATES`。概要欄に「ＭＣ：」「講師：」の行がある（part74・75 で確認）
- #580 の「#564 を待つ」は、毎朝の運行ができているので待たなくてよい
- 【3】の鍵が卓に当たらない行は、`abema_book.table_cells()` にも `attach_videos()` にも警告が無い（#577 の 2026-11-13 の追記）。【2】には、機械が「最強戦」シートの全卓の行を書く
- 朝の報告の15節は本番で5項目とも件数が出ている（2026-12-23 04:21 JST の書き出しをチャット側が確かめた）。#700 は閉じてよい

チャット側の案（同じ目的なら実物に合わせて変えてよい。選んだ理由をログに書く）:
- 女流勉強会: 新しいワークフローのファイルも、毎朝の新しいジョブも足さない。check-wayhome.yml のジョブ `prev`・`check` に相乗りさせ、書くときだけ動く知らせのジョブを足す（毎朝の分数を増やさないため）。片方の確かめの失敗で、もう片方の知らせを止めない。帰り道の今の知らせ・状態の注記は変えない
- 拾う回: 題名に「女流勉強会」を含み、タブに動画ID が無いもの。配信予定・配信中・限定公開・取得不可は外し、メンバー限定は入れる（#580）。ファイルを共通化しすぎず、使える関数（状態の比べ方・`upsert-issue`）は使う
- 常設 issue の題は「女流勉強会の新しい回」。ラベルは帰り道にならう（`対象:` は女流勉強会のラベルが今あればそれ。無ければ足さない）。知らせには、動画の URL と、タブの今の見出しの並びで貼れる1行を入れる。回は題名の partNN、MC・講師は概要欄から取り、区切りは「、」にする。読めない欄は空にし、どれが空かを書く。生徒の欄は必ず空（名前を推測しない）
- 前回と同じなら何も書かない。新しい回だけではジョブを失敗にしない
- 最強戦の【3】: `scripts/count_waiting.py` に項目を1つ足し、morning.md の15節に「最強戦の【3】手動補正で、卓に当たらない行: N件」と出す（0件も出す）。鍵の比べ方は生成と同じ関数を使う（「A卓」「A」や日付の書き方の違いで誤って数えない）。司会・実況・解説だけの行も数える
- 対局が「最強戦」シートにあって「表示」が N のために当たらない行は、正しい状態なので別に数え、「ほかに、表示 N の対局の行 M件」と添える（0件なら添えない）。見分けに要る列が今のシートの読み方で取れないときは、作る前に止まらず、全部を1つの数で出して理由を書く
- 年度・対局名・卓・URL は、公開の morning.md にもログにも出さず、件数だけにする
- #577 のほかの部分（「放送枠URL」の列、自動の切り替え、ボタン、今の「当たった印」の警告）は触らない

## 手順
1. #580・#577・#700 の state と着手中コメント、同じ論点の issue、未マージの work/ ブランチとの重なり（check-wayhome.yml・`scripts/count_waiting.py`・`scripts/morning_report.py`・`scripts/lib/study.py`）を確かめ、#580 と #577 に着手中のコメントを残す
2. 女流勉強会の新しい回の知らせを作り、テストを足す（タブにある回・無い回・メンバー限定・配信予定・取得不可・part の無い題名・MC か講師の行が無い概要欄・前回と同じ状態・片方の失敗）。作業ブランチで check-wayhome.yml を `dry_run` で手動実行し、出るはずの知らせを確かめる。説明の文書（docs/notes/video-study.md・github-actions.md）を合わせる
3. 最強戦の【3】の当たらない行の数え方を作り、テストを足す（当たる行・当たらない行・表示 N・空の行・卓と日付の書き方の違い・読めないとき）。docs/notes/abema-book.md「タブ」の「警告を出さない」の記述と github-actions.md の15節の説明を合わせる。`waiting` を作業ブランチの run-daily の手動実行（`scheduled` は付けない）で確かめ、15節の6項目の出力をログに写す
4. 全テスト・自己レビュー（docs/notes/self-review.md）・check-assets の手動実行の後、条件を満たせばマージする。マージの後に、#580 と #700 を閉じ（結果をコメントし、「状況:」ラベルを外す）、#577 には済んだ部分と残りをコメントする（閉じない）

## 止まる条件
- 上の「事実」と実物が食い違う
- #580・#577 に他セッションの着手中コメントがある、または同じものを作る未マージのブランチがある
- 未マージの work/ ブランチが、変えるジョブ・関数の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 作業ブランチの確かめで、女流勉強会の新しい回が10件を超える（拾い方の誤りを疑う）、または15節の6項目のどれかが「取得できず」になる
- 毎朝動くジョブが増える、新しい Secret・権限・依存・ワークフローのファイルが要る、シートへの書き込みが要る
- 手動実行は、スプレッドシートを読み書きする実行（ほかのセッションの分・ページの再生成を含む）が無いことを見てから起動する。15分待っても空かなければ、起動せずに報告する。起動した後にほかの実行が重なり、変えていないジョブだけが Sheets API の 429 で失敗したときは止まらず、ログに書く
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AUT-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

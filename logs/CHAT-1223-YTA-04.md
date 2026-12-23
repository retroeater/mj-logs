# CHAT-1223-YTA-04

- 着手日時: 2026-12-23
- 対象issue: #801
- ブランチ: work/1223-yta-prune
- 着手時HEAD: 7a5f74f20d

## 指示

【Claude作成】Claude Code 向け指示：YouTube の取り込みデータ（層1）の古い行を、週1回の全件確認のときに自動で消す

Chat-Ref: CHAT-1223-YTA-04

マージ: 承認済み（チャットで）

貼る時機: CHAT-1223-YTA-03 の完了または判断待ちの後（別のセッションに貼るなら、いつでも）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-yta-prune を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-yta-prune の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-yta-prune を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
YouTube API の規約（API キーで取った情報は30日以内に更新するか消す）に近づけるため、層1（`data/live_channel_raw.jsonl`）に残っている、同じ動画の古い行を週1回消す。

### 決定（2026-12-23、平野さん）
- 層1の古い行は、週1の全件確認のときに自動で消す（層1を「末尾への追記だけ」にしていた形を置き換える）
- 次の条件をすべて満たせば、Code がマージしてよい（リポジトリのデータの削除に当たることを伝えたうえでの承認）:
  - 消す前と後で、動画の本数と、動画ごとの最新の行が完全に同じである
  - 1本でも違えば、何も消さずに止まる作りになっている
  - テスト・検査・レビューがすべて通る

### 前提（チャット側。平野さんの決定ではない）
- 事実（2026-12-23 朝の cloudflare で数えた）: 19,115行・14,631本で、古い行は 4,484行。層1を読む処理は、見た範囲ではどれも動画ごとの最後の行だけを使っている
- 平野さんには、Git の過去の履歴には残ること、最初に消えるのは 12/30（水）04:00 の自動実行であることを伝えてある。Git の履歴は書き換えない
- チャット側の判断: 消すのは全件確認（verify）が成功した後だけ。毎日の新着の取り込みは今までどおり追記だけにする。残す行の並びは「各動画が最初に現れた順」（`load_latest_videos()` の並び）を案とする
- 見えなくなった動画（状態: 取得不可）の最新の行は、この指示では消さない（扱いは後で平野さんに伺う）

## 手順
1. 同じ目的の issue を探し（クローズ済みも含む）、無ければ起票して着手中を残す。層1を読む処理をすべて洗い出し、古い行・行の順番・行数を使うものが無いことを確かめる。そのうえで、古い行を消す処理と、消す前後の照合（決定の条件。合わなければファイルを変えずに失敗）、テストを作る
2. `update-live-channel.yml` に組み込む。「追記のみ」の確かめは、消さない日は今までどおり、消す日は照合に置き換える。push の再試行（「追記のため衝突しない」の前提）が、消す日も壊れないかを確かめる。書き込みなし（`apply` 無し・`verify` あり）の手動実行を作業ブランチで行い、消す行数と照合の結果を読む（シートを読むので 03:45〜05:00 JST は避ける）
3. 層1を「追記だけ」と書いている説明（スクリプト・ワークフローのコメント、docs/notes）を今の仕組みに直す。自己レビューと検査の後にマージする。この指示では `apply` を付けた手動実行はせず、issue は「状況: 待ち」で残す（最初の削除の結果はチャット側が 12/30 に確かめる）

## 止まる条件
- 層1の古い行・行の順番・行数を使っている処理がある（動画ごとの最新の行だけでは結果が変わる）
- 試しの実行で、消す前後の動画の本数か最新の行が1本でも違う、または消す行数が「全行数 − 動画の本数」と一致しない
- 同じ目的の issue か未マージの work/ ブランチ、他セッションの着手中コメントがある
- 未マージの work/ ブランチが `fetch_live_channel_raw.py`・`update-live-channel.yml` の同じ関数・同じ段を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 公開ページの生成物（HTML）や、シートに書く値が変わる
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-YTA-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。雛形の行の欠けなし。同じ Chat-Ref のコミットなし
- 同じ目的の issue は無し（クローズ済みも含めて検索）→ #801 を起票して着手中を残した。`fetch_live_channel_raw.py`・`update-live-channel.yml`・層1を変えている未マージの work/ ブランチも無し
- 数え直し: 19,115行・14,631本・古い行 4,484行（指示文の事実と一致）

### 手順1: 層1を読む処理

どれも動画ごとの最後の行に畳んでから使う。古い行・行数を使うものは無い。並びは「最初に現れた順」で残すので変わらない。

| 読む関数 | 使う所 |
|---|---|
| `live_candidate.load_latest_videos()` | `fetch_live_channel_raw.py`・`write_live_layer1.py`・`write_live_channel_candidate.py`・`append_live_layer3_candidates.py`・`append_yakuman_rows.py`・`check_unused_names.py`・`generate_live_pages.py`・`sync_live_calendar.py`・`write_yotei_sheet.py` |
| `study.load_layer1()` | `lib/study.py`・`lib/exam.py`・`generate_top_page.py` |
| `wayhome_intake.latest_layer1()` | `check_wayhome.py` |

- 3つの関数を実データの消す前と後で比べ、14,631本の値と並びが完全に同じ
- 行数と git の差分を見るのは `update-live-channel.yml` だけ（手順2で直した）

### 作ったもの（`--mode prune`）

- 動画ごとの最後の行を、読んだままの文字列で、最初に現れた順に残す。別のファイルに書いて読み返し、動画の本数・最新の行・並び・消す行数を消す前と比べ、すべて合ったときだけ置き換える。合わなければファイルを変えずに失敗する
- テスト4件: 残る行と並び（取得不可の行・行の途中の特殊な改行文字を含む）、照合の4種の食い違いそれぞれでファイルが変わらないこと、壊れた行、ワークフローでの順番と条件

### 手順2: ワークフロー

- 順番: 新着 → 全件確認 → 追記のみの確かめ → 古い行の削除（全件確認の日だけ）→ コミット → push。「追記のみ」の確かめは、消す前の取り込みに対して毎日行う（消す日も外していない）。消す所は照合で確かめる
- push の再試行: 使い捨てのリポジトリで、実データと浅い clone を使って試した
  - ほかの push が別のファイルを変えた: 2回目で push でき、層1は消した後の形のまま
  - ほかの push が層1に追記した（層1を書くのはこのワークフローだけなので、ふつうは起きない）: 取り込みが衝突し、push せずに失敗する。相手の行は残る
- 書き込みなしの手動実行（`verify` あり、`apply` なし）2回とも success。シート・層1への書き込みとページの再生成は無し

| run | 全行数 | 消した行 | 残った行 | 動画 | 照合 |
|---|---|---|---|---|---|
| https://github.com/retroeater/mj/actions/runs/51200843214 | 19,135（確認で20行足した後） | 4,504 | 14,631 | 14,631本 | すべて同じ |
| https://github.com/retroeater/mj/actions/runs/51202092018 | 19,115 | 4,484 | 14,631 | 14,631本 | すべて同じ |

- 消した後の層1で、【1】の行数（14,631）、【2】の行数と候補（14,631・4,507）は今のシートと同じ。候補でなくなる動画は0本

### 見つけたこと（範囲の外、#802）

- 1回目の run の全件確認が20本を「取得不可」と判定し、約7分後の2回目では0本だった。20本は50本ずつの組のうち2組に固まっていて、API が一部だけを返したとみられる（推定）。今回の変更の前からの弱点で、本番の層1では起きた記録が無い。値は失われない。#802 を起票した

### 手順3: 検証とマージ

- 「追記だけ」の説明を直した: スクリプト4本・ワークフローのコメントと入力の説明・docs/notes の3本（live-channel-write・live-page-design・yotei-sheet）
- 自己レビュー（新しい文脈のサブエージェント、1回）: 要修正なし。提案3件はすべて直した（説明だけ。処理は変えていない）

| 提案 | 扱い |
|---|---|
| push の再試行のコメント「衝突しない」が正確でない（待たされた実行・再実行では衝突しうる） | 直した |
| 入力 `verify` の説明に、古い行を消すことが無い | 直した |
| yotei-sheet.md「層1の取り直し」が、`verify` も選んだときと合わない | 直した |

- origin/cloudflare を取り込み（衝突なし）、全テスト 4,061件 OK。check-assets（https://github.com/retroeater/mj/actions/runs/51202975591 ）は 0a3852e415 で success
- マージの範囲: `2b4c127700..0a3852e415`。承認の条件3つ（前後が同じ・違えば止まる・検査とレビューが通る）を満たした
- マージの push で動いた「ページの再生成」（https://github.com/retroeater/mj/actions/runs/51203235023 ）は21の対象で「変更なし」。公開ページの HTML は変わっていない

## 報告

- 状態: 完了
- ブランチ: work/1223-yta-prune
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-YTA-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-yta-prune
- 確認用URL: なし（見た目の変更なし）
- マージ: 済（0a3852e415）
- issue: #801（起票。「状況: 待ち」で open のまま）、#802（起票。見つけた別の問題、「状況: 待ち」）
- 判断が必要なこと: なし（全件確認の一時的な誤判定は #802 に移した）
- 未確認の項目:
  - 本番の層1からの最初の削除。2026-12-30（水）04:00 の自動実行で動く。サマリの「層1: 古い行の削除」の消した行数と「照合: …すべて同じ」を見れば済み、#801 を閉じられる（チャット側）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

# CHAT-1205-PRP-88

- 着手日時: 2026-12-05
- 対象issue: #330
- ブランチ: work/1205-prp-wf
- 着手時HEAD: 0ce109344

## 指示

【Claude作成】Claude Code 向け指示：ワークフロー3本の片付け（Ampai の点検の読む範囲・古いコメント・check-assets の古い許可）と順位変動の告知動画のスクリプトの削除。あわせて #330 を閉じる
Chat-Ref: CHAT-1205-PRP-88
マージ: 承認済み（チャットで。2026-12-05 21:47、平野さん。条件つき: 下の「止まる条件」に1つでも当たればマージせずに止まる）
貼る時機: CHAT-1205-PRP-87 のマージの後（cloudflare に PRP-87 のマージのコミットがあることを0章で確かめ、無ければ何もせず止まる。同じセッションに続けて貼ってよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-wf の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp-wf を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp-wf origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1205-PRP-86 の表（cloudflare の docs/logs/CHAT-1205-PRP-86.md の `## 経過`「表」）の #29〜#32 を片付ける。ワークフローを変えるので、作業ブランチでの手動実行で確かめてからマージする。あわせて、確かめが済んだ #330 を閉じる。

### 決定（2026-12-05、平野さん）
- #29: 毎朝の Ampai の点検（`check_ampai.py`、`check-meibo.yml`）が `lib/pro_stats.fetch_sources()` で読むシートを、点検に要るもの（「鳳凰」「桜花」の期）だけに絞る。要らなくなる関数・定数（表 #29 の `league_maps()`・`LIVES`・`LIVES_HEADERS`・`lives_cells`・`SAIKYO`・`SAIKYO_NAME`・`houou_groups()` など、使い手が無くなるもの）も消す（21:41）
- #30: `check-meibo.yml` 12行・`fetch-youtube.yml` 6行のコメントの jpml_pros を、今の使い道の説明に直す。2本とも（21:42）
- #31: `check-assets.yml` の `allowed()` から `houou_race`・`houou_leagues_data.json`・`ouka_leagues_data.json` を外す（21:47）
- #32: `scripts/promo_video/houou_race/` を消し、告知の型の文書（`docs/notes/page-announcement.md` の実例の表、`docs/notes/houou-race.md`「告知動画」ほか名指しする所）は「スクリプトは消した。戻すときは <消す前のコミット> から」と書き換える（21:47）
- #330 を閉じる（確かめは 12/3 に済み、CHAT-1203-PRP-48）（21:46）
- 確かめ用のブランチ work/1203-prp-yt は平野さんが GitHub の画面で消す（Code は触らない）
- 条件（下の止まる条件）を満たせば cloudflare へのマージまで進めてよい（21:47）

### 前提（チャット側。平野さんの決定ではない）
- `check-meibo.yml` は既定で書き込まない（dry_run）手動実行ができる（PRP-86 の表 #29。要確認）。`fetch-youtube.yml` は帰り道の知らせを止める入力（`wayhome: false`）がある（#330 のコメント、2026-12-03。要確認）。シートへの書き込み・issue への書き込み・コミットを止める入力が無いワークフローは、手動実行せずに止まる
- `fetch-youtube.yml` は未マージの work/1203-prp-yt も変えているが、平野さんが消すので重なりとして扱わない
- ワークフローを変えるので、CLAUDE.md「ブランチ運用」のとおり docs/notes/github-actions.md「ワークフローを変更したとき」を読み、マージ前に作業ブランチで手動実行する

## 手順
1. #29〜#32 を片付ける。#29 は、点検の結果（期の一覧と Ampai の欠け）が変える前と同じであることを、手元でシートを読まずに比べられるならテストで、読む必要があるなら手順2の手動実行で確かめる。消す関数・定数・ファイルの名前で docs を `git grep`（docs/decisions・docs/logs・docs/gsc・handover-archive の過去の行を除く）し、今あるもののように書いた記述を直す。`docs/notes/github-actions.md` のワークフローの説明に当たる行があれば直す
2. 確かめ: `python3 -m unittest discover -s scripts/tests`。作業ブランチの ref で、`check-meibo.yml`（dry_run）・`fetch-youtube.yml`（書き込みと知らせを止めた入力）・`check-assets.yml` を手動実行し、すべて success であることと、`check-meibo.yml` の点検の結果が直前の本番の実行（cloudflare の ref の最新の run）と同じであることを確かめる
3. CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする。#330 に、確かめの結論（CHAT-1203-PRP-48 のコメントへの参照）と閉じる旨のコメントを付けて `gh issue close` で閉じる（「状況:」ラベルがあれば外す）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件（1つでも当たればマージせずに止まる）
- 手動実行のどれかが success でない（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。変更と無関係な失敗は原因を報告に書く）
- `check-meibo.yml` の点検の結果が、変える前（直前の本番の run）と違う
- 書き込み・知らせ・コミットを止めて手動実行できないワークフローがある（実行せずに止まる）
- テストが落ちる（消した関数を試すテストは消してよい。それ以外は直せなければ止まる）
- 決定に無い形を選ぶ必要が出た（絞ると `check_ampai.py` 以外の使い手が読めなくなる、など）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じ行・関数・節を変えている（work/1203-prp-yt は除く）。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-88.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。0章: cloudflare に PRP-87 のマージのコミット（a85fe38fc ほか、最新 0ce109344）がある。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1205-prp-wf は無い → `git checkout -b work/1205-prp-wf origin/cloudflare`（0ce109344）

## 報告
- 状態: 作業中
- ブランチ: work/1205-prp-wf
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp-wf/docs/logs/CHAT-1205-PRP-88.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: #330
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0ce10934）: https://github.com/retroeater/mj-logs/tree/main/guide/0ce10934

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce10934/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce10934/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce10934/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce10934/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce10934/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce10934/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md

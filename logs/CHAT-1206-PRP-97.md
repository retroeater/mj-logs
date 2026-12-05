# CHAT-1206-PRP-97

- 着手日時: 2026-12-06
- 対象issue: なし
- ブランチ: work/1206-prp-leaguekey
- 着手時HEAD: fc5a3ecaa

## 指示

【Claude作成】Claude Code 向け指示：「鳳凰」「桜花」の「リーグキー」の列を必須の見出しから外す（列を消せるようにする）
Chat-Ref: CHAT-1206-PRP-97
マージ: 承認済み（チャットで。2026-12-06 08:13、平野さん「推奨」〈先にコードの必須を外してマージし、その後に平野さんが列を消す〉。条件つき: 下の「止まる条件」に1つでも当たればマージせずに止まる）
貼る時機: CHAT-1206-PRP-96 の完了の後（同じセッションに続けて貼ってよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-prp-leaguekey の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-prp-leaguekey を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-prp-leaguekey origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
ブック「R_タイトル戦_成績」のシート「鳳凰」「桜花」の「リーグキー」の列は、値をどのコードも使っていないが、読み込みが見出しを必須にしているため、列を消すと毎朝の Ampai の点検と生成が止まる（CHAT-1205-PRP-94 の表 #4）。コードから「リーグキー」を外してマージし、平野さんが列を消せるようにする。

### 決定（2026-12-06、平野さん）
- 案「コードの必須を外してから列を消す」で進める（08:13）。列を消すのは、この指示のマージの後に平野さんが手で行う

### 前提（チャット側。平野さんの決定ではない）
- 平野さんの理解（08:13）: 以前はリーグキーでリーグの上下とソート順（2段階昇級したかどうかなど）を判定していたが、今は別の仕組みで判定できる。チャット側が 2026-12-06 の origin/cloudflare で見た事実（要確認）:
  - 「リーグキー」の語が出るのは `scripts/lib/pro_stats.py`（13行の定数 `LEAGUE_KEY` と 50行のタプルの説明）とテスト（`test_houou_tab.py`・`test_ouka_columns.py`・`test_pro_stats.py`）だけ。`assets/`・`workers/` には無い
  - リーグの上下・並びは、リーグ名の順の定数（`generate_houou_pages.py` の `LEAGUE_ORDER`・`OUKA_LEAGUES` など）で決めている。昇級・降級は「結果」の列（「昇級」など。平野さんが埋める、#597）で数えている（`lib/ranking.py` の `PROMOTION`・`consecutive_promotions`）
  - 「2段階の昇級（1期で2つ上のリーグへ）」を見分ける処理は、今のコードに見当たらない（リーグキーでも見ていない）
- docs/notes/houou-top.md・ouka-top.md の正本の列の説明に「リーグキー」がある。列を消した後の形に直す（消すのは平野さんなので、「消してよい列。コードは読まない」の形）

## 手順
1. `git grep -n 'リーグキー\|LEAGUE_KEY'`（リポジトリ全体。docs/decisions・docs/logs の過去の行を除く）で参照を洗い出し、ログに表で書く。上の事実と違えば止まる条件のとおり。コードの必須の見出しと読み取りから「リーグキー」を外し、テストを直す（列が無いシートでも、ある旧いシートでも読めることを検査で確かめる）。docs の列の説明を直す。あわせて、上の前提の「リーグの上下・並びの決め方」と「2段階の昇級を見分ける処理が無い」ことを、ログの `## 経過` に、ファイルと関数を挙げて確かめた結果として書く
2. 確かめ: `python3 -m unittest discover -s scripts/tests`。全ページの dry run の比べ（`regenerate-page.yml` を作業ブランチの ref・target_page all・dry run・比べの相手は `origin/cloudflare`）で配信するページの差が無いこと。`check-meibo.yml` を作業ブランチの ref・dry_run で手動実行し、点検の結果が直前の本番の run と同じこと。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする。`## 報告` の「判断が必要なこと」に、平野さんが列を消してよくなったこと（ブック・シート・列の名前）を1行で書く

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件（1つでも当たればマージせずに止まる）
- 「リーグキー」の値を読んで使っているコード（並び・上下・昇級の判定など）が見つかった（外さずに報告する）
- 全ページの dry run の比べで配信するページに差が出た（sitemap の lastmod の揺れは除く）、または `check-meibo.yml` の点検の結果が変わった
- テスト・手動実行が通らない（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。変更と無関係な失敗は原因を報告に書いて止まらない）
- 決定に無い形を選ぶ必要が出た
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じ行・関数・節を変えている。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PRP-97.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1206-prp-leaguekey は無い → `git checkout -b work/1206-prp-leaguekey origin/cloudflare`（fc5a3ecaa）

## 報告
- 状態: 作業中
- ブランチ: work/1206-prp-leaguekey
- ログ: https://github.com/retroeater/mj/blob/work/1206-prp-leaguekey/docs/logs/CHAT-1206-PRP-97.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2ece611d）: https://github.com/retroeater/mj-logs/tree/main/guide/2ece611d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

# CHAT-1205-PRP-87

- 着手日時: 2026-12-05
- 対象issue: #530
- ブランチ: work/1205-prp-clean
- 着手時HEAD: 6e8a876b4

## 指示

【Claude作成】Claude Code 向け指示：使われていない関数・定数・CSS・画像・JS を消す（CHAT-1205-PRP-86 の表の #1〜#27。#28 は残す）。あわせて #530 を閉じる
Chat-Ref: CHAT-1205-PRP-87
マージ: 承認済み（チャットで。2026-12-05 21:47、平野さん。条件つき: 下の「止まる条件」に1つでも当たればマージせずに止まる）
貼る時機: いつでも（CHAT-1205-PRP-86 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-clean の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp-clean を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp-clean origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1205-PRP-86 で洗い出した、もうどこからも使われていない関数・定数・import・CSS・画像・JS を消す（同ログの `## 経過`「表」の #1〜#27）。ワークフローを変えるもの（#29〜#31）と告知動画のスクリプト（#32）は次の指示（CHAT-1205-PRP-88）で行う。

### 決定（2026-12-05、平野さん）
- 表の「消す」で外から参照されないもの（#1・#2・#4・#8・#9・#12〜#26）はまとめて消してよい（21:24）
- 「消す（外の参照）」の6つ（#3 `assets/share.js`・#5 `img/x.png`・#6 `img/note.svg`・#7 `img/youtube.svg`・#10 `img/box-arrow-up-right.svg`・#11 `img/download.svg`）も消す（21:25）
- #27 `actions_dashboard.edges()` はテストと一緒に消す（21:26）
- #28 `fetch_x_posts.STATUS_RE` は残す。未マージの work/1103-ryo5（CHAT-1103-RYO-05、判断待ち）が使うため、その扱いが決まるまで（21:39）
- #1 `final_counts()` は `check_unused_names.py` の名指しの行も消す。未マージの work/1115-rsc-autowrite との衝突は、そちらを取り込むときに解く（20:55）
- 条件（下の止まる条件）を満たせば cloudflare へのマージまで進めてよい（21:47）

### 前提（チャット側。平野さんの決定ではない）
- 消す対象・場所・理由は CHAT-1205-PRP-86 のログ（cloudflare の docs/logs/CHAT-1205-PRP-86.md）の `## 経過`「表」の各行が正。表の「理由」の欄に書かれた付随の直し（#6 の `lib/sns_icons.py` のコメント、#9 の `pro_sheet.py` 28行のコメント、#12 の `style.css` 216・263・561行のコメントの例、#24 の `check_sheets_reader.py:120` のコメント）も行う
- #530（共有ボタンの見直し）は、#2〜#4 を消すと共通部品の扱いが終わる見込み（PRP-86 の表 #2「#530 はこの片付けで閉じられる」）。#530 の本文の「決めること」と、2026-10-24 の決定（表 #2 の理由）を含むコメントを読み、残りが無いかを確かめる（要確認）
- 表を作った時点（origin/cloudflare 31aad4178）から cloudflare が進んでいる。消す前に、各対象の参照が今も0か（`git grep`、テストを含む）を確かめ直す

## 手順
1. 表の #1〜#27（#28 を除く）の各対象について、今の origin/cloudflare で参照が0（表の「調べた参照」と同じ範囲）であることを確かめ直し、ログの `## 経過` に行ごとの結果を書く。参照が増えていたものは消さずに表に書く。そのうえで消し、付随のコメントを直す。テストだけが使う関数（#24・#25・#27）はそのテストも消す。docs で消すファイル名・関数名を名指ししている所を `git grep`（docs/decisions・docs/logs・docs/gsc・handover-archive の過去の行を除く）で探し、今あるもののように書いた記述を直す
2. 確かめ: `python3 -m unittest discover -s scripts/tests` と、変えた Worker があれば `workers/<名前>/test/`。全ページの dry run の比べ（`regenerate-page.yml` を作業ブランチの ref・target_page all・dry run・比べの相手は `origin/cloudflare`〈`cloudflare` と書くと参照の誤りで落ちる。CHAT-1205-PRP-84 の `## 報告` のエラー〉）で、配信するページの差が無いことを確かめる（sitemap の lastmod の揺れは除く）。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. CLAUDE.md「ブランチ運用」のとおり cloudflare へマージし、push 検知の再生成の結果（変わったページの有無）と、本番で消した画像・JS の URL が 404 になったこと（UA に mj-internal）を確かめる（15分で終わらなければ「未確認の項目」に回して完了にする）。#530 は、残りが無ければ消したもの・マージの SHA を書いたコメントを付けて `gh issue close` で閉じる（「状況:」ラベルがあれば外す）。残りがあれば閉じずに、残りをコメントと報告に書く

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件（1つでも当たればマージせずに止まる）
- 全ページの dry run の比べで、配信するページに差が出た（sitemap の lastmod の揺れは除く）
- テストが落ちる（この変更で落ちるテストのうち、消した関数を試すものは消してよい。それ以外は直せなければ止まる）。変更と無関係な失敗は、原因を報告に書いて止まらない。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 対象の参照が0でなくなっていて、消すか残すかの判断が要る（その対象は消さずに進め、報告に書く。全部が当たるときだけ止まる）
- 決定に無い形を選ぶ必要が出た（消す範囲を表の外に広げる、など）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じ行・関数・節を変えている（#1 の `check_unused_names.py` と work/1115-rsc-autowrite は決定のとおり進めてよい）。ほかは重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-87.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1205-prp-clean は無い → `git checkout -b work/1205-prp-clean origin/cloudflare`（6e8a876b4）

## 報告
- 状態: 作業中
- ブランチ: work/1205-prp-clean
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp-clean/docs/logs/CHAT-1205-PRP-87.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: #530
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6e8a876b）: https://github.com/retroeater/mj-logs/tree/main/guide/6e8a876b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e8a876b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e8a876b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e8a876b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e8a876b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e8a876b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e8a876b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md

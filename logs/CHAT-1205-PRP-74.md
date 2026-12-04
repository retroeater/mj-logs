# CHAT-1205-PRP-74

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp（リモートに無いので origin/cloudflare から作成）
- 着手時HEAD: 27265f15d（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ を公開する（公開の段の戻し 36fea8612 を revert してマージする）
Chat-Ref: CHAT-1205-PRP-74
マージ: 承認済み（条件: 下の手順2 の確かめがすべて通ること。テスト〈CLAUDE.md の Python・Node すべて〉が通り、公開中のページの生成物の差が「公開の段」の表〈CHAT-1203-PRP-54 のログの R-1〜R-14〉で説明できるものだけで、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること）
貼る時機: いつでも（CHAT-1204-PRP-73 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージ、下の issue の操作を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1204-prp-nenpyo（年表、#712）には触らない

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
「連盟プロ」を pro/ として公開する（#641）。公開の段は、第1弾のマージ（CHAT-1204-PRP-55）で戻しのコミット 36fea8612 として cloudflare に入っているので、それを revert して入れる。旧 `jpml_pros.html` の転送（P1）と旧ページの退役（#645）は、この後に別に行う。

### 決定（平野さん）
- 公開は「公開の段の戻し 36fea8612 の revert」で入れる（2026-12-03 の案1、CHAT-1203-PRP-54・55）
- 公開の前に入れる変更はすべて入った。年表は今回の対象から外した（2026-12-04、#712）
- 公開前の Search Console の基準は、公開のマージの指示の冒頭で Code が `fetch-gsc.yml` を手動実行して取る（旧 `jpml_pros.html` への着地の件数も表にする。2026-11-15）
- 公開の日に閉じる issue: #13・#24・#82・#405・#644・#195・#173・#219（2026-12-01・03）
- 公開の日に題を直して残す issue: #238（#696 への参照を足す）・#139（題の案「check_image_links.py の対象を pro/ 以外の生成済みページへ広げるか決める」）（2026-12-01）
- P1 の後に閉じる issue（#159・#23・#245・#22・#416・#420）、退役の日に閉じる issue（#596・#547・#237・#135）は、この指示では閉じない
- 告知動画は公開の後に作る（2026-12-03）
- このマージは承認済み（上の条件つき。2026-12-05）

### 前提（チャット側。平野さんの決定ではない）
- revert の衝突: 36fea8612 の後に cloudflare に入った変更（PRP-56〜73・AIC・TRP・LVP ほか）と重なる所は、cloudflare の今の形を土台に、公開の段の変更（R-1〜R-14 の各行の「何を戻したか」の逆）を通し直す（2026-11-30 の O7 の決定の形）。解き方をファイルごとにログに表で書く。R-1〜R-14 で説明できない衝突は止まる
- revert で、決定で外したもの（年表の面・pro/ のトップの「きょう」・成績ページの名前の面の X・YouTube のアイコン〈2026-12-01 の決定で5大会とも外す〉など）が戻ってこないかを確かめる。戻ってくるなら戻さない形に解く
- 公開の段の「公開の日に効く」所見（CHAT-1203-PRP-53 の F-4・F-14・F-15・F-16・F-31・F-32・F-34 の249行）は、revert の後の形で1件ずつ確かめて表に書く。F-4（members のテスト）は revert で members が戻れば通ることを確かめる。F-16（`.mj-pro-sns`）は revert の後に使う所が無ければ消す。F-32 は所見の直しの案（`names.slice(0, NAMES_MAX)`）で直す。F-34 の249行は ask-worker.md を実際の動き（在籍者の名簿も受ける）に直す。F-31（2文字の名前）は動きを変えず `簡略化:` を書く
- 公開の段の生成物（sitemap-pro.xml・`sitemap.xml`・ナビ・`llms.txt`・canonical・noindex を外したページ）は、revert の後に作業ブランチの ref で作り直して作る（手で書かない）。サイトマップの `<lastmod>` は #265 のとおり手で直さない
- AI 検索の名字・player・redo のテストが落ちたら、落ちたテストの名前をログに書いて止まる（AIC-64 は cloudflare に入っている。AIC に知らせるため）
- 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-74）の節を足し、`docs/notes/pro-pages.md`・`docs/handover.md` などの「未公開」の記述を公開の形に直す（R-12 の逆）。#641 に着手と完了をコメントし、本文の「公開の日・その後にやること」の該当の行に済みを付ける

## 手順
1. 基準とブランチ: `fetch-gsc.yml` を cloudflare で手動実行し、公開前の基準（サイト全体と旧 `jpml_pros.html` への着地の件数）をログに表で書く。work/1205-prp で 36fea8612 を revert し、上の前提のとおり衝突を解く
2. 確かめ: テストを全部回す。作業ブランチの ref で、公開の段に関わる生成（pro/・サイトマップ・ナビ・AI 検索のデータほか、R-1〜R-14 の範囲）を作り直す。origin/cloudflare との生成物の差を一覧にし、R-1〜R-14 で説明できることを確かめる。プレビューで、pro/ のトップ・個別ページ2件・比較ページが noindex でなく canonical があること、ナビの「連盟プロ」が /pro/ に行くこと、成績ページの写真から個別ページに行けること、`/pro/<slug>` が 301 で `/pro/<slug>/` になることを確かめる。レビュー（新しい文脈のサブエージェント、差分全体、2回まで）を受けて直す
3. マージと後片付け: 条件を満たせば cloudflare へマージし、マージの後の作り直し・サイトマップの同期・本番の `Workers Builds: mj` が success か、本番で上の2のプレビューと同じことが成り立つかを確かめる。issue を上の決定のとおり閉じる・題を直す（閉じるときは公開の SHA を書く）。P1 の手順（`workers/pros-redirect` を Cloudflare に入れるために平野さんがする手作業）を、`docs/notes/` の該当の所から抜き出して「判断が必要なこと」に短く書く

## 止まる条件
- R-1〜R-14 で説明できない衝突、または生成物の差
- 決定で外したものが revert で戻り、戻さない形に解けない
- 上の前提の AI 検索のテストの止まる条件
- 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計60分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。公開の SHA、閉じた issue・題を直した issue、P1 の手順を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-74.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- 作業ブランチ: work/1205-prp はリモート・ローカルとも無いので `git checkout -b work/1205-prp origin/cloudflare`

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp/docs/logs/CHAT-1205-PRP-74.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 278d410d）: https://github.com/retroeater/mj-logs/tree/main/guide/278d410d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/278d410d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/278d410d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/278d410d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/278d410d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/278d410d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/278d410d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/27265f15.md

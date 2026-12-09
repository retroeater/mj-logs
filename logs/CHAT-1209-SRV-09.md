# CHAT-1209-SRV-09

- 着手日時: 2026-12-09
- 対象issue: なし
- ブランチ: work/1209-srv
- 着手時HEAD: 0bb27edaa7

## 指示

【Claude作成】Claude Code 向け指示：済んだ指示文の写し docs/review-followup-instructions.md を削除する（ドキュメントのみ） Chat-Ref: CHAT-1209-SRV-09 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1209-SRV-08 のマージの後（cloudflare に 7d2acdaff5 が入っていること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。`git merge-base --is-ancestor 7d2acdaff5 origin/cloudflare` が偽なら、何もせず止まる。

目的
`docs/review-followup-instructions.md`（2026-09-12 に済んだ指示文の写し、333 行）を削除する。CHAT-1209-SRV-07 の調べで、今も使う手順が1つも無く、規則として参照する場所も無いと分かったため。
決定（2026-12-09、平野さん）

* `docs/review-followup-instructions.md` は、不要なら削除する
* これで、同じ日の先の決定「#4 の項の文（『現行サイトに作り込みすぎない』方針との整合を再確認したい）はそのまま残す」は、文書ごと消える形に置き換わる

前提（チャット側。平野さんの決定ではない）

* SRV-07 の調べ（cloudflare bc1f5d2be9 の時点。要確認）: 文書の全 17 項が「済んだ写し・記録」で、今も使う手順は無い。参照元は次のとおりで、どれも記録として名前に触れるだけ
   * `scripts/tests/test_sync_guides.py`（写さないパスの例として名前を使うだけ）
   * `docs/notes/handover-archive-2026.md`（handover 7章の表から外した記録。「ファイルは残している」）
   * `docs/decisions/operations.md`（CHAT-1009-REV-02 の記録）
   * docs/logs の過去のログ8件、issue 5件（#645・#531・#492・#84・#210）
   * CLAUDE.md・docs/handover.md・`.claude/`・`.github/workflows/` には無い
* 参照元の扱いの案
   * `docs/notes/handover-archive-2026.md` の「ファイルは残している」の所は、「2026-12-09 に削除した（CHAT-1209-SRV-09）。中身は git の履歴にある」に置き換える
   * `docs/decisions/`・docs/logs・issue の過去の記録は直さない（当時の記録のため）
   * `scripts/tests/test_sync_guides.py` は変えない（名前を文字列として使うだけで、ファイルの有無に依らないはず。要確認）
* 削除する前の最後のコミットの SHA を、ログと docs/decisions に書く（後で中身を探せるように）
* この文書は公開されず（`.assetsignore` の `docs`）、mj-logs への写しの対象でもない

手順

1. `docs/review-followup-instructions.md` を参照する場所を、リポジトリ全体（docs/logs を含む）で洗い出し、「前提」の一覧と比べる。「前提」に無い参照のうち、今も使う手順・規則・スクリプト・ワークフローからの参照があれば止まる。
2. 先に `python3 -m unittest discover -s scripts/tests` を回して通ることを確かめ、文書を削除し、`docs/notes/handover-archive-2026.md` の記述を置き換え、もう一度テストを回す。
3. docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-09）` の節で「決定」を記録し、同じファイルの CHAT-1209-SRV-07・08 の節に「#4 の項の文を残す」「文書は変えない」の記録があれば、docs/decisions/README.md の書き方で置き換えの注記を足す。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に 7d2acdaff5 が入っていない
* 今も使う手順・規則・スクリプト・ワークフローが、この文書を参照している（削除せずに報告する）
* 削除の後でテストが落ちる（削除を戻し、落ちたテストと理由を報告する。テストは直さない）
* 変更が docs/review-followup-instructions.md・docs/notes/handover-archive-2026.md・docs/decisions/・docs/logs/ の外に及ぶ必要が出た
* 未マージの work/ ブランチが、同じ2つの文書を変えている、または取り込みで衝突する
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。`## 経過` に、参照元の一覧（全件）、削除する前の最後のコミットの SHA、テストの結果（削除の前後）を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`## 指示` 欄の末尾は指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。`git merge-base --is-ancestor 7d2acdaff5 origin/cloudflare` は真。`origin/work/1209-srv` は cloudflare にマージ済みで、ローカルの `work/1209-srv` は cloudflare の祖先なので `git merge --ff-only origin/cloudflare`（963633b83b..0bb27edaa7）で進めた
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で、`docs/review-followup-instructions.md`・`docs/notes/handover-archive-2026.md` を変えているものは無い（三点の diff で確かめた）
- 参照元の洗い出し（リポジトリ全体、docs/logs を含む。`grep -rn review-followup-instructions`）: 全件
  - `scripts/tests/test_sync_guides.py:24`: `test_other_paths_are_not_copied` で、写さないパスの例として文字列を `sync_guides.is_guide()` に渡すだけ。ファイルの有無に依らない（削除の後もテストは通った）
  - `docs/notes/handover-archive-2026.md:406`: handover 7章の表から外した記録（「ファイルは残している」）→ 置き換えた
  - `docs/decisions/operations.md:293`（CHAT-1009-REV-02 の記録）: 直さない
  - `docs/decisions/site-review.md:468`（CHAT-1209-SRV-07 の決定「#4 の項の文はそのまま残す」）: 置き換えの注記を足した
  - docs/logs の過去のログ8件: CHAT-1208-GDV-07・CHAT-1209-SRV-05・CHAT-1205-PRP-84・CHAT-1209-TOP-53・CHAT-1209-TOP-54・CHAT-1209-SRV-07・CHAT-1209-SRV-04・CHAT-1206-PRP-98（直さない）
  - 前提に無かったもの: docs/logs/CHAT-1209-SRV-08.md（2か所。前の指示の記録）と、このログ自身。どちらも記録で、今も使う手順・規則・スクリプト・ワークフローではない
  - 文書自身の 260 行目（自分の扱いの記述）
  - CLAUDE.md・docs/handover.md・`.claude/`・`.github/workflows/`・`scripts/`（テストを除く）には無い
  - issue（#645・#531・#492・#84・#210）は過去の記録なので直さない（この指示では検索し直していない）
- 削除する前の最後のコミット: 8d37d7c857（このファイルに触れたコミットはこの1つだけ。`git log -- docs/review-followup-instructions.md`）
- テスト: 削除の前 `python3 -m unittest discover -s scripts/tests` は OK（2899 件）、削除と置き換えの後も OK（2899 件）
- 成果物のコミット c573d3b61a（削除と handover-archive-2026.md の1行）。docs/decisions/site-review.md に SRV-09 の節を足し、SRV-07 の節の「そのまま残す」の行末に「→ 置き換え: 2026-12-09（CHAT-1209-SRV-09）」を付けた。SRV-08 の節に「文書は変えない」の記録は無い（決定に含めていなかった）ので注記なし
- コード・生成物・ワークフロー・配信設定は変えていないので、サブエージェントのレビューは行っていない

- 公開対象の検査（check-assets の check-run `check`）: c573d3b61a で completed / success
- マージ: 再 fetch で cloudflare が進んでいた（0bb27edaa7..5ce2203573）ので `git merge origin/cloudflare` で取り込み（衝突なし）、テストが通る（OK）ことを確かめ、`git merge-base --is-ancestor origin/cloudflare HEAD` が真、差が docs/review-followup-instructions.md・docs/notes/handover-archive-2026.md・docs/decisions/site-review.md・このログだけであることを確かめて `git push origin work/1209-srv:cloudflare`（5ce2203573..9d8bc3d908）

## 報告

- 状態: 完了
- ブランチ: work/1209-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1209-SRV-09.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-srv
- 確認用URL: なし（docs のみ）
- マージ: 済（9d8bc3d908、work/1209-srv → cloudflare）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj aa7b41b4）: https://github.com/retroeater/mj-logs/tree/main/guide/aa7b41b4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/aa7b41b4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/aa7b41b4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/aa7b41b4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/aa7b41b4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/aa7b41b4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/aa7b41b4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md

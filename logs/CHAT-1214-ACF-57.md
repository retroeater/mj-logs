# CHAT-1214-ACF-57

- 着手日時: 2026-12-13
- 対象issue: #357・#641・#564・#668・#688
- ブランチ: work/1214-acf
- 着手時HEAD: d33fa44ea0

## 指示

【Claude作成】Claude Code 向け指示：2026-12-14 の #357 の通知42件を、担当の系列の issue へコメントで渡す Chat-Ref: CHAT-1214-ACF-57 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1214-acf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-acf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-acf を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-12-14 の週次の削除は 189件（フォルダ 19件・ファイル 380件）、#357 の通知は 42件（コメント 7677388319）。通知のほとんどは、pro/ の公開（12/4〜12/6）の前後に指示が集中した PRP の系列のログ。ACF が代わりに論点を判断せず、担当の系列の issue へ「どのログが残っているか・どう直せば消えるか」をコメントで渡す。
決定（2026-12-14、平野さん）

* 12/14 の #357 の通知の42件は、2026-11-23（CHAT-1123-ACF-55）と同じ形で、担当の系列の issue へコメントで渡す。ログの状態・項目は ACF では直さない

前提（チャット側。平野さんの決定ではない）

* origin/cloudflare（d33fa44ea0）で `python3 scripts/cleanup_logs.py --dry-run --json` を取ったチャット側の結果（2026-12-14 朝）:
   * ① 判断待ち・中断 21件: CHAT-1104-PRP-14・18・19・20、CHAT-1127-LVP-50、CHAT-1130-PRP-21・22、CHAT-1201-PRP-37・38・39・41・42・43・44、CHAT-1202-PRP-45・46、CHAT-1203-PRP-47・48・49・50、CHAT-1204-PRP-72
   * ② 完了なのに「判断が必要なこと」か「エラー」が「なし」でない 21件: CHAT-1130-PRP-30、CHAT-1204-PCR-05、CHAT-1204-PRP-65・67・69・70・73、CHAT-1205-PCR-06、CHAT-1205-PRP-74・85・86・87・90・91・94、CHAT-1205-WKP-35・36・37、CHAT-1206-PRP-103・113・97
   * 系列ごと: PRP 36件（① 20・② 16）、WKP 3件（②）、PCR 2件（②）、LVP 1件（①）
* 渡す先の案（要確認。issue が閉じていたら、その系列が今使っている open の issue を、系列の最新のログの `## 報告` の「issue」から選ぶ。選べなければコメントせず「判断が必要なこと」に書く）:
   * PRP: #641（open）
   * WKP: #564（open）
   * PCR: CHAT-1204-PCR-05 の報告の issue は #668
   * LVP: CHAT-1127-LVP-50 の報告の issue は #362・#688（#362 は 2026-11-30 に閉じた）
* 直し方の文（コメントに書く。正は docs/notes/branch-operations.md「作業ログの寿命」と docs/instruction-template.md の「続きの指示」の項目。今の文面を読んでから書く）:
   * ①: 列の末端のログの論点が済んでいれば、状態を「完了」に・「判断が必要なこと」を「なし（回答: …）」に直す。論点が残るなら issue か docs/notes/ へ移してから直す。末端が完了になれば、列の全部が次の週次で自動で消える
   * ②: 「判断が必要なこと」「エラー」に残る中身が済んでいれば「なし（…で済み）」に直す。残るなら issue へ移してから直す。「未確認の項目」は残っていてよい（2026-11-16 から、完了のログは「未確認の項目」があっても消える）
* 2026-12-14 の週次で、フォルダの付いたログと一緒にフォルダが消えることを本番で初めて確かめた（#585 の自動化。削除のコミット 16bd1cb94d に .md 以外 380件）

手順

1. `python3 scripts/cleanup_logs.py --dry-run --json <出力先>` を取り、前提の42件と同じかを確かめる（差は名前の一覧で経過に書き、今の実物に合わせる）。① は、続きの列を辿って「列・末端のログ・末端の状態」を系列ごとの表にする（全件）。② は、ログごとに「なし」でない項目の名前を表にする（全件。中身は写さず、項目の名前だけ）
2. 系列ごとに、前提の渡す先の issue に1コメントずつ書く（着手中のコメントは #357 に書く。渡す先の issue の本文・状態・ラベルは変えない）。中身は、#357 の 2026-12-14 の通知へのリンク、手順1の表（その系列の分）、前提の「直し方の文」。同じ趣旨のコメント（#357 の 12/14 の通知を受けたもの）が既にあれば書かない。末尾に `Chat-Ref: CHAT-1214-ACF-57`
3. #357 に、渡した先（系列・issue・件数）を1コメントで書く（末尾に Chat-Ref）。docs/decisions/ に上の「決定」を足す

止まる条件

* 手順1で、通知の対象が前提と半数以上違う（何もコメントせずに止まる）
* 渡す先の issue に他セッションの着手中コメントがあっても止まらない（コメントを足すだけのため。ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-ACF-57.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。ACF は最初の指示でないため識別子の重複確認は対象外。新しいコンテナで、`git fetch --prune origin`・`git fetch --unshallow origin` のあと、work/1214-acf はローカル・リモートとも無く、origin/cloudflare（d33fa44ea0）から作成
- 手順0: 指示欄の末尾は指示文の最後の行と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り（欠けなし）

## 報告

- 状態: 作業中
- ブランチ: work/1214-acf
- ログ: https://github.com/retroeater/mj/blob/work/1214-acf/docs/logs/CHAT-1214-ACF-57.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1214-acf
- 確認用URL: なし
- マージ: 未
- issue: #357
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b6d85423）: https://github.com/retroeater/mj-logs/tree/main/guide/b6d85423

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/16bd1cb9.md

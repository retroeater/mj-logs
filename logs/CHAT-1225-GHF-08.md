# CHAT-1225-GHF-08

- 着手日時: 2026-12-25
- 対象issue: #564
- ブランチ: work/1225-ghf-backup
- 着手時HEAD: 1ac74552bc6c7180d499b3f2013b5ad3c8a5aa74

## 指示

【Claude作成】Claude Code 向け指示：リポジトリと issue を毎月1日に Google ドライブの共有ドライブへ保存する
Chat-Ref: CHAT-1225-GHF-08
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-ghf-backup を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-ghf-backup の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-ghf-backup を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
GitHub のアカウントやリポジトリが使えなくなっても戻せるように、mj の全履歴と issue を、GitHub の外（Google ドライブ）へ月1回保存する（#564）。
決定（平野さん）

* 2026-12-24: リポジトリと issue の月1回の外部保存を採用し、保存先は Google ドライブにする（R2 は選ばなかった）
* 2026-12-24: 見送り: mj-logs の ruleset、書き込み用 Secret の cloudflare ブランチ限定、issue のステータスとボード
* 2026-12-24: Google の鍵の ID 連携（#430）は、2027-01-11 の鍵の棚卸し（#601）に任せる
* 2026-12-24: CHAT-1224-GHF-07 の候補8件は、すべて「優先: 高」にする（ラベルはチャット側が同じ日に付けた）

前提（チャット側。平野さんの決定ではない）

* 用意は済んでいる（2026-12-25、平野さんの画面で確認）: 共有ドライブ「ryoei.pro」（この保存のために新しく作った。空）、サービスアカウント `backup-writer`（この共有ドライブの「コンテンツ管理者」）、mj の Actions の Secret `BACKUP_DRIVE_SA_KEY`（JSON の鍵）。鍵で実際に書けるかは（要確認）
* Google Drive API が有効かも（要確認）。無効なら止まって、平野さんに頼む画面を報告に書く
* チャット側の判断（形）:
   * 直近3か月分を残す（平野さんに伝えてある）。古い分は、新しい分の保存と確かめが済んだ後にだけ、この仕組みが付けた名前のファイルに限ってゴミ箱へ移す。完全な削除はしない
   * 保存するのは、mj の全ブランチ・タグの全履歴と、issue・PR の本文・コメント・ラベル・状態（開閉とも）。mj-logs は mj の写しなので入れない。issue に貼った画像は対象外にし、その旨を文書に書く
   * 新しいワークフローのファイルは足さず、run-monthly.yml のジョブとして足す。予約の起動で動き、手動ではこのジョブだけを動かせる入力を付ける（ほかの本を動かさずに、作業ブランチで試すため）。ふだんの手動実行（入力なし）では保存しない
   * 新しいパッケージは足さない。GitHub 側は読み取りの権限だけにする
   * 共有ドライブの ID・メールアドレス・プロジェクト ID は、コード・ログ・実行の出力・文書に書かない（共有ドライブは、鍵で見えるものの中から名前で探せる）
* この指示は Secret の使い始めを含み、「止めるもの」に当たる見込みなので「判断待ちで止まる」にしてある。試した結果を見て、平野さんが「マージ可」を返す
* リポジトリの大きさは約 730MB（2026-12-25、REST の size）。issue と PR は計 815件、コメントは約 5,900件

手順

1. 作業ブランチの手動実行で、小さなファイル1つを共有ドライブに書けることを先に確かめる（試しのファイルはゴミ箱へ移す）。通ったら保存のジョブを作る。失敗はジョブの失敗として分かる形にし、途中までのファイルを「保存できた」と数えない
2. 作業ブランチの手動実行で1回本当に保存し、続けて共有ドライブから取り直して戻せることを確かめる: 履歴を新しいフォルダに clone でき、`git fsck` が通り、ブランチ・タグの先頭が保存したときの GitHub と一致する。issue・コメントは件数が GitHub と一致する。古い分の片付けは、残すもの・移すもの・触らないもの（ほかの名前のファイル）を選ぶ所をテストで確かめる。所要・課金の分・ファイルの大きさを報告に書く
3. 文書と記録: docs/notes/recovery.md に戻し方（GitHub が使えないときの手順を、平野さんがする所と Code がする所に分けて）、docs/notes/credentials.md に鍵の行と失効のしかた、ワークフローの説明の文書を直す。docs/notes/chat-routines.md「issue のコメントとラベル」の「チャットのセッションから書けるかは未確認」は、2026-12-24 にラベルとコメントを書けたので直す。決定を docs/decisions に書き、CHAT-1224-GHF-07 のログの「判断が必要なこと」に回答を書いて状態を完了にする。#564 に結果をコメントし、復旧の手順書と鍵の台帳を触ったことを CFU・SIM の系列あてに1行添える

止まる条件

* #564・#601・#430 に、同じ保存か run-monthly.yml を扱う他セッションの着手中コメントがある。または、同じ目的の issue・未マージの work/ ブランチがもうある
* 手順1の試しで書けない（権限・組織の設定・API が無効・保存容量）。設定や権限は変えずに、出たエラー（識別子は伏せる）と、平野さんに頼む画面のリンクを報告に書いて止まる
* 共有ドライブ「ryoei.pro」に、この指示が作ったもの以外のファイルがある、または `backup-writer` からほかの共有ドライブも見える
* 新しいパッケージ・新しいワークフローのファイル・GitHub 側の書き込み権限が要る
* 1回の所要が30分を超える
* 未マージの work/ ブランチが run-monthly.yml・docs/notes/recovery.md・docs/notes/credentials.md の同じ行・節を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く、#277）
* 差分が .github/workflows/run-monthly.yml・scripts・docs の外に出る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-GHF-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5b193500）: https://github.com/retroeater/mj-logs/tree/main/guide/5b193500

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5b193500.md

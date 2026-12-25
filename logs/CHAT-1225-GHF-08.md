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

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミットなし、`GHF` はこのセッションだけ、雛形の行の欠けなし。指示欄の末尾は指示文の最後の行と一致
- #564・#430 に、同じ保存か run-monthly.yml を扱う他セッションの着手中はなし。#601 の着手中（CHAT-1225-SIM-08、台帳の直し）は 10:08（UTC）に完了し、cloudflare に入っていた。取り込んでから台帳を直した
- 同じ目的の issue は無し（バックアップ・Google ドライブ・外部保存・bundle で検索）。未マージの work/ で run-monthly.yml・recovery.md・credentials.md を変えているものも無し
- 共有ドライブは空（0件）、`backup-writer` から見える共有ドライブは「ryoei.pro」の1つだけ

### 手順1: 書けるかの試し

- run-monthly.yml に入力 `backup`（none・probe・save）とジョブ `backup` を足し、作業ブランチで probe を手動実行（run 51770003042、success）。書き込み・取り直し・ゴミ箱へ移すことができた。Drive API は有効。ほかの10ジョブは全部飛んだ

### 手順2: 保存と、戻せることの確かめ

作りは `scripts/backup_to_drive.py` と `scripts/lib/drive_backup.py`。1回の流れは、履歴と issue を取る → 2つのファイルを置く → 共有ドライブから取り直して確かめる → manifest を置く → 古い分をゴミ箱へ。manifest の無い回は「保存できた」と数えない。

| 実行 | 結果 |
|---|---|
| 1回目（run 51770387962） | 失敗。何も置く前に止まった。issue の一覧の API が最後のページの番号を返さず、件数を1と読んだ。GraphQL で数える形に直した |
| 2回目（run 51770779881） | success。bundle 748.7MB、issue 3.7MB、ジョブ 3分47秒 |
| 3回目（run 51771594309、レビューの直しの後） | success。bundle 758.5MB、issue 3.7MB、ジョブ 3分40秒 |

3回目で確かめたこと（取り直したファイルで）:

- 新しいフォルダへの clone と `git fsck --full` が通った
- ブランチ 264・タグ 0 の先頭が、保存したときの GitHub（`git ls-remote`）と全部一致した
- issue と PR の計 832件、コメント 5,903件、ラベル 43件が、保存したときの GitHub の件数と一致した。取り直したファイルの件数も同じ
- 前提の「815件」は issue だけの数で、PR 17件を足すと 832件

所要と課金の分: 1回 約3分40秒。GitHub はジョブごとに分へ切り上げるので、月4分の見込み（課金の API は 0 を返し、実測はできなかった）。今日の試しは 1＋2＋4＋1＋4 で計12分の見込み。

古い分の片付けは、残す・移す・触らないをテストで確かめた（`scripts/tests/test_backup_to_drive.py`）。実物では3か月分がまだ無いので、移した数は0件。

### 検証

- テスト全件: 4,679件 OK（`python3 scripts/run_tests_parallel.py`）。期待値を変えたのは `test_run_monthly.py` の2件（xmetrics・security が、外部保存だけの手動実行では飛ぶようになったため）
- `check-assets.yml`: 71a9317866 で success（run 51772035469）

### レビュー（サブエージェント、2回と、小さな直しの差分に1回）

| 指摘 | 扱い |
|---|---|
| 要修正: 置いた直後の manifest がドライブの一覧に出ず、4か月分が残りうる（2回目の実行で「残り2件」と出ていた） | 直した（857e78abef）。3回目の実行では、合計6件と正しく出た |
| 要修正: 約750MB の bundle をクラウドのセッションに渡す手順は、できる根拠が無い | 直した（857e78abef）。PC で送る手順にした |
| 進まないアップロードに打ち切りが無い／probe のゴミ箱の確かめが空振りしうる／既定のブランチの有無を見ていない／場所を直すコマンドの誤り | 直した（857e78abef） |
| MD5 の合わない manifest を置き、ゴミ箱へ移すことも失敗すると、その回を数える | 見送り（二重の失敗が要る。ジョブは失敗で分かる） |
| `scheduled` と `backup` を両方付けると全部動く | 意図どおり（入力の説明に「一緒に付けない」と書いた） |
| 2回目: 要修正なし。軽微4件（文書2・テスト2） | 直した（3ec4771991） |
| 追加の1回: 要修正なし。軽微1件（文書のコマンドの名指し） | 直した（71a9317866） |

- 戻し方の「新しいリポジトリへ送る」は、小さなリポジトリのテストで確かめた。本物の大きさで GitHub へ送ることは試していない

### 手順3: 文書と記録

- docs/notes/recovery.md「5. GitHub が使えない」、credentials.md（鍵 G6 と失効のしかた）、github-actions.md、google-cloud.md・cloudflare.md・static-generation.md・handover.md の1行ずつ、chat-routines.md「issue のコメントとラベル」の未確認の記述、docs/decisions/operations.md
- CHAT-1224-GHF-07 のログを完了にした。候補の8件に「優先: 高」が付いていることを確かめた

### マージ

- 2026-12-25 20:07（日本時間）: 平野さんから「マージ可 CHAT-1225-GHF-08」を受け取った
- origin/cloudflare を取り込んだ（衝突なし）
- テスト全件 4,698件 OK、check-assets success（run 51775268439、7bd2d05f64）、check_before_merge.py merge 通過
- cloudflare へ `1a209c0b45..7bd2d05f64`

## 報告

- 状態: 完了
- ブランチ: work/1225-ghf-backup
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1225-GHF-08.md
- 比較URL: https://github.com/retroeater/mj/compare/1a209c0b45...7bd2d05f64
- 確認用URL: なし（ページは変わらない）
- マージ: 済（7bd2d05f64）
- issue: #564（結果 https://github.com/retroeater/mj/issues/564#issuecomment-8063793186 ）

  共有ドライブへの保存は、作業ブランチの手動実行で本当に動いた。取り直したファイルから、264ブランチの全履歴と、issue・PR 832件、コメント 5,903件が戻ることを確かめた。1回 約3分40秒（月4分の見込み）、約760MB。3か月分で約2.3GB
- 判断が必要なこと: なし（回答: マージ可）
- 未確認の項目:
  - 予約の起動での最初の保存は 2027-01-01 02:00。その日の「月次の運行」のジョブ `backup` が success で、実行サマリに「保存できた」と出ているかを見る
  - 仮置き: 今日の試しの2回分（計約1.5GB）は消さずに残した。12月分として数え、1〜3月の保存がそろうとゴミ箱へ移る／ほかの案は、片方を手で消す／いつでも消せる
  - 仮置き: 戻し方の文書も GitHub にあり、GitHub が使えないと開けない。「チャットの Claude に頼む」と書くだけにした／ほかの案は、文書の写しを共有ドライブに置く（保存の仕組みはほかの名前のファイルに触らない）／後から足せる
  - issue を新しいリポジトリへ戻す道具はまだ無い（中身は保存してある）
  - 約760MB の履歴を GitHub の新しいリポジトリへ送れるかは試していない
  - 古い分をゴミ箱へ移すことの実物の確かめは、4か月分目がそろう 2027-03-01 の回になる。その回の実行サマリの「古い分をゴミ箱へ移した」の件数を見る
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 915f8f9d）: https://github.com/retroeater/mj-logs/tree/main/guide/915f8f9d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5b193500.md

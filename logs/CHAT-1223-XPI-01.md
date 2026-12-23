# CHAT-1223-XPI-01

- 着手日時: 2026-12-23
- 対象issue: なし（手順1で起票する）
- ブランチ: work/1223-xpi
- 着手時HEAD: c2ac3526f6663e5cf90b35f9413ed3fb175ade29

## 指示

【Claude作成】Claude Code 向け指示：X の自己紹介欄のリンクから、SNS ブックの YouTube・note の空欄の候補を作る
Chat-Ref: CHAT-1223-XPI-01
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-xpi の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-xpi を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
連盟プロ本人が X の自己紹介欄・プロフィールのリンクに載せている YouTube・note を拾い、SNS ブック【2】の空欄を埋める候補として R_候補 の「候補」タブに出す。値は月次の取得で【5】X数値に既にあるので、X API は呼ばない。
決定（2026-12-23、平野さん）

* X API を使う改善案20個への採否（番号はチャットで出した案の番号）。着手は 1 と 4 から
   * 採用: 1 自己紹介欄のリンクから YouTube・note の空欄を埋める／3 AI 検索で SNS の質問に答える／4 ryoei.pro に触れた投稿を朝の報告に出す（@retroeater・「平野良栄」等のエゴサーチも含める）／5 告知投稿の効果を月次で記録する／6 X の費用を月1回の費用の表に自動で入れる／14 表示名・自己紹介の変化を月次で知らせる
   * 却下: 2 X の表示名を /pro/ の検索に使う・10 個別ページから固定ポストへのリンク・15 放送対局の当日の告知投稿へのリンク（X の表示名・固定ポストはよく変わるので信頼していない。麻雀プロは直近の告知を載せがち）
   * 却下: 7 優勝者の投稿へのリンク（恣意性を入れたくない。ポストの無い人・載せたくない人もいる）
   * 却下: 13 優勝した月のフォロワー増（フォロワー数が正義、のようにしたくない）
   * 却下: 16 飲食店ログの投稿者を増やす・17 連盟公式のフォロー先から X が未登録の選手を探す・18 大会名の投稿数・19 選手のスペースの予定
   * 保留: 8 連盟公式の投稿を毎朝読む・11 「今日の一問」のヒントに X を使う・12 個別ページから /pro/sns/ へのリンク・20 アイコンやアカウント名の変更の即時の受け取り

前提（チャット側。平野さんの決定ではない）

* チャット側の判断:
   * 既存の仕組みに載せる。候補は R_候補 の「候補」タブに種別 G の行で足し、平野さんが「採用」にした行だけを、今の毎朝の更新が【2】の空欄に写す（docs/notes/research-candidates.md「G の照合」、docs/notes/sns-book.md「毎日の更新」）。【2】には直接書かない
   * Claude API・X API は呼ばない。増える費用は無い（YouTube Data API は今の割り当ての内）
   * 対象は、【5】の状態が「取得済み」で、【5】の X が今の【2】の X と同じで、【2】の YouTube か note が空欄の連盟プロ。「-」の欄は対象にしない
   * リンク集のサービス（lit.link・Linktree など）の先は開かない。短縮 URL は【5】の `entities` にある展開済みの URL で読む
   * 確度の決まりは緩めない。YouTube は今の `youtube_verdict()` の照合を通す。note は公式の API が無いので「未照合」とし、備考に「本人の X のプロフィールにリンクがある」と書く
   * 同じ人・同じ SNS・同じ ID の行が候補タブに既にあれば（状態を問わず）足さない
   * 起動は手動だけにし、月次の自動起動につなぐかは件数を見てから決める。新しいワークフローは作らず、既存のワークフローの入力で足りるか見て選ぶ
* 【5】の自己紹介・URL の値と、候補の一覧（名前・ID）はログ・issue に書かず、件数と run の番号だけを書く（docs/decisions/sns.md の CHAT-1222-SNR-16・SNR-18 の節）
* 空欄の人数と、リンクを載せている人数は未確認。手順2の dry-run で初めて分かる

手順

1. 同じ目的の issue と未マージの work/ ブランチが無いことを確かめ、無ければ issue を1件起票して（関係: #724・#792）着手中のコメントを残す。【5】の文・印の項目（`url`・`entities`・`description`）から YouTube・note のリンクを拾い、候補の行を作る処理を足す。既定は dry-run（シートに書かない）。リンクの読み取り・対象の絞り込み・重複の除外のテストを入れ、確かめる対象を外すと落ちることも確かめる
2. 作業ブランチで dry-run を手動実行し、SNS ごとに「空欄の人数・リンクのある人数・候補になる数（照合済み／未照合の理由ごと）・除いた数（ID の形が読めない、ほかの人と同じ ID、既に行がある）」を報告する。候補が 1〜100 件なら、マージ条件を確かめてマージする
3. マージの後、cloudflare で書く実行を1回だけ行い、書いた行の数が dry-run の候補の数と合うことを確かめる。docs/notes/research-candidates.md と docs/notes/github-actions.md の説明も実物に合わせて直す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* 同じ目的の issue・未マージの work/ ブランチ、または他セッションの着手中コメントがある
* 【5】に `url`・`entities`・`description` の列が無い、または取得済みの人の大半で空になっている
* dry-run の候補が 0 件、または 100 件を超えた（マージも書く実行もせず、件数の内訳を書いて止まる）
* X API・Claude API を呼ばないと作れないと分かった
* 書く実行の行の数が、dry-run の候補の数と違う（消さずに、差の理由を書いて報告する）
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* 外の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* 上の採否の一覧を docs/decisions/automation.md に足す
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-XPI-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c2ac3526.md

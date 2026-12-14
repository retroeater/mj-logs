# CHAT-1214-SNU-15

- 着手日時: 2026-12-14
- 対象issue: なし
- ブランチ: work/1214-snu
- 着手時HEAD: 002cc8c052

## 指示

【Claude作成】Claude Code 向け指示：最強戦の再生成の手動実行に「大会の当日は平野さんが GitHub の画面から起動してよい」を足し、決定を記録する
Chat-Ref: CHAT-1214-SNU-15
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1214-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
2026-12-13 は、最強戦ファイナルの当日に成績を何度も入れ直し、そのたびにチャットの指示と Code の実行で再生成した（指示9本・手動の再生成4回）。同じ日に何度も入力するときの進め方を決めたので、docs/notes/github-actions.md の最強戦の再生成の項に足し、決定を記録する。変更は docs のみ（ワークフロー・コードは変えない）。

### 決定（2026-12-14、平野さん）
- 大会の当日に「最強戦」シートを何度も入力する日は、平野さんが GitHub の画面から regenerate-saikyo.yml を起動し、最後に確かめの指示を1本だけ出す形でよい。基本的に発生しない（ファイナルをリアルタイムで視聴していたらやることがある、くらい）
- この指示は、次の条件が通ったら、完了報告のうえ cloudflare へマージしてよい: 変わるのが docs/notes/github-actions.md の最強戦の再生成の項（1〜2行）と決定の記録だけである／テストがすべて通り、ガイド文書のサイズの警告が出ない

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 同じ日に何度も入力すると、入力のたびにチャットの指示と Code の実行が要り、1日で指示9本になった（2026-12-13） | ガイド文（docs/notes/github-actions.md の regenerate-saikyo.yml の項に1〜2行） | 人が起動するかどうかの運用の決まりで、テスト・hook・ワークフローで決める対象が無い。今の項（「依頼で手動実行する」）の例外なので、同じ項に書くのが読み落としにくい |

- 今の項（チャット側が mj-logs のガイド 000915cd で見た。239行目）: 「`regenerate-saikyo.yml`: 最強戦の再生成は予約の起動では月曜だけなので、**「最強戦」シートを直した日は、依頼で cloudflare の ref・regenerate ありで手動実行する**（abema は既定の update。…2026-12-12 の決定、CHAT-1212-WKP-63）。手動実行は曜日に関係なく再生成する」。2026-12-12 の決定（docs/decisions/automation.md「2026-12-12（CHAT-1212-WKP-63、#564）」）は置き換えない。今回は、依頼を受けて Code が起動する形に、平野さんが自分で起動する形を足すもの
- 足す文の案（実物に合わせて変えてよい）: 「大会の当日など同じ日に何度も入力するときは、平野さんが GitHub の画面（Actions → 最強戦の再生成 → Run workflow、ブランチ cloudflare・abema: update・regenerate オン）から自分で起動してよい。その日の最後に、確かめの指示を1本だけ出す（できた・消えた・変わったページ、ABEMA のリンク、本番の表示。2026-12-14 の決定、CHAT-1214-SNU-15）」
- 画面の入力欄の名前・既定値は、チャット側は 2026-12-13 の実行ログ（「abema: update、regenerate: true」）から書いた。ワークフローの実物（`workflow_dispatch` の inputs の名前・説明・既定値）で確かめて、画面に出る名前で書く（要確認）
- 決定の書き場所の案: docs/decisions/automation.md（regenerate-saikyo.yml の手動実行の決定がある分野。README で確かめる）に「2026-12-14（CHAT-1214-SNU-15）」の節
- この項を引いているほかの文書（docs/notes/chat-routines.md「データ更新後の生成」、docs/handover.md、docs/notes/abema-book.md「「最強戦」シートの鍵の列を直すとき」など）に、「依頼で手動実行する」と書いた所があれば、食い違わないかだけ確かめる（直すのは食い違うときだけ。直すなら範囲を報告に書く）
- 平野さんが起動するときの注意（スプレッドシートを読み書きするほかの実行が動いていないこと、を平野さんに求めるか）は決めていない。案には入れていない（Sheets API の上限の待ちは仕組みの側にある。要るかどうかは Code の見立てを報告に書く）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確かめる）、あれば止まって報告する。regenerate-saikyo.yml の `workflow_dispatch` の inputs を読み、画面に出る名前・既定値を書く
2. 追記先の今の内容を読んでから、docs/notes/github-actions.md の regenerate-saikyo.yml の項に上の決定を足し、docs/decisions に決定の節を足す。上の「この項を引いているほかの文書」を `git grep` で洗い、一覧（ファイル・行・扱い）をログに書く。テストを全部流し、check-assets.yml のガイド文書のサイズの警告が出ないことを確かめる。直した後の項と足した節をログにそのまま引用する
3. 条件が通ればマージする

## 止まる条件
- 同じ論点の issue がある、他セッションの着手中コメントがある
- 変わるファイルが docs/notes/github-actions.md・docs/decisions・docs/logs のほかに出た（ほかの文書に食い違う記述があって直しが要るときは、直さずに、ファイルと行を書いて止まる）
- テストが1つでも通らない、またはガイド文書のサイズの警告が出た（マージせずに止まる）
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- 未マージの work/ ブランチが docs/notes/github-actions.md の同じ項を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（画面に出る入力欄の名前・既定値を報告に書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SNU-15.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 88a90376）: https://github.com/retroeater/mj-logs/tree/main/guide/88a90376

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/88a90376/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/88a90376/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/88a90376/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/88a90376/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/88a90376/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/88a90376/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2a7e7ac3.md

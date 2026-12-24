# CHAT-1225-KLD-02

- 着手日時: 2026-12-25
- 対象issue: #828
- ブランチ: work/1225-kld
- 着手時HEAD: 34af0ad1

## 指示

【Claude作成】Claude Code 向け指示：/calendar/ の公開カレンダーが、非公開になった・今日以降の予定が0件になったことを、毎朝の報告で分かるようにする

Chat-Ref: CHAT-1225-KLD-02

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-kld の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1225-kld を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
/calendar/ で登録できる7つの公開カレンダーのどれかが読めなくなった・空になったことに、毎朝の報告で気づけるようにする（#828 の案16）。

### 決定（2026-12-24、平野さん）
- 案16「カレンダーの見張り（非公開になったり、予定が0件になったりしたら知らせる）」を採用する（#828。docs/decisions への記録は CHAT-1224-KLD-01 のマージで済んでいる見込み。無ければ足す）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 新しいワークフロー・ジョブ・常設 issue は作らない。run-daily.yml のジョブ waiting（`scripts/count_waiting.py`）に項目を足し、mj-logs の morning.md の15節「平野さんの入力待ち」に出す。非公開に戻す・手入力の予定を足すのは平野さんの作業なので、この節に合う
- チャット側の判断: 出すのは次の2行だけにする。カレンダーの名前は /calendar/ の行の名前（例「最強戦 試合日程」）で書く
  - 登録用の URL で読めないカレンダー: N件（名前）
  - 今日以降の予定が0件のカレンダー: N件（名前）
- チャット側の判断: 利用者と同じ道筋で確かめるため、鍵は使わず、`scripts/generate_calendar_page.py` が作る登録用の URL（iCal）を読む。一時的な失敗は間をあけて読み直し、それでも応答が無いときは「取得できず」とし、読めない（非公開・削除）と分ける。Google が非公開のときに返す状態コードは要確認
- 2026-12-24 にチャット側が読んだ時点で、「最強戦 試合日程」は 2026-12-13 より後の予定が0件（シーズンの終わりなので異常ではない。毎朝1行出るのは受け入れる）。ほかの6つは今日以降の予定がある
- 繰り返しの予定（誕生日）は、元の予定の開始日が過去でも今日以降に数える
- CHAT-1224-KLD-01 の自己レビューの提案（#828 のコメント）のうち、docs/notes/hit-worker.md の「合計は `cal-*` の和と同じ」が導入した月と捨てた日に合わない件を、この指示で直す

## 手順
1. #828 に着手中のコメントをし、上の2行を足す。検査（読める・非公開・応答なし・0件・繰り返しの予定）を作り、直す前のコードで落ちることを確かめる
2. 作業ブランチで、ジョブ waiting に当たる部分を書き込みなしで動かし、7つのカレンダーの結果（読めたか・今日以降の件数・所要時間）を表で報告する。morning.md の15節に出る形も、実際の出力で示す
3. docs/notes の該当の記述（15節の項目の説明、hit-worker.md の上の1文）を直す

## 止まる条件
- 0件になるのが「最強戦 試合日程」だけにならない、または読めないカレンダーがある（直す前に報告する。一時的な失敗は読み直して確かめる）
- 新しい依存・鍵・権限が要る
- ジョブ waiting の所要時間が、足す前より2分以上長くなる
- 未マージの work/ ブランチが `scripts/count_waiting.py`・`scripts/morning_report.py`・`.github/workflows/run-daily.yml` の同じ行・関数を変えていて、実装の直後に試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- 差分の範囲: `scripts/count_waiting.py`・`scripts/morning_report.py`（要るときだけ）・要る共通の部品（`scripts/lib/`）・テスト・docs/notes の関係する記述・docs/decisions・docs/logs。生成物とワークフローは変えない見込み（ワークフローを変える必要があれば、作業ブランチの手動実行で確かめてから含めてよい）
- #828 に案16 が済んだことと、hit-worker.md の直しをコメントする。#828 は開いたままにする（案2・4 と検討の14件が残る）
- 本番の初回は、マージの後の最初の毎朝の運行。`## 報告` の「未確認の項目」に書く（チャット側が確かめる）
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-KLD-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 904b83cc）: https://github.com/retroeater/mj-logs/tree/main/guide/904b83cc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/904b83cc/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/57d5a12b.md

# CHAT-1130-DJA-02

- 着手日時: 2026-11-29
- 対象issue: #390, #426
- ブランチ: work/1130-dja-run
- 着手時HEAD: 4e4c4a4c7

## 指示

【Claude作成】Claude Code 向け指示：チャット側が直接動かしてよいワークフローに、道場部ゲストの書き込み（sync-dojo-calendar.yml）を加える
Chat-Ref: CHAT-1130-DJA-02
マージ: ドキュメントのみなので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1130-DJA-01 と並行して、別のセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-dja-run の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1130-dja-run を使う（CHAT-1130-DJA-01 が work/1130-dja を使って並行しているため分ける）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-dja-run origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
道場部ゲストの新しい月の書き込み（毎月の運用の手順3）は、平野さんが Actions の画面で手動実行していた。チャット側が直接起動できるようにし、平野さんの手作業を無くす（#390・#426）。

### 決定（2026-11-30、平野さん）
- チャット側が直接動かしてよいワークフローに、道場部ゲストの書き込みを加える（2026-11-13 の「log/ の再生成だけ」を拡張する）

### 前提（チャット側。平野さんの決定ではない）
- 今の決まり: `docs/notes/chat-routines.md`「log/ の再生成を直接動かすとき」の1行目（チャット側が直接動かしてよいのは `regenerate-page.yml` の cloudflare・`log_pages` だけ）と、`docs/decisions/operations.md` の 2026-11-13 の同じ決定（mj-logs の guide/358efe77 で読んだ。着手時に確かめ、食い違えば止まる）
- 加える範囲の案（文面は実物に合わせてよい）: `sync-dojo-calendar.yml` を cloudflare の ref・入力（画像のURL・対象の月）は空・「カレンダーに書き込む」付きで手動実行すること。チャット側は、平野さんがチャットで反映を頼み、#426 の最新の通知で「照合できない名前」が0件で、見出しの通知（「見出しが見つかりません」）が出ていないことを確かめてから起動する。画像のURL・対象の月を指定する実行（見出しの誤記・やり直し）は、今までどおり Code の指示を通す
- 起動の後は、今の2行目と同じく、実行の URL と結果（Summary の件数）をチャットで平野さんに報告する（Code のログに残らないため）
- 節の名前は「log/ の再生成を直接動かすとき」から、2つを含む名前（例「ワークフローを直接動かすとき」）に変えてよい。節の名前を指すほかの文書があれば一緒に直す（`git grep -n "log/ の再生成を直接動かすとき"`）
- `docs/notes/dojo-guest-calendar.md`「毎月の運用」の手順3（平野さんが手動実行する）を、平野さんがチャットに頼み、チャット側が起動する形に置き換える
- 規則を足す層の表（CLAUDE.md「Chat-Ref」節）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 道場部ゲストの毎月の書き込みは平野さんの手作業で、起動の条件（照合できない名前が0件・見出しの通知なし）は #426 の通知で機械的に確かめられる | ガイド文（`docs/notes/chat-routines.md` の既存の節を拡張） | チャット側の振る舞いの決まりで、テスト・hook・ワークフローでは確かめられない。ワークフロー自体が照合できない名前で止まるので、センサーは既にある |

## 手順
1. 前提の2文書と `docs/notes/dojo-guest-calendar.md`「毎月の運用」の今の内容を読み、同じ論点の open issue を検索する（クローズ済みも含めて確認し、あれば止まって報告する）。#426 に着手中のコメントを書く（本文・状態・ラベルは変えない）。
2. `docs/notes/chat-routines.md` の節と `docs/notes/dojo-guest-calendar.md`「毎月の運用」を前提のとおりに置き換える（追記で古い記述を残さない）。CHAT-1130-DJA-01 が `docs/notes/dojo-guest-calendar.md` の照合の記述を変えているので、取り込みで衝突したら止まる条件のとおりに扱う。
3. `docs/decisions/` の分野のファイル（operations.md か dojo-guest.md。2026-11-13 の決定がある operations.md なら、その行に置き換えの注記を付ける）に決定を足し、ドキュメントのみとして cloudflare へマージする。

## 止まる条件
- 前提（今の決まりの文面・場所）が実物と食い違う
- 同じ論点の issue がある、#426 に他セッションの着手中コメントがある
- 取り込みで衝突した。ただし `docs/notes/dojo-guest-calendar.md`・`docs/decisions/*.md` の両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- 差分にドキュメント（docs/）以外のファイルが入る
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（置き換えた節の新しい文面を `## 経過` に引用する）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-DJA-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 同じ Chat-Ref のコミット: なし。work/1130-dja-run はローカル・リモートとも無く、origin/cloudflare（4e4c4a4c7。CHAT-1130-DJA-01 のマージ済み）から作った
- 0. 指示欄の末尾は指示文の最後の行と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 貼る時機は「別のセッションに貼る」だが、CHAT-1130-DJA-01 と同じセッションに貼られた。DJA-01 は完了・マージ済みで並行していないため、そのまま進める。DJA-01 の dojo-guest-calendar.md の変更は cloudflare に入っており、取り込みの衝突は起きない

## 報告

- 状態: 作業中
- ブランチ: work/1130-dja-run
- ログ: https://github.com/retroeater/mj/blob/work/1130-dja-run/docs/logs/CHAT-1130-DJA-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-dja-run
- 確認用URL: なし
- マージ: 未
- issue: #390, #426
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 693ab02f）: https://github.com/retroeater/mj-logs/tree/main/guide/693ab02f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a27ab371.md

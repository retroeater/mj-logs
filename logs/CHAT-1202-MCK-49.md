# CHAT-1202-MCK-49

- 着手日時: 2026-12-02
- 対象issue: #304
- ブランチ: work/1202-mck
- 着手時HEAD: 4bcd95a09

## 指示

【Claude作成】Claude Code 向け指示：#304 の本文 (13) を直す（Observability の確かめ方の置き換えと、ビルド1回の所要時間の伸びの目安）
Chat-Ref: CHAT-1202-MCK-49
マージ: ドキュメントのみ（ログ・docs/decisions）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1202-mck の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1202-mck を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1202-mck origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
常設 issue #304（月次運用チェック）の本文 (13) を、2027-01 の回より前に今の決定に合わせる。(a) Observability の行は「Free のまま・1日 0.5GB の枠」の前提で書かれているが、2026-12-02 に有料の枠のまま使う決定に変わった。(b) ビルド1回の所要時間の伸びの目安を 2026-12-01 に決めた。

### 決定（平野さん）
- 2026-12-02: #304 (13) の Observability の確かめ方は、Observability → Usage で「その請求期間の取り込み量（GB）と Included 50 GB に対する割合」と「Billable が 0 か」を毎月記録する。Billable が 0 でなければ #298 にコメントする。「Subscriptions で Observability が Free のままか」「1日 0.5GB の枠に迫る日が無いか」の記述は消す。Spend limits の行（Workers の $20・Block usage）はそのまま（OBS のチャットの案 A を平野さんが選んだ。途中の目安〈Included の50%〉は置かない）
- 2026-12-01: (13) のビルド1回の所要時間に伸びの目安を設ける。当月の中央値が前月の中央値の3倍を超えるか、1回でも3分を超えたら #298 にコメントする（「3倍」と「3分」の組み合わせ方はチャット側の案で、平野さんが推奨の案として選んだ）。根拠の値: 11月の基準 約30秒（25〜38秒、CHAT-1201-MCK-43 のログ）、12月の実測 本番18回 最短23秒・中央値36秒・最長71秒・失敗0（CHAT-1201-MCK-44 で #304 に記録した「2026-12 実施」のコメント）

### 前提（チャット側。平野さんの決定ではない）
- Observability を有料（Paid）の枠のまま使う決定（Observability の契約だけを解約して Free にする 2026-11-02 の決定を置き換えた）は docs/decisions/cloudflare.md の「2026-12-02（CHAT-1102-OBS-02）」の節にある。枠と単価（期間あたり取り込み 50 GB・保存 10 GB-月、超過は課金され止まらない）は、その節と docs/notes/cloudflare.md「ビルド時間の見積もり（2026-10-21、#363）」の Observability の行を正とし、本文に値を写すときはそこから取る（要確認）
- #304 の本文 (13) に「2026-12 の回の後に消してよい」の1行がある（CHAT-1201-MCK-43 のログ、2026-12-01 の引継ぎ文。要確認）。12月の回は済んだので、この指示で消してよい
- 本文の書きぶり（1行か複数行か、箇条の位置）は (13) の今の形に合わせて変えてよい。上の「決定」の中身だけは変えない
- 12/7 に作る #653 を閉じる指示（MCK の次の番号）には、この (13) の直しを入れない

## 手順
1. #304 の本文と最新のコメントを読む。ほかのセッションの着手中コメントがあれば止まる。本文 (13) の今の全文をログの `## 経過` に引用する。Observability の行・「2026-12 の回の後に消してよい」の行・ビルド1回の所要時間の行が前提のとおりにあるかを確かめ、無い・別の決定で書き換わっていれば止まる。docs/decisions/cloudflare.md の「2026-12-02（CHAT-1102-OBS-02）」の節も読み、上の「決定」と食い違えば止まる
2. #304 の本文 (13) を「決定」のとおりに直す（Observability の確かめ方の置き換え・「2026-12 の回の後に消してよい」の行の削除・ビルドの所要時間の目安の追記）。(13) 以外は変えない。直した後の (13) の全文をログの `## 経過` に引用する。#304 に、直したことを1つのコメントで書く（決定の日付と、この指示の Chat-Ref を添える）
3. 決定を docs/decisions/ の分野のファイルに CLAUDE.md の規則どおりに記録する（ビルドの目安と #304 の確かめ方。分野の選び方は docs/decisions/README.md に従う）

## 止まる条件
- 手順1 の前提が食い違う（(13) の行が無い・別の決定で書き換わっている・cloudflare.md の決定と食い違う）
- #304 にほかのセッションの着手中コメントがある
- 変えたファイルが docs/decisions/・docs/logs/ 以外に及ぶ
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧）が、手順3 で追記する docs/decisions/ のファイルの同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- #304 の本文 (13) が直り、#304 にそのコメントがある（コメントの URL を報告に書く）
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1202-MCK-49.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cae54ba9）: https://github.com/retroeater/mj-logs/tree/main/guide/cae54ba9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cae54ba9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cae54ba9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cae54ba9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cae54ba9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cae54ba9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cae54ba9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4bcd95a0.md

# CHAT-1202-MCK-50

- 着手日時: 2026-12-02
- 対象issue: #304
- ブランチ: work/1202-mck
- 着手時HEAD: ce55e90cf

## 指示

【Claude作成】Claude Code 向け指示：#304 の本文に (15) GitHub Actions の使用量の項目を足す
Chat-Ref: CHAT-1202-MCK-50
マージ: ドキュメントのみ（ログ・docs/decisions）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: CHAT-1202-MCK-49 の完了の後（同じく #304 の本文を直すため。0章で MCK-49 のログの `## 報告` の状態が「完了」かを確かめ、完了でなければ何もせず止まる）。MCK-49 と同じセッションでよい
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1202-mck の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1202-mck を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1202-mck origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて「貼る時機」の条件（CHAT-1202-MCK-49 の完了）を確かめ、満たされなければ何もせず止まる。

## 目的
常設 issue #304（月次運用チェック）に、GitHub Actions の請求額と予算の余裕を見る項目を足す。予算は「Stop usage when budget limit is reached」がオンで、届くと月末まで mj の Actions が止まる。分数は毎朝の報告（mj-logs の actions/morning.md の6節）が見ているが、金額と予算の余裕を見るところが無かった。

### 決定（平野さん）
- 2026-12-02（BIL のチャット）: #304 に GitHub Actions の使用量の項目を足す。前月の Billed amount の合計（https://github.com/settings/billing/usage?query=product:actions 、Timeframe を Last month）と、Actions の予算（$30、https://github.com/settings/billing/budgets ）に対する割合を見る。8割（$24）を超えたら #298 にコメントする。#298 が閉じていても閉じた #298 に書いてよい（開け直すかはそのときのチャットで平野さんに聞く）
- 2026-12-02（MCK のチャット）: 項目は末尾に新しい (15)「GitHub Actions の使用量」として足す（既存の番号は動かさない。(13) は Cloudflare の項目のまま）。初回は 2027-01 の回（12月分の請求を見る）

### 前提（チャット側。平野さんの決定ではない）
- #304 の本文の項目は今 (1)〜(14)（CHAT-1201-MCK-43 のログ。要確認）。MCK-49 で (13) が直っている
- 11月の請求は $17.38（BIL のチャットからの伝言。要確認ではないが、本文には書かなくてよい）
- 画面は平野さんの Chrome でチャット側が読む項目（API では Billed amount を読めない前提。要確認なら、読めるかをログに書くだけでよい）
- 本文の書きぶりは既存の項目の形（見る画面・見る値・超えたときの行き先）に合わせてよい。「決定」の中身は変えない

## 手順
1. CHAT-1202-MCK-49 のログの `## 報告` が「完了」かを確かめる。#304 の本文と最新のコメントを読み、ほかのセッションの着手中コメントがあれば止まる。本文の項目の番号の一覧と、GitHub Actions の使用量・請求・予算を見る記述が既にあるかをログの `## 経過` に書く（同じ趣旨の記述があれば止めず、そこを置き換え・拡張してよい。処理をログに書く。番号が (14) で終わっていなければ止まる）
2. #304 の本文に (15) を足す。足した後の (15) の全文をログの `## 経過` に引用する。#304 に、足したことを1つのコメントで書く（決定の日付と、この指示の Chat-Ref を添える）
3. 決定を docs/decisions/ の分野のファイルに CLAUDE.md の規則どおりに記録する（分野の選び方は docs/decisions/README.md に従う）

## 止まる条件
- 「貼る時機」の条件（MCK-49 の完了）が満たされない
- 手順1 で本文の項目が (14) で終わっていない、または Actions の使用量の記述が今回の決定と矛盾している
- #304 にほかのセッションの着手中コメントがある
- 変えたファイルが docs/decisions/・docs/logs/ 以外に及ぶ
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧）が、手順3 で追記する docs/decisions/ のファイルの同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- #304 の本文に (15) があり、#304 にそのコメントがある（コメントの URL を報告に書く）
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1202-MCK-50.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致することを確かめた
- 貼る時機: origin/cloudflare の CHAT-1202-MCK-49 のログの `## 報告` の状態は「完了」（満たす）
- 同じ Chat-Ref のコミット: `git log --all --grep=CHAT-1202-MCK-50` は0件。`XXX` の重複は対象外。0章ゲートは実装を含まないため対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 作業ブランチ: work/1202-mck はリモート・ローカルとも origin/cloudflare の祖先（マージ済み）。ローカルの work/1202-mck のうえで `git merge --ff-only origin/cloudflare` で進めた（ce55e90cf）
- 未マージの work/ ブランチで docs/decisions/operations.md を変えているものは無い
- コードを変えない指示なので、サブエージェントのレビューは対象外

### 1. #304 の本文の項目

- #304 は Open。12-02 以降のコメントは MCK-49 の (13) の直し（03:27 UTC）だけで、ほかのセッションの着手中は無い
- 本文「毎月の手作業」の項目の番号: (1)〜(14)（(14) Bing Webmaster Tools で終わる。止まる条件に当たらない）
- GitHub Actions の使用量・請求・予算を見る記述は無い（本文を「GitHub Actions」「Actions の」「Billed」「budget」「予算」で探して0件）。矛盾は無い
- GitHub の請求の API（`users/retroeater/settings/billing/usage`）はこのセッションからは「sessions are bound to their configured repositories」で拒まれた。API で Billed amount を読めるかは確かめられなかった（画面の項目のまま）

### 2. 足した (15)

PATCH の後に本文を読み直し、(15) が1か所にあることを確かめた。足した (15) の全文（(14) の後、「### 運用」の前）:

> - [ ] (15) GitHub Actions の使用量を見る（画面。チャット側が平野さんの Chrome で読む）
>   - 前月の Billed amount の合計（https://github.com/settings/billing/usage?query=product:actions 、Timeframe を Last month）と、Actions の予算（$30、https://github.com/settings/billing/budgets ）に対する割合を控える
>   - 8割（$24）を超えたら #298 にコメントする。#298 が閉じていても閉じた #298 に書く（開け直すかはそのときのチャットで平野さんに聞く）
>   - 予算は「Stop usage when budget limit is reached」がオンで、届くと月末まで mj の Actions が止まる。分数は毎朝の報告（mj-logs の actions/morning.md の6節）が見ているが、金額と予算の余裕はここで見る
>   - 記録は (7) と同じく、その月の「YYYY-MM 実施」のコメントに書く
>   - 2026-12-02 に月次の項目にした（初回は 2027-01 の回で、12月分の請求を見る）

- #304 へのコメント: https://github.com/retroeater/mj/issues/304#issuecomment-7334107350

### 3. 決定の記録

- docs/decisions/operations.md に「2026-12-02（CHAT-1202-MCK-50）」を足した（#304 の月次の決定はこれまで operations.md に置いている）

## 報告

- 状態: 完了
- ブランチ: work/1202-mck
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1202-MCK-50.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1202-mck
- 確認用URL: なし
- マージ: 済（a2772c2d4。cloudflare へ fast-forward）
- issue: #304（本文に (15) を足し、コメント https://github.com/retroeater/mj/issues/304#issuecomment-7334107350 ）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b6d3b653）: https://github.com/retroeater/mj-logs/tree/main/guide/b6d3b653

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d3b653/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e3b6fc60.md

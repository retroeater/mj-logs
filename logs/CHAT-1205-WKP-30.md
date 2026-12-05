# CHAT-1205-WKP-30

- 着手日時: 2026-12-05
- 対象issue: #564
- ブランチ: work/1205-wkp
- 着手時HEAD: f18d1dbe0

## 指示

【Claude作成】Claude Code 向け指示：WKP 系列（CHAT-1202-WKP-23〜CHAT-1205-WKP-29）の振り返りの申送り（チャット側の決まりの直し3点、#564 へのコメント、振り返りの記録）
Chat-Ref: CHAT-1205-WKP-30
マージ: ドキュメントのみなので完了報告のうえ cloudflare へ入れてよい
作業ブランチ: クラウドセッションで実行する。work/1205-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

## 目的

WKP のチャット（2026-12-01 夜〜12-05。CHAT-1202-WKP-23〜CHAT-1205-WKP-29: #504 のクローズ、#711 の見回りのジョブとクローズ）の振り返り（Fable 5.2 のレビュー済み）の知見を、決まりの直しと issue のコメントに落とし、振り返りを記録する。

### 決定（2026-12-05、平野さん）
- 申送りを、下の中身（決まりの直し3点、#564 へのコメント、振り返りの記録と約束）で行う（中身と層はチャット側の案）

### 知見 → 選んだ層 → 理由

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| (1) run-daily を作業ブランチで動かす確かめを Code にさせる前提で指示を書いたが、セッションからの起動（`gh api -X POST …/workflows/run-daily.yml/dispatches`）は自動の権限判定で拒まれ、判断待ちが1回増えた（WKP-27。見回り単体のワークフローの手動実行は通った） | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」） | 拒否はセッションの外（Claude Code の権限判定）で起き、テスト・hook で前もって検知できない。受け手側の決まり（CLAUDE.md「ブランチ運用」の、ワークフローを変えたらマージ前に作業ブランチで手動実行する。実行できなければ報告する）は働いて止まれた。足りないのは、チャット側が指示を書く時点で平野さんの操作として組むこと |
| (2) 指示の前提に書いた「選び方」（cloudflare の first-parent の履歴の bot のコミット）を実物で試さずに書き、Code の着手前の確かめで止まった（WKP-26。30日で本番の push 171件のうち68件を落とし、プレビューの38件を含む選び方だった） | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」の、開いた場所を添える行の対象を広げる。新しい行は足さない） | 推論的センサー（指示文の「前提を実物で確かめ、食い違えば止まる」）は今回働いた。漏れたのは、チャット側が「選び方・数え方」を事実ではなく方法と見て、今の行の対象の外に置いたため。行を増やさず対象の語を足す |
| (3) 平野さんの決定（2026-11-30「道場部の同期の昼の2回目は足さない」）がカレンダーの予定の説明にだけ書かれ、docs・issue に無かったため、Code が「未決」と判定した（WKP-23 の (h)。WKP-24 で記録した） | ガイド文（docs/notes/chat-routines.md「期日とカレンダー」） | カレンダーは Code から読めず、検査を置けない。チャット側が書く時点の手順にする |

### 前提（チャット側。平野さんの決定ではない）
- 追記先: docs/notes/chat-routines.md は「この文書には容量の上限を置かない」（同文書4行目。最新のガイド 1f9aa771 で 33,734 bytes。チャット側が 2026-12-05 に読んだ）。開いた場所を添える行は「指示の種類ごとの確かめ」の「どの種類の指示でも、データ・コード・過去の指示の経緯を、…」で始まる行（同 80行目付近）
- 文面の案（実物の書き方に合わせて直してよい。規則と理由の一句だけにし、事例は docs/notes/handover-archive-2026.md の申送りの節へ）:
  - (1) 「run-daily・run-weekly・run-monthly の呼び出しの組み方（`uses:`・`needs:`・`permissions:`・`if:`）を変える指示: マージ前の確かめに、作業ブランチでのその運行の手動実行を入れ、平野さんの画面の操作（Actions の「Run workflow」、ブランチは作業ブランチ、`scheduled` は付けない）として指示文と本文に書く（セッションからの起動は権限の判定で拒まれる。単体のワークフローの手動実行は Code ができる）。起動のリンクを本文に貼り、終わったらチャット側が REST でジョブの一覧を読む」
  - (2) 開いた場所を添える行の対象に「コミット・実行・行の選び方や数え方（履歴のたどり方、API の絞り込み）」を足す。「書く前に、その選び方を実物で1回試す。試せなければ（要確認）を付け、手順1で実物と突き合わせさせる」
  - (3) 「平野さんの決定をカレンダーの予定の説明に書いたとき: その決定を docs/decisions に記録する指示を、同じ日のうちに出す（次の指示の『決定』に入れてよい）。カレンダーは Code から読めず、決定がそこにだけあると Code は未決と判定する」
- #564 に書くこと（振り返りのレビューで見つかった、移し漏れ）:
  - (A) 人の push でも `check-build-failure.yml` が起動しなかった例: CHAT-1204-WKP-25 のログ「3. 実物」の時刻の突き合わせで、人（Claude）の push の check-run 143件のうち2件（6a3314656 の `Workers Builds: mj`・`mj-ask`。同じ秒に完了した2件）に run が無い。理由は未確認。bot の穴（#711）は見回りでふさいだが、見回りは bot のコミットだけを見るので、この2件の型は対象外
  - (B) CHAT-1204-WKP-27 の自己レビュー2回目の (2-4): `http.client.IncompleteRead`・`RemoteDisconnected` を `retryable` が取り直さない（actions_status.py と共通の挙動。見回りでは「確かめられず」になりジョブが失敗する側に倒れる）
  - (C) 見回りの「未完」の扱い（失敗にせず実行サマリに出す）は平野さんの決定ではなくチャット側の既定のまま。2027-01-05 の確かめ（Queues の案の要否）で「未完」の回数を見て、扱いを伺う
- 振り返りの中身（docs/decisions/operations.md に記録する。事例の詳しい経緯は handover-archive-2026.md へ）:
  - 前回の約束（CHAT-1201-WKP-22 の節の (a)〜(c)）の結果: (a) 洗い出しの対象と差分の範囲の一致 = 守れた（WKP-24・29）。(b) 事実に開いた場所か（要確認）を付ける = 半分（REST で読んだ事実には付けた。WKP-26 の選び方は付けずに書いた）。(c) 所要・時刻を変えた指示でほかの系列の予約を探して知らせる = 探していない（見回りで run-daily が約1分延びた。12/5 の終わりは 04:23 JST で実害なし）
  - うまくいかなかったこと: 上の表の (1)(2)。マージの可否を単独で聞かなかった回が2回（WKP-27 は選び方を替えた後も前の承認を引き継いだ。WKP-28 は直すかの選択肢にマージを混ぜた）。WKP-25 の報告を平野さんに伝えるとき、Code の「未確認の項目」（GitHub の文書の原文は読めず検索の結果で照合）を落として確定のように書いた。WKP-25 の bot のコミットの件数（約4.7件/日）は first-parent で数えた値で、正しくは約5.7件/日（WKP-26 のログ）
  - 事実: #504 を閉じた（2026-12-02、WKP-24）。#711 を閉じた（2026-12-05、WKP-29）。新しいチャットへ引き継ぐ（プロジェクトの文書「申送り-WKP-2026-12-05」。予約3件〈2027-01-01・01-02・01-05〉は引継ぎ先で入れ直す）
  - 約束（次の WKP の振り返りで確かめる）: (a) マージの可否を、ほかの問いと分けて単独で聞いたか（前提を替えた続きの指示では聞き直したか） (b) Code の報告の「未確認の項目」を、平野さんへの報告で落とさなかったか (c) 選び方・数え方を前提に書く前に実物で試したか (d) 所要・時刻を変えた指示で、ほかの系列の予約を探したか（持ち越し）

## 手順

1. 最新の docs/notes/chat-routines.md の「指示の種類ごとの確かめ」「期日とカレンダー」と、docs/decisions/operations.md の CHAT-1201-WKP-22 の節を読む。上の (1)〜(3) と同じ趣旨の行がすでに無いかを `git grep -n` で確かめる（あれば足さずに、その行を直すか、足さない理由をログに書く）。未マージの work/ ブランチが同じ節を変えていないかを確かめる
2. chat-routines.md に (1)〜(3) を入れる（(2) は今の行の対象を広げる）。事例は docs/notes/handover-archive-2026.md に「2026-12-05 の申送り（WKP）」の節として書く。docs/decisions/operations.md に「2026-12-05（CHAT-1205-WKP-30）」の節（決定・足したもの・前回の約束の結果・ほかの点・約束）を足す
3. #564 に、上の (A)〜(C) のコメントを1件書く（出典のログと節を添える）。#564 の本文・状態・ラベルは変えない

## 止まる条件
- 変更が docs/notes/chat-routines.md・docs/notes/handover-archive-2026.md・docs/decisions/operations.md・作業ログ以外に及ぶ（容量制限のある文書〈CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md〉は変えない）
- 未マージの work/ ブランチが chat-routines.md の同じ行を変えている（同じファイルの別の行なら止まらずログに書く）。docs/decisions/operations.md・handover-archive-2026.md の末尾の追記どうしの衝突は、両方を残して解いてよい（解いた後の該当箇所をログに引用する）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-WKP-30.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠け: なし
- 同じ Chat-Ref のコミット: なし。ガイド文に規則を足す指示で「知見 → 選んだ層 → 理由」の表がある
- 作業ブランチ: origin/work/1205-wkp は origin/cloudflare の祖先（マージ済み）。ローカルの work/1205-wkp も cloudflare の祖先なので、docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり `git merge --ff-only origin/cloudflare` で f18d1dbe0 に進めた

### 読んだもの・同じ趣旨の行（手順1）

- docs/notes/chat-routines.md: 33,734 bytes（前提と一致）。4行目に「この文書には容量の上限を置かない」。開いた場所を添える項目は「指示の種類ごとの確かめ」の80行目
- `git grep -n -E 'Run workflow|run-daily.*手動|運行の手動実行|選び方|数え方|予定の説明にだけ|カレンダー.*決定|決定.*カレンダー' -- docs/notes CLAUDE.md docs/handover.md docs/instruction-template.md`（handover-archive を除く）: (1)〜(3) と同じ趣旨の行は無い。近いのは「ワークフローの入力・起動の形を変える指示」（差分の範囲に説明の文書を入れる）と「外の API を多数回呼ぶ…日の区切りの数え方」で、どちらも別の趣旨。(1) は前者の直後に置いた
- docs/decisions/operations.md の CHAT-1201-WKP-22 の節（2991行目）: 約束 (a)〜(c) を確かめた
- 前提の事実の出典を開いて確かめた: WKP-26 の 171件・68件・38件（CHAT-1204-WKP-26 のログ 99・132行目）、約5.7件/日（同 108行目）、WKP-25 の 143件のうち2件（CHAT-1204-WKP-25 のログ「3. 実物（REST、2026-12-04）」の表）、WKP-23 の (h)（CHAT-1202-WKP-23 のログ 194行目）と WKP-24 の記録（docs/decisions/automation.md 1129行目）、(2-4)（CHAT-1204-WKP-27 のログ 164行目）、`retryable()`（scripts/actions_status.py 149〜153行目）
- 6a3314656 の check-run 2件は REST で success（2026-12-02T16:27:11Z）と確かめ、#564 のコメントに書いた

### 未マージの work/ ブランチ

`git branch -r --no-merged origin/cloudflare` の work/ ブランチで、docs/notes/chat-routines.md・docs/notes/handover-archive-2026.md・docs/decisions/operations.md を変えているもの: なし

### 直したもの（手順2）

- docs/notes/chat-routines.md
  - 「指示の種類ごとの確かめ」の開いた場所を添える項目: 対象に「コミット・実行・行の選び方や数え方（履歴のたどり方、API の絞り込み）」を足し、「選び方・数え方は書く前に実物で1回試し、試せなければ（要確認）を付けて手順1で実物と突き合わせさせる」を足した（新しい項目は足していない）
  - 「指示の種類ごとの確かめ」: 「ワークフローの入力・起動の形を変える指示」の次に、運行（run-daily・run-weekly・run-monthly）の呼び出しの組み方を変える指示の項目を足した
  - 「期日とカレンダー」: 最初の項目の次に、予定の説明に書いた決定を docs/decisions に記録する指示を同じ日のうちに出す項目を足した
  - 文面は案から、規則と理由の一句に縮め、事例は archive の節を指す形にした。(1) の「指示文と本文に書く」は「指示文と issue の本文に書く」にした
- docs/notes/handover-archive-2026.md: 申送りの節の並び（AIC-67 の節の後、「docs/notes/cloudflare.md・chrome-reading.md から」の前）に「chat-routines.md の運行の手動実行・選び方の確かめ・カレンダーの決定の事例（2026-12-05 の申送り〈WKP〉、CHAT-1205-WKP-30）」を足した
- docs/decisions/operations.md の末尾に「2026-12-05（CHAT-1205-WKP-30）」の節（決定・足したもの・前回の約束の結果・ほかの点・約束）を足した

### issue（手順3）

- #564 に (A)〜(C) のコメント: https://github.com/retroeater/mj/issues/564#issuecomment-7427661036（出典のログと節、時機を添えた）。本文・状態・ラベルは変えていない

## 報告

- 状態: 完了
- ブランチ: work/1205-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-WKP-30.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-wkp
- 確認用URL: なし（docs のみの変更）
- マージ: 済（3453e44c4。再 fetch の後 `git merge-base --is-ancestor origin/cloudflare HEAD` が真、f18d1dbe0..3453e44c4）
- issue: #564（(A)〜(C) のコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと: なし
- 未確認の項目:
  - #564 の (A) の2件で run が無かった理由（WKP-25 から未確認のまま）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ae60b42f）: https://github.com/retroeater/mj-logs/tree/main/guide/ae60b42f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ae60b42f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ae60b42f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ae60b42f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ae60b42f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ae60b42f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ae60b42f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6c393be0.md

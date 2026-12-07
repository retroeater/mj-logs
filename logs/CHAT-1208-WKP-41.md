# CHAT-1208-WKP-41

- 着手日時: 2026-12-07
- 対象issue: #564
- ブランチ: work/1208-wkp
- 着手時HEAD: ad9644f457

## 指示

【Claude作成】Claude Code 向け指示：WKP の振り返り（CHAT-1205-WKP-31〜CHAT-1206-WKP-39）の申送りの出し直し（CHAT-1208-WKP-40 の続き。雛形の範囲に _template.md を足す・使用量の見積もりの規則を直す・振り返りと約束の記録・#564 へ残りのコメント）
Chat-Ref: CHAT-1208-WKP-41
マージ: 承認済み（チャットで）。変更は docs のみ（`docs/instruction-template.md`・`docs/notes/`・`docs/decisions/`・`docs/logs/`）。範囲の外を変える必要が出たら、直さずに `## 報告` の「判断が必要なこと」に書き、範囲の内の直しはマージしてよい
貼る時機: CHAT-1208-WKP-40 の判断待ちの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1208-WKP-40 のログの `## 報告` が「判断待ち」であること、work/1208-gdv が cloudflare にマージ済み（`git merge-base --is-ancestor origin/work/1208-gdv origin/cloudflare` が真、またはリモートに無い）であることを確かめ、違えば止まる。

## 目的
WKP のチャット（2026-12-05〜12-08、CHAT-1205-WKP-31〜CHAT-1206-WKP-39）の振り返り（Fable 5.2 のレビュー済み）のうち、機械的に確かめられる形に落とせるものを文書に書き残す。あわせて #564 に残りを書き、新しいチャットへ引き継げるようにする。CHAT-1208-WKP-40 は、未マージの work/1208-gdv（CHAT-1208-GDV-01）が雛形の同じ行を書き換えていたため判断待ちで止まった。GDV の変更が cloudflare に入ったので、その後の文面に合わせて出し直す（中身は WKP-40 と同じ）。

### 決定（2026-12-08、平野さん）
- WKP の振り返りの申送りを、下の「知見と層」の2点・約束の見直し・#564 へのコメント・振り返りの記録で行う（中身と層はチャット側の案）
- 変更は docs のみで、Code が cloudflare へマージしてよい（WKP-40 のときの承認。中身と範囲は変えていない）

### 前提（チャット側。平野さんの決定ではない）
- WKP-40 の報告の選択肢は 1（GDV のマージの後に、その後の文面へ足す形で出し直す）にする（チャット側が 2026-12-08 08:00 JST に REST で work/1208-gdv と cloudflare の差が無いことを確かめた。平野さんの明示の決定ではなく、Code の推奨に沿ったチャット側の進め方）
- 知見と層（計算的センサー → 推論的センサー → ガイド文 の順に検討した）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 規則を変える指示の範囲（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md）に、ログの書き方の正である docs/logs/_template.md が入っておらず、範囲の外として残って続きの指示が1本増えた（WKP-38 → WKP-39） | ガイド文（docs/instruction-template.md の範囲の定型の行） | 指示文の範囲はチャット側が雛形から写して書くので、雛形の行を直すのがいちばん手前で効く。指示文は Code が受け取る前に決まるため、テスト・hook では確かめられない |
| Actions の使用量が変わる案を、1回の秒数だけで「ほぼ増えない」と平野さんに示した。実際はジョブごとに1分へ切り上げられ、push 契機で月 970回動くワークフローでは月 約 +350分だった（WKP-33 → WKP-34） | 推論的センサー（docs/notes/chat-routines.md「指示の種類ごとの確かめ」の、定期の実行に1回の分数を添える行を直す） | 選択肢を出すのはチャット側で、指示文より前の場面なので、テスト・hook は届かない。チャット側は REST で直近30日の実行回数を取れるので、手順として確かめられる |

- 文面の案（実物の書き方に合わせて変えてよい）:
  - 雛形: 規則を変える・足す指示と古い記述を洗い出させる指示の範囲に `docs/logs/_template.md` を足す（2026-12-08 に最新のガイド 469b96c7〈GDV の整理の後〉で読んだ docs/instruction-template.md の17行目、「範囲を CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md のすべてにし」の句。要確認）
  - chat-routines.md: 「枠・上限・優先順位を決める案: …定期の実行を足す・延ばす案は、1回の分数（Actions の使用量、#298）を問いに添える」の行（101行目あたり。要確認）を、定期に限らず「ワークフローに段・ジョブを足す・延ばす案は、REST で取ったそのワークフローの直近30日の実行回数に、ジョブごとの1分への切り上げを当てはめた月の分数を問いに添える（秒数だけで書かない）」に広げる
- 約束の見直し（チャット側の案）: 前回の約束 (d)「所要・時刻を変えた指示で、ほかの系列の予約を探す」は2回続けて守られず、実害も無かったので、やめる。代わりの規則は足さない
- 今回の約束の当たり外れ（振り返りの結果。operations.md に記録する中身）: (a) マージの可否を単独で聞く → 守れた（続きの指示 WKP-35・39 でも聞き直した） (b) Code の「未確認の項目」を落とさない → 守れた (c) 選び方・数え方を前提に書く前に実物で試す → 一部（WKP-34 の判定は要確認を付けて試させた。使用量の見積もりは試さずに書いた） (d) → 上のとおりやめる
- 次の WKP の振り返りで確かめる約束の案: (a) 規則を変える指示の範囲に docs/logs/_template.md を入れたか (b) 使用量が変わる案に、回数と切り上げで数えた月の分数を添えたか (c) 内容の決定を1問に複数まとめなかったか（WKP-38 で #716 の 4 の3点を1問で伺った）
- 事例（WKP-33 → 34、WKP-38 → 39 の経緯）は docs/notes/handover-archive-2026.md に置き、規則の文書には規則と理由の一句だけを書く
- 記録先: docs/decisions/operations.md の WKP の振り返り・申送りの節（「2026-12-05 の申送り〈WKP〉、CHAT-1205-WKP-30」の節の後。要確認）
- #564 に書く残り（2026-12-08 にチャット側が REST と cloudflare で確かめたもの。「ログにこう書いてある」ものは分けて書く）:
  - regenerate-page.yml のジョブの上限 `timeout-minutes: 30`（CHAT-1205-WKP-37）を20分に戻すか。PRP が楽天の段に段ごとの上限10分を入れた（CHAT-1205-PRP-91、cloudflare の regenerate-page.yml で確かめた）ので、戻せる見込み。平野さんの決定はまだ無い（新しい WKP のチャットで伺う）
  - WKP-31 の直さなかった提案2件（失敗した回を予定から1時間を超えて再実行すると「遅れて実行」に出る／埋め合わせが予定のちょうど60分後に起動した回も出ることがある。時機は誤報が朝の報告に出たとき。#564 の 2026-12-05 のコメントにある）
  - `retryable` が IncompleteRead を取り直さない件、人の push でも check-build-failure が起動しなかった例（6a3314656 の2件。理由は未確認）
  - 埋め合わせ（CHAT-1014-ACF-18）が本番で初めて動いた朝の確かめ（回が抜けた朝がまだ無い）
  - 2027-01-01 の run-monthly で分かるもの: #506（06:00 の朝の確かめ）との余裕、WKP-19 の 330分の打ち切りの後のコミット
  - 予約（カレンダー「ryoei.pro」の【R#564】）: 2027-01-01・01-02・01-05
  - 済んだもの（2026-12-05〜12-08）: DELAY_GRACE、schedule の分岐、Worker のテストの CI（#713）、dry_run の比べの楽天の差、#716（閉じた）、12/6 の workers の初回・12/7 の週次の all（約5分22秒）・12/8 のブランチ4本の削除の確かめ

## 手順
1. CHAT-1208-WKP-40 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1208-WKP-41` を足す。docs/decisions/operations.md の「2026-12-08（CHAT-1208-WKP-40）」の節（判断待ちで止まったことを書いた節）を読み、この指示の記録はその節を置き換え・拡張する形で書く。同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。追記先（docs/instruction-template.md・docs/notes/chat-routines.md・docs/decisions/operations.md・docs/notes/handover-archive-2026.md）の今の内容を読み、残り容量（容量制限のある文書は上限・警告域との差）を測ってログに書く。上の「前提」の行と記録先を実物と突き合わせ、違えば実物に従ってログに書く。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、追記先のファイルがあるかを見てログに書く
2. 2点の規則を直す（規則と理由の一句だけ。事例は archive へ）。docs/decisions/operations.md に、振り返り（うまくいかなかったこと3点: 使用量の見積もり・_template.md の漏れ・決定の字面と慣行のぶつかりを先に詰めなかったこと）、約束の当たり外れ、(d) をやめること、次の約束を記録する。#564 に上の残りをコメントする（本文・状態・ラベルは変えない）
3. マージし、最終ログを追いの push で入れる

## 止まる条件
- 同じ論点の open issue がある、他セッションの着手中コメントがある
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- 追記で容量の上限・警告域を超える（事例を archive へ移しても収まらないとき）
- 差分に docs/instruction-template.md・docs/notes/・docs/decisions/・docs/logs/ 以外が入った
- 未マージの work/ ブランチが追記先の同じ行・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。両方の変更が両立する衝突〈追記どうし・隣り合う行〉は、両方を残して解いてよい。解いた後の該当箇所をログに引用する）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-WKP-41.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1208-wkp/docs/logs/CHAT-1208-WKP-41.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-wkp
- 確認用URL: なし
- マージ: 未
- issue: #564
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 496676e7）: https://github.com/retroeater/mj-logs/tree/main/guide/496676e7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/496676e7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/496676e7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/496676e7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/496676e7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/496676e7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/496676e7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ee18d97.md

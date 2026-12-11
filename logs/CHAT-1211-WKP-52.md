# CHAT-1211-WKP-52

- 着手日時: 2026-12-11
- 対象issue: #564（#298 は経緯の参照）
- ブランチ: work/1211-wkp-survey
- 着手時HEAD: b31f3d3e19

## 指示

【Claude作成】Claude Code 向け指示：check-assets を「マージ前の1回」に替えられるかと、毎朝・毎週・毎月の運行の本ごとの内訳・削減の余地を調べる（調査だけ、#564・#298） Chat-Ref: CHAT-1211-WKP-52 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-survey の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1211-wkp-survey を使う（今日の WKP のほかの作業ブランチはマージ済みのため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Actions の使用量の残りの大きい余地を、2026-12-19 の実測（12/12〜18）と合わせて平野さんが選べるように、材料をそろえる。コード・ワークフロー・docs/notes は変えない（読むだけ。Actions の手動実行もしない）。
決定（2026-12-11、平野さん）

* 案H（check-assets に concurrency を入れて古い実行を取り消す）は取り下げる（1回が課金1分になったので、取り消しても分がほぼ減らないため）
* 作業ブランチでの全ページの再生成（all）はマージ前の1回に限り、途中は対象ページを指定した dry_run で確かめる（案E）。守らせ方は、まず雛形の1行と朝の報告での見える化だけを入れ、12/19 の実測で all の回数が減っていなければ、force が無い2回目の all をワークフローが止める仕組みを足す（実装は別の指示）
* check-assets を「作業ブランチへの push のたび」から「マージ前の1回」に替えられるかを、今調べる（替えるかは結果を見て決める）
* 毎朝・毎週・毎月の運行の深掘りを同じ調査に入れる。表は全部の本で作り、案は「周期を変えられる本」「4〜5分かかる本に変更の検知を入れた場合」「待ち時間が主体の本の並行化」に絞る。Cloudflare の Worker へ移す案は、表に「移せるか」の列を作るだけにして案は作らない
* 平野さんが手で更新するシートを読む再生成は、毎朝の運行から外して更新したときに依頼する形か、変更を検知したときだけ動かす形を検討する（平野さんの希望。どちらにするかは未決定）
* 毎朝の運行だけを別の public のリポジトリに分ける案は見合わせる。URL 検査を Worker へ移す案は保留（優先度低）

前提（チャット側。平野さんの決定ではない）

* 単価は1分 約 $0.006（CHAT-1211-WKP-46）。目標の案は「12月の作業のペースでも月の請求が $30 に収まる」（チャット側の案。平野さんの決定ではない）
* A. check-assets を「マージ前の1回」に替える案（チャット側の案）: push のたびの起動をやめ、マージの前に手動実行（または先頭のコミットへの1回）で検査し、cloudflare への push を見ている hook（mj-git-guard）で「先頭のコミットの check-assets が success でなければ止める」形にする。見込みは月 約2,600分 → 約800分（12/1〜10 の172ブランチ × 1〜2回から。要確認）。調べてほしいこと:
   1. 2026-12-01 以降の作業ブランチの check-assets の失敗（conclusion が failure）の件数と、そのうち Code の手元のテスト（`python3 -m unittest discover -s scripts/tests`、node のテスト、4文書の上限の検査など）では見つからないはずのもの（CI でだけ分かる検査）の件数と中身。失敗の段の名前で分ける
   2. check-assets の各段のうち、クラウドセッションの手元では回せない・回していない検査があるか（あれば一覧）
   3. マージの手順（docs/notes/branch-operations.md「マージするとき」）と各指示のログが、check-assets の結果をどこで見ているか（見ていないなら、その旨）
   4. mj-git-guard（.claude/hooks/）が cloudflare への push の前に REST で先頭のコミットの check-runs を読む形にできるか（クラウドセッションの `gh` の権限、hook の今の作り、失敗時の振る舞い）。hook を通らない経路（GitHub MCP の push など）が残るか
   5. 替えた場合の見込みの分数（12/1〜10 の実績から）と、失うもの
* B. 運行の本ごとの表（run-daily・run-weekly・run-monthly が呼ぶ本と、単独で予約実行される本）: 本（ジョブ）の名前、12/1〜10 の1回あたりの課金の分と実際の所要（CHAT-1211-WKP-46 の集計を使えるなら使う。足りない分だけ REST で取る）、月あたりの分、今の周期、何をする本か、データの出どころ（平野さんが手で更新するシート／外から自動で取る／リポジトリの中だけ）、コミットするか、書き込む先（シート・issue・カレンダー・リポジトリ）、Worker へ移せるか（コミットが要らず API を呼ぶだけか。○・△・×と一言）
* C. 案（B の表から、次の3種だけ）:
   1. 周期を変えられる本（毎日→毎週・毎月・手動）。変えたときに遅れるもの・失うものを書く
   2. 1回が4〜5分かかる本に、変更の検知（例: Drive の API でスプレッドシートの更新時刻を見る、取った中身のハッシュを前回と比べる）を同じジョブの最初の段に入れた場合の減り。1分のジョブは検知を入れても1分のままなので対象にしない。平野さんが手で更新するシートを読む本については、「毎朝の運行から外して依頼のときだけ動かす」形と「変更を検知したときだけ動かす」形を比べる（検知の漏れで古いページが残る場合の気付き方も書く）
   3. 待ち時間が主体の本の並行化: scripts/inspect_gsc_urls.py（URL 検査、月 約200分。1件ずつ順に呼んでいる）と scripts/research_candidates.py（SNS ブックの調べもの、区分1で 約540分の見込み）を、標準ライブラリの並行実行で同時に数件ずつ呼ぶ形にした場合の見込み。相手の API の上限（Search Console の URL Inspection の1分・1日の上限、Anthropic の API のレート制限・ワークスペースの上限）を公式の記述で確かめ、出典を書く。届かない出典は「未確認の項目」に書く
* 報告は、平野さんに選んでもらう形（案ごとに月の減る分数と金額・失うもの・推奨）で `## 報告` の「判断が必要なこと」に1案1行で並べ、月 50分（約 $0.3）に満たない案は「小さい案」として1行にまとめる。詳細と表は `## 経過` に書く
* REST の呼び出しが多くなる。API の残りが 1,000回を切りそうなら、A を先に仕上げる

手順

1. A を調べる
2. B の表を作り、C の案を出す
3. ログを仕上げて cloudflare へ入れる（ログと決定だけ）。上の決定を docs/decisions/automation.md に足す。#564 に要約をコメントする（本文・状態・ラベルは変えない）

止まる条件

* コード・ワークフロー・docs/notes を変える必要が出た（変えずに `## 報告` に書いて止まる）
* 差分が docs/logs/CHAT-1211-WKP-52.md と docs/decisions/automation.md の外に出る
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-52.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a9c25bb7）: https://github.com/retroeater/mj-logs/tree/main/guide/a9c25bb7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

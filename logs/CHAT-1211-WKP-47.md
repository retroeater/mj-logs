# CHAT-1211-WKP-47

- 着手日時: 2026-12-11
- 対象issue: #564（#298 は経緯の参照）
- ブランチ: work/1211-wkp-ci
- 着手時HEAD: 19392a3c28

## 指示

【Claude作成】Claude Code 向け指示：check-assets の1回を60秒未満にし、新しいブランチの最初の push で動かさず、作業ブランチの手動の all で楽天・note の取得を動かさないようにしてマージする（#564・#298、案C・D・F） Chat-Ref: CHAT-1211-WKP-47 マージ: 承認済み（チャットで）。条件: (1) テスト（`python3 -m unittest discover -s scripts/tests`）が通る。テストを回すかどうかの判定には検査を足す (2) 作業ブランチで次の4点を実際に起こして確かめる: 新しいブランチの最初の push（ログだけ）で check-assets が動かない（または課金されない skipped になる）／ログ・決定だけの push で check-assets が60秒未満で success／`scripts/` を変えた push で Python のテストが回って success／手動の all（dry_run）で楽天・note の取得の段が動かず success (3) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が `.github/workflows/check-assets.yml`・`.github/workflows/regenerate-page.yml`・判定のスクリプトとそのテスト・docs/notes/github-actions.md の該当の項・CHAT-1211-WKP-46 と このログ・docs/decisions だけ (4) 自己レビューで直していない指摘が残らない。1つでも満たさなければマージせずに止まる 貼る時機: いつでも（急ぎ） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-ci の作成と push、作業ブランチでのワークフローの手動実行、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1211-wkp-ci を使う（work/1211-wkp は CHAT-1211-WKP-46 で使ったため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1211-WKP-46 の調査（12/1〜10 の 4,639分のうち 58% が作業ブランチ。check-assets 1,708分・作業ブランチの再生成 966分）を受けて、作業ブランチで使う Actions の分を減らす。案C・D・F を入れる。
決定（2026-12-11、平野さん）

* Actions の使用量を減らすために、処理を public のリポジトリへ移す案は採らない（SRV のチャットで決めた。理由は CHAT-1211-WKP-46 の指示文の決定のとおり。mj-logs の sync-from-mj は今の形のまま）。減らす余地の調査は WKP の系列で行う
* 12月だけ Actions の予算を上げる。$30 → $50（08:10）→ $70（08:46。WKP-46 の見込みで今のペースだと12月の請求は約 $61〜68 のため）。「Stop usage when budget limit is reached」はオンのまま。2027-01-01 に $30 に戻す（カレンダー「ryoei.pro」の【R#298】の予定。暫定の対応で、外す日はその予定）。平野さんのスクリーンショットで $10.12 / $70.00 を確かめた
* 案B（並行する系列・作業ブランチへの push を減らす運用）は行わない。コードの直しの案C・D・F で減らす
* 案C: check-assets の1回を60秒未満にする（その push・作業ブランチに関係のある変更のときだけテストを回す。浅いチェックアウトも含めて手段は Code が選ぶ）
* 案D: 作業ブランチでの手動の all（dry_run）で楽天・note の取得を動かさない
* 案F: 新しいブランチの最初の push（ログだけ）で check-assets を動かさない
* 上の「マージ:」の行の条件 (1)〜(4) をすべて満たしたら Code が cloudflare へマージしてよい（ほかの問いと分けて聞いた）
* 並列化（ジョブを分ける）は採らない前提で進める（ジョブごとに1分へ切り上げるので課金が増えるため。チャット側の説明に平野さんが異を唱えなかった。決定ではなく前提として扱う）

前提（チャット側。平野さんの決定ではない）

* WKP-46 の実測（`## 経過`「③」）: check-assets の1回は 12/10 の中央値 約110秒（課金2分）。12/9 の段の内訳はチェックアウト（`fetch-depth: 0`）29秒・共通の部品のテスト（node）19秒・Python の依存 4秒・Python のテスト 52秒。11/27 まで約26秒
* 案C の手段の例（WKP-46）: Python のテストと node のテストを、作業ブランチが cloudflare との merge-base から関係のあるパス（`scripts/`・`.github/`・テストが読む docs/notes など）を変えたときだけ回す（Worker のテストと同じ merge-base の判定。2026-12-05 の決定の形）。2026-11-27 の決定（docs/decisions/operations.md。docs だけの変更で落ちるテストを cloudflare に入る前に見つける）を損なわないよう、テストが読む docs のパスを洗い出して判定に入れる。洗い出しの方法と、判定に入れたパスの一覧をログに書く。merge-base を取るのに全履歴が要らない形（浅い取得＋cloudflare の取得など）にできれば、チェックアウトの29秒も縮める
* 案F の手段の例（WKP-46）: job の `if:` で `github.event.created` を見る（飛ばしたジョブは課金されない）。ただし最初の push にコードが入っている場合に検査が漏れないか、実物で確かめて判定を選ぶ（最初の push の差分がログ・決定だけのときだけ飛ばす、など）
* 案D: regenerate-page.yml の楽天・note の取得の段の条件を、作業ブランチでの手動の all（dry_run）では動かさないように変える。週次・cloudflare の実行の動きは変えない。WKP-46 の見込みは月 約600分減
* 案E（B4 の見直し）・案G（SNS ブックの区分1の時機）は、まだ平野さんに伺っていない（この指示では扱わない）。案H〜K は WKP-46 の推奨のとおり採らない前提（決定ではない）
* `.claude/rules/workflows.md` のとおり、マージ前に作業ブランチで手動実行・push で確かめる（マージの条件 (2)）。確かめのための push・実行も Actions の分を使うので、回数は必要な分にとどめる

手順

1. CHAT-1211-WKP-46 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-WKP-47` を足し、「判断が必要なこと」に回答（案A は予算 $70、案B は行わない、案C・D・F は採る、案E・G は未回答、案H〜K は採らない前提、決定の記録は WKP-47 で足す）を書く。上の決定を docs/decisions/automation.md に足す
2. 案C・D・F を入れ、判定の検査を足す（修正前のコードでは新しい検査が落ちることを先に確かめる）。docs/notes/github-actions.md の check-assets・regenerate-page の項を直す
3. 自己レビュー（docs/notes/self-review.md）。往復は2回まで。作業ブランチで「マージ:」の行の条件 (2) の4点を起こして確かめ、run の ID と所要時間をログに書く。origin/cloudflare を取り込んで条件を確かめ（確かめた一覧をログに書く）、`git push origin work/1211-wkp-ci:cloudflare` でマージする。#564 にコメントする（本文・状態・ラベルは変えない）

止まる条件

* 「マージ:」の行の条件のどれかを満たさない（満たさなかった条件と中身を書く）
* テストが読む docs のパスを洗い出しきれず、案C の判定で 2026-11-27 の決定の検査が漏れる見込みが残る（漏れる範囲を書いて止まる）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が check-assets.yml か regenerate-page.yml の同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで docs/decisions・docs/logs の末尾の追記どうし以外の衝突が出た（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。check-assets の1回の所要（変更の前と後）と、月あたりの見込みの減りを報告に書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-47.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-11 09:0x JST）

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致
- Chat-Ref: `git log --all --grep CHAT-1211-WKP-47` は0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし（冒頭の数行が改行なしで1段落に貼られているが、行はそろっている）
- issue: #564 は open。#298 は closed だが、この指示が着手・コメント・クローズの対象にするのは #564 だけで、#298 は題の経緯の参照（docs/notes/branch-operations.md「指示文の issue の state」の対象外）
- 0章ゲート: #564 の直近のコメントと指示文の範囲に食い違いなし。CLAUDE.md 21,541・handover.md 22,120 バイトで警告域（25,600）の外
- 未マージの work/ ブランチで check-assets.yml・regenerate-page.yml・docs/notes/github-actions.md を変えているもの: `work/1210-fcs` が regenerate-page.yml の入力（`houou_import`）・新しいジョブ `houou_import`・ジョブ `regenerate` の `needs`・`if` を変えている。今回変える楽天・note の取得の段の `if:` とは別の箇所なので止まらない（取り込みの順によっては近い行で衝突しうる）。`work/1209-rsc`・`work/1103-ryo5` は docs/notes/github-actions.md の別の項
- 決定の欄: 「並列化（ジョブを分ける）は採らない前提」の行は指示文自身が「決定ではなく前提」としているので、docs/decisions には写さない（「判断が必要なこと」に書く）
- 作業ブランチ: work/1211-wkp-ci はローカル・リモートとも無く、`git checkout -b work/1211-wkp-ci origin/cloudflare`（19392a3c28）。ログを単独で push（2b8d883932）
- #564 に着手中のコメント（https://github.com/retroeater/mj/issues/564#issuecomment-7604860563 ）

### 案F の前提の確かめ（新しいブランチの最初の push）

- 上のログだけの最初の push（2b8d883932、新しいブランチ、cloudflare の先頭から1コミット）で、check-assets は起動しなかった（push の 00:05:5x UTC から2分、`actions/runs?branch=work/1211-wkp-ci` が0件）。今の check-assets.yml の paths の絞りは新しいブランチの最初の push にも効いている
- CHAT-1211-WKP-46 の③-b（12月 56回・104分）は分類の誤り（「そのブランチで check-assets が最初に動いた実行」を最初の push と取り違えた）。その実行の先頭の3コミットの件名を見ると、docs/notes を変えたコミットや、別の未マージのブランチから作ったブランチのコミットを含む後の push だった。WKP-46 のログに訂正を書いた（`## 経過`「6.」）
- このため案F はコードを変えない（指示に合わせて `if:` を足すことはしない）。マージの条件 (2) の1点目「新しいブランチの最初の push（ログだけ）で check-assets が動かない」は、この観察で満たす

### 手順1（WKP-46 のログと決定）

- WKP-46 の `## 報告` の状態に「/ 続き: CHAT-1211-WKP-47」、「判断が必要なこと」に回答の行を足し、`## 経過` に「6. 回答と訂正」を足した
- docs/decisions/automation.md に CHAT-1211-WKP-46・WKP-47 の節を足し、CHAT-1202-BIL-14 の「予算は $30 のまま」「check-assets の分を減らす案はやらない」の行末に置き換えの印を付けた

## 報告

- 状態: 対応中
- ブランチ: work/1211-wkp-ci
- ログ: https://github.com/retroeater/mj/blob/work/1211-wkp-ci/docs/logs/CHAT-1211-WKP-47.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-wkp-ci
- 確認用URL: なし
- マージ: 未
- issue: #564
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 19392a3c）: https://github.com/retroeater/mj-logs/tree/main/guide/19392a3c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5188da3f.md

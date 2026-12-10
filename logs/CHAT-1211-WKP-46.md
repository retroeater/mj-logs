# CHAT-1211-WKP-46

- 着手日時: 2026-12-10（コンテナの日付。指示文の日付は 2026-12-11）
- 対象issue: #564、#298
- ブランチ: work/1211-wkp
- 着手時HEAD: 2de19b2157

## 指示

【Claude作成】Claude Code 向け指示：mj の Actions の使用量の内訳を取り直し、減らす余地を見込みの分数つきで洗い出す（調査だけ、#564・#298）
Chat-Ref: CHAT-1211-WKP-46
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも（急ぎ。12月の分が含まれる分を超えており、予算に届くと mj の Actions が月末まで止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1211-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
mj の Actions の使用量を減らすため、ワークフロー・ジョブ・起動のきっかけごとの内訳を取り直し、減らす余地を見込みの分数つきで洗い出して、平野さんが選べる形で報告する。コード・ワークフローは変えない（直しは平野さんが選んだ後の別の指示）。

### 決定（2026-12-11、平野さん）
- Actions の使用量を減らすために、処理を public のリポジトリへ移す案は採らない（SRV のチャットで決めた。GitHub の Actions の追加規約〈そのリポジトリのソフトウェアと関係の無い活動の禁止〉に当たると読まれる余地、public の実行ログでシートの中身・ID・エラーの文面が公開になること、mj に書き込める鍵を public 側に置くことが理由。mj-logs の sync-from-mj は mj-logs 自身の中身を作る仕事なので今の形のままでよい）
- 代わりに、使用量を減らす余地を洗い出す調査を WKP の系列で進める

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-11 朝の mj-logs の actions/morning.md の6節: 12月の累計（12/1〜12/10）は 4,639分で、含まれる 3,000分の 154%。日ごとは 12/1 455・12/2 78・12/3 244・12/4 398・12/5 611・12/6 454・12/7 368・12/8 1,017・12/9 843・12/10 171分（actions/usage.json、JST の日）。11月の月計は 5,901分（同じ数え方）
- 予算は Actions・アカウント単位で $30、「Stop usage when budget limit is reached」がオン（docs/notes/github-actions.md の予算の項。2026-12-02 の申告値）。予算に届くと月末まで mj の Actions が止まる。12月の請求額の実額は、チャット側から平野さんに Billing の画面で確かめてもらう（この指示では Billing の API を使えるなら使い、使えなければ分数×単価の見込みでよい。単価は公式の料金表を出典つきで書く）
- 数え方は actions/usage.json と同じ（scripts/actions_usage.py。全ブランチ・全イベントの実行のジョブを `filter=all` で引き、skipped と所要0以下を除き、ジョブごとに1分へ切り上げ）。既存の関数を使えるなら使う
- 調べてほしいこと（SRV のチャットの案に、チャット側が12月の分を足したもの）:
  1. 内訳: 12/1〜12/10 と、直近30日のそれぞれで、ワークフロー × ジョブ × きっかけ（cloudflare の定期実行〈Worker からの dispatch を含む〉・cloudflare への push・作業ブランチへの push・作業ブランチでの手動実行・そのほか）の分数。上位を表にし、12/5・12/8・12/9（多かった日）は何が押し上げたかを書く
  2. 減らす余地を見込みの分数（月あたり）つきで:
     - ① リポジトリへのコミットが要らず API を呼ぶだけの軽いジョブ（X の取得・サイバー情報の取得など）を Cloudflare Workers の予約実行（`mj-scheduler`）へ移せるか。Workers の CPU 時間・費用（今のプラン）・Secret の置き場所の違い、朝の報告（7節・10節がジョブ `xcyber / fetch` のログを読んでいる）への影響も書く
     - ② 1分の切り上げで損しているジョブ（11月の実測では run-daily の22ジョブのうち13ジョブが実際には1分未満、docs/notes/github-actions.md「Actions の使用量」）をまとめた場合の減り。2026-12-02 の「run-daily のジョブはまとめない」（docs/decisions/automation.md の CHAT-1202-BIL-14 の節）を見直す材料として、まとめたときに失うもの（失敗の切り分け・再実行の単位・朝の報告の判定〈ジョブ名を見ている箇所〉）も書く
     - ③ 作業ブランチでの全ページの再生成（regenerate-page.yml の手動実行・dry_run の比べ）と check-assets.yml を減らす余地（docs だけの push で動かさない・concurrency で古い実行を取り消す・比べの対象を絞る、など）。2026-12-02 に「やらない」と決めた B1・B4（docs/decisions/automation.md の CHAT-1130-MIN-02 の節）との関係も書く
     - ④ そのほか、内訳から見つかった大きいもの
  3. 今の使い方のままだと、予算 $30 に届く見込みの日（12月）
- 報告は、平野さんに選んでもらう形（選択肢ごとに減る分数・メリットとデメリット・推奨）で、`## 報告` の「判断が必要なこと」に1案1行で並べ、詳細は `## 経過` に書く
- REST の呼び出しが多くなる。API の残りが 1,000回を切りそうなら、12/1〜12/10 の内訳と 2 の見込みを先に仕上げ、30日の内訳は取れた範囲で書く

## 手順
1. 内訳を取る（調べてほしいことの 1）。作業ファイルは docs/notes/cloud-sessions.md「作業ファイルの置き場所」のとおり置き、表は `## 経過` に書く
2. 減らす余地を洗い出し（2）、予算に届く見込みの日を出す（3）
3. ログを仕上げて cloudflare へ入れる（ログだけ）。#564 と #298 に要約をコメントする（#298 は閉じたまま。本文・状態・ラベルは変えない）

## 止まる条件
- コード・ワークフロー・docs/notes を変える必要が出た（変えずに `## 報告` に書いて止まる）
- 差分が docs/logs/CHAT-1211-WKP-46.md の外に出る
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-46.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-10 22:5x UTC = 12-11 07:5x JST）

- 0章: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- Chat-Ref: `git log --all --grep CHAT-1211-WKP-46` は0件。WKP は同じ系列の続き番号（WKP-45 の次）で、識別子の重複の確認は系列の最初の指示ではないので対象外
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- issue の state: #564 は open、#298 は closed。この指示は記録だけ（docs/logs と issue へのコメントだけ）なので、閉じた #298 でも進めてよい（docs/notes/branch-operations.md「指示文の issue の state」の例外）
- 続きの指示の本数: 新しい調査の指示で、前の Chat-Ref の判断待ちへの回答・続きではないので数えない
- 作業ブランチ: work/1211-wkp はローカル・リモートとも無く、`git checkout -b work/1211-wkp origin/cloudflare`（着手時 HEAD 2de19b2157）
- #564 に着手中のコメントを書いた（https://github.com/retroeater/mj/issues/564#issuecomment-7603339561 ）。#298 は閉じているので着手中は書かず、最後に要約だけをコメントする

### 取得の手段

- Billing の API（`/users/retroeater/settings/billing/usage`・`.../usage/summary`）は 403（「sessions are bound to their configured repositories」）。セッションのトークンはリポジトリの範囲だけで、請求額の実額は取れない。分数×単価の見込みで書く
- 単価の公式の料金表（docs.github.com）はこのセッションの網から引けなかった（DNS の失敗）。単価は docs/notes/github-actions.md の「1分 $0.006」（2026-11-09 に平野さんの Billing の画面〈含まれる枠 $18 = 3,000分〉で直した値。11月の見積もり 2,901分×$0.006 = $17.41 が請求の申告値 $17.38 とほぼ一致）を使う
- 実行とジョブ: JST の 2026-11-11〜12-10（30日）の実行を日ごとに `actions/runs?created=` で引き、各実行のジョブを `filter=all` で引いた（`scripts/actions_usage.py` の `day_range`・`run_jobs`・`job_minutes` と同じ数え方を使い、`actions_status.get` で呼ぶ）。取得と集計のスクリプトは使い捨て（scratchpad の `wkp/fetch.py`・`wkp/analyze.py`。コミットしない）

## 報告

- 状態: 対応中
- ブランチ: work/1211-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1211-wkp/docs/logs/CHAT-1211-WKP-46.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-wkp
- 確認用URL: なし
- マージ: 未
- issue: #564、#298
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b8085a85）: https://github.com/retroeater/mj-logs/tree/main/guide/b8085a85

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b8085a85.md

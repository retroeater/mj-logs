# CHAT-1219-WKP-68

- 着手日時: 2026-12-19
- 対象issue: #789
- ブランチ: work/1219-wkp
- 着手時HEAD: 87cba5b5da

## 指示

【Claude作成】Claude Code 向け指示：#789 一部が失敗しても success で終わるワークフロー・スクリプトの洗い出し（調査だけ）
Chat-Ref: CHAT-1219-WKP-68
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1219-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#789 の「洗い出す範囲」のとおり、一部の読み込み・要求が失敗しても終了コード0（success）で終わるワークフロー・スクリプトを全部洗い出し、#789 の「決めること」を平野さんが1件ずつ決められる一覧にする。この指示ではコード・ワークフロー・文書は変えない。
決定（2026-12-19、平野さん）

* #789 は WKP の系列で扱う（ITJ のチャットから伝言を受けた）
* 進め方は、洗い出しの調査を今1本で行う（ほかの整理とは合わせない）。直す・通知にする・今のままにするは、一覧が出てから1件ずつ決める

前提（チャット側。平野さんの決定ではない）

* 2026-12-19 00:5x にチャット側が REST で確かめたこと: #789 は open。ラベルは「分野: 自動化」「分野: 整理・保守」で、コメントは0件。本文の「関連」に #415・#564 がある。origin/cloudflare の .github/workflows/ のファイルは 33（数え直すこと）
* ITJ のチャットからの伝言（チャット側は実物で確かめていない。要確認）: scripts/check_sheets_reader.py は、`--variants` のときだけ 429・5xx を読み直し、読めないものが残れば終了コード1で終わる（CHAT-1216-ITJ-09）。入力なしのふだんの確かめは、今も結果にかかわらず success で終わる（表を人が読む前提）。事例の経過は CHAT-1215-ITJ-08・CHAT-1216-ITJ-09 のログ
* 意図して success にしている例として、#789 の本文にページの再生成の dry_run（#635）と、R_候補が読めない日も SNS ブックの更新を進める作りが挙がっている。ほかにも、docs/decisions の決定で意図して続けているものがありうる（例: 見回り〈builds / patrol〉の「未完」を失敗にしない、retryable が IncompleteRead・RemoteDisconnected を取り直さない、は 2026-12-04 の決定。要確認）
* チャット側の判断: 一覧の各行に「案」（失敗で終わらせる・通知にする・今のまま）と理由を書いてもらう。平野さんに1件ずつ伺うときの推奨の材料にするためで、決めるのは平野さん

手順

1. #789 に着手中のコメントを書く（本文・状態・ラベルは変えない）。#789 の本文と、CHAT-1215-ITJ-08・CHAT-1216-ITJ-09 のログ（docs/logs に無ければ mj-logs）を読む。同じ論点の issue（クローズ済みも含む。検索語に「success」「終了コード」「continue-on-error」「|| true」を入れる）を REST の search/issues で探し、#789 のほかにあれば一覧をログに書く（止まらない）。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に .github/workflows/・scripts/ があるかを見て、ブランチ名とファイルをログに書く（止まらない。一覧の各行に「未マージの変更あり」を添える）。
2. origin/cloudflare の .github/workflows/ の全ファイルと、そこから呼ぶ scripts/（workers/ の cron が呼ぶものは除く）を洗い出す。見る形は #789 の「洗い出す範囲」の例（例外を握って件数だけ出す・`continue-on-error`・`|| true`・注釈〈`::warning`〉だけ・失敗した項目を飛ばして続ける）と、`set +e`・`if: always()` の後で結果を見ないもの・終了コードを捨てるパイプ（`| tee` など pipefail の無いもの）。grep に使った語と、語ごとの当たりの件数をログに書く。当たったものは実物を読んで、本当に「失敗しても success」かを確かめる。
3. ログの `## 経過` に、見つけたものを全件の表で書く（略さない）。列: 番号・ワークフローとジョブ（と段）・スクリプトと関数（行は目安）・形（上の例のどれか）・何が失敗しうるか（429・5xx・読めないタブなど）・失敗がどこに出るか（表・注釈・実行サマリ・issue・どこにも出ない）・意図か（根拠のコメント・docs/decisions の節・issue。根拠が無ければ「根拠なし」）・最近の実例（直近30日の run で失敗が出ていたのに success だった例があれば run の番号。探した範囲を書く）・案（失敗で終わらせる・通知にする・今のまま）と理由。あわせて、同じ形が新しく入るのをテスト・hook で止められるかを、形ごとに「止められる・一部・止められない」と理由で書く。表の件数と、形ごとの件数・「根拠なし」の件数を `## 報告` に書き、#789 に一覧の要約（件数と、根拠なしで案が「失敗で終わらせる」か「通知にする」のもの）とログの URL をコメントする（本文・状態・ラベルは変えない）。

止まる条件

* #789 に他セッションの着手中コメントがある
* #789 が閉じている、または本文の「洗い出す範囲」「決めること」が上の前提と食い違う
* 差分に docs/logs/・docs/decisions/ 以外が入った（コード・ワークフロー・文書の直しは、すぐ直せそうでも行わず、表の案に書く）
* 調べのためにワークフローを手動実行しようとした（実行しない。run の結果は REST で過去の分を読む）
* 個人情報（氏名と結びつく属性）が表に入りそうになった（ワークフロー・関数・件数で書き、名前は書かない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。#789 のコメントの URL を書く。平野さんに1件ずつ伺うことは「判断が必要なこと」に書く（「根拠なし」の行を先に、案の強い順）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-WKP-68.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- Chat-Ref: `git log --all --grep=CHAT-1219-WKP-68` は0件。WKP は既存の系列（最後は CHAT-1213-WKP-67）で、最初の指示ではないので識別子の重複の確かめは対象外
- 0章: このログの「指示」欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 0章ゲート: 調査だけ（実装を含まない）なので対象外
- #789: open、ラベル「分野: 自動化」「分野: 整理・保守」、コメント0件（他セッションの着手中なし）。「洗い出す範囲」「決めること」は指示文の前提と一致
- 「マージ:」の行は「ドキュメントのみ（ログ）なので cloudflare へ入れてよい」で、条件つきの承認ではない
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 作業ブランチ: origin/work/1219-wkp・ローカルとも無し → `git checkout -b work/1219-wkp origin/cloudflare`（着手時 HEAD 87cba5b5da）
- origin/cloudflare の .github/workflows/ のファイルは 33（数え直して一致）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 284a2b11）: https://github.com/retroeater/mj-logs/tree/main/guide/284a2b11

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/284a2b11/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/284a2b11/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/284a2b11/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/284a2b11/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/284a2b11/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/284a2b11/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eb30465d.md

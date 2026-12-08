# CHAT-1208-EXV-01

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-exv
- 着手時HEAD: fee6977

## 指示

【Claude作成】Claude Code 向け指示：番組「プロテスト」（exam/）を、平野さんが動画のブックのシート「プロテスト」に足した動画で再生成し、本番（cloudflare）へ入れる Chat-Ref: CHAT-1208-EXV-01 マージ: 承認済み（チャットで。2026-12-08 13:25、平野さん。条件つき: 下の「止まる条件」に1つでも当たれば cloudflare の ref での再生成をせずに止まる） 作業ブランチ: クラウドセッションで実行する。work/1208-exv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-exv の作成と push、cloudflare の ref での `regenerate-page.yml` の手動実行（生成物の cloudflare へのコミット）を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが番組「プロテスト」に動画を追加した（シート「プロテスト」に行を足した）。週次の `all` を待たずに exam/（一覧と各話）を作り直して本番に出す。生成のコードは変えない（データの追加だけ）。
決定（2026-12-08、平野さん）

* プロテストに動画を追加したので再生成する（13:03）
* 次の条件をすべて満たせば、確認なしで本番（cloudflare）まで進めてよい（13:25）: ① check の実行で止まる理由が0件 ② 差分が exam/ と sitemap-exam.xml だけ ③ 各話のファイルは増えるだけで消えない（増えた動画IDを表でログに書く）

前提（チャット側。平野さんの決定ではない）

* 生成は `regenerate-page.yml` の手動実行で、ページ名は `exam`（一覧）と `exam_episodes`（各話）。`target_page` に2つを空白区切りで渡せる（docs/notes/github-actions.md「regenerate-page.yml」の「複数ページは…配列で渡す」から。要確認。渡せなければ1つずつ2回実行する）
* 足した本数・動画IDはチャット側では分からない（平野さんは本数を言っていない）。今の本番の exam/ は12本（docs/notes/video-exam.md。要確認、今の cloudflare の exam/ の各話のファイル数で数える）
* タイトル・公開日・再生時間は /live の層1 `data/live_channel_raw.jsonl` から引き、層1に無い動画IDがあると生成が止まる（docs/notes/video-exam.md「構成」）。足した動画が今朝の取り込み（update-live-channel）より後に公開されたものなら、層1に無く止まりうる
* 出演者に「登録が無い人」「写真が読めない人」があっても止まる（同じ節の `prepare()`）

手順

1. 作業ブランチ work/1208-exv（origin/cloudflare から）の ref で、`regenerate-page.yml` を入力 `check` 付き・`target_page: exam exam_episodes` で手動実行する。止まる理由があれば、その一覧（動画ID・理由。人の名前は理由に出たとおり）をログに書いて止まる
2. 止まる理由が0件なら、cloudflare の ref で `regenerate-page.yml` を `target_page: exam exam_episodes`（check・dry_run なし）で手動実行する。コミットされた差分を見て、変わったファイルが exam/ と sitemap-exam.xml だけであること、exam/ の各話のファイルが消えずに増えていることを確かめる。増えた動画IDを表（動画ID・見出し・公開日・出演者の人数）でログに書く。一覧の「動画（全N本）」の N をログに書く
3. Workers Builds の成否を docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」のとおり確かめ、本番の https://ryoei.pro/exam/ と増えた各話の URL（どちらも `?v=<未使用の値>` を付ける）が 200 で、一覧に増えた動画のカードがあることを確かめる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件（1〜3のどれかに当たれば、cloudflare の ref での再生成〈手順2〉をせずに止まる）

1. 手順1の check で止まる理由が1件以上ある（層1に無い動画IDなら、翌朝の取り込みの後に出し直せるかを「判断が必要なこと」に書く）
2. 手順1の実行が success でない（一時的な接続の失敗・Sheets API の 429 は、失敗したジョブだけを1回再実行して success なら止まらない）
3. 増えた動画が0本と見込める（check の出力などで分かる場合）

* 手順2の後で、差分に exam/・sitemap-exam.xml 以外のファイルがある、または exam/ の各話のファイルが1つでも消えている: 戻さずに止まり、ファイルの一覧と理由の見立てをログに書く（チャット側が戻すかを判断する）
* 手順3で Workers Builds が失敗した、または本番が 200 でない: 止まって原因をログに書く
* cloudflare の ref での実行・push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（作業ブランチに生成物は入れない。作業ブランチの変更はログだけ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-EXV-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・`EXV` の重複なし（全ブランチの履歴・リモートの work/ を検索）。issue 指定なし。実装を含まない（データの追加だけ）ので0章ゲートの対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。手順0: ログの「指示」欄の末尾は指示文の最後の行と一致
- 作業ブランチ: `origin/work/1208-exv` は無く、`git checkout -b work/1208-exv origin/cloudflare`（着手時 HEAD fee6977）
- 前提の確かめ:
  - `regenerate-page.yml` の `target_page` は `set -f` のうえ単語分割で `regenerate.py` に渡す（「複数ならスペース区切り」）ので、`exam exam_episodes` を1回で渡せる。実行でも「対象: exam, exam_episodes」と出た
  - cloudflare の exam/ の各話のファイルは12本（index.html を除く）。前提の12本と一致
  - check（`--check`）は `lib/exam.py` の `prepare()` を通り、「<N>本。」を出す。シートは読むだけ（書く処理なし）
- 起動前のスプレッドシートを読み書きする実行: in_progress・waiting は0件。queued に「候補の調べもの」（research-candidates.yml、2026-12-07T19:13Z 作成の workflow_dispatch）が1本あるが、ジョブが1つも始まっていない（9時間 queued のまま）。これは候補のシート（別のブック）を読み書きするもので、動画のブックのシート「プロテスト」には書かないため、起動を妨げないと判断した
- 手順1: run 47986672011（work/1208-exv、check、`exam exam_episodes`）→ success。結果:
  - exam: 通る（13本）/ exam_episodes: 通る（13本）。注釈「check: 止まるページなし」→ 止まる理由0件
  - シート「プロテスト」は13件。今の12本から1本増える見込み（止まる条件3に当たらない）
  - 警告は各ページ3件（「別名」の行を使わない、の3件で、プロテストの行とは別の名前の辞書の警告。止まる理由ではない）

## 報告

- 状態: 対応中
- ブランチ: work/1208-exv
- ログ:
- 比較URL:
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fee69778）: https://github.com/retroeater/mj-logs/tree/main/guide/fee69778

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fee69778/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fee69778/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fee69778/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fee69778/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fee69778/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fee69778/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

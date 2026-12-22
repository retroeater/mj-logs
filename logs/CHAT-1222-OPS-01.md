# CHAT-1222-OPS-01

- 着手日時: 2026-12-22
- 対象issue: なし
- ブランチ: work/1222-ops
- 着手時HEAD: 7447890630

## 指示

【Claude作成】Claude Code 向け指示：Opus 5.6 への切り替えの前の調べ（prompt-audit・モデル名の記述の洗い出し・Claude API を呼ぶ箇所の照合・活用案の対象の数）
Chat-Ref: CHAT-1222-OPS-01
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-ops を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-ops の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1222-ops を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Claude Opus 5.6（2026-12-21 公開、モデル ID `claude-opus-5-6`）を今後の既定モデルにするため、ガイド文・コードを変える前に、直す箇所と影響を実物で洗い出す。この指示では何も直さない（変わるのは docs/logs と docs/decisions だけ。issue の本文・状態・ラベル・コメントも変えない）。
決定（2026-12-22、平野さん）

* 今後の既定モデルは Opus 5.6 とする（docs/notes/chat-side-operations.md「指示文の書き方・渡し方」の「既定モデルは Opus 5.5」を置き換える決定。ガイド文の書き換えそのものは、この指示の結果を見た次の指示で行う）
* Opus 5.6 に合わせて、`/doctor prompt-audit` などの必要な作業を行う

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: この指示は調べるだけにする（ガイド文の規則の書き換えはマージの可否を平野さんに伺ってから、コードのモデル ID の変更は活用案の採否をもらってから、別の指示で行う）
* チャット側の判断: 平野さんは、このセッションのモデルを Opus 5.6（effort は既定）にして貼る
* `/doctor prompt-audit` は、前回（CHAT-1217-BPR-01 の 3(f)）は `claude -p "/doctor prompt-audit" --permission-mode plan` で実行でき、181 秒・2.18 USD・指摘9件だった（mj-logs の logs/CHAT-1217-BPR-01.md で確かめた）。採否は docs/decisions/operations.md の CHAT-1218-BPR 系の節（#2・#3・#6 を採り、#7・#8・#9 は今のまま、#1・#4・#5 は対象外）
* Claude API を呼ぶ箇所（origin/cloudflare の 74478906 で grep した）: scripts/lib/dojo_guest.py（`claude-opus-5-5`、`output_config.format`）・scripts/research_candidates.py（`MODELS`・`PRICES`・`CACHE_READ_RATE`・`MAX_TOKENS`、`strict` のツール）・scripts/convert_x_posts.py（`DEFAULT_MODELS`・`PHOTO_MODEL`）・workers/ask/src/ask.mjs（Haiku 5.5）・.github/workflows/research-candidates.yml と convert-x-posts.yml の入力の選択肢。SDK は scripts/requirements-anthropic.txt の `anthropic==1.7.0`。ほかにあるか（scripts/ の AI 検索の点検・連盟ニュースの読み取り・朝の報告など）は（要確認）
* Opus 5.6 の移行の注意（チャット側が公式の移行ガイド https://platform.claude.com/docs/en/models/opus-5-6/migration-guide と概要 https://platform.claude.com/docs/en/models/opus-5-6/overview を取得の道具の要約で読んだもの。原文の引用ではないので、手順3で原文を確かめる）: 価格は Opus 5.5 と同じ（入力 $4・出力 $20）／effort の既定は `medium`／thinking の `disabled` と `budget_tokens` は 400／`tool_choice` の `any`・`tool` は 400／`temperature`・`top_p`・`top_k` は 400 になりうる／末尾が assistant の prefill は 400／`output_format` は廃止で `output_config.format`、JSON schema の標準でないキーワード（`nullable` など）は 400／stop_reason に `schema_enforcement_failed`（200 で返る）・`model_context_window_exceeded`・`refusal` の区分 `cryptanalysis`／前のターンを書き換えた履歴は 400（thinking のブロックをそのまま送り返す）／30日のデータ保持が要る（組織が ZDR の対象でなければ。満たさないと 400）／Batch の `max_tokens` は 128,000 まで
* Claude Code 側は 2.1.354 以降で Opus 5.6 を使える、という二次情報がある（公式では未確認。要確認）
* 活用案（採否は未決定。手順4で対象の数だけ数える）: (ア) 道場部ゲストの告知画像の読み取りを `claude-opus-5-6` に（画像・込み入った図表の読み取りが上がったとされる。docs/decisions/dojo-guest.md の「モデル ID を `claude-opus-5-5` に書き換える（案 A）」を置き換えることになる）／(イ) research-candidates.yml の選択肢に `claude-opus-5-6` を足し、Opus 5.5 で「未照合」「見つからない」だった行を調べ直す／(ウ) Sonnet 5.6（$2・$10、Sonnet 5.5 と同額）を convert-x-posts の既定と #677（Sonnet の採用の保留）の見直しに使う

手順

1. 動いているモデルと Claude Code の版を確かめてログに書く（`claude --version`、コミットのトレーラに入れる実際のモデル名）。Opus 5.6 でなければ、何もせずに止まって報告する。
2. `claude -p "/doctor prompt-audit" --permission-mode plan` を Opus 5.6 で実行し（モデルの指定が要れば `--model claude-opus-5-6`）、出力の全文（個人情報・鍵・非公開の URL を除く）・所要時間・費用をログに書く。指摘を表にし、各行に「前回（CHAT-1217-BPR-01 の9件）のどれと同じか／新しい指摘か」「対象が mj のファイルか、クラウド環境が配る skill か」「直すなら変えるファイルと、ガイド文の規則を変える・足すことになるか」を書く。指摘は直さない。
3. モデルに関わる箇所を洗い出して表にする（全件。略さない）。
   * (a) リポジトリの全体（docs/・CLAUDE.md・.claude/・.github/・scripts/・workers/）で、モデル名（Opus・Sonnet・Haiku・Fable と `claude-…` の ID）を含む行を、「今の規則・設定として読まれる行（既定モデル・effort・レビューのモデル・朝の報告のモデルなど。Opus 5.6 にするなら直す候補）」「コードの定数・ワークフローの入力」「過去の決定・結果の記録（直さない）」に分け、ファイルと節の見出し（コードは関数名・定数名と行番号）で書く。1つ目と2つ目は全件、3つ目は件数だけでよい。
   * (b) Claude API を呼ぶ箇所の全件（前提の一覧に無いものも探す）について、今のモデル ID・送っているパラメータ（`thinking`・`output_config`・`tool_choice`・`temperature` など・`max_tokens`・ツールの `strict`・JSON schema のキーワード・履歴の組み立て方・stop_reason の扱い）を開いた関数名と行番号つきで書き、前提の「移行の注意」の各項目に当たるか（当たる／当たらない／確かめられない）を表にする。移行ガイドと概要の原文をこのセッションから読めれば読んで、前提の要約と食い違う点を書く（読めなければ「原文は未確認」と書く）。SDK `anthropic==1.7.0` が `claude-opus-5-6` を呼べるかは、分かる範囲（SDK の変更履歴・モデル ID の検査の有無）で書く。コード・ワークフローは変えず、API も呼ばない。
4. 活用案の対象の数を、生成と同じ経路の読み取りで数えてログに書く（氏名と結びつく値は書かず、数だけ）。
   * (ア) 道場部ゲストの読み取り: 直近の sync-dojo-calendar の run の数と、読み取りの失敗・要確認になった回数（run のログ・常設 issue のコメントから。期間は取れる範囲で、期間を書く）
   * (イ) R_候補 の「候補」タブで、モデルが `claude-opus-5-5` の行の数を種別ごと・確からしさ（照合済み・未照合・見つからない）ごとに。あわせて、モデルを問わず状態が空で「未照合」「見つからない」の対象キーの数を種別ごとに
   * (ウ) convert-x-posts の直近30日の run の数・変換した件数・費用の合計（run のログに出ている範囲で）

止まる条件

* 動いているモデルが Opus 5.6 でない（手順1）
* `/doctor prompt-audit` が実行できない・エラーで終わる（別の手段を作らず、平野さんがセッションの画面で打つ手順を報告に書いて、手順3・4は進める）
* `/doctor prompt-audit` の費用が 6 USD を超えそうだと分かった（途中で止め、そこまでの出力を書く）
* 前提の「Claude API を呼ぶ箇所」の記述が実物と食い違う（食い違いをログに書き、実物に合わせて手順3を進める。これだけでは止まらない）
* docs/logs と docs/decisions のほかを変える必要が出た（変えずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（手順2・3・4の表は `## 経過` に全件で書き、`## 報告` には件数と、Opus 5.6 にする前に直す必要があるもの・直さなくてよいもの・平野さんの確認が要るもの〈Console のデータ保持の設定など〉を分けて書く）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-OPS-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 74478906）: https://github.com/retroeater/mj-logs/tree/main/guide/74478906

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/74478906/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/74478906/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/74478906/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/74478906/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/74478906/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/74478906/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

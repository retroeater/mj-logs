# CHAT-1222-OPS-06

- 着手日時: 2026-12-22
- 対象issue: なし
- ブランチ: work/1222-ops-models
- 着手時HEAD: 168d1a6b00

## 指示

【Claude作成】Claude Code 向け指示：道場部ゲストの画像の読み取りを Opus 5.6 に、X の投稿の変換を Sonnet 5.6 に切り替える

Chat-Ref: CHAT-1222-OPS-06

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-ops-models を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-ops-models の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-ops-models を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Claude API を呼ぶ2つの仕組みのモデルを 5.6 に替える。(ア) 道場部ゲストの告知画像の読み取り（scripts/lib/dojo_guest.py）を `claude-opus-5-6` に、(ウ) X の投稿の変換（scripts/convert_x_posts.py）の既定を `claude-sonnet-5-6` に。あわせて、5.6 で増えた stop_reason（`schema_enforcement_failed`）の扱いを足す。調べもの（scripts/research_candidates.py・research-candidates.yml）と質問欄の Worker、写真の判定（Haiku）は変えない。

### 決定（2026-12-22、平野さん）
- (ア) と (ウ) だけ切り替える。(イ)（調べものに Opus 5.6 を足して調べ直す）は行わない。理由: いずれ替えるので今替える（3つとも見送る案・(イ) も行う案は採らない）。docs/decisions/dojo-guest.md の 2026-11-10（CHAT-1110-MDL-02）の「モデル ID を `claude-opus-5-5` に書き換える」と、docs/decisions/operations.md の「#367 の全件の変換に使うモデルは `claude-sonnet-5-5`」を置き換える
- 記事「Getting the most out of Opus 5.6」（https://claude.dev/blog/getting-the-most-out-of-opus-5-6/ ）からは、構造化出力を読む前に stop_reason を確かめること・thinking を数えた `max_tokens` の余裕の確かめをこの指示に入れ、テストの回数の規則（CLAUDE.md に足す案）とほかのエージェントの指摘を鵜呑みにしない一文は、この指示で実測だけして、規則を足すかは数字を見てから決める。スクリーンショットをそのまま渡すこと・モデルの使い分けの表は今は見送る
- マージ前の試しの実行の費用は合計 $0.5 まで認める
- (ウ) の Sonnet 5.6 の実際の呼び出しは、マージの後の明朝 04:00 JST の定期実行（run-daily の xconvert）で確かめる（「1件だけ呼んで書かない」入力をスクリプトに足す案・(ウ) を見送る案は採らない）
- マージは、下の止まる条件に当たらなければ差分を見ずに行ってよい。条件: テストがすべて通る／(ア) の手動実行（`apply` なし）が成功し、応答が `max_tokens` で切れず `schema_enforcement_failed` も出ない／(ウ) は dry-run の手動実行が成功する／自己レビューで要修正が残らない／差分が下の範囲に収まる

### 前提（チャット側。平野さんの決定ではない）
- 実物で確かめたこと（origin/cloudflare の 168d1a6b00）:
  - scripts/lib/dojo_guest.py: `MODEL = "claude-opus-5-5"`・`MAX_TOKENS = 16000`。`read_image()` は `output_config.format`（json_schema）で呼び、stop_reason は `refusal`・`max_tokens` を見て、最初の `text` ブロックを `json.loads` する。`effort` は送っていない
  - scripts/convert_x_posts.py: `PRICES`・`DEFAULT_MODELS`・`EXPECTED_COST_PER_CALL` に `claude-sonnet-5-5` があり、`EFFORT = "low"`・`MAX_TOKENS = 4000`。`convert()` は `refusal`・`max_tokens` を見て最初の `text` ブロックを読む。`PHOTO_MODEL` は `claude-haiku-5-5`（変えない）。`--apply` が無ければ API を呼ばない
  - .github/workflows/convert-x-posts.yml: 入力 `models` の既定と説明、`MODELS: ${{ inputs.models || 'claude-sonnet-5-5' }}` に `claude-sonnet-5-5`。`dry_run` はどの API も呼ばない。sync-dojo-calendar.yml は入力 `apply` を外すと差分を出すだけ。どちらも Secret `ANTHROPIC_API_KEY` を使う
  - 文書: docs/notes/dojo-guest-calendar.md「仕組み」と docs/notes/github-actions.md「ワークフローの一覧」の convert-x-posts の行にモデル ID がある
- CHAT-1222-OPS-01 の照合（docs/logs/CHAT-1222-OPS-01.md の手順3(b)）: 2つとも、送っているパラメータと JSON schema は 5.6 で 400 になる項目に当たらず、SDK `anthropic==1.7.0` は `claude-opus-5-6` を送れる。直す点は、モデルの定数・`schema_enforcement_failed` の扱い・応答の読み方（thinking のブロックが先に来ても読めること）
- 料金（https://platform.claude.com/docs/en/models/opus-5-6/overview の比較表を、取得の道具の要約で読んだ）: Sonnet 5.6 は入力 $2・出力 $10 で、Sonnet 5.5 と同額。Opus 5.6 は Opus 5.5 と同額。原文を読めれば確かめる
- チャット側の判断: `claude-sonnet-5-5` の項目（`PRICES`・`EXPECTED_COST_PER_CALL`・ワークフローの説明）は残さず `claude-sonnet-5-6` に置き換える（戻す道を残すと外す時機を決める必要が出るため。明朝の実行が失敗したら、マージを戻す指示で戻す）。`EXPECTED_COST_PER_CALL` の Sonnet 5.6 の値は Sonnet 5.5 の値をそのまま使い、実測は明朝の実行の後に見る
- チャット側の判断: `schema_enforcement_failed` のとき、(ア) は読み取りの失敗として例外にし（今の `refusal`・`max_tokens` と同じ扱い）、(ウ) はその投稿を失敗の理由つきで返す（書きかけの JSON を採らない）。再試行の仕組みは足さない（(ウ) で未変換の投稿が次の実行でまた対象になるかは手順2で確かめる）
- 未変換の投稿は【2】に無い限り次の実行でまた変換の対象になる、という読み（convert_x_posts.py の冒頭の説明「【1】の行のうち【2】に無い投稿 ID を…変換」から）は（要確認）

## 手順
1. (ア) scripts/lib/dojo_guest.py の `MODEL` を `claude-opus-5-6` にし、`read_image()` に `schema_enforcement_failed` の扱いを足す。thinking のブロックが先に来ても本文を読めることをテストで確かめる（今の読み方で読めるなら変えない）。docs/notes/dojo-guest-calendar.md の記述を直し、scripts/tests/test_dojo_guest.py に検査を足す（足した検査は、直す前のコードで落ちることを確かめる）。
2. (ウ) scripts/convert_x_posts.py の `PRICES`・`DEFAULT_MODELS`・`EXPECTED_COST_PER_CALL`・冒頭の使い方の `claude-sonnet-5-5` を `claude-sonnet-5-6` に置き換え、`convert()`（と、同じ形で構造化出力を読む `judge_photo()`）に `schema_enforcement_failed` の扱いを足す。.github/workflows/convert-x-posts.yml の既定・説明・`MODELS` の既定値と、docs/notes/github-actions.md の該当の行、scripts/tests/test_convert_x_posts.py を合わせる。`claude-sonnet-5-5` を指す箇所がリポジトリのコード・ワークフロー・今の規則として読まれる文書に残らないことを `git grep` で確かめる（docs/decisions・docs/logs・handover-archive の記録と、scripts/research_candidates.py・research-candidates.yml・その文書とテストは変えない）。あわせて、変換に失敗した投稿が次の実行でまた対象になるかをコードで確かめ、ログに書く（ならないなら、直さずに「判断が必要なこと」に書いて止まる）。
3. 確かめとマージ:
   - テスト（`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js`）を通し、docs/notes/self-review.md のとおりに自己レビューを行う
   - 作業ブランチで sync-dojo-calendar.yml を `apply` なしで手動実行し、`claude-opus-5-6` で読み取りが通ること（実際に API を呼んだこと・stop_reason・`usage` の入力と出力のトークン数・`MAX_TOKENS` に対する余裕・費用の見込み）を run のログで確かめる。新しい月が無いなどで API を呼ばずに終わったら、入力 `image`・`month` で直近の月を指定してもう1回実行する。セッションのトークンで起動できなければ、平野さんの画面の操作として「判断が必要なこと」に書いて止まる
   - 作業ブランチで convert-x-posts.yml を `mode=all`・`dry_run` のまま手動実行し、成功と、出力のモデル名が `claude-sonnet-5-6` であることを確かめる（`dry_run` を外した実行はしない）
   - この指示の中での実測をログに書く（規則を足すかの材料。直さない）: テストを自分で回した回数と合計の時間、Stop hook がテストを回した回数、同じテストを通った後に回し直した回数とその理由／自己レビューの往復の数、レビューの指摘の件数と、従った・従わなかった件数（従わなかった指摘は理由も）
   - 条件をすべて満たしたら、CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおりに cloudflare へマージし、check-run とマージで起動されたワークフローの結果、生成物の変更の有無をログに書く

## 止まる条件
- 前提の「実物で確かめたこと」が実物と食い違い、直し方が変わる（行番号のずれ・語の違いだけなら止まらず、ログに書く）
- テストが通らない、自己レビューで要修正が残る（生成物・画面・データを変えない要修正は直して、上限〈self-review.md「収束」〉の内で再レビュー。上限を超えたら止まる）
- (ア) の手動実行が失敗した・`max_tokens` で切れた・`schema_enforcement_failed` が出た・400（データ保持の条件など）が返った（マージせずに止まり、エラーの本文を鍵の値を除いてログに書く）。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- (ウ) の dry-run の手動実行が失敗した
- 試しの費用が合計 $0.5 を超える見込みになった（呼ばずに止まる）
- 差分が次の範囲の外に及ぶ: scripts/lib/dojo_guest.py・scripts/convert_x_posts.py・.github/workflows/convert-x-posts.yml・scripts/tests/test_dojo_guest.py・scripts/tests/test_convert_x_posts.py・docs/notes/dojo-guest-calendar.md・docs/notes/github-actions.md・docs/logs・docs/decisions（生成物が変わるとき・ほかのファイルを変える必要が出たときは、マージせずに止まる）
- 未マージの work/ ブランチが上のファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（「未確認の項目」に、(ウ) の Sonnet 5.6 の実際の呼び出しは明朝 04:00 JST の run-daily の xconvert で確かめることを書く。手順3の実測の数字は `## 報告` にも書く）
- マージは冒頭の「マージ:」の行のとおり（止まる条件に当たったらマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-OPS-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。冒頭の雛形の行の欠けは無し
- 同じ Chat-Ref のコミットは0件。`work/1222-ops-models` は手元にもリモートにも無かったので、origin/cloudflare（168d1a6b00）から作った
- 対象のファイルを変えている未マージの work/ ブランチは work/1103-ryo5 だけ。docs/notes/github-actions.md の fetch-x-posts の行を変えていて、convert-x-posts の行とは別なので重ならない
- 前提の「実物で確かめたこと」は、コード・ワークフローとも前提のとおり

### 止まった理由: 変換に失敗した投稿は、次の実行で対象にならない

前提で（要確認）だった「未変換の投稿は次の実行でまた対象になる」は、失敗した投稿には当たらない。手順2の「ならないなら、直さずに『判断が必要なこと』に書いて止まる」に当たる。

- 対象の選び方: `run_all()` は、【1】の投稿のうち、投稿 ID が【2】に無いものを対象にする（`existing_ids()`）
- 失敗の書き方: `convert()` が失敗の理由を返すと、`run_all()` はその投稿も `build_row()` で行にして【2】へ書く（判定「不明」・要確認 Y・表示 N・理由つき）
- このため、ID が【2】に入り、次の実行からは対象外になる。今の `refusal`・`max_tokens`・JSON でない応答がこの動きで、`schema_enforcement_failed` を指示どおり「失敗の理由つきで返す」形にすると同じになる
- 次の実行でまた対象になるのは、API のエラー（認証・割り当て・上限など）で `StopCalls` になり、行を書かずに止まったときだけ

失敗した投稿の見え方:

- 失敗した行は log/ に載らず、毎朝の常設 issue「ログ: 毎日確かめる投稿」（#679）に失敗の理由つきで出る（`daily_check_posts()`）。黙って消えることはない
- 載せるには、平野さんが【3】に判定・店名などを入れるか、【2】のその行を消す（消すと次の実行でまた変換される。コードの読みで、試していない）

過去に起きた回数: 2026-10-15〜12-21 の run-daily と convert-x-posts の実行のうち、API を呼んで【2】に書いた 64回（足した行 3,764行）のログで、変換の失敗の理由（「Claude が拒否」「Claude の応答が…」）は見つからなかった。Sonnet 5.6 での `schema_enforcement_failed` の頻度は分からない

### していないこと

- コード・ワークフロー・文書は変えていない（前提が違ったときは中断して報告する、CLAUDE.md「Chat-Ref」）。(ア) も同じ指示の中なので進めていない
- 手動実行はしていない。API も呼んでいない（費用 $0）
- 続きの指示で使える確かめ: (ア)(ウ) とも `text` の最初のブロックを型で選んで読むので、thinking のブロックが先に来ても今の読み方で読める（コードの読み。テストはまだ無い）
- 規則を足すかの材料の実測: 実装まで進んでいないので、テスト・自己レビューとも0回。Stop hook の回数は数えていない

## 報告

- 状態: 判断待ち / 続き: CHAT-1222-OPS-07
- ブランチ: work/1222-ops-models
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1222-OPS-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-ops-models
- 確認用URL: なし
- マージ: ログと決定のみ（コードは変えていない）
- issue: なし
- 手順3の実測: 実装の前に止まったので、テスト・自己レビューとも0回、費用 $0
- 判断が必要なこと:
  - X の投稿の変換で Claude の応答が使えなかった投稿（拒否・`max_tokens`・`schema_enforcement_failed`・JSON でない）は、判定「不明」の行として【2】に書かれ、次の実行では変換し直されない。これをどうするか
    - 案1（勧め）: 今のままにして、`schema_enforcement_failed` も同じ扱いにし、(ア)(ウ) の切り替えを進める。失敗した投稿は毎朝の #679 に理由つきで出るので気づける。過去 64回・3,764行で、この失敗は見つかっていない
    - 案2: `schema_enforcement_failed` の投稿は【2】に書かず、次の実行でまた変換する。毎回失敗する投稿は毎朝呼び直され、#679 にも出なくなるので、知らせる仕組みが別に要る
    - 案3: (ウ) を見送り、(ア) だけ進める
    - 回答（2026-12-22、平野さん。CHAT-1222-OPS-07）: 案1
- 未確認の項目:
  - Sonnet 5.6 で `schema_enforcement_failed` がどのくらい出るか（切り替えた後の毎朝の run-daily の xconvert の実行サマリの「理由」と #679 で分かる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 93ca0579）: https://github.com/retroeater/mj-logs/tree/main/guide/93ca0579

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

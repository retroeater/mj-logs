# CHAT-1222-SNR-16

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1222-snr-check
- 着手時HEAD: 152d5b5984

## 指示

【Claude作成】Claude Code 向け指示：【6】の見出しが違うときに値を出さないようにし、sync の取得日の形と日付の範囲を確かめる（CHAT-1222-SNR-15 の続き。X API は呼ばず、シートにも書かない）

Chat-Ref: CHAT-1222-SNR-16

マージ: 承認済み（チャットで。条件は「止まる条件」）

貼る時機: いつでも（CHAT-1222-SNR-15 の判断待ちの後。SNR-15 と同じセッションでよい。2027-02-01 02:00 JST の月次より前にマージが済む必要がある）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-snr-check の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-snr-check を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
【6】X数値の履歴の止まる確かめで、X の数値・名前・ID が実行のログや公開のログに出ないようにし、崩れた日付で月を誤って比べないようにする。

### 決定（2026-12-22、平野さん。CHAT-1222-SNR-15 の判断待ちへの回答）
- 【6】の見出しが違うときに止める文は、1行目の値をそのまま出さず、取得日と同じく形だけを出す（理由: 見出しの行に人の行が来ると、名前・数値 ID・数が実行のログと公開の mj-logs に出る。X の規約〈Restricted uses「Redistribution of X content」〉が取った値を公開のリポジトリに出さないよう求めている）
- sync の run_date（【5】の取得日の最大）も `YYYY-MM-DD` の形かを確かめる。【6】と【5】の取得日は、形に加えて実在する日付か（`2026-13-45` などでないか）も確かめ、崩れていれば X API・シートに書く前に止まる
- 取得日の形の出し方（数字だけの値の字数・全角の数字の日付の見え方）は今のままにする
- この指示のマージは、次の4つをすべて満たすことを条件に承認する: (1) テストがすべて通る（見出しの行に人の行が来た場面で値が出ないこと・`2026-13-45` などの日付で止まること・sync の run_date の形が崩れた場面。確かめる対象を外すと落ちることも確かめる） (2) 作業ブランチの dry-run（X API を呼ばず、シートに書かない）が成功し、対象が 800〜900人の内、消す予定が 0人 (3) この差分による生成物の差が 0（SNR-14 の経過「7.」と同じ読み方） (4) 2027-02-01 02:00 JST の月次より前にマージが済む

### 前提（チャット側。平野さんの決定ではない）
- 今の形は SNR-15 のログの経過（`check_history`・取得日の形の出し方〈区切りと空白はそのまま・20字まで〉）と、報告の「判断が必要なこと」にある。マージは b78439ccef。実物と食い違えば止まる
- SNR-15 の経過「自己レビュー」の4: 【5】の取得日を手で `2026/12/21` にすると、同じ月の行が前の回に入る
- 止まる文で値を出さない決まりは、ほかの止まる文（【5】の見出しなど）にも同じおそれがあれば、同じ形にそろえてよい（そろえたものはログに書く）

## 手順
1. SNR-15 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1222-SNR-16` を足す。#792 の state を REST で引く。上の「前提」の形を実物で確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に `scripts/fetch_x_metrics.py` があるかを見る（CHAT-1221-SNR-12 の work/1221-snr-agg はマージしない集計なので、ログに書くだけでよい）
2. 決定の直しを入れ、テストを足す。`docs/notes/sns-book.md` の記述が変わるなら直す。自己レビューは docs/notes/self-review.md のとおり
3. 作業ブランチで `update-sns-book.yml` を mode `metrics`・`dry_run` 真で1回、mode `metrics`・sync 真・`dry_run` 真で1回実行し、X API を呼ばない・シートに書かない・対象が 800〜900人の内・消す予定が 0人を確かめる。生成物の差を確かめる。条件をすべて満たしたらマージし、#792 にログの `## 経過` を指してコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
- 前提の形が実物と食い違う
- 未マージの work/ ブランチ（work/1221-snr-agg を除く）が `scripts/fetch_x_metrics.py` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 【5】【6】の今の取得日に、形の崩れた値か実在しない日付がある（直さずに止まり、行の数と値の形だけ報告する）
- マージの条件（決定の (1)〜(4)）を1つでも満たさない（マージせずに止まる）
- dry-run の実行が X API を呼ぶ道筋に入る、またはシートに書く（呼ぶ前・書く前に止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 1. 着手前の確認

- Chat-Ref の重複: `git log origin/cloudflare --grep=CHAT-1222-SNR-16` は0件。`SNR` は既存の系列の続き（最初の指示ではない）
- 0章: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順はすべてある
- 指示文の中の `## 目的` などの見出しは貼られたまま残した。ログの節は `## 指示` より後ろの `## 経過`・最後の `## 報告` を相手にする（`_template.md`）。「指示」欄が変わっていないかは、最初のログのコミット c153628ed5 の `## 指示` から `## 経過` の前までと比べる
- 作業ブランチ: `origin/work/1222-snr-check` もローカルも無かったので `git checkout -b work/1222-snr-check origin/cloudflare`（着手時の cloudflare は 152d5b5984）
- #792: open（「状況: 待ち」）
- 前提の形（b78439ccef 以降の cloudflare の `scripts/fetch_x_metrics.py`）: `check_history` は見出しが違うと `実際: {header}`（1行目の値をそのまま）を出し、名前のある行の取得日を `date_shape` で見る。`date_shape` は区切りの `- / . :` と空白を残し、20字まで。SNR-15 の報告の「判断が必要なこと」の3点と同じ。sync の `run_date` は【5】の取得日の最大をそのまま使い、形を見ていない（`2026/12/21` は `-` < `/` なので `"2026-12" < "2026/12"` が真になり、同じ月の行が前の回に入る）。食い違いは無い
- 未マージの work/ ブランチと cloudflare の差（`git diff --name-only origin/cloudflare...<branch> -- scripts/fetch_x_metrics.py`）: work/1103-ryo5・1130-prp-pre・1204-prp-nenpyo・1209-aic-fail・1221-eks・1221-prp・1221-top・1222-srv-404 のどれにも無い。work/1221-snr-agg（CHAT-1221-SNR-12、マージしない集計）はリモートに無い
- ほかの止まる文: 【5】の見出しの止める文（sync）は値を出さない。`write_renames` の読み直しの止める文は名前と旧→新の X の ID を出すが、通常の出力（`notice_lines`）と同じで、プロの登録名と SNS のアカウントは公開情報（2026-12-21 の決定）なので変えていない。X の数値を出す止める文はほかに無い

### 2. 直し（0e92c4d02a）

- `check_history`: 見出しが違うときは `実際の形:` として1行目の各セルを、`HISTORY_HEADER` の語ならそのまま、ほかは `value_shape`（取得日と同じ形の出し方）で出す。1行目が空なら「空の行」。想定も `・` でつないで出す
- `value_shape`: これまでの `date_shape` の形の部分（数字は N・区切りと空白はそのまま・ほかは「文」・20字まで・「数」「真偽」「空」）。出し方は変えていない（決定の3つ目）
- `date_shape`: `YYYY-MM-DD` の形で `datetime.date.fromisoformat` が通れば空、通らなければ「実在しない日付」、形が違えば `value_shape`
- `check_dates(tab, dates)`: 取得日の並びを見て止める（止める文は「取得日が YYYY-MM-DD の実在する日付でない行が n行あるため止めた(形: …)」）。【6】（`check_history`）と sync の【5】で使う
- sync: 対象の人の【5】の行で取得日が空でないものを `check_dates` で見てから `run_date` を決める（`update_history`・`check_removal`・dry-run の戻りより前。書く前・dry-run でも止まる）。空の取得日は値を書かない状態の行（`build_rows` が空にする）なので見ない
- 月次（sync でない書く実行）の【5】の取得日は見ていない: 月次の `run_date` は今日の日付で、【5】の取得日は月の比べに使わない（`build_rows` の「前回」の組の選び方で今日と同じかを見るだけ）。決定の「【5】の取得日」は sync の run_date の元として読んだ
- `docs/notes/sns-book.md`「履歴」: 見出しの止める文の出力・実在しない日付・sync の【5】の取得日の確かめ・削除の求めの手順の止まったときの直し先を直した
- テスト（`scripts/tests/test_fetch_x_metrics.py`）:
  - `test_person_row_in_header_shows_shapes_only`: 見出しの行に人の行（取得日・名前・13桁の数値 ID・数・小数・真偽・空）が来た場面で、形だけが出て値が出ない。列を入れ替えた見出しは語のまま。空の1行目は「空の行」
  - `test_impossible_dates_stop`: `2026-13-45`・`2026-02-30`・`2026-00-10`・`2027-02-29` は「実在しない日付」、`2028-02-29` は通す。`check_history`・`update_history` が止まり、値は出ない
  - `SyncTest.test_malformed_metrics_dates_stop_before_writing`: 【5】の取得日が `2026/12/21`・`2026-13-45`・数（日付の型）のとき、dry-run でも書く実行でも止まり、【6】に書かない。値は出ない
  - 既存の2本は止める文の語（「形でない」→「実在する日付でない」）だけ直した
- 結果: `python3 -m unittest discover -s scripts/tests` は 3767件 OK（skipped=1）。`node --test scripts/tests/js/*.test.js` は pass 363・fail 0
- 修正前のコードで: cloudflare の `fetch_x_metrics.py` に新しいテストを当てると5件が落ちる（新しい3本と、語を直した既存の2本）
- 変異（scratchpad の mut16.py。1つずつ入れてテストを回す）: 9件すべてで落ちた
  1. 見出しの止める文に `header`（値）を出す
  2. 見出しの語も形にする
  3. 見出しの語を形にせず全部そのまま出す
  4. 「空の行」を外す
  5. `fromisoformat` の確かめを外す
  6. sync の【5】の `check_dates` を外す
  7. sync の【5】の `check_dates` に何も渡さない
  8. 【6】の `check_dates` を外す
  9. 実在しない日付を空（通す）にする
  - 初めは10件目に「`date_shape` で文字でない値を空の文字として扱う」を入れたが、数・真偽の値は文字にしても `YYYY-MM-DD` の形に合わないので同じ動き（落ちない）だった。その分岐を外し `sb.text(value)` だけにした

### 3. 自己レビュー（docs/notes/self-review.md。新しい文脈のサブエージェント、2回）

- 1回目（対象 0e92c4d02a）: 必ず直すものはなし。直すとよいもの4つ:
  1. sync で対象外の人の行の取得日を見ないことを確かめるテストが無い（`latest` を `rows` にしても落ちない）→ `test_untargeted_metrics_dates_are_not_checked` を足した（388155a7ac。変異 `latest`→`rows` で落ちることを確かめた）
  2. `DATE_RE`・`SHAPE_MAX` のコメントが【6】の取得日だけのまま → 今の使い方（【5】・見出し）に直した（388155a7ac）
  3. sync の止まる場面のテストで `write_tab` を呼ばないことを確かめていない → 直していない。sync の `write_tab` は書く実行で `check_removal` の後にしか呼ばれず、確かめる位置を書く実行の中へ動かす変異はテストが落とす（レビューが確かめた）
  4. （既存の箇所）sync の「履歴に写さない人」の内訳は【5】の状態の欄の値をそのまま出す。【5】は機械が書き、見出しも確かめるのでほぼ起きないが、手で行がずれると名前や数が出うる → 直していない。判断が必要なことに回した
- 境界の確かめ（レビュー）: `0000-01-01`・`2026-02-29` は「実在しない日付」、`2024-02-29`・前後の空白・全角空白・改行付きは通る、全角の数字は `NNNN-NN-NN`、`20261221` など `fromisoformat` の受ける別の形は `DATE_RE` が先に弾く（`research_candidates.py` の `check_date` と同じ組み方）。月次で【5】の取得日を見ない読み方は妥当（【5】の取得日は `build_rows` の前回の組の選び方だけに使い、【6】の行と月の比べは今日の日付）
- 2回目（対象 152d5b5984..388155a7ac）: 必ず直すものはなし。直すとよいもの1つ: 未来の日付（`2099-01-01`）は形も実在も正しいので通り、sync の run_date や【6】の最も新しい行がずれる → 決定の範囲（実在する日付か）の外なので直していない。判断が必要なことに回した
- 2回目の後にコードは変えていない（この後のコミットはログと決定だけ）

### 4. dry-run（作業ブランチ、update-sns-book.yml）

- 起動の前に、進行中・待ちの実行は 47899610594（「候補の調べもの」、12-07 から待ちのまま）だけだった。ワークフローは dry_run 真のとき X_BEARER_TOKEN を空で渡し（ログで `X_BEARER_TOKEN: ` が空）、スクリプトは `--apply` が無ければ書かない
- fe2e99b7ad（コードは 0e92c4d02a と同じ）:
  - 50865835821（metrics・dry_run）: success。対象 857人・ランキングに載せない 0人・【6】853行・853人（取得日の形と実在の確かめを通った）・取得の前に分かる消す人 0人（上限 86人）・X API 0回・シートに書かない
  - 50866005196（metrics・sync・dry_run）: success。【5】の取得日の確かめを通った・【5】から消す行 0行・写さない人 4人（非公開 4）・足す 0人・置き換え 853人・消す 0行（0人）・残す 0人 → 853行・シートに書かない
- 388155a7ac（コードの最後のコミット）でやり直した:
  - 50867589710（metrics・dry_run）: success。上と同じ数（対象 857人・【6】853行・853人・消す人 0人・X API 0回）
  - 50867718299（metrics・sync・dry_run）: success。上と同じ数（消す 0行〈0人〉・置き換え 853人 → 853行・シートに書かない）
- 止まる条件の「【5】【6】の今の取得日に形の崩れた値か実在しない日付がある」には当たらなかった（【6】853行・【5】の対象の人の空でない取得日のすべてが確かめを通った）

### 5. 生成物の差・公開対象の検査

- 50866167553（regenerate-page.yml、target_page all・dry_run・compare_ref origin/cloudflare、fe2e99b7ad。そのときの cloudflare は 152d5b5984 で作業ブランチの祖先）: 「再生成で変わったファイル（0 件）」「両方の生成で変わったファイル 0 件のうち、中身の違うもの 0 件」。差が0なので cloudflare どうしの対照の実行は要らなかった
- その後の 388155a7ac はコメントとテストだけの変更。生成のスクリプトで `fetch_x_metrics` を読み込むものは無い（`grep -rln fetch_x_metrics scripts` は本体と `lib/sns_book.py`・`lib/sheets_write.py` のコメントだけ）
- 50866171432（check-assets.yml、fe2e99b7ad）: success。マージする HEAD でもやり直す（下の「6.」）

### 6. マージ

- 公開対象の検査: 50867994798（check-assets.yml、eb24b0ec61。マージする HEAD）success
- push の直前に `git fetch origin cloudflare` し、`origin/cloudflare`（152d5b5984）が HEAD の祖先であることを確かめた。2026-12-22 03:21 JST（月次の 2027-02-01 02:00 JST より前）
- `git push origin work/1222-snr-check:cloudflare`: 152d5b5984..eb24b0ec61
- eb24b0ec61 の check-runs: Workers Builds: mj success・check success（patrol・notify は skipped）。本番の見え方はこのセッションからは確かめていない（ページは変えていない）
- マージの条件: (1) テスト 3768件 OK（skipped=1）・node 363 pass、変異 10件すべて落ちる (2) dry-run 2つが success・対象 857人・消す予定 0人・X API 0回・シートに書かない (3) 生成物の差 0件 (4) 2027-02-01 02:00 JST より前、のすべてを満たした

## 報告

- 状態: 判断待ち / 続き: CHAT-1222-SNR-17
- ブランチ: work/1222-snr-check
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1222-SNR-16.md
- 比較URL: https://github.com/retroeater/mj/compare/152d5b5984...eb24b0ec61
- 確認用URL: なし（ページは変えていない。この差分による生成物の差は 0）
- マージ: 済（eb24b0ec61）
- issue: #792
- 判断が必要なこと:
  - 未来の日付（`2099-01-01` など）は形も実在も正しいので止まらない。【5】にあれば sync の run_date が、【6】にあればその人の最も新しい行がずれ、一時の失敗の人が消えずに残りうる。今日より後の取得日でも止めるか
  - sync の「履歴に写さない人」の内訳は【5】の状態の欄の値をそのまま出す（SNR-13 から）。【5】は機械が書き見出しも確かめるのでほぼ起きないが、手で行をずらすと名前や数が実行のログに出うる。決まった状態のほかは形だけを出すようにそろえるか
- 未確認の項目:
  - 本番の見え方（ページは変えていないので見ていない）。check-runs の Workers Builds: mj は success
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 58527901）: https://github.com/retroeater/mj-logs/tree/main/guide/58527901

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/58527901.md

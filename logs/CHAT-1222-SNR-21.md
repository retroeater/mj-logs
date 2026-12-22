# CHAT-1222-SNR-21

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1222-snr-postdate
- 着手時HEAD: b30219c908（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：X の数値の月次に、最新のポストの日時の列を足し、既知の細かい点2つを直す（CHAT-1222-SNR-20 の続き。2027-01-01 02:00 JST の月次より前にマージする）
Chat-Ref: CHAT-1222-SNR-21
マージ: 承認済み（チャットで）。下の「決定」のマージの条件 (1)〜(5) をすべて満たしたときだけ。1つでも満たさなければマージせずに判断待ちで止まる
貼る時機: いつでも（CHAT-1222-SNR-20 の判断待ちの後。同じセッションの続きでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-snr-postdate の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1222-snr-postdate を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。試しのコードがある work/1222-snr-lastpost は土台にせず、コードも写さない
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
継続期間のランキングの足切り（最終ポストが1年以内）に使う、最新のポストの日時を、1/1 の月次から集める。あわせて `scripts/fetch_x_metrics.py` の既知の細かい点2つを直す。
決定（2026-12-22、平野さん。CHAT-1222-SNR-20 の判断待ちへの回答）

* 最新のポストの日時は B-1（`users/by` の `user.fields` に `most_recent_tweet_id` を足し、ID から日時を求める）で取る
* シートには日時だけを持ち、ID は持たない。列は【5】X数値の最新と前回、【6】X数値の履歴に足す
* 最新のポストの ID が返らない人は、継続期間のランキングに載せない
* メディアの数・割合は1月のページに載せない（値は持ち続ける）
* 実装は2本に分ける。この指示は月次の取得、次の指示で /pro/sns/ のページを未公開で作る
* 既知の細かい点2つ（#792 の CHAT-1222-SNR-17 のコメント）もこの指示で直す
* マージの条件: (1) テストがすべて通る (2) 作業ブランチの dry-run が成功し、対象が 800〜900人、消す予定が 0人 (3) 1人だけの試し（有料、約 $0.01）で最新のポストの日時を読める (4) この差分によるページの生成物の差が 0 (5) 2027-01-01 02:00 JST の月次より前にマージが済む

前提（チャット側。平野さんの決定ではない）

* 使用量の平野さんの申告値: Developer Console の 2026-12-22 の「Post」の費用は $0.01（表示は1セント単位）。B-2 の2回分（$0.005 × 2）と合う。B-1 に追加の費用がかからないことの確定は、1/1 の月次の後に平野さんに画面を見てもらう（カレンダーに登録済み）
* 続きの指示の本数への回答: SNR-08 から数えて7本目だが、論点が別（取り方の調べ → 実装）なので進め方は変えない
* コードの今の形（チャット側が 2026-12-22 に cloudflare の `scripts/fetch_x_metrics.py` を読んだもの）:
   * `check_history()` は【6】の見出しが `HISTORY_HEADER` と違うと止める。`write_history()` は既存の【6】に行を足すだけで、見出しは書き直さない。だから `HISTORY_HEADER` に列を足すだけだと、今の見出しの【6】で dry-run も 1/1 の月次も止まる。見出しの移行が要る
   * `sync()` は【5】の見出しが `HEADER` と違うと止める。`HEADER` に列を足すと、マージから 1/1 の書く実行までの間、本人から削除を求められたときの手順（24時間以内）が使えなくなる
   * `previous_rows()` は `HEADER` と前の見出し2つだけを前回として読む。今の見出しを足さないと、1/1 の「前回」が全員空になる
* チャット側の案（実物に合わせて変えてよい）:
   * 列は【6】では末尾に足し、今ある行のその欄は空のままにする。【6】の見出しは、書く実行（月次・sync）のときに、今の見出し（列を足す前の形）とちょうど同じなら足りない見出しのセルだけを書いて移行する。それ以外の違いは今までどおり止める。dry-run は今の見出しでも通し、「書く実行で見出しを移行する」と出す
   * 【5】は今の見出しを前回として読めるようにし、sync も今の見出しで動くようにする（削除の手順を途切れさせないため）
   * 前の見出しを受け入れる分岐は暫定とする。外すトリガは「1/1 の月次の書く実行が成功し、【5】【6】の見出しが新しい形になったこと」。コメントに1行で残し、#792 のコメントにも書く
   * 日時は日本時間の `YYYY-MM-DD HH:MM:SS` の文字（RAW で書く）。ID が無い・数字の形でない・求めた日時が今より後・Snowflake より前の ID のときは空にする（止めない）。ID から求める式は SNR-20 のログの経過「2.」「3.」のもの。X の文書に式が無く、1件の照合だけで確かめたことをコメントに書く
   * 取った ID・日時は出力に出さない。`--limit` の出力には「最新のポストの日時を読めた人 n/m人」の数だけを足す。書く実行でも、日時の入った人数だけを出す
* 既知の細かい点の直し方の案: (a) `check_dates` で、今日（日本時間）より後の取得日があれば、書く前に止める（出すのは件数と「今日より後の日付」だけ） (b) sync の「履歴に写さない人」の内訳は、コードが決めた状態の語はそのまま、ほかは `value_shape` の形だけを出す

手順

1. SNR-20 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1222-SNR-21` を足す。#792 の state と着手中のコメントを確かめ、着手のコメントを書く。上の「コードの今の形」を実物で確かめ、食い違えば止まる
2. 列の追加・見出しの移行・既知の細かい点2つの直しと、テストを書く。テストには次の場面を入れ、確かめる対象を外すと落ちることも確かめる
   * 今の見出しの【5】【6】から、書く実行・sync・dry-run が通る。【6】の今ある行の値と数が変わらない。移行の後の2回目の実行も通る
   * 今の見出しでも新しい見出しでもない【6】では、今までどおり書く前に止まる
   * ID が無い・形が崩れた・未来になる ID で空になり、ほかの値は書かれる
   * 今日より後の取得日で止まる。状態の欄に名前や数が入った行で、その値が出力に出ない
3. docs/notes/sns-book.md「X の数値」を直し（列・見出しの移行・日時の求め方。直した既知の細かい点の記述は消す）、差分を自己レビューさせる（docs/notes/self-review.md）
4. 作業ブランチの ref で `update-sns-book.yml` を mode `metrics` で手動実行する。順に、dry_run 真 → sync 真・dry_run 真 → limit 1・dry_run 偽（1人だけの試し。1回だけ）。スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する
5. マージの条件を1つずつ確かめてログに書き、すべて満たせばマージする。マージの後に cloudflare の ref で dry_run 真を1回流し、成功を確かめる。docs/decisions/sns.md に決定を記録し、#792 にコメントする（issue は閉じない）

止まる条件

* 「コードの今の形」が実物と食い違う、#792 が閉じている、または他のセッションの着手中のコメントがある
* 未マージの work/ ブランチが `scripts/fetch_x_metrics.py` の同じ関数を変えている（試しだけの work/1222-snr-lastpost・work/1221-snr-agg は除く。同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件 (1)〜(5) のどれかを満たさない（マージせずに止まる）
* 1人だけの試しの見込みの費用が $0.02 を超える、または2人以上を呼ぶ道筋に入る（呼ぶ前に止まる）
* 認証・クレジット・レート制限・アプリの停止のエラーが出た（別の手段を試さずに止まる）
* 【5】【6】に書く実行（全員の取得、sync の dry_run 偽）が要ると分かった（この指示では流さない。理由を書いて止まる）
* 新しい依存・`WRITABLE` の追加・ワークフローの変更が要ると分かった
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（取った ID・日時・X の数値は書かない）
* 1/1 の月次で確かめること（見出しの移行・日時の入った人数・前回の列）を、報告に箇条書きで書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-21.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 1. 着手前の確認

- Chat-Ref の重複: `git log --all --grep=CHAT-1222-SNR-21` は0件、ログのファイルも無い
- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 作業ブランチ: work/1222-snr-postdate はローカル・リモートとも無かったので `git checkout -b work/1222-snr-postdate origin/cloudflare`（b30219c908）。work/1222-snr-lastpost は土台にせず、コードも写していない
- #792: open。最後のコメントは CHAT-1222-SNR-20 の判断待ち（7934857002）で、他のセッションの着手中は無い。着手のコメント 7935907564
- 未マージの work/ ブランチで `scripts/fetch_x_metrics.py` を変えているのは、試しだけの work/1221-snr-agg・work/1222-snr-lastpost の2本だけ（`git diff --name-only origin/cloudflare...<branch> -- scripts/fetch_x_metrics.py` で全 `origin/work/*` を見た）
- SNR-20 のログの状態に ` / 続き: CHAT-1222-SNR-21` を足した（bb908015ed。「指示」欄は変わっていない）
- 続きの指示の本数: SNR-08 から7本目（指示文の前提のとおり。報告の「未確認の項目」に書いた）
- 「コードの今の形」を cloudflare の b30219c908 で確かめた。3点とも実物と一致した
  - `check_history()` は見出しが `HISTORY_HEADER` でないと止める。`write_history()` は表が空のときだけ見出しを書き、それ以外は消す・足すだけ
  - `sync()` は【5】の見出しが `HEADER` でないと止める
  - `previous_rows()` は `HEADER`・`HEADER_20261221_ID`・`HEADER_20261221` だけを読む

### 2. 実装（25255cc8ff・6fc394fb57。scripts/fetch_x_metrics.py と検査）

- 列: `VALUES` の末尾に「最新のポストの日時」を足した。【5】は「最新」の組の末尾と「前回」の組の末尾（文・印の前）、【6】は末尾（`HISTORY_VALUES` から）。`USER_FIELDS` に `most_recent_tweet_id` を足した（展開は頼まない）
- 日時: `post_time()`。ID（文字の数字だけ）を22ビット右に寄せ、起点 1288834974657 ミリ秒を足して、日本時間の `YYYY-MM-DD HH:MM:SS` にする。次のときは空にし、止めずにほかの値を書く
  - ID が無い・文字でない
  - 数字の形でない
  - `1 << 35` 未満（Snowflake より前の連番の ID。約300億まで）
  - 求めた時刻が今より後
  - コメントに「X の文書に式は無く、1件の照合だけ」と `簡略化:` の行を残した
- 【5】の移行: 列を足す前の見出しを `HEADER_BEFORE_LAST_POST`（`HEADER` から足した2列を除いたもの。cloudflare の `HEADER` と同じことを確かめた）とした
  - `previous_rows()` はこの見出しの行も前回として読む（1/1 の「前回」が空にならない）
  - `sync()` もこの見出しを受け、行を名前で `HEADER` の並びにそろえる。消す行があって【5】を書き直すときは `HEADER` で書く
- 【6】の移行: 列を足す前の見出し `HISTORY_HEADER_BEFORE_LAST_POST`（`HISTORY_HEADER[:-1]`）を `check_history()` が受ける
  - `write_history()` は読み直しの確かめ（`table_mismatches`）の後に、足りない見出しのセル（1行目の10列目）だけを `sheets_write.update_cells` で書く。今ある行は書き換えない
  - dry-run・limit は書かず、【6】の行に「（見出しは最新のポストの日時の列を足す前の形。書く実行で見出しを移行する）」と出す
  - 前の見出しを受ける分岐は暫定。外すトリガは「2027-01-01 の月次の書く実行が成功し、【5】【6】の見出しが新しい形になったこと」で、コメントに残した
- 出力: 書く実行は「最新のポストの日時の入った人: n/m人」（値を書く状態の人のうち）を出す。limit は「読めた人(取得済みのうち)」の行に「最新のポストの日時 n/m人」が足される（`EXTRA_VALUES`）。ID・日時は出さない
- 既知の細かい点（#792 の CHAT-1222-SNR-17 のコメント）
  - (a) `check_dates()` で、今日（日本時間、`jst_today()`）より後の取得日があれば、行数だけを出して止める（【6】は X API を呼ぶ前、【5】は sync の書く前）
  - (b) sync の「履歴に写さない人」の内訳は `state_label()`: コードが書く状態の語（`STATES` と「取得できない(型)」）はそのまま、ほかは `value_shape` の形だけ
- 新しい依存・`WRITABLE` の追加・ワークフローの変更は無い（【6】は前から `WRITABLE`）

### 3. 検査

- 既存の検査で期待値を変えたもの（列が1つ増えた分だけ。通すための書き換えではない）
  - 見出し・URL の `user.fields`・`EXTRA_VALUES` の並び
  - 値の組の長さ（`values[4:7]`、末尾の空）
  - 【6】の表の今ある行を見出しの長さまで空で埋めた形（`pad6`。`update_history` の返す表の形で、シートには書かない）
  - HistoryTest に `jst_today` を 2027-12-31 にする setUp を足した（2027 年の取得日を使う検査が、新しい「今日より後」で止まらないため）
- 足した検査（PostTimeTest・HeaderMigrationTest・FutureDateAndStateTest）。【5】【6】は手元の表（FakeBook）で持ち、本物の `write_history`・`table_mismatches` を通す
  - 今の見出しの【5】【6】から、dry-run が通り何も書かない。書く実行が通る（【6】は見出しのセルだけ足し、今ある3行の値と数は同じ。【5】の前回に前の最新が入る）。2月の2回目も通り、見出しを書き直さない（見出しのセルを書いたのは1回）。1月の日時が前回に移る
  - sync の dry-run・書く実行が今の見出しで通る（並びをそろえ、【5】は `HEADER` で書く）
  - 今の見出しでも新しい見出しでもない【6】（1列欠け・逆順・1列多い）は、X API を呼ぶ前に止まり、何も書かない。違う見出しの【5】で sync が止まる
  - ID が無い・形が崩れた（文字でない・空白・20桁・数の型）・未来・Snowflake より前で空になり、ほかの値は書かれる
  - 今日より後の取得日で止まる（【6】は呼ぶ前、【5】は sync の書く前）
  - 状態の欄に名前・数が入った行で、その値が出力に出ない（形の「文」「数」だけ）
- 結果
  - `python3 -m unittest scripts/tests/test_fetch_x_metrics.py`: 139件 OK
  - `python3 -m unittest discover -s scripts/tests`: 3788件 OK（skipped=1）
  - `node --test scripts/tests/js/*.test.js`: pass 375・fail 0
- 修正前のコード（cloudflare の fetch_x_metrics.py）では、検査が読み込みの段階で落ちる（`HEADER_BEFORE_LAST_POST` が無い）
- 確かめる対象を外すと落ちるか（scratchpad の写しで1つずつ外して回し、最後に元に戻したことを `cmp` で確かめた）: 14通りすべて落ちた
  - 見出しのセルを書かない
  - 【6】・【5】（前回）・sync で前の見出しを受けない
  - sync で並びをそろえない
  - 未来の ID・Snowflake より前の ID・文字でない ID の確かめを外す
  - 未来の取得日の確かめを外す
  - 状態の欄をそのまま出す
  - 日時の人数を出さない
  - ID を頼まない・読まない
  - dry-run に移行を出さない
  - 1回目は「sync で並びをそろえない」「文字でない ID」の2つが通った。検査の【5】の前回に値を入れ、数の型の ID を足して落ちるようにした

### 4. docs/notes/sns-book.md「X の数値」（e59aa3f328・c782ce685a・1975987a9f）

- 列（8つの値・【6】の7つの値）、「最新のポストの日時」の項（求め方・空にする場合・費用・式が崩れたときの次の一手）、見出しの移行と暫定の分岐を外すトリガ、今日より後の取得日で止めること、sync の内訳の形、`limit` の出力を書いた
- 「タブ」の節の、直した既知の細かい点2つの記述を消した

### 5. 自己レビュー（新しい文脈のサブエージェント、2回）

1回目（`git diff origin/cloudflare...HEAD -- scripts/ docs/notes/`、e59aa3f328）: マージを止める挙動の指摘は無し。レビュー側でも 139件・3788件 OK と、変異 12件が落ちることを確かめた。

| 指摘 | 扱い |
|---|---|
| 月次の書く実行は【5】の取得日を確かめないので、手で入れた未来の取得日は「前回の取得日」へ移る（build_rows） | 意図どおり（指示の (a) と元の既知の点は sync と【6】への影響だけ。記録だけ） |
| `sheets_write.update_cells` の docstring が「予定表の【3】だけ」のまま（前から【2】にも使う。今回【6】の見出しにも使う） | 見送り（差分の外の既存の記述。報告の「判断が必要なこと」に書いた） |
| 提案1: Snowflake の式に `簡略化:` の印 | 直した（6fc394fb57） |
| 提案2: sync の並べ直しでセルごとに dict を作る | 意図どおり（857行×30列で十分速い。変更行を増やさない） |
| 提案3: 検査のコメントが実際の ID を照らしたと読める | 直した（6fc394fb57） |
| 提案4: `write_notice` の日付も `jst_today()` に | 見送り（変更行を増やさない） |
| 提案5: 「本人から削除を求められたら」に今日より後の取得日を足す | 直した（c782ce685a） |

2回目（6fc394fb57 だけ）: 2つの提案を満たし、挙動の変化は無い。

| 指摘 | 扱い |
|---|---|
| `簡略化:` の「次の一手」に、`tweet.fields=created_at` も要ることと、`MAX_COST` を超えるので上限と見積もりの直しも要ることが足りない | docs に書いた（1975987a9f。docs/notes/sns-book.md「最新のポストの日時」）。2回目のレビューの後にコードを直すとマージできなくなるので、コードのコメントは変えていない |

### 6. 手動実行（作業ブランチ）

- 起動の前に、進行中・待ちの実行は 47899610594（「候補の調べもの」、待ちのまま）だけだった（毎回見た）
- 50966415305（mode metrics・dry_run 真、e59aa3f328）: success。結果は次のとおり
  - トークンは空、X API 0回、シートに書かない
  - 対象 857人、ランキングに載せない 0人、呼ぶ ID 857件、リクエスト 9回・$8.57
  - 【5】の前回の値のある人 857人（今の見出しを前回として読めた）
  - 【6】853行・853人に「書く実行で見出しを移行する」が出た。対象にいない人（消す人）0人
- 50966542670（sync 真・dry_run 真、e59aa3f328）: success。結果は次のとおり
  - 今の見出しの【5】で動いた
  - 【5】から消す行 0行、履歴に写さない人 4人（非公開 4）
  - 【6】: 足す 0人・置き換え 853人・消す 0行(0人) → 853行。シートに書かない
- 50967639386（limit 1・dry_run 偽、1975987a9f。1回だけ）: success
  - 見込み $0.01（1人 × $0.010、上限 $0.02 の内）。呼ぶ ID 1件、返ったユーザー 1人・errors 0件・状態「取得済み」1
  - ユーザーの項目に `most_recent_tweet_id`
  - 「読めた人(取得済みのうち): …・最新のポストの日時 1/1人」（日時を読めた）
  - 【5】【6】には書かなかった。ID・日時は出力に無い
- 50966373953（regenerate-page.yml、target_page all・dry_run・compare_ref origin/cloudflare、e59aa3f328）: success。「再生成で変わったファイル（0 件）」
  - 後のコミットはコメントと docs だけ
  - 生成のスクリプトで `fetch_x_metrics` を読むものは無い（`grep -rln fetch_x_metrics scripts` は本体と `lib/sns_book.py`・`lib/sheets_write.py` のコメントだけ）

### 7. マージ

- マージの条件（すべて満たした）
  1. テスト 3788件 OK（skipped=1）・node 375 pass。変異 14通りすべて落ちる（経過「3.」）
  2. 作業ブランチの dry-run 2本が success。対象 857人（800〜900人の内）、消す予定 0人（50966415305・50966542670）
  3. 1人だけの試しで「最新のポストの日時 1/1人」（50967639386）
  4. 生成物の差 0件（50966373953）
  5. マージは 2026-12-22 04:0x UTC で、2027-01-01 02:00 JST より前
- 公開対象の検査: 50967880771（823fa98a7f）success
  - その後に cloudflare が docs だけ進んだ（36b931982f、私の変更したファイルと重ならない）ので `git merge --no-edit origin/cloudflare` で取り込んだ
  - 取り込んだ HEAD fa8bf19043 で検査をやり直し、50968163122 が success。fetch_x_metrics の検査 139件 OK
- 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真なのを確かめ、`git push origin work/1222-snr-postdate:cloudflare`（36b931982f..fa8bf19043）
- マージの後: cloudflare の ref で mode metrics・dry_run 真（50968423967、fa8bf19043）が success。対象 857人、【5】の前回の値のある人 857人、【6】853行・853人（書く実行で見出しを移行する）、消す人 0人、X API 0回
- #792 にコメントした（7936508497。issue は閉じていない）

## 報告

- 状態: 完了
- ブランチ: work/1222-snr-postdate
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1222-SNR-21.md
- 比較URL: https://github.com/retroeater/mj/compare/b30219c908...fa8bf19043
- 確認用URL: なし（ページは変えていない。生成物の差 0件）
- マージ: 済み（cloudflare に fa8bf19043）。マージ後の cloudflare の dry-run 50968423967 は success
- issue: #792（コメント 7936508497。閉じていない）
- 判断が必要なこと:
  - `scripts/lib/sheets_write.py` の `update_cells` の docstring が「予定表の【3】の予定IDの記入だけに使う」のまま。前から【2】の書き換えに使い、今回【6】の見出しにも使う。直すか（自己レビューの指摘。差分の外なので直していない）
- 未確認の項目:
  - 1/1 の月次（2027-01-01 02:00 JST）で確かめること:
    - 見出しの移行: 【6】の見出しが10列（末尾に「最新のポストの日時」）になり、今ある 853行は変わらない。【5】の見出しが新しい形（30列）になる
    - 日時の入った人数: 実行のログの「最新のポストの日時の入った人: n/m人」
    - 前回の列: 【5】の「前回の取得日」〜「前回のメディア数」に 2026-12-21 の値が入る（「前回の最新のポストの日時」は空でよい）
    - B-1 に追加の費用が無いか: Developer Console の 1/1 の「Post」の費用（平野さんが見る。カレンダーに登録済み）
    - 1/1 の月次が成功したら、前の見出しを受ける暫定の分岐（`HEADER_BEFORE_LAST_POST`・`HISTORY_HEADER_BEFORE_LAST_POST`）を外す指示が要る
  - 続きの指示の本数: SNR-08 から7本目（docs/notes/branch-operations.md「続きの指示の本数」。前提で回答済み）
  - 1人の試しの実額（見込み $0.01）は Developer Console でしか見られない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fa8bf190）: https://github.com/retroeater/mj-logs/tree/main/guide/fa8bf190

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

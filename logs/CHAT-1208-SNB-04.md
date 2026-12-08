# CHAT-1208-SNB-04

- 着手日時: 2026-12-08
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: 0695c0865c

## 指示

【Claude作成】Claude Code 向け指示：R_候補 で「採用」にした種別 G の候補を、毎朝の SNS ブックの更新で【2】の空欄にだけ写す Chat-Ref: CHAT-1208-SNB-04 マージ: 承認済み（チャットで。条件つき: 下の「止まる条件」のマージの4条件をすべて満たすときだけ。1つでも外れたらマージせずに止まる） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-snb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 未マージの作業ブランチを続けるときの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#724 の続き。SNS ブックの空欄の調べもの（種別 G）で、平野さんが R_候補 の「候補」タブで「採用」にした行の ID を、平野さんの転記の手間なく【2】に入れる。毎朝の SNS ブックの更新（`update-sns-book.yml` / `scripts/update_sns_book.py`）の中で、【2】の該当の列が空欄のときだけ写す。
決定（2026-12-08、平野さん）

* 見直しは、種別 G の照合済み（約159行）を先に行う。未照合は後回し
* 「採用」の行を【2】に写す仕組みを作る。写すのは毎朝の SNS ブックの更新（04:10 JST）の最初（【3】を作る前）で、平野さんの手動の操作は要らない形にする
* 写すのは【2】の該当の列が空欄のときだけ。入力済みの値（「-」を含む）は上書きしない
* マージは条件つきで承認する（下の4条件をすべて満たすとき）
* 試しで今月 $80 に上げたワークスペース ryoei-pro-oneoff の月の上限は、平野さんが $30 に戻す（この指示の作業ではない）

前提（チャット側。平野さんの決定ではない）

* 今の決まり: 【2】は「機械が書くのはシート・名前・名前かな・状態だけで、ほかの列はすべて平野さんの入力」（docs/notes/sns-book.md「タブ」）。この指示でその決まりを「採用した候補を空欄にだけ写すことを除き」に変える。docs/notes/sns-book.md・docs/notes/research-candidates.md の該当の節と docs/decisions を合わせて直す
* 【2】の書き込みは `run_update()` の中で `sb.merge_ids()` → `sb.check_inputs_kept()`（名前ごとの入力が1つも変わらず欠けていないことの確かめ）→ `write_checked()` の順（cloudflare の `scripts/update_sns_book.py` の `run_update()` で確かめた）。写しを入れると `check_inputs_kept()` が止めるはずなので、「写す予定の（名前, SNS 列）の空欄→値だけを許す」形に直す必要がある（要確認。確かめの強さは落とさない）
* 候補タブの G の行の「対象キー」は「名前 SNS」（`research_candidates.sns_key()`）。写す値は「候補」の列の ID（形は要確認。【2】に平野さんが手で入れている形〈X のハンドルなど〉とそろえる。そろえられない形の行は写さず、出力に数を出す）
* R_候補 の読み方・ID は `scripts/lib/candidates_book.py`（ID はログ・指示文に書かない）。update-sns-book のジョブが R_候補 を読めるか（サービスアカウントの共有、docs/notes/sheets-reader.md）は要確認。読めない場合は止まる
* 同じ（名前, SNS）に「採用」の行が複数あり ID が違うとき、【2】の名前が一意に引けないとき、状態が「一覧に無い」の行は写さず、出力に名前を出さずに数を出す
* 写した行は翌朝の同じ更新で【3】の画像も取る（X は X API 1回まで、既存の `API_CALL_LIMIT` の内）。写した件数と、写さなかった理由ごとの件数を実行サマリに出す
* 平野さんは今日、試しで採用した4件を【2】に手で入れた（SNB-03 で確かめ済み）。その4件は入力済みなので写らない

手順

1. 同じ目的の issue（#724 で足りるはず）と、未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が `scripts/update_sns_book.py`・`scripts/lib/sns_book.py`・`update-sns-book.yml` を変えていないかを確かめる。#724 に着手中のコメントを書く
2. 写しを実装し、検査を `scripts/tests/` に足す（入力済みのセル〈「-」を含む〉を上書きしない・「採用」以外を写さない・ID の違う重複を写さない・`check_inputs_kept()` が写し以外の変化を今までどおり止める）。docs と決定を合わせる。新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は2回まで）
3. 作業ブランチで `update-sns-book.yml` を mode update・dry_run のまま手動実行し、写す予定の件数を確かめる（ワークフローを変えたら、その手動実行も兼ねる）。マージの4条件がそろえばマージする

止まる条件

* マージの4条件（1つでも外れたらマージせずに止まり、外れた条件を報告に書く）:
   1. `python3 -m unittest discover -s scripts/tests` がすべて通る
   2. 2回目までのレビューで、直していない指摘が残らない
   3. dry-run の写す予定の件数が、R_候補 の種別 G・状態「採用」の行のうち【2】の該当の列が空欄で、写す条件（上の前提）に合うものの数と一致する（別に数えて比べ、両方の数をログに書く）
   4. 写す予定に、入力済みのセルへの書き込みが0件
* update-sns-book のジョブから R_候補 を読めない
* 前提の関数（`run_update()`・`check_inputs_kept()`・`sns_key()`）・決まりが実物と食い違う
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* SNS ブックの【2】【3】、R_候補 への本番の書き込みが、この指示の実行（dry-run）で起きた

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には次を数で書く（名前・アカウントはログに書かない）: 「採用」の行の数、写す予定の数、写さない理由ごとの数、マージの4条件のそれぞれの結果
* 決定を docs/decisions/ の分野のファイルに足す
* マージは冒頭の「マージ:」の行のとおり。マージ後の最初の本番の写しは翌朝 04:10 JST の更新で、この指示では待たない（「未確認の項目」に書く）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-08）

- Chat-Ref の重複: CHAT-1208-SNB-04 のコミット・ログは無かった。SNB は4本目（最初の指示ではない）
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。0.: ログの「指示」欄の末尾は指示文の最後の行と一致
- issue #724 は open。他セッションの着手中コメントは無い（最後のコメントは SNB-03 の完了）
- 続きの指示の本数: SNB-01 → 02 → 03 → 04 で4本目（`docs/notes/branch-operations.md`「続きの指示の本数」により「判断が必要なこと」に書く）
- 0章ゲート: CLAUDE.md 21,655 B・handover.md 22,478 B（警告域 25,600 B より下）。作業ブランチ work/1208-snb は `origin/cloudflare`（0695c0865c）に早送りした（前の作業はすべてマージ済み）
- 同じ目的の issue: #724 だけ（「採用 SNS ブック」で検索）
- 未マージの work/ ブランチ: 触るファイル（`update_sns_book.py`・`lib/sns_book.py`・`update-sns-book.yml`・`lib/candidates_book.py`・`test_sns_book.py`・docs/notes/sns-book.md・research-candidates.md）を変えているのは `work/1115-rsc-autowrite` の `scripts/lib/candidates_book.py` だけ（末尾に `STATE_ADOPTED = "採用"` を足す）。
  同じ節を変えないため、この指示では `candidates_book.py` に定数を足さず、`update_sns_book.py` に「採用」の値を置く（1115 がマージされたら片方にまとめられる）
- 前提の確かめ: `run_update()` は `merge_ids()` → `check_inputs_kept()` → `write_checked()` の順で、前提どおり。`research_candidates.sns_key()` は「名前 SNS」。【2】の決まり（機械が書くのはシート・名前・名前かな・状態）は `sb.IDS_MACHINE` と docs/notes/sns-book.md のとおり
- R_候補 を読めるか: update-sns-book の認証は `LIVE_SHEETS_SA_KEY`（live-channel-writer、ADC）で、docs/notes/research-candidates.md の表では R_候補 の編集者。作業ブランチの dry-run で実際に読めるかを確かめる

### 実装（aa138134fa）

| 箇所 | 中身 |
|---|---|
| `scripts/update_sns_book.py` `adopted_ids()` | R_候補 の「候補」タブの全行から、種別 G・状態「採用」の行を（名前, SNS）ごとに集める（対象キーを最後の空白で分ける。名前に空白がある人も読める）。ID の形が【2】と違う組・ID の違う「採用」が複数ある組は写さない。見出しが足りなければ止める |
| `scripts/update_sns_book.py` `run_update()` | `merge_ids()` の後、`check_inputs_kept()` の前に、候補タブを読んで `fill_adopted()` で写す（【3】を作る前）。採用の行の数・組の数・写す数（SNS ごと）・写さない理由ごとの数と、表どうしの差（空欄から値・入力済みの変化）を出力する。名前は出さない |
| `scripts/lib/sns_book.py` `fill_adopted()` | 【2】のその人のその SNS の列が空欄のときだけ写す。入力済み（同じ ID／別の値・「-」）・名前が無い・「一覧に無い」・列が無いは写さず理由ごとに数える |
| `scripts/lib/sns_book.py` `check_inputs_kept()` | 引数 `filled`（写した（名前, 列））を足した。書く前に空欄だった `filled` のセルだけ値が増えてよく、ほかの増減・変化は今までどおり止める。新しい人の行に写し以外の入力があっても止める（前は見ていなかった） |
| `scripts/lib/sns_book.py` `ID_FORMS`・`input_changes()` | 【2】の ID の形（X・note・YouTube）。`research_candidates.py` の G の3つの正規表現をここから取る（値は同じ）。`input_changes()` は書く前と書く予定の【2】の入力のセルの差を数える（写した数と別の方法で数える） |
| 「採用」の値 | `update_sns_book.ADOPTED`。`work/1115-rsc-autowrite` が `candidates_book.py` の末尾に `STATE_ADOPTED` を足すので、同じ節を変えないため `candidates_book.py` には足さなかった |

- 検査（`scripts/tests/test_sns_book.py`）: 採用・種別 G だけを読む／形と ID の違う重複を写さない／見出しが足りなければ止める／入力済み（「-」・別の値・同じ ID）・名前が無い・一覧に無い・列が無いを写さない／`check_inputs_kept()` が写し以外の増加・入力済みのセルの変化・入力の消失・新しい人の入力を止める／`run_update()` が dry-run で書かず、書くときは空欄にだけ写す。
  直す前の版（`origin/cloudflare` の3ファイル）で回すと ERROR 6・FAIL 1、直した版で全件 OK
- 文書: docs/notes/sns-book.md（【2】の決まりの例外と、毎日の更新の2）、docs/notes/research-candidates.md（G の照合の節）

### 作業ブランチの dry-run（run 48004759349、success、mode update・dry_run）

- R_候補 を読めた（live-channel-writer）
- 出力: 採用した種別 G 5行・4組。写す予定 0件（X 0・note 0・YouTube 0）。写さない: 入力済み(同じ ID) 4件。表どうしの差: 空欄から値 0・入力済みの変化 0
- 別に数えた数: SNB-03 の手順1で、採用の5行（4組）は平野さんが【2】に同じ ID を入れ済みと確かめた（X は実行サマリの人と ID、note・YouTube は状態ごとの数の差）。写す条件に合う（【2】が空欄の）組は 0件で、写す予定 0件と一致。表どうしの差も 0
- 【2】【3】・R_候補 への書き込み: 無し（出力の最後が「dry-run のため書きません」。X API も呼ばない〈「呼ぶ予定」1件〉）

### レビュー（新しい文脈のサブエージェント）

1回目（対象 aa138134fa の差分。観点: 入力済みの上書き・確かめが写し以外の変化を見逃す経路・名前の空白・数値の値・大文字小文字・見出しの並び・dry-run・research_candidates の挙動・テスト・docs）:

| # | 重さ | 指摘 | 対応 |
|---|---|---|---|
| 1 | 要修正 | `check_inputs_kept()` で、入力の無い名前が書く予定の表から消えても止まらなくなった（前は止めていた） | 直した（768fcd8b1a。名前が消えたら止める。検査1件） |
| 2 | 任意 | 「列が無い」の理由は `run_update()` から出ない（X・note・YouTube の列は必ずあり、ほかの SNS は形で先に外れる）のに docs に挙げている | docs から外した（コードは `fill_adopted()` を直接呼ぶときの守りとして残す） |
| 3 | 任意 | 「採用」は `candidates_book.py` の `STATE_REJECTED` と並べるのが自然 | `work/1115-rsc-autowrite` が同じ所に `STATE_ADOPTED` を足すため置けない。`簡略化:` に上限と次の一手（その作業のマージ後に `cb.STATE_ADOPTED` に替える）を書いた |
| 4 | 任意 | ID を大文字小文字を区別して比べる（X は区別しない。写さない側に倒れる） | `簡略化:` に上限と次の一手を書いた |
| 5 | 任意 | R_候補 が読めないと【2】【3】の更新ごと止まる | 直した（読めない日は写さずに【2】【3】を進め、終了コード1。X API が止まったときと同じ扱い。検査1件） |

- 参考（指摘ではない）: 別々の人に同じ ID の「採用」があると両方に写る（決まりに無い）。写す前に平野さんが採用を見るので、この指示では足さない
- 検査: 直す前の版（aa138134fa）で新しい2件は FAIL 1・ERROR 1、直した版で全件 OK
- 直した版の dry-run（run 48005436344、success、HEAD 768fcd8b1a）: 出力は1回目と同じ（採用 5行・4組、写す予定 0件、入力済み(同じ ID) 4件、表どうしの差 0・0）

2回目（対象 768fcd8b1a の差分。観点: 1回目の直しが正しいか・(1) が前の強さに戻ったか・(5) の例外の範囲と終了コードの影響・コメントの形・検査が直す前に落ちるか）: 要修正なし、任意3件。

| # | 重さ | 指摘 | 対応 |
|---|---|---|---|
| 1 | 任意 | R_候補 が読めない日の終了コード1でジョブ regenerate が飛ばされ、その日に変わった【3】の値がページに出ないまま残る（翌日は前の値が新しいので拾われない） | 直した（473fb4e7fb。警告を出して終了コードは変えない。docs も合わせた） |
| 2 | 任意 | 例外のメッセージが空だと終了コード0に戻る | 1 の直しで終了コードに使わなくなった。警告の文は `str(e) or type(e).__name__` |
| 3 | 任意 | シートから数値で来た値で `fullmatch` が TypeError | 起きない（`adopted_ids()` は行を `sb.pad()` に通し、値はすべて `sb.text()` で文字列になる）。検査を1件足して確かめた（数値の note ID は読めて、数値のキーは形で外れる） |

- 2回目の後の直し（473fb4e7fb）は、往復の上限（2回）のためレビューに出していない。変えたのは例外の扱いの1か所・docs の1文・検査2件
- サブエージェントは 2回目で、(1) の確かめが前の版と同じ強さで、ほかに緩んだ所が無いこと、(5) の例外の範囲（`SheetsWriteError`・requests の例外〈`OSError` の子〉・`SnsBookError`）が足りていること、新しい検査が直す前の版で落ちることを確かめた

### マージの前の確かめ

- `origin/cloudflare` を取り込んだ（ea58b17b5c、衝突なし）。取り込んだ後も `python3 -m unittest discover -s scripts/tests` は全件 OK
- 未マージの work/ ブランチ: 触ったファイルを変えているのは `work/1115-rsc-autowrite`（`candidates_book.py`・`research_candidates.py`）。`git merge-tree` で試すと、`research_candidates.py` の衝突は SNB-01 からある import の行の1か所だけで、この指示の3行（`sb.ID_FORMS`）は自動で合わさる。`candidates_book.py` は変えていない
- 作業ブランチの dry-run（run 48006053282、success、HEAD ea58b17b5c）: 採用 5行・4組、写す予定 0件、入力済み(同じ ID) 4件、表どうしの差 0・0、書き込みなし

| マージの条件 | 結果 |
|---|---|
| 1. テストがすべて通る | 満たす（2,836件 OK） |
| 2. 2回目までのレビューで直していない指摘が残らない | 満たす（1回目5件・2回目3件とも直した。2回目の3は起きないことを検査で確かめた） |
| 3. dry-run の写す予定の数と、別に数えた数が一致 | 満たす（写す予定 0件。別に数えた数〈SNB-03 で【2】に同じ ID が入っていると確かめた4組を除いた、空欄の採用の組〉0件。表どうしの差の空欄から値も 0） |
| 4. 写す予定に入力済みのセルへの書き込みが0件 | 満たす（入力済みの変化 0。入力済み(同じ ID) 4件は写さない） |

### マージ（560c7e2f89）

- 4条件を満たしたので、再 fetch と `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめて `git push origin work/1208-snb:cloudflare`（003dea977d..560c7e2f89）。変えたのは scripts/ と docs/ だけ（公開のファイル・ワークフローは変えていない）

## 報告

- 状態: 判断待ち
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-SNB-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし（ページ・生成物は変えていない。Actions の dry-run で確かめた）
- マージ: 済（560c7e2f89。実装 aa138134fa・768fcd8b1a・473fb4e7fb）
- issue: #724
- 数（作業ブランチの dry-run、run 48006053282）:

| 項目 | 数 |
|---|---|
| R_候補 の種別 G・状態「採用」の行 | 5行（名前と SNS の組で4件） |
| 【2】に写す予定 | 0件（X 0・note 0・YouTube 0） |
| 写さない: 入力済み(同じ ID) | 4件（平野さんが手で入れた試しの4件） |
| 写さない: ほかの理由（入力済み〈別の値・「-」〉・名前が無い・一覧に無い・ID の形が違う・ID の違う重複） | 各0件 |
| 表どうしの差（空欄から値・入力済みの変化） | 0・0 |

| マージの条件 | 結果 |
|---|---|
| 1. テストがすべて通る | 満たす（2,836件 OK） |
| 2. 2回目までのレビューで直していない指摘が残らない | 満たす（1回目5件・2回目3件。`## 経過`「レビュー」） |
| 3. 写す予定の数と別に数えた数が一致 | 満たす（0件と0件） |
| 4. 入力済みのセルへの書き込みが0件 | 満たす |

- 判断が必要なこと:
  - 続きの指示の本数: この指示は4本目（CHAT-1208-SNB-01 → SNB-02 → SNB-03 → SNB-04）。`docs/notes/branch-operations.md`「続きの指示の本数」により書く
- 未確認の項目:
  - 本番の最初の写しは翌朝 04:10 JST の SNS ブックの更新（毎朝の運行の sns / update）。今の「採用」は4組とも入力済みなので、平野さんが照合済みを見直して「採用」を足すまで写す数は0件のまま。実行サマリの「R_候補 で採用した種別 G」の行で、写した件数と表どうしの差が一致することを見れば済む
  - 空欄に写す経路は、本番の表ではまだ動いていない（dry-run の写す予定が0件のため。検査〈`RunUpdateAdoptedTest`〉で確かめた）。最初に「採用」を足した翌朝の実行サマリで確かめられる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6af21306）: https://github.com/retroeater/mj-logs/tree/main/guide/6af21306

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6af21306/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6af21306/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6af21306/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6af21306/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6af21306/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6af21306/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

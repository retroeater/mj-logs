# CHAT-1214-ITJ-04

- 着手日時: 2026-12-14
- 対象issue: #415
- ブランチ: work/1214-itj-fast
- 着手時HEAD: db5848b700

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の「見つからない名前」の問いが遅くなった件（117ms → 957ms）を、名前の索引を一度だけ作る形に直してマージする（#415、答えは変えない）
Chat-Ref: CHAT-1214-ITJ-04
マージ: 承認済み（チャットで）。ただし「止まる条件」のマージの条件を1つでも満たさなければマージせずに止まる（答えを変えない直しで、平野さんがこの条件でのマージを単独の問いで認めた。#372 の例外）。戻し方: 本番でおかしな答えが出たら、チャット側が docs/notes/branch-operations.md「マージを戻すとき」の手順で、この指示で入れた範囲を戻す指示を出す。報告の「マージ」の項に、入れた範囲（`<前>..<後>`）を書く
貼る時機: いつでも（CHAT-1214-ITJ-03 は完了しマージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1214-itj-fast を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-itj-fast の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1214-itj-fast を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1214-ITJ-03 で入れた字体の比べ直しで、見つからない名前の問いのたびに名前の一覧を作り直し、手元の1問が 117ms から 957ms に遅くなった（#415 のコメント「2回目の自己レビューの提案」の1）。索引を一度だけ作って使い回す形にし、答えを変えずに時間を戻す。あわせて同じコメントの提案5（同じ人の表記が大会どうし・名簿と大会で違う件が0であること）をテストで止める。

### 決定（2026-12-14、平野さん）
- #415 の提案1（索引を一度だけ作る）と提案5（表記違いが0であることをテストで止める）を今直す。提案2・3・4・6 は #415 に記録したままにする（今のデータでは起きないか影響がない）
- この指示のマージは「止まる条件」のマージの条件ですべて確かめられたら行う

### 前提（チャット側。平野さんの決定ではない）
- 今の作り（チャット側が cloudflare db5848b7 で読んだ。着手時に確かめ直し、食い違えば止まる）: `workers/ask/src/query.mjs` の `plainAnywhere()`（105行）が、5大会の名前と名簿をそろえた一覧を呼ばれるたびに作り、`resolveName()` の中（170行）から呼ばれる。ほかの比べ直しの経路（`memberNamed()`・`namesIn()`・`crossName()` など）にも同じ作り直しがあるかは要確認
- 索引を持つ場所（data のオブジェクトに一度だけ作る、モジュールの WeakMap など）は実物に合わせて選んでよい。データが入れ替わったとき（要求ごとに読み直す作りなら、その単位）に古い索引を使わない作りにする
- ITJ-03 の確かめ（mj-logs の logs/CHAT-1214-ITJ-03.md「全面の比べ」）: 名前 2,051個から作った問い 6,248・組 118,712 で、`resolveName()`・`nameCandidates()`・`recordNames()`・`memberMatches()`・`memberNamed()`・`namesIn()`・`crossName()` の答えを変更の前後で比べた（手元で30分あまり）。比べのスクリプトは残っていない見込みなので、同じ形で作り直してよい（後で使えるなら docs/notes/cloud-sessions.md「作業ファイルの置き場所」に置く）
- 1問の時間 117ms・957ms は ITJ-03 の手元の計測（同じ問い・同じ手元の条件で測り直して比べる）
- 書く前にチャット側が見た時点では、`workers/ask/src` を変える未マージの work/ ブランチは無かった

## 手順
1. #415 にこの指示の着手中のコメントを残す（本文・状態・ラベルは変えない）。「前提」の今の作りを確かめ、作り直しが起きている箇所を洗い出してログに書く。変更前に、見つからない名前の問い（字体の違う問い・表のどの字も含まない問い）の1問の時間を測る。
2. 索引を一度だけ作って使い回す形に直す。テストを足す（索引を使い回しても答えが同じ／データが変わったら索引も作り直される／提案5: 実データで同じ人の表記が大会どうし・名簿と大会で違う件が0）。足したテストは、変更前のコードでは落ちることを確かめる（提案5のテストは、今のデータで通ることだけ確かめればよい）。`docs/notes/ask-worker.md` に関係する記述があれば実物に合わせて直す。
3. ITJ-03 と同じ形の全面の比べ（ITJ-03 を入れた後の cloudflare と、この変更の後）と時間の測り直しを行い、CLAUDE.md の自己レビューの後、下の条件を満たせばマージし、`Workers Builds: mj-ask` の check-run を確かめる。#415 に結果（時間の前後と、比べで変わった組の数）をコメントする。

## 止まる条件
- 「前提」の今の作りが実物と違う
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が、この指示で変える関数の同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 直すのに、答えや照合の順を変える必要が出た（変えずに報告する）
- マージの条件（1つでも外れたらマージせずに止まる）:
  - `node --test workers/ask/test/*.test.mjs` と `python3 -m unittest discover -s scripts/tests` がすべて通る
  - 全面の比べで、答えが変わった組が0
  - 見つからない名前の問いの1問の時間が、手順1で測った今の値より下がり、ITJ-03 より前の水準（手元の同じ条件で測った値。117ms 前後）の2倍以内に収まる。収まらなければ、測った値を書いて止まる
  - 差分の範囲が `workers/ask/`・`docs/notes/ask-worker.md`・`docs/decisions/`・`docs/logs/` に収まる
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- マージ後の check-run の失敗は、今回の変更によるものなら止まる。無関係なら原因を報告に書いて残りを進めてよい。`Workers Builds: mj-ask` の結果が15分で出なければ「未確認の項目」に回して完了にする

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（決定は docs/decisions の分野のファイルへ）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-ITJ-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順0・着手前の確認（2026-12-14）

- 「指示」欄の末尾は、指示文の最後の行と一致した。
- 同じ Chat-Ref のコミットは無い。`ITJ` は ITJ-01〜03 と同じチャットの続き。
- #415 は open。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある。
- 作業ブランチ work/1214-itj-fast を origin/cloudflare（db5848b700）から作り、ログを先に push した。
- #415 に着手中のコメントを残した（issuecomment-7690218028）。他のセッションの着手中のコメントは無かった。

### 手順1・前提の確かめと作り直しの箇所

- 前提との食い違いなし。
  - `workers/ask/src/query.mjs` の `plainAnywhere()` は105行にある。
  - `plainAnywhere()` は170行の `matchNames()` から呼ばれる。`resolveName()`・`nameCandidates()` は `matchNames()` を経由して呼ぶ。
- `workers/ask/src` を変える未マージの work/ ブランチは無い（`git branch -r --no-merged origin/cloudflare` の各ブランチ）。
- 見つからない名前の問いのたびに作り直していた箇所:
  1. `plainAnywhere()`（query.mjs）: 5大会ぶん `plainMatch()` を呼ぶ。`plainMatch()` はそのたびに `knownNames()` を作り、全員の名前・読みを `normalize()` し、各人のローマ字も作り直す（`matchKeys()` を通す）。在籍者の名簿 361人も、毎回 `normalize()`・`romajiOrders()` し直す。`resolveName()`・`nameCandidates()`・`recordNames()`・`nameLead()` のたびに呼ばれる。
  2. `inContestsPlain()`（ask.mjs）: `memberMatches()`・`memberNamed()` から、5大会ぶん `plainMatch()` を呼ぶ（1 と同じ作り直し）。
  3. `matchNames()` の比べ直し（狭い字・表全体）: 名前・読みを毎回 `normalize()` し、字体の表でそろえ直す。
  4. `namesIn()` の拾い直し: 索引のキーを毎回 `foldWide()` でそろえ直す（約1ms。1回目のレビューで測った値）。
  5. `memberMatches()` の名簿の一覧: 毎回作る。ITJ-03 より前からある作りで、今回は変えない。
- 1問の時間（変更前）。手元で `ask()` を偽の fetch・FakeD1 で通した。deps は本番（`index.mjs`）と同じく1つを使い回す。初回を除いて15回測った中央値（カッコ内は最小）。問いは「〈名前〉の成績は？」、名前はデータに無いもの。

| 問い | ITJ-03 より前（c08eba6a77） | 今（db5848b700） |
|---|---|---|
| 字体の違う名前（髙を含む）・鳳凰戦 | 23ms（21） | 177ms（171） |
| 字体の違う名前・横断 | 100ms（81） | 944ms（880） |
| 表のどの字も含まない名前・鳳凰戦 | 23ms（21） | 174ms（156） |
| 表のどの字も含まない名前・横断 | 86ms（79） | 929ms（855） |

  - ITJ-03 のレビューの 117ms → 957ms は、横断の値に当たる。

### 手順2・実装（c12fab2032）

- `query.mjs` に、大会のデータごとに一度だけ作る名前の索引を入れた。
  - 置き場所は WeakMap（`nameIndex`）で、キーは大会のデータのオブジェクト。
  - 中身は、名前 → 正規化した名前・読み、その全部の並び、人のローマ字（両方の順）。
  - 本番の deps はモジュールで一度だけ読む。データが入れ替われば別のオブジェクトになるので、索引も作り直す（`linkRomaji()` の `romajiPeers` と同じ考え）。
- `plainMatch()` を索引で見る形にした。
  - 答えは `matchKeys(data, knownNames(data), text, false, same)` が空でないかと同じ。完全一致は部分一致に含まれるので、「別名・ローマ字の2人以上・ローマ字・名前と読みの部分一致」のどれかで当たるかを見ればよい。
- `plainAnywhere()` の名簿の一覧は、名簿のオブジェクトごとに一度だけ作る（`memberIndex`）。
- `matchKeys()` と表全体の比べ直しで、字体の表でそろえた名前・読みを、データと fold ごとに一度だけ作る（`foldedIndex`）。`useVariants()` で表を変えると作り直す。
- 照合の順と答えは変えていない。`ask.mjs` は変えていない（2 は `plainMatch()` を通るので一緒に速くなる。4・5 は今回の条件に収まるので触らない）。
- 足したテスト（`workers/ask/test/variants-index.test.mjs`、3本）:
  1. 索引を使い回しても答えが同じで、名前の一覧は一度だけ読む（players の Proxy で数える）。
  2. データが入れ替われば索引を作り直す。字体の表を変えれば、そろえた形も作り直す（名前の側に髙を置き、表を外したら当たらなくなること）。
  3. 提案5: 5大会の名前と在籍者の名簿に、字体だけ違う表記の名前の組が無い（別名のキーは除く。今のデータで0組。別名だけの組は3つで、決定で残した3行）。
- 変更前のコード（db5848b700 の src）に当てた結果: 1・2本目は落ち、3本目は通った。指示のとおり、3本目は今のデータで通ればよい。
- 2本目の検査を強めた。
  - 初めの形（名前が高・問いが髙）は、表を変えても前のそろえた形を使い続ける誤りを捕まえなかった。名前の側に髙を置く形に直した。
  - `useVariants()` で作り直す行を外した写しに当てると、2本目が落ちることを確かめた。
- `docs/notes/ask-worker.md` の「名前:」の行に、索引で見ることと、3本目のテストのことを足した。
- 1問の時間（変更後、同じ条件）: 字体の違う名前は鳳凰戦 33ms・横断 104ms、表の字を含まない名前は鳳凰戦 31ms・横断 111ms。
  - 今の値より下がり、ITJ-03 より前（23ms・100ms・23ms・86ms）の2倍以内に収まる。
- テスト: `node --test workers/ask/test/*.test.mjs` は355本すべて通過。`python3 -m unittest discover -s scripts/tests` は OK（skipped=1）。`node --test scripts/tests/js/*.test.js` は180 pass。

### 自己レビュー（1回目、新しい文脈のサブエージェント）

渡したもの:

- 指示文の目的と条件
- `git diff origin/cloudflare...HEAD -- . ':!docs/logs'`（c12fab2032 まで）
- CLAUDE.md「コード規約」
- 観点（`plainMatch()` の同値・キャッシュでほかの答えが変わる経路・古くなる経路と TDZ・テストの妥当性・規約）

サブエージェントが確かめたこと:

- テスト: 355本すべて通過した。
- 旧の `query.mjs` と新を同じ入力で比べ、食い違いは0件だった。
  - 入力: 実データから作った 14,049件。空文字・`__proto__`・ローマ字・別名・名簿を含む。
  - 比べた範囲: `plainMatch()` は全件。ほかの関数（`resolveName()` など）は40件ごとに1件を比べた。
  - 比べた場面: 結ぶ前と結んだ後。
- 作り物のデータでも、表を外した後と戻した後で比べ、食い違いは0件だった。
- 変更前のコードと、作り直しの行を外した写しで、テストが落ちることを確かめた。

| 指摘 | 扱い |
|---|---|
| 1. 提案: 索引の前提「データは読み込んだ後に変えない」を、既存のテスト（`page.test.mjs` の 203〜205行）が一度破っている。今は答えに関わらない。照合を呼んだ後にデータを書き換えると、古い索引で答えが変わる（作り物の例で確かめた）。本番の src にはデータを書き換えるコードが無い | 直した（ff733a7f9a）。索引のコメントに「テストでも照合を呼んだ後のデータを書き換えない」を足した |
| 2. 提案: テストの回数の比べ（`=== 1`）が実装の細かいところに寄っている。「2回目からは増えない」だけで足りる | 直した（ff733a7f9a）。直した後も、変更前のコードでは1・2本目が落ち、作り直しの行を外した写しでは2本目が落ちる |
| 3. 提案: `plainAnywhere()` が名簿の索引を、5大会を見る前に作る。名簿の値の形が崩れていると、元では起きない例外が出うる（生成されたデータでは起きない） | 見送り（#415 に移す）。答えに関わらず、比べた後に評価の順を変えると全面の比べのやり直しが要るため |

- 直した後は、コメントとテストだけが変わった（src の差はコメントの行だけ）。全面の比べは、c12fab2032 の src の写しで行う。
- この直しの差分（c12fab2032..ff733a7f9a）だけを、2回目のレビューに渡す。

### 自己レビュー（2回目、1回目の後の差分 c12fab2032..ff733a7f9a だけ）

サブエージェントが確かめたこと:

- `variants-index.test.mjs` は3本、`workers/ask/test` の全体は355本、すべて通った。
- 変更前の src（db5848b700）に当てると、1・2本目が落ち、3本目が通った。
- 索引を毎回作る形に変えた写しに当てると、1・2本目が落ちた。
- コード規約に反する点は無かった。
- サブエージェントは確かめの途中で `git fetch -q origin cloudflare` を1回実行した。origin/cloudflare は db5848b700 のままで、作業ツリーに変わりは無い。

| 指摘 | 扱い |
|---|---|
| 1. 要修正: 1回目の後に足したコメント「テストでも、照合を呼んだ後のデータを書き換えない」が、今のテストに合わない。`page.test.mjs` の203〜207行は、`nameLead()` で索引ができた後にローマ字を書き換え、`resolveName()` を呼ぶ。今は通る。`resolveName()` がローマ字を索引からでなく `romajiKeys()` から直接引くため。ただし書き換えた後の `plainMatch()` は、古いローマ字で答える（サブエージェントが再現した） | 直した（bcf3947e98）。書き換えを、写し直したデータ（`romajiData()` をもう一度呼ぶ）で行う形にした。ほかのテストの書き換えは、照合より前か、写した後のもの（サブエージェントが列挙した）。2回目の後の直しなので、レビューを受けていない |
| 2. 提案: 回数の「ちょうど1回」を外したので、数える仕組みが動かなくなっても（回数が0のまま）テストが通る | 直した（bcf3947e98）。`assert.ok(count > 0)` を1行足した。変更前のコードでは、1・2本目が今までどおり落ちる |

- 直した後: `node --test workers/ask/test/*.test.mjs` は355本すべて通った。
- 2回目の後にコード（テスト）を直したので、docs/notes/self-review.md のとおりマージせずに判断待ちで止まる。2回目の要修正が残ったまま止まる場合（同じ文書の「2回で収まらなければ」）も、マージしない点は同じ。続きの指示で bcf3947e98 の差分だけをレビューできるよう、ここで直した。

### 全面の比べ（今の cloudflare と直した後）

- 比べた側:
  - 変更前: db5848b700 の `workers/ask/src`。
  - 変更後: c12fab2032 の `workers/ask/src`。この後の src の差分はコメントの行だけ。
  - どちらも写しの `ask.mjs` の末尾にだけ `export { memberNamed, crossName };` を足した（ITJ-03 の比べと同じ）。
- 問いは ITJ-03 と同じ形で作った。名前 2,051個（5大会の名前・別名・名簿）について、名前そのもの・頭2字・頭3字と、表の字を含むものはその字体を1か所差し替えた形。計 6,248。
- 比べた関数と場面:
  - 5大会ごと: `resolveName()`・`nameCandidates()`・`recordNames()`・`nameLead()`・`plainMatch()`。
  - 5大会と名簿を結んだ状態（`linkRomaji()`・`linkVariants()`）で: `memberMatches()`・`memberNamed()`・`namesIn()`（問いは「〈名前〉の成績」）・`crossName()`。
- 比べた組は計 181,192。答えが変わった組は 0（どの関数でも、変更前と後の答えの違いを全部数えた）。手元で約50分。
- 比べ（`compare.mjs`）と計測（`bench.mjs`）のスクリプトは scratchpad に置いた使い捨て。`scripts/` に入れると、この指示の差分の範囲（`workers/ask/` ほか）を外れるため。作り方は、この節と手順1の計測の条件のとおり。
- 続きの指示で要るのは、bcf3947e98 の差分（テストだけ）のレビューだけ。src は変わっていないので、比べと計測のやり直しは要らない。

### 止まる

- マージの条件のうち、テスト・全面の比べ（0）・1問の時間・差分の範囲（`workers/ask/`・`docs/notes/ask-worker.md`・`docs/logs/`・`docs/decisions/`）は満たした。
- 2回目の自己レビューの後に、テストを直した（bcf3947e98）。docs/notes/self-review.md に従い、マージせずに判断待ちで止まる。
- 未マージのコードがあるので、ログと決定は cloudflare へ入れない（docs/notes/branch-operations.md「マージしない指示のログ」）。
- #415 に、時間の前後・比べの結果・移した提案・判断が必要なことをコメントした（issuecomment-7691178005）。

## 報告

- 状態: 判断待ち（直しは作業ブランチにあり、未マージ）
- ブランチ: work/1214-itj-fast
- ログ: https://github.com/retroeater/mj/blob/work/1214-itj-fast/docs/logs/CHAT-1214-ITJ-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1214-itj-fast
- 確認用URL: なし（Worker の照合の速さの直しで、答えは変えない。本番の質問欄には問いを送っていない）
- マージ: 済（続きの指示 CHAT-1214-ITJ-05 で、平野さんの判断により bcf3947e98 をもう一度レビューせずに入れた。範囲 160970e314..df2cd37b14、`Workers Builds: mj-ask` success）。この指示の時点では、2回目の自己レビューの後にテストを直したため未マージだった（docs/notes/self-review.md）。ほかのマージの条件は満たした:
  - テスト: Worker 355本、Python OK（skipped=1）
  - 全面の比べ: 181,192組で、答えが変わった組は0
  - 1問の時間: 横断 944ms → 104ms、鳳凰戦 177ms → 33ms。ITJ-03 より前の 100ms・23ms の2倍以内
  - 差分の範囲: 指示の範囲内
- issue: #415（着手中のコメント issuecomment-7690218028。結果・移した提案・判断が必要なことは issuecomment-7691178005）
- 判断が必要なこと:
  - 2回目のレビューの後に直した bcf3947e98 の差分（テストだけ）をレビューし、マージするか
    - `page.test.mjs` で、照合の後にデータを書き換えていた1か所を、写し直したデータで行う形にした（2回目の要修正）
    - `variants-index.test.mjs` に、数える仕組みが動いていることの確かめを1行足した（2回目の提案）
    - src は変えていないので、全面の比べと計測はやり直さなくてよい
  - マージするときに入る範囲は、db5848b700 から work/1214-itj-fast の先頭まで
  - 1回目のレビューの提案3は #415 に移した
- 未確認の項目: `Workers Builds: mj-ask` の check-run と本番での速さ（マージしていないため）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2ab1e73b）: https://github.com/retroeater/mj-logs/tree/main/guide/2ab1e73b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/db5848b7.md

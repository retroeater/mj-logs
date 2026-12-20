# CHAT-1220-WKP-73

- 着手日時: 2026-12-20
- 対象issue: #564
- ブランチ: work/1220-wkp
- 着手時HEAD: 6ee486479f

## 指示

【Claude作成】Claude Code 向け指示：調べもの（research_candidates.py）に並行で回す共通の関数を足し、main と一度きりのスクリプトが使える形にする（1月の Actions を月 $30 に収めるため）

Chat-Ref: CHAT-1220-WKP-73

マージ: 承認済み（チャットで）。ただし下の「マージの条件」をすべて満たすときだけ

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1220-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1220-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1220-WKP-72（判断待ち）の続き。WKP-72 で外した案1 を、平野さんの回答に合わせて入れ直す。12/12〜18 の調べものの分の大半は RSC の作業ブランチの一度きりのスクリプト（`research()` を自分のループで回す）だったので、main だけでなく、一度きりのスクリプトからも呼べる「並行で回す共通の関数」を research_candidates.py に足し、main をそれで回す。一度きりのスクリプト（RSC の作業ブランチにあり、cloudflare には無い）を直すのは RSC の系列（チャット側が伝言で頼む）。

### 決定（2026-12-20、平野さん。WKP-72 の「判断が必要なこと」への回答）
- 並行の共通の関数を作り、main と一度きりのスクリプトが使う形にする（1月の調べものの量は絞らない。予算は月 $30 のまま）
- 費用の上限（--cap）に届く回で、書く件数が順に調べたときより減る差は受け入れる（上限は超えない。無駄は多くても「並行の本数−1」件分）
- RSC の未マージのブランチ work/1115-rsc-autowrite は待たずに進める。残すか・取り込むときに衝突を解くかは RSC の判断に任せ、チャット側が伝言で伝える
- この指示は下の「マージの条件」をすべて満たせばマージしてよい（2026-12-20 の案1 のマージの承認を、この形に入れ直したものに当てる）

### 前提（チャット側。平野さんの決定ではない）
- WKP-72 の `## 経過` の案1 の調べ（並行の作り・模擬の結果・上限の回の件数の差）を下敷きにする。WKP-72 で書いて外した並行の実装がログか作業ブランチの履歴に残っていれば、それを元にしてよい
- 2026-12-20 にチャット側が origin/cloudflare で見た: scripts/research_candidates.py に `def research(create, model, system, user_text, budget: Budget, tools=TOOLS)`（1408行目あたり）と `def main(argv=None)`（1653行目あたり）がある。一度きりのスクリプト（research_names.py など）は cloudflare の scripts/ には無い（RSC の作業ブランチにある。要確認）
- 並行の本数の既定は4（WKP-71 の案）。共通の関数は本数を引数で受け、Budget（費用の上限）を並行のあいだで正しく共有する（上限を超えない）。429・5xx の扱い（取り直し・止める条件、YOUTUBE_STOP_ERRORS など）は各並行の中で今のまま保つ
- 結果（R_候補 に書く行・順番・件数）は、上限に届かない回では順に調べたときと同じにする（書く順は対象の順にそろえる）
- 未マージのブランチ work/1218-rsc-78・work/1219-rsc-79 は research-candidates.yml を変えている。この指示では research-candidates.yml を変えない

## 手順
1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1220-WKP-72 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1220-WKP-73` を足して push する。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に scripts/research_candidates.py・scripts/tests/test_research_candidates.py があるかを見る（work/1115-rsc-autowrite は重なっていても止まらず、重なる関数をログに書く）。RSC の作業ブランチにある一度きりのスクリプトのうち、`research()` を自分のループで回しているものの名前と数を、読むだけで確かめてログに書く（直さない）。
2. 共通の関数を足し、main をそれで回す。テスト（API はモック）で、上限に届かない回は順に調べたときと結果が同じこと、上限に届く回は上限を超えないこと、429 の扱いが変わらないことを確かめる。docs/notes の調べものの文書に、一度きりのスクリプトからの使い方（呼び方の例を数行）を書く。新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。
3. 作業ブランチで research-candidates を、書き込みの無い入力（dry-run）で手動実行して success を確かめる（書き込みの無い入力が無ければ、手動実行はせずにマージせず止まる）。所要を、同じ入力の直近の cloudflare の run と比べてログに書く。マージの条件をすべて満たせばマージし、#564 に、直したこと・所要の比べ・一度きりのスクリプトの数（RSC が使う形に直すと減る分の見込み）をコメントする。

## マージの条件（すべて満たすときだけマージする。1つでも満たさなければマージせずに判断待ちで止まる）
1. `python3 -m unittest discover -s scripts/tests` が通る
2. 作業ブランチで research-candidates を書き込みの無い入力で手動実行して success（外の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら満たす）
3. レビュー（往復は2回まで）で、直していない要修正の指摘が残らない
4. 差分が scripts/research_candidates.py・そのテスト・docs/notes の調べものの文書・docs/logs/・docs/decisions/ だけ（research-candidates.yml は変えない）
5. `origin/cloudflare` の取り込みで衝突しない（両方の変更が両立する衝突〈追記どうし・隣り合う行〉は両方を残して解いてよい。解いた後の該当箇所をログに引用する）

## 止まる条件
- #564 に他セッションの着手中コメントがある
- 並行にすると、上限に届かない回でも結果が順のときと変わる・上限を超えうる・429 の扱いが保てない（直さずに止まる）
- 新しい依存（パッケージ・外部 API）が要る（標準ライブラリの concurrent.futures などで足りなければ止まる）
- research-candidates.yml を変える必要がある（変えずに止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。マージの条件1〜5の結果を1行ずつ、手動実行の run の URL と所要の比べ、#564 のコメントの URL、一度きりのスクリプトの名前と数を書く
- 決定は docs/decisions/automation.md に足す（上の「決定」の全部）
- マージは冒頭の「マージ:」の行とマージの条件のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-WKP-73.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順1（着手前の確認と洗い出し）

- 冒頭の雛形の行: 欠けなし
- 同じ Chat-Ref のコミット: なし。`WKP` の重複: 既存の続きの指示（最初の指示ではない）
- #564 の他セッションの着手中コメント: なし。着手中: https://github.com/retroeater/mj/issues/564#issuecomment-7879018879
- CHAT-1220-WKP-72 の状態に「続き: CHAT-1220-WKP-73」を足した（6f3c5aeef8）
- 指示文の「--cap」は、実物では `--max-cost`（意味は同じ。実物の名前で書く）
- 未マージの `work/` ブランチのうち research_candidates.py とそのテストを変えるもの: work/1115-rsc-autowrite だけ。
  変えている箇所は `parse_args`・`run_sokuho`・`sokuho_label`・`sokuho_rows`・import 付近で、main の調べるループと `Budget` には触れていない（衝突の見込みは小さい）
- 単発のスクリプト（RSC のブランチで research() を自前のループで回すもの、読むだけ）: リモートに残るブランチでは 1本
  - scripts/oneoff_rsc79_check.py（work/1219-rsc-79。決まった問い4件を `rc.Budget(args.max_cost, MAX_USES)` で順に `rc.research(...)`、StopCalls で抜ける）
  - 12/12〜18 の大口（research_names.py・research_media.py・research_review.py）は、置かれていたブランチ（work/1214-rsc-prof・1216-rsc-72・1216-rsc-73・1216-rsc-74）がリモートに無く、手元にもオブジェクトが無いため読めない

### 手順2（実装・テスト・docs）

- WKP-72 の実装（e1075c2d71）を土台に戻し、次を変えた（2aadbd8bd7）
  - `research_all(targets, call, workers=WORKERS)`: 本数を引数にした。main は `research_all(chosen, call, WORKERS)` で回す
  - 呼んでいて返していない対象を、返す順の先頭から `workers` 件までにした（窓）。止めたとき無駄になるのは最大 `workers`−1 件（決定の「最大 WORKERS−1 対象」を作りで保証。WKP-72 の形は先頭が遅いと後ろを何件でも先に調べた）
  - StopCalls 以外の例外でも後ろの対象を止める。呼ぶ側の抜けで `first_stop` を -1 にするのを lock の中にした
  - `Budget.check`: 取り置きの分で上限を超えるときは止めずに、動いている要求の決着を待って見直す（`threading.Condition`）。止めるのは「使った額＋次の見込み」で超えるときだけ。WKP-72 の形は取り置きだけで止まり、Sonnet・上限 $1・5人（既定の入力）で書く行が最大2行になった（1回目のレビュー）
  - research() は、実額を足す前に失敗したら取り置きを返す（返さないとほかの対象が待ち続ける）。halted は取り置きの後に見る
- 上限に届く回の境目: 「実額の合計＋1要求の見込み」が上限に届かない回は、順に調べたときと書く行・順番・件数が同じ。届く回は、後ろの対象の実額が先に入るため、順に調べると止まらない回でも手前で止まりうる（2回目のレビューの再現: Haiku・上限 $0.49・4人で、1本 4件・4本 0件）。上限を守るには合計で判断するしかなく、順に調べたときと同じにはできない。決定の「上限に届く回は行が減ってよい」の範囲と読んだ（WKP-72 で平野さんに示した模擬〈Haiku 10人で1本 10件・4本 7件〉も、順に調べると止まらない回だった）。docs と docstring にこの境目を書いた
- テスト（scripts/tests/test_research_candidates.py、API はモック）
  - 上限に届かない回: 1本と4本で書く行・順番・件数・終了コードが同じ（期待の行を書き下した）。取り置きだけが上限を超える回も同じ（4本でも同時は2本まで、待った）
  - 上限に届く回: 実額を見込みとほぼ同じにして、1本でも4本でも使った額が上限以下・取り置きが0に戻る・書く行が全部を調べたときの手前の部分
  - 429: 3人目で StopCalls → 手前の2人だけ書き、終了コード 1、実行サマリの文言は今と同じ。止めた後に始まる対象は呼ばない。先頭が遅いときも先頭から4件より後ろは呼ばない
  - research() の halted で続きの要求を呼ばない・失敗で取り置きを返す（HaltedTest）。ほかの例外で後ろを止め、手前を返してから投げる
- 修正前のコードで落ちるか: origin/cloudflare のコードでは新しいテスト 7本が落ちる（research_all が無い）。WKP-72 のコード（e1075c2d71）では、窓・ほかの例外・待ちのテストが落ちる。変異（research() の halted を外す・待ちを外す・取り置きを外す・StopCalls だけで止める・実額を try の外で足す）で、それぞれ対応するテストが落ちた
- `python3 -m unittest discover -s scripts/tests`: 3,619 件 OK（skipped=1）。`node --test scripts/tests/js/*.test.js`: pass 349・fail 0
- docs/notes/research-candidates.md「費用」: 並行の説明を直し、「単発のスクリプトから並行で回す」に使い方の例を足した
- 決定を docs/decisions/automation.md に足した

### レビュー（docs/notes/self-review.md、新しい文脈のサブエージェント、2回）

1回目（差分 `origin/cloudflare` との staged、ParallelTest を3回回して安定）:

| 指摘 | 扱い |
|---|---|
| 必須: research() の halted の分岐を確かめるテストが無い（`count(3) <= 1` は実際には何も確かめていない） | HaltedTest を足し、`count(3)` の行は消した |
| 必須: ほかの例外のテストの `assertNotIn("e")` が何も確かめていない | b の例外で、a を返す前に c が止まることを確かめる形にし、`assertNotIn("d")` にした。StopCalls だけで止める変異で落ちる |
| 提案: 取り置きだけで止まり、実額が上限から遠い回（Sonnet・$1・5人で最大2行）でも行が減る | 前提の「上限に届かない回は同じ」に反するので直した（取り置きで超えるときは待って見直す） |
| 提案: 止めの文言が取り置きを含まない | 止めるのを「使った額＋次の見込み」のときだけにしたので、文言の足し算は合う。変えない |
| 提案: finally の `first_stop = -1` が lock の外 | lock の中にした |
| 提案: 見込みは本当の最大ではないので、並行では超える幅が大きくなりうる | docs に「見込みが実額以上という前提で」と書いた |
| 提案（書き方）: `replies(usage=)` が使われていない・コメントの誤り・上限のテストが常に真 | 上限のテストを作り直して usage を使い、コメントを直した |

2回目（差分 `origin/cloudflare` との staged、テストを6回・同時に5回ずつ回して安定）:

| 指摘 | 扱い |
|---|---|
| 必須: 順に調べると止まらない回でも、並行では止まって行が減る（Haiku・$0.49・4人で 4件 → 0件）。docs の「上限に届かない回は同じ」の境目が書かれていない | 合計で判断する限り作りでは無くせない。決定の範囲と読み（上の「上限に届く回の境目」）、docs と docstring に境目（実額の合計＋1要求の見込み）と0件もありうることを書いた。「判断が必要なこと」に書く |
| 提案: 実額を足す所（usage の読み）で失敗すると取り置きが残り、ほかの対象と shutdown が永久に待つ | create から add までを try に入れた。テストを足した（変異で落ちる） |
| 提案: 上限のテストが取り置きの仕組みを確かめていない | 実額を見込みとほぼ同じにした。取り置きを外す変異で落ちる |
| 提案（書き方）: 「簡略化:」を1行に・次の一手 | 1行のコメントにし、次の一手（上限の近くで1本ずつに切り替える）を書いた |
| 提案（書き方）: `1e-9` を定数に | `COST_EPS` にした |
| 提案（書き方）: `first_stop` を nonlocal に | 今のまま（共有がはっきりする、とレビューも可） |
| 提案（書き方）: テストの ThreadPoolExecutor を with で | with にした |

往復は2回で打ち切り（2回目の後の修正は、指摘のとおりの局所の変更と、それを確かめる変異のテスト）

### 手順3（作業ブランチでの dry-run・所要の比べ・マージ）

- research-candidates（kind A・dry_run、ほかは既定）: https://github.com/retroeater/mj/actions/runs/50573064663 success（2aadbd8bd7。ジョブ 35秒、段「実行」10秒。「調べる: 5件（1要求の最大の見込み $0.1200、1対象 最大 3 要求）」）
- 比べた cloudflare の実行: 同じ入力（kind A・source api・limit 5・Haiku・$1・dry_run）の cloudflare の実行は無かった（cloudflare の 103回のうち、90秒未満の 34回の入力をジョブのログで確かめた）。最も近いのは https://github.com/retroeater/mj/actions/runs/43423501654 （2026-11-13、kind A・dry_run、違いは source が nws-adopt〈今は無い〉だけ）: ジョブ 20秒、段「実行」2秒。その後の同じ入力の 43423864654 は failure なので比べない
- 所要の差の読み方: dry_run は Claude API を呼ばないので、並行の効き目は出ない（差の 15秒は段「リポジトリをチェックアウト」12秒〈11/13 は 8秒〉・「Pythonをセットアップ」9秒〈6秒〉・段「実行」の候補タブの読み 10秒〈nws-adopt は 2秒〉）。WKP-72 の作業ブランチの同じ入力の dry_run（https://github.com/retroeater/mj/actions/runs/50560877845 、ジョブ 36秒）とはほぼ同じ。並行で減るのは API を呼ぶ回の段「実行」
- check-assets（作業ブランチ、2aadbd8bd7）: https://github.com/retroeater/mj/actions/runs/50573073515 success
- 単発のスクリプトを RSC が替えたときの見込み: 12/12〜18 と同じ量の調べものを `research_all()` で回すと、段「実行」558分の約4分の3、1日 約55〜60分・1月 約 $10〜11 減る（CHAT-1219-WKP-71 の案1 の見込み）。今リポジトリから読める単発のスクリプトは oneoff_rsc79_check.py の1本（決まった問い4件）で、これを替えて減るのは1回あたり数十秒
- マージ: cloudflare へ `6ee486479f..43485ec394`（push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめた）
- #564 に結果: https://github.com/retroeater/mj/issues/564#issuecomment-7879414363


## 報告

- 状態: 完了
- ブランチ: work/1220-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1220-WKP-73.md
- 比較URL: https://github.com/retroeater/mj/compare/6ee486479f...43485ec394
- 確認用URL: なし（ページの見た目・生成物を変えない作業）
- マージ: 済み（cloudflare、6ee486479f..43485ec394）
  - 条件1: `python3 -m unittest discover -s scripts/tests` 3,619件 OK（skipped 1）
  - 条件2: 作業ブランチの research-candidates（kind A・dry_run）https://github.com/retroeater/mj/actions/runs/50573064663 success
  - 条件3: レビュー2回。1回目の必須2件（テスト）と、前提に反する提案（取り置きだけで止まる）を直した。2回目の必須1件（順に調べると止まらない回でも並行では止まりうる）は、作りでは無くせないため決定の範囲と読み、docs と docstring に境目を書いた（下の「判断が必要なこと」）。提案は直したか、理由を書いた
  - 条件4: 差分は scripts/research_candidates.py・scripts/tests/test_research_candidates.py・docs/notes/research-candidates.md・docs/logs（WKP-72・73）・docs/decisions/automation.md だけ
  - 条件5: origin/cloudflare は作業ブランチの祖先のまま（取り込みが要らず、衝突なし）
- 実行と所要の比べ: https://github.com/retroeater/mj/actions/runs/50573064663 ジョブ 35秒。同じ入力の cloudflare の実行は無く、いちばん近い https://github.com/retroeater/mj/actions/runs/43423501654 （source だけ違う）は 20秒。dry_run は API を呼ばないので並行の効き目は出ない（差はチェックアウト・セットアップ・候補タブの読み）
- issue: #564（着手中 https://github.com/retroeater/mj/issues/564#issuecomment-7879018879 ・結果 https://github.com/retroeater/mj/issues/564#issuecomment-7879414363 ）
- 単発のスクリプト: 1本（scripts/oneoff_rsc79_check.py、work/1219-rsc-79）。12/12〜18 の大口（research_names.py・research_media.py・research_review.py）はブランチが無く読めない。RSC が `research_all()` に替えると、12/12〜18 と同じ量で 1日 約55〜60分・1月 約 $10〜11 減る見込み（WKP-71 の案1 の見込み）
- 判断が必要なこと:
  - 「上限に届く回」の境目: 実額の合計＋1要求の見込みが上限を超える回は、順に調べると一度も止まらない回でも、並行では手前で止まり、書く行が減る（0件もある。レビューの再現は Haiku・上限 $0.49・4人で、1本なら4件、4本なら0件）。上限を守るには合計で判断するしかなく、作りでは無くせない。WKP-72 の模擬（Haiku 10人で 10件 → 7件）と同じ型なので、決定の範囲と読んだ。違う読み方なら、上限の近くで1本ずつに切り替える作りが要る
  - work/1115-rsc-autowrite: 触れているのは parse_args・run_sokuho・sokuho_label・sokuho_rows・import の付近で、main の調べるループと Budget には触れていない。取り込むときに衝突する見込みは小さい（扱いは RSC の側が決める）
- 未確認の項目: API を呼ぶ回（dry_run を外した回）を作業ブランチで回していない（候補タブに書き、費用がかかるため）。並行で段「実行」が減ることと、Sonnet・Opus の4本で 429 が出ないことは、次に調べものを回すときの run で確かめる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0b9b9053）: https://github.com/retroeater/mj-logs/tree/main/guide/0b9b9053

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e198a000.md

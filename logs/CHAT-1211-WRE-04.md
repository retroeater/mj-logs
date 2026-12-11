# CHAT-1211-WRE-04

- 着手日時: 2026-12-11
- 対象issue: #753
- ブランチ: work/1211-wre-3
- 着手時HEAD: 9d397e9c10

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の答えの直し（結果ごとの人数・順位の範囲を渡す／得点を「+」「▲」と小数1桁の文字で渡す） Chat-Ref: CHAT-1211-WRE-04 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。1つでも外れたらマージせずに止まる） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1211-wre-3 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1211-WRE-03 の調べ（ログの「手順2」「手順3」「直し方の案」）で分かった AI 検索（Worker mj-ask）の2つの問題を、平野さんが選んだ案で直す。(1) 上位10人に切るため、通過・昇級・降級のボーダーを答えられない。(2) 得点が JSON の数で渡り、266.0 が 266 になる（誤差の付いた値もある）。
決定（2026-12-11、平野さん）

* (1) は案 1-A: `answerInput()` で選手の並ぶ結果を切る前に、全員から結果（通過・敗退・昇級・残留・降級など）ごとの人数と順位の範囲を数えて添え、2回目の指示に「ボーダー・結果ごとの人数を聞かれたらそれを使う」旨を足す。最後の選手の名前は添えない
* (2) は案 2-A: `answerInput()` で得点（`points`）を小数1桁の文字にして渡し、2回目の指示に「得点は結果の文字のまま書く」旨を足す。得点の書き方は「すべからく」小数1桁
* 符号はサイトと同じに揃える: プラスは「+」、マイナスは「▲」、小数1桁（例 `+266.0`・`▲23.2`。サイトの決まりは docs/decisions/houou.md「数字はプラスに『+』、マイナスは『▲』、小数1桁」）。ランキングの `value` など、得点として渡す値も同じ形に揃える
* この直しは WRE の系列で行い、issue を1件起票する（AI 検索の担当の AIC が後から追えるように）
* マージは、下の「止まる条件」をすべて満たすならプレビューを見ずにしてよい

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 符号の付け方の細部（0.0 の符号、ランキングの `value` のうち得点でない部門〈回数・率〉は変えないこと）は、サイトの `assets/league.js` の `fmt()` と `scripts/generate_houou_pages.py` の `value_text()` に合わせる。合わせ方が決まらない値が出たら止まる
* 添える項目の名前（例 `byResult`）は案のとおりでよい。答えに項目名が出ないよう `INTERNAL_FIELDS` に足す（WRE-03 のログ）
* 行番号は WRE-03 の時点（cloudflare 1276789db3）のもの。今の cloudflare で確かめ直す（要確認）
* WRE-03 の時点で、`workers/ask/` と `scripts/generate_ask_data*.py` を変える未マージの work/ ブランチは無かった（要確認。着手時に見直す）

手順

1. 同じ論点の open issue と他セッションの着手中コメントが無いことを確かめ、「AI 検索の答え: 結果ごとの人数とボーダー、得点の書き方」の題で issue を起票する（本文に WRE-03 のログの要点と上の決定）。`git branch -r --no-merged origin/cloudflare` で `workers/ask/` を変えるブランチが無いかを見直す。CHAT-1211-WRE-03 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-WRE-04` を足す。
2. `workers/ask/src/ask.mjs` を上の決定どおりに直し、テストを足す（`ask.test.mjs`・`wrcr.test.mjs` など既存の形）。足すテストは、少なくとも次を data-*.json の実物で確かめる: WRC-R 第8期 予選で「通過 29人・1〜29位／敗退 60人・30〜89位」、鳳凰戦 第42期後期 B1 で「降級 13〜16位」、wrcr 第8期 松本京也の得点が `+266.0`、マイナスの得点が `▲` 付き、誤差の付いた値（例 420.29999999999995）が `+420.3`、2回目の指示に足した2行。足したテストは、直しを外すと落ちることを確かめる。docs/notes/ask-worker.md（2回目に渡す事実の表など）と docs/decisions（WRC-R か AI 検索の分野のファイル）に上の決定を書く。
3. 止まる条件に当たらなければ cloudflare へマージし、check-runs の「Workers Builds: mj-ask」の success を待つ。そのうえで本番の mj-ask に次の4問を、各大会のページの context で1問ずつ聞き、答えの全文をログに書く: wrcr「第8期の通過ボーダーは何位でしたか？」、jwrc「第19期の通過ボーダーは何位でしたか？」、houou「第42期後期のB1の降級ボーダーは何位でしたか？」、ouka「第20期のBリーグの降級ボーダーは何位でしたか？」（期・リーグの名前は実物に合わせて直してよい）。期待は順に 29位・29位・13位・20位で、得点が出る答えは `+`/`▲` と小数1桁。4問とも期待どおりなら起票した issue を閉じる。外れた問いがあれば、答えとどの段で外れたかを書き、issue は閉じずに止まる（コードは戻さない）。

止まる条件

* 同じ論点の open issue に他セッションの着手中コメントがある、または `workers/ask/` を変える未マージの work/ ブランチの同じ関数と重なる
* テストが1つでも落ちる
* 手順2のテストの値（29人・1〜29位、60人・30〜89位、降級 13〜16位、`+266.0`、`▲` 付き、`+420.3`）のどれかが違う
* 差分に `workers/ask/src/ask.mjs`・`workers/ask/test/`・`docs/notes/ask-worker.md`・`docs/decisions/`・`docs/logs/` の外のファイルが入る、または決定に無い形を選ぶ必要が出た（マージせずに止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* 本番の mj-ask を呼ぶのは手順3の4問まで（1日の上限のため）。失敗の応答（上限・時間切れ）は1問につき1回だけ聞き直してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WRE-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット無し（WRE-03 の続き。続きの指示は WRE-03 → WRE-04 の2本目）。0章ゲート: 対象 issue は無く（この指示で起票）、触る `workers/ask/` を変える未マージの work/ ブランチは無い（`git branch -r --no-merged origin/cloudflare` の各ブランチで `workers/ask/src`・`workers/ask/test` の差は0件）。origin/cloudflare の直近のコミットは CBL・WKP などで `workers/ask/` に触れていない。CLAUDE.md・handover.md は触らない。「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている。work/1211-wre-3 はローカル・リモートとも無く、origin/cloudflare（9d397e9c10）から作った
- 行番号の確かめ直し: 9d397e9c10 でも `ask.mjs` は WRE-03（1276789db3）と同じ（その間に `workers/ask/src` の変更は無い）

### 手順1

- 同じ論点の open issue: REST の検索（「AI 検索 答え ボーダー」「得点の書き方」「byResult」「小数1桁 AI」）で無し。近い #654（AI 検索の運用）の最後のコメントは 2026-12-04 で着手中は無い。#726（log/ の AI 検索）は別の論点
- #753「AI 検索の答え: 結果ごとの人数とボーダー、得点の書き方」を起票し（本文に WRE-03 の要点と決定）、着手中をコメントした
- CHAT-1211-WRE-03 のログの状態を「判断待ち / 続き: CHAT-1211-WRE-04」にした

### 手順2: 直しとテスト

`workers/ask/src/ask.mjs`（コミット 上のログの次の fix のコミット）:

- `answerInput()` の後半: `league` を10人で切るときだけ、切る前の全員から `byResult`（`[{result, count, from, to}]`、順位の順で最初に出た結果から）を数えて添える（`byResultOf()`）。10人以下（rank で絞った問いを含む）は全員が渡るので付けない（rank で1人に絞った問いに「通過 1人」と付けないため）。最後の選手の名前は添えない
- `points` を `scoreText()` で「+」「▲」と小数1桁の文字にする。0（`toFixed(1)` が 0.0 になる値）は符号なしの「0.0」で、個人成績の `assets/league.js` の `fmt()` と同じ。null・undefined はそのまま
- 得点の部門（data-*.json の rankings のキーで 通算・期平均・期最高・節最高。サイトの `SCORE_DIVISIONS` の4部門と同じ）のランキングは、`value` と `tie.value` を `rankingScoreText()` で「+」「▲」と小数1桁にする。0 は「+0.0」で、ランキングのページの `value_text()`（`number >= 0` で「+」）と同じ。得点でない部門（回数・率・連続）と最強戦は変えない
  - 0 の符号はサイトの2か所で違う（個人成績・順位変動の `fmt()` は「0.0」、ランキングの `value_text()` は「+0.0」）。前提「`fmt()` と `value_text()` に合わせる」のとおり、同じ値を出すサイトの側に合わせた（points は個人成績・順位変動、ランキングの値はランキングのページ）。止まる条件の「合わせ方が決まらない値」には当たらないと判断した
- 2回目の指示（`answerSystem()`、4大会と横断の共通）に2行を足した。数・名前の例は入れない（prompt-examples.test の規則）:
  - 「- 結果に byResult があれば、items を切る前の全員を結果(通過・敗退・昇級・残留・降級など)ごとに数えたもの(result・人数 count・順位 from〜to)。ボーダー(何位まで通過・昇級したか、何位から降級したか)や結果ごとの人数を聞かれたら byResult を使い、items から数えない」
  - 「- 得点(points と、得点の部門の value・tie.value)は結果の文字のまま書く。先頭の「+」「▲」と小数点以下の桁を省かず、数に直さない」
- `INTERNAL_FIELDS` に `byResult` を足した（答えに項目名が出たら作り直す）

テスト（`node --test 'workers/ask/test/*.test.mjs'`）:

- 直す前に、直す前の cloudflare のコードで回すと `tie.test.mjs` の2件（「9人の同率1位」「問われた順位(rank)の同率は4大会で tie になる」）が落ちていた。WRE-01 の第8期の取り込みで、WRC-R の「通過回数」が「4回の9人が1位」から「5回の2人が1位（早川健太・藤本哲也）、4回の11人が3位」に変わったため（data の rankings は生成済みの表で、frozen.mjs の `upTo()` では切れない）。止まる条件「テストが1つでも落ちる」を外すため、期待値を今のデータに直した（1位の2人、3位の11人は名前10人と others 1 の実例として足した）。明日の run-daily の Worker のテストもこれで落ちなくなる見込み
- 得点が数である前提の `count.test.mjs` の1件（278.8 → `+278.8`、league の points が文字、第42期の行の points）を新しい形に直した
- `wrcr.test.mjs` に3件を足した（実物の data-*.json）:
  - WRC-R 第8期 予選: items 10人・others 79・byResult が「通過 29人・1〜29位」「敗退 60人・30〜89位」。鳳凰戦 第42期後期 B1 の降級が「4人・13〜16位」。rank で絞った問い（29位）には付かない
  - 松本京也の第8期（検索の total は 266）が `+266.0`、大野雄輝（420.29999999999995）が `+420.3`、渡邉浩史郎の第8期が `▲294.6`、`scoreText(0)`・`scoreText(-0.04)` が `0.0`、期最高の1位が `+493.3`、通過回数の value・tie.value は `5` のまま
  - 2回目の指示の2行
- 結果: 320件すべて成功（失敗0）。python の `scripts/tests` も 3097件 OK
- 直しを外すと落ちるか: 直す前の cloudflare の `workers/ask` を切り出し、`scoreText` を素通しで足した `ask.mjs` に今のテストを当てると、足した3件と直した count.test の1件が落ちた（ほかに落ちた2件は、切り出しにリポジトリのほかのファイル〈個人成績のページ〉が無いための既知の失敗で、直しと関係しない）
- docs/notes/ask-worker.md: 2回目の得点の行・「6. 2回目」の切り方の段・「答えの事実を誰が書くか」の league・ranking の行を直した。docs/decisions/houou.md に決定を足した（WRC-R・AI 検索の決定を置いている分野）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9576420c）: https://github.com/retroeater/mj-logs/tree/main/guide/9576420c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

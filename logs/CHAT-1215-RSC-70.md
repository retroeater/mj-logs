# CHAT-1215-RSC-70

- 着手日時: 2026-12-15
- 対象issue: なし（結果に「誤り」「言い過ぎ」があれば新しく起票する）
- ブランチ: work/1215-rsc（ログと決定。マージ済みだったので origin/cloudflare まで fast-forward した）、work/1215-rsc-ask（点検のコード。origin/cloudflare から作る。マージしない）
- 着手時HEAD: d6d18f65be

## 指示

【Claude作成】Claude Code 向け指示：AI 検索（質問欄、workers/ask）の答えを、問い約100件で一度きり点検し、誤り・言い過ぎの一覧を作る（本番の /api/ask・D1・シートは使わない、コードはマージしない）
Chat-Ref: CHAT-1215-RSC-70
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。点検のコードはマージしない〉
貼る時機: いつでも（2026-12-17 9:00 JST までに終える。11月分のクレジットがそこで失効する）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-rsc-ask と work/1215-rsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。点検のコードは新しい作業ブランチ work/1215-rsc-ask を origin/cloudflare から作る。ログと決定は work/1215-rsc を使う（マージ済みなら origin/cloudflare から作り直す）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: work/1215-rsc は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1215-rsc-ask はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
公開中の AI 検索（質問欄。鳳凰戦・女流桜花・WRC・最強戦・横断）の答えに、データと食い違う誤りや、データに無いことを言う言い過ぎが無いかを、問い約100件で先回りして点検する。見つかったものを一覧にし、直すかどうかを平野さんが決められるようにする。11月分の API クレジット（2026-12-17 9:00 JST に失効）の使い道。

### 決定（2026-12-15、平野さん）
- 11月分の残り（2026-12-15 22:35 の請求の画面で $74.24）で、AI 検索の答えの点検・タイトル戦の対局日などの空欄の候補（#408 の残り）・英語のページの下訳（#226）を行う。この指示はその1つ目
- 12月分の API クレジット（$200）は 2026-12-14 に付与された（有効期限 2027-01-14 10:49 JST）。チャット側が平野さんの Chrome で請求の画面を読んで確かめた

### 前提（チャット側。平野さんの決定ではない）
- 本番の `/api/ask` は叩かない（1日の上限〈全体 200・IP ごと 10〉を食い、D1 の記録と週次の書き出しに点検の問いが混ざるため。docs/notes/ask-worker.md）。代わりに、`workers/ask/src` の答えを作る処理（route の回数・D1 を通らない部分。名前の決め方・1回目・検索・2回目・プログラムが付ける文）を、今の生成物のデータ（`workers/ask/data*.json`）で Node から直接呼ぶ一度きりのスクリプトを作る。モデルと設定は本番と同じ（今の実物に合わせる）
- 実行は Actions から（キー ANTHROPIC_API_KEY_ONEOFF・ワークスペース ryoei-pro-oneoff）。research-candidates.yml の一度きりの種別から Node を呼ぶ形を第一の案とする（種別 J・P と同じ置き方。`gh workflow run research-candidates.yml --ref work/1215-rsc-ask`）。それができない作りなら、別の方法を試す前に止まる
- 問い（チャット側の案。実装で直してよい）: 約100件。大会ごと（鳳凰戦・女流桜花・WRC リーグ・WRC-R・最強戦・横断）と型ごと（選手の成績・ランキング・タイトル〈何期・何回〉・期の順位・予定・人そのもの〈プロフィール・書籍〉）に散らす。答えにくいもの（同姓・名字だけ・改名・在籍していない人・データに無い期・未来の期・あいまいな大会）を2割ほど混ぜる。週次の書き出しにある実際の問いを使えるなら、名前を除いた形を半分まで混ぜてよい（使った件数だけをログに書く）
- 判定: 答えごとに、別の Claude（Sonnet 5.5 か Opus 5.5。費用で選び、ログに書く）に、その問い・答え・答えを作るときにプログラムが見つけた結果（2回目に渡した結果と、プログラムが付けた文）を渡し、「誤り（結果と食い違う数・名前・期）」「言い過ぎ（結果に無いことを断定）」「答えられたのに答えていない」「問題なし」に分けさせ、理由を短く書かせる。判定も外れうるので、「誤り」「言い過ぎ」の行は Code が結果と見比べて、判定が正しいかを一言ずつ添える
- 費用: 問い1件あたり本番の2回の呼び出し（Haiku 5.5）と判定1回で、約 $0.03〜0.08 の見込み（チャット側の見積もり）。合計の上限は $10。1回の run の上限は `--max-cost` $5 まで
- ワークスペース ryoei-pro-oneoff の上限は $160。12/15 の時点で残りは約 $35（チャット側の見積もり。Console は見ていない（要確認））。平野さんに $200 への引き上げを頼んでいる（12/15 22:40 ごろ。この指示の費用は今の上限の中に収まる見込み）

## 手順
1. スクリプトと種別を足し、テストを通し、新しい文脈のサブエージェントにレビューさせる（収束は docs/notes/self-review.md のとおり）。本番の route・D1・上限・ブックの処理を通らないこと、本番の Secret（ryoei-pro-ask のキー）を使わないことを、レビューで確かめる。問い5件で試し、答えと判定の形・1件あたりの実額をログに書く。1件あたりが $0.15 を超えたら止まる
2. 残りを回し、このログの `## 経過` に次を書く:
   - run の番号・件数・実額・所要時間、合計の実額と1件あたり
   - 判定ごとの件数（誤り・言い過ぎ・答えていない・問題なし）と、そのうち Code が「判定が誤り」とした件数
   - 表（「問題なし」の外の行だけ）: `#｜大会｜型｜問い｜答え（短く）｜判定｜理由｜Code の見立て｜直す先の案（データ・1回目・2回目・プログラムの文 のどれか）`
   - 問いの一覧（全件。`#｜大会｜型｜問い｜判定`）
3. work/1215-rsc でこのログを入れ、上の「決定」を docs/decisions/houou.md の末尾に「## 2026-12-15（CHAT-1215-RSC-70、AI 検索の答えの点検）」の節で書き、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。「誤り」「言い過ぎ」が1件以上あれば、新しい issue「AI 検索: 答えの点検（2026-12）の結果」を起票し、上の表を写して、このログにリンクする（直しはしない）

## 止まる条件
- 手順1の試しで止まるとき（1件あたりの費用・本番の処理を通る作りになった・Actions から Node で動かせない）
- 合計の実額が $10 に届いた（そこまでの結果をログに書いて止まる。手順3は進めてよい）
- Anthropic API の例外（利用の上限・クレジット不足など）が出た（それまでの結果を書いて止まる。手順3は進めてよい）
- 本番の `/api/ask`・D1・シート・ブックに触れる処理が動いた
- 未マージの work/ ブランチが `scripts/research_candidates.py` の同じ関数を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。別の箇所なら止まらずログに書く）
- work/1215-rsc の差分が、このログ・docs/decisions/houou.md の外に出る
- docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（work/1215-rsc だけ。work/1215-rsc-ask はマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-RSC-70.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: 無し
- XXX の重複: RSC は既存の識別子の続き
- 0章ゲート: `## 指示` の末尾が指示文の最後の行と一致
- 冒頭の雛形の行: Chat-Ref・マージ・貼る時機・共通手順の欠けなし
- issue: 指示に対象の issue は無い（結果で起票する）。同じ主題の issue は無い（`AI 検索 点検` の検索で #654〈週次の運用〉などだけ）
- 未マージの `work/` で scripts/research_candidates.py を変えるもの: 1115-rsc-autowrite（マージしない決定済み）と 1215-rsc-en（RSC-71 の種別 U。parse_args・main を変える）。この指示では **research_candidates.py を変えず**、ワークフローの分岐から Node を直接呼ぶので、同じ関数は変えない（止まらない）
- 決定との食い違い: 指示の前提の「ワークスペースの上限 $160・$200 へ引き上げを依頼中」は、RSC-71 で記録した決定（2026-12-15 22:53 の画面で上限 $200）で済んでいる。前提が古いだけで決定どうしの矛盾ではないので止まらない
- work/1215-rsc はマージ済みだったので、ローカルの work/1215-rsc を origin/cloudflare まで fast-forward した

### 作り（work/1215-rsc-ask、マージしない）

- scripts/ask_audit.mjs: 本番の `workers/ask/src/ask.mjs` の `ask()` を、作り物の D1（`workers/ask/test/fake-d1.mjs` のメモリの sqlite。問いごとに新しく作る）と、`https://api.anthropic.com/v1/messages` だけを通す fetch で呼ぶ。deps は index.mjs と同じ組み方（data*.json を読む・`useVariants`）。要求の形は画面（assets/top_ask.js）と同じ `{question, contest: "all", context}`。モデル・effort・max_tokens・system は ask.mjs の callClaude のまま（本番と同じ Haiku 5.5）
  - route（`/api/ask` の振り分け）は通さず ask() を直接呼ぶ。上限の数えと記録のコードは作り物の D1 に対してだけ動く。weekly.mjs（ブック）は読み込まない。Google の認証は V では飛ばし、SHEETS_READER_SA_KEY も渡さない
  - 判定: 問い・最終の答え（lead・answer・notes）・記録の型と引数・2回目に渡した入力（`{question, result(s)}`）を別の Claude（入力 `model`）に渡し、誤り・言い過ぎ・答えていない・問題なしの1つと理由を json_schema で返させる
  - 費用の上限は要求の前の見込みで止め、ask() が握る例外（上限・URL の守り）は返った後に投げ直す。所要25分で止めて表を出す（ジョブの timeout 30分の前）
  - 出力の `{` `}` は全角にする（RSC-71 で、ジョブのログが Secret の行と同じ文字を伏せたため）
- .github/workflows/research-candidates.yml: 種別 V を足し、V のときだけ `node scripts/ask_audit.mjs` を呼ぶ
- scripts/ask_audit_questions.json: 問い100件（鳳凰戦 22・女流桜花 15・WRC 12・WRC-R 10・最強戦 15・横断 26。答えにくい問い 25件）。週次の書き出しの実際の問いはブックにあり、ブックに触れない決まりなので **0件**（使っていない）
- コミット: 347879769d（種別 V）、1be1527bbd（レビューの指摘）
- テスト: scripts/tests/js/ask_audit.test.js 11件。`node --test scripts/tests/js/*.test.js` 251件 OK、`python3 -m unittest discover -s scripts/tests` OK。新しいテストは修正前のコードで 4件落ちる
- レビュー1回目（新しい文脈のサブエージェント）: 必須2（ask() が上限・URL の守りの例外を握って 503 を答えとして進む／100件で timeout 30分を超えうる）・任意6 → 1be1527bbd で直した（writeMany の実経路のテストは足していない）
- レビュー2回目: 必須なし・任意3（25分の止め方の余裕・ネットワークの失敗は 503 の答えとして判定される・テストが prototype を書き換える）→ 直さない。100件は1回に収まる見込み（試しで1件約5秒）なので、時間の余裕は run を分けて補う

### 試し（問い5件）

- run 49569126184: dry-run（Google の認証は skipped、Node が動くことの確認。ワークフローの変更の手動実行を兼ねる）: success
- run 49569407884（#1・23・61・76・99、判定 Sonnet 5.5）: success。$0.0348・1件 $0.0070・要求18回・27秒。判定は言い過ぎ 4・問題なし 1
  - 言い過ぎ4件は判定の誤り（Code の見立て）: 選手の答えの最初の文（出場の数）と最後のタイトルの文（「第37期・第38期・第40期の鳳凰位です」）はプログラムが2回目の後に付け、その元（`titleSentence`・最強戦の `出場数`）は2回目の入力から外れている（ask.mjs の withTitle・playerInput）。判定に渡していなかったため「結果に無い」とされた
  - 直し（89526f443f）: 1回目が読んだ name ごとに、決勝で1位の期と通算（最強戦の totals）を data*.json から引いて判定に渡す（`programFacts`）。**このコミットはレビュー2回の後の変更で、レビューを受けていない**（判定の入力を足しただけで、本番の答えの作り方は変えていない）
- run 49569753075（同じ5件）: success。$0.0363・1件 $0.0073・要求18回・24秒。問題なし 5
- 答えの形: 表 `#｜大会｜型｜問い｜状態｜答え（短く）｜判定｜理由｜費用｜要求（判定を含む）` と、問題なしの外の詳しい中身（型・引数・答え・2回目に渡した結果の頭）。1件あたり $0.0073 で上限 $0.15 を大きく下回る
- 判定のモデルは Sonnet 5.5（Opus 5.5 の半額。試しで理由が具体的だったので変えない）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d6d18f65）: https://github.com/retroeater/mj-logs/tree/main/guide/d6d18f65

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d6d18f65/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3fe14873.md

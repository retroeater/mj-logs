# CHAT-1216-RSC-73

- 着手日時: 2026-12-16
- 対象issue: #767（仕分けの下書きのコメント）、#769（説明文の点検のコメント）
- ブランチ: work/1216-rsc-73-log（ログと決定。origin/cloudflare から作った）、work/1216-rsc-73（点検のコード。マージしない）
- 着手時HEAD: 7b4dc7c407

## 指示

【Claude作成】Claude Code 向け指示：#767（文字の点検の2回目、166件）の仕分けの下書きと、昇降級予測 houou/forecast/ の説明文の点検を、Opus 5.5 で行う（一度きり、直しはしない、コードはマージしない） Chat-Ref: CHAT-1216-RSC-73 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。点検のコードはマージしない〉 貼る時機: いつでも（2026-12-17 9:00 JST までに終える。11月分のクレジットがそこで失効する）。CHAT-1216-RSC-72・74 と並べて貼ってよい（ブランチを分けている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1216-rsc-73 と work/1216-rsc-73-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。点検のコードは新しい work/1216-rsc-73 を、ログと決定は新しい work/1216-rsc-73-log を、どちらも origin/cloudflare から作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: work/1216-rsc-73-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1216-rsc-73 はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
(1) #767 の166件（CHAT-1214-RSC-63 で起票。未確かめ）を、11/13 の #682 の仕分け（CHAT-1113-TYP-03）と同じ分け方で下書きし、平野さんが見る手間を減らす。(2) 2026-12-15 に公開した昇降級予測 houou/forecast/ の説明文に、計算の作り・データと食い違う記述や言い過ぎが無いかを点検する。11月分の API クレジット（2026-12-17 9:00 JST に失効）の使い道。
決定（2026-12-16、平野さん）

* 11月分の残りの使い道として、既存の延長 5（#767 の仕分けの下書き）と新しいもの 7（昇降級予測の説明文の点検）を行う（全体の決定は CHAT-1216-RSC-72 に書いた。docs/decisions/pros.md の「## 2026-12-16（CHAT-1216-RSC-72〜74、11月分の残りの使い道）」の節に、先にマージした方が書く）
* どちらも直しはしない。結果は issue のコメントにする

前提（チャット側。平野さんの決定ではない）

* (1) 仕分け: #767 の表の全件（前回と同じ32件を含む）について、指摘のページ（本番の HTML。リポジトリの生成物を読む）と、その値のもとのシートの行（シートは読むだけ）を Opus 5.5 に渡し、「シートを直す（どのブック・タブ・行・列か）」「コードを直す（どの生成スクリプトか）」「誤った指摘（理由）」「判断が要る（何を決めるか）」に分けさせ、直す値の案を添えさせる。11/13 の仕分け（docs/decisions/site-review.md の CHAT-1113-TYP-03 の節と #682）を例として渡す。「他の対局」欄の期と日付の食い違い（日付の範囲〈〜〉が年をまたぐ件）は、まとめて1つの論点として扱ってよい
* (2) 点検: houou/forecast/ の本番の生成物の文言（見出し・説明・注釈・凡例）と、docs/notes/houou-forecast-eval.md と生成スクリプトの計算を Opus 5.5 に渡し、「計算・データと食い違う」「言い過ぎ（確率の言い方・断定）」「分かりにくい」「問題なし」に分けさせ、直す文の案を添えさせる。Code が根拠（計算の行・文書の節）と見比べて一言ずつ添える
* 実行: research_candidates.py に一度きりの種別を足す（記号は使われていない次の英大文字）か、同じ置き方の別のスクリプト。キー ANTHROPIC_API_KEY_ONEOFF。`effort` は既定のまま
* 費用: (1) 166件をまとまり（ページ単位など）に分けて送り約 $3〜6、(2) 約 $1 の見込み（チャット側の見積もり）。合計の上限は $8
* 結果の置き場所: (1) #767 にコメント（表 `#｜区分｜直す先｜直す値の案｜理由`、まとめの件数）。(2) #769（昇降級予測の運用、FCS の系列）にコメント（表 `#｜文言（短く）｜区分｜理由｜直す文の案｜Code の見立て`）。どちらも本文・状態・ラベルは変えない

手順

1. 種別を足し、テストを通し、新しい文脈のサブエージェントにレビューさせる（収束は docs/notes/self-review.md のとおり）。(1) を5件で試し、答えの形と実額をログに書く
2. (1) の残りと (2) を回し、件数（区分ごと）・実額をログに書き、上の置き場所にコメントする（ログには件数と、コメントの URL を書く）
3. work/1216-rsc-73-log でこのログを入れ、上の「決定」を docs/decisions/pros.md の「## 2026-12-16（CHAT-1216-RSC-72〜74、11月分の残りの使い道）」の節に書き（無ければ末尾に作る）、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。docs/notes/research-candidates.md の「種別」の表に、この種別の行（一度きり・コードは work/1216-rsc-73 に残してマージしていない）を足す

止まる条件

* 合計の実額が $8 に届いた（そこまでの結果を書いて止まる。手順3は進めてよい）
* Anthropic API の例外（利用の上限・クレジット不足など）が出た（それまでの結果を書いて止まる。手順3は進めてよい）
* シート・ページ・生成物を直す処理が動いた
* 未マージの work/ ブランチが `scripts/research_candidates.py` の同じ関数を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。RSC-72・74 の work/1216-rsc-72・work/1216-rsc-74 が同じ関数を変えているときは、別の関数・別のファイルに分けて進め、止まらずにログに書く）
* work/1216-rsc-73-log の差分が、このログ・docs/decisions/pros.md・docs/notes/research-candidates.md の外に出る
* docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1216-rsc-73-log だけ。work/1216-rsc-73 はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-RSC-73.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-16）

- 同じ Chat-Ref のコミット: なし（`git log --all --grep=CHAT-1216-RSC-73`）。`RSC` の重複: 最初の指示ではない
- 0章ゲート: 指示文の最後の行「この行が指示文の最後の行です。」まで `## 指示` に写した。貼られた指示文は冒頭の雛形の行が1行につながっていたので、そのまま写した
- 冒頭の雛形の行: Chat-Ref・マージ・貼る時機・共通手順 はある（欠けなし）
- issue: #767・#769 は open。他セッションの着手中コメントなし。着手中コメントを残した（#767 7756219867、#769 7756220147）
- 未マージの `work/` ブランチで scripts/research_candidates.py を変えるもの: work/1115-rsc-autowrite（マージしないと決めたもの）と work/1215-rsc-en（CHAT-1215-RSC-71。`parse_args`・`main` とワークフロー）。
  work/1216-rsc-72（CHAT-1216-RSC-72）は research_candidates.py を変えず、別のファイル（scripts/research_media.py、種別 W）。work/1216-rsc-74 はまだ無い
- 決定同士の食い違い: なし。docs/decisions/pros.md の「## 2026-12-16（CHAT-1216-RSC-72〜74、11月分の残りの使い道）」は RSC-72 が作った（cloudflare にある）

### 種別の実装（work/1216-rsc-73、1d27a753dd）

- **research_candidates.py には足さず、別のファイル scripts/research_review.py にした**（指示文の「同じ置き方の別のスクリプト」。research_candidates.py に種別を足すと、未マージの work/1215-rsc-en と同じ `parse_args`・`main` を変えるため）。種別の記号は **X**（U・V・W は未マージのブランチで使用）
- (1) 仕分け
  - 入力 scripts/review_767_input.json: #767 の本文の表（新しい指摘134件・前回と同じ32件、計166件）を `--prepare` で読み、指摘ごとに、リポジトリの生成 HTML から指摘の文字のあたりの見えている文字（700字まで）と、近い動画 ID（2つまで）、ページの h1、生成スクリプトを足した。166件とも指摘の文字がページで見つかった
  - 例 scripts/review_767_example.md: docs/decisions/site-review.md の CHAT-1113-TYP-03〜07 の節と、#682 の仕分け・回答のコメント4件
  - 実行時に、14タブ（放送対局【3】【2】・タイトル・良栄・最強戦・ABEMA【2】【3】・プロ・連盟プロ以外・別名・書籍・記事・プロテスト・Mつく）を読み取り専用の鍵（SHEETS_READER_SA_KEY、readonly のスコープ）で読み、動画 ID（5点）・日付・3字以上の語（1点）で2点以上の行を、指摘ごとに6行まで候補として渡す（無関係な行もあると伝える）
  - 同じページの指摘をまとめて1要求（8件まで）。166件で40要求
  - 「他の対局」欄の期と日付の食い違いは「判断が要る」にし、理由の頭に「まとめ: 他の対局の日付」と書かせる（1つの論点として数える）
- (2) 説明文の点検: houou/forecast/index.html（埋め込みの JSON は省く）・assets/houou_forecast.js・scripts/houou_forecast_calc.js・generate_houou_pages.py の昇降級予測の節・docs/notes/houou-forecast-eval.md を1要求で渡す（約11万字）
- 費用の見込み: 1要求の最大（入力は字数、出力は上限のトークン）で上限を超えるなら呼ばずに止める。ワークフローの30分の手前（24分）で止める
- ワークフロー: research-candidates.yml の選択肢に X を足し、X のときは書き込み用の Google 認証を飛ばし、research_review.py を呼ぶ（targets が「forecast」なら (2)）
- テスト: scripts/tests/test_research_review.py（15件）。全体 OK（skip 1）、JS 254件 OK

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 247f0daa）: https://github.com/retroeater/mj-logs/tree/main/guide/247f0daa

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0f44813d.md

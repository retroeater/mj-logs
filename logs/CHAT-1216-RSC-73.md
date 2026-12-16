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

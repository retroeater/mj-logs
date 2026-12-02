# CHAT-1202-PRP-45

- 着手日時: 2026-12-02
- 対象issue: #654
- ブランチ: work/1101-prp-pub
- 着手時HEAD: 1f57d9cec

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチで、AI 検索の選手のカードの行き先を pro/ に向け、名簿を在籍者の全員に広げ、llms.txt に AI 検索の句を足す
Chat-Ref: CHAT-1202-PRP-45
マージ: 判断待ちで止まる（このブランチのマージは pro/ の公開で、別の指示で行う）
貼る時機: CHAT-1202-AIC-57 のマージの後（cloudflare 782b0966c に入っている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1101-prp-pub の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（pro/ の公開のブランチで、公開の前に入れる変更を重ねているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込む（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。
取り込みの衝突: 生成ページと docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。`workers/ask/` の衝突は、cloudflare の形（AIC-57 の `playerTextProblems()`・定数 `SAIKYO_TIMES`・`LATEST_WORD`、テスト `workers/ask/test/player.test.mjs` を含む）を土台にして、公開のブランチの変更を通し直す（2026-11-30 の O7 の決定）。ほかの文書で両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。origin/cloudflare に 782b0966c が含まれ、CHAT-1201-PRP-44 のログの `## 報告` の状態が「判断待ち」であることを確かめ、違えば止まる。

## 目的
pro/ の公開に合わせ、AI 検索（mj-ask、#654）の変更を公開のブランチに入れる。公開のマージで本番に入る（Worker にはプレビューが無いので、本物の答えは公開のマージの後にしか見られない）。

### 決定（平野さん）
- K1（S24・T4 も同じ。2026-11-30）: AI 検索の選手のカードは、成績の答えは今のまま個人成績のページへ。個人成績のページが無い在籍者と、予定の答えだけ pro/ の個別ページへ（docs/decisions/pros.md に記録済み）
- 質問52（2026-12-01）: AI 検索の名簿に在籍者の全員を足し、5大会に記録の無い在籍者でも「記録がありません」の趣旨で答えられるようにする。姓だけの質問の候補の数が変わるので、前後を表にする（docs/decisions/pros.md に記録済み）
- K10・E4（2026-11-30）: `llms.txt` の連盟プロの行に、AI 検索で選手の記録・今後の予定を質問できる旨を足す。AI 検索の変更と同時（docs/decisions/pros.md に記録済み）
- 個別ページから渡した選手名は、質問に選手名が無いときだけ使う（別の選手名のある質問・選手の質問でないものには使わない。2026-11-30、docs/decisions 未記録）
- CHAT-1201-PRP-44 の判断待ちへの回答（2026-12-01）: iPhone の Safari で、固定した見出しより上（時刻・電池の帯の裏）に行が透けて見えるのは受け入れて直さない（`viewport-fit=cover` は入れない）。行が見出しの下を通り抜ける間に線が2本見えるのも受け入れて直さない。チャット側が平野さんのスクリーンショットで、時刻の文字が行の写真に重なっているのを見て、見立て (A)（帯の裏の透け）と判断した
- PRP-43 で足した見出しの下の線は、チャット側が Chrome で確かめた（平野さんへの確認は上の PRP-44 の回答で済み）

### 前提（チャット側。平野さんの決定ではない）
- AIC からの伝言（2026-12-02）: AIC-57 は cloudflare 782b0966c にマージ済み。変えたのは `workers/ask/src/ask.mjs` の `playerTextProblems()` と定数 `SAIKYO_TIMES`・`LATEST_WORD`、テストは `workers/ask/test/player.test.mjs`。`workers/ask/` の持ち主は AIC
- AIC からの伝言（2026-12-02）: 12/02 8:37〜11:43 JST、cloudflare の push に Workers Builds が走らず、mj-ask の本番には AIC-57 がまだ入っていない見込み。この指示では本番の AI 検索を確かめない（`/api/ask/*` に要求を送らない）ので、確かめは不要
- 名簿・カードの組み立ては `workers/ask/src/ask.mjs`（`playerLead()` の周り）と、生成物（`workers/ask/` の `data.json` 等）を作るスクリプトにまたがる見込み（要確認。開いたファイル・関数をログに書く）
- 選手のカードの「ほか 1名」が紛らわしい件と、カードの丸が写真でなく頭文字になる件は、この指示では直さない（次の指示で、Code にカードのコードを読ませてから平野さんに聞く）。この指示の作業中に原因が分かったら、ログに書くだけでよい

## 手順
1. 取り込みと確かめ: origin/cloudflare を取り込み、上の前提を実物で確かめる（食い違えば止まる）。`git branch -r --no-merged origin/cloudflare` の各ブランチと、変えるファイルの重なりを見る。CHAT-1201-PRP-44 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1202-PRP-45` を足す
2. K1 と質問52 を入れる。カードの行き先の規則（成績の答え → 個人成績のページ／個人成績のページの無い在籍者と予定の答え → pro/ の個別ページ）と、名簿の拡大（記録の無い在籍者は「記録がありません」の趣旨）を、`workers/ask/` のテストで確かめる（`node --test 'workers/ask/test/*.test.mjs'`。直す前のコードで新しいテストが落ちることも確かめる）。姓だけの質問の候補の数の前後の表を、名簿の件数の前後とあわせてログに書く（姓の例は、同じ姓の在籍者が多いものと、記録の無い在籍者だけに当たるものを含める。表に選手の属性〈支部・入会期・性別など〉は書かない）
3. K10・E4 の句を `llms.txt` の連盟プロの行に足す（手書きのファイル、#161）。生成物を作り直す必要があれば作り直し、差分を確かめる

## 止まる条件
- 前提が実物と食い違う
- 名簿を広げると、ほかの大会の答え（記録のある選手の答え・一覧の答え）が変わる、または既存のテストが落ちる（変わった答えとテストを全部ログに書いて止まる）
- 名簿の拡大で、`data.json` などの生成物の大きさが Worker の上限（docs/notes/ask-worker.md など、正のある文書の値）に近づく（大きさの前後をログに書いて止まる）
- 作り直しの差分に、この3点と、取り込み・シートの新しいデータで説明できる変化のほかが出る（想定外の行を全部ログに書いて止まる）
- 未マージの work/ ブランチ（AIC の続きを含む）が `workers/ask/` の同じ関数を変えている、または取り込みで衝突し、上の「取り込みの衝突」で解けない（同じファイルの別の箇所なら止まらずにログに書く）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、姓だけの質問の候補の数の前後の表の要約と、公開のマージの後に本番で聞く質問の案（記録の無い在籍者・予定の答え・成績の答えのカードの行き先を1問ずつ。同じ読み・綴りの別人がいる名前を1問入れる）を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1202-PRP-45.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1202-PRP-45.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: なし
- マージ: 未
- issue: #654
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e3b6fc60）: https://github.com/retroeater/mj-logs/tree/main/guide/e3b6fc60

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3b6fc60/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3b6fc60/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3b6fc60/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3b6fc60/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3b6fc60/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3b6fc60/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e3b6fc60.md

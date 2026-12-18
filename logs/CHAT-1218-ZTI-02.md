# CHAT-1218-ZTI-02

- 着手日時: 2026-12-18
- 対象issue: なし
- ブランチ: work/1218-zti
- 着手時HEAD: a5ecf70f24

## 指示

【Claude作成】Claude Code 向け指示：鳳凰戦の個人成績で、「全体」の順位に鳳凰位を1位として数える
Chat-Ref: CHAT-1218-ZTI-02
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1218-ZTI-01 のマージは済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-zti を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
鳳凰戦 個人成績の「リーグ」のタブの吹き出しの「全体 x位/y人」で、今は数えていない鳳凰位を1位として数える。あわせて CHAT-1218-ZTI-01 の判断待ちに答えを入れて閉じる。

### 決定（2026-12-18、平野さん）
- CHAT-1218-ZTI-01 の「判断が必要なこと」（後期のあいだの扱い）への答え: 「鳳凰」シートで 43期後期の B 以下の順位を入れるのと、43期の A1・A2 の行を「表示」Y にするのは同じ時期。後期のあいだの扱いは直さない
- 鳳凰戦の「全体の順位」「全体の人数」に鳳凰位を数え、鳳凰位を全体の1位にする（ほかの選手は鳳凰位のいる期でそれぞれ1つ下がり、全体の人数は1増える）。docs/notes/houou-top.md の成績 JSON の項の「鳳凰位は数えない」を置き換える
- 鳳凰位の選手の吹き出しにも「全体 1位/○人」の行を足す（今の2行「42期」「鳳凰位」の下に）
- マージは、下の「止まる条件」をすべて満たすときに限り、プレビューを見ずにしてよい（単独の問いで承認）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が読んだ実物（2026-12-18、ZTI-01 のマージ後の origin/cloudflare）:
  - `scripts/lib/results.py` の `standings()`（94行目〜）は docstring に「鳳凰位は数えない」とあり、ZTI-01 で足した `pending` の人数（`scripts/generate_houou_pages.py` 774行目付近の関数）も鳳凰位を数えない
  - `assets/league.js` の `tipLines()`（1258行目付近）は、順位の無い行（`r[3] === null`、鳳凰位の行）では2行だけを返し、「全体」の行は `r[9]` があるときだけ出す
- チャット側の判断: 進行中の期（pending）の吹き出し「鳳凰位（進行中）」には「全体」の行を足さない（進行中の行はほかのリーグも「全体」を出していないため）。進行中の期の前期の「全体」の人数・順位には、pending の鳳凰位も数える（積み上げ棒と同じ数え方にするため。要確認）
- チャット側の判断: 変えるのは鳳凰戦だけ。女流桜花・WRC の生成物は変えない（共有の関数を変えるなら、大会ごとに切り替える）
- 見込み: 石立岳大さんの 43期前期の吹き出しは「全体 49位/574人」から「全体 50位/575人」になる（要確認。43期前期に鳳凰位の在籍者が1人として）

## 手順
1. CHAT-1218-ZTI-01 のログの `## 報告` を、状態「完了」、「判断が必要なこと」を「なし（回答: 2026-12-18 平野さん。43期後期の B 以下の順位の入力と A1・A2 の行の「表示」Y は同じ時期なので、後期のあいだの扱いは直さない）」に直し、決定を docs/decisions/houou.md に足す（ZTI-01 の節）
2. `git branch -r --no-merged origin/cloudflare` の各ブランチが `scripts/lib/results.py`・`scripts/generate_houou_pages.py`・`assets/league.js`・それらのテストの同じ関数・行を変えていないか確かめる。`standings()` と pending の人数の関数の参照箇所を洗い出してログに書く
3. 先に受け入れ条件の検査（Python の `scripts/tests/`、JS の `scripts/tests/js/`）を足し、直す前のコードで落ちることを確かめてから直す。docs/notes/houou-top.md の該当の記述も置き換える。直した後、直す前（その時点の origin/cloudflare）と直した後で `houou_pages` と女流桜花・WRC の生成物を同じ時間帯に作って比べ、変わったファイルの数・変わった行の種類ごとの数を表にし、石立岳大さんの 43期前期の前後の値と、鳳凰位の行の値を出した期の数をログに書く。self-review.md のとおりレビューを受けてからマージする

## 止まる条件
- 前提に書いた関数・行の実物が食い違う
- テスト（`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js`）が1つでも通らない、または足した検査が直す前のコードで落ちない
- 直す前と直した後の生成物の差分に、次のほかの変化がある（直す前と直した後で同じシートを読んでいて、シートの変化と説明できる差分は除き、除いたものを全部ログに書く）: (a) `houou/results/*.json` の鳳凰位のいる期の行の「全体の順位」「その期の全体の人数」（rows の各行の最後の2つの値、docs/notes/houou-top.md の成績 JSON の項）が、それぞれちょうど1増える (b) 鳳凰位の行の最後の2つの値が「1」と「その期の全体の人数」になる (c) `assets/league.js` の `tipLines()` の、鳳凰位の行に「全体 1位/○人」を足す変更
- 女流桜花・WRC の生成物が1件でも変わる
- 石立岳大さんの 43期前期の全体の順位・全体の人数が、直す前の値からそれぞれちょうど1増えない
- 吹き出しの行の数が、鳳凰位の行で3行、それ以外の行で直す前と同じにならない
- 未マージの work/ ブランチが〈scripts/lib/results.py の standings()・scripts/generate_houou_pages.py の pending の人数の関数・assets/league.js の tipLines()〉の同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（止まる条件に1つでも当たればマージしない）
- 決定は docs/decisions/houou.md に足す
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-ZTI-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1218-zti
- ログ: https://github.com/retroeater/mj/blob/work/1218-zti/docs/logs/CHAT-1218-ZTI-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-zti
- 確認用URL:
- マージ:
- issue: なし
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a5ecf70f）: https://github.com/retroeater/mj-logs/tree/main/guide/a5ecf70f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c30ee263.md

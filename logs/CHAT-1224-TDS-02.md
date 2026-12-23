# CHAT-1224-TDS-02

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1223-tds
- 着手時HEAD: f179715bd5

## 指示

【Claude作成】Claude Code 向け指示：個人成績の説明文の「タイトル保持者」と「最高到達」の書き方を直し、work/1223-tds を最新の cloudflare に合わせる（CHAT-1223-TDS-01 の続き）
Chat-Ref: CHAT-1224-TDS-02
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1223-TDS-01 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-tds を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-tds の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。前の指示の続きなので、日付の違う work/1224-tds は作らず、work/1223-tds を続けて使う。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手ごとの説明文で、タイトルと最高到達を平野さんの決めた形にする。あわせて、止まっている間に大きく進んだ cloudflare を作業ブランチに取り込み、マージできる状態にする。
決定（2026-12-23〜24、平野さん）

* タイトル保持者は「現鳳凰位」「現女流桜花」と書く（TDS-01 の仮置き「現在鳳凰位」「現在桜花」を置き換える）
* 最高到達（WRCリーグ・WRC-Rリーグ）は次の形にする（TDS-01 の仮置き「期と回数を省く」を置き換える）
   * 優勝があるとき: 「第x期優勝」
   * 優勝が無くて2〜4位があるとき: 「第x期2位・第y期2位」（一番上の順位を、あるだけ並べる）
   * 優勝も2〜4位も無いが予選通過があるとき: 「予選通過n回（a期・b期・c期）」。1回以上はすべて同じ形
   * どの形でも、前に「最高到達は」を付けない（上の形だけを書く）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断（決定の細部）:
   * 保持者の例: 「白鳥翔の鳳凰戦の成績。現鳳凰位、…」。保持者でない選手の「現在A1リーグ」は今のまま
   * 最高到達の例: 「第15期優勝」「第12期2位」「予選通過2回（11期・9期）」「予選通過1回（7期）」。説明文の中の位置と区切りは TDS-01 の実装のまま
   * 優勝が2回以上なら、2〜4位と同じく並べる（「第9期優勝・第3期優勝」）。期は新しい順
   * 予選通過が4回以上のときは、画面と同じく新しい3期までにして「等」を付ける（「予選通過5回（20期・19期・14期 等）」）
   * 届いていない選手は、今のとおり最高到達の項目を出さない
   * 直すのは説明文だけ。画面に出ている最高到達の文字と、成績 JSON の `best` は変えない。優勝・2〜4位が4回以上で `best` の期が「等」で省かれる選手は今はいない（2026-12-23 に両大会の全員分で確かめた）ので、その場合は `best` にある期までを並べ、`簡略化:` のコメントを残す
* TDS-01 のもう1つの仮置き（終わった期の成績が無い49名にも末尾の「期ごと・節ごとの得点と順位を掲載。」を出す）は、平野さんに示して変更の指定が無かったので、今のままにする
* 2026-12-24 02時ごろの時点で、作業ブランチは cloudflare から 481 コミット遅れている。取り込むと `assets/league.js`・`scripts/generate_saikyo_pages.py`・`houou/race/index.html`・`docs/decisions/` の3ファイル・`sitemap-pages.xml`・`sitemap-saikyo.xml` で衝突する。チャット側が見た範囲では、コードの2か所はどちらも両立する:
   * `assets/league.js`: `module.exports` の行に、両方が名前を足している
   * `scripts/generate_saikyo_pages.py`: cloudflare は `top_head` を `saikyo_scripts(asset)` に替え、この指示の側は `menu_meta(...)` を新しい title・説明文に替えている
* 取り込んだ後は、ページが読むのは `*.min.js`（docs/notes/static-generation.md）。`assets/league.js`・`assets/saikyo.js` の変更は、`scripts/build_js_min.py` で `*.min.js` にも反映する
* 女流桜花は 2026-12-23 に第21期の決定戦が終わったので、保持者がシートの更新で変わりうる。名前は焼き付けない

手順

1. origin/cloudflare を取り込み、衝突を解く。生成物は手で混ぜず、再生成で作り直す
2. 説明文の書き方を決定の形に直し、テストを足す・直す（保持者は鳳凰戦と女流桜花、最高到達は優勝1回・優勝2回・2〜4位・同じ順位が2回・予選通過1回・3回・4回以上・届いていない、の各形。「最高到達は」が説明文に出ないことも）。両大会の成績 JSON の全員分を通し、出た形ごとの件数と例をログの表に書く。`*.min.js` も作り直す
3. TDS-01 の手順2 と同じ6ページを再生成して差分を確かめ、テスト・検査・自己レビューまで済ませる。TDS-01 の決定の記録（docs/decisions/seo-bing.md）に上の決定を足し、仮置きの記述を置き換える。CHAT-1223-TDS-01 のログの状態に「続き: CHAT-1224-TDS-02」を足して止まる

止まる条件

* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行、上の「前提」のコードの2か所を含む）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 取り込んだ後の cloudflare との差分に、次のほかの変化がある: TDS-01 と この指示のコード・テスト・docs・ログ、`*.min.js`、`houou/race/index.html` と `saikyo/index.html` の title・description・og:description・`.mj-lead`、sitemap の lastmod、アセットの版など再生成のたびに変わる既知の行、シートの変更で説明できる行
* og:title・h1・静的な HTML の canonical・パンくず・画面の最高到達の文字のどれかが変わる
* cloudflare の側で、TDS-01 と同じ title・説明文が別の決定で変わっている
* 未マージの work/ ブランチが、変える関数の同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め、外したものと理由を報告に書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-TDS-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a0e053f9.md

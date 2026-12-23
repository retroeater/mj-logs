# CHAT-1224-TDS-03

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1223-tds
- 着手時HEAD: 7585874c17

## 指示

【Claude作成】Claude Code 向け指示：個人成績の説明文の「現鳳凰位」「現女流桜花」を、「タイトル」シートの最新の優勝者から取る形に直す（CHAT-1224-TDS-02 の続き）
Chat-Ref: CHAT-1224-TDS-03
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1224-TDS-02 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-tds を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-tds の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。前の指示の続きなので、日付の違う work/1224-tds は作らず、work/1223-tds を続けて使う。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
決定戦で保持者が替わった後も、前の保持者の説明文に「現女流桜花」「現鳳凰位」と出る誤りを、マージの前に無くす。
決定（2026-12-24、平野さん）

* CHAT-1224-TDS-02 の「判断が必要なこと」（保持者が切り替わる時機）は、先に直してからマージする（A案）
* 保持者は「タイトル」シートの最新の優勝者から取る。前の保持者には「現〜」を出さない

前提（チャット側。平野さんの決定ではない）

* チャット側の判断（決定の細部）:
   * 最新の優勝者の説明文は、リーグの項目の位置に「現鳳凰位」「現女流桜花」だけを書く（「現在Aリーグ」などは並べない）
   * 最新の優勝者でないのに、今の決め方で「鳳凰位」「桜花」の席になる選手（前の保持者）は、リーグの項目ごと省く
   * ほかの選手の「現在○リーグ」は今のまま
   * 直すのは説明文だけ。画面の名前の面のチップ・「最近見た選手が無いときの1件」・AI 検索・連盟プロの個別ページの表示は変えない
   * 「タイトル」シートを読めないなどで優勝者が分からないときは、誰にも「現〜」を出さない（席の行で代用しない）
* 今の作り: `assets/league.js` の `playerDescription()` は `currentLeague()` の結果が「鳳凰位」「桜花」なら「現〜」と書く。これは成績のシートの席の行（期 N の行は第 N−1 期の優勝者が迎えた期）から来るので、次の期の行が入るまで替わらない
* 使えそうな既存の関数: `scripts/generate_houou_pages.py` の `load_champions()`（「タイトル」シートの優勝者。今は鳳凰戦だけで呼ぶ）。`CONTEST.name` が「女流桜花」の行に合うかは（要確認）
* 生成時にページへ渡す `houou_current` は `scripts/generate_pro_pages.py` も読んでいる。形を変えるなら、そちらが壊れないことを確かめる
* 第21期女流桜花の決定戦は 2026-12-23 に終わり、報道では高宮まりが優勝（前の保持者は清水香織）。2026-12-24 02時半ごろの時点で title/ouka/21.html はまだ無い。シートへの入力は平野さんが行うので、Code はシートに書かない。名前はコードに焼き付けない
* 作業ブランチは、2026-12-24 02時半ごろの時点で cloudflare から 43 コミット遅れている

手順

1. origin/cloudflare を取り込む
2. 保持者の取り方を決定の形に直し、テストを足す（最新の優勝者が A などのリーグの選手・前の保持者・防衛した保持者・リーグの選手・優勝者が分からないとき。鳳凰戦と女流桜花の両方）。直す前のコードで落ちることも確かめる。`*.min.js` も作り直す
3. 鳳凰戦・女流桜花・WRCリーグ・WRC-Rリーグ・JPMLリーグ・最強戦のページを再生成して差分を確かめ、テスト・検査・自己レビューまで済ませる。「現〜」が出た選手の名前と、もとにした「タイトル」シートの期をログに書く（第21期女流桜花の優勝者が入っていたかも）。決定を docs/decisions/seo-bing.md の TDS の節に足し、食い違う記述（docs/notes/houou-top.md を含む）を置き換える。CHAT-1224-TDS-02 のログの状態に「続き: CHAT-1224-TDS-03」を足して止まる

止まる条件

* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 取り込んだ後の cloudflare との差分に、次のほかの変化がある: CHAT-1223-TDS-01・CHAT-1224-TDS-02 とこの指示のコード・テスト・docs・ログ、`*.min.js`、`houou/race/index.html` と `saikyo/index.html` の title・description・og:description・`.mj-lead`、`houou/players/index.html` と `ouka/players/index.html` に渡す保持者のデータ、sitemap の lastmod、アセットの版など再生成のたびに変わる既知の行、シートの変更で説明できる行
* 画面に出る文字が、上の `.mj-lead` のほかに変わる
* 未マージの work/ ブランチが、変える関数の同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め、外したものと理由を報告に書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-TDS-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4a89d7f9.md

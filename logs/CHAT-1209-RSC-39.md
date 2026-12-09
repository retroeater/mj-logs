# CHAT-1209-RSC-39

- 着手日時: 2026-12-09
- 対象issue: #729
- ブランチ: work/1209-rsc
- 着手時HEAD: 9133c11b6

## 指示

【Claude作成】Claude Code 向け指示：楽天ブックスの CD 検索で、CD を出している在籍の連盟プロの候補を一覧にする（調べものの種別を作業ブランチで足し、作業ブランチで起動する） Chat-Ref: CHAT-1209-RSC-39 マージ: 判断待ちで止まる（コードは作業ブランチに残す。結果を見てから、種別を残すか一度きりで捨てるかを平野さんが決める） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-rsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-rsc を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の個別ページの CD の面（#729、PRP の系列）のために、CD を出している在籍の連盟プロとその盤を、楽天ブックスの CD 検索 API で洗い出し、「CD」シートの見出しに合わせた候補の一覧をこのログに書く。平野さんが確かめてシートに入れる。楽天に無い盤・参加した盤（コンピレーション等）は、この結果を見た後にチャット側が Web 検索で補う（この指示では扱わない）。
決定（2026-12-09、平野さん）

* 調べ方は「楽天ブックスの CD 検索 API で在籍の連盟プロを全員ひく（Claude API は使わない）→ 出なかった盤・参加した盤をチャット側の Web 検索で補う」の順にする
* コードの変更はマージせず「判断待ちで止まる」。結果（一覧）を見た後に、種別を残す（新しい CD を定期的に拾う）か一度きりで捨てるかを決める

前提（チャット側。平野さんの決定ではない）

* 依頼元は PRP のチャット（2026-12-09 の伝言）。対象は CD だけ（DVD・Blu-ray は扱わない）。平野さんが挙げた例は灘麻太郎・武田雛歩。済みは岡田紗佳「国士無双LOVE」（満貫Ver.、JAN 4943674447381。「CD」シートに入っている）
* 「CD」シート（ブック「R_辞書・書籍・CD・記事・所属」、docs では R_その他）の見出しは `JAN｜原題｜タイトル｜登録名｜発売日｜URL｜表示｜備考`（2026-12-09 時点、伝言による。要確認。シートは読まなくてよい）。CD の仕組みの正は docs/notes/pro-pages.md「個別ページ」9.（CD）と docs/notes/books-covers.md「CD」で、CHAT-1209-PRP-133 で入る見込み（2026-12-09 の mj-logs の版には無かった。要確認。無ければ伝言の内容で進めてよい）
* 「在籍」は pro/ の生成が使う選手マスタの在籍の判定と同じにする（どの関数・列かは要確認。`generate_pro_pages` などの読み方を探して使う）
* コンテナには楽天・シートの鍵が無く、`openapi.rakuten.co.jp` にも届かない（docs/notes/cloud-sessions.md「ネットワーク」「鍵」）。鍵は Actions の Secret（`RAKUTEN_APPLICATION_ID`・`RAKUTEN_ACCESS_KEY`、docs/notes/books-covers.md）
* 新しいワークフローは既定のブランチに無いので、マージ前に起動できない（.claude/rules/workflows.md）。そこで、既定のブランチにある `research-candidates.yml`（`scripts/research_candidates.py`、docs/notes/research-candidates.md）に、Claude API を使わない種別（D と同じ扱い。名前は空いている文字、H の見込み）を作業ブランチで足し、`gh workflow run research-candidates.yml --ref work/1209-rsc` で起動する案（チャット側の案。実物に合わせて、より小さく安全な形があれば変えてよく、変えたら理由をログに書く）
* 楽天の CD 検索の API（BooksCD の Search。エンドポイントの版・項目・1秒あたりの上限は要確認。書籍の `BooksBook/Search/20170404` と同じ鍵の渡し方の見込み）を、在籍の人ごとに `artistName` で1回ずつ呼ぶ。応答から JAN・題・アーティスト名・発売日・レーベル・商品の URL を取る
* 同姓同名の別人の盤が混ざる。チャット側で絞るので、アーティスト名が登録名と一致（空白の有無を無視）した盤を全件書き、部分一致の盤は別の表に分ける

手順

1. 上の前提（在籍の判定の読み方・楽天の CD 検索 API の仕様・research-candidates.yml を `--ref` で起動できること）を実物で確かめ、食い違えばログに書く（進められない食い違いなら止まる）。issue #729 の状態を確かめ、開いていれば着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 種別を足し、ワークフローに楽天の Secret を渡す。候補タブ（R_候補）・「CD」シート・ほかのどのシートにも書かない（結果は実行サマリかジョブのログにだけ出す）。費用は0（Claude API を呼ばない）。テストを足す・直したら、すべて通ることを確かめる。ワークフローの一覧の表（docs/notes/github-actions.md）と docs/notes/research-candidates.md の種別の表に行を足す
3. 作業ブランチで起動し、run のログから次をこのログの `## 経過` に書く:
   * 在籍の人数（数だけ。名前の一覧は書かない）と、API を呼んだ回数・エラーの数
   * 表1（登録名と一致した盤、全件）: `JAN｜原題｜タイトル｜登録名｜発売日｜URL｜表示｜備考` の形。原題は楽天の題のまま、タイトルは販売の文言（【楽天ブックス限定…】など）を除いた案、URL は空、表示は空、備考に楽天の商品の URL・レーベル・楽天のアーティスト名。DVD・Blu-ray が混ざれば除いて、除いた件数を書く
   * 表2（部分一致の盤）: 同じ形。件数が 100 を超えれば先頭 100件と総数
   * 岡田紗佳「国士無双LOVE」（JAN 4943674447381）が表1に出たか（当たり外れの確かめ）、灘麻太郎・武田雛歩の盤が出たか

止まる条件

* 在籍の人数が 0、または選手マスタの全行数と同じ（在籍の判定を取り違えている見込み）
* 楽天の API が認証の失敗・上限のエラーを返した（その時点までの結果をログに書いて止まる）
* `--ref` での起動が 403 になった（平野さんに GitHub の画面の「Run workflow」を頼む旨を書いて止まる。手順は https://github.com/retroeater/mj/actions/workflows/research-candidates.yml）
* 差分が `scripts/research_candidates.py`・`.github/workflows/research-candidates.yml`・テスト・docs/notes/（上の2つの表）・このログの外に出る
* 未マージの work/ ブランチが `scripts/research_candidates.py` か `research-candidates.yml` の同じ関数・節を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。別の箇所なら止まらずログに書く）
* どのシートにも書く処理が動いた
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に「種別を残す（マージ）か一度きりで捨てるか」を書く
* マージは冒頭の「マージ:」の行のとおり（コードはマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-RSC-39.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 72e0ac08）: https://github.com/retroeater/mj-logs/tree/main/guide/72e0ac08

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md

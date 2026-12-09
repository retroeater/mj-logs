# CHAT-1209-RSC-40

- 着手日時: 2026-12-09
- 対象issue: #729
- ブランチ: work/1209-rsc
- 着手時HEAD: ec67414bf（origin/cloudflare を取り込んだ後）

## 指示

【Claude作成】Claude Code 向け指示：楽天の CD 検索（種別 H）の止まる条件を直し、品切れも含めて本実行して一覧を書く（RSC-39 の続き） Chat-Ref: CHAT-1209-RSC-40 マージ: 判断待ちで止まる（コードは作業ブランチに残す。結果を見てから、種別を残すか一度きりで捨てるかを平野さんが決める） 貼る時機: いつでも（CHAT-1209-RSC-39 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-rsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1209-rsc を続けて使う（CHAT-1209-RSC-39 の種別 H のコードがあるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1209-RSC-39 の「判断が必要なこと」1・2 に答え、楽天ブックスの CD 検索（種別 H）を本実行して、CD を出している在籍の連盟プロの候補の一覧（表1・表2）をこのログに書く。品切れ・販売終了の盤も含める。
決定（2026-12-09、平野さん）

* 調べ方は「楽天ブックスの CD 検索 API で在籍の連盟プロを全員ひく（Claude API は使わない）→ 出なかった盤・参加した盤をチャット側の Web 検索で補う」の順（RSC-39 と同じ）
* コードの変更はマージせず「判断待ちで止まる」。結果を見た後に、種別を残すか一度きりで捨てるかを決める（RSC-39 と同じ）

前提（チャット側。平野さんの決定ではない）

* RSC-39 の判断待ち1への答え（チャット側）: 止まる条件「在籍の人数が選手マスタの全行数と同じ」は、チャット側が「選手マスタに在籍でない行がある」と誤って置いた前提によるもの。「プロ」シートは全行が「表示」Y の在籍者だけの表（RSC-39 の dry-run で 1098人・1098行）なので、この条件を外し、「0人なら止まる」だけを残す
* RSC-39 の判断待ち2への答え（チャット側）: `work/1115-rsc-autowrite` は 2026-11-15 にマージしないと決めたブランチで（docs/decisions/automation.md の CHAT-1115-RSC-31〜33 の節）、並行する作業ではない。重なっていても進めてよい（このブランチは触らない）
* 品切れ・販売終了の盤: 楽天ブックスの検索 API は引数 `outOfStockFlag` を付けないと品切れ・販売終了の商品を外す（既定 0、1 で含める。PRP のチャットからの伝言〈2026-12-09〉による。楽天の公式の文書の books-book-search の表。CD の API に同じ引数があるかは要確認。CHAT-1209-PRP-134 で確かめている見込みなので、そのログか `scripts/fetch_rakuten_books.py` の今の版を先に見る）。古い盤（灘麻太郎など）は品切れの見込みが高いので、H の検索に `outOfStockFlag=1` を付ける
* 本実行の待ちは約24〜30分（RSC-39 のレビューでジョブの上限を kind H のときだけ60分にした）。シートは読むだけで書かない（RSC-39 の dry-run で確かめた）
* 「候補の調べもの」の run 47899610594（cloudflare、2026-12-07 19:13 UTC、jobs の無いまま queued）は触らない（ほかの実行は止めていない）

手順

1. `docs/logs/CHAT-1209-RSC-39.md` の `## 報告` の状態の末尾に `/ 続き: CHAT-1209-RSC-40` を足す。楽天の CD の API に `outOfStockFlag` があるかを確かめ（文書・CHAT-1209-PRP-134 のログ・`fetch_rakuten_books.py`）、あれば H の検索に `outOfStockFlag=1` を付ける。無ければ付けずに、その旨と確かめた所をログに書いて進める
2. 止まる条件「在籍の人数が全行数と同じ」を外し、「0人なら止まる」だけにする。試験を合わせて直し、`python3 -m unittest discover -s scripts/tests` がすべて通ることを確かめる。足した・直した試験は、確かめる対象を外すと落ちることを確かめる
3. `research-candidates.yml` を work/1209-rsc で kind H・`dry_run` を外して起動し、run のログから次をこのログの `## 経過` に書く:
   * 在籍の人数（数だけ）・楽天を呼んだ回数・エラーの数・3ページで切った人の数（名前は書かない）・品切れを含めたか
   * 表1（登録名と一致した盤、全件）と表2（部分一致の盤。100件を超えれば先頭100件と総数）を、`JAN｜原題｜タイトル｜登録名｜発売日｜URL｜表示｜備考` の形で（RSC-39 の指示と同じ。備考に楽天の商品の URL・レーベル・楽天のアーティスト名、CD でない盤を除いた件数）
   * 岡田紗佳「国士無双LOVE」（JAN 4943674447381）・灘麻太郎・武田雛歩の盤が表1に出たか

止まる条件

* 在籍の人数が 0
* 楽天の API が認証の失敗・上限のエラーを返した（その時点までの結果をログに書いて止まる）
* 差分が `scripts/research_candidates.py`・`.github/workflows/research-candidates.yml`・`scripts/tests/` の下・docs/notes/research-candidates.md と docs/notes/github-actions.md の H の行・このログと RSC-39 のログの状態の行の外に出る
* どのシートにも書く処理が動いた
* 未マージの work/ ブランチ（`work/1115-rsc-autowrite` を除く）が `scripts/research_candidates.py` か `research-candidates.yml` の同じ関数・節を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる）
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に「種別を残す（マージ）か一度きりで捨てるか」を書く
* マージは冒頭の「マージ:」の行のとおり（コードはマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-RSC-40.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5f6fc0a9）: https://github.com/retroeater/mj-logs/tree/main/guide/5f6fc0a9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5f6fc0a9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5f6fc0a9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5f6fc0a9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5f6fc0a9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5f6fc0a9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5f6fc0a9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md

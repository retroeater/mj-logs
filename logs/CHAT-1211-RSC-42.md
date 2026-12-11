# CHAT-1211-RSC-42

- 着手日時: 2026-12-11
- 対象issue: なし（指示文に issue の指定なし）
- ブランチ: work/1209-rsc（書籍の種別と実行）・work/1211-rsc-log（ログ）
- 着手時HEAD: ad97968ae0（work/1209-rsc）

## 指示

【Claude作成】Claude Code 向け指示：楽天ブックスの書籍検索で「萩原聖人」「鈴木大介」が著者・監修等の本を一覧にする（一度きり。コードは work/1209-rsc に残し、ログだけ入れる） Chat-Ref: CHAT-1211-RSC-42 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（調査だけの指示。ログを work/1211-rsc-log から入れる。work/1209-rsc のコードはマージしない） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-rsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。あわせて、ログだけを入れるため、work/1211-rsc-log の作成と push も許可している。 作業ブランチ: クラウドセッションで実行する。未マージの work/1209-rsc を続けて使う（楽天の検索を research-candidates.yml から作業ブランチで起動できる形が残っているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。ログを入れるブランチ work/1211-rsc-log は origin/cloudflare から新しく作る（手順は同じ節。`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1209-rsc はマージしないので残る 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
連盟プロの萩原聖人・鈴木大介が著者・監修等で関わる本を「書籍」シートに入れるため、楽天ブックスの書籍検索で候補の一覧を作り、このログに書く。平野さんが確かめてシートに入れる。
決定（2026-12-11、平野さん）

* 萩原聖人・鈴木大介が著者・監修等で関わる本を「書籍」シートに入れたい

前提（チャット側。平野さんの決定ではない）

* 調べ方: 楽天ブックス書籍検索 API（`BooksBook/Search/20170404`。呼び出しの条件は docs/notes/books-covers.md「呼び出しの条件」）を、引数 `author` に「萩原聖人」「鈴木大介」を入れて1人ずつ、全ページ引く。品切れ・販売終了も含める（`outOfStockFlag=1`）。Claude API は使わない（費用0）
* 楽天の `author` は「萩原聖人／著」「鈴木大介（将棋）」のように役割や区別が付くことがある（要確認）。部分一致で返るので、同姓同名の別人の本が混ざる見込み（鈴木大介は将棋の九段で、将棋の本が多いはず。同じ名前の別の著者もいる）。絞るのはチャット側と平野さんで、ここでは全件を書く
* 実装は、work/1209-rsc の種別 H（CD）と同じ置き方で、`research_candidates.py` に書籍の種別を足し、`gh workflow run research-candidates.yml --ref work/1209-rsc` で起動する案（チャット側の案。より小さく安全な形があれば変えてよく、変えたら理由をログに書く）。どのシートにも書かない
* 「書籍」シートが読む列は ISBN13・タイトル・登録名・発売日・表示（docs/notes/pro-pages.md「個別ページ」7.）。表はこれに合わせ、楽天の著者表記・出版社・商品の URL を備考に入れる

手順

1. 上の前提（楽天の `author` の引き方・返る著者表記の形・research-candidates.yml を `--ref` で起動できること）を実物で確かめ、食い違えばログに書く（進められない食い違いなら止まる）
2. 書籍の種別を足し（試験が通ること）、work/1209-rsc で起動する。run のログから次をこのログの `## 経過` に書く:
   * 人ごとの件数・楽天を呼んだ回数・エラーの数・品切れを含めたか
   * 人ごとの表（全件）: `ISBN13｜タイトル｜登録名｜発売日｜楽天の著者表記｜出版社｜備考（楽天の商品の URL）`。発売日の新しい順。ISBN13 が空の行はその数も書く
3. work/1211-rsc-log を origin/cloudflare から作り、このログだけを work/1209-rsc から写して cloudflare へマージする（決定の記録は無し。docs/decisions は変えない）

止まる条件

* 楽天の API が認証の失敗・上限のエラーを返した（その時点までの結果をログに書いて止まる）
* 1人の件数が 500件を超えた（引き方を変える案を書いて止まる。表は書いてよい）
* どのシートにも書く処理が動いた
* work/1211-rsc-log の差分がこのログの外に出る
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1211-rsc-log だけ。work/1209-rsc はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-RSC-42.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 479923ed）: https://github.com/retroeater/mj-logs/tree/main/guide/479923ed

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/479923ed/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/479923ed/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/479923ed/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/479923ed/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/479923ed/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/479923ed/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/92d81afb.md

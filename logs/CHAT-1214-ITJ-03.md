# CHAT-1214-ITJ-03

- 着手日時: 2026-12-14
- 対象issue: #415・#654
- ブランチ: work/1214-itj-ask
- 着手時HEAD: 54379323c0

## 指示

【Claude作成】Claude Code 向け指示：AI 検索（Worker mj-ask）で、字体の違う名前を「見つからないときだけ」字体の表で比べ直すようにしてマージする（#415 の2本目） Chat-Ref: CHAT-1214-ITJ-03 マージ: 承認済み（チャットで）。ただし「止まる条件」のマージの条件を1つでも満たさなければマージせずに止まる（答えを変える直しなので、平野さんがこの条件でのマージを単独の問いで認めた。#372 の例外）。戻し方: 本番でおかしな答えが出たら、チャット側がマージのコミットを `git revert -m 1 <マージのコミット>` で戻す指示を出す（`workers/ask/**` の変更なので mj-ask が作り直り、元の照合に戻る）。報告の「マージ」の項に、そのマージのコミットの SHA を書く 貼る時機: いつでも（CHAT-1214-ITJ-01・ITJ-02 は完了しマージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1214-itj-ask を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-itj-ask の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-itj-ask を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
AI 検索で、字体の違う名前（「髙」「﨑」などの異体字、旧字体、簡体字）の問いが「記録は見つかりません」になる件（CHAT-1214-AIC-124 の (3)、12/07〜12/13 に4件）を直す。CHAT-1214-ITJ-01 でサイトに入れた字体の表を Worker に写し、今の照合で見つからないときだけ表で比べ直す。今当たっている答えは変えない。
決定（2026-12-14、平野さん）

* 表の正本はサイト側（`assets/search_match.js` の `VARIANTS`、ITJ-01）。Worker へは生成のときに `workers/ask/` へ写し（`data-*.json` と同じ流れ）、写しが正本と同じことをテストで確かめる
* Worker の照合: 今の照合で見つからないときだけ、表で比べ直す。表の印が「狭い」の字（髙・﨑など）は今と同じ当て方、「旧字体・簡体字」の字（嶋・澤・边・岛など）は名前全体が完全に一致したときだけ当てる。今当たっている答えは変えない（2026-12-07 の「名字だけで1人に決まる問いを変えない」を守る）
* 「髙橋健次」と「高橋健次」は同じ人（シートは平野さんが「高橋健次」に直した。北條恵美・髙橋勇の「良栄」タブの表記も直した）
* シート「別名」の、字体だけ違う3行（日髙志穂・松嶋桃花・髙橋信夫）はそのまま残す
* この指示のマージは「止まる条件」のマージの条件ですべて確かめられたら行う

前提（チャット側。平野さんの決定ではない）

* 今の照合（チャット側が cloudflare 54379323 で読んだ。着手時に確かめ直し、食い違えば止まる）: `workers/ask/src/query.mjs` の `normalize()`（69行。NFKC・空白の除去・小文字・カタカナをひらがな）、`matchNames()`（132行）、`resolveName()`（153行）、`nameCandidates()`（217行）。CHAT-1214-AIC-124 のログ（mj-logs の logs/CHAT-1214-AIC-124.md「(3) 字体の違う名字」と「判断が必要なこと」の (3)）によれば、ほかに `ask.mjs` の `crossName()`・`namesIn()`・`memberMatches()`・`memberNamed()`・`asksPerson()` も同じ `normalize()` を使う（行番号は 85a3265c71 の時点。今の行は実物で取る）。足す場所は、AIC-124 の案2 の「`matchNames()` の後・`memberMatches()`・`memberNamed()`・`namesIn()`」を目安に実物で決めてよい
* AIC-124 の確かめ: `normalize()` に表を足すと、名字だけの問い（頭2字）38件のうち、今1人に決まる14件が候補に変わる。旧字体まで広くそろえると、連盟の外の人の名前が別の在籍者1人に決まる例が出た。この2つをこの指示の回帰の確かめに入れる（AIC-124 の問いの形とデータで作り直す。ログに名前の一覧を書かず、件数だけ）
* 写しの作り方（どの生成スクリプトが `workers/ask/` に書くか、ファイル名）は実物に合わせて選んでよい。`scripts/lib/results.py` の `load_variants()`（ITJ-01）で正本を読めるはず（要確認）。写しは生成物なので手で触らない作りにする
* CHAT-1214-ITJ-02 の走査で、字体だけ違う表記の組は7つあった（mj-logs の logs/CHAT-1214-ITJ-02.md）。そのうち「櫻井良輔」（鳳凰戦・候補）と「桜井良輔」（タイトル・連盟プロ以外）は、同じ人かを平野さんが確かめ中。どちらの表記も今の照合で当たるので、「見つからないときだけ」の比べ直しでは2人がまとめられることはない見込み（要確認。まとめられる経路があれば止まらずにログに書く）
* 書く前にチャット側が見た時点では、`workers/ask/src`・`search_match.js`・`results.py`・`generate_ask_data*` を変える未マージの work/ ブランチは無かった。チャット側が cloudflare 54379323 で `node --test workers/ask/test/*.test.mjs` を回したところ、338件すべて通った
* 本番の質問欄には問いを送らない（1日の上限と記録を使わないため）。確かめはテストと手元の実行（AIC-124 と同じ、偽の fetch と FakeD1 で `ask()` を通す形）で行う

手順

1. #415 にこの指示の着手中のコメントを残す（本文・状態・ラベルは変えない）。`docs/notes/ask-worker.md` の「名前:」の行（照合の順）と「持ち越しの一覧」を読み、「前提」の今の照合を確かめる。
2. 表の写しを生成で `workers/ask/` に書くようにし、Worker の照合に「見つからないときだけ表で比べ直す」を入れる（印で当て方を分ける）。テストを足す（写しが正本と同じ／狭い字・旧字体・簡体字の問いがそれぞれ当たる／旧字体・簡体字は名前全体の完全一致のときだけ当たる／AIC-124 の14件の答えが変わらない／外の人が別の在籍者に決まらない）。足したテストは、変更前のコードでは落ちることを確かめる（写しの一致のテストを除く）。`docs/notes/ask-worker.md` の「名前:」の行と持ち越しの一覧を実物に合わせて直す。
3. CLAUDE.md の自己レビューの後、下の条件を満たせばマージし、`Workers Builds: mj-ask` の check-run を確かめる。#415 と #654 に、入れた Chat-Ref と、AIC の週次の確認（次は 12/21）で見るとよい問いの形（件数と形だけ）をコメントする。

止まる条件

* 「前提」の今の照合（`normalize()` の作り、照合の順）が実物と違う
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が、この指示で変える関数の同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* 字体の表（`VARIANTS`）の形や中身を変える必要が出た（変えずに報告する。表はサイトの正本）
* マージの条件（1つでも外れたらマージせずに止まる）:
   * `node --test workers/ask/test/*.test.mjs` と `python3 -m unittest discover -s scripts/tests` がすべて通る
   * 変更前の照合で当たっている問い（既存のテストと、AIC-124 の名字だけの問い38件）の答えが1件も変わらない
   * 外の人が別の在籍者に決まる例が出ない
   * 差分の範囲が `workers/ask/`・写しを書く生成スクリプトと `scripts/lib/`・`scripts/tests/`・`docs/notes/ask-worker.md`・`docs/decisions/`・`docs/logs/` に収まる
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* マージ後の check-run の失敗は、今回の変更によるものなら止まる。無関係なら原因を報告に書いて残りを進めてよい。`Workers Builds: mj-ask` の結果が15分で出なければ「未確認の項目」に回して完了にする

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（決定は docs/decisions の分野のファイルへ）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-ITJ-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 54379323）: https://github.com/retroeater/mj-logs/tree/main/guide/54379323

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/54379323/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/54379323/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/54379323/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/54379323/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/54379323/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/54379323/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a06857d1.md

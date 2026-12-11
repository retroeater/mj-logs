# CHAT-1211-WKP-48

- 着手日時: 2026-12-11
- 対象issue: #564（#298 は経緯の参照）
- ブランチ: work/1211-wkp-ci
- 着手時HEAD: edf1c0bce5

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1211-WKP-47 の続き。check-assets の paths に docs/ の .html を足してもう一度レビューし、マージする。遅いテストを手元で測って洗い出す（#564・#298） Chat-Ref: CHAT-1211-WKP-48 マージ: 承認済み（チャットで）。条件: (1) テスト（`python3 -m unittest discover -s scripts/tests`）が通る (2) 作業ブランチの確かめは、WKP-47 で済んだ3点（新しいブランチの最初の push で起動しない〈WKP-47 の確かめ〉・`scripts/` を変えた push でテストが回って success〈run 48680792124〉・手動の all〈dry_run〉で楽天・note の取得の段が動かず success〈run 48680809741〉）に加えて、`docs/` の `.html` だけを変えた push で check-assets が起動してテストが回り success になることを実物で確かめる。「ログ・決定だけの push で60秒未満の success」はマージ後の確かめに回す (3) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が `.github/workflows/check-assets.yml`・`.github/workflows/regenerate-page.yml`・判定のスクリプトとそのテスト・docs/notes/github-actions.md の該当の項・CHAT-1211-WKP-46〜48 のログ・docs/decisions だけ (4) `.html` を直した後の差分を新しい文脈のサブエージェントにもう一度レビューさせ、直していない要修正が残らない。1つでも満たさなければマージせずに止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-ci への push、作業ブランチでのワークフローの手動実行、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。CHAT-1211-WKP-47 の work/1211-wkp-ci を続けて使う（未マージ）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1211-WKP-47 の判断待ちに答えが出たので、`docs/` の `.html` の穴を直してマージする。あわせて、check-assets のテストを回す回（約8割）が課金2分のままなので、遅いテストを手元で測って洗い出す（報告だけ）。
決定（2026-12-11、平野さん）

* WKP-47 の自己レビューの要修正（`docs/` の下の `.html` だけを変えた push で check-assets が起動しない）を直す。paths に `'docs/**/*.html'` を足し、冒頭のコメントと docs/notes/github-actions.md の一覧の行も直す。直した後にもう一度レビューを受ける
* マージの条件 (2) の「ログ・決定だけの push で60秒未満の success」は、マージ後の確かめに読み替える（マージの前には構造上起こせないため。外れてもテストを回す側に倒れる作りで、害は課金が少し多くなるだけ）。マージ後、ログ・決定だけの作業ブランチが cloudflare を取り込んで push したときの check-assets の run で、「テストを回さない」と所要（課金1分）を確かめる
* 「1回を60秒未満」をさらに追うため、遅いテストを手元で測って洗い出す（Actions の分は使わない）。テストのコードは変えず、直すかどうかは結果を見て決める（回すテストをパスごとにさらに絞る案・ここで止める案は採らない）
* 上の「マージ:」の行の条件 (1)〜(4) をすべて満たしたら Code が cloudflare へマージしてよい（ほかの問いと分けて聞いた）

前提（チャット側。平野さんの決定ではない）

* WKP-47 の `## 報告` の「判断が必要なこと」の残りは、チャット側が次のように扱う（平野さんの判断を要しないもの）: docs/notes/books-covers.md と docs/notes/pro-pages.md の「週次と手動の all のときだけ取得」の記述は、案D と食い違うなら同じ指示で直してよい（差分の範囲 (3) に `docs/notes/books-covers.md`・`docs/notes/pro-pages.md` を足す。食い違わなければ直さない）。`--no-renames` の検査の当たり方・引用符付きのパスの件は、安全側に倒れるので見送りのまま
* 遅いテストの洗い出し: `python3 -m unittest discover -s scripts/tests` を手元で回し、テストのファイル（またはクラス）ごとの所要を測る（標準ライブラリだけで測る。新しいパッケージは入れない。測り方はログに書く）。上位10件と全体に占める割合、node のテスト（約20秒）の内訳も同じように。所要の大半を占めるものがあれば、速くする案（例: 実データ・大きなファイルを読むテストの共有、重複する生成の省略）を1案1行で `## 報告` の「判断が必要なこと」に並べる。全体に少しずつ遅いだけなら、その旨を書く
* WKP-47 の見込み: 月 約400分減（テストを回さない回が 940回中 152回）。案D は dry_run の all の1回で約2.5分減

手順

1. CHAT-1211-WKP-47 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-WKP-48` を足し、「判断が必要なこと」に回答（`.html` は直す、(2) の2点目はマージ後の確かめに読み替え、60秒未満は遅いテストの洗い出しから、レビューの提案の見送り3件の扱いは上の前提のとおり）を書く。決定を docs/decisions/automation.md に足す
2. `.html` の穴を直し、必要なら docs/notes/books-covers.md・pro-pages.md を直す。新しい文脈のサブエージェントに差分をレビューさせる（往復は2回まで）。`docs/` の `.html` だけを変えた push を起こし、check-assets が起動してテストが回り success になることを確かめる（run の ID をログに書く。確かめの push の中身は後で戻してよいが、戻しの push も check-assets を動かすので回数を最小にする）
3. 遅いテストを手元で測り、洗い出す
4. origin/cloudflare を取り込んで「マージ:」の行の条件を確かめ（確かめた一覧をログに書く）、`git push origin work/1211-wkp-ci:cloudflare` でマージする。#564 にコメントする（本文・状態・ラベルは変えない）。マージ後の確かめ（ログ・決定だけの作業ブランチの push）は、このセッションで起こせれば起こし、起こせなければ「未確認の項目」に書く

止まる条件

* 「マージ:」の行の条件のどれかを満たさない（満たさなかった条件と中身を書く）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が check-assets.yml か regenerate-page.yml の同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで docs/decisions・docs/logs の末尾の追記どうし以外の衝突が出た（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* 遅いテストを測るのに新しいパッケージが要る（入れずに止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。遅いテストの洗い出しの結果（上位と割合・案）を報告に書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-48.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-11 10:4x JST）

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致
- Chat-Ref: `git log --all --grep CHAT-1211-WKP-48` は0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- issue: #564 は open。最後のコメントは WKP-47 の判断待ちで、ほかのセッションの着手中は無い。着手中のコメント https://github.com/retroeater/mj/issues/564#issuecomment-7606933719
- 作業ブランチ: work/1211-wkp-ci（ローカルとリモートが edf1c0bce5 で一致）。ログを単独で push（2b3ce501e2）
- 未マージの work/ ブランチのうち、この指示が変えるファイルを変えているもの:
  - check-assets.yml・regenerate-page.yml・check_assets_scope.py を変えているブランチは無い（WKP-47 の着手時は `work/1210-fcs` が regenerate-page.yml を変えていたが、今は差に無い）
  - docs/notes/github-actions.md: `work/1103-ryo5`・`work/1209-rsc`・`work/1210-fcs`（いずれも別の項）
  - docs/notes/pro-pages.md: `work/1204-prp-nenpyo`（46行目付近）・`work/1210-fcs`（29行目付近）。今回直したのは55行目で、重ならない
- 指示文の記述どうしの食い違い: 「マージ:」の行の (3) の範囲に books-covers.md・pro-pages.md が無い。一方で「前提」は、食い違うならこの指示で直してよいとし、範囲 (3) にこの2つを足すとしている。CLAUDE.md「Chat-Ref」に従って前提の側を採った（`## 報告`「判断が必要なこと」）

### 手順1（WKP-47 のログと決定）

- WKP-47 の `## 報告` の状態に「/ 続き: CHAT-1211-WKP-48」を足し、「判断が必要なこと」に回答の行を足した
- docs/decisions/automation.md に「2026-12-11（CHAT-1211-WKP-48、#298・#564）」の節を足した（995fbd358e）

### 手順2（`.html` の穴と文書）

- 新しい検査 `test_push_paths_cover_test_docs` を足した。check-assets.yml の `on.push.paths` が `TEST_DOCS` の各項と `docs/**/*.html` を含むかを見る。修正前のコードでは FAIL（`'docs/**/*.html' not found in [...]`）
- check-assets.yml: paths に `'docs/**/*.html'` を足し、冒頭のコメントを直した。docs/notes/github-actions.md の一覧の行（push の条件と、テストの読むパス）も直した
- books-covers.md（2か所）と pro-pages.md（1か所）: 「週次と手動の `all` のときだけ」は、案D（作業ブランチの手動の `dry_run` では取得しない）と食い違うので、その旨を書き足した
- `python3 -m unittest discover -s scripts/tests`: Ran 3021 tests、OK。成果物のコミット fd03ca5631

### 手順2（自己レビュー）

新しい文脈のサブエージェントに fd03ca5631 の差分を渡した（観点は paths のグロブの意味と順・修正前に落ちるか・文書と実装の食い違い・コード規約）。要修正は無し:

| 指摘 | 扱い |
|---|---|
| 確かめ: `docs/**/*.html` は docs/ 直下にも深い階層にも当たり、`!docs/**` の後に置いた順で戻る。修正前の yml に差し替えると新しい検査が落ち、HEAD では通る。文書3つは regenerate-page.yml の if と合っている | 意図どおり |
| 提案: `test_push_paths_cover_test_docs` は含まれているかだけを見て、`!docs/**` より後にあるかは見ない（並べ替えで否定に打ち消されても通る） | 見送り（実装に影響しない検査の書き方の提案。docs/notes/self-review.md「収束」に従って直さず、#564 のコメントに移す） |

- 往復は1回で終わり（要修正が無いため2回目は要らない）

### 作業ブランチで起こして確かめた結果

| 確かめ | run | 結果 | 所要 |
|---|---|---|---|
| fd03ca5631 の push（ワークフロー・テスト・docs/notes） | 48693587935 | failure。「共通の部品のテスト」で `scripts/tests/js/calendar.test.js:112`「断られたら「コピーできませんでした」と…」が1件落ちた（`'' !== 'コピーできませんでした'`）。下の「間欠的な失敗」 | 38秒（node のテストで止まった） |
| `docs/` の `.html` だけを変えた push（5d8f4f1746。`docs/logs/CHAT-1211-WKP-48/paths-check.html` を足しただけ） | 48693962782 | success。check-assets が起動し、判定は「テストを回す: テストの読むパスが 8 件変わった」で、`* docs/logs/CHAT-1211-WKP-48/paths-check.html` を「読む」と表示。node 111件 pass、Python 3,021件 OK | ジョブ 90秒（01:54:52〜01:56:22 UTC） |

- このブランチ自身がワークフローや scripts/ も変えているので、`.html` が無くてもテストは回る。`.html` だけで「読む」になることは、判定の出力の `*` の印と `test_paths` の検査で見た
- 確かめ用の `.html` は次の push（取り込みと一緒）で消した。push を1回にまとめるためで、その push も check-assets を動かす

### 間欠的な失敗（calendar.test.js）

- 落ちたテストは、5ms の `tick()`（setTimeout）でクリップボードの Promise の失敗と状態の文の setTimeout 0 を待つ形。手元で15回流して15回とも pass。同じコードに `.html` だけを足した次の run（48693962782）と、取り込み後の run では pass
- WKP-47・WKP-48 の差分はこのテストと assets の JS に触れていない。CI の負荷で 5ms の待ちを取りこぼした間欠的な失敗とみて、テストのコードは変えていない（CLAUDE.md「コード規約」。着手中の issue と無関係）

### 手順3（遅いテストの洗い出し、手元で測った。Actions の分は使っていない）

- 測り方: 標準ライブラリだけで書いた使い捨てのスクリプト。`unittest.defaultTestLoader.discover('scripts/tests')` の後、`TextTestResult` の `stopTest` で「前のテストの終わりからこのテストの終わりまで」を `time.perf_counter()` で記録した（setUpClass などの分も次のテストに入る）。ファイル（モジュール）ごとに足した。node はファイルごとに `node --test <file>` を1本ずつ流して時間を測り、遅いファイルは `--test-reporter=spec` でテストごとの時間を見た。新しいパッケージは入れていない
- Python（手元 34.7秒・35.5秒の2回。CI では 50〜55秒）: 3,021件・152ファイル
  - 上位10件で 76%、上位5件で 59%。0.2秒未満のファイルが 129件
  - 1. test_search_match 7.1秒（21%、4件。うち `SameResultsTest.test_each_index_same_players_same_order` の1件が6.4秒。5つの索引ごとに node を起動し、search.json の全員と代表の語で突き合わせる）
  - 2. test_top_page 4.9秒（14%、111件。最長は `NavTest.test_ask_section_from_the_page` 0.78秒。全 `.html` を glob で読むテストが複数）
  - 3. test_sync_all_logs 3.5秒（10%、16件。テストごとに一時の git リポジトリを作る）
  - 4. test_regenerate 2.4秒（7%、31件）
  - 5. test_pro_filter 2.2秒（6%、24件）
  - 6. test_name_resolvers 1.4秒（4%、5件。3件が各0.5秒）
  - 7. test_title_js 1.2秒（4%）
  - 8. test_convert_x_posts 1.2秒（4%、107件）
  - 9. test_houou_pages 1.2秒（3%、90件）
  - 10. test_player_parts 0.9秒（3%）
- node（手元 13.6秒。CI では約20秒）: 111件・7ファイル。ファイルは並行に走るので、全体の所要は一番長いファイルで決まる
  - live_status.test.js 13.5秒（7件。操作ごとに実時間で 200ms 待つ `wait()`。最長のテストは1件で3.6秒）
  - ime_enter.test.js 5.5秒（`settle()` で 200ms 待つ。1件 0.4〜0.6秒）
  - ほかの5ファイルは合わせて 0.5秒
- CI の「テストを回す」run の内訳（WKP-47 の run 48680792124）: チェックアウト 12秒、検査の段 2秒、判定 1秒、node 20秒、依存 4秒、Python 55秒。60秒を切るには、少なくとも 35秒ほど縮める必要がある
- まとめ: node は live_status.test.js の実時間の待ちだけでほぼ決まる。Python は test_search_match の1件が2割で、残りは全体に少しずつ遅い

### 手順4（取り込みとマージの条件）

- `git merge --no-edit origin/cloudflare`（35コミット、衝突なし）と、確かめ用の `.html` を消すコミットを1回で push（HEAD 9267085420）。check-assets は run 48694412338 で success（ジョブ 96秒、01:58:21〜01:59:57 UTC）
- 取り込み後の手元: `python3 -m unittest discover -s scripts/tests` は Ran 3026 tests、OK。node のテスト 111件 pass
- マージの条件:
  - (1) テストは通る（上）
  - (2) WKP-47 の3点（最初の push で起動しない・run 48680792124・run 48680809741）と、`.html` だけの push（run 48693962782、success）を確かめた。「ログ・決定だけの push で60秒未満の success」は決定どおりマージ後の確かめに回した
  - (3) `git diff --name-only origin/cloudflare...HEAD` は11ファイル: check-assets.yml・regenerate-page.yml・docs/decisions/automation.md・WKP-46〜48 のログ・docs/notes/books-covers.md・github-actions.md・pro-pages.md・scripts/check_assets_scope.py・scripts/tests/test_check_assets_scope.py。books-covers.md・pro-pages.md は前提の側で足した範囲（`## 経過`「着手前の確認」）
  - (4) `.html` を直した後の差分のレビューで、要修正は無し（提案1件は #564 へ移す）
  - 止まる条件: 未マージのブランチで同じ箇所を変えているものは無い。取り込みで衝突は無い。計測にパッケージは入れていない

### マージ

- 再 fetch の後、`git merge-base --is-ancestor origin/cloudflare HEAD` が真であることを確かめ、`git push origin work/1211-wkp-ci:cloudflare` を実行した。範囲は `b1931a0ce2..1ef69ee452`
- 1ef69ee452 の check-runs: Workers Builds の mj・mj-scheduler・mj-ask・mj-pros-redirect がすべて success（ビルドの成否だけ。本番の見え方は確かめていない。今回はワークフロー・scripts/・docs だけで、配信するファイルは変えていない）
- #564 にコメントし、レビューの提案1件をそこへ移した（https://github.com/retroeater/mj/issues/564#issuecomment-7607154057 ）

## 報告

- 状態: 判断待ち / 続き: CHAT-1211-WKP-49
- ブランチ: work/1211-wkp-ci
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1211-WKP-48.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-wkp-ci
- 確認用URL: なし（ページ・生成物は変えていない。ワークフロー・scripts/・docs だけ）
- マージ: 済（1ef69ee452。範囲 b1931a0ce2..1ef69ee452）
- issue: #564
- 判断が必要なこと:
  - 回答（2026-12-11、平野さん。CHAT-1211-WKP-49 の指示文の決定）: 案1・2・4 を採り、案3 は採らない（案1 で node が数秒になれば効きがほぼ無いため）。calendar.test.js:112 も案1 と同じ形（mock.timers）に替える。案4 は作業ブランチの実測で Python のテストの段が10秒以上縮んだときだけ入れる
  - 遅いテストの洗い出しの結果（手元で測った。`## 経過`「手順3」）:
    - Python は手元で約35秒（CI では50〜55秒）。上位10ファイルで76%を占める。test_search_match の1件（6.4秒）だけで約2割、残りは全体に少しずつ遅い
    - node は手元で13.6秒（CI では約20秒）。live_status.test.js の実時間の待ち（13.5秒）だけで所要がほぼ決まる
    - CI でテストを回す run は約93〜97秒。60秒を切るには、さらに35秒ほど縮める必要がある
  - 速くする案（1案1行。どれを採るか、採らないかを決めてほしい）:
    - 案1: live_status.test.js と ime_enter.test.js の実時間の待ち（200ms ずつ）を、node:test の組み込みの `mock.timers` に替える。node は CI で約20秒 → 数秒の見込み。依存は足さない
    - 案2: test_search_match の `test_each_index_same_players_same_order` で、5つの索引ごとに node を起動している形を1回の起動にまとめる。手元の6.4秒のうち、起動と大きな JSON の受け渡しの分が減る
    - 案3: check-assets の同じ段の中で、node のテストと Python のテストを並行に走らせる（ジョブは分けない）。所要は長い方（Python）に寄る。ランナーのコア数しだいで、効く量はまだ測っていない
    - 案4: Python のテストを標準ライブラリだけで2つのプロセスに分けて並行に回す（discover の結果をファイルで二分する）。案3と同じく、ランナーのコア数しだい
    - 案1〜4をすべて入れても60秒を切るかは測っていない。目安は、チェックアウト12秒＋依存4秒＋Python を並行にした分で、Python が30秒を切れば届く
  - 指示文の記述どうしの食い違い: 「マージ:」の行の (3) の範囲に、docs/notes/books-covers.md と pro-pages.md が無かった。「前提」は、案D と食い違えば直し、範囲に足すとしている。食い違っていたので前提の側を採り、直してマージした
  - 間欠的な失敗: `scripts/tests/js/calendar.test.js:112` が、fd03ca5631 の check-assets（run 48693587935）で1回だけ落ちた。テストは 5ms の `tick()` で待つ形。手元では15回とも通り、次の2つの run でも通った。着手中の issue と無関係なので直していない。続けて落ちるなら、案1と同じく実時間の待ちを替える対象にできる
- 未確認の項目:
  - マージ後の確かめ（決定で読み替えたもの）は、このセッションでは起こせなかった。マージの後15分待ったが、cloudflare に docs の外の変更が入らず、取り込む push を作れなかった。ログ・決定だけの作業ブランチが cloudflare を取り込んで push したときの check-assets の run を見る。見るのは「テストを回すかを決める」の段の「テストを回さない: …」の行と、ジョブの所要（1分以内、課金1分）。次にそういう push をしたセッションか、チャット側の朝の報告で、actions/status.md の check-assets の行から確かめる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e1cdd020）: https://github.com/retroeater/mj-logs/tree/main/guide/e1cdd020

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/758a4759.md

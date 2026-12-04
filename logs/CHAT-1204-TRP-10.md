# CHAT-1204-TRP-10

- 着手日時: 2026-12-04
- 対象issue: #692
- ブランチ: work/1203-trp
- 着手時HEAD: 51ce0bad3

## 指示

【Claude作成】Claude Code 向け指示：TRP 系列（TRP-01〜09）の振り返りの申送り（テストの確かめ・規則2つ・#692 へのコメント・記録）
Chat-Ref: CHAT-1204-TRP-10
マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1203-trp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-trp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成物と docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
TRP 系列（CHAT-1203-TRP-01〜CHAT-1204-TRP-09。title/ の「最近見た選手」#236・検索欄の自前の ✕ #706・検索結果の行の形 #709、2026-12-03〜04）の振り返り（Fable 5.2 のレビュー済み）の申送りを行う。機械的に確かめられるものだけを、テスト・規則・issue に落とす。

### 決定（2026-12-04、平野さん）
- 申送りで足すものは下の表の3つ。中身と層はチャット側の案を平野さんが読んで認めた
- 足さないもの（記録にだけ残す）は下の「足さなかったもの」のとおり
- ビルド #459a2dc5 の失敗は、原因を特定できなかった事実として docs/notes/cloudflare.md と記録に残す（調べは、また起きたときに行う）
- マージは、止まる条件を満たせば承認

### 知見 → 選んだ層 → 理由

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 1. TRP-04 で「books/ の検索欄はリニューアル（BKS 系列）の中で自前の ✕ にしてもらう」と決めたが、BKS 系列に渡していない（#706 は閉じた） | issue（#692 にコメント） | 作業の引き渡しで、規則ではない。担当の系列が読む issue に残す |
| 2. TRP-01（33307e393）で `title/search.json` の `p` の行を4つの値にし、`scripts/generate_ask_data.py` が落ちた（PRP 系列が見つけ、CHAT-1204-PRP-55 で直した） | 計算的センサー（テスト）を先に確かめ、足りなければ足す。加えて推論的センサー（docs/notes/self-review.md のレビューの観点に1行） | テストは title/ の検索データと AI 検索のデータ生成の組み合わせを守る。ほかの生成物の JSON（pro/ など）と読む側の組み合わせはテストを網羅できないので、レビューの観点で拾う |
| 3. 実機（iPhone）の結果がチャット側の確かめと食い違ったとき、開き直しを頼む前に直す指示（TRP-05）を出し、Code は何も直さずに終わった（古い版が表示されていた） | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」に1行） | チャット側の手順で、テスト・hook では確かめられない |

### 前提（チャット側。平野さんの決定ではない）
- 知見2のテスト: PRP-55 は「`p` の4つ目の値を受けて捨てる形とテスト1本」を足したと PRP 系列の伝言にある（要確認）。そのテストが、決め打ちの見本でなく、今の生成（`scripts/generate_title_pages.py` が作る検索データの形）と `generate_ask_data.py` の読み取りが合うことを見ているかは Code が実物で確かめる
- docs/notes/self-review.md「渡すもの」の観点には「ほかのページ・ワークフローを壊さないか（共有の定数・関数なら参照元）」がある。足す1行はこれの拡張でよい
- 知見3の文面の案（Code が場所に合わせて整えてよい）: 「実機の結果がチャット側・Code の確かめと食い違ったら、直す指示を出す前に、新しいタブで（`?v=` の値を変えたリンクで）開き直してもらい、アドレスバーの写る画面写真をもらう」
- ビルドの失敗: 平野さんが Cloudflare の画面（Workers & Pages → mj → Deployments のビルド #459a2dc5）を見た結果。cloudflare 595116a（TRP-09 のマージのコミット）、2026-12-04 13:30:24 JST 開始、Initializing 1分27秒・Cloning 12秒・Installing 136ms は成功、Deploying が 2分35秒で失敗（全体 4分15秒、状態は失敗〈Retry build の表示〉で取り消しではない）。ログは4行で、最後は「Executing user deploy command: npx wrangler deploy」。エラー文なし。次のコミット（b7aee6b57）のビルドは成功（TRP-09 のログ）
- chat-routines.md と self-review.md に容量の上限があるかは Code が確かめる（chat-routines.md は冒頭に「容量の上限を置かない」とある）

## 手順
1. 確かめて `## 経過` に書く: 知見2のテストの場所と中身（上の前提のどちらか）／追記先（self-review.md・chat-routines.md・cloudflare.md）の今の内容と、容量の上限があれば残り／#692 の Open/Closed と、books/ の検索欄の ✕ に触れたコメントが既にあるか
2. 知見2: テストが今の生成の形との一致を見ていなければ、見る形に直すか1本足す（`title/search.json` の `p`・`m` の形を変えると落ちることを、形を変えた写しで確かめてログに書く）。docs/notes/self-review.md の観点に「生成物の JSON（`*/search.json` など）の形を変えたときは、読む側（`git grep` で探す。別のページの生成・Worker のデータを含む）を直したか」の趣旨を1行足す（規則と理由の一句だけ）
3. 知見3: docs/notes/chat-routines.md「指示の種類ごとの確かめ」の合う項目（見た目の直し・実機の確かめ）に1行足す（規則と理由の一句だけ）
4. 知見1: #692 にコメントする（本文・状態・ラベルは変えない）。中身: 2026-12-03 の決定で、検索欄の消去の ✕ は books/ を除く7ページを自前の ✕（`.mj-houou-clear`）にそろえた（#706、TRP-04〜07）。books/ は今もブラウザの ✕（`type="search"`）に頼っていて iPhone の Safari では出ない。リニューアルの中で同じ自前の ✕ にする。#692 が Closed なら、books/ のリニューアルを扱う Open の issue を探してそこへ書き、無ければ起票して報告に書く
5. docs/notes/cloudflare.md の合う節に、上の前提のビルドの失敗を事実として1件書く（原因は未確認。同じ形〈Deploying でログ無しの失敗〉がまた起きたら調べる、の一句を添える）
6. 記録: docs/decisions/operations.md に今日の節を足す（下の「記録に書くこと」）。事例（知見1〜3の経過）は docs/notes/handover-archive-2026.md に書く
7. テストを回し、止まる条件を満たせば docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする

### 記録に書くこと（docs/decisions/operations.md）
- 足したもの（知見1〜3と、選んだ層）
- 足さなかったもの:
  - 2回目のレビューの後の直しがレビューを受けないまま判断待ちになるのが毎回起きた件（769306f4d・b6d4d8758・0b63ac33c・6ebc284b5・f26998d65）: docs/notes/self-review.md「収束」の規則どおりの動きで、変えない
  - チャット側の Chrome でウィンドウの幅を変えられず、狭い幅を見ていなかった件: 既存の「書く前に実物で確かめる」の範囲。確かめた幅を報告に書く
  - 始めに handover.md・chat-side-operations.md を一部しか読まなかった件、平野さんへの問いを1回2つにした件: プロジェクトの指示・メモリーに規則がある。同じ規則を重ねない
- ほかの点（事実）:
  - CHAT-1203-TRP-05 は 2026-12-04 の0時台（JST）に発行したが、日付を 1203 とした（CLAUDE.md「Chat-Ref」は発行日）
  - 確かめていない事実を書いた（PRP 系列への伝言の「#706 は pro/ にも当たる見込み」〈pro/ は自前の ✕ を持っていた〉、問いの中の「最強戦の検索も同じ形のまま動いている」「ほかの検索は行の形が多い」）
  - ビルド #459a2dc5 の失敗（上の前提）
- 前回の約束: TRP は新しい系列。2026-12-03（CHAT-1203-PRP-51）に記録のある約束「推奨の根拠にした事実は、問いの前に確かめる」は、上の「確かめていない事実」のとおり守れなかった（約束が過剰だったのではない）
- 約束（次に title/・検索の部品を扱うチャットの振り返りで確かめる）: (a) 生成物の JSON の形を変えた指示で、読む側を洗ったか (b) 実機の結果が食い違ったとき、直す指示の前に開き直しを頼んだか
- 作業中の回答: なし（あれば書く）

## 止まる条件
- 追記先の今の内容と矛盾して判断が要る（同じ趣旨の記述は置き換え・拡張してよい）。容量の上限のある文書で、足すと警告域を超える
- 知見2で、テストを足すのにテスト以外のコード（`scripts/generate_ask_data.py`・`scripts/generate_title_pages.py`）の動きを変える必要がある（テストから呼べる形に分けるだけの変更は、生成物が変わらなければよい）
- 差分が次の範囲を超える: テストとテストを回す設定、docs/notes/self-review.md、docs/notes/chat-routines.md、docs/notes/cloudflare.md、docs/decisions/operations.md、docs/notes/handover-archive-2026.md、ログ。生成物が変わる差分が出たら止まる
- 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えていて、取り込みで衝突する（上の「取り込みの衝突」で解けるものを除く）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）
- マージ後の check-run・run の失敗は、今回の変更による失敗なら止まる。無関係な失敗なら原因を報告に書いたうえで完了にしてよい
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（コメントした issue の番号、足した行の場所を書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-TRP-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手（2026-12-04）

- 0. ログの「指示」欄の末尾の行は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致した
- 作業ブランチ: origin/work/1203-trp は origin/cloudflare の祖先（マージ済み）。ローカルの work/1203-trp（c1d708a6f、origin/cloudflare の祖先）を `git merge --ff-only origin/cloudflare` で 51ce0bad3 へ進めた（docs/notes/cloud-sessions.md「作業ブランチの用意」の「ローカルにあり origin/cloudflare の祖先」）
- 同じ Chat-Ref（CHAT-1204-TRP-10）のコミットとログは無かった。TRP は続きの指示で、識別子の重複の確認は最初の指示で済んでいる
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない

### 手順1: 確かめたこと

- 知見2のテスト: CHAT-1204-PRP-55 の 309a219a7 が `scripts/tests/test_ask_data.py` の `FinalsTest.test_row_with_extra` を足していた。中身は手で書いた `p` の行（`["白鳥翔", "", [[0, 1]], "東京・30期"]` など）を `finals_data` に渡す**決め打ちの見本**で、`generate_title_pages.py` の `build_search_data` を通っていない（前提の後者）。生成の形が変わっても落ちない
- `title/search.json` を読む側（`git grep -n 'title/search.json\|TITLE_SEARCH'`）: `scripts/generate_ask_data.py`（`finals_data`）・`scripts/generate_ask_data_schedule.py`・`scripts/generate_pro_pages.py`（`TITLE_SEARCH`）・`scripts/check_wayhome.py`・`assets/title.js`。今回のテストは表の理由のとおり ask_data の組み合わせだけを守る
- 追記先:
  - `docs/notes/self-review.md`（3835バイト）: 「渡すもの」の観点に「ほかのページ・ワークフローを壊さないか（共有の定数・関数なら参照元）」がある。`check-assets.yml` のサイズの検査の対象外（対象は CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md の4つ）
  - `docs/notes/chat-routines.md`（33021バイト）: 冒頭に「この文書には容量の上限を置かない」。`check-assets.yml` の対象外。「指示の種類ごとの確かめ」に実機の確かめの項目は無い（近いのは「一覧の行の形…」「平野さんが見本…を見て決めた見た目」の項）。`?v=` は chat-side-operations.md の「本番の見え方」の行にチャット側が本番を読むときの規則としてある（平野さんの実機の開き直しの規則ではない）
  - `docs/notes/cloudflare.md`（103454バイト）: 退避先で上限なし（`check-assets.yml` のコメント）。「ビルド成否と本番の確認範囲（check-runs）」の下に「ビルドが Cloning で失敗したとき（2026-10-13）」がある。Deploying の失敗の記述は無い
- #692「書籍のリニューアル」: Open（ラベル「分野: UI/UX」「対象: resource_books」、コメント5件）。コメントは BKS-02（メニューから外す）・BKS-03（楽天のデータを外す）の着手・結果で、検索欄の ✕ に触れたものは無い
- books/ の検索欄: `books/index.html` の `<input type="search" id="books_filter" class="mj-filter-input" …>`。`.mj-houou-clear` は books/ に無い
- 595116a67 の check-runs: `Workers Builds: mj` が completed failure（completed 2026-12-04T04:34:39Z、Build ID 459a2dc5-…）。同じコミットの `Workers Builds: mj-ask` は success

### 手順2: 知見2（テストと self-review.md）

- `scripts/tests/test_ask_data.py` の見本のテスト `test_row_with_extra` を `test_reads_title_generator_output` に置き換えた（037c23448、レビューの後 14443c422）。`test_title_years.py` の `make_taikai` で鳳凰戦の2期（42期: 白鳥翔1位・佐々木寿人4位、41期: 佐々木寿人1位）を作り、`generate_title_pages.build_search_data` の出力（「東京・30期」の4つ目の値を含む）を `json.loads` してそのまま `generate_ask_data.finals_data` に渡し、期・URL・順位を確かめる。生成のコード（`generate_title_pages.py`・`generate_ask_data.py`）は変えていない
- 形を変えた写しで落ちることを確かめた（`git archive HEAD scripts` を scratchpad に展開し、写しのコードだけを書き換えてこのテストを実行。リポジトリは変えていない）:

| 写し | 変えたところ | 結果 |
|---|---|---|
| base | なし | OK |
| prefix | `finals_data` を PRP-55 の前の `for name, _, entries in search["p"]:`（3つの値で受ける）に戻す | FAILED (errors=1) |
| p_shape | `build_search_data` の `p` の行を `[名前, 所属・期, 写真, [[期, 順位]]]` の並びにする | FAILED (errors=1) |
| m_shape | `build_search_data` の `m` の行に5つ目の値（期）を足す | FAILED (errors=1) |

- 置き換え前の見本のテストは生成を通らないため、p_shape・m_shape では落ちない（手で書いた行を渡すだけ）
- `docs/notes/self-review.md`「渡すもの」の観点の「ほかのページ・ワークフローを壊さないか」の次の行に1行足した（32b53a964）

### 手順3〜5

- 手順3: `docs/notes/chat-routines.md`「指示の種類ごとの確かめ」に実機の項目が無かったため、見た目の確かめに近い「平野さんが見本…を見て決めた見た目」の項の次に1行足した（32b53a964）
- 手順4: #692 は Open で、検索欄の ✕ に触れたコメントは無かった。#692 にコメントした（https://github.com/retroeater/mj/issues/692#issuecomment-7404861621 ）。本文・状態・ラベルは変えていない
- 手順5: `docs/notes/cloudflare.md` の「ビルドが Cloning で失敗したとき（2026-10-13）」の後に「ビルドが Deploying でログ無しに失敗したとき（2026-12-04）」を足した（32b53a964。check-run で確かめた事実と、ダッシュボードの申告値を分けて書いた）。レビューの指摘で「マージのコミット」を「マージで入った先端のコミット」に直した（2a8d8458c。595116a67 は親が1つ）

### 手順6: 記録

- `docs/decisions/operations.md` の末尾に「2026-12-04（CHAT-1204-TRP-10）」を足した（このログと同じコミット）
- `docs/notes/handover-archive-2026.md` の申送りの事例の並び（2026-12-03 の申送りの節の次）に「テスト・self-review.md・chat-routines.md の実機の確かめの事例（2026-12-04 の申送り、CHAT-1204-TRP-10）」を足した（32b53a964）

### 自己レビュー（docs/notes/self-review.md）

- 対象: `git diff 51ce0bad3..32b53a964 -- scripts/tests docs/notes`。新しい文脈のサブエージェント（general-purpose）に、指示の目的・CLAUDE.md「コード規約」・観点（目的・既存の形・ほかのテスト・docs の正確さ）を渡した
- 1回目: must-fix なし、nit 3件。(1) `test_title_years.py` の `make_taikai` を使っていない (2) コメントの出典が `TRP-01` の短縮形 (3) cloudflare.md の「マージのコミット」は誤り（595116a67 は親が1つ）。3件とも直した（14443c422・2a8d8458c、operations.md の同じ語も直した）。レビュー側も写しで変異10通りを試し、`p`・`m`・`t` の形の変化と3つの値の受け取りで落ち、`p` の末尾に値を足す互換の変化では通ることを確かめていた
- 2回目（32b53a964..2a8d8458c）: must-fix なし、nit 2件（`import generate_title_pages` の行の位置を動かした、`entries[1].rank = 4` が誰かを読むには並びを読む要がある）。動きに関わらないため直さずに収束とした（「収束」の規則どおり、往復2回）。変異5通りで目的どおり落ちること、`test_title_years` の import でテストが二重に集まらないこと（件数は前後で同じ）を確かめていた
- テスト: `python3 -m unittest discover -s scripts/tests` → Ran 2616 tests, OK（2a8d8458c）

### マージの前の確かめ

- 差分の範囲（`git diff --name-only origin/cloudflare...HEAD`）: `docs/decisions/operations.md`・`docs/logs/CHAT-1204-TRP-10.md`・`docs/notes/chat-routines.md`・`docs/notes/cloudflare.md`・`docs/notes/handover-archive-2026.md`・`docs/notes/self-review.md`・`scripts/tests/test_ask_data.py`。指示の範囲に収まり、生成物は無い
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で、上のファイルを変えているのは work/1203-trp（このブランチ）だけ
- cloudflare への push で起動するのは `regenerate-page.yml`（`regenerate.py --changed`）・`regenerate-sitemap.yml`（`**.html` のみ）・`check-assets.yml`。`python3 scripts/regenerate.py --changed <上のファイル>` は「再生成の対象はありませんでした。」で、シートは読まない
- 再 fetch で origin/cloudflare が da73cb4ce（CHAT-1204-AIC-64）に進み、祖先でなくなったため `git merge origin/cloudflare` で取り込んだ（450e5c6ea）。衝突は `docs/decisions/operations.md` の末尾の追記どうし（cloudflare 側「2026-12-04（CHAT-1204-AIC-64）」、こちら「2026-12-04（CHAT-1204-TRP-10）」）だけで、docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり両方の節を中身を変えずに残した。並べた順は AIC-64 → TRP-10（同じ日付。cloudflare に先に入った節を前に置いた）。解いた後の該当箇所:

```
## 2026-12-04（CHAT-1204-AIC-63）
…
## 2026-12-04（CHAT-1204-AIC-64）
…
## 2026-12-04（CHAT-1204-TRP-10）
…（ファイルの末尾）
```

- 衝突の印は0（`<<<<<<<` などの検索、`git diff --check` は出力なし）。origin/cloudflare との差で消えた行は0。取り込み後のテスト: Ran 2616 tests, OK

### マージ

- `git push origin work/1203-trp:cloudflare`: `da73cb4ce..095539136`（push 直前の再 fetch で `git merge-base --is-ancestor origin/cloudflare HEAD` は真）
- マージ後の run・check-run（095539136）: 公開対象の検査（check-assets.yml）success、`Workers Builds: mj-ask` success（本番。`Preview URL` 無し）、`Workers Builds: mj` success（`Preview URL` あり＝作業ブランチの push のプレビュー）、本番ビルド失敗の検知（check-build-failure.yml）は3回とも skipped。`regenerate-page.yml` は push の paths（`scripts/generate_*.py`・`scripts/lib/**` など）に当たらず起動しなかった
- 本番の `mj` のビルドの check-run は、push から15分（08:00 UTC）待っても付かなかった。このマージで配信の中身は変わらない（`docs/**` は Build watch paths の除外、`scripts/` は `.assetsignore` で公開対象外）。付かない理由はダッシュボードでしか確かめられず、未確認の項目に回した

## 報告

- 状態: 完了
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1204-TRP-10.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: なし（テストと docs のみで、配信の中身は変わらない）
- マージ: 済（095539136。`da73cb4ce..095539136`）
- issue: #692（コメントした。本文・状態・ラベルは変えていない）。足した行: `scripts/tests/test_ask_data.py` の `FinalsTest.test_reads_title_generator_output`（見本のテストと置き換え）、docs/notes/self-review.md「渡すもの」の観点、docs/notes/chat-routines.md「指示の種類ごとの確かめ」の実機の項目、docs/notes/cloudflare.md「ビルドが Deploying でログ無しに失敗したとき（2026-12-04）」、docs/decisions/operations.md「2026-12-04（CHAT-1204-TRP-10）」、docs/notes/handover-archive-2026.md「テスト・self-review.md・chat-routines.md の実機の確かめの事例（2026-12-04 の申送り、CHAT-1204-TRP-10）」
- 判断が必要なこと: なし
- 未確認の項目: 095539136 の本番の `mj` のビルド（push から15分待っても check-run が付かなかった。配信の中身は変わらないマージ。付かない理由はダッシュボードでしか確かめられない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 09553913）: https://github.com/retroeater/mj-logs/tree/main/guide/09553913

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

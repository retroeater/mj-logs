# CHAT-1204-TOP-26

- 着手日時: 2026-12-05
- 対象issue: #101、#654（マージのコメントだけ）
- ブランチ: work/1204-top
- 着手時HEAD: 5001d2a10

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の選手のカードを、写真の索引を待たずに頭文字で先に出し、届いたら写真に替える（F-33、#101）
Chat-Ref: CHAT-1204-TOP-26
マージ: 承認済み（チャットで）。条件: (1) origin/cloudflare を取り込んだ後にテスト（`python3 -m unittest discover -s scripts/tests`）が通り、その中に「写真の索引を待たずに頭文字のカードが出る」「索引が届いたら写真に替わる」を確かめる検査がある (2) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が `assets/top_ask.js`・`scripts/tests/` の検査・docs（`docs/decisions/` を含む）・ログだけ (3) 取り込んだ後の `regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝その時点の origin/cloudflare）で、中身の違う生成物が無い (4) 画面（360px・PC 幅）で、`/pro/search.json` が止まる（応答を返さない）とき頭文字のカードが出たまま、遅れるとき頭文字から写真に替わる、普通に読めるとき写真が出る、の3つを確かめる（問いは送らず、応答の形の見本を流し込んでよい）。1つでも満たさなければマージせずに止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-top の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-top を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-top origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

共通ナビの AI 検索（`assets/top_ask.js`）は、選手のカードを写真の索引（`/pro/search.json`）を読み終えてから出す。待つ時間に上限が無く、読み込みが止まる（失敗も完了もしない）と、答えの文は出ても選手のカードが出ない（CHAT-1203-PRP-53 のレビューの所見 F-33）。頭文字のカードを先に出し、索引が届いたら写真に替える形にして、止まる・遅れる・失敗するのどれでもカードが出るようにする。

### 決定（2026-12-04、平野さん）

- F-33 は PRP・AIC では直さず TOP 系列で扱う（PRP・AIC のチャットで。AIC 系列からの伝言）
- 直し方は「先に頭文字でカードを出し、写真が届いたら替える」（今の `簡略化:` に書かれた次の一手。数秒で打ち切る案は採らない）。すぐ直す（TOP 系列のチャットで）
- 冒頭の「マージ:」の行の条件でのマージを、ほかの問いと分けて承認した

### 前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

- チャット側が cloudflare（9117fc094、2026-12-04）で読んだ: `assets/top_ask.js` の `loadPhotos()`（126行目付近、索引を1回だけ読み、失敗は `{}`）、その上の `簡略化:` の行（124行目付近）、`showCards()`（227行目付近）が `loadPhotos().then(...)` の中で `renderCards(picked, map)` を呼ぶ、`cardTurn` で古いカードを出さない（要確認）
- 直し方の案: `showCards()` で、すぐに `renderCards(picked, {})`（頭文字）を出し、`loadPhotos()` が届いたら同じ回（`cardTurn` が同じ）のときだけ写真に替える。替える方法（カードを描き直すか、`<img>` だけ差し込むか）は、写真の読み込み失敗の頭文字への差し替え（今の仕組み）と食い違わない形を選んでよい。選んだ形と理由をログに書く。`簡略化:` の行は、直した後の上限が残るなら書き直し、残らなければ消す
- 読み上げ（`aria-live` など）がカードの描き直しで重ねて読まれないことを確かめる（描き直すなら、読み上げの対象を変えない）
- `assets/top_ask.js` は TOP 系列の受け持ち。AIC 系列が #707（入力中の選手名の候補、pro/ の公開の後）で同じファイルを変える予定。未マージの work/ ブランチで `assets/top_ask.js` を変えているものがあれば一覧にする
- AIC 系列が CHAT-1204-AIC-69 で #654 に F-33 をコメントしている（コードは変えない）。この指示では #654 に、直してマージしたことを1行コメントする
- 見た目は、索引が速く届く普通の場合は今とほぼ同じ（一瞬頭文字が見えることがある）。生成物は変わらない見込み

## 手順

1. 上の前提を実物で確かめ、`## 経過` に書く。未マージの work/ ブランチで `assets/top_ask.js` の `showCards()`・`loadPhotos()`・`renderCards()` を変えているものを一覧にする。#101 に着手中コメント
2. 直し、検査（頭文字が先に出る・届いたら写真・古い回では替えない・索引が失敗したら頭文字のまま）を `scripts/tests/test_top_page.py` の既存の `top_ask.js` の検査（node で動かす形）に合わせて足す。修正前のコードでは「先に出る」の検査が落ちることを先に確かめる。`docs/notes/top-page.md`（AI 検索の欄の記述）・`docs/notes/ask-worker.md` に写真の出し方の記述があれば直し、`docs/decisions/top.md` に上の決定を足す
3. 自己レビュー（docs/notes/self-review.md）をし、origin/cloudflare を取り込み、マージの条件 (1)〜(4) を確かめ（確かめた一覧と画面をログに書く）、満たせば `git push origin work/1204-top:cloudflare` でマージする（push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD`。偽なら取り込み直す。2回目も追いつけなければ止まる）。本番の `https://ryoei.pro/assets/top_ask.js?v=<未使用の値>` に直した形が入ったことを確かめる（15分で反映されなければ「未確認の項目」に回す）。#101 と #654 にマージをコメントし、#101 の着手中を解除する

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件

- `showCards()`・`loadPhotos()` の形が上の前提と違う（違いを書いて止まる）
- 未マージの work/ ブランチが `assets/top_ask.js` の `showCards()`・`loadPhotos()`・`renderCards()` を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- Worker（`workers/ask/`）・PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）を変える必要が出た
- #101 に他セッションの着手中コメントがある
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-TOP-26.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: `git log --all --grep="CHAT-1204-TOP-26"` 0件。TOP は最初の指示ではないので XXX の重複確認は対象外
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #101・#654: open。#101 に着手中のまま残る他セッションのコメントは無い（最後は TOP-25 のマージ・解除）。着手中コメント https://github.com/retroeater/mj/issues/101#issuecomment-7431006977
- 作業ブランチ: work/1204-top はローカル・リモートとも無かったので `git checkout -b work/1204-top origin/cloudflare`（5001d2a10）
- 0章ゲート: `git branch -r --no-merged origin/cloudflare` の各ブランチで `git diff --name-only origin/cloudflare...<b> -- assets/top_ask.js` を見て、変えているブランチは無い（`showCards()`・`loadPhotos()`・`renderCards()` を含め一覧は空）

### 前提の確かめ（cloudflare 5001d2a10）

- `assets/top_ask.js` 124行の `簡略化:`「最初のカードは索引(約177KB)を読み終えてから出し…遅れが気になれば頭文字で先に出して写真に替える」、126行 `loadPhotos()`（索引を1回だけ読み、`res.ok` でなければ `{}`、失敗も `{}`。Promise を `photos` に持つ）。前提どおり
- 227行 `showCards()` が `const turn = cardTurn` のうえ `loadPhotos().then(...)` の中で `turn === cardTurn` のときだけ `renderCards(picked, map)`。`cardTurn` は `hideCards()`（次の答え・消去）で増える。前提どおり。待つ時間に上限は無い
- 読み上げ: `aria-live="polite"` は答えの欄（`.mj-houou-ask-result`、`assets/nav.js` 318行）だけ。カードの欄（`nav.mj-houou-ask-players`、`aria-label="答えに出た選手"`）には付いていない。頭文字の丸は `aria-hidden="true"`、写真は `alt=""`
- `pro/search.json` は 176,895B（ローカルの生成物）

### 実装（84c62f411）

- 選んだ形: カードを描き直さず、頭文字の丸だけを写真の丸に差し替える。理由: (1) 待つ間に「ほか N件」を開いた分・フォーカスが描き直しで消えない (2) 写真が読めないときの頭文字への差し替え（`photoMark()` の error で `initialMark()` に替える今の仕組み）をそのまま使える (3) カードの欄に読み上げの対象が無く、差し替える丸も読み上げない要素なので、重ねて読まれない
- `cardsThenPhotos(render, photos, current, swap)`（モジュールの上、検査のため export）: すぐ `render()`、索引が届いて `current()` が真なら `swap(map)`
- `photoSwaps(names, map)`（同）: 写真のある人の `[位置, URL]`。索引が読めなかったとき（`{}`）は空で頭文字のまま
- `showCards()` は `renderCards(picked)`（頭文字で描き、「ほか N件」の中も含めた全部のカードを返す）を先に呼び、届いたら `photoSwaps` の分だけ `.is-initial` を `photoMark()` に替える。`playerCard(p)` は常に頭文字で作る
- `簡略化:` の行: 「索引を読み終えてから出す」の上限は無くなった。残る上限（読めなかったときはページを読み直すまで頭文字）だけに書き直した
- 検査（`TopAskJsTest`）: 索引が止まっても頭文字のカードがすぐ出る・届いたら写真に替える（頭文字の後）・古い回では替えない・`photoSwaps` は索引にある名前だけで、索引が読めなければ空
- 修正前でも通らないか: 関数の中身を修正前の動き（索引が届いてから描く）にして走らせると `FAIL: test_cards_show_before_the_index_arrives`（`['sync'] != ['render', 'sync']`）ほか2件。直した後は OK
- `python3 -m unittest discover -s scripts/tests`: OK
- docs: `docs/notes/ask-worker.md` の `players` の行の写真の出し方を直した。`docs/notes/top-page.md` には AI 検索のカードの写真の記述が無いので変えない。`docs/decisions/top.md` に決定を足した（6576759f1）

### 画面の確かめ（条件 (4)、ローカル）

- 方法: リポジトリを `python3 -m http.server` で配り、Playwright（Chromium）で `/houou/` を開き、AI 検索のアイコン → 入力欄に「見本」→ 送る。問いは本番に送らず、`/api/ask` に応答の形の見本（`status: answered`、選手5人〈写真のある4人と索引に無い1人〉）を流し込んだ。`pbs.twimg.com` の画像はローカルの赤い四角に差し替えた。`/pro/search.json` は、止まる（応答を返さない）・3秒遅れる・すぐ返すの3通り。送ってから 0.8秒と 5.3秒の状態を数えた
- cloudflare の `top_ask.js`（360px）: 止まる → 5.3秒でもカード0枚（欄は hidden）。遅れる → 0.8秒は0枚、5.3秒で写真3枚。すぐ → 写真3枚
- 直した版（360px・1280px とも同じ）:
  - 止まる: 0.8秒・5.3秒とも頭文字のカード3枚と「ほか 2件」が出たまま
  - 遅れる: 0.8秒は頭文字3枚と「ほか 2件」。そこで「ほか 2件」を押して開いた後、索引が届くと5枚のうち写真のある4枚が写真の丸に替わり、索引に無い1人は頭文字のまま。フォーカスは開いた先頭のカード（相場雄大）のまま
  - すぐ: 0.8秒で写真3枚と「ほか 2件」（cloudflare と同じ）
- 画像でも見た（頭文字の丸・写真の丸・「ほか 2件」・答えの文の並び）

### 自己レビュー（general-purpose のサブエージェント、2回）

1回目（84c62f411・6576759f1 までの差分）:

| 指摘 | 扱い |
|---|---|
| 目的・aria-live（カードの欄は外）・cardTurn と古い回・「ほか N件」とフォーカス・写真の error での戻し・2回目以降の答え・docs・制約 | 問題なし |
| 提案: 新しい検査は export した関数だけを見ていて、`showCards()` がそれを通ることを確かめていない | 直した（31ab33bea。`showCards()` の本体に `cardsThenPhotos(function` があり、`loadPhotos().then(` が無いことをソースで確かめる。cloudflare の `top_ask.js` では落ちることを確かめた） |
| 提案: `簡略化:` の上限に、応答が止まったとき（`photos` が pending のまま）も含める | 直した（31ab33bea） |
| 提案: `photoSwaps` が名前と URL を返す形にすれば名前の配列を2度たどらずに済む | 見送り（好みの範囲、動作は同じ） |

2回目（31ab33bea だけ）:

| 指摘 | 扱い |
|---|---|
| 検査が意図どおり働く（修正前の形で2つの assert とも落ちる）・誤検知は黙って通らない | 問題なし |
| 提案: ソースの検査は `loadPhotos().then(` の書き方だけを塞いでいて、`await` など別の書き方で待つ形に戻ると通る | 見送り（2回目の後にコードを直すと判断待ちになるため。render を先に呼ぶことは `cardsThenPhotos` の検査が保証する。#101 のコメントに移す） |
| 提案: `簡略化:` の次の一手「次のカードのときに読み直す」は、止まった場合にはタイムアウトなどが先に要る | 見送り（同じ理由。#101 のコメントに移す） |

要修正は2回とも無い

### マージの条件の確かめ（2026-12-05 03時台 UTC）

- origin/cloudflare（5001d2a10）の取り込み: 着手後に進んでいないので不要。`git merge-base --is-ancestor origin/cloudflare HEAD` は真
- 起動前に、実行中・待機中のワークフローが0件であることを見た。`regenerate-page.yml` はシートを読む鍵（`SHEETS_READER_SA_KEY`）だけを使う。手動の all では楽天ブックスの API から書影を取り直す（下）
- (1) `python3 -m unittest discover -s scripts/tests`: OK。`TopAskJsTest` に「頭文字のカードがすぐ出る」（`test_cards_show_before_the_index_arrives`）・「索引が届いたら写真に替わる」（`test_photos_replace_initials_when_the_index_arrives`）・古い回・`photoSwaps`・`showCards()` の配線の検査がある → 満たす
- (2) `git diff --name-only origin/cloudflare...HEAD`: `assets/top_ask.js`・`scripts/tests/test_top_page.py`・`docs/notes/ask-worker.md`・`docs/decisions/top.md`・`docs/logs/CHAT-1204-TOP-26.md` → 満たす
- (4) 上の「画面の確かめ」のとおり → 満たす
- (3) **満たさない**: dry_run・all・compare_ref=5001d2a10（run 47473409861、d38647e4a、成功）の注釈が「compare: 差分あり 3 件」: `data/rakuten_books.json`（21行）・`pro/hiroe.sugawara.28/index.html`（2行）・`pro/kenji.katsumata.17/index.html`（2行）
  - コードの違いによるものではない: 同じ dry_run を compare_ref=d38647e4a（作業ブランチの HEAD そのもの、同じコード）で動かしても（run 47474134553、成功）、同じ3件・同じ行数が出た。この指示の差分は `assets/top_ask.js`（ページの JS。生成スクリプトは読まない）と検査・docs だけ
  - 原因の見立て: `regenerate-page.yml` の「楽天の書影を取得」（2026-12-03 の決定、CHAT-1203-PRP-49 で手動の all・dry_run でも動く）が、作業ブランチの checkout の `data/rakuten_books.json` を楽天ブックスの API から取り直す。比べる側（compare_ref の worktree）はコミットされた `data/rakuten_books.json` のまま生成するので、`data/rakuten_books.json` と、書籍の面に書影を出す pro/ の個別ページが、同じコードでも違って出る。2026-11-30 の TOP-24 の同じ比べでは「差分なし」だった（楽天の取り直しが dry_run で動く前）
  - 指示の条件 (3) は「中身の違う生成物が無い」で、除外の定めが無いので、マージせずに止めた

## 報告

- 状態: 判断待ち / 続き: CHAT-1205-TOP-27
- ブランチ: work/1204-top
- ログ: https://github.com/retroeater/mj/blob/work/1204-top/docs/logs/CHAT-1204-TOP-26.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-top
- 確認用URL: プレビューあり（URL は最終報告）。確認したページは houou/ の AI 検索（ローカルの画面で確かめた。プレビューでは問いを送っていない）。この版で見える印: AI 検索の答えの選手のカードが、写真より先に頭文字の丸で出る
- マージ: 未（条件 (3) を満たさないため）
- issue: #101
- 判断が必要なこと:
  - 条件 (3) の dry_run の比べで、`data/rakuten_books.json`・`pro/hiroe.sugawara.28/index.html`・`pro/kenji.katsumata.17/index.html` の3件が違って出た。同じコードどうしの比べでも同じ3件が出るので、この変更によるものではない（楽天の書影の取り直しが比べる側に入らないため。`## 経過`「マージの条件の確かめ」）。この3件を除いてマージしてよいか
  - dry_run の比べが、楽天の書影の取り直しのたびにこの形の差を出す。比べる側にも取り直した `data/rakuten_books.json` を使うなど、ワークフローの側で直すかは別の判断（この指示では変えない）
- 未確認の項目: 本番の `assets/top_ask.js` への反映（マージ後）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a64d340e）: https://github.com/retroeater/mj-logs/tree/main/guide/a64d340e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5001d2a1.md

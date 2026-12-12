# CHAT-1213-TOP-75

- 着手日時: 2026-12-13
- 対象issue: #756
- ブランチ: work/1213-top
- 着手時HEAD: 3e77613089

## 指示

【Claude作成】Claude Code 向け指示：#756 の検査を足す（ⓘ と道場部ゲストの「もっと見る」を fake_dom.js で検査・小さい検査の穴）と、本文の古い決定の直し Chat-Ref: CHAT-1213-TOP-75 マージ: 承認済み（条件つき）。差分が scripts/tests/ の下（とログ・決定）だけの指示のため（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の 2026-12-08 の例外）。下の「止まる条件」に1つでも当たればマージせずに止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1213-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。work/1213-top は CHAT-1213-TOP-74 で使いマージ済み（要確認） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#756（サイトのトップの記事・道場部ゲストの検査と書き方の提案）のうち、検査だけで済む項目を片付ける。top.js の ⓘ と道場部ゲストの「もっと見る」の DOM の動きを fake_dom.js で検査し、ソースの文字列で固めている検査（項目 8）を置き換える。あわせて #756 の本文に残っている古い決定の記述を直す。
決定（2026-12-13、平野さん）

* #756 に今すぐ着手する
* 以前の決定（docs/decisions/top.md）:
   * 2026-12-12（CHAT-1212-TOP-73）の節: top.js の DOM の動きは fake_dom.js で検査してよい（2026-12-11 の「検査で固めない〈jsdom を足さない〉」を置き換えた）。ⓘ と道場部ゲストの「もっと見る」の検査は #756 に足して後で行う
   * 2026-12-11（CHAT-1211-TOP-68・69）の節と 2026-12-12（CHAT-1212-TOP-71）の節: ⓘ と道場部ゲストの「もっと見る」の決まった動き（検査で固める対象。中身は docs/notes/top-page.md「お気に入りの予定」「道場部ゲスト」「もっと見る」）

前提（チャット側。平野さんの決定ではない）

* 未マージの work/ との重なり（2026-12-13 01:15 ごろ、チャット側が REST の compare で確かめた）: `scripts/tests/js/fake_dom.js` を work/1212-srv（CHAT-1212-SRV-44、判断待ち）が変えている（`stub()` の追加、`element()` の `querySelector`、`installPage()` の引数 `stubMissing`・`getElementById`・`querySelector`、`window` の `addEventListener`・`fire`）。`assets/top.js`・`scripts/tests/test_top_page.py`・`scripts/tests/js/top_photo.test.js`・`scripts/tests/test_pro_articles.py` を変えている未マージのブランチは無かった。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直す
* チャット側の判断: 範囲は「検査だけ」の項目にした。#756 の項目 1・2・8・9 と、#756 のコメント（CHAT-1212-TOP-73 のレビューの提案）の 1。本体のコードを変える項目 3・4・5・7、CSS を検査する項目 6、コメントの 2・3 は今回は入れない（#756 に残す）
* チャット側の判断: fake_dom.js は、`replaceWith` が文字列を受けるようにする変更だけを許す（#756 の項目 9 に書かれた手当て）。work/1212-srv が変えている上の箇所には触れない。触れる必要が出たら、fake_dom.js は変えずに検査の側で差し替える
* #756 の項目 8 の本文の括弧書き「（top.js の DOM の動きを検査で固めない〈jsdom を足さない〉2026-12-11 の決定の代わり。同じファイルに前例あり）」は、2026-12-12 に置き換わった決定を指している（要確認。本文は REST で読む）
* 項目 8 の対象は、`scripts/tests/test_top_page.py` の `test_day_label_shown_for_today_next_or_later` の末尾にある、top.js のソースの文字列を `assertIn` する2行（`const kind = …` と `const nextKey = …`）の見込み（要確認）
* 検査の形は `scripts/tests/js/top_photo.test.js` にそろえる（top.js を `require` で読み込み直す・`test.mock.timers`・`installPage`）。`window.localStorage` は検査の側で置く（#756 の項目 9）

手順

1. #756 の状態（Open）・本文・コメント、着手中のコメントが無いかを REST で確かめる。`assets/top.js` の ⓘ（お気に入りの予定の見出し、`plainFavoritesHeading()` ほか）と道場部ゲスト（`setupDays()`・`nextDayKeys()`・`laterDayKeys()`・`dayLabelShown()`・`#top_status` の読み上げ）を、関数のコメントも含めて読み、docs/notes/top-page.md と docs/decisions/top.md の上の節と照らす。前提が食い違えば止まる。#756 の本文の項目 8 の括弧書きを、2026-12-12（CHAT-1212-TOP-73）に置き換えた決定（fake_dom.js で検査してよい。この指示で検査を置き換えた）に合わせて直す。ほかの項目の文面は変えない
2. fake_dom.js で top.js の DOM の動きを検査する（新しいファイルを `scripts/tests/js/` に置く。名前は Code が決める）:
   * (a) お気に入りが0人のとき: 見出しの ⓘ を押すと説明の1行が開き（`aria-expanded`・表示・文言）、もう一度押すと閉じる。1人以上のとき: ⓘ が外れて見出しの字だけになる
   * (b) 道場部ゲスト: 今日と次回の日だけを出す。今日が0人の日は次回の小見出しから始める。「もっと見る」を押すごとに、次回より後のゲストのいる日を3日ずつ足す。足した日の小見出しは日付だけで、「次回 · 」はすぐ次の1日だけ。足す日が尽きたらボタンが消える。押したあと、開いた最初の行にフォーカスが移り、`#top_status` が読み上げられる
   * (c) (a)(b) の検査が効くことを、対象の top.js の行を一時的に変える（例: 「次回 · 」を出す条件・3日ずつの数・ⓘ を外す処理）と落ちることで確かめる。変えた箇所と落ちたことをログの `## 経過` に書き、変えた top.js はコミットしない
   * (d) (b) で同じ動きを固めたあと、項目 8 のソースの文字列の `assertIn` を外す。外す前後でテストがすべて通ることを確かめる
3. 小さい検査の穴を埋める: #756 の項目 1（`scripts/tests/test_pro_articles.py` の、同じ URL の警告の検査に2行の場合を足す）・項目 2（`scripts/tests/test_top_page.py` の `load()` を通る検査に、トップが記事の行の警告を出さないことの確かめを足す）・#756 のコメントの 1（`top_photo.test.js` に、srcset が無く currentSrc が src と違うときに `retryWithoutSrcset()` が偽を返す1件を足す）。それぞれ、確かめる対象を外すと落ちることを確かめる。最後に #756 へ、済んだ項目（1・2・8・9 とコメントの 1）と残った項目（3〜7 とコメントの 2・3）をコメントする（本文の項目の文面は手順1の直しのほかは変えない。issue は閉じない）

止まる条件

* 前提が食い違う（#756 が Open でない、他セッションの着手中コメントがある、項目 8 の対象が見込みと違う 等）
* 差分が scripts/tests/ の下・コメントの行・docs/logs・docs/decisions の外に及ぶ、または本体のコード（assets/・scripts/ の生成スクリプト・生成物）を変える必要が出た: マージせずに止まる
* `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
* 足した検査が、確かめる対象を外しても通る（効いていない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。fake_dom.js は前提のとおり work/1212-srv の箇所に触れない。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-75.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手（手順1）

- 指示欄の末尾が指示文の最後の行と一致することを確かめた（貼られた指示文は冒頭の雛形の行の改行が失われた形だったので、そのまま写した）。同じ Chat-Ref のコミットは0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・作業ブランチの片付け）は揃っている。0章あり
- 作業ブランチ: origin/work/1213-top（d9f0ac7a81）は origin/cloudflare の祖先（マージ済み）。ローカルの work/1213-top も祖先なので `git merge --ff-only origin/cloudflare`（3e77613089）。ログ先行のコミット 1371825833 を push
- 「マージ: 承認済み（条件つき）」の範囲（CHAT-1213-PRP-177 で CLAUDE.md に足された6点目）: この指示の差分は scripts/tests/ の下（fake_dom.js を含む）とログ・決定で、docs/notes/branch-operations.md「「マージ: 承認済み（条件つき）」の範囲」の2つ目の例外に当たる。#756 の本文の直しは issue の編集でリポジトリの差分ではない
- #756: open。コメントは2件（CHAT-1212-TOP-73 の項目 9 と提案3件。どちらもこのセッションの書いたもの）で、他セッションの着手中コメントは無い。着手中のコメント 7655347955 を書いた
- 未マージの work/ との重なり（`git branch -r --no-merged origin/cloudflare` を、assets/top.js・scripts/tests/test_top_page.py・scripts/tests/js/・scripts/tests/test_pro_articles.py で見た）:
  - work/1212-srv: scripts/tests/js/fake_dom.js（`stub()` の追加、`element()` の `querySelector`、`installPage()` の引数・`getElementById`・`querySelector`、`window` の `addEventListener`・`fire`。前提のとおり）・calendar.test.js・bfcache_restore.test.js。この指示が変える `replaceWith` には触れていない
  - work/1212-sug: scripts/tests/js/suggest.test.js（新しいファイル。重ならない）
  - assets/top.js・test_top_page.py・top_photo.test.js・test_pro_articles.py を変えている未マージのブランチは無い
- 前提の照合:
  - top.js の ⓘ（`setupFavoritesInfo()`・`plainFavoritesHeading()`）と道場部ゲスト（`setupDays()`・`nextDayKeys()`・`laterDayKeys()`・`dayLabelShown()`・`announce()`）を関数のコメントごと読み、docs/notes/top-page.md「お気に入りの予定」「道場部ゲスト」「もっと見る」と docs/decisions/top.md の該当の節と照らした。食い違いは無い
  - 手順2 (b) の「押したあと、開いた最初の行にフォーカスが移り」は、実物（top.js と top-page.md「もっと見る」）では「全部出してボタンが消えたときだけ、開いた最初の行へ移す」。指示の読み方の幅の内と見て、実物どおり「ボタンが残るうちは動かさず、消えたら足した最初の行へ」を検査にした（前提の食い違いではないので止めていない）
  - 項目 8 の対象は見込みのとおり `test_day_label_shown_for_today_next_or_later` の末尾の `assertIn` 2行（`const kind = …`・`const nextKey = …`）。同じクラスの `test_dojo_more_adds_later_days`（`count += …`・`more.hidden = …`）と `test_favorites_info_replaces_the_guide` にもソースの文字列の検査があるが、項目 8 の外なので残した
  - #756 の本文の項目 8 の括弧書きは、見込みのとおり 2026-12-11 の決定を指していた。REST の PATCH で次に直した（ほかの項目の文面は変えていない）: 「（2026-12-11 の決定〈top.js の DOM の動きを検査で固めない。jsdom を足さない〉の代わりだった。その決定は 2026-12-12〈CHAT-1212-TOP-73〉に「fake_dom.js で検査してよい」に置き換わったので、CHAT-1213-TOP-75 で fake_dom.js の DOM の検査に置き換える）」

### 直し（手順2・3、07d8b29ead）

- `scripts/tests/js/fake_dom.js`: `replaceWith` が文字を受ける（`append` と同じく親の textContent に足す。子の並びの中の位置は持たない）。変えたのは `replaceWith` だけ
- `scripts/tests/js/top_days_info.test.js`（新規、5件。`test.mock.timers` で Date を 2026-11-03・04 の JST 12:00 に固定）:
  - (a) 0人: 見出しが出て面は出ない。ⓘ を押すと `aria-expanded` が true・説明の1行が出る（文言）、もう一度で false・隠れる。1人以上: 見出しの子が無くなり字「お気に入りの予定」だけ、`[data-top-fav-info]` と開く1行が無くなる
  - (b) 道場部ゲスト（昨日・今日・次回2人・その後6日〈年をまたぐ〉）: 出るのは「今日 · 」と今日の行、「次回 · 」と次回の2行だけ。1回目の「もっと見る」で日付だけの小見出しの3日を足し、読み上げ「4〜6件目を表示しました」、ボタンは残りフォーカスは動かない。2回目で残り2日、読み上げ「7〜8件目を表示しました」、ボタンが消え、フォーカスは足した最初の行。「次回 · 」は1つだけ、昨日は出ない。今日が0人の日は「次回 · 」から始まり、次回より後が無ければボタンを出さない。今日だけの日、今日も次回もいない日（面と見出しを隠す）
- `scripts/tests/test_top_page.py`: 項目 8 の `assertIn` 2行（と `text = …`）を外し、DOM の検査の場所を1行のコメントで書いた。`ArticlesTest.load()` に引数 `records` を足し、種別違い・未来の公開日・http・同じ URL の2行を入れて、記事の警告が出ないことを確かめる（項目 2）
- `scripts/tests/test_pro_articles.py`: `test_same_url_once` で、同じ URL の2行の警告が1つ出ることを確かめる（項目 1）
- `scripts/tests/js/top_photo.test.js`: ⓘ のボタンの `replaceWith() {}` の差し替え（fake_dom.js の直しで要らなくなった）を外し、srcset が無く currentSrc が空（src と違う）の写真が頭の1字の丸になる1件を足した（コメントの 1）
- (c) 変異（scratchpad の mut75.py。assets/top.js に1つずつ入れて top_days_info.test.js と top_photo.test.js を回し、戻す。top.js はコミットしていない）: 16件すべて落ちた
  - 「次回 · 」を次回より後の日にも出す（`dayLabelShown()` の 'later' を 'next'）→ 3つ目
  - 次回を2番目の日にする（`nextKey` の `[0]` を `[1]`。項目 8 の nextKey の行）→ 3・4つ目
  - 小見出しの種類の読み取りで data-day-next を見ない（項目 8 の kind の行）→ 3・4つ目
  - 3日ずつを2日ずつ → 3つ目／ボタンを消す条件を `<` → 4つ目／ボタンが消えたときのフォーカスを外す → 3つ目／ボタンが残るときもフォーカスを移す → 3つ目／読み上げを外す → 3つ目／今日の日を出さない → 3つ目／出す行が無くても面を出す → 5つ目
  - ⓘ の開閉を逆 → 1つ目／`aria-expanded` を書かない → 1つ目／0人で見出しを出さない → 1つ目／1人以上で ⓘ を外さない → 2つ目／1人以上で開く1行を残す → 2つ目
  - `retryWithoutSrcset()` の `hasAttribute('srcset')` の判定を外す（コメントの 1）→ top_photo.test.js の1つ目
- 手順3の Python の変異（generate_pro_pages.py の同じ URL の閾値を `> 2`、generate_top_page.py の `load_articles()` が記事の行の警告を出す〈`lambda w: None` を `warn`〉）: 新しい検査は両方で落ち、元の検査（HEAD の test_pro_articles.py・test_top_page.py）は両方で通った（穴だったこと）
  - 1回目の確かめで、変異と戻しが同じ秒・同じ大きさだったため、変異版の `scripts/__pycache__/generate_pro_pages.*.pyc` が戻した後も使われ、全件の実行で `test_same_url_once` が落ちた。pyc を消して全件が通ることを確かめ、Python の変異は `python3 -B`・pyc を消してからやり直した（上の結果はやり直しの分）
- (d) 項目 8 の `assertIn` を外す前と後で `python3 -m unittest discover -s scripts/tests`: どちらも OK（skipped=1）
- `node --test scripts/tests/js/*.test.js`: tests 126・pass 126・fail 0。check-assets の段と同じ `node --test .github/actions/upsert-issue/test/*.test.js .github/actions/worker-tests/test/*.test.js scripts/tests/js/*.test.js`: 151・151・0
- 差分の範囲: `git diff --stat 3e77613089 07d8b29ead` は scripts/tests/ の下の5ファイルだけ（本体のコード・生成物は変えていない）
- check-assets の手動実行（run 48997124089、head 93ec18114d）: success

### レビュー（docs/notes/self-review.md）

- 新しい文脈のサブエージェント（対象 07d8b29ead）: 要修正 0 件、提案 4 件。範囲（scripts/tests/ の下だけ、fake_dom.js は `replaceWith` だけ）、work/1212-srv・origin/cloudflare との `git merge-tree` が衝突なし、work/1212-srv をマージした木で JS の検査 133 件が通ること、JS の変異 28 件と Python の変異 2 件（直す前の版は通る）、4つの時刻帯で通ること、`replaceWith` の変更がブラウザの動きと合うことを確かめた

| 指摘 | 扱い |
|---|---|
| 提案1: test_top_page.py の `test_dojo_more_adds_later_days`・`test_favorites_info_replaces_the_guide` にもソースの文字列の `assertIn` が残る | 見送り（項目 8 の外。#756 にコメント 7655584497 で項目 10 として残した） |
| 提案2: `info.textContent` の確かめは偽の DOM の値を見ているだけ。`DOJO_STEP` などの写しは一致を確かめていない | 直した（0f091c700e。何を見ているかをコメントに書いた。焼く文言は FavoritesPanelTest が見る） |
| 提案3: fake_dom.js の `replaceWith` の文字の扱いは分かって選んだ簡略化 | 直した（0f091c700e。CLAUDE.md「コード規約」の `簡略化:` の印に書き直した） |
| 提案4: 偽の DOM の部品が生成の形と少し違う（「（使い方）」・`aria-hidden`・「もっと見る」の hidden） | 見送り（検査の強さに影響しない。#756 の同じコメントで項目 11） |

- 0f091c700e はコメントだけの直し（JS の検査 126 件・Python の全件 OK を確かめた）なので、2回目のレビューはしていない
- #756 にコメント 7655584497（済んだ項目 1・2・8・9 とコメントの 1、残る項目 3〜7・コメントの 2・3・レビューの提案 10・11）。issue は閉じていない
- check-assets の手動実行（run 48997862510、head 7094830f69）: success
- docs/decisions/top.md に「2026-12-13（CHAT-1213-TOP-75）」の節を足した

### マージ

- 再 fetch で origin/cloudflare が進んでいた（docs の LVP-124・PRP-179・RSC-51/52・TSF-10・WKP-67 の分。docs/notes・handover.md・instruction-template.md を含む）。取り込み（a100c61196、衝突なし）、Python の全件 OK（skipped=1）・JS の検査 126 pass、作業ブランチに push してから check-assets を手動実行（run 48998074846、head a100c61196、success）
- 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真、送る差分（`git diff --no-renames --name-only origin/cloudflare...HEAD`）は scripts/tests/ の下の5ファイルと docs/decisions/top.md・このログだけであることを確かめ、`git push origin work/1213-top:cloudflare`: 1b20b0a30c..a100c61196

## 報告

- 状態: 完了
- ブランチ: work/1213-top
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1213-TOP-75.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-top
- 確認用URL: なし（検査だけの変更。配信されるファイルは変わらない）
- マージ: 済（a100c61196。1b20b0a30c..a100c61196）
- 直したもの:
  - 項目 9: `scripts/tests/js/top_days_info.test.js`（新規5件）で、ⓘ（0人の開閉、1人以上で外す）と道場部ゲスト（今日と次回だけ・今日が0人なら次回から・3日ずつ・「次回 · 」は1日だけ・尽きたらボタンを消して足した最初の行へフォーカス・読み上げ・面を隠す）を fake_dom.js で検査。fake_dom.js の `replaceWith` が文字を受ける（`簡略化:` の印つき）
  - 項目 8: test_top_page.py のソースの文字列の `assertIn` 2行を外した（外す前後で全件 OK）
  - 項目 1・2、コメントの 1: 同じ URL の2行の警告、トップが記事の行の警告を出さないこと、srcset の無い写真の読み直しをしないこと
  - 効きの確かめ: top.js の変異16件（レビューで28件）がすべて落ち、Python の変異2件は新しい検査で落ち元の検査で通った
- issue: #756 の本文の項目 8 の括弧書きを直した。コメント 7655347955（着手）・7655584497（済んだ項目と残る項目。レビューの提案 10・11 を足した）。issue は開いたまま
- 判断が必要なこと:
  - 手順2 (b) の「押したあと、開いた最初の行にフォーカスが移り」は、実物（top.js と docs/notes/top-page.md「もっと見る」）では「全部出してボタンが消えたときだけ」。実物どおりに検査した（ボタンが残るうちは動かさない）。指示の文面の方に合わせるなら本体のコードの変更になる
  - test_top_page.py の `test_dojo_more_adds_later_days`・`test_favorites_info_replaces_the_guide` にもソースの文字列の `assertIn` が残っている（項目 8 の外なので残した。#756 の項目 10）
- 未確認の項目: なし
- エラー: Python の変異の確かめで、戻した後も変異版の pyc が使われ全件の実行で1件落ちた（pyc を消して解消。経過に記載）。`git stash list` を混ぜたコマンドを mj-git-guard が止めた（実行されていない）


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a100c611）: https://github.com/retroeater/mj-logs/tree/main/guide/a100c611

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md

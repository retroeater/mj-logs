# CHAT-1215-TOP-93

- 着手日時: 2026-12-15
- 対象issue: #748
- ブランチ: work/1215-top
- 着手時HEAD: 473cd5f71f

## 指示

【Claude作成】Claude Code 向け指示：#748 の第2段 — トップに「新着」の印と「お知らせ」の面を出す（プレビューで止まる）
Chat-Ref: CHAT-1215-TOP-93
マージ: 判断待ちで止まる（トップの見た目が変わるため。チャット側がプレビューを見てから、マージの可否を平野さんに単独で伺う）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-top を新しく作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#748 の第2段。トップ（`/`）で、前回トップを見た後に足された書籍・番組・記事の行に「新着」の印を付け、手動の知らせを出す「お知らせ」の面を作る。元は `/top/updates.json`（第1段、CHAT-1213-TOP-89・CHAT-1214-TOP-91・92 でマージ済み）。

### 決定（平野さん）
- 2026-12-13: 未読・既読はトップだけで管理する（トップを見た時点で既読）。既読は「最後にトップを見た日時」を端末に持つ（localStorage）。記録の無い端末には直近7日の行にだけ印を出す（7日は定数）
- 2026-12-13: 今の書籍・番組・記事の面の行に「新着」の印を付ける。新しい「お知らせ」の面は、手動の知らせ（と後で入れる成績）だけを出す
- 2026-12-14: 「R_更新情報」に自動で足す行は表示 N。平野さんが Y に替えた行だけがトップに出る（`top/updates.json` は表示 Y の行だけ）
- 2026-12-15: 「お知らせ」の面はページの一番上（AI 検索のすぐ下）に置き、出す行が無い期間は面ごと出さない
- 2026-12-15: 「新着」の印は案A（文字の札「新着」。今のトップのピル〈「次回」など〉と同じ作り。行の頭に置く）。色・大きさはプレビューで直す

### 前提（チャット側。平野さんの決定ではない）
- 未マージの work/ との重なり（2026-12-15 07:05、チャット側が未マージの各ブランチの親が1つのコミットの変更ファイルを REST で確かめた）: `assets/top.*`・`scripts/generate_top_page.py`・`scripts/tests/test_top_page.py`・`scripts/tests/js/top_*.test.js`・`docs/notes/top-page.md`・`index.html` を変えている未マージのブランチは無い。着手時に確かめ直す
- `/top/updates.json` の形（CHAT-1214-TOP-92 のログ。要確認）: `{"updates":[[ID, 日時, 種類, 題, URL, 更新者], …]}`、直近90日・表示 Y。2026-12-15 の時点で7件（書籍2・記事3・番組2）。種類は 記事・番組・書籍・ページ・成績（手動の行は平野さんが種類を書く）
- 作り方の案（Code が実物に合わせて選び、理由をログに書く）: top.js が `/top/updates.json` を同じオリジンから読む（毎朝 JSON だけが替わってもトップの再生成が要らない。CSP の許可を足さない）。印は、書籍・番組・記事の面の行の URL と JSON の行の URL が一致し、その日時が既読の日時より新しい行に付ける（URL の比べ方は、相対・絶対・末尾の `/` の違いを吸収する）。「お知らせ」の面は、種類が 記事・番組・書籍 以外の行（ページ・成績など）を新しい順に出す（件数の上限と「もっと見る」は今のトップの面の形に合わせる）。お知らせの行にも、新しければ印を付ける
- 既読の更新: トップを開いたときに、印を決めた後で「最後に見た日時」を今にする（同じ開いた画面では印は消えない。次に開いたときに消える）。localStorage が使えないときは印を出さない（害の無い側に倒す）。キーの名前は既存の localStorage のキー（お気に入りなど）の付け方に合わせる
- JSON が読めない・空のときは、印も「お知らせ」の面も出さず、トップの残りはいつもどおり出す
- 印の読み上げ: 札の文字「新着」がそのまま読まれる形にする（`aria-hidden` にしない）
- 「R_更新情報」に今あるのは自動の行（書籍・番組・記事）だけで、「お知らせ」に出る行はまだ無い見込み。プレビューでは、検査用のデータで面が出る形と、出ない形（本番の JSON）の両方を見られるようにする（例: クエリで検査用の JSON を読む、など。本番に残す仕掛けにするなら、ログに理由を書く。残さない形を優先）
- チャット側の判断（CHAT-1214-TOP-92 の「判断が必要なこと」への答え）: (1) bot の `top/updates.json` をマージに入れなかったのはよい（12/15 の朝の運行で7件に替わった） (2) 一番上に入れる作りで順が崩れる `簡略化:` はそのままでよい（崩れたら平野さんが手で並べ替える） (3) 手書きの行の JSON の ID が行番号で変わる件は、既読の判定を日時で行うので第2段では影響しない。RSS（#275）を作るときに手の行に ID を書く運用を決める (4) `scripts/lib/sheets_write.py` の古いコメントは共有のファイルなので、次にそのファイルを触る指示で直す
- 12/15 の朝の確かめ（チャット側）: run-daily 49367127716 の sns / updates・updates_json は success、足した行0件、本番の `/top/updates.json` は7件。実物のシートへの一番上の挿入はまだ動いていない（新しい行が無かった）

## 手順
1. #748 に着手中のコメントを書く。CHAT-1214-TOP-92 のログ（`docs/logs/CHAT-1214-TOP-92.md`）の `## 報告` の「判断が必要なこと」を「なし（回答: …）」に直す（回答は前提の (1)〜(4) を短く）。前提を実物（`assets/top.js`・`scripts/generate_top_page.py`・本番の `/top/updates.json`・docs/notes/top-page.md・docs/notes/updates-feed.md）で確かめ、食い違えば止まる
2. 「新着」の印と「お知らせ」の面を作る。検査を足す（`scripts/tests/js/` の fake_dom.js で: 既読の日時より新しい行にだけ印、記録の無い端末は直近7日だけ、既読の日時の更新、URL の比べ方、お知らせの面が出る・出ない、JSON が読めないとき、localStorage が使えないとき）。足した検査が、対象を外すと落ちることを確かめる。docs/notes/top-page.md に面と印の仕様を書く
3. テストを回し、全ページの再生成で中身が変わるのがトップ（と CSS・JS）だけであることを確かめる。差分のレビュー（docs/notes/self-review.md）の後、判断待ちで止まる。プレビュー（Workers Builds の別名 URL）で、チャット側が見る URL（記録の無い状態・既読の後・お知らせの面が出る検査用の形）と、この版で見えるはずの印をターミナルへの最終報告に書く。docs/decisions/top.md にこの指示の「決定」節を足す

## 止まる条件
- 前提が食い違う（JSON の形・トップの面の作りが見込みと違う、#748 が Open でない、他セッションの着手中コメントがある 等）
- CSP（`_headers`）の許可や新しい依存（パッケージ・外部の通信）が要る
- 全ページの再生成で、中身が変わるのがトップ・CSS（`style.css`・`style.min.css` か `assets/top.css`）・JS のほかに及ぶ
- `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない。または足した検査が、対象を外しても落ちない
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突〈生成物など〉はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-TOP-93.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット 0 件。work/1215-top はローカル・リモートとも無し → `git checkout -b work/1215-top origin/cloudflare`（473cd5f71f）。#748 は open、他セッションの着手中コメントなし。指示欄の末尾は指示文の末尾と一致。雛形の行の欠けなし。#748 に着手コメント（7715583094）
- 手順1:
  - CHAT-1214-TOP-92 のログの「判断が必要なこと」を「なし（回答: (1)〜(4)）」に直した（371bdfb3ad）
  - 前提の確かめ（実物）: 本番の `/top/updates.json` は `{"updates":[[ID, 日時, 種類, 題, URL, 更新者]]}` で7件（書籍 2・記事 3・番組 2、すべて自動）。番組の URL はサイトの絶対 URL、面の行の href はルート相対。トップの書籍・番組・記事の面は `[data-top-list]` の `[data-top-row]` で、「もっと見る」は `setupList()`。localStorage のキーは `mj:favorites` の形。食い違いなし
  - 未マージの work/ との重なり: 対象のファイル（`assets/top.*`・`scripts/generate_top_page.py`・検査・`docs/notes/top-page.md`・`index.html`）を変えているブランチは無い
- 手順2（実装。78a76ed350・b5926f6660）:
  - 生成（`news_panel()`）: 見出し `#top_news` と面 `[data-top-news]` の枠だけを hidden で、ロゴのすぐ下（お気に入りの予定の前）に焼く。URL・件数・7日は data 属性（`UPDATES_URL`・`NEWS_FIRST`・`NEWS_STEP`・`NEW_DAYS`）
  - `assets/top.js`: `setupUpdates()` が JSON を同じオリジンから読む（チャット側の案のとおり。理由: 毎朝 JSON だけが替わってもトップの作り直しが要らない・CSP は今の `connect-src 'self'` で足りる・お気に入りの予定が同じ読み方）。`urlKey()`（サイトの中は絶対・ルート相対を同じに、末尾の `/` と `#` より後は見ない、https だけ）で面の行の href と比べ、既読の日時より後の行の1段目の頭（書籍・記事は題、番組・お知らせは日付の段）に札 `.mj-top-new` を置く
  - 既読: キーは `mj:top-seen`（ISO 8601）。印を決めた後で今に書き直す。記録が無い・壊れていれば直近7日。localStorage が使えなければ印を出さない（お知らせの面は出す）。JSON が読めなければ印も面も出さず、日時も書かない
  - お知らせの面: 種類が 記事・番組・書籍 のほかで題のある行を新しい順に。最初3件・「もっと見る」で3件ずつ（既存の `setupList()`）。行は番組の行と同じ並び。行き先はサイトの中は同じタブ、ほかの https は新しいタブ、それ以外・空はリンクにしない（既存の `safeHref()`）。題・種類は textContent で入れる
  - `assets/top.css`: 札（種類のチップ `.mj-pro-kind` と同じ形で、地が紺 `--mj-n-accent`・字が `--mj-n-on-accent`）
  - 「もっと見る」のボタンを作る所を `moreButton()` にまとめた（お気に入りの予定と共用。動きは同じ）
  - 「今より後の記録は今として扱う」処理は、外しても結果が変わらないと分かり消した（今より後の行はもともと使わず、記録は今で書き直される）
  - `簡略化:` を1つ足した: URL の無い行（楽天の商品ページの無い本）には印が付かない
  - docs/notes/top-page.md に「新着の印とお知らせ」の節、docs/notes/updates-feed.md に参照を書いた
- 検査:
  - `scripts/tests/js/top_updates.test.js`（17件）: 記録の無い端末は直近7日だけ・7日の境目・既読の日時より新しい行にだけ印・既読の日時の書き直し・壊れた記録と先の記録・今より後や形の違う行・URL の比べ方・URL の無い行・お知らせの面が出る/出ない・件数と「もっと見る」・フォーカス・行き先・JSON が読めない/空・localStorage が使えない（例外・undefined）・枠の無い古い HTML
  - `scripts/tests/test_top_page.py`: 面の並び（ロゴ → お知らせ → お気に入りの予定 …）と枠（`test_news_panel_is_an_empty_hidden_frame`）
  - 足した検査が対象を外すと落ちること: `assets/top.js` を一時的に書き換えた15通り（新着の判定を外す・7日を30日に・壊れた記録を0に・既読を書かない・末尾の `/`・origin・お知らせに全部出す/出さない・localStorage 不可でも印・今より後の行・お知らせの印を常に・サイトの中を絶対のまま・面の外の行にも印・読めないときも日時を書く・https 以外も一致）で、どれも1件以上落ちた（書き換えは都度戻した）
- テスト: `python3 -m unittest discover -s scripts/tests` Ran 3340 OK (skipped=1)、`node --test scripts/tests/js/*.test.js` 212 pass・fail 0。check-assets.yml の手動実行（b5926f6660）run 49408961262 success
- 手順3（再生成）: シートの鍵がここに無いので、regenerate-page.yml を作業ブランチで動かした
  - `top_page`（run 49406834245）success: bot が index.html をコミット（59b0df4161。お知らせの枠の2行だけ）
  - `all`・dry_run（run 49406856722。上のコミットを含む作業ブランチの先頭で動いた）success: 再生成で変わったファイル 0件、`index.html は変わりません`・`top/birthdays.json は変わりません`。全ページの再生成で中身が変わるのはトップの2行だけ
- 画面の確かめ（Playwright・Chromium、PC 1280×900・スマホ 390×844・スマホの暗い配色。UA に mj-internal）:
  - ローカル（wrangler dev）と、プレビューの2つの版で同じ結果
  - 本番と同じ JSON の版: 記録の無い状態で、直近7日の書籍1行に札。お知らせの面は出ない。開き直すと札は 0。横のはみ出しなし
  - 検査用の行を足した版: お知らせの面がロゴのすぐ下に出る（4行のうち3行を表示、「もっと見る」あり。新しい3行に札、サイトの中は同じタブ・外は新しいタブ・行き先なしはリンクなし）。長い題は折り返す。開き直すと札は 0 で面は残る
  - 札の色: 明るい配色は紺の地に白字、暗い配色は明るい青の地に濃い紺の字。12px・36×20px
- プレビューの見せ方（本番に仕掛けを残さない）: 検査用の4行を `top/updates.json` に足した一時のコミット（d89e88f500）を push して版を作り、ビルドの後に revert した（399e2b9092）。cloudflare との差に `top/updates.json` は出ない。Workers Builds の版ごとの URL が残るので、本番と同じ JSON の版（b5926f6660）と検査用の版（d89e88f500）の両方を見られる。URL はターミナルの最終報告に書いた
- レビュー（docs/notes/self-review.md。新しい文脈のサブエージェント、編集なし）:
  - 1回目（371bdfb3ad）: 要修正なし。確かめた点: 題・種類は textContent、`insertAdjacentHTML` は定数だけ、行き先は `safeHref()`、実物の index.html と JSON の7行は `urlKey()` ですべて一致（書籍 2・番組 2・記事 3）、ほかの面には付かない、コントラストは十分。提案のうち直したもの（b5926f6660）: docs の「既読の日時を書かない」条件と「印の出ない間」の説明を実装に合わせた／JSON を読む呼び出しを面の出し分けの後ろへ移した／検査を足した（空の JSON での記録・localStorage が undefined・フォーカス・行き先）
  - 2回目（b5926f6660）: 要修正なし。提案4件（検査の題の言い回し・docs の検査の列挙・setItem だけ失敗する端末の一言・初期化の順の参考）は直していない（2回目の後にコードを変えていない）
  - 直していない提案（1回目）: 札と題が区切りなく読み上げられる（「新着東城りお…」。札の後ろに読み上げ用の区切りを置く案）／種類の打ち間違い（「記事 」など）の行はお知らせの面に出る
- 決定: docs/decisions/top.md に TOP-93 の節。#748 に進み具合のコメント（7716073908。本文・状態は変えていない）
- マージ: していない（指示どおり判断待ち）

## 報告

- 状態: 判断待ち / 続き: CHAT-1215-TOP-94
- ブランチ: work/1215-top
- ログ: https://github.com/retroeater/mj/blob/work/1215-top/docs/logs/CHAT-1215-TOP-93.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-top
- 確認用URL: プレビューあり（URL は最終報告）。見るのはトップ `/`。版は2つ: (a) 本番と同じ JSON の版 (b) 検査用の行を足した版。この版で見えるはずの印: (a) 初めて開くと書籍の面の1冊目の題の頭に札「新着」が1つ、お知らせの面は無い。開き直すと札が消える (b) ロゴのすぐ下に見出し「お知らせ」と「（検査用）」で始まる3行と「もっと見る」、新しい行に札。どちらも HTML に `id="top_news"` がある。記録の無い状態に戻すには、その URL のサイトデータを消すかシークレットウィンドウで開く（既読は URL のオリジンごと）
- マージ: 未（指示どおり判断待ち。作業ブランチに 78a76ed350・59b0df4161〈bot の再生成〉・7af4d37e55・371bdfb3ad・b5926f6660 と、検査用の行のコミットとその revert）
- issue: #748（着手 7715583094、進み具合 7716073908。本文・状態は変えていない）
- 判断が必要なこと:
  - マージの可否（チャット側がプレビューを見てから）。止まる条件には当たっていない
  - 自動の行の「日時」は見つけた時刻で、「表示」を Y に替えた時刻ではない。見つけてから、Y に替えた後の JSON が本番に出る（次の朝の運行か mode: updates の手動実行）までにトップを見た端末には、その行の札が出ない（毎日開く端末にはほぼ出ない。記録の無い端末にも、見つけてから7日を過ぎると出ない）。今の作りでは、札を出したい行は Y に替えるときに「日時」も今の時刻に直す必要がある。運用で直すか、仕組みで合わせるか（例: Y に替わったのを見つけた朝に日時を書き直す・JSON に出た時刻を別に持つ）
  - 札の色・大きさ（今は種類のチップと同じ形で地が紺、12px）。プレビューで直す前提の決定なので、直す点があれば
  - 札と題の読み上げが区切りなくつながる（書籍・記事の行。「新着東城りお…」）。札の後ろに読み上げ用の区切りを入れるか
  - プレビューの検査用の形は、一時のコミットの版の URL で見せた（本番に仕掛けは残していない）。版の URL がいつまで残るかはここからは分からない。見られなくなっていたら、同じ一時のコミットを作り直す
  - URL の無い行（楽天の商品ページの無い本）には札が付かない（`簡略化:`。付けるなら面の行に ID を焼く）
  - 手で書く行の種類を打ち間違えると（「記事 」など）、お知らせの面に出る
- 未確認の項目:
  - Firefox・Safari（iOS を含む）と実機、スクリーンリーダーの読み上げ: Chromium（Playwright）でしか見ていない
  - 実物の手動の行（種類がページ・成績）での見え方: 「R_更新情報」にまだ無く、検査用の行で見た
  - localStorage が使えない端末の画面: 検査（fake_dom）だけ
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3cf94f3d）: https://github.com/retroeater/mj-logs/tree/main/guide/3cf94f3d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md

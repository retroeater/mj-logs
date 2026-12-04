# CHAT-1204-PRP-60

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: 42671ec31（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ のトップから「きょう」と比較の入口を外し、個別ページの右上にカレンダー・VS のアイコンと購読のシートを置く（プレビューで止まる） Chat-Ref: CHAT-1204-PRP-60 マージ: 判断待ちで止まる 貼る時機: いつでも（CHAT-1204-PRP-59 は完了・マージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-12-03 に平野さんが iPhone のプレビューで見て決めた、pro/ のトップと個別ページの見た目の直しを入れる。個別ページの「出演の予定をカレンダーで受け取る」は、押しても何をすればよいか分からなかった（「URL をコピーしました」と出るだけ）ので、押した後の案内を作る。pro/ は未公開のまま。
決定（2026-12-03、平野さん。docs/decisions/pros.md の CHAT-1203-PRP-54 の節に記録済み）

* pro/ のトップの「きょう」（今日の誕生日・今日の対局・放送）は外す。サイト全体のトップ（top/）で扱う
* 比較ページ（pro/compare/）への入口は pro/ のトップに置かず、個別ページからだけにする
* 個別ページの「ほかの選手と比べる」「出演の予定をカレンダーで受け取る」は、名前の面の右上（☆の隣）にアイコンだけで置く（文言が長いため）。長押し・マウスを乗せたときの説明と読み上げの名前は付ける
* 「比べる」のアイコンは VS。最強戦の「対戦成績」の vs と同じアイコン（同じ部品）にそろえる（最強戦の側の差し替えは次の指示。この指示では部品を作って pro/ で使う）
* カレンダーのアイコンを押すと下からシートを出し、「カレンダーのアプリに追加」（iPhone・Mac。`webcal://`）・「Google カレンダーに追加」（PC）・「URL をコピー」（ほかのアプリ）を並べる。コピーの貼り先の案内（カレンダーのアプリの「URL で追加」「照会カレンダー」などに貼る）と、「スマホの Google カレンダーのアプリからは追加できない。PC で一度追加するとスマホのアプリにも出る」の説明を出す
* 予定の無い選手にもカレンダーの入口を出す（2026-12-03 の決定のまま）

前提（チャット側。平野さんの決定ではない）

* 根拠: Google の公式の説明（Subscribe to someone else's calendar, https://support.google.com/calendar/answer/37100 ）では、URL での購読は PC のブラウザでだけでき、Android・iPhone・iPad のアプリではできない。スマホのブラウザで calendar.google.com を開いた場合にできるかは、この説明でははっきりしない。Google カレンダーに追加するリンクの形（`cid=` に購読の URL を渡す形など）は、公式の文書か実物で確かめて使い、確かめた URL をログに書く。確かめられなければ「Google カレンダーに追加」の行は「PC の Google カレンダーの『他のカレンダー』→『URL で追加』に貼る」の案内に替えて報告する
* シートは pro/ のトップの絞り込みのシート（下から出る形）と同じ部品を使う。閉じる操作・フォーカスの戻り・Esc は既存のシートにそろえる
* 右上に ☆・カレンダー・VS の3つを並べたとき、390px の幅で名前・ふりがなと重ならないこと（重なるなら、名前の側の右の余白をアイコンの分だけ空ける）。押せる大きさは 44px 以上（既存の ☆ と同じ）
* VS のアイコンは、外のアイコンの集まりを新しく入れず、サイトの既存のアイコンと同じ作り方（インラインの SVG など。実物で確かめる）で作り、最強戦でも使える1か所に置く
* 文言は上の決定のとおり。シートの見出しは「<名前> の予定を受け取る」、説明の1行は「放送対局・最強戦・道場の出演が、お使いのカレンダーに自動で入ります」を仮置きとする（仮置きはログに書く）

手順

1. トップ: pro/ のトップから「きょう」の面と、比較ページへの入口を外す（生成・JS・CSS・テスト・`docs/notes/pro-pages.md`。外した部品で使われなくなったものは消す）
2. 個別ページ: 名前の面の右上に、カレンダーと VS のアイコンを ☆ と並べて置き、今の「ほかの選手と比べる」「出演の予定をカレンダーで受け取る」の文言の入口は外す。VS の部品を作る。カレンダーのシートを作る（上の決定と前提のとおり）。テストを足す
3. 確かめ: テストを全部回す（`workers/ask/test/week3.test.mjs:111` の既存の失敗は除く。AIC に伝言済み）。作業ブランチの ref で pro/ を作り直し、pro/ 以外の生成物が変わらないことを確かめる。プレビュー（`Workers Builds: mj` の check-run の Preview URL）を headless Chrome で、390px と PC の幅・明るい配色と暗い配色の4通りでスクリーンショットに撮り（トップ、個別ページ〈予定のある選手・無い選手〉、シートを開いた状態）、`docs/logs/CHAT-1204-PRP-60/` に置く（選手の名前と属性を結び付けた一覧はログに書かない）

止まる条件

* 「Google カレンダーに追加」のリンクの形が確かめられない（前提のとおり案内に替えて進め、報告に書く。止まらない）
* 既存のテストが、上の1件のほかに落ちる
* pro/ 以外の公開中のページの生成物に差が出た
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」には、平野さんに iPhone で見てほしい点（右上のアイコンの並び、シートの文言と動き、「URL をコピー」の後の案内）と仮置きを書く
* マージは冒頭の「マージ:」の行のとおり（cloudflare へは入れない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-60.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。同じ Chat-Ref のコミットなし。origin/work/1204-prp は PRP-59 でマージ済みだったため、ローカルの work/1204-prp を origin/cloudflare（42671ec31）へ fast-forward して始めた（`checkout -B` は使っていない）。未マージの `work/` に pro/ の同じファイルを触るものなし。#641 は open。#641 に着手中のコメント
- Google カレンダーに追加するリンクの形: 公式のヘルプ（https://support.google.com/calendar/answer/37100 ）は、PC のブラウザの「他のカレンダー」→「URL で追加」（https://calendar.google.com/calendar/u/0/r/settings/addbyurl ）での購読だけを説明し、`cid=` などに購読の URL を渡すリンクの形は書いていない。ほかに公式の文書は見つからず、確かめられなかった。前提のとおり行を「PC：URL をコピーして「他のカレンダー」→「URL で追加」に貼る」の案内に替え、行のリンク先はヘルプが示す設定の画面（新しいタブ）にした
- 実装（2833f39d6）:
  - トップ: 「きょう」の器（`TODAY_HTML`）と比較ページの入口の行を外した。`assets/pro.js` の `setupToday()`・`liveItem()`・`todayBirthdays()`・`todayLives()`・`todayLabel()`・`safeHref()` と定数、style.css の `.mj-pro-today*`・`.mj-pro-compare-entry` を消した（`plans.json` は top/ が読むので残す。`data-birthday` は `?birthday=` の絞り込みが使うので残す）
  - 個別ページ: 名前の面の右上に `.mj-pro-actions`（カレンダー・VS・☆。各 44px。カレンダーは JS が動くまで hidden。title と aria-label に「出演の予定をカレンダーで受け取る」「ほかの選手と比べる」）。VS とカレンダーのアイコンは `scripts/lib/icons.py` の `line_icon()`（インラインの SVG、線・currentColor）。名前の1行目だけ右を 120px 空ける（`.mj-pro-name::before` の浮かせた箱）。文言の行（`ics_entry()`・`compare_entry()`）は消した
  - シート: `ics_sheet()`（全員。見出し・説明・3行・案内・注記・「閉じる」）。開閉は `assets/pro.js` の `sheetToggle()` にまとめ、トップの絞り込みのシートも同じ関数を使う（Tab の巡回の対象を `button` から `button, a[href], input` に広げた。トップのシートには a・input が無いので動きは同じ）。「URL をコピー」の後の案内は `icsCopyStatus()`
  - テスト: test_pro_ics（右上のアイコンの属性と並び・シートの行〈予定あり・なし〉・コピーのボタンと入力欄・案内の文）、test_pro_compare（入口は VS のアイコンだけ、トップに無い）、test_pro_favorites（「きょう」の器が無い。JS の「きょう」のテストは関数と一緒に消した）、test_pro_pages（予定が無いときの面は空）。修正前（42671ec31）のコードに新しいテストを当てると 6 件が落ちることを確かめた（`git worktree` で HEAD を出し、テストのファイルだけ写して実行: failures=1, errors=5）
  - docs/notes/pro-pages.md の該当の節を直した
- テスト（2833f39d6）: Python 2,599 件 OK（`python3 -m unittest discover -s scripts/tests`）。Node は ask 243・pros-redirect 8・scheduler 47 がすべて pass（`workers/ask/test/week3.test.mjs:111` も、この時点の cloudflare では通るようになっていた）
- ローカルの確かめ（テストの部品で個別ページを1枚作り、`python3 -m http.server` と Playwright で 390px・明るい・暗い配色）: アイコン3つが 44px で並び、5字の名前は2行に折り返して重ならない（名前の箱の右端 358px、アイコンの左端 238px、名前の1行目は浮かせた箱の左まで）。アイコンを押すとシートが開きフォーカスがシートへ、`aria-expanded` が true、Esc で閉じてフォーカスがアイコンへ戻る
- 作り直し: 作業ブランチの ref で `regenerate-page.yml`（`target_page: pro_pages`）を起動（run 47265240934。起動前に実行中・待ちの run なし）→ success。生成のコミット 986cc3016 は 1,099 ファイルで、すべて `pro/` の `index.html`（トップ1・個別ページ 1,098）。`git diff --name-only` で `pro/` の外のファイルは0（件名に `workers/pros-redirect/data.json` とあるが中身の差は無し）。`plans.ics`・`plans.json`・`search.json`・`compare.json` も変わらず
- 自己レビュー（新しい文脈のサブエージェント、1回目は 42671ec31..2833f39d6、2回目は 986cc3016..71d4fb1fb）:

  | 指摘 | 扱い |
  |---|---|
  | `docs/notes/static-generation.md` の「ページの一覧」の pro/ の行に「きょう」が残る | 直した（71d4fb1fb、docs のみのコミット） |
  | 空の `pro_ics_status`（role="status"）を `display:none` にすると読み上げの木から外れ、案内が読まれない恐れ | 直した（275530042。空のときは margin 0） |
  | 任意: `.mj-pro-ics-lead`・`.mj-pro-ics-status` に `.mj-pro` が付いていない | 直した（275530042） |
  | 任意: 「Google カレンダーに追加」の題のまま中身は貼り方の案内で、押しても追加されない。`u/0` は複数アカウントでは最初のアカウントで開く | 意図どおり（題は決定の文言。指示の前提のとおり行を案内に替えた。判断が必要なことに書いた） |
  | 任意: pro-pages.md の「サイト全体のトップ top/ で扱う」は決定に無いのでは | 意図どおり（指示文の決定に「サイト全体のトップ（top/）で扱う」とある） |
  | 任意: ☆・カレンダーが出ないときも名前の右を 120px 空けたまま | 意図どおり（害なし） |
  | 2回目: 要修正なし。任意: `.mj-pro-ics-url` に `.mj-pro` が無い・「URL をコピー」を続けて押すと同じ文で2回目が読まれないことがある・写せなかったときのフォーカスの移動が読み上げを遮ることがある | 見送り（形の不ぞろい・前からある動きで、今回の目的の外。必要なら次の指示で） |
- プレビューの確かめ（Workers Builds: mj は 986cc3016・71d4fb1fb とも success。Playwright・UA に mj-internal。予定のある選手・無い選手を1人ずつ）:
  - トップ: `#pro_today` と比較ページへの入口のリンクが無い（4通りとも）
  - 個別ページ: 右上のアイコン3つはどれも 44×44。390px ではアイコンの箱が x=238〜370・y=92〜136、名前の1行目は x=116〜228/231 で、アイコンの左端より左に収まり、2行目（y=137〜）とふりがな（y=172〜）はアイコンの下。5字以上の名前は2行に折り返す。「ほかの選手と比べる」の文言の行は無い
  - シート: アイコンを押すとシートが開きフォーカスがシートへ・`aria-expanded` が true。Tab・Shift+Tab でフォーカスがシートの外に出ない。幕を押すと閉じてフォーカスがアイコンへ戻る（4通りとも）。Esc で閉じるのはローカルで確かめた
  - 「URL をコピー」（71d4fb1fb のプレビュー、クリップボードの許可を与えた Chromium）: `https://ryoei.pro/pro/<slug>/plans.ics` が写り、シートに「コピーしました。カレンダーのアプリの「URL で追加」「照会カレンダー」などに貼ってください」が出る
  - スクリーンショット 18枚を `docs/logs/CHAT-1204-PRP-60/` に置いた（`top-`・`player-plans-`・`player-noplans-`・`sheet-` × `390`/`pc` × `light`/`dark` の16枚と、コピーの後の `sheet-copied-390-light`/`dark`。390px は deviceScaleFactor 2）
- テスト（71d4fb1fb）: Python 2,599 件 OK、Node は ask 243・pros-redirect 8・scheduler 47 すべて pass
- docs/decisions/pros.md に「2026-12-04（CHAT-1204-PRP-60）」の節を足した（決定は PRP-54 の節に記録済み、作業中の回答なし）

## 報告

- 状態: 判断待ち / 続き: CHAT-1204-PRP-61
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-60.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: プレビューあり（URL は最終報告。pro/ のトップと個別ページ）
- マージ: 未（指示の「マージ: 判断待ちで止まる」のとおり）
- issue: #641
- 判断が必要なこと:
  - iPhone で見てほしい点: (1) 名前の面の右上のアイコンの並び（カレンダー・VS・☆。仮置き）と、5字以上の名前が2行に折り返すこと（390px で名前と重ならないよう、名前の1行目の右を 120px 空けたため。4字までは1行） (2) シートの文言と動き（開く・「閉じる」・幕を押す・下へのスクロール） (3) 「URL をコピー」の後の案内の文と、iPhone のカレンダーの「照会カレンダー」に貼れるか (4) 「カレンダーのアプリに追加」（webcal://）を押したときに iPhone のカレンダーの購読の画面が出るか
  - 「Google カレンダーに追加」: 追加のリンクの形（`cid=` など）は公式の文書で確かめられなかったので、行は「PC：URL をコピーして「他のカレンダー」→「URL で追加」に貼る」の案内にし、押すと公式のヘルプが示す「URL で追加」の設定の画面（`calendar.google.com/calendar/u/0/r/settings/addbyurl`、新しいタブ）を開く形にした。題は決定の文言のままで、押しても追加はされない。題を「Google カレンダー（PC）」などに替えるか。複数の Google アカウントで入っている人は最初のアカウントで開く
  - 仮置き: シートの見出し「<名前> の予定を受け取る」、説明の1行「放送対局・最強戦・道場の出演が、お使いのカレンダーに自動で入ります」、閉じるボタンの「閉じる」、アイコンの並び、VS・カレンダーのアイコンの絵（`scripts/lib/icons.py`）、行の補足の文（「iPhone・Mac」「ほかのアプリ」）
  - 次の指示: 最強戦の「対戦成績」の VS（今は丸の中の文字の「VS」）を `scripts/lib/icons.py` の `line_icon("vs")` に替える
  - 指示文の雛形の行の欠け: なし
- 未確認の項目:
  - iPhone・Android の実機での見え方と、webcal:// のリンク・コピーの動き（Chromium だけで確かめた）
  - Google カレンダーの「URL で追加」に貼って購読できるか（Google のアカウントでの操作はしていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c1d708a6）: https://github.com/retroeater/mj-logs/tree/main/guide/c1d708a6

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1d708a6/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

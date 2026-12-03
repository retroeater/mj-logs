# CHAT-1203-TRP-04

- 着手日時: 2026-12-03
- 対象issue: #706
- ブランチ: work/1203-trp
- 着手時HEAD: 27f094895

## 指示

【Claude作成】Claude Code 向け指示：検索欄に自前の消去の ✕ を付ける（#706、books/ を除く7ページ）、プレビューで止まる Chat-Ref: CHAT-1203-TRP-04 マージ: 判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-trp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-trp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#706: ブラウザが `type="search"` に付ける消去の ✕ に頼っている検索欄は、iPhone の Safari で ✕ が出ない。鳳凰戦などの個人成績の検索欄と同じ自前の ✕ に替え、どの端末でも同じ ✕ が出るようにする。プレビューまで作って止まる。
決定（2026-12-03、平野さん）

* 対象は books/ を除く、ブラウザの ✕ に頼っている検索欄すべて（title/・live/・wayhome/・mtsuku/・study/・exam/・saikyo/vs/）。books/ はリニューアル（BKS 系列）の中で同じ形にしてもらう
* ✕ の見た目と動きは、鳳凰戦などの個人成績の自前の ✕（`.mj-houou-clear`）にそろえる。ブラウザの ✕ は PC でも消し、どの端末でも自前の ✕ だけにする（端末を見分ける処理は作らない）
* マージはプレビュー（PC と iPhone）を見てから決める

前提（チャット側。平野さんの決定ではない）

* CHAT-1203-TRP-03 のログ（`## 経過` の「前提との食い違い」）の洗い出し: ブラウザの ✕ に頼っている欄は title/・live/（`mj-saikyo-n-search-input`）、books/・wayhome/・mtsuku/・study/・exam/（`mj-filter-input`）、saikyo/vs/（`mj-saikyo-n-vs-input`）。自前の ✕ を持つ欄は `mj-houou-search-input`（saikyo/players/ ほかの選手ページ・pro/・log/）で、`style.css` でブラウザの ✕ を消している。#706 の本文にも一覧がある。今の実物で洗い直し、増減があればログに書く（要確認）
* `mj-filter-input` は books/ と共有している。books/ の見た目と動き（ブラウザの ✕ を含む）は今のまま残す（class 単位で ✕ を消すと books/ からも消えるので、対象のページだけに効く形にする）
* 自前の ✕ の出す・隠すの条件（文字があるときだけ出すか）、押した後のフォーカス（キーボードが開くか）、押した後に検索の結果を空に戻す処理は、`.mj-houou-clear` の実物の動きに合わせる（関数と行番号をログに書く）。title/ の「最近見た選手」（TRP-01・02）は、✕ で欄を空にしたときに出る動きを保つ
* #252「検索 input を type="search" にする」（open）は別の論点で、今回は触らない
* books/ を変える未マージの work/ ブランチ（BKS 系列）があるかもしれない（要確認）

手順

1. 確かめて `## 経過` に書く（食い違えば止まる）: #706 の Open/Closed（Closed なら止まる）／対象の欄の洗い直し（ページ・class・ファイル）／`.mj-houou-clear` の作り（HTML・CSS・JS の場所と行番号、動き）／`git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変えるファイルの同じ行・関数・節を変えていないか
2. 決定のとおり作る。テストを回し、docs/notes/self-review.md のとおりレビューする。作業ブランチに push してプレビューを用意し、対象の各ページで次を `## 経過` に書く: 文字を入れると ✕ が出る／✕ で欄が空になり、ページが検索前の表示に戻る／PC の Chrome でブラウザの ✕ が二重に出ない／books/ が変わっていない（ブラウザの ✕ が今のまま出る）／title/ で ✕ の後に「最近見た選手」が出る。幅 360px と PC 幅、明るい配色と暗い配色
3. docs を直す: 検索欄の部品を説明する docs/notes/ の該当の節（design.md など。実物で探す）に、自前の ✕ にそろえたことを書く（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる。同じ趣旨の記述は置き換え・拡張してよい）。docs/decisions/ の該当の分野に上の決定を足す。#706 に着手中のコメント（本文・状態・ラベルは変えない）

止まる条件

* 手順1の前提が実物と食い違う、#706 が Closed、他セッションの着手中コメントがある
* 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* 差分が次の範囲を超える: 対象7ページの検索欄の HTML（生成スクリプトとテンプレート）・CSS・JS、それらのテスト、生成物の対象ページ（同じ JS・CSS を読むほかのページで、読み込みの版の値だけが変わるものは許す）、上の docs、ログ。books/ の見た目や動きが変わる差分が出たら止まる
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない。報告に対象ページのパスの一覧を書く）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-TRP-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1203-TRP-04` のコミットはどのブランチにも無い。`TRP` は TRP-01〜03 と同じ系列（最初の指示ではない）
- 作業ブランチ: リモートの `work/1203-trp`（6979de9cd）はマージ済み（`origin/cloudflare` の祖先）。ローカルの `work/1203-trp` も同じ 6979de9cd で `origin/cloudflare` の祖先のため、docs/notes/cloud-sessions.md「作業ブランチの用意」の「ローカルにあり origin/cloudflare の祖先」に当たり、`git merge --ff-only origin/cloudflare` で 27f094895 に進めた（`checkout -B` は使っていない）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない（指示文は改行が詰まった形で貼られた。そのまま写した）
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- issue: #706 は open（ラベル「分野: UI/UX」）。コメントは着手前に0件で、他セッションの着手中は無い。着手中のコメントを書いた（本文・状態・ラベルは変えていない）
- 0章ゲート: CLAUDE.md 23,378 バイト・handover.md 23,826 バイト（今回は触らない）。origin/cloudflare の直近8コミットは AIC（ask の Worker）・PRP の docs で、検索欄と重ならない
- 手順1（対象の洗い直し、27f094895）: 生成物の `<input type="search">` は15ページ。ブラウザの ✕ に頼っている欄は前提どおり8ページで、増減なし
  - `mj-saikyo-n-search-input`: `title/`（`#title_filter`、`scripts/generate_title_pages.py` の `search_html()`）、`live/`（`#live_filter`、`scripts/generate_live_pages.py` の `build_search()`）
  - `mj-filter-input`: `wayhome/`・`mtsuku/`・`study/`・`exam/`（`#info_filter`、`scripts/lib/wayhome.py` の `build_filterbar_html()`。入れ物は `.mj-video-filter-search`）、`books/`（`#books_filter`、`scripts/generate_books_pages.py`。入れ物は `.mj-video-filter-search` ではない）
  - `mj-saikyo-n-vs-input`: `saikyo/vs/`（`#saikyo_vs_left_input`・`#saikyo_vs_right_input`、`scripts/generate_saikyo_pages.py` の `build_vs_card()`）
  - 自前の ✕ を持つ欄（`mj-houou-search-input`）: `houou/players/`・`saikyo/players/`・`ouka/players/`・`jwrc/players/`・`wrcr/players/`・`pro/`（`#houou_search`）、`log/`（`#log_search`）。JS で作る `type="search"` の欄は無い（`git grep` で `.type = ` を見た）
- 手順1（`.mj-houou-clear` の作り、行番号は origin/cloudflare 27f094895）:
  - HTML: `scripts/generate_houou_pages.py:427`（`<button type="button" id="houou_clear" class="mj-houou-clear" aria-label="入力を消す" hidden>×</button>` を入力欄の直後、`.mj-houou-search` の中）、`scripts/generate_log_pages.py:479`（`#log_clear`、同じ形）
  - CSS: `style.css:4084-4088`（`.mj-houou-search-input::-webkit-search-cancel-button` を `display: none`）、`style.css:4095-4103`（`.mj-houou-clear` 32px・丸・地の色）を `style.css:6032-6037`（44px・地なし・`--mj-n-muted` の字）が上書き。入れ物 `.mj-houou-search` の右の余白は 4px（`style.css:6012`）
  - JS（動き）: 出す・隠す = 描き直しのたびに `clear.hidden = !input.value`（`assets/saikyo.js:851` の `render()`、`assets/league.js:320`、`assets/log.js:479`）。押したとき = 欄を空にし、✕ を隠し、検索前の表示に戻し（`reset()`／`close()`＋`onClear`／`update()`）、`input.focus()` で欄へ戻る（`assets/saikyo.js:1095-1100`、`assets/league.js:415-422`、`assets/log.js:540-545`）。mousedown の preventDefault は無い（押すと欄からフォーカスが外れ、click で戻す）
- 手順1（未マージの work/ ブランチ）: 触るファイルを変えるのは `work/1101-prp-pub`・`work/1203-prp-yt`（同じ PRP 系列で中身もほぼ同じ）。どちらも `assets/saikyo.js`・`scripts/generate_live_pages.py`・`scripts/generate_saikyo_pages.py`・`scripts/generate_title_pages.py`・`scripts/lib/wayhome.py`・`style.css` を変えるが、箇所は別（saikyo.js は個人成績の 688-711・953-991 行〈SNS のアイコン・写真のリンク〉、generate_live_pages.py は import・`person_label`・`build_player_card`・`extra_head`・`build_individual`・`page_outputs`、generate_saikyo_pages.py は import・`build_years_body`・`players_data`・`build_new_top_body`・`write_menu`、generate_title_pages.py は import・`period_date`〜`period_body`・`pages()`、lib/wayhome.py は import・437・582 行付近、style.css は 4202 行以降の pro/ の節）。今回触る `search_html()`・`build_search()`・`build_vs_card()`・`build_filterbar_html()`、saikyo.js の対戦成績の部分（310-650 行）、style.css の 1380・1722・2292-2340・4084 行付近とは重ならない。books/ を変える未マージのブランチは `work/1101-prp-pub`（`scripts/generate_books_pages.py`）だけで、今回は books/ を触らない。BKS 系列の未マージの work/ ブランチは無い
- 手順2（作り）:
  - 4つの生成のところで、入力欄の直後に `<button type="button" id="<欄の id>_clear" class="mj-houou-clear" aria-label="入力を消す" hidden>×</button>` を置いた（id は `title_filter_clear`・`live_filter_clear`・`info_filter_clear`・`saikyo_vs_left_clear`／`saikyo_vs_right_clear`）。見た目は class `mj-houou-clear` をそのまま使う
  - CSS: ブラウザの ✕ を消す既存の規則（`.mj-houou-search-input::-webkit-search-cancel-button`）に `.mj-saikyo-n-search-input`・`.mj-saikyo-n-vs-input`・`.mj-video-filter-search .mj-filter-input` を足した（books/ は入れ物 `.mj-video-filter-search` を持たないので効かない）。title/・live/ は ✕ を枠（`.mj-saikyo-n-search`）の中に並べ、右の余白を houou/ と同じ 4px にした（前は「live/ には消すボタンが無いので 12px」）。帰り道など・対戦成績は枠を入力欄が持つので、✕ を入力欄の右端に重ね（入れ物を `position: relative`）、文字のある間（`:not(:placeholder-shown)`）だけ右に 44px の余白を空ける（対戦成績は空のとき 360px で「対戦相手」が収まる幅を保つため）
  - JS: 各ページの描き直し（title.js の `applyFilter()`、live.js・video_wayhome.js の `render()`）と入力のたびに `hidden = !value`。押したら、入力の待ちを止め、欄を空にし、描き直して（title/ は `applyFilter()` が最近見た選手も出す）、`focus()` で欄へ戻る。対戦成績（saikyo.js）は、「変更」の後に欄の外へ出たら元の選手に戻す `leaveIfOutside()` が ✕ を押す間に動かないよう、押し始め（pointerdown）で印を立て（iPhone の Safari ではボタンにフォーカスが移らないため）、✕ にフォーカスがある間も外とみなさない。押したら候補を出し直す（`applySuggest`）。Esc（`bindFilterKeys`）と `restoreCard`・「変更」で欄を空にしたときも ✕ を隠す
  - テスト: `scripts/tests/test_search_clear.py`（新規、4件）。5つの欄の直後に自前の ✕（class・`type="button"`・`aria-label`・`hidden`）があること、id が重ならないこと、ブラウザの ✕ を消す規則に4つの欄が入っていて、`.mj-filter-input` 単独（books/ に効く形）は入っていないこと
  - 修正前のコードで落ちること: origin/cloudflare 相当の HEAD（27f094895 に log だけ足したもの）の worktree に新しいテストだけを置いて回すと `FAILED (failures=6, errors=1)`
  - `python3 -m unittest discover -s scripts/tests`: 2477件 OK。`node --check` は4つの JS とも通る
- 手順2（生成物）: 実行中・待ちの run が0件であることを見てから、`regenerate-page.yml` を作業ブランチで起動した（シートを読む）
  - dry run（run 47047517440、対象 `title_pages live_pages saikyo_pages video_wayhome mtsuku study exam`、`compare_ref=origin/cloudflare`）: 注釈「compare: 差分あり 7 件」で、`exam/`・`live/`・`mtsuku/`・`saikyo/vs/`・`study/`・`title/`・`wayhome/` の `index.html` が各2行（1行の入れ替え）
  - 本実行（run 47047915080）: success、コミット 31192298d。差分は上の7ページの各1行（✕ のボタンの追加）と、`sitemap-exam.xml`・`sitemap-mtsuku.xml`・`sitemap-saikyo.xml`・`sitemap-wayhome.xml` の lastmod 各1行（2026-12-03）だけ。シートの値の変化は混ざっていない。books/ の生成物は変わっていない。title/・live/ などの JS・CSS の読み込みは版の値を持たないので、ほかのページの生成物は変わらない
- 手順2（ローカルの確かめ、`python3 -m http.server` で作業ブランチを配り Playwright の Chromium）: 8ページ × 幅 360・1280 × 明るい・暗い配色の32通り。対象の7ページの28通りすべてで、最初は ✕ が隠れている → 文字を入れると出る（44×44px、欄の縦の中央、帰り道など・対戦成績は欄の右端に合う）→ 押すと欄が空・✕ が隠れる・フォーカスが欄・ページの状態が入力前と同じ（title/: 現タイトルホルダーの面が出て結果が隠れ、最近見た選手が出る／live/: ライブ等の段が出て URL の `?q=` が消える／帰り道など: 隠れたカードが0件・0件の知らせが空／対戦成績: 候補が隠れる）。ページのエラーは0件
  - ブラウザの ✕: `getComputedStyle` の疑似要素の値は全ページで `block` と返り見分けに使えないので、入力後のスクリーンショットで見た。対象の7ページは自前の ✕ が1つだけ（灰色の細い ×）、books/ はブラウザの ✕（太い黒の ×）が今のまま出る（幅 360・1280）
  - 対戦成績: `?name=近藤千雄` で「変更」→ 入力 → ✕ で、欄のまま・空・フォーカスが欄（元の選手に戻らない）、その後に欄の外を押すと元の選手に戻り ✕ も隠れる。右の欄は ✕ の後に同卓者の候補8件が出直す。マウスと、iPhone 13 のエミュレーション（タップ）の両方で同じ
  - `?q=`・`?name=` で来たとき（title/・live/・mtsuku/）は最初から ✕ が出て、Esc で欄を空にすると隠れる。対戦成績の Esc も同じ
  - iPhone 13 のエミュレーションで title/ に入力 → ✕ をタップすると、最近見た選手と現タイトルホルダーの面が出て、フォーカスは欄
- 手順3: docs を直した（cad88a738）。`docs/notes/design.md`「4. 部品」の表に「検索欄の消すボタン」の行を足した（同じ趣旨の記述は無かった。houou/ の自前の ✕ は `docs/notes/houou-top.md`「選手を探す部品」に1行あるだけで、矛盾しない）。`docs/notes/title-pages.md` の「最近見た選手」の Esc の文の後に、✕ で空にしたときも最近見た選手を出す1文を足した。決定は `docs/decisions/design-renewal.md`（新サイトの部品の分野）に足した
- プレビュー: 作業ブランチの push ごとに Workers Builds「mj」が success。配信の sha1 が作業ブランチのファイルと一致することを、`assets/title.js`・`assets/live.js`・`assets/saikyo.js`・`video_wayhome.js`・`style.css`・`title/index.html`・`saikyo/vs/index.html`・`wayhome/index.html`・`books/index.html` で確かめた（最後は 0b63ac33c）。上のローカルの確かめと同じものをプレビューで回し、28通りすべて期待どおり・ページのエラー0件、books/ はブラウザの ✕ のまま（スクリーンショット）
- セルフレビュー（docs/notes/self-review.md、新しい文脈のサブエージェント）:
  - 1回目（差分全体 deaeee396・31192298d）: 要修正なし、提案3件

| 指摘 | 扱い |
|---|---|
| saikyo/vs: ✕ の上で押し始めて click にならない（ずらして離す・スクロールに変わる）と `clearing` が立ったまま残り、欄の外へ出ても元の選手に戻らない | 直した（ef0f5ee81。次に押す・キーを押すときに下ろす）。直す前のプレビューで「変更」→ 入力 → ✕ の上で押してずらして離す → 外を押すと戻らない（`inputHidden: false`）、直した後は戻る（`inputHidden: true, picked: true`） |
| DOM に結びつく分岐（`clearing`・`leaveIfOutside`・各ページの出す・隠す）に検査が無い | `簡略化:` の1行で上限と次の一手（Playwright で「変更」→ 入力 → ✕ → 外を押す）を残した（ef0f5ee81）。HTML・CSS の側は `test_search_clear.py` が見る |
| saikyo/vs: ✕ の click で候補を2回描く | 直した（ef0f5ee81。欄にフォーカスが残っていたときだけ click の中で描く） |

  - 2回目（ef0f5ee81 の差分だけ）: 3件とも直っている、新しく壊したものは無い。要修正なし、提案2件

| 指摘 | 扱い |
|---|---|
| A: Mac の Safari・Firefox（クリックでボタンにフォーカスが移らない）では、✕ の上で押してずらして離した後、外を押して `clearing` を下ろしても blur が起きず元に戻らない | 直した（0b63ac33c。下ろしたときに `leaveIfOutside()` で見直す）。Chromium でフォーカスを body にして同じ場面を作り、直す前は戻らない、直した後は戻ることを確かめた。✕ を押し直す・欄を押す場面は直す前と同じ（欄のまま） |
| B: iPhone で ✕ に触れた指がスクロールに変わる（pointercancel）と `clearing` が立ったまま残り、キーボードの「完了」で欄が blur しても戻らない | 直した（0b63ac33c。`pointercancel` でも下ろす）。イベントを送って同じ場面を作り、直す前は戻らない、直した後は戻ることを確かめた |

  - 0b63ac33c は2回目のレビューの後の直しで、レビューを受けていない（`## 報告` の「判断が必要なこと」に書いた）
- 未マージの work/ ブランチ（最後、0b63ac33c）: 未マージの12本それぞれで `git merge-tree` を HEAD と origin/cloudflare の両方で取り、HEAD とだけ衝突するファイルは0件。触るファイルが重なるのは `work/1101-prp-pub`・`work/1203-prp-yt`（上に書いた別の箇所）と `work/1203-prp-s1`（`style.css`・`wayhome/index.html`・`sitemap-wayhome.xml`、衝突なし）
- マージのときの自動の再生成: `scripts/lib/wayhome.py` を変えたので、cloudflare へのマージで `regenerate-page.yml` が `scripts/lib/` の変更として全ページ（凍結のページを除く）を作り直す（`scripts/regenerate.py` の `SHARED`）。その時点までのシートの変更も全ページでまとめて本番に出る（docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」）
- 確かめのスクリプト（Playwright。`check_clear.js`・`edge.js`・`stuck.js`・`stuck2.js`・`cancel.js`・`books_shot.js`）は scratchpad に置いた使い捨て（コミットしていない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1203-TRP-05
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1203-TRP-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: プレビューあり（URL は最終報告）。対象ページ: /title/・/live/・/wayhome/・/mtsuku/・/study/・/exam/・/saikyo/vs/（変わらないことを見る: /books/）。この版の印: /saikyo/vs/ の左の欄に文字を入れると、欄の中の右端に灰色の「×」が出る（PC の Chrome でも1つだけ）
- マージ: 未（平野さんの判断待ち）
- issue: #706
- 判断が必要なこと:
  - マージの可否（プレビューを PC と iPhone で見てから、の決定どおり）
  - 0b63ac33c（saikyo/vs の ✕ の押し始めの印を下ろしたときに外へ出たかを見直す・pointercancel でも下ろす）は2回目のレビューの後の直しで、レビューを受けていない
  - マージすると、`scripts/lib/wayhome.py` を変えたため、自動の再生成が全ページ（凍結のページを除く）を作り直し、その時点までのシートの変更もまとめて本番に出る
- 未確認の項目: iPhone の Safari の実機での見え方と動き（✕ が出る・押すと空になり欄に戻る・title/ で最近見た選手が出る、saikyo/vs の「変更」の後の ✕）。セッションが確かめたのは Chromium と iPhone 13 のエミュレーションまで
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a8f31210）: https://github.com/retroeater/mj-logs/tree/main/guide/a8f31210

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9a6ee9ac.md

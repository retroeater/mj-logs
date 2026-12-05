# CHAT-1206-LVP-82

- 着手日時: 2026-12-06
- 対象issue: #695
- ブランチ: work/1206-lvp
- 着手時HEAD: 23db9b7e70

## 指示

【Claude作成】Claude Code 向け指示：#695 の残り（年をまたぐ日付の折り返し・切れと「メンバー限定」の札の位置）を live/ と pro/ で直し、機械的な確かめが通ればマージして #695 を閉じる
Chat-Ref: CHAT-1206-LVP-82
マージ: 承認済み（チャットで）。ただし下の「止まる条件」の機械的な確かめが1つでも通らなければ、マージせずに判断待ちで止まる（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の例外 #372）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1206-LVP-81 の 360px の確かめで残った #695 の崩れ（年をまたぐ「最初〜最後」の日付が、live/ のトップの行では日付の途中で折り返し、pro/ の個別ページの「放送対局」の欄では末尾が「…」で切れる）を直す。あわせて、その2か所で「メンバー限定」の札が日付の次の行に下がる点を直す。直しが本番に入り 360px で問題が無ければ #695 を閉じる。この指示は LVP-81 の判断待ち（#695 を閉じるか）への回答の続き。

### 決定（2026-12-06、平野さん）
- #695 の残りは「直す」（閉じずに直す）
- 「メンバー限定」の札も一緒に直す（チャット側の案B: 札は日付の後ろに続け、同じ行に入らないときだけ次の行へ。平野さんはチャットの図で、案A〈今のまま次の行〉と並べて見て選んだ）
- マージは、下の「止まる条件」の機械的な確かめがすべて通ればしてよい（ほかの問いと分けて認めた。平野さんはプレビューを見ない）

### 前提（チャット側。平野さんの決定ではない）
- 直す形はチャット側の案（平野さんは細部を決めていない）:
  - 年をまたぐ日付は「〜」の位置でだけ折り返す（「2024年10月17日〜」の次の行に「2025年1月14日」）。日付の途中（「1｜月」など）では折り返さない。1行に入るときは1行のまま
  - pro/ の「放送対局」の欄の日付の行は2行まで出し、「…」で日付を切らない（題の行は今の1行・「…」のまま）
  - 札（案Bの見本）: 1行目「2024年10月17日〜」、2行目「2025年1月14日 [メンバー限定]」。年をまたがない行は「2026年12月3日 [メンバー限定]」の1行。札が日付の最後の行に入らないときは、札だけを次の行へ（札の中では折り返さない）。札が行頭に来たときは左の余白を出さない（CHAT-1128-LVP-54 の G の直しを崩さない）
  - 対象は3か所: live/ のトップの行・live/ の個別ページの「他の対局」のカード・pro/ の個別ページの「放送対局」の欄（「放送対局（実況・解説）」の欄も同じ部品なら含める）。「他の対局」のカードは LVP-81 の確かめで折り返さなかったので、変えずに確かめるだけでよい。トップの段のカード・期・タイトル戦のページの行（「〜更新」の形）は #714 の範囲なので変えない
- 読んだ実物（origin/cloudflare 23db9b7、チャット側が読んだ。行番号は目安）:
  - `scripts/generate_live_pages.py` の `date_span_label()`（646 行付近）が日付の文字を作り、`build_page_row()`（800 行付近）がトップの行の2行目を `{日付}{札}` で作る。札は ` {MEMBERS_BADGE}`（半角空白＋`.mj-members` の span）
  - live/ のトップの行の2行目は `.mj-live-n-sub`（style.css 2804 行付近）で `overflow-wrap: anywhere`。日付の途中で折り返すのはこれによると見ている（要確認）
  - pro/ は `scripts/generate_pro_pages.py` が `live_pages.date_span_label()` を呼ぶ（355 行付近）。style.css の「放送対局の行は題と日付を1行に収める」（5280 行付近、`.mj-pro-live :is(.mj-houou-card-title, .mj-houou-card-text)` に `nowrap`・`ellipsis`）と、「札のある日付の行だけ折り返す」（5340 行付近、`:has(.mj-members)` で `display: flex; flex-wrap: wrap`）。flex のため、日付が2行になると札は必ず次の行へ下がる見込み（要確認）
  - 札の部品は `.mj-members`（style.css 2814 行付近。`inline-block`・`nowrap`・`margin-left: 4px`）
  - 生成済みのファイルや部品のクラスを読むテストは `scripts/tests/test_live_pages.py`・`test_pro_pages.py`・`test_study.py`（`date_span_label`・`mj-members`・`mj-live-n-sub`・`mj-pro-live` の語で grep した結果）
- 直し方（日付の文字の中を折り返さない span で包む、CSS だけで直す、など）は Code が選んでよい。ただし `date_span_label()` は live/ と pro/ の両方が使う共有の関数なので、変えるなら CLAUDE.md「判断・作業の原則」の共有の関数の扱い（参照を洗い、マージ前に関係するページを再生成して差分を確かめる）に従う
- 2026-12-06 朝にチャット側が REST で見た範囲では、未マージの work/ ブランチのうち style.css を変えているのは work/1206-top だけで、`.mj-houou-sheet`（6800 行付近）の変更だった（重なり無しと見ている。着手時に Code が確かめる）
- LVP-81 の数（年をまたぐ行はトップの行 969 のうち 30 行・pro/ の個別ページ 37）は LVP-81 のログの手順2による。再生成でシートの変化が入ると動くことがある

## 手順
1. **着手前の確かめと前のログ**: #695 が open で、ほかのセッションの着手中のコメントが無いことを確かめ、着手中をコメントする。LVP-81 のログ（docs/logs/CHAT-1206-LVP-81.md）の `## 報告` の「状態:」の行の末尾に ` / 続き: CHAT-1206-LVP-82` を足す（ログの書き換えは CLAUDE.md「作業ログ」節のとおり）。`git branch -r --no-merged origin/cloudflare` の各ブランチで、style.css の上の3つの規則・`date_span_label()`・`build_page_row()`・`generate_pro_pages.py` の放送対局の行と重なる変更が無いかを見てログに書く
2. **直し・再生成・機械的な確かめ**: 上の「前提」の形に直す。変える前の文言・クラス（`mj-live-n-sub`・`mj-houou-card-text`・`mj-members`・`date_span_label`・`〜`）で `git grep` し、読む側（生成済みのファイルを読む `scripts/tests/` のテストを含む）をログに列挙して必要なら直す（docs/notes/self-review.md「渡すもの」）。関係するページを再生成してコミットし、**その後で** `python3 -m unittest discover -s scripts/tests` の全件を流す。作業ブランチのプレビュー（docs/notes/cloud-sessions.md「プレビュー」）を headless Chrome の 360px と 375px で開き（UA に `mj-internal`）、下の「止まる条件」の確かめをすべて行う。開くページは少なくとも: live/ のトップ（`?q=加護優愛`・`?player=夏目一花`、年をまたぐ行を含む）・`live/ourai/12/f.html`・`live/gpmax/10/b16-a.html`・pro/ の `pro/ichika.natsume.38/`・`pro/akio.hanaoka.16/`（年をまたぐ行とメンバー限定の行を含む選手。無ければ代わりを選んでログに書く）。年をまたぐ行は、生成物から全件（トップの行・pro/ の個別ページの欄）を数えて、折り返しの位置を機械的に確かめる（スクリーンショットだけにしない）。各ページの 360px のスクリーンショットを直す前（本番）と直した後（プレビュー）で見比べる。最終報告の前に docs/notes/self-review.md のとおりサブエージェントにレビューさせる
3. **マージ・本番の確かめ・#695・記録**: 止まる条件に1つも当たらなければ、CLAUDE.md「ブランチ運用」のとおりマージする。本番（`?v=<未使用の値>` 付き、UA に `mj-internal`）で手順2の 360px の確かめのうち折り返しの位置・はみ出し・横スクロールを繰り返す。本番の反映が15分で確かめられなければ「未確認の項目」に回して完了にし、#695 は閉じない（チャット側が後で確かめる）。本番で問題が無ければ、#695 に確かめた結果（ログの手順3の節を引用）をコメントし、「状況:」ラベルを外して閉じる（残る論点は #714・#705 で、新しく起票は要らない見込み。ほかに残るものがあれば起票してから閉じる）。docs/decisions/live.md（pro/ の部分は docs/decisions/pros.md にも参照の1行）と、形が変わったなら docs/notes/live-page-design.md・docs/notes/pro-pages.md の該当の記述を直す

## 止まる条件
- #695 が closed、またはほかのセッションの着手中のコメントがある
- 「前提」の実物の記述（関数・CSS の規則の場所と働き）が食い違い、直す形を決め直す必要がある。**決定・前提に無い形を選ぶ必要が出たら、マージせずに止まる**（仮置きの形を本番に出さない）
- 未マージの work/ ブランチが、上の3つの CSS の規則・`date_span_label()`・`build_page_row()`・pro/ の放送対局の行の生成と同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。docs/decisions・docs/logs の末尾の追記どうしは両方を残して解いてよい）
- 機械的な確かめ（マージの条件。360px と 375px の両方で、1つでも外れたらマージせずに判断待ちで止まり、外れた行・ページを表で書く）:
  - (a) 年をまたぐ日付が日付の途中で折り返す行が 0 件（改行の位置は「〜」の直後だけ）。年をまたぐ日付の行が3行以上になる行が 0 件
  - (b) pro/ の「放送対局」の欄で、日付の文字が「…」で切れる行が 0 件（題の行の「…」は数えない）
  - (c) 札が行頭に来たときに左の余白が出ている行が 0 件。札がある行で、札が日付の最後の行に入る幅があるのに次の行に下がっている行が 0 件
  - (d) 行・カードからのはみ出しが 0 件、`document.documentElement.scrollWidth` が画面の幅以下（横スクロールなし）
  - (e) 年をまたがない日付で札の無い行の高さが、直す前（本番）と変わらない（全件ではなく、確かめたページの行で比べてよい）
  - (f) 3か所の順と日付の文字が直す前と同じ（夏目一花で、トップの `?player=`・「他の対局」・pro/ の先頭3件を突き合わせる。LVP-81 の手順2の表と同じなら可。再生成でシートの変化が入ったときは、その差を説明できれば可）
  - (g) テストの全件の成功を、生成物をコミットした後に流した結果で確かめた（前に流した結果は使わない）。自分の変更で落ちると分かっているテストは直してよい
  - (h) 生成物の差分が、日付と札の行の形の変化（と再生成で入るシートの変化）で説明できる。説明できない種類の差分が出たら、想定外の行をすべて書いて止まる（docs/notes/chat-routines.md「生成物を含む変更の止まる条件」）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから再生成する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- マージ後の check-run の失敗は、今回の変更による失敗なら止まり、無関係な失敗（ほかのブランチ・ほかのページ）なら原因を報告に書いて残りの手順を進めてよい。全ページの再生成やマージ後の再生成を待つときは、同じセッションで合計45分まで待ってよい
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。機械的な確かめ (a)〜(h) の結果は、ページごとに 360px・375px の値を表で `## 経過` に書く（年をまたぐ行の件数は名前の一覧と一緒に）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-LVP-82.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順1: 着手前の確かめ（開始 HEAD 802bedc631、origin/cloudflare 23db9b7e70）

- #695 は open。ラベルは「分野: UI/UX」「対象: live」「対象: pro」（「状況:」のラベルは無い）。ほかのセッションの着手中のコメントは無い。着手中をコメントした: https://github.com/retroeater/mj/issues/695#issuecomment-7447337818
- LVP-81 のログの「状態:」の行に ` / 続き: CHAT-1206-LVP-82` を足した
- 指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- 未マージの work/ ブランチのうち、style.css・generate_live_pages.py・generate_pro_pages.py を変えているもの（`git diff origin/cloudflare...<ブランチ>`）:

| ブランチ | 変えている箇所 | 今回の箇所との重なり |
|---|---|---|
| work/1204-prp-nenpyo | generate_pro_pages.py: `Card` に `first` の欄を足し、`page_cards()` の Card を作る行に `p.date` を足す（年表用。日付の文字 `date_span_label()` の呼び出しは同じ行のまま）。`row_link()` に `after` の引数（年表の札）。style.css: 5509 行の後ろに年表の `.mj-pro-timeline`・`.mj-pro-dot`・`.mj-pro-tag` を足す | 今回は `page_cards()`・`row_link()` を変えず、行の HTML を作る `live_row()` だけを変える（nenpyo は `live_row()` を変えない）。CSS も別の規則。同じ箇所ではないと判断した。取り込みで衝突しないことは実装後に試しのマージで確かめる |
| work/1206-prp-birthplace | generate_pro_pages.py: 出身地の面（`Pro`・`load_roster()`・`face_chips()`・`facet_values()`・`top_row()` など）。style.css: 5129 行の `.mj-pro-chips` のコメント | 重なり無し |
| work/1206-top | style.css: 6807 行の `.mj-houou-sheet` の `max-width` | 重なり無し |

- 前提（チャット側）との違い: 「style.css を変えているのは work/1206-top だけ」とあったが、実物では work/1204-prp-nenpyo と work/1206-prp-birthplace も style.css を変えている。どちらも別の箇所なので止まらずに進めた

### 手順2: 直し方

- 読む側（`git grep` の結果）:
  - `date_span_label`: generate_live_pages.py の `build_page_card()`（「他の対局」のカード、変えない）・`build_page_row()`（トップの行）、generate_pro_pages.py の `page_cards()`（変えない）、tests/test_live_pages.py（関数の戻り値）・test_pro_pages.py（docstring だけ）
  - pro/ の「放送対局」「放送対局（実況・解説）」の欄は、どちらも `live_row()` で行を作り、欄に ` mj-pro-live` を付ける（同じ部品なので両方を直す）
- 形: `date_span_label()` は変えない。その文字を「〜」の後ろで2つに分け、それぞれを折り返さない span（`.mj-date-part`）で包み、間に `<wbr>` を置く HTML にする関数 `date_span_html()` を generate_live_pages.py に足し、トップの行（`build_page_row(span=True)`）と pro/ の `live_row()` で使う。札は今までどおり半角空白の後ろに続ける
- CSS:
  - `.mj-date-part` を `nowrap` にする
  - `.mj-date-part ~ .mj-members` の左の余白を 0 にする（札が行頭に来たとき左にずれないように。札と日付の間は空白1つになる）
  - pro/ の放送対局の行の `nowrap`・`ellipsis` は題だけに残す。札のある日付の行を flex にする規則（日付が2行になると札が必ず次の行へ下がる）を外す
- 期・タイトル戦のページの行（`span` なし、「〜更新」）と「他の対局」のカードは HTML も CSS も変わらない（新しい規則は `.mj-date-part` を持つ行にだけ効く）
- 札と日付の間: live/ のトップの行は今まで「空白＋札の左の余白 4px」、pro/ は flex の `column-gap: 4px`。直した後はどちらも空白1つ（13px の字で約 3.5px）。行頭で左にずれない形にするため（LVP-54 の G の段のカードも余白 0＋間 4px）
- テスト: `date_span_html()` の検査を足した（`DateSpanTest.test_html_breaks_only_after_tilde`）。HTML の形を見ていた3本（`TopRowsTest.test_wiring_updated_order_and_span`・`AfterPublishTest.test_top_rows_in_shown_date_order`〈生成済みの live/index.html を読む〉・test_pro_pages の `test_members_badge_only_when_all_members`）を新しい形に合わせた。`test_rows_have_no_counts`（`mj-live-n-sub">[^<]*` で「更新・」を探す）はトップの行では span の前で止まるが、トップの行の日付は `date_span_label()` の日付だけなので変えていない
- 成果物のコミット 1429866e2c。その後 origin/cloudflare（fc5a3ecaab、birthplace のマージを含む）を取り込んだ（7ecf67e015、衝突なし）
- work/1204-prp-nenpyo との試しのマージ（`git merge-tree`）: nenpyo は今の origin/cloudflare とすでに衝突している（generate_pro_pages.py 6か所・style.css 1か所と生成物）。この作業ブランチと合わせても、衝突するファイルの一覧・塊の数は同じで、`live_row()` と今回の CSS は衝突の中に入らない（今回の変更で衝突は増えない）

#### 再生成の前の見積もり（手元の写し）

今の生成物（origin/cloudflare 23db9b7e70）の日付だけを `date_span_html()` の形に置き換えた写し（トップの行 969・pro/ の行 1512）を手元で配信し、本番（直す前）と同じ測り方で 360px・375px を比べた（headless Chromium、UA に `mj-internal`）。測り方: 日付の文字（札の中を除く）を1字ずつ Range で矩形にして行を数え、行が変わる直前の字が「〜」以外なら「途中で折れる」。札は最後の字の行と同じ行か、次の行なら「最後の字の右端＋空白＋札の幅」が行の右端に入ったか（入るのに下がった）と行頭からの左の余白。はみ出しは行の中の要素が行の外に出たか。高さは年をまたがず札も無い行で本番と比べた。

- 直す前（本番）: 360px でトップの年またぎ 30 行がすべて日付の途中で折れ、札 322 行のうち 318 行が行頭で左に 4px ずれた。pro/akio.hanaoka.16 の年またぎの日付は「…」で切れた
- 写し: 途中で折れる 0・3行以上 0・「…」の切れ 0・行頭の余白 0・入るのに下がった 0・はみ出し 0・高さの違い 0（トップの 621 行ほか）。pro/ の 306 ページ（年またぎか札のある行を持つ個別ページすべて）も同じく 0
- 375px でトップの nihon-series/2023/po2.html の札が「入るのに下がった」と出たのは測り方の誤り（日付の右端 234.9＋空白 3.5＋札 84.8＝323.3px が行の右端 323px を 0.3px 超える。許容の 0.5px を外して判定し直した）
- pro/maiko.erikawa.32・pro/shigekazu.moriyama.1 は scrollWidth が 475px（幅 360・375 とも）。今後の予定の欄の題の `visually-hidden`（「（新しいタブで開く）」）が数えられている。本番でも同じ 475px で、`window.scrollTo(300, 0)` でも横に動かない。今回の変更と関係しない。横に動かないので、起票はせずここに残す（同じ主題の issue は `visually-hidden`・`scrollWidth`・`横スクロール pro` で探して無かった）

### 再生成と生成物の差分（(h)）

- スプレッドシートを読み書きする実行が無いことを見てから（`actions/runs` で未完了は自分の push の公開対象の検査だけ）、regenerate-page.yml を work/1206-lvp で `target_page=live_pages pro_pages` で手動実行した: run 47581963222、success（23:21〜23:22 UTC）。生成物のコミット bf6ef7fc93（bot）
- 差分（b84a332bb7..bf6ef7fc93）: 476 ファイル。新しい生成物から `<span class="mj-date-part">…</span>`・`<wbr>` を外すと前の生成物と一致するのが 475（live/index.html と pro/ の個別ページ 474）。残る1つは sitemap-pro.xml の lastmod 79 行（2026-12-05 → 2026-12-06、再生成のワークフローが変わったページから導く）。シートの変化は入っていない（data/live_pages.json などは変わらない）
- `mj-date-part` の場所: live/ はトップ（index.html）の行 969 行すべてで、ほかの live/ のページ（期・タイトル戦・個別ページ）には無い。pro/ は 2196 個すべてが `.mj-pro-live` の欄（放送対局・放送対局〈実況・解説〉）の中で、書籍の行などには無い
- 年をまたぐ行（生成物で数えた全件。下の表で全件を測った）:
  - トップの行 30（969 のうち）: joryu-nihon-series/2024/f・2024/po・2023/f、tatsujin/3/f、joryu-nihon-series/2023/q、jwrc/15/f、joryu-nihon-series/2022/f、tatsujin/2/f、oui/49/f・49/sf、ourai/8/f・8/b8-b・8/b8-a・8/b16-d・8/b16-c、jwrc-r/2/b8-b・2/b8-a、tatsujin/1/f、jwrc-r/2/b16-c・2/b16-a、judan/39/f、ouka/17/f、oui/47/f、joryu-nihon-series/2017/f、oui/46/sf、oui/45/f、jwrc/4/b8-a、judan/34/b16-a、oui/42/sf、oui/40/f
  - pro/ の個別ページ 37（44 行）: akio.hanaoka.16、arisa.date.35、bungo.hamagami.18、dump.ohashi.18、fumiya.okanuka.31、hisato.sasaki.22、jutaro.nakajima.37、kana.nakata.21、katsuya.suzuki.36、kazunori.ide.12、kenji.katsumata.17、machi.katakura.31、makoto.sawazaki.3、manabu.yamada.29、mari.takamiya.27、mayu.sugiura.35、minami.akiba.39、naoki.ueda.32、rie.hiraoka.16、rinka.hayakawa.30、rumi.nikaido.16、ryosuke.mito.11、saki.shirogane.28、saku.miyanari.38、sayaka.okada.33、shoko.aoki.34、sumire.fujii.25、tadashi.yoshida.23、takeshi.muto.18、taku.ayukawa.19、tetsu.higuchi.28、tomokazu.tsuzuki.30、towa.onozuka.36、tsuyoshi.nakamura.19、yumi.kazuki.37、yusuke.ota.22、yuumi.uotani.25
  - LVP-81 の数（トップ 30・pro/ 37 ページ）と同じ
- 手順の途中で、差分を分ける自作の置き換え（前の生成物の日付を包む）が pro/ の書籍の発売日（`.mj-houou-card-text`）まで包み、34 ページが「日付の形以外の差分」に見えた。生成物の側は書籍の行を変えておらず正しい（逆向きに外す比べ方に替えて確かめた）

### テストの全件（(g)）

- 生成物のコミットを取り込んだ後（HEAD bdc01ff942）に `python3 -m unittest discover -s scripts/tests`: Ran 2660 tests、OK。`node --test scripts/tests/js/*.test.js`: pass 29・fail 0
- 再生成の前は `AfterPublishTest.test_top_rows_in_shown_date_order`（生成済みの live/index.html を読む）だけが落ちていた（想定どおり）

### プレビューでの確かめ（(a)〜(f)）

Workers Builds のプレビュー（生成物のコミット bf6ef7fc93 の版。URL は非公開のためログに書かない）を headless Chromium（UA に `mj-internal`、`?v=` 付き）で開いた。直す前は本番（同じ時刻に測った）。測り方は上の「再生成の前の見積もり」と同じ（「入るのに下がった」は許容 0）。top-all はトップの 969 行をすべて出して測った。pro/ の 306 ページは、年またぎか札のある行を持つ個別ページすべて。(e) は年をまたがず札も無い行の高さを本番と比べた数（違い/比べた行）。

直した後（プレビュー）:

| ページ | 状態 | scrollW/幅 | 行 | 年またぎ | うち2行 | (a)途中で折れる | (a)3行以上 | (b)切れ | 札 | 札が次の行 | (c)行頭の余白 | (c)入るのに下がる | (d)はみ出し | (e)高さの違い/比べた行 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 360px: live/?q=加護優愛 | 200 | 360/360 | 18 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0/16 |
| 360px: live/?player=夏目一花 | 200 | 360/360 | 10 | 1 | 1 | 0 | 0 | 0 | 3 | 3 | 0 | 0 | 0 | 0/6 |
| 360px: live/ourai/12/f.html（他の対局） | 200 | 345/360 | 14 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0/5 |
| 360px: live/gpmax/10/b16-a.html（他の対局） | 200 | 345/360 | 16 | 1 | 0 | 0 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 0/5 |
| 360px: pro/ichika.natsume.38/ | 200 | 360/360 | 4 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0/2 |
| 360px: pro/akio.hanaoka.16/ | 200 | 360/360 | 4 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/2 |
| 360px: live/ のトップの全行 | 200 | 360/360 | 969 | 30 | 30 | 0 | 0 | 0 | 322 | 322 | 0 | 0 | 0 | 0/621 |
| 360px: pro/ の 306 ページ | 200 | 幅を超えたページ 2（下） | 1412 | 44 | 44 | 0 | 0 | 0 | 611 | 611 | 0 | 0 | 0 | - |
| 375px: live/?q=加護優愛 | 200 | 375/375 | 18 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0/16 |
| 375px: live/?player=夏目一花 | 200 | 375/375 | 10 | 1 | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0/6 |
| 375px: live/ourai/12/f.html（他の対局） | 200 | 360/375 | 14 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0/5 |
| 375px: live/gpmax/10/b16-a.html（他の対局） | 200 | 360/375 | 16 | 1 | 0 | 0 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 0/5 |
| 375px: pro/ichika.natsume.38/ | 200 | 375/375 | 4 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0/2 |
| 375px: pro/akio.hanaoka.16/ | 200 | 375/375 | 4 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/2 |
| 375px: live/ のトップの全行 | 200 | 375/375 | 969 | 30 | 30 | 0 | 0 | 0 | 322 | 66 | 0 | 0 | 0 | 0/621 |
| 375px: pro/ の 306 ページ | 200 | 幅を超えたページ 2（下） | 1412 | 44 | 44 | 0 | 0 | 0 | 611 | 132 | 0 | 0 | 0 | - |

直す前（本番、同じ測り方）で違った数: live/ のトップの全行は (a) 途中で折れる 30（360・375 とも）、(c) 行頭の余白 318（360）・66（375）。live/?player=夏目一花 は途中で折れる 1・行頭の余白 3（360）。live/?q=加護優愛 は行頭の余白 2（360）。pro/akio.hanaoka.16 は (b) 切れ 1（360・375）。ほかは同じ。

- (a) 年をまたぐ行は「〜」の後ろでだけ折り返す（例: トップの ourai/8/b8-b が「2024年10月17日〜｜2025年1月14日」、pro/akio.hanaoka.16 の oui/49/sf が「2024年11月30日〜｜2025年1月25日」、360・375 とも）。3行以上は 0
- (c) 札が次の行へ下がった行は、どれも「日付の最後の字の右端＋空白＋札の幅」が行の右端を超える（入るのに下がった 0）。360px のトップの行と pro/ の行は、年をまたがない日付でも日付と札が1行に入らない（例: トップの jwrc-r/8/b16-b は「2026年12月3日」の右に札の幅が残らない）ため、札だけ次の行になる。直す前と同じ行数で、行頭の左の 4px のずれだけが無くなった
- (d) 行のはみ出しは 0。scrollWidth が幅を超えたのは pro/maiko.erikawa.32・pro/shigekazu.moriyama.1 の2ページ（475px）で、上に書いた今後の予定の欄の `visually-hidden`。本番でも同じで今回の変更と関係しない。指示のページ（6ページ）はすべて幅以下
- (f) 夏目一花: トップの `?player=` の先頭3件・ourai/12/f.html の「他の対局」・pro/ の先頭3件が ourai/12/b8-b「2026年8月29日〜12月5日」→ jwrc-r/8/b16-b「2026年12月3日」（札あり）→ ourai/12/b16-c「2026年8月22日〜11月28日」で、LVP-81 の手順2の表と同じ。6ページとも直す前と後で行の順と日付の文字が同じ
### サブエージェントのレビュー（1回目、要修正なし）

新しい文脈の general-purpose に、指示文の目的・決定・前提、`git diff origin/cloudflare...HEAD -- style.css scripts/ docs/notes/`、生成物の代表（live/index.html・pro/akio.hanaoka.16）、CLAUDE.md「コード規約」を渡した。レビュー側でも test_live_pages・test_pro_pages・test_study（182件 OK）を流し、生成物から `mj-date-part`・`<wbr>` を外すと origin/cloudflare と一致することを確かめた。

| 指摘 | 扱い |
|---|---|
| `.mj-date-part ~ .mj-members { margin-left: 0 }`（style.css 2838）で、年をまたがない行も札との間が「空白＋4px」から空白だけになる | 意図どおり（行頭で左にずらさないため。上の「手順2: 直し方」に書いた。報告にも書く） |
| pro/ の札の縦の揃えが flex の中央から inline の baseline に変わる | 意図どおり（live/ のトップの行と同じ形。360・375px のスクリーンショットでずれは見えず、札の無い行の高さは本番と同じ） |
| コメント・pro-pages.md の「2行まで」は日付の行の数で、札が入らなければ札は3行目 | 意図どおり（日付が2行までの意味。案B どおり札だけ次の行） |
| 日付の片方が欄の幅を超えるほど狭い幅（約 110px 未満）では切れる・はみ出す | 意図どおり（360px 以上では起きない。対応しない） |
| pro/ の「年をまたぐ日付＋札」の形のテストが無い | 見送り（live/ と同じ `date_span_html()` を通り、関数の検査と pro/ の札の検査がある。任意の提案） |
| `date_span_html()`・呼び出し2か所・テスト・ほかの読み手（assets/・workers/） | 問題なし |

- スクリーンショット（360px、本番と比べた）: トップの ourai/8/b8-b の行は「…〜2025年1｜月14日」が「…〜｜2025年1月14日」に、pro/akio.hanaoka.16 の欄は「2024年11月30日〜2025年…」が2行の「2024年11月30日〜／2025年1月25日」に、札の行は札の左の 4px のずれが無くなった。題の行は「…」のまま、行の高さ・並びは変わらない

### 手順3: マージと本番の確かめ

- origin/cloudflare の PRP-97 の分（70b14dbe08 ほか。scripts/lib/pro_stats.py・テスト・docs）を取り込み（6a17d925f1、衝突なし）、テストの全件をもう一度流した: Ran 2661 tests OK、node pass 29・fail 0。push の直前にログだけの 86fc6152b3 が入ったので取り込み直した
- 再 fetch の後 `git merge-base --is-ancestor origin/cloudflare HEAD` が真で、`git push origin work/1206-lvp:cloudflare`: 86fc6152b3..9f56d33c4c
- Workers Builds: mj の 9f56d33c4c の check-run は completed・success（23:46 UTC、要約に Preview URL が無い＝本番）
- 本番の HTML: `live/` に `mj-date-part` が 969 個、`style.css` に `.mj-date-part` の規則がある（`?v=` 付き、UA に `mj-internal`）
- 本番を headless Chromium（`?v=` 付き、UA に `mj-internal`）で開き、手順2と同じ測り方を繰り返した。対象は指示の6ページ、トップの全 969 行、年をまたぐ行を持つ pro/ の 37 ページ

| 幅 | ページ | (a) 途中で折れる / 3行以上 | (b) 切れ | (c) 行頭の余白 / 入るのに下がる | (d) はみ出し・scrollWidth |
|---|---|---|---|---|---|
| 360px | 指示の6ページ | 0 / 0（年またぎの2行はトップの ourai/8/b8-b・pro/akio.hanaoka.16 の oui/49/sf で「〜」の後ろ） | 0 | 0 / 0 | 0・すべて幅以下（他の対局の2ページは 345） |
| 360px | トップの全 969 行 | 0 / 0（年またぎ 30 行すべて「〜」の後ろで2行） | 0 | 0 / 0（札 322） | 0・360 |
| 360px | pro/ の 37 ページ | 0 / 0（年またぎ 44 行すべて「〜」の後ろで2行） | 0 | 0 / 0（札 38） | 0・幅を超えたページ 0 |
| 375px | 指示の6ページ | 0 / 0 | 0 | 0 / 0 | 0・すべて幅以下（他の対局の2ページは 360） |
| 375px | トップの全 969 行 | 0 / 0（年またぎ 30 行すべて「〜」の後ろで2行） | 0 | 0 / 0（札 322） | 0・375 |
| 375px | pro/ の 37 ページ | 0 / 0（年またぎ 44 行すべて「〜」の後ろで2行） | 0 | 0 / 0（札 38） | 0・幅を超えたページ 0 |

- 年をまたがず札も無い行の高さは、直す前の本番と同じ（違い 0。トップ 621 行・指示のページ）。6ページの行の順と日付の文字は直す前と同じ
- 本番の確かめはプレビューと同じ結果で、15分以内に済んだ
- #695 に確かめた結果（この節の引用）をコメントし（https://github.com/retroeater/mj/issues/695#issuecomment-7447849245）、閉じた（completed）。「状況:」のラベルは付いていなかった。残る論点は #714・#705 で、新しい起票はしない
- 記録: docs/decisions/live.md に決定の節、docs/decisions/pros.md に参照の1行（e7ee5c4226）。docs/notes/live-page-design.md（トップの行）・docs/notes/pro-pages.md（放送対局の欄）に折り返しと札の形を足した（bdc01ff942）

## 報告

- 状態: 完了
- ブランチ: work/1206-lvp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1206-LVP-82.md
- 比較URL: https://github.com/retroeater/mj/compare/86fc6152b3...9f56d33c4c
- 確認用URL: プレビューあり（URL は最終報告に書かない。生成物のコミット bf6ef7fc93 の版で、live/?player=夏目一花・live/?q=加護優愛・live/ourai/12/f.html・live/gpmax/10/b16-a.html・pro/ichika.natsume.38/・pro/akio.hanaoka.16/ ほかを 360・375px で確かめた）。この版の印: pro/akio.hanaoka.16 の「放送対局」の先頭の行の日付が「2024年11月30日〜」「2025年1月25日」の2行（直す前は「2024年11月30日〜2025年…」）。本番も同じ形を確かめた
- マージ: 済（86fc6152b3..9f56d33c4c）
- issue: #695（着手中のコメント・確かめた結果のコメントのうえクローズ。「状況:」ラベルは元から無い）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9f56d33c）: https://github.com/retroeater/mj-logs/tree/main/guide/9f56d33c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

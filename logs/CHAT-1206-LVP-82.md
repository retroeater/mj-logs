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

## 報告

- 状態: 対応中
- ブランチ: work/1206-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1206-lvp/docs/logs/CHAT-1206-LVP-82.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-lvp
- 確認用URL: なし
- マージ: 未
- issue: #695
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 23db9b7e）: https://github.com/retroeater/mj-logs/tree/main/guide/23db9b7e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/23db9b7e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

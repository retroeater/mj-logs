# CHAT-1206-PRP-95

- 着手日時: 2026-12-06
- 対象issue: なし
- ブランチ: work/1206-prp-birthplace
- 着手時HEAD: 4c1879651

## 指示

【Claude作成】Claude Code 向け指示：pro/ に出身地を出す（個別ページのチップとトップの絞り込みのカテゴリ、説明文）
Chat-Ref: CHAT-1206-PRP-95
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1205-PRP-94 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-prp-birthplace の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-prp-birthplace を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-prp-birthplace origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
ブック「R_選手」のシート「プロ」の「出身地」の列を pro/ で使う。個別ページの名前の面のチップと、トップの絞り込みのカテゴリに出身地を足し、説明文にも足す。マージはプレビューを平野さんが見てから（判断待ちで止まる）。

### 決定（2026-12-06、平野さん）
- 「プロ」の「出身地」の列は消さずに pro/ で表示する（07:42）
- 出し方は、個別ページのチップとトップの絞り込みの両方（07:43）: チップは2段目の最後（並びは 所属・入会期・誕生日・段位・性別・出身地）。押すと同じ値の選手に絞った一覧へ（ほかのチップと同じ動き）。トップの絞り込みのシートに「出身」のカテゴリを足す。説明文「…名前・所属・入会期・段位・性別・所属リーグ等で検索できます。」に出身地を足す
- 同じ洗い出し（CHAT-1205-PRP-94 の表）の #1 R_タイトル戦_成績のタブ「対局」と #2 R_タイトル戦_マスタのタブ「リーグ」は、平野さんが手で消す（コードは読んでいないので、この指示では何もしない）

### 前提（チャット側。平野さんの決定ではない）
- 出していなかった理由: 旧 jpml_pros は「所属／出身地」の列に出していた。2026-10-30 の決定（docs/decisions/pros.md「名簿の属性のうち個別ページに出すのは、所属（支部）・入会期・誕生日」）の元になったチャット側の案に出身地が入っておらず、「出さない」の決定の記録は無い（チャット側の調べ）
- 「プロ」の今の見出しは 登録名・ソートキー・出身地・鳳凰Ampai・桜花Ampai・最終更新・表示（docs/decisions/pros.md の 2026-10-12 の節。CHAT-1205-PRP-94 の実物の列数とは違うので要確認）。読み方は今の `scripts/lib/` の「プロ」の読み取り（見出しの名前で読む）に足す
- チップの文の案（チャット側の案）: 誕生日の「8/27生」にならい「北海道出身」の形。値が空の選手にはチップを出さない。値の形（「北海道」「東京都」「東京」など、都道府県の書き方のゆれ・国外）を実物で数え、ゆれがあれば直さずに一覧を報告に書く（シートを直すのは平野さん）
- 絞り込みのカテゴリの名前は「出身」、値の並びは件数の多い順か都道府県の順（チャット側の案。今の所属・段位のカテゴリの並びの決まりに合わせる）。カテゴリの一覧（B 案）の中の位置は、性別の次
- AI 検索（mj-ask）・`llms.txt`・構造化データへの出身地の追加は、この指示ではしない
- 説明文は画面の文・meta description・og:description の3か所（docs/decisions/pros.md の説明文の決定）

## 手順
1. 「プロ」の「出身地」を読み、値の件数と形（空の数・ゆれ）をログに表で書く。個別ページのチップ・トップの絞り込みのカテゴリ・説明文に出身地を足す（`scripts/generate_pro_pages.py`・`assets/pro.js`・必要なら `style.css`）。値を整える処理を足すなら `scripts/tests/` に検査を足す。docs/notes/pro-pages.md の該当の節を直す
2. 確かめ: テスト。pro/ を作り直して、差分が pro/ だけ（個別ページ・トップ・`search.json` など pro/ のデータ）であることを見る。headless Chromium で、白鳥翔・鈴木大介と出身地の空の選手1人の個別ページ、トップの絞り込みのシートで「出身」を開いたところ、出身のチップから来たトップ（絞り込み中の1行）を 360px・1280px、明るい・暗い配色で写し、ログのフォルダに残す。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. 作業ブランチの Workers Builds のプレビューの別名 URL（docs/notes/chat-side-operations.md「確認用 URL」。URL はログ・issue に書かず、ターミナルへの最終報告にだけ書く）で同じページが見えることを確かめ、判断待ちで止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 「プロ」に「出身地」の見出しが無い、または値がほとんど空（どちらも作らずに実物を報告する）
- 値のゆれを直さないと絞り込みが成り立たない（同じ県が別の値に分かれる）。作るのは進め、ゆれの一覧と直し方の案を報告に書く
- pro/ 以外のページの生成物が変わる
- テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じ行・関数・節を変えている（work/1205-top は docs/notes/pro-pages.md を変えている）。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PRP-95.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1206-prp-birthplace は無い → `git checkout -b work/1206-prp-birthplace origin/cloudflare`（4c1879651）

- 未マージの work/ ブランチとの重なり: 同じファイルを変えているのは work/1204-prp-nenpyo（PRP-72、判断待ち。generate_pro_pages.py・assets/pro.js・test_pro_pages.py・docs/notes/pro-pages.md）と work/1205-top（docs/notes/pro-pages.md の「きょう」の行）。nenpyo の変更は年表・書籍・タイトルの関数で、この指示で変えた関数・定数（COLUMNS・FACETS・TOP_DESCRIPTION・Pro・load_roster・report_attributes・facet_values・top_row・face_chips、pro.js の FILTER_FACETS・SUMMARY_*）と重ならない。docs/notes/pro-pages.md は、nenpyo が変える「検査」の一覧の行（各テストの中身の列挙）を**外した**（test_pro_filter・test_pro_pages の説明に出身を足していない。nenpyo がマージされた後に足すとよい）。年表の行（nenpyo）・「きょう」の行（top）は触っていない
- 「プロ」の「出身地」: 見出しはあり、`pro_sheet.HOMETOWN` を見出しの名前で読んだ（`lib/sns.fetch_pros` 経由、`generate_pro_pages.COLUMNS`）。生成のログに値ごとの人数を1行出すようにして（`report_attributes()`、名前は出さない）、regenerate-page.yml の dry_run（all、run 47578947234）で数えた。在籍者 1,098名:

| 値 | 人数 |
|---|---|
| （空欄） | 405 |
| 東京 | 100 |
| 北海道 | 60 |
| 愛知 | 37 |
| 神奈川 | 35 |
| 千葉 | 34 |
| 静岡 | 33 |
| 福岡 | 24 |
| 兵庫・埼玉・大阪 | 各23 |
| 宮城 | 21 |
| 石川 | 17 |
| 愛媛 | 16 |
| 茨城・三重・高知 | 各14 |
| 広島・群馬・青森・山口・富山・海外 | 各13 |
| 福島 | 10 |
| 山形・京都・新潟・福井・奈良 | 各8 |
| 岡山・栃木・長野・秋田・滋賀 | 各7 |
| 大分・岐阜 | 各6 |
| 熊本・岩手・香川 | 各4 |
| 沖縄・徳島・山梨・鹿児島 | 各3 |
| 宮崎・佐賀 | 各2 |
| 鳥取・長崎 | 各1 |

- 値の形: 47種（都道府県の「都」「府」「県」を付けない短い形46と「海外」）。同じ県が別の書き方に分かれるゆれは無い（止まる条件に当たらない）。値の無い県は和歌山・島根。空欄は 405名（37%）で「ほとんど空」ではない
- 実装（41e2b0131、レビューの後に 938aef5e1）:
  - `scripts/lib/pro_sheet.py`: `HOMETOWN = "出身地"`
  - `scripts/generate_pro_pages.py`: `COLUMNS` に出身地、`Pro.hometown`、`face_chips()` の最後（性別の後）に「北海道出身」→ `?hometown=北海道`（空なら出さない）、`FACETS` の性別の次に `("hometown", "出身")`、`facet_values()` は所属と同じ人数の多い順・値はシートのまま、`top_row()` に `data-hometown`、`TOP_DESCRIPTION` に「出身地」、`report_attributes()` に出身地の人数
  - `assets/pro.js`: `FILTER_FACETS`（クエリは性別の次）・`SUMMARY_LABELS`（「出身」）・`SUMMARY_ORDER`（性別の次）。値の表示はそのまま（1行は「出身: 北海道」）
  - 値を整える処理は足していない（ゆれが無いため）。並びは「件数の多い順」（所属と同じ決まり）を選んだ
  - 比較ページ（compare.json）・search.json・AI 検索・llms.txt・構造化データは変えていない
  - 文書（dcb986d11・8f336ee32）: docs/notes/pro-pages.md（カテゴリの一覧・値の並び・クエリ・説明文・名前の面のチップ）、docs/new-page-checklist.md の URL パラメータの表に `hometown`（新しいパラメータは表に足す決まり。隣の「`rank`・`gender` はシートのタブに無い」が 2026-12-03 から古かったので同じ行で直した）
- テスト: `test_pro_filter.test_hometown_values`（並び・空の人・data 属性・parseFilter・filterQuery・当たり外れ・1行・件数）、`test_pro_pages.test_face_chips_hometown`（並び・空・行き先）、カテゴリの一覧と説明文の検査を直した。`python3 -m unittest discover -s scripts/tests` OK、`node --test scripts/tests/js/*.test.js` 29 pass
- 再生成: dry_run（all、compare_ref origin/cloudflare、run 47578947234）success・「compare: 差分あり 694 件」はすべて pro/（個別ページ 693〈出身地のある人〉の各2行と pro/index.html）。pro/ 以外のページは変わらない。作業ブランチで pro_pages を本実行（run 47579694435、73c782fac）: pro/ の 694 ファイルと `sitemap-pro.xml`（lastmod の日付）。search.json・compare.json は変わらない
- 画面写真（headless Chromium、`docs/logs/CHAT-1206-PRP-95/`、31b7e2ca7）: 360・1280px × 明るい・暗い × 白鳥翔（shiratori）・鈴木大介（suzuki）・出身地の空の選手（empty）の個別ページ、シートで「出身」を開いた所（sheet-hometown）、`?hometown=北海道` で来たトップ（top-hometown）の20枚。計測: 白鳥翔・鈴木大介はチップ6つで最後が「東京出身」→ `../?hometown=東京`、空の選手は5つで出身のチップ無し。ページの横幅は画面幅と同じ（はみ出しなし）。シートの見出しは「出身」、値は「すべて」の後に東京・北海道・愛知…。`?hometown=北海道` のトップは1行「出身: 北海道」・件数の丸「1」・60名
- プレビュー: 作業ブランチの別名 URL（`?v=73c782fac`）で、白鳥翔・鈴木大介の個別ページに「出身</a>」のチップ、空の選手には無く、トップに `data-facet="hometown"` があることを確かめた（UA mj-internal）
- 自己レビュー（新しい文脈のサブエージェント、1回、12e72f96f..dcb986d11）: 要修正なし。細かい指摘のうち、今回の変更で古くなったコメント（pro.js の先頭のカテゴリの列挙・style.css のチップの「2段目」）と、出身地にも当てはまるように読める face_chips の docstring の古い句、説明文の定数のコメント、不要な strip を直した（938aef5e1）。checklist の古い句も直した（8f336ee32）。直さなかったもの: `data-hometown=""` を空の405行にも出す（段位・性別と同じ形。約7KB）、`facet_values()` の docstring に段位・性別・出身の並びが無い（前からの漏れ）、`load_roster` を直接見るテストが無い（前から。実物の再生成で693名に値を確かめた）

## 報告
- 状態: 判断待ち / 続き: CHAT-1206-PRP-96
- ブランチ: work/1206-prp-birthplace
- ログ: https://github.com/retroeater/mj/blob/work/1206-prp-birthplace/docs/logs/CHAT-1206-PRP-95.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-prp-birthplace
- 確認用URL: プレビューあり（URL は最終報告）。白鳥翔のページ（`pro/sho.shiratori.23/`）の2段目の最後に「東京出身」のチップ。トップの絞り込みのシートに「出身」のカテゴリ
- マージ: 未（指示の「判断待ちで止まる」のとおり。cloudflare へのマージの承認を待つ）
- issue: なし
- 判断が必要なこと: (1) プレビューを見て、マージしてよいか。(2) CHAT-1205-PRP-94 の消す候補 #3（「プロ」の「出身地」の列）は取り下げ: この変更から pro/ が見出しで読むので、列を消す・見出しの名前を変えると pro/ の生成が止まる。(3) 決定に無い所で選んだもの: 出身の値の並びは所属と同じ人数の多い順（都道府県の順ではない）、「海外」もほかの値と同じ1つの値として出す（チップは「海外出身」）。出身地が空の選手は 405名（37%）。(4) docs/notes/pro-pages.md の「検査」の一覧の行は work/1204-prp-nenpyo が変えているので、出身の検査を足していない
- 未確認の項目: ブラウザでの本番の見え方（マージしていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2ece611d）: https://github.com/retroeater/mj-logs/tree/main/guide/2ece611d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

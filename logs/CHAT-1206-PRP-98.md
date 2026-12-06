# CHAT-1206-PRP-98

- 着手日時: 2026-12-06
- 対象issue: 未定（起票の要否を確かめる）
- ブランチ: work/1206-prp-mens
- 着手時HEAD: 045d9e58c

## 指示

【Claude作成】Claude Code 向け指示：saikyo_mens.html（麻雀最強戦の読者アンケート）を退役させる（転送しない・404）
Chat-Ref: CHAT-1206-PRP-98
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1206-PRP-97 と並行してよい。作業ブランチを分けてあるので、別のセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-prp-mens の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-prp-mens を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-prp-mens origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
`saikyo_mens.html`（「読者アンケート | 麻雀最強戦」。麻雀最強戦の読者アンケートのエントリー選手を並べた年1回の単発企画のページ）を退役させる。ページ・生成スクリプト・それだけが使う lib の関数・CSS・テスト・文書を片付け、旧 URL は転送しない（404）。この指示ではマージせず、差分を作って判断待ちで止まる。

### 決定（2026-12-06、平野さん）
- `saikyo_mens.html` をページごと退役する（08:25。CHAT-1205-PRP-94 の表 #7〈ブック「mj_saikyo_mens」の読まないタブ・列〉への回答）
- 旧 URL は転送しない（404）（08:26）。後を継ぐページが無い単発企画のため、`video_en.html`（#617）・`rh_paifu.html`（#673）の退役と同じ扱い
- ブック「mj_saikyo_mens」は、マージの後に平野さんが手で消す（または保管する）。この指示ではスプレッドシートを変えない

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-06 の origin/cloudflare で見た事実（要確認）:
  - `saikyo_mens.html` の title は「読者アンケート | 麻雀最強戦 | ryoei.pro」、description は「麻雀最強戦の読者アンケートのエントリー選手90名をまとめています。」
  - ナビ・ほかのページの HTML・JS からのリンクは無い。サイトマップには載っていない（`sitemap-pages.xml` の5行目のコメントに「年1回の単発企画用。常設ページではない」として除外の記述だけがある）
  - `git grep -l saikyo_mens`（docs/logs・docs/decisions・docs/gsc を除く）に出るのは: `saikyo_mens.html`・`scripts/generate_saikyo_mens.py`・`scripts/lib/page.py`・`scripts/check_sheets_reader.py`・`scripts/update_sitemap_lastmod.py`・`scripts/tests/test_simple_pages_check.py`・`style.css`・`sitemap-pages.xml`・docs（`static-generation.md`「ページの一覧」の型A の行ほか、`search-for-agents.md`・`site-findings.md`・`lighthouse-baseline.md`・`review-followup-instructions.md`・handover-archive）
  - `table.js` は `rh_results.html`・`rh_results_detail.html` も読む（消さない。`saikyo_mens` を名指しするコメントだけの扱い）
- 消すか残すかの基準は CHAT-1205-PRP-84 と同じ（saikyo_mens だけのためにあるものは消す。ほかの使い手があるものは残し、名指しの記述だけ直す。部品の一部だけを使うなら、その分だけ消す）。`scripts/lib/page.py` の型A の部品に、使い手が `saikyo_mens` だけになる分岐（例: X アカウントの無い行のフォールバック）があれば、その分岐も消す
- `regenerate.py` からページを外すと、`regenerate-page.yml` の入力・all の段・`docs/notes/static-generation.md`「ページの一覧」の件数が変わる見込み（要確認）。ワークフローを変えるときは CLAUDE.md「ブランチ運用」のとおり手動実行で確かめる
- 退役の記録: 同じ主題の issue を `gh issue list --state all --search "saikyo_mens"` で探す。無ければ「saikyo_mens.html（読者アンケート）を退役する」の issue を起票し、着手中のコメントを書く（閉じるのはマージの指示）。転送の一覧（docs/notes/redirects.md）には「転送しない退役」の記録の形があれば、それにならって書く

## 手順
1. 洗い出し: `git grep -n -e saikyo_mens -e generate_saikyo_mens`（リポジトリ全体。docs/decisions・docs/logs・docs/gsc・handover-archive の過去の行は除く）と、`generate_saikyo_mens.py` が使う lib の関数・定数の呼び出し元を調べ、ログの `## 経過` に表（場所 → 処理〈消す・記述だけ直す・残す〉→ 理由）を全件で書く。`git branch -r --no-merged origin/cloudflare` の各ブランチが同じファイルの同じ関数・節を変えていないかも見る
2. 片付け: 表のとおりに消す・直す。`python3 -m unittest discover -s scripts/tests`・`python3 scripts/regenerate.py --list` が通ること、全ページの dry run の比べ（`regenerate-page.yml` を作業ブランチの ref・target_page all・dry run・比べの相手は `origin/cloudflare`）で、消したページのほかに配信するページの差が無いことを確かめる。ワークフローを変えたら、その手動実行も行う。成果物とログは別のコミット。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. 文書: 今あるもののように書いた記述を直す（`static-generation.md`「ページの一覧」の件数と型A の行、`sitemap-pages.xml` のコメント、handover.md の該当行があればそれも）。過去の計測・経緯の記録（`lighthouse-baseline.md` の計測値など）は残す。`## 報告` の「判断が必要なこと」に、マージの後に平野さんがブック「mj_saikyo_mens」を消してよくなること、閉じる issue とコメントの案を書く

## 止まる条件
- 前提の事実が実物と食い違い、消すか残すかが変わる（ナビやほかのページからのリンクがある、など）。その項目は消さずに進め、報告に書く
- saikyo_mens 以外のページの生成物が変わる（差分の一覧を報告に書いて止まる）
- テスト・ワークフローの手動実行が、この変更で落ちる（直せるものは直してよい。直せなければ止まる）。変更と無関係な失敗は、原因を報告に書いて止まらない
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じ行・関数・節を変えている（work/1205-top は `docs/notes/static-generation.md` を変えている）。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる
- 同じ主題の issue に他セッションの着手中コメントがある

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PRP-98.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き（貼る時機は「別のセッションに貼る」だが、PRP-97 は完了済みのため同じセッションで続けた）。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1206-prp-mens は無い → `git checkout -b work/1206-prp-mens origin/cloudflare`（045d9e58c）

- 着手の確かめ: 同じ主題の issue は #442「saikyo_mens.html を廃止し、代わりのページを検討する」（open。2026-10-15 のコメントで「廃止する。URL は 404」の決定）。他セッションの着手中コメントは無い → 新しい issue は起票せず #442 で扱う。**着手中のコメントはコードを変えた後になった**（コミット d52c926d9 の後、https://github.com/retroeater/mj/issues/442#issuecomment-7447983654 。CLAUDE.md「issueの着手ルール」の順に反した）
  - 前提との食い違い（消すか残すかは変わらない）: #574「最強戦の読者アンケート（2026年11月〜）の新しいページを作る」が open で、#442 の 2026-10-15 の決定は「新しいページを #574 で作り、廃止の時期は #574 と合わせて決める」。指示文の「後を継ぐページが無い」とは違うが、URL の扱い（404）は #442 の決定とも同じなので、そのまま進めた
  - 0章ゲート: CLAUDE.md 23,338B・handover.md 23,913B（警告域 25,600B の手前）。未マージの work/ ブランチとの重なり（`git diff --stat origin/cloudflare...<ブランチ> -- <触るファイル>`）: work/1205-top が `docs/notes/static-generation.md`（「ページの一覧」節）・`site-findings.md`（index.html の節）・`handover.md`・`redirects.md`・`regenerate.py`・`_redirects` を、work/1204-prp-nenpyo・work/1206-top が `style.css`（5506行・6807行付近。今回の 132・383〜425行付近とは離れている）を変えている → `static-generation.md`「ページの一覧」節だけ外した
- 手順1 洗い出し（`git grep -n -e saikyo_mens -e generate_saikyo_mens`。docs/decisions・docs/logs・docs/gsc・handover-archive を除く。あわせて `generate_saikyo_mens.py` が使う `lib/page.py` の関数・設定の呼び出し元を `git grep` で調べた）。指示文の前提の一覧と一致。ナビ・ほかのページ・JS・llms.txt・_redirects・_headers・.assetsignore・workers・.github からの参照は無い。`regenerate.py` と `regenerate-page.yml` はページの名前を持たない（`generate_*.py` の glob と自由入力）ので、ワークフローは変えていない

  | 場所 | 処理 | 理由 |
  |---|---|---|
  | `saikyo_mens.html` | 消す | 退役（404） |
  | `scripts/generate_saikyo_mens.py` | 消す | このページだけの生成 |
  | `scripts/lib/page.py` `build_image_cell()` | 消す | 呼び出し元が saikyo_mens だけ（X アカウントの無い行のフォールバックの分岐を含む） |
  | `scripts/lib/page.py` `generate()`・`check_rows()` | 消す | 呼び出し元が saikyo_mens だけ（rh_results・rh_results_detail は `render()` と自前の `run_check()`） |
  | `scripts/lib/page.py` `TableConfig.name_mode` と `render()` の `data-name-mode` の分岐 | 消す | "exact" を使うのが saikyo_mens だけ |
  | `scripts/lib/page.py` `TableConfig.extra_table_class` の既定 `"mj-table-2col"` | 既定を `""` に直す | `.mj-table-2col` を消すため。使い手の2ページは `"mj-table-auto"` を明示しており出力は変わらない |
  | `scripts/lib/page.py` の `check`・`fetch_sheet`・`safe_url`・`sys.path` の import | 消す | 消した関数だけが使っていた |
  | `scripts/lib/page.py` の docstring（3行目・TableConfig・render） | 記述だけ直す | 廃止の追記・消した関数の記述 |
  | `scripts/lib/page.py` の `page_size`・`show_filter`・`filter_param` など | 残す | 「今は使うページが無い」設定（`search_boxes_before` など）と同じ扱い。判断が必要なことに挙げた |
  | `style.css` `.mj-table-2col`・`img.x`・`#mens_table` | 消す | saikyo_mens だけが使う |
  | `style.css` の `#mens_table` を例に挙げたコメント2か所・`.mj-table-auto` のコメント | 記述だけ直す | 例を `#rh_results_table` に、消したクラスへの言及を外す |
  | `table.js` | 残す | rh_results・rh_results_detail が読む。`saikyo_mens` を名指しする記述は無い（`data-name-mode` の処理は使うページが無くなった。判断が必要なことに挙げた） |
  | `img/avatar.svg` | 残す | exam/ などが使う |
  | `scripts/check_sheets_reader.py` の mj_saikyo_mens の行 | 消す | このブックを読むコードが無くなった |
  | `scripts/update_sitemap_lastmod.py` の例（3か所） | 記述だけ直す | 例を `rh_results.html` に |
  | `scripts/tests/test_simple_pages_check.py` | saikyo_mens の検査を消す | 消した `check_rows()` の検査。`has_check` の確かめは残す |
  | `scripts/tests/test_safe_url.py` の `build_image_cell` の2件 | 消す | 消した関数の検査（`safe_url` 自体と他の呼び出し元の検査は残る） |
  | `scripts/tests/test_title_check.py` `PageGenerateTest` | 消す | 消した `generate()` の検査 |
  | `scripts/tests/test_check_sheets_reader.py` の件数 14 | 13 に直す | 上の行を消したため |
  | `sitemap-pages.xml` 5行目のコメント | 消す | 除外の理由の行。もともと載っていない |
  | `docs/notes/static-generation.md`「#7 で用意した共通部品」節（`extra_table_class`・`name_mode`・`build_image_cell`・`generate`・`build_image_cell` を使わない規則） | 〔2026-12-06: …消した〕の注記を足す | 実装の記録の節なので本文は残す |
  | `docs/notes/static-generation.md`「サイトマップ」「style.css の共通クラス」「型Aの表の方針」 | 記述だけ直す | 今あるもののように書いていた |
  | `docs/notes/static-generation.md`「ページの一覧」節（ルート直下の件数・型A の行） | 外した（直していない） | work/1205-top が同じ節を変えている。判断が必要なことに挙げた |
  | `docs/notes/search-for-agents.md` の区分の表の行 | 退役の注記を足す | 直上の jpml_pros の行の形にそろえた |
  | `docs/notes/site-findings.md`（52・243・258・288行）・`lighthouse-baseline.md`・`review-followup-instructions.md`・`cloudflare.md` 488行 | 残す | 過去の調査・計測・判断の記録 |
  | `docs/notes/redirects.md` | 書かない | 「転送しない退役」の記録の形が無い（video_en・rh_paifu も載っていない） |
  | `docs/handover.md`・CLAUDE.md・`llms.txt` | なし | 記述が無い |

- 手順2 実装: d52c926d9（消す・直す）、58e99110d（レビューの細かい指摘でコメントの形をそろえた）
  - `python3 -m unittest discover -s scripts/tests`: 2655件 OK（消したテストは消した関数の検査だけ。新しい分岐は足していないので「修正前で落ちる」検査は無い）。`node --test scripts/tests/js/*.test.js`: 29 pass。`python3 scripts/regenerate.py --list`: 30件、saikyo_mens は出ない
  - 起動中・待ちの Actions の実行が無いこと（自分のブランチの「公開対象の検査」だけ）を見てから、`regenerate-page.yml`（作業ブランチ・all・dry run・比べの相手 origin/cloudflare）run 47585264280: success、注記「compare: 差分なし」（ほかのページの生成物は変わらない）
  - プレビュー（58e99110d、Workers Builds success）: `/saikyo_mens.html` 404、`/rh_results.html` 200、`/` 200。本番は今は 200（マージ前）
- 自己レビュー（新しい文脈のサブエージェント、1往復、対象 d2d3510c5..d52c926d9）:

  | 指摘 | 扱い |
  |---|---|
  | 要修正 | なし |
  | 消した関数・CSS の参照、既定の変更の影響 | 無し。新旧の `scripts/` で rh_results・rh_results_detail の `render()` の出力が一致（173行） |
  | 消しすぎ・消し残し | 無し |
  | page.py の docstring 2か所が古い・89行のコメントが長い | 58e99110d で直した |
  | static-generation.md の `name_mode` の項だけ本文を書き換えていた | 58e99110d で本文を元に戻し、注記だけにそろえた |
  | style.css の `.mj-table-auto` のコメントの改行 | 58e99110d で直した |
  | `page_size`・`show_filter`・`filter_param` などと table.js の `data-name-mode` が使われなくなった | 残した（判断が必要なことに挙げた） |
  | static-generation.md「ページ側のJS」・new-page-checklist.md の `data-name-mode`、cloudflare.md 488行 | 残した（table.js が機能として持つ・過去の記録） |

## 報告
- 状態: 判断待ち / 続き: CHAT-1206-PRP-100
- ブランチ: work/1206-prp-mens
- ログ: https://github.com/retroeater/mj/blob/work/1206-prp-mens/docs/logs/CHAT-1206-PRP-98.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-prp-mens
- 確認用URL: プレビューあり（URL は最終報告）。`/saikyo_mens.html` が 404、`/rh_results.html` が 200
- マージ: 未（平野さんの判断待ち）
- issue: #442（着手中のコメントを書いた。閉じていない）
- 判断が必要なこと:
  - マージしてよいか（全ページの dry run は差分なし、テスト OK）
  - マージの後、平野さんはブック「mj_saikyo_mens」を消して（または保管して）よくなる（読むコードが無くなる）
  - #442 を閉じる（`state_reason=completed`）。コメントの案: 「saikyo_mens.html を退役した（2026-12-06、転送しない・404）。ページ・生成スクリプト・それだけが使っていた lib/page.py の部品・CSS・テストを消した。新しいアンケートのページは #574」
  - `docs/notes/static-generation.md`「ページの一覧」節（ルート直下の件数「8ページ」と型A・2列/3列の行の「1 / saikyo_mens.html」）は、work/1205-top が同じ節を変えているので直していない。work/1205-top のマージの後に直す
  - 使うページが無くなった汎用の部品を残した: `lib/page.py` の `TableConfig` の `page_size`（ページ送り）・`show_filter=True` の経路・`filter_param`・`filter_label`・`filter_placeholder`、`table.js` の `data-name-mode`・絞り込み欄・ページ送りの処理（残る rh_results・rh_results_detail はどれも使わない）。消すかどうか
  - 前提との食い違い: #574（2026年11月からのアンケートの新しいページ）が open。#442 の 2026-10-15 の決定は「廃止の時期は #574 と合わせて決める」。URL の扱い（404）は同じなので進めた
- 未確認の項目: 本番の `/saikyo_mens.html` の 404（マージの後）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f162293e）: https://github.com/retroeater/mj-logs/tree/main/guide/f162293e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f162293e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f162293e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f162293e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f162293e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f162293e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f162293e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

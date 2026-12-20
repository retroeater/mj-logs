# CHAT-1205-PRP-74

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp（リモートに無いので origin/cloudflare から作成）
- 着手時HEAD: 27265f15d（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ を公開する（公開の段の戻し 36fea8612 を revert してマージする）
Chat-Ref: CHAT-1205-PRP-74
マージ: 承認済み（条件: 下の手順2 の確かめがすべて通ること。テスト〈CLAUDE.md の Python・Node すべて〉が通り、公開中のページの生成物の差が「公開の段」の表〈CHAT-1203-PRP-54 のログの R-1〜R-14〉で説明できるものだけで、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること）
貼る時機: いつでも（CHAT-1204-PRP-73 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージ、下の issue の操作を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1204-prp-nenpyo（年表、#712）には触らない

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
「連盟プロ」を pro/ として公開する（#641）。公開の段は、第1弾のマージ（CHAT-1204-PRP-55）で戻しのコミット 36fea8612 として cloudflare に入っているので、それを revert して入れる。旧 `jpml_pros.html` の転送（P1）と旧ページの退役（#645）は、この後に別に行う。

### 決定（平野さん）
- 公開は「公開の段の戻し 36fea8612 の revert」で入れる（2026-12-03 の案1、CHAT-1203-PRP-54・55）
- 公開の前に入れる変更はすべて入った。年表は今回の対象から外した（2026-12-04、#712）
- 公開前の Search Console の基準は、公開のマージの指示の冒頭で Code が `fetch-gsc.yml` を手動実行して取る（旧 `jpml_pros.html` への着地の件数も表にする。2026-11-15）
- 公開の日に閉じる issue: #13・#24・#82・#405・#644・#195・#173・#219（2026-12-01・03）
- 公開の日に題を直して残す issue: #238（#696 への参照を足す）・#139（題の案「check_image_links.py の対象を pro/ 以外の生成済みページへ広げるか決める」）（2026-12-01）
- P1 の後に閉じる issue（#159・#23・#245・#22・#416・#420）、退役の日に閉じる issue（#596・#547・#237・#135）は、この指示では閉じない
- 告知動画は公開の後に作る（2026-12-03）
- このマージは承認済み（上の条件つき。2026-12-05）

### 前提（チャット側。平野さんの決定ではない）
- revert の衝突: 36fea8612 の後に cloudflare に入った変更（PRP-56〜73・AIC・TRP・LVP ほか）と重なる所は、cloudflare の今の形を土台に、公開の段の変更（R-1〜R-14 の各行の「何を戻したか」の逆）を通し直す（2026-11-30 の O7 の決定の形）。解き方をファイルごとにログに表で書く。R-1〜R-14 で説明できない衝突は止まる
- revert で、決定で外したもの（年表の面・pro/ のトップの「きょう」・成績ページの名前の面の X・YouTube のアイコン〈2026-12-01 の決定で5大会とも外す〉など）が戻ってこないかを確かめる。戻ってくるなら戻さない形に解く
- 公開の段の「公開の日に効く」所見（CHAT-1203-PRP-53 の F-4・F-14・F-15・F-16・F-31・F-32・F-34 の249行）は、revert の後の形で1件ずつ確かめて表に書く。F-4（members のテスト）は revert で members が戻れば通ることを確かめる。F-16（`.mj-pro-sns`）は revert の後に使う所が無ければ消す。F-32 は所見の直しの案（`names.slice(0, NAMES_MAX)`）で直す。F-34 の249行は ask-worker.md を実際の動き（在籍者の名簿も受ける）に直す。F-31（2文字の名前）は動きを変えず `簡略化:` を書く
- 公開の段の生成物（sitemap-pro.xml・`sitemap.xml`・ナビ・`llms.txt`・canonical・noindex を外したページ）は、revert の後に作業ブランチの ref で作り直して作る（手で書かない）。サイトマップの `<lastmod>` は #265 のとおり手で直さない
- AI 検索の名字・player・redo のテストが落ちたら、落ちたテストの名前をログに書いて止まる（AIC-64 は cloudflare に入っている。AIC に知らせるため）
- 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-74）の節を足し、`docs/notes/pro-pages.md`・`docs/handover.md` などの「未公開」の記述を公開の形に直す（R-12 の逆）。#641 に着手と完了をコメントし、本文の「公開の日・その後にやること」の該当の行に済みを付ける

## 手順
1. 基準とブランチ: `fetch-gsc.yml` を cloudflare で手動実行し、公開前の基準（サイト全体と旧 `jpml_pros.html` への着地の件数）をログに表で書く。work/1205-prp で 36fea8612 を revert し、上の前提のとおり衝突を解く
2. 確かめ: テストを全部回す。作業ブランチの ref で、公開の段に関わる生成（pro/・サイトマップ・ナビ・AI 検索のデータほか、R-1〜R-14 の範囲）を作り直す。origin/cloudflare との生成物の差を一覧にし、R-1〜R-14 で説明できることを確かめる。プレビューで、pro/ のトップ・個別ページ2件・比較ページが noindex でなく canonical があること、ナビの「連盟プロ」が /pro/ に行くこと、成績ページの写真から個別ページに行けること、`/pro/<slug>` が 301 で `/pro/<slug>/` になることを確かめる。レビュー（新しい文脈のサブエージェント、差分全体、2回まで）を受けて直す
3. マージと後片付け: 条件を満たせば cloudflare へマージし、マージの後の作り直し・サイトマップの同期・本番の `Workers Builds: mj` が success か、本番で上の2のプレビューと同じことが成り立つかを確かめる。issue を上の決定のとおり閉じる・題を直す（閉じるときは公開の SHA を書く）。P1 の手順（`workers/pros-redirect` を Cloudflare に入れるために平野さんがする手作業）を、`docs/notes/` の該当の所から抜き出して「判断が必要なこと」に短く書く

## 止まる条件
- R-1〜R-14 で説明できない衝突、または生成物の差
- 決定で外したものが revert で戻り、戻さない形に解けない
- 上の前提の AI 検索のテストの止まる条件
- 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計60分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。公開の SHA、閉じた issue・題を直した issue、P1 の手順を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-74.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- 作業ブランチ: work/1205-prp はリモート・ローカルとも無いので `git checkout -b work/1205-prp origin/cloudflare`
- 着手コメント: #641（revert と作り直しの後に出した。着手の前に出すべきだった。「エラー」に書く）
- 公開前の Search Console の基準: `fetch-gsc.yml`（cloudflare、task=export、commit=true）run 47360192596 は success。cloudflare に 396592043（`docs/gsc/2026-12-05/`、期間 2026-11-05〜12-02）が入った。`page.csv` から集計

  | 対象 | URL の数 | クリック | 表示回数 |
  |---|---|---|---|
  | サイト全体 | 2,224 | 2,419 | 71,665 |
  | 旧 `jpml_pros.html`（クエリなし） | 1 | 5 | 318 |
  | 旧 `jpml_pros.html?name=…`（個別の選手） | 5 | 12 | 210 |
  | 旧 `jpml_pros.html` の計 | 6 | 17 | 528 |
  | `/pro/`（未公開・noindex） | 0 | 0 | 0 |

- revert: `git revert --no-commit 36fea8612`。衝突は6ファイル。cloudflare の今の形を土台に、公開の段（R-1〜R-12 の「何を戻したか」の逆）を通し直した（5c2d29ee7）

  | ファイル | 衝突の中身 | 解き方 | R |
  |---|---|---|---|
  | `assets/league.js` | `module.exports` の行（cloudflare は `search: mjSearch` を足した、revert は `snsIcons` を外す） | `search: mjSearch` を残し、`snsIcons` を外す（関数も revert で消えている） | R-6・R-7 |
  | `docs/notes/static-generation.md` | pro/ の行（cloudflare は「きょう」を外した、revert は「noindex・メニュー未掲載」を「canonical は自分自身、サイトマップは `sitemap-pro.xml`」に） | cloudflare の行（「きょう」なし）に公開の書き方だけを当てた | R-12 |
  | `scripts/generate_pro_pages.py` | import（`urllib.parse` と `xml.etree.ElementTree`）、定数（`_redirects` の pro の区画と `SITEMAP_PATH`）、比較ページの定数と `NOINDEX_TAG` | import と定数は両方残す。比較ページの定数は cloudflare の形（「選手比較」・`COMPARE_FILTERS`）、`NOINDEX_TAG` は「比較ページだけ」の説明に。`head()` から noindex が外れ、canonical・`build_sitemap()` が戻ったことを確かめた | R-1・R-2・R-3・R-12 |
  | `scripts/regenerate.py` | `pro_pages` の出力（cloudflare は `_redirects` を足した） | `_redirects` を残し、説明を「公開は #641」に | R-12 |
  | `scripts/tests/test_pro_compare.py` | 入口の検査（cloudflare はトップの VS のアイコン、revert は最近見た選手の下の入口） | cloudflare の検査に、トップに noindex が無いことだけを足した | R-1 |
  | `sitemap-pages.xml` | `<lastmod>` と `jpml_pros.html` の項 | cloudflare の版を採り、`jpml_pros.html` の項を外して説明の行を戻した（R-3 の漏れの逆）。lastmod は手で変えない | R-3 |

- 決定で外したものが戻らないこと: 年表（`timeline_panel`・`.mj-pro-year`）・pro/ のトップの「きょう」・比較ページの個別ページの入口（`compare_entry`）は revert の後も無い。成績ページの名前の面の SNS のアイコン（`snsIcons`・`houou_sns`・最強戦の `sns` の列）は revert で消える（2026-12-01 の決定どおり）
- 公開の日に効く所見（PRP-53）

  | 所見 | revert の後の形 | 対応 |
  |---|---|---|
  | F-4 | `workers/ask/test/members.test.mjs` が戻った。コミット済みの `data-schedule.json` に `members` が無いと読み込みで落ちる（作り直しの前に1件 fail） | 作業ブランチで `ask_data_schedule` を作り直した後に `node --test workers/ask/test/*.test.mjs` 257件すべて通った |
  | F-14 | 戻しをファイル・ハンク単位にした件 | revert の後の `assets/top_ask.js`・`docs/notes/ask-worker.md` の写真と「ほか N件」は残っている（差分なし） |
  | F-15 | `.mj-houou-player-link:active` が戻った | 写真から個別ページへのリンク（公開の段）に当たるので残す |
  | F-16 | `.mj-pro-sns` | pro/ の個別ページの SNS のアイコン（`lib/sns_icons.py`）が使うので残す（使う所がある）。最強戦の字の色の規則からは revert で外れた |
  | F-31 | `memberNamesIn()` の `NAME_MIN` | 動きは変えず `簡略化:` を書いた |
  | F-32 | `memberReply()` の候補のカード | `names.slice(0, NAMES_MAX)` にした |
  | F-34 | `ask-worker.md` の `player` の行 | 在籍者の全員の名簿（`members`）の名前も受けると書いた。9行目は既に「ほか N件」 |

- revert で落ちたテスト: `test_live_pages.TopRowsTest.test_wiring_updated_order_and_span`（36fea8612 の後に入った検査が `build_individual()` を5引数で呼んでいた。revert で `slugs` が戻ったので引数を足した）。AI 検索の名字・player・redo のテストは落ちていない
- 作り直し: `regenerate-page.yml`（work/1205-prp、houou_pages ouka_pages jwrc_pages wrcr_pages saikyo_pages title_pages live_pages video_wayhome wayhome_episodes ask_data_schedule pro_pages）run 47360695206 success（ca7ca2c67）
- 生成物の差の確かめ（origin/cloudflare と HEAD を1ファイルずつ、公開の段の変更〈noindex・canonical・`/pro/<slug>/` への行き先と X のリンクの入れ替え・新しいタブの読み上げ・`slug` の列・SNS の列・`<lastmod>`・`asof`〉をならして比べた。スクリプトは scratchpad）。ならして残ったのは次の3つで、2つは R で説明でき、1つは revert の衝突の外の食い違い
  - title/ の100件: X の無い決勝メンバーの行が `<div>` から `/pro/<slug>/` へのリンクになった（R-8）
  - wayhome/ の2件: 写真の無い回の見出しの名前が個別ページへのリンクになった（R-10）
  - pro/ の122件: 「順位を見る」（最強戦）が、ランキングに載っていない人にも出た。**原因**: 36fea8612 の後に入った `SAIKYO_DIVISIONS = 10`（`saikyo_players_data` の部門別の行の添字）が、SNS の列がある形を前提にしていた。revert で SNS の列が消え、部門別の行は添字9、10は対戦相手の行になった。`SAIKYO_DIVISIONS = 9` に直し、検査の偽のデータも定数から組むようにした（実物の生成物を読む `test_rank_indexes_match_generators` は作り直した後のデータで 9 を確かめる）
  - `saikyo/players/index.html` は、部門・卓・対戦の値が同じで、SNS の列と `s` が消え slug が足されただけ（R-7）

### レビュー（新しい文脈のサブエージェント、1往復）

- 直すべき: pro-pages.md の検査の説明が「未公開のメタ」のまま、ryoei-world.md「pro/ も r/ も未公開」→ 直した（31eec1a8b）
- 軽微: static-generation.md の sitemap-pages.xml の記述を過去形に、league.js の playerPhoto のコメント（リンクなし・アイコンから）を外した、
  test_pro_compare.py の noindex を「ちょうど1つ」の検査に戻した（3c305fc4a）。search-for-agents.md の日付つきの調査記録はそのまま
- 直しは記述とコメント・検査の強化だけのため、2往復目は行わなかった
- 再実行: `python3 -m unittest discover -s scripts/tests` 2671 件 OK。31eec1a8b の `Workers Builds: mj`・check とも success

### マージと本番の確かめ

- push の直前に HEAD = origin/work/1205-prp、`merge-base --is-ancestor origin/cloudflare HEAD` を確かめて `git push origin HEAD:cloudflare`（396592043..295f0b6c5）。公開の SHA は 295f0b6c5
- マージの後: 「ページの再生成」success（47363851072、42326b946。差分は top/index.html だけ）、「サイトマップの lastmod の同期」success（47363851053）。
  本番の `Workers Builds: mj` は 295f0b6c5・42326b946 とも success
- 本番（プレビューと同じ確かめ）: /pro/・個別ページ2件は noindex なし・canonical が自分自身。/pro/compare/ は noindex 1・canonical なし（#276）。
  ナビの「連盟プロ」は /pro/。鳳凰位戦の成績 JSON に slug、title/ のリンクは /pro/。`/pro/<slug>`・`/pro/compare` は 301。`sitemap-pro.xml` 1,099件・`sitemap.xml` から参照。`llms.txt` は /pro/。
  Playwright: 鳳凰位戦・最強戦の個人成績の写真から個別ページへ着地、x.com へのリンクなし。`/jpml_pros.html` は 200（P1 の前のため静的なページのまま）
- 「鳳凰」シートの第38期後期の3名: 名前は記録に無いため、鳳凰位戦の個人成績の JSON の在籍者 715 名すべてに slug があることで確かめた

### issue

- 閉じた（公開の SHA を書いたコメント、「状況:」ラベルを外した）: #13・#24・#82・#405・#644・#195・#173・#219
- 題を直した: #238（「ランキング・成績の表の行から連盟プロの個別ページへ行けるようにするか決める（#696）」）
- #139: #641 本文の決定（2026-12-01）は「題を直す日に、pro/ の写真とほかのページの写真が同じ出どころかを確かめ、同じなら題を直さずに閉じる候補として報告する」。
  pro/ の写真は SNS ブックの X の画像（`scripts/lib/sns.py`）で、title/・wayhome/・video_wayhome・books/ の生成も同じ `sns` を読む。指示文の「題を直す」より決定の条件を優先し、題は直さずコメントを残した
- #641: 完了のコメント、本文「公開の日・その後にやること」の該当の行に「済み」
- #159・#23・#245・#22・#416・#420・#596・#547・#237・#135 は触っていない

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  1. P1（平野さんの手作業、`docs/notes/pros-redirect-worker.md`「P1」）: Workers & Pages → Create application → Import a repository → retroeater/mj。
     プロジェクト名 `mj-pros-redirect`、Build command 空、Deploy command `npx wrangler deploy`、Root directory `/workers/pros-redirect`、
     API token は既存の `mj build token`（ryoei.pro の Zone の Workers Routes:Edit が要る）、Preview builds OFF → Save and Deploy →
     Build watch paths を `workers/pros-redirect/**` だけに → ビルドのログにルート `ryoei.pro/jpml_pros.html*` が出るのを見る →
     API Tokens の `mj build token` が1本のままか見る（E12）。`jpml_pros.html` は P1 の後まで消さない（#645）。
     P1 の後に Code が確かめること: `/jpml_pros.html` が /pro/ へ 301、`?name=` が該当の /pro/<slug>/ へ、ほかのパスは 200、`/jpml_pros.htmlx` は 404、`docs/notes/redirects.md` の「入れた日」
  2. #139: 写真が pro/ とほかのページで同じ出どころ（SNS ブック）だったため、決定の条件どおり題を直さずに閉じる候補として報告する（閉じるかは平野さん）
  3. 指示文は比較ページも「noindex が無く canonical がある」としていたが、比較ページは #276 の決定で noindex のまま・canonical なしにした（前提・決定の側を優先）
  4. 指示文の冒頭の雛形の行の欠けはなし

- エラー: #641 の着手のコメントを、作業を始めた後に残した（コメント 7415462328）

## 報告
- 状態: 完了
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp/docs/logs/CHAT-1205-PRP-74.md
- 比較URL: https://github.com/retroeater/mj/compare/396592043...295f0b6c5
- 確認用URL: なし（プレビューの URL はターミナルの報告だけ）
- マージ: 済み（cloudflare 295f0b6c5 が公開の SHA。マージの後の作り直し 42326b946）
- issue: #641（完了のコメント・本文に済み）。閉じた: #13・#24・#82・#405・#644・#195・#173・#219。題を直した: #238
- 判断が必要なこと: なし
- 未確認の項目: ブラウザでの本番の見え方（本番の HTML と Playwright の着地までは確かめた）。P1 の転送（P1 の前のため）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md

# CHAT-1223-TDS-01

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-tds
- 着手時HEAD: bcdc0f96b3

## 指示

【Claude作成】Claude Code 向け指示：個人成績の説明文を選手ごとに変え、`view=` 違いを1つの URL にまとめ、鳳凰戦「順位変動」と最強戦トップの title・説明文を変える
Chat-Ref: CHAT-1223-TDS-01
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-tds を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-tds の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-tds を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
検索結果に既に出ているページが押される割合を上げる。選手を開いた個人成績の説明文をその選手の内容にし、鳳凰戦「順位変動」と最強戦トップの題・説明文を、検索されている語（順位・結果）に合わせる。
決定（2026-12-23、平野さん）
この指示で実装するもの（番号は「SEO の改善案20個」のチャットの番号）:

* 案1: 個人成績で選手を開いたときの説明文を選手ごとに変える。title は変えない。文面の例:
   * 鳳凰戦: 「前田直哉の鳳凰戦の成績。現在A1リーグ、34期出場、通算+1595.3（在籍者中4位）。期ごと・節ごとの得点と順位を掲載。」
   * WRC-Rリーグ: 「香野蘭のWRC-Rリーグの成績。5期出場、通算+120.6、最高到達は2位。…」（後ろは鳳凰戦と同じ形）
   * 女流桜花・WRCリーグ・最強戦も同じ形
   * 「（在籍者中N位）」は、ランキングに入っている選手だけに出す
* 案3: 鳳凰戦「順位変動」の title を「鳳凰戦の順位・順位変動（A1〜E3リーグ） | 日本プロ麻雀連盟 | ryoei.pro」にする。説明文は「鳳凰戦の順位を、リーグごとに節単位でたどれます（第23期前期〜第43期前期。A1・A2は第42期まで）。」。title の形をそろえる 2026-10-09 の決定を、このページだけ置き換える
* 案4: 最強戦トップの title を「麻雀最強戦 結果・歴代最強位・個人成績（2011〜2026） | ryoei.pro」にする。説明文は、今の文に「対局の結果」と「現最強位は古橋崇志。」を足す
* 案10: 個人成績の `view=` 違いの URL を1つの URL にまとめる
* 3・4とも、ページの見出し（h1）と SNS のカードの題（og:title）は変えない

この指示では実装せず、記録だけするもの:

* 採用: 案2（決勝のページを対局前に用意し、結果は当日に入れる）・8（放送対局の「すべて見る」のリンクから `from=` を外す）・11（放送対局の一覧を軽くする、#256）・13（連盟プロの個別ページに成績の数字を文章で入れる）・17（AI クローラーへの403の原因、#554）・18（表示速度の実測値を月次で記録、#262）・19（サイトマップの一覧に更新日、#335）
* 時期を決めたもの: 案6（連盟プロの個別ページの題）・7（ランキングの題）は 2027-02-01 以降に決める。案9（title/ の入口の `?name=`、#485）は次の転送の棚卸し（#568）で扱う。案14（title/ の期ページに前後の期へのリンク）は 2027-01-01 の URL 検査の後に決める
* 保留: 案12（A1・A2 の今の順位表、#587）・15（大会の説明文）・20（英語版、#226）
* IndexNow は小さく試す（2026-12-23〈CHAT-1223-SEO-46〉の採用6と同じ向き）。被リンクは依頼しない。Bing 向けに説明文を延ばすことは見送りのまま（docs/decisions/seo-bing.md「2026-12-01（CHAT-1201-SEO-41）」のまま）

前提（チャット側。平野さんの決定ではない）

* 案5（鳳凰戦・女流桜花のトップの title）は CHAT-1223-SEO-47 で済んでいる。この指示では触らない
* 案8 は、2027-01-01 の URL 検査の比べ（docs/decisions/seo-bing.md「2026-12-01（CHAT-1201-SEO-43）」の「変えるものを1つずつ」）を崩さないように、その後に別の指示で出す
* 案11・18 は系列 PFM が進めている
* 根拠の数字（`docs/gsc/2026-12-05/20261105-20261202/`、2026-11-05〜12-02）: `players/?name=` の合計は 905 URL・表示 48,920・クリック 1,351。`houou/race/` は「鳳凰戦 順位」で表示 346・クリック 2。`saikyo/` は「麻雀最強戦 結果」で表示 434・クリック 5。同じ選手・大会で `view=` の有無の両方が出ているのは 27組
* チャット側の判断（案1）:
   * 選手を表示したときに JS が meta description（と og:description）を書き換え、選手を消したら元の文に戻す。静的な HTML の description は変えない
   * 「現在○リーグ」は画面のチップと同じ決め方（`currentLeague()`）、出場・通算は画面と同じ値を使う。リーグの無い大会（WRCリーグ・WRC-Rリーグ・JPMLリーグ）はリーグを書かず、最高到達があれば書く。値の無い項目は、その項目だけを省く
   * 「（在籍者中N位）」は、成績 JSON の `divisions` の通算に順位が入っている選手だけに出す。順位が無い選手は「通算+120.6」までにする。順位の有無がランキングのページに載るかどうかと一致するかを確かめる（要確認）
   * 最強戦は「<選手名>の麻雀最強戦の成績。12回出場（2015最強位）。年度別の結果・部門別の成績・対戦成績を掲載。」の形。出場と最強位は `data.json` にある画面の文を使う
   * 得点は小数点以下1桁
* チャット側の判断（案10）: 選手を表示しているときだけ、JS が canonical を `?name=<今の選手名>`（`view` なし）で入れ、選手を消したら外す。静的な HTML には canonical を付けない今の基準（`*/players/` に付けない、docs/decisions/seo-bing.md の 2026-10-31、#638）は変えない。画面のタブの動きと URL の `view=` はそのままにする。最強戦の個人成績にも `view=` があるので同じにする
* チャット側の判断（案3・4）: description・og:description・ページ末尾の説明文（`.mj-lead`）は、3か所を同じ文にする今の作りのまま。期・リーグの範囲、年、最強位の名前は焼き付けず、データから作る。A1・A2 の最新の期がほかのリーグとそろったら「A1・A2は第42期まで」を出さない。`houou/race/` と同じ関数を通るほかの大会（女流桜花・WRCリーグ・WRC-Rリーグ・JPMLリーグ）の順位変動は変えない
* 最強戦トップの説明文の案: 「麻雀最強戦（2011～2026）の対局の結果と歴代最強位、出場した462名の個人成績・6部門のランキングをまとめています。現最強位は古橋崇志。」
* 「判断待ちで止まる」の理由: ページ末尾の説明文が変わり、「公開済みのページの見た目の変化」に当たるため

手順

1. 案1 と案10 を個人成績のページ（鳳凰戦・女流桜花・WRCリーグ・WRC-Rリーグ・JPMLリーグ・最強戦）に入れる。順位あり・順位なし・リーグの無い大会・成績の無い選手・旧名の `?name=`・選手を消したときの戻りをテストにする。ブラウザで、鳳凰戦 前田直哉、WRC-Rリーグ 香野蘭、女流桜花 1名、最強戦 1名を `view=` ありとなしで開き、description と canonical の値をログに書く
2. 案3・案4 を生成スクリプトに入れてテストを足し（直す前のコードで落ちることも確かめる）、houou_pages・ouka_pages・jwrc_pages・wrcr_pages・jpml_pages・saikyo_pages を再生成して差分を確かめる。シートの変更による差分は分けてログに書く。`llms.txt` と docs の記述に合わなくなる所があれば直す
3. 上の「決定」を docs/decisions/seo-bing.md に足す（「記録だけするもの」も含める。既にある決定と同じものは重ねず、参照にする）。作業ブランチの検査とレビューまで済ませて止まる

止まる条件

* 再生成の差分に、次のほかの変化がある: `houou/race/index.html` と `saikyo/index.html` の title・description・og:description・`.mj-lead`、アセットの版など再生成のたびに変わる既知の行、シートの変更で説明できる行
* og:title・h1・静的な HTML の canonical・パンくずのどれかが変わる
* ランキングのページに載るかどうかと、`divisions` の通算の順位の有無が一致しない（食い違う人数だけをログに書き、選手名は書かない）
* JS で canonical を入れることが docs/decisions の既決と食い違う
* 未マージの work/ ブランチが、変える関数の同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め、外したものと理由を報告に書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-TDS-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けは無し
- 完全な履歴にしたうえで、`CHAT-[0-9]{4}-TDS-` のコミット・ログの履歴は0件。`work/1223-tds` はローカル・リモートとも無かったので origin/cloudflare（bcdc0f96b3）から作った
- 指示文は issue を着手・コメント・クローズの対象にしていない（番号は経緯・記録の参照だけ）ため、issue の着手コメントは書いていない
- ランキングへの掲載と `divisions` の通算の順位の有無: 鳳凰戦 100名・女流桜花 50名・WRCリーグ 50名・WRC-Rリーグ 50名で、どちらか片方だけの選手は4大会とも0人（`*/ranking/total/index.html` の名前と `*/results/*.json` の突き合わせ）。JPMLリーグは個人成績がまだ無い（第1期の前）
- JS の canonical と既決: docs/decisions/seo-bing.md の 2026-10-31（CHAT-1031-SEO-13）は静的な HTML に付けない基準、2026-12-23（CHAT-1223-GSI-01）は「12 `&view=` 違いの URL をまとめる」をこの指示の番号で採用している。同じ節の「7 個人成績の canonical を決める（#560）」は pro/ との食い合いを測った後の判断で、`view=` のまとめとは別。食い違いなしと読んだ
- 未マージの work/ ブランチ: `assets/league.js`・`assets/saikyo.js` を変えているのは work/1223-aly-op だけ。変えているのは候補の件数の読み上げ（`createSearch()` とその呼び出し）で、この指示が変える箇所とは別なので進めた

### 実装

- `assets/league.js`: `playerDescription()`（文を作る）と `setHead()`（description・og:description・canonical を入れる・戻す）。大会名はページの設定の `suffix` から取る。順位は `divisions.items` の先頭（通算）
- `assets/saikyo.js`: 同じ形の `setHead()`。出場と最強位は `data.json` の名前の面の1行目
- canonical・説明文は成績を描いた後に入れる。読み込み中と、成績の見つからない名前では元の文のまま・canonical なし
- 静的な HTML を変えないため、共通の JS ファイル（読み込むには HTML に script の行が要る）は作らず、2ファイルに同じ形の関数を置いた
- `scripts/generate_houou_pages.py`: `race_title()`・`late_span_leagues()`。鳳凰戦だけに使う
- `scripts/generate_saikyo_pages.py`: `top_title()`・`top_lead()`
- `llms.txt` は合わなくなる記述が無く、直していない。docs/notes は houou-race.md・houou-top.md・saikyo-page-design.md・cloudflare.md を直した

### テスト

- 足した: `scripts/tests/js/player_head.test.js` 8件、`test_houou_pages.py` の `RaceMetaTest` 3件、`test_saikyo_menu.py` の1件
- 変えた: `test_saikyo_menu.py` の `test_top_title_names_the_event_once`。トップの title を og:title と同じ値で見ていたのを、案4 の決定の形に直した（og:title の期待値はそのまま）
- 直す前のコード（origin/cloudflare の写し）では、JS 8件のうち7件、`RaceMetaTest` 3件のうち2件、`TopTitleTest` 2件が落ちた。落ちない2件は「選手を選んでいない画面は元のまま」と「ほかの大会は変えない」の確かめ
- 途中で既存の JS のテスト3件が落ちた（仮のページに og:url の meta が無い）。meta が無くても成績の表示が止まらないようにコードを直し、JS は 469件すべて通った

### ブラウザの確かめ（Chromium、手元の配信）

`view=` ありとなしで値は同じ。ページのエラー0件。`view=` 付きの URL とタブの動きはそのまま。「×」で元の文に戻り canonical は0本。

| ページ | `view=` | description（og:description も同じ） | canonical（表示用に戻した字） |
|---|---|---|---|
| 鳳凰戦 前田直哉 | なし・division | 前田直哉の鳳凰戦の成績。現在A1リーグ、34期出場、通算+1595.3（在籍者中4位）。期ごと・節ごとの得点と順位を掲載。 | `https://ryoei.pro/houou/players/?name=前田直哉` |
| WRC-Rリーグ 香野蘭 | なし・division | 香野蘭のWRC-Rリーグの成績。5期出場、通算+120.6、最高到達は2位。期ごと・節ごとの得点と順位を掲載。 | `https://ryoei.pro/wrcr/players/?name=香野蘭` |
| 女流桜花 かしのなぎ | なし・total | かしのなぎの女流桜花の成績。現在C3リーグ、2期出場、通算▲39.7。期ごと・節ごとの得点と順位を掲載。 | `https://ryoei.pro/ouka/players/?name=かしのなぎ` |
| 最強戦 古橋崇志 | なし・vs | 古橋崇志の麻雀最強戦の成績。12回出場（2026最強位）。年度別の結果・部門別の成績・対戦成績を掲載。 | `https://ryoei.pro/saikyo/players/?name=古橋崇志` |

### 再生成と差分

- `regenerate-page.yml` を作業ブランチで手動実行（run 51235689475、success。対象は指示の6つ）。生成のコミットは d5c7d7554b
- 変わったのは4ファイル。`houou/race/index.html`・`saikyo/index.html` は title・description・og:description・`.mj-lead` の4行ずつで、文は決定・前提の案と一致。`sitemap-pages.xml`・`sitemap-saikyo.xml` はこの2ページの lastmod（2026-12-23）で、再生成のたびに導出される行
- シートの変更による差分は0件。女流桜花・WRCリーグ・WRC-Rリーグ・JPMLリーグの生成物は変わっていない。og:title・h1・静的な canonical・パンくずも変わっていない

### 自己レビュー（新しい文脈のサブエージェント、2回）

| 指摘 | 扱い |
|---|---|
| 1回目・要修正: 最高到達が「予選通過 5回」と回数付きになる選手が45名（`playerDescription()`） | 直した（c0783b1d40。「最高到達は予選通過」。テスト1件） |
| 1回目・任意: 終わった期の成績が無い49名にも末尾の「期ごと・節ごとの得点と順位を掲載。」が出る | 意図どおり（指示は「値の無い項目は、その項目だけを省く」）。仮置きとして報告に書いた |
| 1回目・提案: 選手を続けて替えたときのテストが無い | 直した（同じコミット。`setHead()` の戻しを消すと落ちることを確かめた） |
| 1回目・提案: `setHead()` が2ファイルでほぼ同じ／`TOTAL_DIVISION` は並び順に頼る | 見送り（共通ファイルは静的な HTML の変更が要る。4大会とも先頭が「通算」） |
| 2回目（c0783b1d40 と d5c7d7554b） | 要修正なし |

- レビューで、4大会の 1,428名分の成績 JSON を実装に通して例外0。規定未達なのに順位が出る選手も0

### 最後の確かめ

- origin/cloudflare を衝突なしで取り込んだ（bfc8075dc8）。取り込み後に Python 4,174件 OK（skipped 1）、JS 472件すべて成功
- `check-assets.yml` の手動実行（run 51236365209）は success。Workers Builds の check-run も success
- プレビューで、2ページの title・og:title・ページ末尾の文と、`assets/league.js`・`assets/saikyo.js` が作業ブランチと同じことを確かめた
- 決定は docs/decisions/seo-bing.md に足し、置き換えた前の決定（houou.md の 2026-10-09、saikyo.md の 2026-10-28）に印を付けた
- 指示のとおり、マージせずに判断待ちで止まる

## 報告

- 状態: 判断待ち / 続き: CHAT-1224-TDS-02
- ブランチ: work/1223-tds
- ログ: https://github.com/retroeater/mj/blob/work/1223-tds/docs/logs/CHAT-1223-TDS-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-tds
- 確認用URL: プレビューあり（URL は最終報告）。見るページは /houou/race/ と /saikyo/ のページ末尾の説明文。この版の印: 最強戦トップの末尾が「現最強位は古橋崇志。」
- マージ: 未（平野さんの判断待ち）
- issue: なし
- 判断が必要なこと:
  - マージの可否。公開済みの2ページ（鳳凰戦「順位変動」・最強戦トップ）の末尾の説明文が変わる。よければ、このセッションに「マージ可 CHAT-1223-TDS-01」
- 未確認の項目:
  - 仮置き: 終わった期の成績が無い49名も、末尾の「期ごと・節ごとの得点と順位を掲載。」を残す／ほかの案: この49名だけ末尾の文を出さない／戻し方: `playerDescription()` の最後の行に条件を足す
  - 仮置き: タイトル保持者は画面のチップに合わせ「現在鳳凰位」「現在桜花」（「リーグ」を付けない）／ほかの案: 触れない／戻し方: 同じ関数の1行 → 置き換え: CHAT-1224-TDS-02
  - 仮置き: 最高到達は期と回数を省く（「2位」「予選通過」）／ほかの案: 「予選通過 5回」と回数を残す／戻し方: 同じ関数の1行 → 置き換え: CHAT-1224-TDS-02
  - Google が JS で入れた説明文と canonical を採るかは、ここからは確かめられない。マージの後、平野さんが Search Console の URL 検査（ライブテスト）で個人成績の `?name=…&view=…` の URL を1つ見れば分かる
  - JPMLリーグは個人成績のページがまだ無いため、実データでは見ていない（仕組みは WRCリーグと同じ設定）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a0e053f9.md

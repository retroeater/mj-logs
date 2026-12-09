# CHAT-1209-JBK-14

- 着手日時: 2026-12-09
- 対象issue: #576（公開）
- ブランチ: work/1209-jbk
- 着手時HEAD: b8a7d3d87

## 指示

【Claude作成】Claude Code 向け指示：女流勉強会 /study/ の公開（#576）の前の確かめと、公開の日の記録 Chat-Ref: CHAT-1209-JBK-14 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈決定の記録と確かめのログ〉 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-jbk の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-jbk を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。 このログと issue には、生徒の実名を1つも書かない（2026-10-16 の決定。件数だけ書く）。

目的
女流勉強会 /study/ の公開の日が 2026-12-23 に決まった。公開の指示（別の指示、12/23 に出す）の前に、生徒の名前が入っていない回の見え方・説明文・OGP と、公開の段で触るファイルの今の形を確かめ、公開の日を決定の記録に書く。この指示ではページ・ナビ・サイトマップ・`llms.txt` を変えない。
決定（平野さん）

* 2026-12-09（包括レビューのチャットで）: /study/（#576）の公開の日は 2026-12-23（水）。生徒の名前がそろうのを待たず、名前は入った回から順に出す（2026-10-16 の「生徒の名前がそろってから公開」を置き換える。記録は CHAT-1209-SRV-02、`docs/decisions/site-review.md`）
* 2026-10-16: メニュー「番組」での女流勉強会の位置は「Mつく」の下

前提（チャット側。平野さんの決定ではない）

* `/study/` は未公開（noindex、ナビ・サイトマップ・`llms.txt` に未掲載）で本番にある（包括レビューのチャットが cloudflare 9133c11 で確かめた。要確認）
* 2026-10 の作り（CHAT-1015-JBK-03・JBK-10）では、生徒の名前が無い回は「生徒」の節ごと出ない。その後に番組4つ共通の変更（日付の形 #592、VideoObject を外す #620・#629 など）が入っているので、今の形を確かめる（要確認）
* 説明文（meta description・og:description）は講師の名前で組んでいる（JBK-01 の仮置きのまま、要確認）。生徒の有無で文が崩れないかを確かめる
* ナビ（`navbar.js`・`assets/nav.js`、要確認）は新しいトップ（#101、TOP の系列）の受け持ち。#101 は 2026-12-09 に公開マージ済み（CHAT-1209-TOP-55）。公開の指示でナビに足すことは TOP に知らせる（チャット側で伝える）。この指示ではナビを変えない
* 生徒の名前の一覧が要るとき（写真入りの人が本人かの確かめ）は、別の指示で手元に出す（JBK-13 の決定）。この指示では件数だけを数える

手順

1. 同じ主題の issue（#576 のほか、クローズ済みも）と未マージの work/ ブランチを確かめる（`git branch -r --no-merged origin/cloudflare`。特に `navbar.js`・`assets/nav.js`・`sitemap.xml`・`llms.txt`・女流勉強会の生成を変えているもの）。#576 に着手中のコメントを書く（本文・状態は変えない）。 `docs/new-page-checklist.md`「段2」の着手前のとおり、`regenerate-page.yml` を cloudflare の ref・入力 `check`・`target_page` に女流勉強会のページ名で手動実行し、生成が止まらないことを確かめる（run の番号と結論をログに書く）
2. 本番（`?v=<未使用の値>` を付ける）と手元の生成で次を確かめ、ログの `## 経過` に表で書く:
   * タブで生徒の名前が入っている回の数と入っていない回の数（件数だけ。名前は書かない）
   * 名前の無い回の各話: 「生徒」の節が出ないか（見出しだけ残る・空の枠が出るなどがないか）、講師・MC の節と前後の回の見え方。一覧のカードの見え方（名前の無い回と入っている回で崩れないか）。375px と PC 幅で headless Chrome で見て所見を書く
   * 名前の無い回と入っている回の各話、一覧の、`<title>`・meta description・og:title・og:description・og:image・canonical の値（生徒の名前は伏せて書く）。文が欠けたり「生徒」「、」だけが残ったりしないか
   * 公開の段で触るものの今の形: noindex の付け方（定数名と、外すと変わるファイル）、ナビの「番組」の今の並びと女流勉強会を「Mつく」の下に足すときに変えるファイル・行、サイトマップ（専用の `sitemap-study.xml` の有無と `sitemap.xml` からの参照）、`llms.txt` の「番組」の節、`docs/notes/static-generation.md`「ページの一覧」・`docs/notes/video-study.md`・`docs/handover.md` の「未公開」の記述の場所 崩れ（空の節・欠けた文など）が見つかったら直さず、どこがどう崩れるかと直し方の案を「判断が必要なこと」に書く
3. `docs/decisions/study.md` に「2026-12-09（CHAT-1209-JBK-14）」の節を足し、上の決定（公開の日 2026-12-23、名前は入った回から順に出す〈SRV-02 を参照〉、メニューの位置は「Mつく」の下）を書く（今の内容を読み、同じ趣旨の記述があれば置き換え・拡張してよい。`docs/decisions/site-review.md` の SRV-02 と食い違えば止まる）。#576 に、公開の日と確かめの結果（件数と所見の要約）をコメントする

止まる条件

* `/study/` が本番に無い、または noindex が無い（もう公開されている）
* `regenerate-page.yml` の check が女流勉強会で失敗する（原因を書いて止まる。直さない）
* `docs/decisions/` に、公開の日・生徒の載せ方について、上の決定と食い違う記述がある
* 同じ主題の open issue（#576 以外）がある、または他のセッションの着手中のコメントがある
* 変更が `docs/decisions/study.md` と `docs/logs/` の外に及ぶ必要が出た（ページ・ナビ・サイトマップ・`llms.txt` は変えない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、名前の無い回の見え方・説明文・OGP で直す必要があるもの（あれば案と一緒に）と、公開の指示で変えるファイルの一覧（ナビは TOP の受け持ちのファイルであることを添えて）を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-JBK-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致することを確かめた。Chat-Ref の重複なし（`git fetch --unshallow` の後に `git log --all --grep`）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 作業ブランチ: work/1209-jbk はローカル・リモートとも無いので `git checkout -b work/1209-jbk origin/cloudflare` で作った
- 手順1 issue: 同じ主題の open issue は #576 のほか無い（`search/issues` で「女流勉強会」「study」「勉強会」）。open の #580（新しい回の知らせ）・#560（canonical の見直し、全体）は主題が別。#576 に他のセッションの着手中のコメントは無い（最後の着手中は JBK-13 のもので、完了のコメントが続いている）。#576 は open、ラベルなし。着手中のコメントを書いた
- 手順1 未マージの work/ ブランチ: `navbar.js`・`assets/nav.js`・サイトマップ・`llms.txt`・女流勉強会の生成を変えているのは `work/1205-top` だけ（`navbar.js` のトップの判定〈`/top/` → `/`〉と `llms.txt` の冒頭・トップページの行。「番組」の項目・節とは別の行）。公開の指示で `navbar.js`・`llms.txt` を変えるときに重なりを確かめる
- 手順1 `regenerate-page.yml` の手動実行: run 1273（id 48221448579、ref cloudflare、`target_page`=`study study_episodes`、`check`=true）が success。study・study_episodes とも「通る（--check）」、40回。生徒の行は「生徒の写真: 生徒の名前を入れた回はありません」。警告3件はどちらも共通の「別名」の行の警告（変換後が「プロ」にも「連盟プロ以外」にも無い行。女流勉強会の回とは関係ない）
- 手元ではシートを読めない（`SHEETS_READER_SA_KEY` は Actions にだけある、docs/notes/sheets-reader.md）。タブの今の中身は run 1273 の出力と、cloudflare の生成物（直近の再生成 51d1b568e0、2026-12-06）で数えた
- 手順2 本番（`?v=jbk14a`〜`jbk14c`、UA に `mj-internal`）: `/study/` は 200、`<meta name="robots" content="noindex">` あり（止まる条件に当たらない）
- 手順2 件数（名前は書かない）: タブ「女流勉強会」は40回。生徒の名前が入っている回 0回、入っていない回 40回（run 1273 の「生徒の名前を入れた回はありません」と、cloudflare の生成物 `study/*.html` で「生徒」の節を持つ回が0であることで確かめた）
- 手順2 見え方: 名前の入っている回は今は無いので、架空のデータ（講師甲・生徒A・生徒B など。`scripts/tests/test_study.py` の `episode()` で作り、今のコードの `build_page()`・`build_episode()` で生成、scratchpad から配信）で作った。名前の無い回は本番の最新話（part73）と一覧を見た。Playwright（Chromium）の 375×812 と 1280×900

| ページ | 幅 | 節（h2） | 空の節 | 横のはみ出し | 所見 |
|---|---|---|---|---|---|
| 本番 一覧 | 375 / 1280 | part73・エピソード（全40回） | 0 | なし（360/375・1265/1280。縦のスクロールバーの分） | カード40枚。カードの名前の行は講師だけ（生徒は出ない） |
| 本番 各話 part73（名前なし） | 375 / 1280 | 講師・MC | 0 | なし | 「生徒」の節は見出しごと出ない。前のエピソードの枠（最新話なので前だけ）、講師3人・MC1人の写真カード。PC では前後の枠が右の列にだけ出て左が空く（前後の部品の今の形） |
| 架空 各話（名前あり） | 375 / 1280 | 講師・生徒・MC | 0 | なし | 講師 → 生徒 → MC の順。生徒は写真が無いときの代わりの絵で並ぶ |
| 架空 各話（名前なし） | 375 / 1280 | 講師・MC | 0 | なし | 本番の名前なしと同じ |
| 架空 一覧（名前あり・なし混在） | 375 / 1280 | part3・エピソード（全3回） | 0 | なし | カードの形は名前の有無で変わらない（カードの名前の行は講師だけ。生徒は検索の文字 `data-info` にだけ入る） |

- 手順2 head の値（名前の入っている回は架空のデータ。講師の名前は公開しているプロ）:

| ページ | `<title>` | meta description・og:description | og:title | og:image | canonical |
|---|---|---|---|---|---|
| 一覧 | 女流勉強会 \| 番組 \| ryoei.pro | 日本プロ麻雀連盟のYouTubeチャンネルの「女流勉強会」の動画40本を、最新話から講師の名前で検索できます。 | 女流勉強会 \| 番組 \| ryoei.pro | 最新話の YouTube サムネイル（maxresdefault） | なし（Mつくと同じ。og:url は `https://ryoei.pro/study/`） |
| 各話 名前なし（本番 part73） | 女流勉強会 part73 <講師3人> \| ryoei.pro | 日本プロ麻雀連盟の「女流勉強会」。<講師>プロ・…が講師を務めた回です。 | 女流勉強会 part73 \| ryoei.pro | その回の YouTube サムネイル | `https://ryoei.pro/study/<動画ID>.html` |
| 各話 名前あり（架空） | 女流勉強会 part3 <講師> \| ryoei.pro | 名前なしと同じ形（講師だけ） | 女流勉強会 part3 \| ryoei.pro | 同上 | 同上 |

  - 説明文・題は講師だけで組み、生徒の有無で変わらない。文が欠けたり「生徒」「、」だけが残ったりはしない
  - 構造化データ: 一覧は ItemList、各話は BreadcrumbList だけ（VideoObject は #620・#629 で外れた）。#576 の 2026-10-16 のコメント「VideoObject の uploadDate を公開前に決める」は、VideoObject が無いので要らなくなった
  - 一覧の説明文と検索欄の読み上げのラベルは「講師の名前で」。名前が入ると生徒の名前でも検索に当たる（`data-info` に入る）が、文はそのままでも誤りではない（講師で探せる）
- 手順2 公開の段で触るものの今の形:
  - noindex: `scripts/lib/study.py` の `NOINDEX_TAG`（51行目）を `generate_study.py`（126行目）・`generate_study_episodes.py`（147行目）が `extra_head` に入れる。外すと `study/index.html` と各話40ファイル（`study/<動画ID>.html`）が変わる。「未公開」と書いた docstring は `scripts/lib/study.py`（23行目）・`generate_study.py`（8行目）・`generate_study_episodes.py`（10行目）
  - ナビ: `navbar.js` の「番組」の並びは 放送対局・帰り道・プロテスト・Mつく（`navbar.js` 38〜42行目の `dropdown-item`）。「Mつく」の行（42行目）の下に `/study/` の行を足す。`assets/nav.js` は項目を `navbar.js` から読む（`NAV_GROUPS` の「動画」は「番組」のまとまり）ので変えなくてよい。番組のページの判定（114行目の正規表現）には `study` が既に入っている。どちらも TOP（#101）の受け持ちのファイル。未マージの `work/1205-top` が `navbar.js` の別の行（トップの判定）を変えている
  - サイトマップ: `sitemap-study.xml` は無く、`sitemap.xml` からの参照も無い。Mつくの形（`generate_mtsuku_episodes.py` の `SITEMAP_PATH`・`build_sitemap()`）に合わせると、`generate_study_episodes.py`・`sitemap.xml`（参照と冒頭のコメント）・`scripts/update_sitemap_lastmod.py`（対象の一覧）に加えて、`.github/workflows/regenerate-page.yml`（313行目のサイトマップのファイルの並び・358行目付近のまとめて拾うファイル）と `.github/workflows/regenerate-sitemap.yml`（84行目）を変える必要がある（ワークフローの変更なので、公開の指示で作業ブランチでの手動実行が要る）
  - `llms.txt`: 「## 番組」の節（55〜60行目）は 放送対局・帰り道・プロテスト・Mつく。Mつくの行の下に足す。未マージの `work/1205-top` が冒頭とトップページの行を変えている
  - 転送: `_redirects` に `/study  /study/  301`・`/study/  /study/index.html  200` がある。`docs/notes/redirects.md` の「末尾スラッシュを付ける 301」の行（15行目）に `/study` は無い
  - 「未公開」の記述: `docs/notes/static-generation.md`「ページの一覧」（255行目の列挙・266行目の表の行）、`docs/notes/video-study.md`（4行目）、`docs/handover.md`（207行目の表の行）
- 手順3 決定: `docs/decisions/site-review.md` の CHAT-1209-SRV-02 の D17（公開の日を決める・名前は入った回から順に出す）と食い違いは無い。同じ節のチャット側の仮置き「/study/ の公開の日は『#101 の公開マージの翌週』」は平野さんの決定ではない（決定は 2026-12-23）。メニューの位置は、記録では 2026-10-19（CHAT-1019-ENG-01、`page-release.md`）に「公開のときに決める」となっていて、指示文の「2026-10-16: Mつくの下」の記録は見当たらなかった。食い違いではない（決める日が来た）ので、`study.md` の新しい節で「Mつくの下」と書き、page-release.md の行を置き換えると書いた
- 手順3 #576 に公開の日と確かめの結果（件数と所見の要約）をコメントした。本文・状態は変えていない
- 変更は `docs/decisions/study.md` と `docs/logs/` だけ（ページ・ナビ・サイトマップ・`llms.txt` は変えていない）。コード・生成物を変えていないので、サブエージェントのレビューは対象外
- マージ: `git push origin work/1209-jbk:cloudflare`（bdb4dc9dc0、push 直前に `git merge-base --is-ancestor origin/cloudflare HEAD` が真。差分は `docs/decisions/study.md` と `docs/logs/` だけ）

## 報告

- 状態: 判断待ち
- ブランチ: work/1209-jbk
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1209-JBK-14.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-jbk
- 確認用URL: なし（docs のみ）
- マージ: 済（bdb4dc9dc0）
- issue: #576（着手中のコメント、公開の日と確かめの結果のコメント）
- 判断が必要なこと:
  - 名前の無い回の見え方・説明文・OGP で直す必要があるもの: なし（「生徒」の節は見出しごと出ず、空の節・欠けた文・「生徒」「、」だけの残りは無い。375px・PC 幅とも横のはみ出しなし）。任意: 名前が入ると生徒の名前でも一覧の検索に当たるが、説明文・検索欄の読み上げは「講師の名前で」のまま（誤りではない。変えるなら「講師・生徒の名前で」）
  - 公開の指示（2026-12-23）で変えるファイル:
    - noindex: `scripts/lib/study.py`（`NOINDEX_TAG` と「未公開」の docstring）、`scripts/generate_study.py`・`scripts/generate_study_episodes.py`（「未公開」の docstring）、生成物 `study/index.html` と各話40ファイル
    - ナビ: `navbar.js`（「番組」の「Mつく」の行の下に `/study/` を足す。**TOP〈#101〉の受け持ちのファイル**。未マージの `work/1205-top` が別の行を変えている。`assets/nav.js` は項目を `navbar.js` から読むので変えなくてよい）
    - サイトマップ: `sitemap-study.xml` を新しく作る（`generate_study_episodes.py` が書き出す。Mつくと同じ形）、`sitemap.xml`、`scripts/update_sitemap_lastmod.py`、`.github/workflows/regenerate-page.yml`・`.github/workflows/regenerate-sitemap.yml`（サイトマップのファイルの並び。ワークフローの変更なので作業ブランチでの手動実行が要る）
    - `llms.txt`（「## 番組」の節。未マージの `work/1205-top` が別の行を変えている）
    - 文書: `docs/notes/redirects.md`（末尾スラッシュの 301 の行に `/study`）、`docs/notes/static-generation.md`「ページの一覧」、`docs/notes/video-study.md`、`docs/handover.md`（「未公開」の記述）
  - メニューの位置の決定の日: 指示文の「2026-10-16」の記録は見当たらず、記録では 2026-10-19 に「公開のときに決める」とあった。今回の決定として「Mつくの下」を書いた
- 未確認の項目:
  - 2026-12-23 の公開
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 074d1c67）: https://github.com/retroeater/mj-logs/tree/main/guide/074d1c67

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ce6aa662.md

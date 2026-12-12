# CHAT-1212-FCS-14

- 着手日時: 2026-12-12
- 対象issue: #758（#376）
- ブランチ: work/1212-fcs-pub

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測（houou/forecast/）の公開の準備をし、プレビューで止まる（#758）
Chat-Ref: CHAT-1212-FCS-14
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1212-fcs-pub を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
昇降級予測 houou/forecast/ を年内に公開するため、docs/new-page-checklist.md の「段2 公開する」の変更を作業ブランチで作り、プレビューで止まる。マージ（＝公開）は平野さんがプレビューを見てから決める。あわせて CHAT-1211-FCS-12 のレビューの任意の指摘2点を直し、2026-12-12 の決定を docs/decisions に記録する。

### 決定（2026-12-12、平野さん）
- 昇降級予測は年内（2026-12-31 まで）に公開する（第43期後期の最終節の前に見たいため）。公開は、#376 に残る取り込みの確かめ（`import-houou-ampai.yml` の cloudflare での初回の手動実行）を待たない
- navbar の「鳳凰戦」のメニューでは「順位変動」のすぐ下に置く
- houou/ のトップのメニューのカードに、4枚目として昇降級予測を足す
- CHAT-1211-FCS-12 のレビューの任意の指摘2点（そのログの `## 報告` の「判断が必要なこと」の「レビューの任意の指摘」の行）を、公開の前に両方直す
- #758 のラベルは今のまま（「分野: UI/UX」「対象: houou_leagues」）にし、昇降級予測だけのラベルは作らない（CHAT-1212-FCS-13 の判断待ちへの答え）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 指摘2「見出しが 13px になり、値の短い列では名前の列が数 px 広がる」の直しは、名前の列の幅を CHAT-1211-FCS-11 のマージ前（見出しが 16px のころ）の幅に戻すことを目指す。見出しの 13px（FCS-12 の決定）は変えない。幅の測り方と戻し方は Code が選び、前後の幅を 360px と 1280px で表にする
- チャット側の判断: 指摘1「古いコメント」は、今の規則に合う文に直すか消す
- カードの名前・説明文・並び（4枚目の位置）は、既存の3枚と同じ形で Code が仮置きにする（仮置きは報告に書く。平野さんが判断する）。トップのカードの並びが 3枚から4枚になったときの見え方を 360px・375px・1280px・1920×1080 で確かめる
- 公開前の Search Console の数字は残さなくてよい（チャット側の判断。新しいページで公開前の流入が無いため）
- 本番のマージの後の確かめ（段2「公開後の確かめ」）は、この指示では行わない。マージの指示で行う
- 公開と直しを1本にしている。直しのレビューで要修正が出たら、その直しだけ取り消して公開の側を進める（下の止まる条件）

## 手順
1. #758 と #376 の状態（ともに Open）を確かめ、#758 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、navbar.js・`sitemap*.xml`・`llms.txt`・`scripts/generate_houou_pages.py`・`style.css` の houou/ の節・`assets/houou_forecast.js` を変えている未マージの work/ を確かめる。段2「着手前」の `regenerate-page.yml` の check を、作業ブランチの ref・houou/ のページを対象に手動実行し、生成が止まらないことを確かめる
2. docs/new-page-checklist.md の「段2」の「変更」の項目を、上の決定に沿って作る（noindex を外す・「公開していない」と書いた記述の直し・navbar・サイトマップ・`llms.txt`・title など・houou/ のトップの4枚目のカード・docs の「未公開」の記述）。あわせて任意の指摘2点を直し、直しのレビューを1回入れる
3. 作業ブランチのプレビュー（ブランチ名の別名 URL）で、昇降級予測・houou/ のトップ・順位変動・navbar の「鳳凰戦」のメニューを 360px・1280px（トップは 375px・1920×1080 も）で確かめ、docs/decisions/houou.md にこの指示の決定の節を足して、判断待ちで止まる。平野さんが iPhone の実機で見るページと操作（navbar から開く・トップのカードから開く）を報告に書く

## 止まる条件
- #758 か #376 が Open でない、または他のセッションの着手中のコメントがある
- 手順1の `regenerate-page.yml` の check が失敗した（原因をログに書いて止まる）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
- 生成物の差分に、上の決定と指摘2点の直しとシートの変化で説明できない行が出た（想定外の行は全部ログに書く）。昇降級予測と houou/ のトップのほかのページの見た目が変わった
- 直しのレビューが要修正: その直しだけ取り消して公開の側を進める（取り消した直しと理由を報告に書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- docs/decisions/houou.md の追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら置き換え・拡張してよい）
- 公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（仮置き・指摘2の前後の幅の表・プレビューで確かめたページを書く）
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-FCS-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章ゲート: 「指示」欄の末尾が指示文の最後の行と一致
- 同じ Chat-Ref のコミット: なし。`FCS` は続きの系列
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: `git fetch --prune origin` の後、ローカル・リモートとも `work/1212-fcs-pub` が無いので `git checkout -b work/1212-fcs-pub origin/cloudflare`。ログを先に push（e8dc7ad3c4）
- #758・#376: どちらも open。最後のコメントは自分（FCS-13）で、他のセッションの着手中のコメントは無い。#758 に着手中のコメント（7641367844）
- 未マージの work/ ブランチ（navbar.js・`sitemap*.xml`・`llms.txt`・`scripts/generate_houou_pages.py`・`style.css`・`assets/houou_forecast.js`・`houou/index.html`）: work/1204-prp-nenpyo が `style.css` を変えている（+47 行、プロのページの節）だけで、予測の節とは別の箇所（止まらない）
- 段2「着手前」の check: `regenerate-page.yml` を作業ブランチの ref・`target_page=houou_pages`・`check=true` で手動実行、run 48913699550 success（生成が止まらない）。起動前の実行中の run は「毎朝の運行」（work/1212-wkp-cycle、ほかのセッション）と前から待ちの「候補の調べもの」だけ（check は書かない）

### 前提との食い違い: navbar の「鳳凰戦」のメニュー

- 決定「navbar の『鳳凰戦』のメニューでは『順位変動』のすぐ下に置く」の前提と実物が違う。navbar（`navbar.js` の `NAV_ITEMS`、≡ のシート）の「鳳凰戦」は子項目の無い1つのリンク（`/houou/`）で、「順位変動」を含むメニューは navbar には無い。プレビューの ≡ の項目（360px・1280px）: 連盟プロ・タイトル戦・鳳凰戦・女流桜花・WRC・WRC-R・最強戦・放送対局・帰り道・プロテスト・Mつく・カレンダー・ログ・辞書・牌効率・成績・成績詳細
- 「順位変動」を含むメニューは houou/ のトップのカード（個人成績・ランキング・順位変動）だけで、決定の「4枚目のカード」はその「順位変動」のすぐ下になる
- CLAUDE.md「Chat-Ref」の「前提と実物が食い違ったら、指示に合わせて手を入れない」に従い、`navbar.js` は変えていない（「鳳凰戦」に子項目を足すと、全ページの navbar の見え方が変わり、止まる条件「ほかのページの見た目が変わった」にも当たる）。ほかの変更はこの食い違いに関わらないので進めた。プレビューでは ≡ →「鳳凰戦」→ トップの4枚目（順位変動のすぐ下）で予測に着く

### 手順2（段2の変更と指摘2点の直し）

#### 指摘1（古いコメント）

- `style.css` の予測の節で、padding だけの規則の上にあった「確率も累計と同じ大きさ(…FCS-11)」を消し、大きさを決める `td.mj-fc-prob` の規則のコメントへ移した（b7907acc69）

#### 指摘2（名前の列の幅）

- 測り方: 3つの版をローカルで配信し（FCS-12 の前 16c79b2fe0〈見出し 16px〉・今の cloudflare〈FCS-12 の版〉・直した版）、Chromium で表の見出しのマスの幅（getBoundingClientRect）を測った。表は 43-2・43-1・42-0・41-2 の全リーグ（組）の第3節（102 表）× 幅 360px・1280px
- 原因: 列の幅は値と見出しの広い方で決まる。見出しが 13px になって、値の短い列（E3 の降級〈値が「-」や「<1%」だけ〉、A1 の「決定戦」の列）では見出しが列の幅を決めなくなり、列が狭く・名前の列が広くなった
- 直し: 見出しの字は 13px のまま、確率の見出しのマスに下限 `min-width: calc(var(--mj-fc-head, 2) * 1rem + 12px)`（見出しの字数 × 16px ＋ 左右の余白 12px。全体が border-box）。字数は `assets/houou_forecast.js` が見出しの文字を入れたときに `--mj-fc-head` に入れる（A1 は「決定戦」の3、ほかは「昇級」の2。降級の見出しは既定の2）。`style.min.css` は別のコミット（a83ec5660f）
- 結果: 102 表のうち、今の版で FCS-12 の前と幅が違ったのは 14 表で、直した版は 102 表すべて FCS-12 の前と同じ幅。違った表の例（列の幅 順位/名前/累計/昇級/降級、px）:

  | 表 | 幅 | FCS-12 の前（見出し 16px） | 今（FCS-12） | 直した後 |
  |---|---|---|---|---|
  | 43-2 E3 1組 第3節 | 360 | 32/135/64/53/44 | 32/141/64/53/38 | 32/135/64/53/44 |
  | 43-2 E3 1組 第3節 | 1280 | 32/175/64/53/44 | 32/181/64/53/38 | 32/175/64/53/44 |
  | 43-1 E3 1組 第3節 | 360 | 32/144/64/44/44 | 32/150/64/44/38 | 32/144/64/44/44 |
  | 43-1 E3 1組 第3節 | 1280 | 32/184/64/44/44 | 32/190/64/44/38 | 32/184/64/44/44 |
  | 42 A1 第3節 | 360 | 32/129/63/60/44 | 32/138/63/51/44 | 32/129/63/60/44 |
  | 42 A1 第3節 | 1280 | 32/169/63/60/44 | 32/178/63/51/44 | 32/169/63/60/44 |
  | 42 A1 第10節 | 360 | 32/128/64/60/44 | 32/137/64/51/44 | 32/128/64/60/44 |
  | 42 A1 第10節 | 1280 | 32/168/64/60/44 | 32/177/64/51/44 | 32/168/64/60/44 |
  | 43-2 C2 第4節 | 360 | 32/134/64/44/53 | 32/134/64/44/53 | 32/134/64/44/53 |
  | 43-2 C2 第4節 | 1280 | 32/174/64/44/53 | 32/174/64/44/53 | 32/174/64/44/53 |

  ほかに違ったのは 43-2 E3 2組・43-1 E3 2組・41-2 E3 1組・2組（どれも降級の列 44 → 38 → 44）

#### 公開（段2「変更」）

- noindex を外した: `render_forecast` の `noindex=True` を外した（823849d1d4）。生成スクリプトの節の見出しのコメント・docstring の「未公開」を直した
- houou/ のトップの4枚目のカード: `menu()` で鳳凰戦だけ「順位変動」のすぐ下に `("forecast/", "昇降級予測", "リーグごとの昇級・降級の確率")`（女流桜花・WRC・WRC-R のトップは3枚のまま。テストで確かめる）
- サイトマップ: `sitemap-pages.xml` の `houou/race/` の次に `https://ryoei.pro/houou/forecast/` を足した。lastmod は `scripts/update_sitemap_lastmod.py --from-git` が変えず、再生成のワークフローが 2026-12-12 に書いた。`xml.etree.ElementTree` で parse した
- `llms.txt`: 鳳凰戦の入口の行の「メニュー」に昇降級予測を足し、順位変動の次に昇降級予測の行を足した（aa0812ee36）
- docs: `docs/notes/static-generation.md`「ページの一覧」の予測の説明（noindex・メニュー未掲載 → 公開）、`docs/notes/houou-race.md` の「未公開」、`docs/notes/houou-top.md` のトップのカードの数（3枚 → 4枚）（a8f1d39f55）。`docs/handover.md` には予測の「未公開」の記述は無かった
- navbar: 上の「前提との食い違い」のとおり変えていない
- title・description・h1・og: 予測のページは「昇降級予測 | 鳳凰戦 | 日本プロ麻雀連盟 | ryoei.pro」・og:image は鳳凰戦の画像・canonical は出さない（`?term=` などで中身が変わるため。個人成績と同じ）で、変えていない。houou/ のトップの説明文（「…ランキング・リーグ推移・順位変動をまとめています。」）にも昇降級予測は足していない（仮置き73）
- テスト: 未公開を確かめていた2本（noindex がある・どこにも載っていない）を、公開の形（noindex が無い・`llms.txt` とサイトマップに URL・トップにカード）に置き換え、`test_houou_pages.py` に鳳凰戦は4枚目が予測・女流桜花には無いことを足した（ba99ae3628）。前の版では `llms.txt`・サイトマップ・トップのカードが無く落ちる形
- `python3 -m unittest discover -s scripts/tests`: OK（skipped=1）
- 取り込み: cloudflare（CHAT-1212-TOP-71・WKP-61 など）を取り込んだ（衝突なし）

#### 生成（作業ブランチの ref の `regenerate-page.yml`、`target_page=houou_pages`）

- run 48915227536 success（起動前の実行中の run は前から待ちの「候補の調べもの」だけ）。生成のコミット 8b128bd65a の差分の行（すべて）:
  - `houou/forecast/index.html`: `-<meta name="robots" content="noindex">`
  - `houou/index.html`: `+` 4枚目のカード（`<a class="mj-houou-card" href="forecast/">…昇降級予測…リーグごとの昇級・降級の確率…`）
  - `sitemap-pages.xml`: lastmod 2行（houou/ と houou/forecast/ が 2026-12-11 → 2026-12-12）
- 決定と指摘の直しで説明できない行は無い。昇降級予測と houou/ のトップのほかのページの生成物は変わっていない

#### 公開対象の検査（check）

- `check-assets.yml` は手動実行だけになっていた（1bafd12177、CHAT-1212-WKP-60）。作業ブランチの ref で手動実行: run 48915424610 success（HEAD 8b128bd65a）
- Workers Builds（8b128bd65a）: success

### 手順3（プレビュー）

ブランチ名の別名 URL のプレビュー（Playwright、UA に mj-internal、ライトとダーク）:

- houou/ のトップ（360×800・375×812・1280×900・1920×1080）: カードが 個人成績・ランキング・順位変動・昇降級予測 の4枚で、予測は順位変動のすぐ下。カードの幅 328（360）・343（375）・368（1280・1920）px、高さ 64〜65px で4枚とも同じ形。横のはみ出しなし。ページのエラー 0。robots の meta なし
- トップのカードから昇降級予測（360・1280）: `/houou/forecast/` が開き、robots の meta なし、canonical なし、title「昇降級予測 | 鳳凰戦 | 日本プロ麻雀連盟 | ryoei.pro」。見出しは5つとも 13px、列の幅 32/134/64/44/53（360）・32/174/64/44/53（1280）。横のはみ出しなし
- 順位変動 `/houou/race/`（360・1280）: 行 16、はみ出しなし、エラー 0（見た目は変えていない）
- navbar の ≡（360・1280）: 項目は上の「前提との食い違い」のとおりで、「鳳凰戦」を押すと houou/ のトップ（カード4枚）が開く

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b4ebe8f8）: https://github.com/retroeater/mj-logs/tree/main/guide/b4ebe8f8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b4ebe8f8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b0723ef8.md

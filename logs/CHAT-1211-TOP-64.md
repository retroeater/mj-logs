# CHAT-1211-TOP-64

- 着手日時: 2026-12-10
- 対象issue: #734
- ブランチ: work/1211-top-2
- 着手時HEAD: b8085a85cb

## 指示

【Claude作成】Claude Code 向け指示：古いナビ向けの規則とコード（style.css・JS・生成スクリプト・data-search の属性）を片付ける（見た目は変えない。古いナビの片付けの②）
Chat-Ref: CHAT-1211-TOP-64
マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たせばマージせず止まる
貼る時機: いつでも（CHAT-1211-TOP-63 は cloudflare へマージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-top-2 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1211-top-2 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1211-TOP-63（①）で navbar.js は古いナビを書かなくなった。残った古いナビ向けの規則とコード（`style.css`・JS・生成スクリプト・手書きの HTML・ページの `data-search="off"` の属性・文書の記述）を片付ける。見た目は変えない。

### 決定（2026-12-11、平野さん）
- 古いナビの片付けは2本に分け、この指示は②（`style.css`・JS・生成スクリプトに残った古いナビ向けの規則とコードを消す）。docs/decisions/top.md の CHAT-1211-TOP-63 の節（要確認）
- 使われなくなった `data-search="off"` の属性は、全ページから消す（生成スクリプトと手書きの HTML から外し、全ページを再生成する。属性を残してコードとコメントだけ片付ける案は採らない）
- この指示は、下の「止まる条件」をすべて満たさなければ、プレビューを見ずに cloudflare へマージしてよい（マージの可否を単独で聞いた答え。条件: テストが通る／代表ページの撮り比べがノイズだけ／全ページの再生成の差分が属性を外すことと毎朝の再生成で入る分だけ／style.css から消すのは古いナビ向けの規則だけで、迷う規則は消さずにログに挙げる／範囲の外を変える必要が出たら止まる）

### 前提（チャット側。平野さんの決定ではない）
- CHAT-1211-TOP-63 のログの `## 報告` と、#734 の最新のコメント（①の完了と「②で一緒に見る記述」）を読む。チャット側が 2026-12-11 に origin/cloudflare で見た形（要確認）:
  - `id="searchBoxes"` を持つ HTML は0件。`data-search="off"` を持つ HTML は 3,794 件（navbar.js を読む全 HTML）
  - `nav.navbar` を頼るコード: `table.js`（`--navbar-height` の実測と `#searchBoxes` の高さ）・`video_wayhome.js`・`wayhome_episodes.js`・`assets/live.js`・`assets/saikyo.js`（`watchHeight('nav.navbar', '--mj-nav-h')`）
  - `#searchBoxes`・`data-search` に触れる生成スクリプトとコメント: `scripts/lib/page.py`（`has_search_boxes` と `data-search` の付与）・`scripts/lib/wayhome.py`・`scripts/generate_resource_efficiency.py`・`scripts/generate_video_wayhome.py`、`video_wayhome.js`・`wayhome_episodes.js` のコメント
  - `style.css` の古いナビ関係: `.navbar .nav-link`・`.dropdown-item`・`.navbar-brand`・`.navbar-toggler`・ドロップダウン・`.navbar:has(> a.btn[data-bs-toggle="collapse"])`・`#searchBoxes`・`--bs-navbar-*`、`body.mj-table-page nav.navbar` の固定と `.navbar-collapse.show`。SRV が Bootstrap から移した `.navbar`・`.navbar-expand-lg` の塊（出どころのコメント付き）もある
  - 帯の `<nav>` は `navbar`・`navbar-expand-lg`・`mj-nav-new`・`mj-nav-band` のクラスを持つ（①で残した）
  - #734 の「②で一緒に見る記述」: CLAUDE.md「構成」の「ページ末尾で navbar.js を読み込んで」（実際は `<body>` 直下で読む。①より前からの食い違い）、CLAUDE.md「構成」の `data-search="off"`〈#163〉の参照、docs/notes/perf-baseline.md の「navbar.js が document.write で古いナビを書く」
- 未マージの work/ との重なり（チャット側が 2026-12-11 に見た結果。後で増えた分は手順1で確かめる）: `style.css` を変えている未マージのブランチは work/1210-fcs（昇降級予測の規則の追加。ナビの行には触れていない）と work/1204-prp-nenpyo。ほかの対象ファイルを変えているブランチは無かった
- チャット側の判断:
  - 帯の `<nav>` の `navbar`・`navbar-expand-lg` のクラスは、外して、それを頼るセレクタ（CSS の `.navbar.mj-nav-band`・JS の `nav.navbar` など）を `.mj-nav-band` などに替えてよい。SRV が移した `.navbar`・`.navbar-expand-lg` の規則のうち帯が使っている性質は、帯の規則へ移す。見た目を変えずに外せないときは、クラスと規則を残してよい（理由をログに書く）
  - `table.js` の `--navbar-height` の実測は、帯の高さとして要るなら残し、`#searchBoxes` の部分だけ消す（`--navbar-height` を使う規則が残るかを実物で確かめる）
  - CLAUDE.md「構成」の2か所は、今の実物に合わせて直す（規則は足さない・変えない。ガイド4文書の直し方は `.claude/rules/guide-docs.md` に従う）。docs/notes/static-generation.md「navbar.js と検索欄」など docs/notes/ の `#searchBoxes`・`data-search` の記述も今の形に直す
  - docs/notes/perf-baseline.md は日付つきの計測の記録なので、記録の文は書き換えず、該当の行の近くに「2026-12-11 に解消（CHAT-1211-TOP-63・64）」の旨を1行添える
  - SRV が `style.css` の Bootstrap 由来の塊に入れた `/*!` の著作権と MIT の行は、塊が残る限り消さない

## 手順
1. 上の「前提」を実物で確かめ、食い違えば止まる（件数は数え直して書く）。`git branch -r --no-merged origin/cloudflare` で、対象のファイルの同じ箇所を変えている未マージの work/ が無いことを確かめる。`style.css` で消す候補の規則を全件、表（規則・行・消す理由〈古いナビの要素にしか当たらない／`#searchBoxes` に当たる／等〉・消す/残す）にしてログに書く。帯のナビ・≡ のメニュー・AI 検索の欄・表のページに当たりうる規則は、迷えば「残す」にする。変える前の撮り比べの材料も、ここで取る（①と同じ代表26ページ・同じ撮り方）
2. 片付ける: `style.css` の古いナビ向けの規則、`table.js` ほかの JS の古いナビ・`#searchBoxes` 向けのコード、生成スクリプトの `has_search_boxes`・`data-search` の付与とそのコメント、手書きの HTML の `data-search="off"`、上の文書の記述。テストを新しい形に合わせて直す（足したテスト・直したテストは、確かめる対象を外すと落ちることを確かめる。属性が全ページから消えたことを確かめるテストを1本足す）。共有の関数を変えるので、CLAUDE.md「判断・作業の原則」のとおり全ページを再生成して差分を確かめる（手順は docs/notes/github-actions.md「ワークフローを手動実行するとき」、docs/notes/static-generation.md「生成スクリプトの構成」。SRV-22〜25 で全ページを再生成したときの手順に倣う）
3. 確かめる:
   (a) `python3 -m unittest discover -s scripts/tests` がすべて通る
   (b) ①と同じ代表26ページを、明暗×390px・1280px（画面と全体）、390px の ≡ を開いた画面と AI 検索の欄を開いた画面で、前後を撮り比べる。表のページ（`mj-table-page`）は、下へスクロールしたときの見出しの固定位置も比べる。差は同じコードを2回撮った差（ノイズ）と同じか、それより小さいだけなら可。あわせて `window.mjNavItems` が前後で一致する
   (c) 全ページの再生成の差分が、`<body>` の ` data-search="off"` を外すことだけ。ほかの行が変わったファイルがあれば、その変化がその日の毎朝の再生成（cloudflare の `chore: regenerate ...` のコミット）で入る分と同じかを確かめ、同じでないものを全件ログに書く
   (d) `git diff origin/cloudflare...HEAD --stat` の変更が、`style.css`・navbar.js・`table.js`・`video_wayhome.js`・`wayhome_episodes.js`・`assets/live.js`・`assets/saikyo.js`・scripts/（生成スクリプトと tests）・生成物と手書きの HTML・CLAUDE.md・docs/notes/・docs/decisions/・docs/logs/ だけ
   (e) 差分（生成物を除く）を新しい文脈のサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 消した規則が帯・≡ のメニュー・AI 検索の欄・表のページに当たっていなかったか、`--navbar-height`・`--mj-nav-h` の実測が今も合うか、属性の消し漏れ、CLAUDE.md の直しが規則を変えていないこと、テストが確かめる対象を外すと落ちること）。要修正が出たら直さずに止まる
   すべて満たしたら、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後、#734 に②の結果（消した規則の数と、迷って残した規則の一覧）をコメントする

## 止まる条件
- 「前提」の形が実物と食い違う（件数の多少のずれは止まらずログに書く。`id="searchBoxes"` を持つ HTML が0件でなければ止まる）
- 3 の (a)〜(e) のどれかを満たさない（(b) で差がノイズを超えたら、差の出たページ・幅・明暗・範囲を書いて止まる。(c) で毎朝の再生成で説明できない変化があれば止まる）
- ワークフロー・Worker・`_headers`・`_redirects` など、3 の (d) の範囲の外を変える必要が出た（マージせずに止まる）
- 未マージの work/ ブランチが、対象のファイルの同じ規則・関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- #734 に、ほかの系列の着手中のコメントが解除されずに残っている
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突〈生成物を含む作業ブランチの取り込み〉はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-TOP-64.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b8085a85）: https://github.com/retroeater/mj-logs/tree/main/guide/b8085a85

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8085a85/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b8085a85.md

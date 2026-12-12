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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 35d52ba7）: https://github.com/retroeater/mj-logs/tree/main/guide/35d52ba7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/35d52ba7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/295ab2e5.md

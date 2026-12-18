# CHAT-1218-EKS-09

- 着手日時: 2026-12-18
- 対象issue: #780
- ブランチ: work/1218-eks
- 着手時HEAD: a5ecf70f24

## 指示

【Claude作成】Claude Code 向け指示：読み込みのときのレイアウトのずれ（#780。houou/forecast/・houou/race/・トップ）を直し、プレビューで止まる
Chat-Ref: CHAT-1218-EKS-09
マージ: 判断待ちで止まる
貼る時機: CHAT-1218-EKS-08 のマージの後（済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-eks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
読み込みのときのレイアウトのずれ（#780）を直す。houou/forecast/・houou/race/・トップ（index.html）で、後から描く面が下の中身を押し下げる。直した後の見え方（読み込みが済んだ後の配置）は変えない。

### 決定（2026-12-18、平野さん）
- 起票した5件（#779〜#783）はすべて直す。指示3本を1本ずつ順に出す。この指示は2本目（#780）
- この指示は、マージを事前に承認しない。Code が実装してプレビューで止まり、チャット側がプレビューを見てからマージの可否を伺う（1本目は、チャット側が書いた合否の条件が実物に合わず、実装の前に4回止まったため）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 1本目の反省から、この指示には「あるべき数値」の合否の条件を書かない。直す前の値を Code が測り、直した後の値と並べて報告する。目安は、CLS（`hadRecentInput` が偽のもの）が3ページとも 390px・1280px で直す前より小さく、0.1 以下（web.dev の「良好」の境）。届かないページがあっても止まらず、届かない理由と残るずれの元を報告に書く
- チャット側の判断: 直し方は docs/notes/design.md「3. 文字・寸法」の「後から描く面」（高さを先に取るか、本文の上に重ねて出す）に従う。どちらにするかは面ごとに Code が今の作りに合う方を選び、選んだ理由を報告に書く。高さを先に取る形では、中身の行数がデータで変わる面（リーグの人数・節の数など）の高さの決め方（生成のときに焼く・最小の高さだけ取る 等）と、その面が取りうる最小と最大のデータでのずれも測る
- #780 の本文の値（EKS-01 の計測。手元のサーバと Chromium）: houou/forecast/ 390px 0.4474（動いた要素 `div.mj-lead`）・1280px 0.0948（`table#fcTable.mj-fc-table`）、houou/race/ 390px 0.1252・1280px 0.0248（`p.mj-lead`）、index.html 390px 0.1765・1280px 0.0368（`nav.mj-houou-menu`）。トップの元は未特定（`top/updates.json` を止めても残る）
- 計測の条件は EKS-01 と同じ（手元のサーバと Playwright の Chromium、390px・1280px、キャッシュなし、回線を絞る。測り方は docs/logs/CHAT-1217-EKS-01.md の `## 経過`）。同じ条件で直す前を測り直し、#780 の値と大きく違えば、違いを書いたうえで測り直した値を比べる相手にする
- チャット側が実物（cloudflare の a5ecf70、2026-12-18 11時台）で見たこと: #780 は open、コメントは 0 件。ほかは見ていない（手順1で Code が確かめる）
- 実機（iPhone の Safari）は Code では確かめられない。平野さんに見てもらうページを報告に書く

## 手順
1. **確かめて、直す前を測る。** #780 の本文とコメント（他のセッションの着手中のコメントが無いか）、`git branch -r --no-merged origin/cloudflare` の各ブランチと変えるファイルの重なりを確かめ、#780 に着手中のコメントを書く。3ページの読み込みの layout-shift を、動いた要素・量・時刻ごとに全件測る（390px・1280px、3回ずつ）。トップは、ずれの元を要素の差分（読み込みの途中と後で、どの要素の高さ・位置がいつ変わるか）で特定する。直した後の見え方を比べる相手として、読み込みが済んだ後の主な部品の矩形も取る。
2. **直す。** 3ページそれぞれ、後から描く面が下を押し下げない形にする。読み込みが済んだ後の配置は直す前と同じにする（変える必要が出たら、変えずに止まる）。JS が動かない・JSON が読めないときに、取った高さだけが空いて残らないこと（今のその場合の見え方を先に確かめ、同じか、より崩れない形にする）。検査を足す（CLAUDE.md「コード規約」の検査の決まり。直す前のコードで落ちることを確かめる）。トップの元が、この3ページのほかの共通の部品（共通ナビなど）にあると分かったら、直す範囲と影響するページを書いて、直す前に止まる。
3. **測って、プレビューで止まる。** 生成物が変わるなら対象のページを再生成し（セッションに Sheets の鍵は無い。docs/notes/github-actions.md「ワークフローを手動実行するとき」）、手順1と同じ条件で直した後を測る。CLAUDE.md「判断・作業の原則」のとおり新しい文脈のサブエージェントに差分をレビューさせる。作業ブランチを push し、Workers Builds のプレビューができたことを確かめ（docs/notes/cloudflare.md「work/ ブランチのプレビュー」）、マージせずに「判断待ち」で止まる。結果を #780 にコメントで書く（本文・状態・ラベルは変えない）。

## 止まる条件
- 同じ Chat-Ref のコミットがある、#780 が closed、他のセッションの着手中のコメントがある
- 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。計測値の違いは「前提」に書いたとおり止まらない）
- 未マージの work/ ブランチが、この指示で変える規則・関数の同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。3ページのうち一部だけが重なるときは、重なるページを外して進め、外したものと理由を報告に書く）
- 読み込みが済んだ後の配置を変えないと直せない、3ページのほかのページの見た目や振る舞いが変わる、新しい依存が要る
- テスト（`python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js`）が通らないまま、またはレビューの要修正が残ったまま（その場合はプレビューで止まるときの報告に、通らないもの・残ったものを全部書く）
- 生成物の差分に、3ページのほかの種類の差分が出た（種類と件数を全部書いて止まる。シートの変化だけだと確かめられた分は、成果物と別のコミットにして進めてよい）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。3ページ×2幅の、直す前と後の CLS・動いた要素・量を並べた表、面ごとに選んだ直し方と理由、トップの元、JS・JSON が無いときの見え方、読み込みが済んだ後の矩形の差、平野さんに実機（iPhone の Safari）で見てもらうページ（本番の URL。マージの後に見る）を書く
- マージは冒頭の「マージ:」の行のとおり（マージしない。作業ブランチの push まで）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-EKS-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 同じ Chat-Ref のコミット・ログ: 0件。#780: open、着手中のコメント無し → 着手中を書いた（issuecomment-7828285558）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠け: 無し
- 未マージの `work/` との重なり（generate_houou_pages.py・generate_top_page.py・scripts/lib/houou_race.py・assets/houou_forecast.js・league_race.js・top.js・navbar.js・style.css ほか）: work/1204-prp-nenpyo と work/1215-prp が style.css を変えている（houou の規則 5506行目付近・`.mj-pro-ics-prompt` 4755行目付近）だけ。直す箇所と照らし合わせる

### 直す前の計測（a5ecf70f24、ローカルの http.server）
条件: 390px（844、isMobile・hasTouch）と 1280px（900）。CDP でキャッシュ無効・latency 150ms・下り 1.6Mbps・上り 750Kbps・CPU 4倍遅く。cloudflareinsights だけ止める。load の5秒後まで layout-shift を足す。hadRecentInput 真はすべて 0。

| ページ | 幅 | CLS（3回） | 主なずれ |
|---|---|---|---|
| forecast | 390 | 0.4544・0.4544・0.4544 | 約2600ms 0.4474: table#fcTable が 29→584px に伸び、下の説明文（div.mj-fc-about）が押し出される。約1772ms 0.0069: p#fcStatus「読み込み中…」（20px＋余白）が出て表の見出し・説明が 27〜28px 下がる |
| forecast | 1280 | 0.0961・0.0961・0.0948 | 同じ型 |
| race | 390 | 0.1252・0.1252・0.1252 | 約2528ms 0.1213: #raceNodes 14→50px、#racePlaySlot 0→44px、#raceTable 0→544px（その後 transition で 612px）。p.mj-lead が y 190→770。以後 transition の小さいずれ（0.0011 など） |
| race | 1280 | 0.0248・0.0248・0.0248 | 同じ型 |
| トップ | 390 | 0.1716・0.1752・0.1716 | 約3000ms 0.17（下記） |
| トップ | 1280 | 0.0358・0.0366・0.0358 | 同じ型 |

- トップの元は共通ナビではなく assets/top.js 自身。約3083ms に、h2#top_favorites（お気に入り0人の案内の見出し、+52px）と、各面の「もっと見る」ボタン（約44〜45px）を表示する。道場部 194→241、誕生日 83→127、本 263→310、番組 312→359、記事 306→353（各 nav の高さ）。`index.html` の「もっと見る」5つは `hidden` で焼かれ、JS が件数・日付から外す
- 読み込み後の表: forecast「第43期後期 B1」18行・行 34px・表 640.5px、race「第43期前期 B1」16行＋帯2本・行 34px・表 612px（両幅同じ）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a5ecf70f）: https://github.com/retroeater/mj-logs/tree/main/guide/a5ecf70f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c30ee263.md

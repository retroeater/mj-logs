# CHAT-1224-MBF-06

- 着手日時: 2026-12-24
- 対象issue: #734（着手中コメントの確かめだけ）
- ブランチ: work/1224-mbf
- 着手時HEAD: 98e67409d4

## 指示

【Claude作成】Claude Code 向け指示：「戻る」で開いたシートだけを閉じる直しを、ほかの6種類のシートへ広げる（閲覧数の上乗せと、≡ のメニューとの重なりも直す）

Chat-Ref: CHAT-1224-MBF-06

マージ: 判断待ちで止まる

貼る時機: いつでも（前提の CHAT-1224-MBF-05 と CHAT-1224-SRV-98 はマージ済み）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-mbf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-mbf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-mbf を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
連盟プロのトップの絞り込みで本番に入れた「戻る」の動き（CHAT-1223-MBF-02・CHAT-1224-MBF-05）を、同じ直し方で済むほかのシートにも入れ、ページごとに「戻る」の動きが違う状態をなくす。

### 決定（2026-12-24、平野さん）
- 広げる範囲は案A: 放送対局（`/live/`）、タイトル戦（`/title/`）、順位変動（`/houou/race/` ほか）、昇降級予測（`/houou/forecast/`）、カレンダーの追加（`/calendar/`・`/start/`）、選手の個別ページのカレンダー、の6種類。≡ のメニューと最強戦の年度（`/saikyo/<年度>/`）には入れない（この6種類の結果を見て別に決める）
- 次の2つも一緒に直す（チャット側が、広げる範囲によらず一緒に直すと伝えたうえで、案A の答えをもらった）: アクセス解析の計測タグに `"spa": false` を足す／シートと ≡ のメニューが重なって開くのを直す
- 前の決定（docs/decisions/site-review.md「2026-12-23（CHAT-1223-MBF-02、…）」）: まず連盟プロで試し、実機で問題がなければほかのシートへ広げる

### 前提（チャット側。平野さんの決定ではない）
- 直し方の表は docs/logs/CHAT-1223-MBF-02.md「広げる先の候補」。その後 CHAT-1224-SRV-98 で、live・title・league_race・houou_forecast・calendar・saikyo の開閉は `assets/parts.js` の `sheetToggle()` の1つになった。`assets/pro.js` だけが自前の `sheetToggle()` と `sheetHistory()` を持つ
- チャット側の判断: 使う所が増えるので、`sheetHistory()` は写さずに `assets/parts.js` の1つにまとめ、pro.js の自前の `sheetToggle()` も部品へ寄せる（SRV-98 は、未マージのブランチと重なるために残していた）。「戻る」の動きは入れるページだけが選ぶ形にし、saikyo は今のままにする
- チャット側が cloudflare のコードを読んで見つけた、履歴を書き換える所（これで全部とは限らない）
  - `assets/live.js`: 絞り込みの `replaceState(null, …)` のほかに、離れるときに `history.state` へ一覧の位置（`liveY`・`liveQuery`）を書き、戻ったときに読む。印と位置のどちらも消さないこと
  - `assets/title.js`・`assets/houou_forecast.js`: 絞り込み・選択の `replaceState(null, …)`
  - `start/start.js`: ステップを `replaceState(history.state, …)` で書く。ステップの「戻る」は今のままの決定なので、シートだけに効かせる
- Cloudflare Web Analytics は、標準の設定で `pushState` と popstate をページの切り替えとして計測する。止めるには計測タグの `data-cf-beacon` に `"spa": false` を足す（公式文書 https://developers.cloudflare.com/web-analytics/get-started/web-analytics-spa/ ）。今の本番の `/pro/` も対象になっている見込み。計測タグは `scripts/lib/page.py` の1か所と、手書きのページにある（どのファイルかは実物で確かめる）
- 生成のページの計測タグは、マージ後の自動の再生成（`scripts/lib/` の変更で `regenerate-page.yml` が動く）で全ページに入る見込み。作業ブランチに全ページの生成物を入れると、判断待ちの間に古くなるので入れない
- 見た目は変えない

## 手順
1. `sheetHistory()` を `assets/parts.js` に移し、`/pro/` のトップの動きが変わらないことを確かめる。シートを開く → 「戻る」→ ≡ を開く → 「進む」で、シートとメニューが重ならないようにする（直し方は任せる。まず直す前の版で再現させる）
2. 6種類のシートに「戻る」の動きを入れる。検査を、シートの種類ごとの違い（URL を書くか・`history.state` を別の用に使うか）が落ちる形で足し、圧縮版を作り直す。計測タグに `"spa": false` を足す（`scripts/lib/page.py` と手書きのページ。タグが1つでも古い形なら落ちる検査を足す。生成物を見る検査なら、マージ後の再生成の前に落ちない形にする）
3. CHAT-1223-MBF-02 の動きの表を、6種類のシートと `/pro/` のトップで、Chromium（360px）と WebKit（390px）で直す前と後に流す。加えて次を確かめる
   - `/live/` で下へ送って番組・対局のページへ移り、戻ると、同じ位置に戻る（シートを開閉した後と、していないとき）
   - `/start/` のステップの移動と「戻る」が今までと同じ
   - `/saikyo/<年度>/` のシートと ≡ のメニューの「開く → 戻る」が今までと同じ
   - 選んだ絞り込み・検索欄の語・★ が「戻る」の後も残り、再読み込みでも同じ

## 止まる条件
- #734 に、`assets/parts.js` か上の6種類のシートを変えている他セッションの着手中コメントがある（終わった指示のものは除く）
- 6種類のうち、同じ直し方で済まないものがある: そのシートだけ外して残りを進め、理由を報告に書く
- 見た目が変わる、または「戻る」とシートの開閉のほかの動きが変わる
- 差分が、上の JS と圧縮版・`scripts/lib/page.py` と手書きのページの計測タグの行・検査・docs の外に出る
- 新しい依存・ワークフローの変更・CSP の変更が要る
- 未マージの work/ ブランチが、変えるファイルの同じ関数を変えていて、試しに合わせると（`git merge-tree`）衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。重なるシートだけ外して進めてよい〈外したものと理由を報告に書く〉）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。次を入れる
  - シートごとの前後の動きの表と、外したものがあればその理由
  - マージ後に自動の再生成で変わる見込みの範囲（計測タグの行が全ページに出ること）
  - 「判断が必要なこと」はマージの可否だけにする。平野さんが iPhone の Safari のプレビューで試す操作を、開くページを2つまでに絞り、直す前に崩れが出る操作から選んで、操作ごとに「直す前」と「正しいときに見える形」を付けて書く（プレビューの URL は最終報告にだけ書く）
- docs/notes の、今の動きを書いた節（pro-pages.md ほか）を直す
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-MBF-06.md?v=<SHA>、3行目に確認用のプレビューの URL）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4a89d7f9.md

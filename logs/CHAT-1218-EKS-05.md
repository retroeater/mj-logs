# CHAT-1218-EKS-05

- 着手日時: 2026-12-18
- 対象issue: #783、#782
- ブランチ: work/1218-eks
- 着手時HEAD: f34c4edf08

## 指示

【Claude作成】Claude Code 向け指示：番組の見出しの写真が読めないときの崩れ（#783）と、pro/ の表の列の幅が絞り込み・検索で動く件（#782）を直す（EKS-04 の続き。前提を実物に合わせた）
Chat-Ref: CHAT-1218-EKS-05
マージ: 承認済み（チャットで。下の「止まる条件」の合否の条件をすべて満たしたときだけ）
貼る時機: CHAT-1218-EKS-04 の完了または判断待ちの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-eks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1218-EKS-04 は、指示文の前提が実物と2点食い違って着手前に止まった（判断待ち）。その報告の進め方の案 (1) で、同じ直しを行う。
EKS-01・02 の点検で起票した5件のうち、既にある形に合わせるだけで直せる2件を直す。#783: 番組（帰り道・Mつく）の見出しで X の写真が読めないとき、丸い写真が名前から離れる。#782: pro/ の一覧の表の列の幅が中身で決まり、絞り込み・検索のたびに見出しが横に動く。

### 決定（2026-12-18、平野さん）
- 起票した5件（#779〜#783）はすべて直す。指示3本を1本ずつ順に出す。順番は #783・#782（この指示）、#780、#779・#781
- この直しは、下の「止まる条件」の合否の条件をすべて満たしたら、プレビューを見る前にマージしてよい。pro/ の列の幅の好みの直しは、マージの後に本番で見てから別の指示で行う

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: EKS-04 の報告の「進め方の案」の (1) を採る。`video_wayhome.js` と `wayhome_episodes.js` の両方の画像の受け手に、`assets/title.js` と同じ `data-initial` の差し替えと、実行前に失敗した画像の拾い直しを足す（2つのファイルの今の形に合わせ、新しい JS の読み込み・共通の部品は足さない）。差し替えた丸には `aria-hidden` でなく `role="img"` と `aria-label`（今の `alt` の文言）を付けて、リンクの名前を残す。合否の条件は EKS-04 と同じで、A3 だけ「直す前のアクセシブルな名前と同じ」に書き直した（X へのリンクは `alt` の後ろに「（新しいタブで開く）」の読み上げ用の文字を持つため）
- EKS-04 のログ（docs/logs/CHAT-1218-EKS-04.md）の `## 経過` の「食い違ったもの」に、Code が実物で確かめた事実がある。下の「チャット側が実物で見たこと」と食い違うときは、EKS-04 のログの方を正とする
- チャット側の判断（#783）: 直し方は、ほかのページと同じ「名前の頭の1字の丸に差し替える」にする（`assets/title.js` の `handleImageError()` の `data-initial` の形。docs/notes/design.md「1. トーンと方針」の「選手一覧と写真」＝写真が無い・読めないときの代わりの表示を必ず用意する）。写真を消す案は採らない
- チャット側の判断（#782）: 直し方は、列の幅を中身で決めない形（`table-layout: fixed` と列ごとの幅、または同じ効果の形）。列ごとの幅は、今の全件の表示での見え方（390px と 1280px）にできるだけ合わせる。docs/notes/design.md「3. 文字・寸法」の「中身が替わる表の列の幅」（2026-12-18 に足した決まり）
- チャット側が実物（cloudflare の a99fc4d より後の、2026-12-18 02時台の `origin/cloudflare`）で見たこと:
  - 番組の見出しの写真は `scripts/lib/wayhome.py` の `build_player_links_html()` が `<a class="mj-video-player-link"><img class="mj-video-player-photo" alt="…さんの連盟プロのページ／…さんのX" …></a>` の形で出す。リンクの名前は `img` の `alt` だけが持っている。`data-initial`・`data-fallback` は付いていない
  - `assets/title.js` の `handleImageError()` は、`data-initial` のある `img` を `aria-hidden="true"` の `span.is-initial` に置き換える。番組のページにこの形をそのまま当てると、リンクの名前（`alt`）が無くなる（要確認。無くならない形にする）
  - 番組の一覧のページは `video_wayhome.js`、各話のページ（wayhome/<x>・mtsuku/<x>）は `wayhome_episodes.js` を読む（EKS-04 のログから。チャット側は見ていない）
  - pro/ の表は `scripts/generate_pro_pages.py` が `<table class="mj-pro-table">` で出し、`style.css` の `.mj-pro-table` に `table-layout` の指定は無い（既定の auto）。`.mj-pro-table` は `overflow: clip` で、見出しは sticky
  - #782・#783 は open。未マージの work/ ブランチとの重なりは見ていない（手順1で確かめる）
- 計測の条件は EKS-01・02 と同じ（手元のサーバと Playwright の Chromium。写真が読めない状態は画像に 404 を返して作る。字体は docs/notes/design.md「字体の見込み」の幅の広い字体でも測る）。EKS-01・02 のログ（docs/logs/CHAT-1217-EKS-01.md・CHAT-1217-EKS-02.md）の測り方を使ってよい
- 実機（iPhone の Safari）は Code では確かめられない。平野さんに見てもらうページと操作を報告に書く

## 手順
1. **確かめてから直す前の値を取る。** CHAT-1218-EKS-04 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1218-EKS-05` を足す（`## 指示` 欄は変えない）。#782・#783 の本文とコメント（他のセッションの着手中のコメントが無いか）、`git branch -r --no-merged origin/cloudflare` の各ブランチと変えるファイルの重なりを確かめ、両方の issue に着手中のコメントを書く。直す前のコードで、下の合否の条件 A1・B1 が「通らない」こと（今は崩れる・動くこと）と、A2・B2 の比べる相手になる値（写真が読めるときの見出しの部品の矩形、pro/ の全件の表示の列の幅）を測ってログに書く。
2. **#783 を直す。** 番組の見出しの丸い写真が読めないとき、名前の頭の1字の丸に差し替える。スクリプトの実行前に失敗した画像も拾う（`assets/title.js` と同じ。#411 の型）。差し替えた後もリンクの名前（今の `alt` の文言）が読み上げに残り、リンクとして押せる大きさ（44px 以上）が変わらないこと。丸の色・字は、濃色のページ（`.mj-video-page`）のトークンで、design.md「コントラストの基準」を満たす値にする（title/ などの `is-initial` の形に合わせ、新しい見た目を作らない）。検査を1本足す（生成物に `data-initial` が付くこと・JS の差し替えの振る舞い。置き場所は CLAUDE.md「判断・作業の原則」のテストの行）。
3. **#782 を直す。** pro/ の一覧の表の列の幅を、絞り込み・検索・並べ替えで中身が替わっても動かない形にする。0 件・1 件・全件のどれでも同じ幅になること。検査を1本足す（`style.css` の `.mj-pro-table` の指定を確かめる形でよい）。直した後、番組のページと pro/ の一覧を再生成し、下の合否の条件をすべて測り、CLAUDE.md「判断・作業の原則」のとおり新しい文脈のサブエージェントに差分をレビューさせる。結果を #782・#783 にコメントで書く（本文・状態・ラベルは変えない。閉じない。実機の確かめの後に別の指示で閉じる）。

## 止まる条件
合否の条件（1つでも満たさなければ、マージせずに「判断待ち」で止まる。測った値をすべて報告に書く）:
- A1: 写真に 404 を返した状態で、番組の4つの型（帰り道の一覧・各話、Mつくの一覧・各話。型ごとに写真のあるページを2枚以上）の見出しの丸が、名前と同じ行にある（丸の上下の中心と名前の行の上下の中心の差が 4px 以内）。360px・390px、文字の大きさ 100%
- A2: 写真が読めるとき、見出しの部品（名前・丸い写真・リンク）の矩形が、直す前と 0px の差
- A3: 差し替えた後、リンクのアクセシブルな名前が直す前のアクセシブルな名前と同じ（X へのリンクの「（新しいタブで開く）」を含む）で、リンクの矩形が 44×44px 以上
- B1: pro/ の一覧で、検索の確定・入力を消す・絞り込みのシートで値を選ぶ・「すべて」に戻す・並べ替え の各操作の前後で、列の見出し（`th`）の x と幅の変化が 0px。390px・1280px
- B2: 360px・390px・1280px で、pro/ の表が画面の外へはみ出さず、名前（最長の名前を含む行）・リーグのチップ・数字が切れない・重ならない。幅の広い字体でも同じ
- B3: 見出しの sticky と角の丸め（`overflow: clip`）が直す前と同じに働く
- C1: `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` がすべて通る。足した検査は、直す前のコードで落ちることを確かめる
- C2: サブエージェントのレビューで要修正が残らない（往復は docs/notes/self-review.md の上限まで）
- C3: 生成物の差分が、次の種類だけ: 番組のページ（帰り道・Mつく）の見出しの `img` に属性が足される、pro/ の一覧の表まわりのマークアップ（列の幅のための要素・属性）。ほかの種類の差分（シートの変化による無関係なページの変化を含む）が出たら、種類と件数を全部書いて止まる（シートの変化だけだと確かめられた分は、成果物と別のコミットにして進めてよい）

ほかの止まる条件:
- 同じ Chat-Ref のコミットがある、#782・#783 が closed、他のセッションの着手中のコメントがある
- 上の「チャット側が実物で見たこと」と EKS-04 のログの `## 経過` の「食い違ったもの」のどちらとも実物が食い違う（食い違いを書いて止まる）
- 未マージの work/ ブランチが `scripts/lib/wayhome.py` の `build_player_links_html()`、`video_wayhome.js`、`wayhome_episodes.js`、`style.css` の `.mj-video-player-*`・`.mj-pro-table` の規則、`scripts/generate_pro_pages.py` の表を出す関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。#782・#783 のどちらかだけが重なるときは、重なる方を外して進め、外したものと理由を報告に書く）
- 番組のページ・pro/ の一覧のほかの見た目や振る舞いを変える必要が出た、新しい依存が要る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。合否の条件 A1〜C3 の測った値、直す前後の比べ、平野さんに実機（iPhone の Safari）で見てもらうページ（本番の URL）と操作を書く
- マージは冒頭の「マージ:」の行のとおり。マージの後に動く自動の再生成（regenerate-page.yml）で、番組のページと pro/ の一覧のほかにシートの変化の反映が混ざることがある（見込みの範囲。check-run の結果を docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」のとおり確かめて報告に書く）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-EKS-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0.（指示欄の末尾）: このログの `## 指示` の最後の行は指示文の最後の行と一致
- 起動時の CLAUDE.md: origin/cloudflare（f34c4edf08）と同じ
- 同じ Chat-Ref のコミット・ログ: 0 件
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。貼る時機「CHAT-1218-EKS-04 の完了または判断待ちの後」は満たす（EKS-04 は判断待ち）
- 「マージ:」の行は EKS-04 と同じ形で、「承認済み（条件つき）」の形ではないと読んだ
- 続きの指示の本数: EKS-04 → EKS-05 の2本目（EKS-04 は新しい指示）。数える対象の4本目以降に当たらない
- issue の state: #782・#783 とも open、コメント 0 件（他のセッションの着手中は無い）
- 「チャット側が実物で見たこと」と EKS-04 の「食い違ったもの」: どちらも EKS-04 で確かめた実物のとおり（各話のページは `wayhome_episodes.js`、一覧は `video_wayhome.js`。X へのリンクは「（新しいタブで開く）」を持つ）。新しい食い違いは無い
- 未マージの work/ ブランチ（13本）: work/1204-prp-nenpyo と work/1215-prp が `style.css`・`scripts/generate_pro_pages.py`・`assets/pro.js` を変えるが、足し引きの行に `.mj-pro-table`・`.mj-video-player` は無く、generate_pro_pages.py でも `render_top()`・`mj-pro-table` の行は変えていない（同じファイルの別の箇所。止まらない）。`scripts/lib/wayhome.py`・`video_wayhome.js`・`wayhome_episodes.js` を変えるブランチは無い。work/1130-prp-pre・work/1209-aic-fail・work/1218-qiz-fix・work/1218-eks はログと決定だけ
- ブランチ: origin/work/1218-eks はマージ済み、ローカルは origin/cloudflare の祖先だったので `git merge --ff-only origin/cloudflare` で進めた
- 手順1の前半として、EKS-04 のログの状態に ` / 続き: CHAT-1218-EKS-05` を足し（90b52bf3e9）、#783・#782 に着手中のコメントを書いた

### 0章ゲートの「今のデータでは満たせないマージの条件」に当たった

- 合否の条件 A1 は「番組の4つの型（帰り道の一覧・各話、Mつくの一覧・各話。型ごとに写真のあるページを2枚以上）」で測ると決めている
- 見出しの写真（`img.mj-video-player-photo`）のあるページは wayhome/ 44 ファイル・mtsuku/ 60 ファイル。一覧の型は `scripts/generate_video_wayhome.py`（出力は wayhome/index.html の1つ）と `scripts/generate_mtsuku.py`（mtsuku/index.html の1つ）が出す1ページずつで、「帰り道の一覧」「Mつくの一覧」の型には写真のあるページが1枚しかない
- docs/notes/branch-operations.md「0章ゲート」の最後の項目（指示文のマージの条件に、今のデータでは満たせないと着手前に分かるものが無いか。あれば実装の前に止まる）に当たるので、直す前の計測と実装に入らずに止めた。条件を自分で読み替えてマージすると、条件の外でマージすることになるため
- ほかの合否の条件（A2・A3・B1〜B3・C1〜C3）は、今のデータで満たせないと分かるものは見つけていない

### 次の指示のために確かめたこと（止まる理由ではない）

- 再生成: このセッションには Sheets の鍵（`SHEETS_READER_SA_KEY`）が無い（EKS-01 と同じ）。手順3の「番組のページと pro/ の一覧を再生成し」は、作業ブランチで `regenerate-page.yml` を対象ページを指定して手動実行する形になる（docs/notes/github-actions.md「ワークフローを手動実行するとき」。実行ブランチへコミットされる）
- 見出しの丸の色: 濃色のページは `--mj-n-avatar` が `#48484a`、`--mj-n-text` が `#f5f5f5`（`style.css` の番組の濃色のページの規則）。title/ などの `is-initial`（地 `--mj-n-avatar`・字 `--mj-n-text`）と同じ名前を読めば、地と字の比は 8.37:1（WCAG 2 の式で2色から計算。画面では測っていない）で、design.md「コントラストの基準」の 4.5:1 を満たす
- 見出しの写真のリンクは `display: inline-block` で `vertical-align: -0.12em`。中の `img` は `display: block` なので、今はリンクの下端が基準になる。差し替えた `span` に字が入ると、リンクの基準が字の基準線に移って丸が上下に動きうる（A1 にかかる）。実装のときに測って、基準を `img` と同じにする形を選ぶ

## 報告

- 状態: 判断待ち / 続き: CHAT-1218-EKS-06
- ブランチ: work/1218-eks
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1218-EKS-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-eks
- 確認用URL: なし
- マージ: ログと決定のみ（実装をしていない。cloudflare を取り込んだうえで cloudflare へ 99532a5e96..383a0c9eca、この最終ログは追いの push）
- issue: #783・#782（着手中のコメントと、止めた旨のコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  - 止まった理由: 合否の条件 A1 の「型ごとに写真のあるページを2枚以上」は、一覧の2つの型（帰り道の一覧 wayhome/index.html、Mつくの一覧 mtsuku/index.html）では満たせない。どちらの型も写真のあるページは1枚しかない（docs/notes/branch-operations.md「0章ゲート」の最後の項目。詳細は `## 経過`）
  - 案（この順で勧める）: (1) A1 を「各話の型は写真のあるページを2枚以上（連盟プロのページへのリンクと X へのリンクを1枚ずつ含む）、一覧の型はその1枚」に書き直して、同じ直しを出し直す。(2) 一覧の型を A1 から外し、各話の型だけで測る（一覧は A2・A3 だけで見る）
  - この指示の「決定」の2行は EKS-04 と同じなので、docs/decisions には「EKS-04 と同じ」とだけ書いた
- 未確認の項目: なし（直す前の計測は行っていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 797c710c）: https://github.com/retroeater/mj-logs/tree/main/guide/797c710c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/797c710c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/797c710c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/797c710c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/797c710c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/797c710c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/797c710c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/702e871a.md

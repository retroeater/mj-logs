# CHAT-1218-EKS-08

- 着手日時: 2026-12-18
- 対象issue: #783、#782
- ブランチ: work/1218-eks
- 着手時HEAD: 1823df749f

## 指示

【Claude作成】Claude Code 向け指示：番組の見出しの写真が読めないときの崩れ（#783）と、pro/ の表の列の幅が絞り込み・検索で動く件（#782）を直す（EKS-07 の続き。合否の条件 A3 を書き直した）
Chat-Ref: CHAT-1218-EKS-08
マージ: 承認済み（チャットで。下の「止まる条件」の合否の条件をすべて満たしたときだけ）
貼る時機: CHAT-1218-EKS-07 の完了または判断待ちの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-eks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1218-EKS-04〜07 は、指示文の前提と合否の条件が実物に合わず、どれも実装の前に止まった（判断待ち）。EKS-07 では、A3 の「リンクの矩形が 44×44px 以上」が、直す前から全ページで 36×44px のため満たせないと分かった。EKS-07 の報告の案 (1) で A3 を書き直し、同じ直しを行う。
EKS-01・02 の点検で起票した5件のうち、既にある形に合わせるだけで直せる2件を直す。#783: 番組（帰り道・Mつく）の見出しで X の写真が読めないとき、丸い写真が名前から離れる。#782: pro/ の一覧の表の列の幅が中身で決まり、絞り込み・検索のたびに見出しが横に動く。

### 決定（2026-12-18、平野さん）
- 起票した5件（#779〜#783）はすべて直す。指示3本を1本ずつ順に出す。順番は #783・#782（この指示）、#780、#779・#781
- この直しは、下の「止まる条件」の合否の条件をすべて満たしたら、プレビューを見る前にマージしてよい。pro/ の列の幅の好みの直しは、マージの後に本番で見てから別の指示で行う

- A1 は EKS-06 の報告の案 (1) の形に書き直す（差し替えた丸が、写真が読めるときの丸と同じ位置。全 104 ページで測る）。写真が読めるときから丸が名前の次の行に回る件は、この指示では直さず、新しい issue に起票する（2026-12-18 09時、平野さん）

### 前提（チャット側。平野さんの決定ではない）
- 続きの指示の本数への回答（この指示は同じ論点の5本目）: 進め方を見直した。止まった4回はどれも、チャット側が実物を測らずに「あるべき状態」を合否の条件に書いたのが原因で（各話の JS、一覧のページ数、丸の行、リンクの幅）、直しの中身の論点ではない。見直しは「前提を実物で確かめ直させる」を選び、EKS-07 がそれを済ませている（A3 のほかの条件 A1・A2・B1〜B3・C1〜C3 は、直す前のページへの注入で満たせると確かめた）。このため指示は分けず、A3 を「直す前と同じ」の形に直すだけにする。それでも実装の前に満たせない条件が見つかったら、条件ごとの案を書いて止まる（手順1）
- チャット側の判断: EKS-07 の報告の案 (1) を採る。A3 の「44×44px 以上」はチャット側が足した条件で、平野さんと合意した条件（写真が読めるときの見た目は変えない）とぶつかるので取り下げ、「リンクの矩形が直す前と同じ」にする。押せる幅が 44px に足りない件は、写真が名前の次の行に回る件と同じ新しい issue に足す（見出しの写真のリンクの見た目の直しとしてまとめる）
- EKS-07 のログ（docs/logs/CHAT-1218-EKS-07.md）の `## 経過` の計測と確かめを使ってよい
- チャット側の判断: 折り返しの issue は、見た目が変わる直しなので、#779・#781 の指示（プレビューを見て決める回）で扱う見込み。起票の本文には、EKS-06 のログの `## 経過` の値（幅・字体ごとのページ数、差の px。動画 ID は書いてよいが人の名前は書かない）を引用する
- EKS-06 のログ（docs/logs/CHAT-1218-EKS-06.md）の `## 経過` の計測と確かめを使ってよい（測り直しは、直した後の値と比べるのに要る分だけでよい）
- チャット側の判断: EKS-04 の報告の「進め方の案」の (1) を採る。`video_wayhome.js` と `wayhome_episodes.js` の両方の画像の受け手に、`assets/title.js` と同じ `data-initial` の差し替えと、実行前に失敗した画像の拾い直しを足す（2つのファイルの今の形に合わせ、新しい JS の読み込み・共通の部品は足さない）。差し替えた丸には `aria-hidden` でなく `role="img"` と `aria-label`（今の `alt` の文言）を付けて、リンクの名前を残す。合否の条件は EKS-04 と同じで、A3 だけ「直す前のアクセシブルな名前と同じ」に書き直した（X へのリンクは `alt` の後ろに「（新しいタブで開く）」の読み上げ用の文字を持つため）
- EKS-05 のログ（docs/logs/CHAT-1218-EKS-05.md）の `## 経過`「次の指示のために確かめたこと」を使ってよい: 再生成は、作業ブランチで `regenerate-page.yml` を対象のページを指定して手動実行する形（セッションに Sheets の鍵が無いため。docs/notes/github-actions.md「ワークフローを手動実行するとき」）。差し替えた丸の基準線は `img` のときと同じにする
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
1. **確かめてから直す前の値を取る。** CHAT-1218-EKS-07 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1218-EKS-08` を足す（`## 指示` 欄は変えない）。#782・#783 の本文とコメント（他のセッションの着手中のコメントが無いか）、`git branch -r --no-merged origin/cloudflare` の各ブランチと変えるファイルの重なりを確かめ、両方の issue に着手中のコメントを書く（前のコメントに続けて）。あわせて、ほかの合否の条件に、今のデータでは満たせないと分かるものが無いかを実装の前に確かめ、あれば条件ごとに「満たせる形の案」を書いて止まる。直す前のコードで、下の合否の条件 A1・B1 が「通らない」こと（今は崩れる・動くこと）と、A2・B2 の比べる相手になる値（写真が読めるときの見出しの部品の矩形、pro/ の全件の表示の列の幅）を測ってログに書く。
2. **#783 を直す。** 番組の見出しの丸い写真が読めないとき、名前の頭の1字の丸に差し替える。スクリプトの実行前に失敗した画像も拾う（`assets/title.js` と同じ。#411 の型）。差し替えた後もリンクの名前（今の `alt` の文言）が読み上げに残り、リンクとして押せる大きさが直す前と変わらないこと。丸の色・字は、濃色のページ（`.mj-video-page`）のトークンで、design.md「コントラストの基準」を満たす値にする（title/ などの `is-initial` の形に合わせ、新しい見た目を作らない）。検査を1本足す（生成物に `data-initial` が付くこと・JS の差し替えの振る舞い。置き場所は CLAUDE.md「判断・作業の原則」のテストの行）。
3. **#782 を直す。** pro/ の一覧の表の列の幅を、絞り込み・検索・並べ替えで中身が替わっても動かない形にする。0 件・1 件・全件のどれでも同じ幅になること。検査を1本足す（`style.css` の `.mj-pro-table` の指定を確かめる形でよい）。直した後、番組のページと pro/ の一覧を再生成し、下の合否の条件をすべて測り、CLAUDE.md「判断・作業の原則」のとおり新しい文脈のサブエージェントに差分をレビューさせる。写真が読めるときから丸が名前の次の行に回る件を、同じ目的の issue をクローズ済みも含めて検索したうえで新しく起票する（open の同じ目的の issue があれば、起票せずコメントで足す）。同じ issue に、見出しの写真のリンクの押せる幅が 44px に足りない件（EKS-07 のログの値）も書く。結果を #782・#783 にコメントで書く（本文・状態・ラベルは変えない。閉じない。実機の確かめの後に別の指示で閉じる）。

## 止まる条件
合否の条件（1つでも満たさなければ、マージせずに「判断待ち」で止まる。測った値をすべて報告に書く）:
- A1: 写真に 404 を返した状態で、差し替えた丸の矩形が、同じページ・同じ幅・同じ字体で写真が読めるときの丸い写真の矩形と 0px の差。見出しの写真のある全ページ（EKS-06 のログでは 104 ページ。数が違えば今の数で）を 360px・390px、文字の大きさ 100% で測る
- A2: 写真が読めるとき、見出しの部品（名前・丸い写真・リンク）の矩形が、直す前と 0px の差
- A3: 差し替えた後、リンクのアクセシブルな名前が直す前と同じ（X へのリンクの「（新しいタブで開く）」を含む）で、リンクの矩形が直す前と同じ（EKS-07 のログでは 36×44px）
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
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-EKS-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順1: 着手前の確かめ・直す前の値

- 同じ Chat-Ref のコミット・ログ: 0件。#782・#783 は open。最後のコメントは EKS-07 の止めた旨（他のセッションの着手中のコメントは無い）。着手中のコメントを両方に書いた（783#issuecomment-7825795099、782#issuecomment-7825795356）
- 指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。0章: このログの指示欄の末尾と指示文の最後の行は一致
- 着手時HEAD: origin/cloudflare 1823df749f へ ff。EKS-07 のログの状態に「/ 続き: CHAT-1218-EKS-08」を足した（b238f0d7df）
- 未マージの work/ ブランチ（10本）: 対象の関数・規則を変えるものは無い。同じファイルの別の箇所だけ:
  - work/1204-prp-nenpyo: `scripts/generate_pro_pages.py`（年表・連載まわり。`render_top` と `mj-pro-table` は含まない）、`style.css`（5506行目付近の houou の規則に追加）
  - work/1215-prp: `scripts/generate_pro_pages.py`（ics の部品。`render_top` は含まない）、`style.css`（4755行目付近の `.mj-pro-ics-prompt` の追加）
  - `scripts/lib/wayhome.py`・`video_wayhome.js`・`wayhome_episodes.js`・`assets/title.js` を変えるブランチは無い
- 直す前の値: EKS-07 で測った 5c91586bac と今の HEAD 1823df749f の差は docs・CLAUDE.md・`.claude/rules/` だけ（`git diff --stat 5c91586bac 1823df749f` の15ファイル。ページ・CSS・JS・生成スクリプトは0）。このため EKS-07 のログの値を直す前の値としてそのまま使う（測り直さない）:
  - A1: 0px の差のページは 104 中 0（通らない）。差は 360px で 208.12〜291.86px、390px で 206.9〜311.66px
  - A2 の比べる相手: 全 104 ページで丸 28×28px、リンク 36×44px（ページごとの矩形は直す前の worktree で直した後と同時に測り直して比べる）
  - A3 の比べる相手: 連盟プロへのリンク 79 は alt の文言、X へのリンク 25 は alt と「（新しいタブで開く）」
  - B1: 390/1280px の Δ の最大 確定 19.05/19.59、0件 42.67/43.89、シートで「東京」14.53/14.96、並べ替え 0（通らない）
  - B2: 1280px 既定の列の幅 180.61・47.27・44.11・51.67・44.34 など。切れ 0
- 満たせない条件の見込み: 無し（EKS-07 で A1・A2・B1・B2 を直す前のページへの注入で満たせると確かめた。A3 は書き直しにより直す前の値と同じであればよい）

### 手順2・3: 実装

- #783（5518dfd0f9）:
  - `scripts/lib/wayhome.py` の `build_player_links_html()`: 2つの `img` に `data-initial="{名前の頭の1字}"`（ほかの生成と同じ `name[:1]`）
  - `video_wayhome.js`・`wayhome_episodes.js`: 画像の受け手（DOMContentLoaded の中）に `replaceWithInitial()` を足した。`data-initial` のある写真は `span`（img のクラス＋`is-initial`、`data-initial`、`role="img"`、`aria-label`＝alt）に置き換える。受け手を置いた直後に `img[data-initial]` の `complete && naturalWidth === 0` を拾う。拾い直しは `data-initial` の写真だけにした（`data-fallback` の画像〈各話のサムネイル〉まで拾うと、ほかの画像の振る舞いが変わるため）。2つの JS を読む exam/・study/ のページには `data-initial` が無いので変わらない
  - `style.css`: `.mj-video-player-photo.is-initial`（EKS-07 の注入の試作と同じ値。字は `::before` に重ねる）。色は濃色のページのトークン（地 `--mj-n-avatar` #48484a、字 `--mj-n-text` #f5f5f5。コントラスト 8.37:1、基準 4.5:1）
  - 検査: `scripts/tests/test_wayhome_player_links.py` の `test_initial_for_broken_photo`、`scripts/tests/js/video_player_photo.test.js`（2つの JS × 実行前に失敗・実行後に失敗の4件）。直す前のコードで JS 4件（「expected SPAN, actual IMG」）・Python 1件が落ちることを確かめた
- #782（bb61418ba4）:
  - `style.css` の `.mj-pro-table` に `table-layout: fixed`、`thead th:nth-child(2〜5)` に幅 3.5em・3.3em・3.9em・3.35em（EKS-07 の試作と同じ）。生成スクリプトとマークアップは変えない
  - 検査: `scripts/tests/test_pro_pages.py` の `TopTableWidthTest`。直す前の CSS で落ちることを確かめた
- `python3 scripts/build_style_min.py` で style.min.css を作り直した
- テスト: `python3 -m unittest discover -s scripts/tests` 3479件 OK（skip 1）、`node --test scripts/tests/js/*.test.js` 276件 pass
- コミットの作り直し: 最初に作った #783 のコミットは、style.css から #782 の分を外すときの添字の誤りで style.css の一部が壊れていた（最終の状態は正しかった）。push の前に `git reset --soft HEAD~2` で2つのコミットを取り消し、作り直した（#783 のコミットの style.css は追加だけ、削除行 0 を確かめた）
- 再生成: `regenerate-page.yml` を target_page=all・dry_run・compare_ref=cloudflare で実行（run 50193597813）

### 再生成と生成物の差分（C3）

- run 50193597813（all・dry_run）: 「dry_run: 再生成で変わったファイル（104 件）」= mtsuku 60・wayhome 44、どれも +1 -1。pro/ を含むほかのページは 0 件。比べの段は compare_ref に `cloudflare` と渡したため `fatal: invalid reference: cloudflare`（exit 128）で失敗した（ワークフローの中では `origin/cloudflare` と渡す要がある）。変わるファイルがこの 104 件だけだったので、比べはやり直さなかった
- run 50194579818（video_wayhome wayhome_episodes mtsuku mtsuku_episodes pro_pages、本実行）: success。コミット 0d7082a98d（106 ファイル）
  - 番組のページ 104 件（mtsuku 60・wayhome 44。連盟プロへのリンク 79・X へのリンク 25）: 全件、変わった行は1行で、新しい行から ` data-initial="…"` を除くと古い行と一致し、値は alt の名前の頭の1字（スクリプトで 104/104 を確かめた）
  - サイトマップ 2 件: `sitemap-mtsuku.xml` の lastmod 60 件、`sitemap-wayhome.xml` の lastmod 1 件（wayhome の一覧）が 2026-12-18 に。変わった URL はすべて上の 104 件のページで、URL の増減は無い（ワークフローの `update_sitemap_lastmod.py --from-git` がページの変化から導いたもの）
  - pro/ の一覧は変わらない（直しは CSS だけ）。シートの変化による差分は 0 件
- 指示文が再び届いた（ワーカーの再起動の後、同じ EKS-08 の全文）。内容は着手済みのものと同じなので、そのまま続けた

### 合否の条件の計測（直した後 0d7082a98d と、直す前 5c91586bac の worktree）

手元のサーバ（作業ツリー 8790・直す前 8791）と Playwright の Chromium。外の画像は 1×1 の PNG、404 の状態は pbs.twimg にだけ 404（「404」はすぐ返す＝JS の実行前に失敗、「遅れた404」は 1.5 秒後＝実行後に失敗）。道具は scratchpad の eks8/heroall.js（EKS-07 のものに `::before` の字を足した）・b2b3.js・thcut.js と eks6/b1.js。

- A1（全 104 ページ、文字の大きさ 100%）: 差し替えた丸の矩形と写真が読めるときの丸の矩形の差が 0px のページ: 360px 404 104/104・遅れた404 104/104、390px 404 104/104・遅れた404 104/104（最大 0）。幅の広い字体（IPA P ゴシック、390px、404）でも 104/104。直す前は 0/104（差 206.9〜311.66px）
- A2（写真が読めるとき、直す前と直した後）: 名前の行の矩形・丸・リンクの差の最大 0px（360・390px、104 ページ）
- A3: 差し替えた後のリンクのアクセシブルな名前（ariaSnapshot の link の行）が直す前と一致 104/104（360・390px × 404・遅れた404）。「（新しいタブで開く）」を含むもの 25（直す前も 25）。丸の名前（role="img" の名前）も直す前の img の alt と 104/104 一致。リンクの矩形はすべて 36×44px で直す前との差 0px。ariaSnapshot では丸の下に `::before` の字（例: 頭の1字）が img の子の文字として出るが、リンクと丸の名前は変わらない（role="img" の子は名前に入らない）
- 丸の色: 字 rgb(245,245,245)、地 rgb(72,72,74)（全ページ）。`aria-hidden` は付かない
- B1（390・1280px × 既定・IPA P ゴシック・WenQuanYi）: 確定「さとう」（10行）・消す・0件・消す・シートで「東京」（584行）・「すべて」・並べ替え3つの各操作の前後の th の x と幅の変化の最大 0px（全組み合わせ）。直す前は確定 19.05/19.59px など
- B2（360・390・1280px × 3字体、1,097 行、最長の名前 11 字）: 表の左右 [16,344]・[16,374]・[456,824]、文書の横幅は画面幅と同じ（はみ出し 0）、名前・リーグのチップ・数字のセルの切れ 0。見出しの文字の左右の余り 3.44px 以上（直す前の 360px は 3px）、見出しの切れ 0。列の幅（360/390/1280px、どの字体でも）: 名前 145.38/175.38/185.38、所属 45.5、入会期 42.89、鳳凰 50.69、桜花 43.55（直す前の 390px 既定 175.69・45.98・42.92・50.27・43.14、1280px 既定 180.61・47.27・44.11・51.67・44.34）
- 1件の表示（最長の名前で検索を確定、1行）: 見出しの x と幅が全件の表示と同じ（全 9 組）。直す前は違った
- B3: 直す前・直した後とも `overflow-x/y: clip`、角 12px、下へ 3000px 送った後の見出しの上端 0px（全 9 組で同じ）
- C1: 再生成の後に `python3 -m unittest discover -s scripts/tests` OK（skip 1）、`node --test scripts/tests/js/*.test.js` 276 pass。足した検査は直す前のコードで落ちる（上の実装の節）

### 新しい issue

- 同じ目的の issue をクローズ済みも含めて検索した（search/issues に `is:issue` と「見出し 写真 次の行」「見出しの写真 リンク」「mj-video-player」「押せる 44px」「帰り道 見出し 写真」「丸 折り返し 見出し」）。同じ目的のものは無い（#529 は表のリンクの大きさ、#734 は包括の直しで目的が違う）
- #785「番組の見出しの写真のリンク: 名前の次の行に回るページがあり、押せる幅が 44px に足りない」を起票した。EKS-06 の表（幅・字体ごとのページ数・差）と動画 ID、EKS-07 の 36×44px を引用（人の名前は書いていない）。ラベル: 分野: UI/UX、対象: video_wayhome、対象: video_mtsuku（#783 と同じ）

### 自己レビュー（1回目、新しい文脈のサブエージェント）

| 指摘 | 扱い |
|---|---|
| 要修正: #782 の `table-layout: fixed` と `thead th:nth-child(2〜5)` の幅が、同じクラスの about/ のクレジットの表（`scripts/generate_about_page.py`）にも当たり、about/ の列の幅・表の高さ（+39px）が変わり、セル1つの中身がはみ出す | 直した（462c4040a6）。規則を pro/ の一覧だけが持つ `.mj-pro[data-pro="top"]` に絞った。about/ も `.mj-pro` を持つので `.mj-pro` だけでは絞れない |
| 提案1: 丸の CSS を、span は写真の規則のまま、`font-size: 0.5em` を `::before` にだけ付ける形にできる（大きさを持ち直さずに済む。ブラウザの最小の文字の大きさの設定が 14px を超えるとき丸だけ大きくなる余地も無くなる） | 見送り（#783 にコメントで移す）。今の形で A1・A2 を全ページで測って 0px の差を確かめた。最小の文字の大きさの設定は既定で無効で、ほかの .is-initial と同じ前提 |
| 提案2: `replaceWithInitial` が2つのファイルにあるので、揃えて保つ旨を1行書く | 直した（462c4040a6） |
| 提案3: 検査で about/ の表に当たらないことも見る | 直した（462c4040a6）。`TopTableWidthTest` は `.mj-pro[data-pro="top"] .mj-pro-table` の規則を見て、`.mj-pro-table` から始まる規則に `table-layout` と `nth-child` が無いことも見る。前の版（bb61418ba4 の style.css）で落ちる（KeyError）ことを確かめた |

- 直した後の確かめ:
  - about/ のクレジットの表（360・390・1280px）: 直す前（5c91586bac）と、table-layout（auto）・表の矩形・列の幅・全セルの矩形（789〜810 文字の並びのハッシュ）・はみ出し 0 がすべて一致。前の版の style.min.css に差し替えると 390px で fixed・高さ 844px・列 107.39/85.91/164.7・はみ出し 1 になり、この測り方で違いを拾えることを確かめた
  - pro/ の一覧で B1（6組・60操作、変化の最大 0px）・B2（9組、切れ 0、列の幅は前と同じ）・1件の表示（9組で全件と同じ）・B3（clip・12px・送った後の上端 0）・見出しの文字の余り（最小 3.44px）を測り直し、前と同じ値
  - テスト: unittest OK（skip 1）、node 276 pass
- 2回目のレビューに 462c4040a6 の差分だけを渡した

### 自己レビュー（2回目、462c4040a6 の差分だけ）

要修正なし（about/ に当たらない・`data-pro="top"` は生成物では pro/index.html だけ・詳細度の競合なし・検査は前の版で落ちる・テストは通る、を確かめたとの報告）。

| 指摘 | 扱い |
|---|---|
| 提案1: 検査の `data-pro="top"` は、`mj-pro` クラスと同じ要素にあることまで開始タグの並びで確かめる方が CSS の前提に合う | 見送り（#782 にコメントで移す）。2回目のレビューの後にコードを直すとレビューを受けていない直しになるため（docs/notes/self-review.md「収束」） |
| 提案2: about/ を見るループは `.mj-pro-table` で始まるセレクタだけを見るので、`.mj-pro .mj-pro-table { table-layout: … }` のような規則を見逃す。「`mj-pro-table` を含み table-layout か nth-child を持つセレクタは `[data-pro="top"]` を含む」の形にすると漏れが無い | 見送り（同上、#782 にコメントで移す） |
| 提案3（任意）: about/ の生成物に `data-pro="top"` が無いことを1行足す | 見送り（同上、#782 にコメントで移す） |

### プレビューでの確かめ（verifier-mj の「ページの見た目」の行）

取り込みで入った skill（`.claude/skills/verifier-mj`）が、ページの見た目を変えたときプレビューで撮ることを求めているので、462c4040a6 の Workers Builds のプレビュー（版ごとの URL。check-run の success を確かめた。URL は非公開なのでログには書かない）を Playwright（UA に mj-internal）で開いた。道具は scratchpad の eks8/preview.js、画像は eks8/shots/（12枚）。

- 写真に 404 を返したとき（pbs.twimg にだけ 404）: wayhome の一覧・wayhome の各話 0OPca1Bl5xk（連盟プロへのリンク）・mtsuku の各話 3AAAF5661G8（X へのリンク）で、丸は span.is-initial、`::before` の字は名前の頭の1字、地 rgb(72,72,74)。丸の矩形は 390px で 28×28px・リンク 36×44px、1280px で 48×48px・リンク 56×64px
- 同じ mtsuku の各話で写真を読ませたときと 404 のときの丸・リンクの矩形は、390・1280px とも一致（目で見ても名前の右の同じ位置に丸）
- pro/ の一覧: table-layout fixed、列の幅 390px 175.38・45.5・42.89・50.69・43.55、1280px 185.38・45.5・42.89・50.69・43.55（手元の計測と同じ）
- about/ のクレジットの表: table-layout auto、列の幅 390px 98.14・80.52・179.34、1280px 104.09・84.56・179.34（直す前の手元の値と同じ）

### マージの前

- `git fetch` の後、origin/cloudflare（c30ee263c2）が作業ブランチの祖先でなかった（hook・skill・テスト・docs の変更）。`git merge --no-edit origin/cloudflare` で取り込んだ（435f581913、衝突なし）。取り込んだ後に unittest OK（skip 1）、node 276 pass
- check-assets.yml: 1c49c186a5 で run 50199385558 success。取り込んだ後の c36a9882df で run 50200119049 success

### マージ

- push の直前の再 fetch で origin/cloudflare（f5e467ea20、鳳凰戦の直し `scripts/generate_houou_pages.py`・`scripts/lib/results.py`・テストと houou/ の再生成、540 ファイル）がまた先へ進んでいた。今回のファイルとの重なりは無い。`git merge --no-edit origin/cloudflare` で取り込んだ（7d71ef4d37、衝突なし）。unittest OK（skip 1）・node 276 pass、check-assets.yml run 50200481110 success
- 再 fetch で `git merge-base --is-ancestor origin/cloudflare HEAD` が真を確かめ、`git push origin work/1218-eks:cloudflare`: f5e467ea20..7d71ef4d37
- #783・#782 に結果のコメント（783#issuecomment-7826803855、782#issuecomment-7826804083）。2回目のレビューの提案3件は #782 のコメントに、1回目の提案1は #783 のコメントに移した
- マージの後（docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」）:
  - 7d71ef4d37 の check-run: Workers Builds: mj success、regenerate success、sync success、check success
  - 自動の再生成（ページの再生成、run 50200723941、push）success。追加のコミットは無い（シートの変化の反映も無かった）
  - 本番の取得（UA に mj-internal、`?v=7d71ef4d37`）: style.min.css・video_wayhome.js・wayhome_episodes.js の SHA-256 が手元と一致。https://ryoei.pro/wayhome/0OPca1Bl5xk.html と https://ryoei.pro/mtsuku/3AAAF5661G8.html の見出しの img に data-initial がある。本番の見え方（実機）は平野さんに見てもらう（「未確認の項目」）

## 報告

- 状態: 完了
- ブランチ: work/1218-eks
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1218-EKS-08.md
- 比較URL: https://github.com/retroeater/mj/compare/1823df749f...work/1218-eks
- 確認用URL: ターミナルの最終報告には書かない（プレビューは `## 経過`「プレビューでの確かめ」で Code が見た）。本番で見てもらうページと操作は下の「未確認の項目」
- マージ: 済み（cloudflare へ f5e467ea20..7d71ef4d37。push の前に cloudflare を2回取り込んだ〈衝突なし〉。この最終ログは docs/logs のみの追いの push）。マージの後の check-run（Workers Builds: mj・regenerate・sync・check）はすべて success、自動の再生成（run 50200723941）も success で追加のコミットなし。本番の style.min.css と2つの JS は手元と一致
- issue: #783・#782 に着手中のコメントと結果のコメント（本文・状態・ラベルは変えていない。閉じていない）。#785 を起票（丸が名前の次の行に回る件と、押せる幅が 44px に足りない件）
- 判断が必要なこと: なし
  - 合否の条件の値（詳細は `## 経過`）:
    - A1: 写真に 404 を返したとき、差し替えた丸の矩形と写真が読めるときの丸の矩形の差が 0px のページ 104/104（360・390px × すぐの404・遅れた404、IPA P ゴシックの 390px も）。直す前は 0/104（差 206.9〜311.66px）
    - A2: 写真が読めるときの名前の行・丸・リンクの矩形の差、直す前と最大 0px（104 ページ × 360・390px）
    - A3: リンクのアクセシブルな名前が直す前と一致 104/104（「（新しいタブで開く）」を含むもの 25、直す前も 25）、リンクの矩形 36×44px で直す前との差 0px
    - B1: 390・1280px × 3字体、確定・消す・0件・シートで値・「すべて」・並べ替えの全 60 操作で見出しの x と幅の変化 0px（直す前は最大 43.89px）。1件の表示も全件と同じ幅
    - B2: 360・390・1280px × 3字体ではみ出し 0・切れ 0（1,097 行、最長の名前 11 字）、見出しの文字の左右の余り 3.44px 以上。列の幅は名前のほか 45.5・42.89・50.69・43.55px（直す前の 390px 既定 45.98・42.92・50.27・43.14）
    - B3: overflow clip・角 12px・下へ送った後の見出しの上端 0px、直す前と同じ
    - C1: unittest OK（skip 1）・node 276 pass。足した検査（Python 2・JS 4）は直す前のコードで落ちる
    - C2: 1回目の要修正1件（about/ のクレジットの表にも列の幅が当たる）を直し、2回目は要修正なし。2回目の提案3件は #782 にコメントで移した
    - C3: 生成物の差分は番組のページ 104 件の見出しの img に `data-initial` が足されただけ（104/104 を機械で確かめた）。ほかはサイトマップ2件の lastmod（変わったページ 61 URL だけ、ワークフローが導いたもの）。pro/ の一覧のマークアップは変えていない（直しは CSS だけ）。シートの変化による差分は 0 件
  - 指示の扱いで書いておくこと: about/ のクレジットの表が pro/ の表と同じクラス（`.mj-pro-table`）を使っていて、指示文の前提には無かった。規則を pro/ の一覧だけに絞り、about/ は直す前と同じ（全セルの矩形が一致）にした
  - 指示文が作業の途中で再び届いた（ワーカーの再起動の後。同じ EKS-08 の全文）。着手済みのものと同じなので、そのまま続けた
- 未確認の項目:
  - 実機（iPhone の Safari）で見てもらうページと操作:
    - https://ryoei.pro/pro/ : 検索欄に名前を入れて確定する・消す、絞り込みのシートで所属を選ぶ・「すべて」に戻す、見出しで並べ替える。どの操作でも列の見出し（名前・所属・入会期・鳳凰・桜花）が横に動かないこと。所属・入会期・チップが切れないこと。下へ送って見出しが上に残ること
    - https://ryoei.pro/wayhome/0OPca1Bl5xk.html と https://ryoei.pro/mtsuku/3AAAF5661G8.html : 写真が読めるときの見出し（名前の右の丸い写真）が前と同じこと。写真が読めないときの丸は、機内モードなどで写真だけ読めない状態を作るのが難しいので、Code の計測（上の A1）で代える
    - https://ryoei.pro/about/ : クレジットの表が前と同じこと
- エラー: なし（途中の誤り: 最初の #783 のコミットの style.css が壊れていたのを push の前に作り直した。compare_ref の指定の誤りで dry_run の比べの段が失敗した。どちらも `## 経過`）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7d71ef4d）: https://github.com/retroeater/mj-logs/tree/main/guide/7d71ef4d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c30ee263.md

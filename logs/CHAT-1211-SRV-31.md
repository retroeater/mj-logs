# CHAT-1211-SRV-31

- 着手日時: 2026-12-11
- 対象issue: #734
- ブランチ: work/1211-srv
- 着手時HEAD: 4c5b8a0763（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：サイト全体で「画像が粗い」「検索の候補が押せない・分かりにくい」と同じ問題を洗い出す（調査だけ。変わるのはログだけ） Chat-Ref: CHAT-1211-SRV-31 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1211-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1211-SRV-30 のマージの後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。CHAT-1211-SRV-30 のマージが origin/cloudflare に入っていなければ、何もせず止まる。

目的
平野さんが iPhone で見て気づいた2つの問題（帰り道の一覧のサムネイルが粗い、放送対局の検索欄の候補が押せず・出ていることも分かりにくい）と同じ問題が、サイトのほかの場所にもないかを洗い出す。直し方の案と受け持ちの系列を表にして、平野さんに伺う材料にする。ファイル（ログと docs/decisions のほか）は変えない。
決定（2026-12-11、平野さん）

* 画像の粗さと検索の作りの問題について、同じ問題がないかをサイト全体で確かめる
* 既に決めた扱い（CHAT-1211-SRV-30 の「決定」と「前提」）: 帰り道のサムネイルは段4の画像の測定で扱う。放送対局（live/）の検索欄は LVP に伝言済み（LVP が直す）

前提（チャット側。平野さんの決定ではない）

* 帰り道のサムネイルの粗さは、YouTube の小さいサムネイル（`hqdefault` 480×360 など）を、表示の幅×画面の倍率（iPhone は 3倍）より小さいまま引き伸ばしているためとみている（要確認）
* 放送対局の検索欄は、タイトル戦の絞り込みと打った文字が両方かかって 0件になる・候補を指で押しても選べない、の2つが重なっているように見える（要確認）。live/ は LVP が直すので、この指示では表に載せるだけにする
* この調べは、段4の最初の測定（JS の minify・YouTube のサムネイルを WebP にしたときの減り）の材料にもなる。画像の表に、ファイルの大きさも書いておく

手順

1. 画像を洗い出す。代表のページ（系統ごとに一覧と個別を少なくとも1つずつ。帰り道・プロテスト・Mつく・女流勉強会・live/・最強戦・pro/ と個別・houou/・ouka/・jwrc/・title/・log/・トップ・r/・about/ など、画像を出すページすべての系統）を、幅 390（倍率3）と 1280（倍率2）で開き、`<img>` と背景の画像ごとに次を測る: 元の画像の大きさ（naturalWidth×naturalHeight）・表示の大きさ（CSS の幅×高さ）・表示に要る大きさ（表示の幅×倍率）・元が要る大きさに足りる割合・画像の出どころ（YouTube の `i.ytimg.com` のどの大きさか、X、自前の `assets/`、OGP など）・ファイルの大きさ（バイト）。足りる割合が 1 未満のものを「粗い候補」にする。YouTube のサムネイルは、同じ動画でより大きい版（`sddefault`・`maxresdefault`）と WebP 版（`vi_webp`）があるかを、代表の 20 本で確かめる（外部への要求が止められていれば、そのことを書く）。
2. 検索と候補を洗い出す。サイトにある検索欄・候補（サジェスト）・絞り込みのすべて（共通のナビの検索、AI 検索、live/・pro/・title/・houou/ など各ページのもの）について、次を表にする: 置き場所・作っているファイル（共通か各ページか）・受け持ちの系列・指で押して候補を選べるか（Playwright のスマホの設定〈`hasTouch`・`isMobile`、幅 390〉で `tap` して確かめる）・候補が出ていることが目で分かるか（スクリーンショットを1枚ずつ）・絞り込みと打った文字が両方かかって 0件になる組み合わせがあるか・キーボード（↑↓・Enter・Esc）で選べるか。live/ も同じ方法で測り、原因の見立てを書く（直さない）。
3. まとめる。`## 報告` に、(a) 画像の表（系統ごとに、粗い候補の数と代表の例、直し方の案〈大きい版に替える・`srcset` を足す・WebP にする など〉、受け持ちの系列）(b) 検索の表（問題ごとに、当たる場所と原因、直し方の案、共通の部品で直せるか、受け持ちの系列）を書く。「判断が必要なこと」に、直す順と、どの系列に何を伝言するかの案を1件ずつ、選択肢と推奨を添えて書く。#734 に着手中のコメントを書く（本文・状態・ラベルは変えない）。ログを CLAUDE.md「ブランチ運用」の手順で cloudflare へ入れる。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。SRV-30 のマージが origin/cloudflare に入っていない
* ログと docs/decisions のほかのファイルを変える必要が出た（変えずに報告する）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（画像の表は系統ごとに全件で書き、「略」にしない。粗い候補の数は、ページの名前の一覧と一緒に書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-31.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。冒頭の雛形の行（Chat-Ref・マージ・作業ブランチ・片付け・貼る時機・共通手順）に欠けは無い
- SRV-30 のマージ（82c2785812）は origin/cloudflare に入っている
- work/1211-srv は origin/cloudflare 4c5b8a0763 へ `git merge --ff-only` で進めた（ローカルが祖先だったため）。ログ先行の push は dc315bed5d。#734 に着手中のコメント（issuecomment-7610768256）

### 1. 画像の測定（本番 https://ryoei.pro、2026-12-11）

- 方法: Playwright（Chromium）で 35 ページを幅 390・倍率3 と 幅 1280・倍率2 で開き、30 画面まで下へ送って遅延読み込みを済ませ、`<img>` と背景の画像ごとに
  naturalWidth×naturalHeight・表示の大きさ（getBoundingClientRect）・object-fit・currentSrc・応答の大きさ（content-length か本体の長さ）を記録した。UA に `mj-internal` を含めた
- 足りる割合 = min(元の幅 ÷ (表示の幅×倍率), 元の高さ ÷ (表示の高さ×倍率))（object-fit: contain は max）。1 未満を「粗い候補」とした。表示されていない画像（幅0）と SVG（ベクタ）は数えない
- 測ったページ: `/`・`/wayhome/`・`/wayhome/0OPca1Bl5xk.html`・`/exam/`・`/exam/kzKMbbNvAcQ.html`・`/mtsuku/`・`/mtsuku/2FOsXsIqTAA.html`・`/study/`・`/study/1QVc_wj9T-c.html`・`/live/`・`/live/ourai/`・`/live/ourai/3/f.html`・
  `/saikyo/`・`/saikyo/2019/`・`/saikyo/2019/20190223-s1-a.html`・`/saikyo/ranking/games/`・`/pro/`・`/pro/ayumu.shikata.39/`・`/houou/`・`/houou/players/`・`/houou/ranking/term-high/`・`/ouka/`・`/ouka/ranking/term-high/`・
  `/jwrc/`・`/jwrc/ranking/round-plus-rate/`・`/wrcr/`・`/wrcr/ranking/term-high/`・`/title/`・`/title/houou/`・`/title/houou/42.html`・`/log/`・`/r/`・`/about/`・`/calendar/`・`/rh_results_detail.html`
- 画像の無いページ: `/saikyo/`・`/houou/`・`/ouka/`・`/jwrc/`・`/wrcr/`・`/about/`（`/rh_results_detail.html` は 16px の twitter.svg だけ、`/title/` の avatar.svg も SVG なので除いた）
- 本番から読めなかった画像: `/r/` の `i.ytimg.com` の1枚と `www.icualumni.com` の1枚は、このセッションのネットワークの許可に無いホストで止められた（本番の不具合ではない。割合は測れていない）。
  ほかに `static.cloudflareinsights.com`・`assets.st-note.com` も止められたが、画像の測定には関わらない

ページごとの結果（粗い候補の数は 390 / 1280。割合は最小〜最大。バイトは1枚の平均）:

| ページ | 出どころ（元の大きさ → 表示） | 粗い候補 390 / 1280 | 割合 390 / 1280 | 1枚の平均 |
|---|---|---|---|---|
| `/` | X `_80x80`（80 → 40px、`mj-saikyo-n-avatar`）5枚 / 楽天 `_ex=200x200` 3枚 / YouTube mqdefault 3枚 | 5 / 0 | X 0.67 / 1以上 | X 3.2KB・楽天 8.1KB・mq 15KB |
| `/wayhome/` | YouTube mqdefault（320×180 → 349×196 / 280×158、`mj-video-card-img`）46枚 + ヒーロー maxresdefault（1280×720 → 390×608 / 1265×608、cover）1枚 + X `_400x400` 1枚 | 47 / 47 | カード 0.31 / 0.57、ヒーロー 0.39 / 0.51 | mq 14KB・maxres 134KB |
| `/wayhome/0OPca1Bl5xk.html` | ヒーロー maxresdefault 1枚・関連カード mqdefault 2枚・X 400 1枚 | 1 / 1 | ヒーロー 0.39 / 0.50 | maxres 118KB・mq 13KB・X 42KB |
| `/exam/` | mqdefault 13枚（349×196 / 280×158）+ ヒーロー maxres 1枚 | 14 / 14 | カード 0.31 / 0.57、ヒーロー 0.39 / 0.51 | mq 21KB・maxres 313KB |
| `/exam/kzKMbbNvAcQ.html` | ヒーロー maxres 1枚・mq 1枚 | 1 / 1 | ヒーロー 0.39 / 0.50 | maxres 103KB |
| `/mtsuku/` | mqdefault 61枚 + ヒーロー maxres 1枚 + X 400 1枚 | 62 / 62 | カード 0.31 / 0.57、ヒーロー 0.39 / 0.51 | mq 24KB・maxres 212KB |
| `/mtsuku/2FOsXsIqTAA.html` | ヒーロー maxres 1・mq 3（198×111）・X `_400x400` 5（172px、`mj-saikyo-photo`） | 6 / 2 | ヒーロー 0.39 / 0.50、mq 0.54 / 0.81、X 0.78 / 1以上 | X 62KB・mq 23KB |
| `/study/` | mqdefault 40枚 + ヒーロー maxres 1枚 | 41 / 41 | カード 0.31 / 0.57、ヒーロー 0.39 / 0.51 | mq 13KB・maxres 238KB |
| `/study/1QVc_wj9T-c.html` | ヒーロー maxres 1・mq 2・X 400 2（172px） | 3 / 1 | ヒーロー 0.39 / 0.50、X 0.78 / 1以上 | X 30KB |
| `/live/` | mqdefault（320×180 → 160×90、`mj-log-card-photo`）。1007枚中 36枚が表示（残りは折りたたみ） | 33 / 0 | 0.67 / 1以上 | 15KB |
| `/live/ourai/` | mqdefault 12枚 | 0 / 0 | 1以上 | 21KB |
| `/live/ourai/3/f.html` | 関連カード mqdefault 20枚（334×188 等）・ヒーロー maxres 1・X `_400x400` 7 | 28 / 22 | mq 0.32〜0.54 / 0.50〜0.81、ヒーロー 0.39 / 0.51、X 0.65〜0.81 / 0.92 | mq 19KB・X 29KB・maxres 179KB |
| `/saikyo/2019/` | X `_400x400` 17枚 | 0 / 0 | 1以上 | 23KB |
| `/saikyo/2019/20190223-s1-a.html` | X `_400x400` 9枚（元が 110×110 しかない → 164px / 174px）・ABEMA height=720 ヒーロー 1・ABEMA height=360 14 | 10 / 10 | X 0.22〜0.41 / 0.32〜0.57、ヒーロー 0.39 / 0.51 | X 22KB・ABEMA 53KB / 29KB |
| `/saikyo/ranking/games/` | X `_200x200` 49枚 | 0 / 0 | 1以上 | 9.7KB |
| `/pro/` | X `_80x80`（80 → 40px、`mj-houou-suggest-photo`）845枚（366枚が読み込み済み、480枚は遅延読み込みのまま） | 366 / 0 | 0.67 / 1以上 | 3.1KB |
| `/pro/ayumu.shikata.39/` | X `_200x200`（→ 72px） | 1 / 0 | 0.93 / 1以上 | 7.1KB |
| `/houou/players/` | X `_80x80`（→ 32px、候補の写真） | 1 / 0 | 0.83 / 1以上 | 3.7KB |
| `/houou/ranking/term-high/` | X `_80x80`（→ 40px、`mj-houou-avatar`）93枚 | 93 / 0 | 0.67 / 1以上 | 3.2KB |
| `/ouka/ranking/term-high/` | 同上 49枚 | 49 / 0 | 0.67 / 1以上 | 3.3KB |
| `/jwrc/ranking/round-plus-rate/` | 同上 49枚 | 49 / 0 | 0.67 / 1以上 | 3.4KB |
| `/wrcr/ranking/term-high/` | 同上 49枚 | 49 / 0 | 0.67 / 1以上 | 3.1KB |
| `/title/` | X `_400x400`（元が 298×298 → 175px / 180px、`mj-title-holder-photo`）20枚 | 20 / 2 | 0.57〜0.76 / 0.83 | 25KB |
| `/title/houou/` | X `_400x400` 28枚 | 0 / 0 | 1以上 | 18KB |
| `/title/houou/42.html` | YouTube hqdefault（480×360 → 358×201 / 368×207）4枚・X 400 4枚 | 4 / 4 | 0.45 / 0.65 | hq 30KB・X 20KB |
| `/log/` | X の投稿の画像（pbs.twimg.com/media）30枚 | 0 / 0 | 1以上 | 230KB（30枚で 6.9MB） |
| `/r/` | YouTube sddefault 4枚・自前の webp 2枚（img/profile-img.webp・img/Mind_Games_…webp） | 0 / 0 | 1以上 | sd 45KB・webp 12KB / 107KB |
| `/calendar/` | X `_80x80`（→ 32px、候補の写真） | 1 / 0 | 0.83 / 1以上 | 2.7KB |

読み取り:

- 前提の「帰り道の一覧は `hqdefault` 480×360」は実物と違った。一覧のカードは `mqdefault`（320×180、`scripts/lib/wayhome.py` の `CARD_THUMB`）で、390 の幅では必要な幅（349×3 = 1047px）の 31% しかない。1280 でも 57%
- ヒーロー（`mj-video-hero-bg`）は YouTube の最大の `maxresdefault`（1280×720）を使っているが、縦長の枠（390×608）に cover で切り抜くため 0.39。大きい版は無いので、画像の取り替えでは直らない（枠の形の問題）
- X のプロフィール画像は `_400x400` が最大の版。最強戦の卓のページ（元が 110×110）と title/ の入口（元が 298×298）は、元の写真がそもそも小さく、URL の書き換えでは直らない
- X `_80x80` を 40px で出す所（順位表・pro/ のトップ・トップの最強戦の段）は 1280（倍率2）では足り、390（倍率3）でだけ 0.67

### 1b. YouTube のサムネイルの版（代表 20 本、`img.youtube.com`）

- 対象: 帰り道 4・プロテスト 3・Mつく 4・女流勉強会 3・live/ 6 の動画ID。`https://img.youtube.com/vi/<ID>/<大きさ>.jpg` と `https://img.youtube.com/vi_webp/<ID>/<大きさ>.webp` を GET し、状態・バイト・縦横を見た
  （YouTube は無い版に 120×90 の灰色画像を返すことがあるので縦横も確かめた）。`i.ytimg.com` はこのセッションでは止められるため使っていない（ページが使うのは `img.youtube.com`）
- JPEG: 20 本すべてで mqdefault 320×180・hqdefault 480×360・sddefault 640×480・maxresdefault 1280×720 があった
- WebP: 17 本はすべての大きさがあり、3 本（live/ の動画 UoK4lvx7rzc・s5Bg0uKbiBQ・fcIv_2-c-iM）は `vi_webp` が全部 404。WebP だけに替えると読めない動画が出る（JPEG への逃げ道が要る）
- WebP ÷ JPEG のバイト（17本の平均）: mqdefault 0.95・hqdefault 1.04・sddefault 0.56・maxresdefault 0.49。JPEG の平均は mq 17KB・hq 29KB・sd 74KB・maxres 199KB。
  小さい版では WebP にしても減らず、sd・maxres でだけ約半分になる
- hqdefault と sddefault は 4:3 の枠に 16:9 の絵が黒帯付きで入っている。16:9 の枠に cover で出せば黒帯は切れるが、絵として使える幅は hq 480・sd 640

### 2. 検索・候補・絞り込みの測定（本番、2026-12-11）

- 方法: Playwright（Chromium）で幅 390・`isMobile`・`hasTouch`（倍率2、iPhone の UA に `mj-internal` を足した）で開き、欄を `tap` して打ち、1.5秒後に候補を数えてスクリーンショットを撮り、
  1件目の候補の中心を `touchscreen.tap` して、URL・欄の値・候補の枠の状態を記録した。候補の中心の `elementFromPoint` が候補そのものかも見た（ほかの要素に覆われていないか）。
  キーボードは幅 1280 で、打つ → ↓ → Enter、打つ → ↓ → Esc を試した
- WebKit（iPhone の Safari のエンジン）は、このコンテナには入っていない（`/opt/pw-browsers` は Chromium だけ。入れることは新しい依存になるのでしていない）。iPhone の実機の動きはここからは検証できない

| 置き場所 | 作っているファイル | 指で選べるか（Chromium） | 候補の見た目 | 絞り込み＋文字で 0件 | ↓ / Enter / Esc | かなの読み |
|---|---|---|---|---|---|---|
| 共通のナビの AI 検索（全ページ） | `navbar.js`・`assets/nav.js`・`assets/top_ask.js` | 選べる（個別ページへ移る） | パネルの中の白い行 | 絞り込み無し | ↓で印・Enter で開く・Esc で候補だけ閉じる | 「かつまた」で勝又健志が出る |
| `/live/` | `scripts/generate_live_pages.py`・`assets/live.js` | 選べる（`?player=` へ絞る） | 結果のカードと同じ白い角丸のカード。見出しや影が無く、結果の1枚目に見える | 「おうらい」は絞り込み無しでも 0件（全文検索が読みを持たない。「桜蕾」なら 82件）。タイトル戦（桜蕾戦・鳳凰戦）＋「おうらい」も 0件 | ↓で印・Enter で選ぶ・Esc で候補だけ閉じる | 候補は出るが、結果の一覧は 0枚になり 0件の文も出ない（候補を出している間は文を出さない作り、#715） |
| `/pro/` | `scripts/generate_pro_pages.py`・`assets/pro.js` | 選べる（個別ページへ移る） | 白いカード（写真付き）。結果の表と同じ白 | 所属「沖縄」＋「勝又」で「0名・該当する選手はいません」。候補には絞り込みの外の勝又健志が出たまま | ↓で印・Enter で開く・Esc は欄を空にする | 出る |
| `/pro/compare/` | `assets/pro.js` | 選べる（`?a=`） | 白いカード | 絞り込み無し | ↓・Enter・Esc（欄を空に） | 測っていない |
| `/houou/players/`・`/ouka/players/`・`/jwrc/players/`・`/wrcr/players/` | `scripts/generate_houou_pages.py`・`assets/league.js` | 選べる（`?name=`） | 白いカード（写真付き） | 絞り込み無し | ↓・Enter で選ぶ・Esc は欄を空にして「最近見た選手」を出す | 出る（houou で確かめた） |
| `/saikyo/players/` | `scripts/generate_saikyo_pages.py`・`assets/saikyo.js` | 選べる（`?name=`） | 白いカード | 絞り込み無し | ↓・Enter・Esc（欄を空にして最近見た選手） | 測っていない |
| `/saikyo/vs/` | `assets/saikyo.js` | 選べる（`?name=`） | カードの下のリンクの並び | 絞り込み無し | ↓は無い（Tab で候補のリンクへ移る作り）・Enter で先頭を選ぶ・Esc で元に戻す | 「かつまた」は「該当する選手はいません」 |
| `/title/` | `scripts/generate_title_pages.py`・`assets/title.js` | 候補は「最近見た選手」だけ（履歴が無いと出ない。打つと一覧を絞る） | — | タイトル戦（リーチ麻雀世界選手権）＋「勝又」は勝又健志が残る（0件にならない） | 測れず（履歴が無いため） | 「かつまた」は「該当する選手はいません」 |
| `/log/` | `scripts/generate_log_pages.py`・`assets/log.js` | 選べる（候補はボタン。`?station=` へ絞る） | 白い行（種類・名前・件数） | 打つと `?tag=` の候補と結果が同時に出る | ↓は無い（Tab でボタンへ）・Enter は何もしない・Esc は欄を空にする | 測っていない |
| `/calendar/` | `scripts/generate_calendar_page.py`・`assets/calendar.js` | 候補ではなく選手の行を絞る | — | 絞り込み無し | — | 出る |
| 動画の一覧（`/wayhome/`・`/exam/`・`/mtsuku/`・`/study/`） | `scripts/lib/wayhome.py` ほか | 候補なし（カードを絞るだけ） | — | 絞り込み無し | — | 測っていない |

- 遅い端末の真似: CPU を 6 倍遅くして、候補が出てから 150ms・400ms・1500ms 後に押しても、live/・pro/・houou/players は選べた。ただし live/ は打つたびの再描画の長い処理が 612〜693ms（houou/players は 59〜74ms）あり、
  打っている間の手応えが重い
- live/ の見立て（直さない。LVP が直す）:
  1. **0件になるのは絞り込みとの重なりより、かなの読みが全文検索に効かないため。** iPhone で打っている途中（変換前のひらがな）では、候補（人名の索引は読みを持つ）だけが出て、下の結果は 0枚になり、0件の文も出ない。
     このとき画面に見えるのは候補の枠だけで、それが結果に見える。前提の「絞り込みと文字の両方で 0件」は、絞り込み無しでも起きる
  2. **候補が候補に見えない。** 候補の枠は結果のカードと同じ白い角丸で、見出し・影・区切りが無い（スクリーンショット live.png）。
     件数（「50件」「86件」）は絞り込みを無視した数で、タイトル戦を絞った後でも同じ数が出る（十段戦＋勝又で結果 17件に対し候補は 50件・86件）
  3. **「押せない」は Chromium では再現しなかった。** 候補の要素は他に覆われておらず、タップで選べる。WebKit 固有の動き（変換中の文字の確定の最初のタップで候補が作り直される、打つたびの 0.6秒級の再描画とタップが重なる など）が考えられるが、
     ここでは確かめられない。iPhone の実機で、変換を確定してから押すと選べるかを見れば切り分けられる
- 他の欄との差: 候補の作り（mousedown の preventDefault・click で選ぶ・blur から 150ms で閉じる）は live/・pro/・league.js・top_ask.js で同じ。live/ にだけある違いは、上の 1〜2（結果の一覧が打つたびに全文検索で入れ替わる・読みが効かない）と再描画の重さ
- Esc の動きが欄によって違う（AI 検索・live/ は候補だけ閉じる。pro/・houou 系・saikyo・log/ は欄を空にする）

### 3. まとめの方針

- 受け持ちの系列は、各ファイルの 2026-10 以降のコミットの Chat-Ref から取った（live.js・generate_live_pages.py・calendar.js は LVP、pro.js・league.js・generate_houou_pages.py は PRP、nav.js・top.js・top_ask.js は TOP、
  saikyo.js は SKD／TRP、title.js は TRP、log.js は LGN〈最後は 2026-11-15〉、動画の系統〈wayhome.py ほか〉は WHS・MTK・EXM〈最後は 2026-11-01〉で、決定により段4〈SRV〉が扱う）
- ファイル（ログと docs/decisions のほか）は変えていない

### 4. cloudflare へ入れた

- 作業ブランチへ push（5d4db20c49）。再 fetch して origin/cloudflare を取り込むと、docs/decisions/site-review.md の末尾で CHAT-1211-RSC-43 の節と衝突した（両方とも末尾への追記）。RSC-43 の節の後に SRV-31 の節を置いて両方を残した
- origin/cloudflare との差がログと決定だけであること、`git merge-base --is-ancestor origin/cloudflare HEAD` を確かめて `git push origin work/1211-srv:cloudflare`（d6e6b785d4）
- #734 に状態のコメント（issuecomment-7611132555）

## 報告

- 状態: 判断待ち
- ブランチ: work/1211-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1211-SRV-31.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-srv
- 確認用URL: なし
- マージ: ログと決定のみ（d6e6b785d4）
- issue: #734（着手中と状態のコメント）
- (a) 画像の表（粗い候補は 390 の数。1280 は `## 経過` の表）

| 系統 | 粗い候補（ページ） | 代表の例 | 直し方の案 | 受け持ち |
|---|---|---|---|---|
| 動画の一覧（帰り道・プロテスト・Mつく・女流勉強会） | 160（`/wayhome/` 46・`/exam/` 13・`/mtsuku/` 61・`/study/` 40）。1280 でも同じ 160 | mqdefault 320×180 を 349×196 に。割合 0.31（1280 は 0.57）。1枚 13〜24KB | `srcset`（mq 320w・sd 640w・maxres 1280w、`sizes` 付き）。maxres だけにすると 61枚で約 12MB。WebP は sd・maxres でだけ半分になり、3/20 本は WebP が無い | SRV（段4） |
| 動画のヒーロー（動画の各ページ・一覧の頭・最強戦の卓） | 9（`/wayhome/`・`/wayhome/0OPca1Bl5xk.html`・`/exam/`・`/exam/kzKMbbNvAcQ.html`・`/mtsuku/`・`/mtsuku/2FOsXsIqTAA.html`・`/study/`・`/study/1QVc_wj9T-c.html`・`/live/ourai/3/f.html`）+ 最強戦の卓 1（`/saikyo/2019/20190223-s1-a.html`、ABEMA） | maxres 1280×720 を 390×608 に cover。0.39（1280 は 0.51） | 大きい版は無い。直すなら枠の形（縦長に切り抜かない）。WebP（maxres で 0.49 倍）はバイトの節約になる | SRV（段4）。最強戦の卓は SKD |
| 動画の個別ページの関連カード | 1（`/mtsuku/2FOsXsIqTAA.html`） | mq を 198×111 に。0.54 | 一覧と同じ `srcset` | SRV（段4） |
| 動画の個別ページの出演者の写真 | 6（`/mtsuku/2FOsXsIqTAA.html` 4・`/study/1QVc_wj9T-c.html` 2） | X `_400x400` を 172px に。0.78 | X の最大は 400。原寸（末尾なし）なら大きいことがあるが、大きさが写真ごとに違い重い。このまま（1280 では足りる） | SRV（段4） |
| live/ の入口 | 33（`/live/`） | mq を 160×90 に。0.67（1280 は足りる） | `srcset`（mq 1x・hq か sd 2x 以上）。または表示のままにする | LVP |
| live/ の対局ページ | 27（`/live/ourai/3/f.html`: 関連カード 20・X 7） | mq を 334×188 に 0.32。X 400 を最大 0.65 | 関連カードは動画の一覧と同じ `srcset`。X はこのまま | LVP |
| live/ のタイトル戦ごとの一覧 | 0（`/live/ourai/`） | — | なし | LVP |
| 順位表の写真（鳳凰戦・女流桜花・WRC・WRC-R） | 240（`/houou/ranking/term-high/` 93・`/ouka/ranking/term-high/` 49・`/jwrc/ranking/round-plus-rate/` 49・`/wrcr/ranking/term-high/` 49） | X `_80x80` を 40px に。0.67（1280 は足りる）。1枚 3.2KB | `srcset="_80x80 1x, _200x200 2x"`（3倍で 1.67）。1枚 3KB → 10KB。最強戦と同じく 1x が読めないときに srcset を外す処理（assets/saikyo.js、#406）が要る | PRP |
| pro/ のトップ | 366（`/pro/`。全 845 枚中、読み込み済みの分） | X `_80x80` を 40px に。0.67 | 順位表と同じ `srcset`。845 枚あるので遅延読み込みのままにする | PRP |
| pro/ の個別 | 1（`/pro/ayumu.shikata.39/`） | X `_200x200` を 72px に。0.93 | `_400x400` を 2x 以上に。差は小さい | PRP |
| 選手の候補の写真（houou 系・calendar） | 2（`/houou/players/`・`/calendar/`） | X `_80x80` を 32px に。0.83 | 順位表と同じ `srcset`（共通の部品で直る） | PRP・LVP |
| トップ | 5（`/`） | 最強戦の段の X `_80x80` を 40px に。0.67 | 順位表と同じ `srcset` | TOP |
| 最強戦 | 9（`/saikyo/2019/20190223-s1-a.html` の選手の写真。ヒーローは上の行）。`/saikyo/2019/`・`/saikyo/ranking/games/` は 0 | X `_400x400` だが元が 110×110 しかない。0.22〜0.41 | URL では直らない（写真の元が小さい）。SNS ブックの写真を差し替えるか、このまま | SKD |
| title/ の入口 | 20（`/title/`）。1280 は 2 | X `_400x400` だが元が 298×298。0.57〜0.76 | URL では直らない。このまま | TRP |
| title/ の大会ページ | 4（`/title/houou/42.html`）。`/title/houou/` は 0 | YouTube hqdefault 480×360 を 358×201 に。0.45 | 動画の一覧と同じ `srcset`（sd・maxres）。`scripts/generate_title_pages.py` の `YOUTUBE_THUMB` | TRP |
| log/ | 0（`/log/`） | X の投稿の画像。1枚平均 230KB、30枚で 6.9MB | 粗さは無い。重さは段4 の測定の材料 | LGN（最後は 2026-11-15）→ SRV（段4） |
| r/ | 0（`/r/`） | sddefault・自前の webp | なし（`i.ytimg.com` の1枚と外部の1枚はここから読めず未測定） | RYO |
| 画像の無い系統 | 0（`/saikyo/`・`/houou/`・`/ouka/`・`/jwrc/`・`/wrcr/`・`/about/`・`/rh_results_detail.html`） | — | なし | — |

- (b) 検索の表

| 問題 | 当たる場所 | 原因 | 直し方の案 | 共通の部品で直せるか | 受け持ち |
|---|---|---|---|---|---|
| 候補が候補に見えない（結果のカードと同じ白い角丸） | live/・pro/・pro/compare/・houou 系の選手ページ・saikyo/players/・log/ | 新しい見た目で `.mj-houou-suggest` の影と枠を消した（`style.css` の後ろの方の上書き）。候補と結果が同じ色・同じ角丸で続く | 候補の枠に影か枠線を戻す、または枠の頭に「候補」の小見出しを置く | 直せる（`style.css` の `.mj-houou-suggest` 1か所。log/ は `.mj-log-suggest` 系） | SRV（#734 の見た目） |
| ひらがなで打つと結果が 0件になり、0件の文も出ない | live/（絞り込みの有無によらない） | 全文検索が読みを持たない。候補を出している間は 0件の文を出さない（#715） | 全文検索の索引に読みを足す、または候補が出ているときは「人の名前で絞るには候補を選ぶ」の一文を出す | 直せない（live/ 固有） | LVP |
| 候補の件数が絞り込みを無視する | live/（タイトル戦の絞り込み中）・pro/（所属で 0名でも候補が出る） | 候補は人名の索引の総数を出す | 絞り込み中は件数を出さない、または絞り込み後の数にする | 部分的（各ページの JS） | LVP・PRP |
| 指で押しても選べない（平野さんの iPhone） | live/（申告値。ほかのページは申告なし） | Chromium のスマホの設定では再現せず。WebKit 固有の動きの見立てはあるが、ここでは確かめられない | まず iPhone の実機で、変換を確定してから押すと選べるかを見て切り分ける | 未定（原因しだい。候補の作りは live/・pro/・league.js・top_ask.js で同じ） | LVP |
| 打つたびの再描画が重い | live/（CPU 6 倍遅くで 1回 0.6〜0.7秒。houou/players は 0.06秒） | 1007 枚のカードを打つたびに作り直す | 再描画を候補の後へ遅らせる、表示の枚数を絞る | 直せない（live/ 固有） | LVP |
| Esc の動きが欄で違う | 候補だけ閉じる: AI 検索・live/。欄を空にする: pro/・pro/compare/・houou 系・saikyo/players・saikyo/vs・log/ | 欄ごとに別々に作った | どちらかに揃える（WAI-ARIA の combobox は「候補を閉じ、閉じていれば欄を空に」） | 部分的（各 JS） | 各系列（TOP・LVP・PRP・SKD・LGN） |
| ↑↓で選べない | saikyo/vs（Tab で候補へ移る作り）・log/（候補はボタン、Enter も効かない） | 作りの違い（不具合ではない） | 揃えるなら combobox の形に | 部分的 | SKD・LGN |
| かなの読みで探せない | saikyo/vs・title/ | 選手の読みを索引に持たない | 索引に読みを足す（pro/ の search.json と同じ） | 部分的（索引の生成） | SKD・TRP |

- 判断が必要なこと:
  - 直す順。A: 候補の見た目（共通の CSS 1か所）→ live/ の 0件と押せない（LVP）→ 動画の一覧の `srcset`（段4）→ X `_80x80` の `srcset`（PRP・TOP）→ 残り / B: 動画の一覧の画像を先に（平野さんが最初に気づいたもの）→ 候補の見た目 → 残り。推奨は A（候補の見た目は1か所で 6 ページに効き、live/ の「分かりにくい」の半分を受け持つため）
  - 候補の見た目（白いカードで候補と分からない）を誰が直すか。A: SRV が #734 の段3の続きとして `style.css` で直す / B: LVP が live/ の修正と一緒に直す / C: 直さない。推奨は A（live/ だけでなく pro/・houou 系・saikyo・log/ にも当たる共通の規則のため）
  - LVP への伝言（live/ の検索）。A: 「0件は読みが効かないため（絞り込みとの重なりではない）・候補の件数が絞り込みを無視する・押せないは Chromium で再現せず iPhone の実機での切り分けが要る・再描画が重い」の4点を伝える / B: 押せない件だけ伝える。推奨は A
  - 動画の一覧の画像（段4）の直し方。A: `srcset`（mq 320w・sd 640w・maxres 1280w）で幅に合わせる（390 の倍率3 では maxres、1280 の倍率2 では sd を選ぶ）/ B: 全部 sddefault にする（390 で 0.61 に上がる、1枚 74KB）/ C: WebP を使う（sd・maxres で半分。WebP の無い動画が 3/20 本あり JPEG への逃げ道が要る）。推奨は A（C は A の後に足す）
  - PRP・TOP への伝言（X `_80x80` を 40px に出す所: 順位表 4 つ・pro/ のトップ・候補の写真・トップの最強戦の段）。A: `srcset` で 2x に `_200x200` を足すよう伝える（1x が読めないときの処理が要る）/ B: 1280 では足りるので伝えない。推奨は A（ただし急がない。0.67 は mq の 0.31 より軽い）
  - TRP への伝言（`/title/houou/42.html` 等の hqdefault）。A: 動画の一覧と同じ直し方を段4 の後に伝える / B: 伝えない。推奨は A
  - 直せない粗さ（最強戦の卓の写真〈元 110px〉・title/ の入口の写真〈元 298px〉・動画のヒーロー〈maxres を縦長に切り抜く〉）。A: このままにして記録だけ残す / B: ヒーローの枠の形を段4 で見直す。推奨は A（ヒーローは見た目の決定に関わるため、変えるなら別の指示で）
  - Esc の動きと↑↓の違いを揃えるか。A: 揃えない（記録だけ）/ B: combobox の形に揃える issue を立てる。推奨は A（指での操作に関わらず、急ぐ理由が無い）
- 未確認の項目:
  - iPhone（WebKit）で live/ の候補が押せない原因。このコンテナには WebKit が無く再現できない。平野さんが iPhone で、(1) 変換を確定してから候補を押す、(2) 変換中のまま押す、の2通りを試せば切り分けられる（LVP の作業の最初に）
  - `/r/` の `i.ytimg.com` の画像1枚と外部の画像1枚の割合（このセッションのネットワークで止められた。粗さの候補の可能性は低い）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a9c25bb7）: https://github.com/retroeater/mj-logs/tree/main/guide/a9c25bb7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

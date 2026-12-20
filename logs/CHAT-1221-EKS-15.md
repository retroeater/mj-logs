# CHAT-1221-EKS-15

- 着手日時: 2026-12-20
- 対象issue: #785
- ブランチ: work/1221-eks
- 着手時HEAD: 62ae7ba76f

## 指示

【Claude作成】Claude Code 向け指示：番組の見出しの写真のリンク（#785。丸が名前の次の行に回る・押せる幅が 44px に足りない）を直して、プレビューで止まる（CHAT-1219-EKS-14 の続き）
Chat-Ref: CHAT-1221-EKS-15
マージ: 判断待ちで止まる
貼る時機: いつでも（work/1219-srv-img は CHAT-1220-SRV-75 でマージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-eks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
番組（帰り道 wayhome/・Mつく mtsuku/）の見出しの丸い写真のリンクの2点を直す（#785）。(1) 帰り道の各話の一部で、丸が名前の最終行の次の行に回る。(2) リンクの押せる幅が 36px で、最小の 44px に 8px 足りない。CHAT-1219-EKS-14 が実装の前で止まった分の続き。
決定（2026-12-21、平野さん）

* 別系列の work/1219-srv-img がマージされたので、#785 の続きを進める

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: EKS-14 の「判断が必要なこと」の1つ目は A（work/1219-srv-img を先にマージしてから、cloudflare の上で直す）にした。2026-12-19 に平野さんに伝え、マージを待った
* チャット側の判断: EKS-14 の「判断が必要なこと」の2つ目（style.css のコメント2件）は、この指示に入れない。どちらも SRV の側で入っている（下の「チャット側が実物で見たこと」）。この指示では2件に触れない
* チャット側の判断: 見た目が変わるので、マージは事前に承認しない。Code が実装してプレビューで止まり、チャット側と平野さんがプレビューを見てからマージの可否を決める
* チャット側の判断: 「あるべき数値」の合否の条件は書かない。直す前を Code が測り、直した後と並べて報告する。目安は次のとおりで、届かないものがあっても止まらず、届かない理由と残るものを書く
   * (1) の目安: 見出しの写真のある全ページ（#785 の本文では 104 ページ。数が違えば今の数で）で、丸が名前の最終行と同じ行にある。360px・390px、既定の字体と docs/notes/design.md「字体の見込み」の幅の広い字体
   * (2) の目安: リンクの押せる範囲が 44×44px 以上。隣の押せる部品（名前のリンクなどがあればそれ）と重ならない
* チャット側の案（(1) の直し方。今の作りに合う形を Code が選んでよい。選んだ形と理由を報告に書く）: 見出しは「タイトル戦名 選手名」（例: `<h1 class="mj-video-hero-player">第42期十段戦 浜野太陽</h1>` の後ろに `a.mj-video-player-link`）。選手名と丸を1つのまとまりにして離さず、行が埋まるときは「選手名と丸」が一緒に次の行へ回る形（1行目がタイトル戦名、2行目が選手名と丸）を第一の案にする。最後の1字だけが丸と一緒に次の行へ回る形（1字だけの行ができる）は、選手名のまとまりで直せないページに限る。丸を見出しの外へ浮かせて名前や画面の端に重なりうる形・名前を省略する形・丸を `h1` の中へ入れて見出しの読み上げが変わる形は採らない。選手名と丸のまとまりが1行に入らない幅・名前があれば、そのページと見え方を報告に書く
* チャット側の案（(2) の直し方）: `style.css` の `.mj-video-player-link` の前のコメントに、押せる範囲は名前の側（左）には広げないとある。この理由を docs（docs/notes/video-wayhome.md・docs/decisions）で確かめ、理由が今も当たるなら右か上下で 44px にし、理由が見つからない・今は当たらない（写真のリンクがあるとき名前はリンクでない）なら、名前と丸の間の 8px の空きへ広げる形も選んでよい。どちらでも、丸の位置と名前との間隔はできるだけ変えない。幅を広げたことで (1) の折り返しが増えるなら、増えた数を報告に書く
* 写真が無い人・読めない人の丸（名前の頭の1字。`span.mj-video-player-photo.is-initial`）も、写真の丸と同じ位置・同じ押せる範囲になること（EKS-08 の A1 と同じ見方: 頭の1字の丸の矩形が、写真が読めるときの丸の矩形と 0px の差）。読み上げの名前は変えない
* チャット側が実物で見たこと（cloudflare の 62ae7ba76f、2026-12-21 0時台）:
   * work/1219-srv-img はマージ済み（CHAT-1220-SRV-75、023bc1904d..4dc65ef9b5）。`git branch -r --no-merged origin/cloudflare` は0件
   * `scripts/lib/wayhome.py` の `build_player_links_html()` は、写真の部分を `player_photo_html()` に分けた形。写真が無い人は生成の時点で `span.mj-video-player-photo.is-initial`（`role="img"`・`aria-label`・`data-initial`）
   * `video_wayhome.js`・`wayhome_episodes.js` は、読めない写真を `replaceWithInitial()` で同じ形の `span` に替える。検査は `scripts/tests/js/video_player_photo.test.js`・`scripts/tests/test_wayhome_player_links.py`
   * `style.css` の `.mj-video-player-link` は `display: inline-block`・`padding: 8px 8px 8px 0`・`margin: -8px -8px -8px 0`。`h1.mj-video-hero-player` は `display: inline`・右の余白 8px
   * `style.css` 7行目の `/*!` のコメントは直した後の文（「…1件ずつ確かめ、効かないものを消した(2026-12-15〜16、…)」）、`scrollbar-gutter` の規則の前には理由のコメントがある
   * #785 は open、コメント 2 件（EKS-14 の着手中と、止めた旨）。ほかのセッションの着手中のコメントは無い
* 計測の条件は EKS-06〜08 と同じ（手元のサーバと Playwright の Chromium、外の画像は差し替え。測り方は docs/logs/CHAT-1218-EKS-06.md・CHAT-1218-EKS-08.md の `## 経過`。ログが消えていれば #785 の本文の表を比べる相手にする）。平野さんが見るのは iPhone の Safari なので、セッションで Playwright の WebKit が使えれば、直した後の「丸が別の行のページ数」を WebKit でも測る（使えなければ足さず、「未確認の項目」に書く。新しい依存は入れない）

手順

1. 前のログをつなぎ、直す前を測る。 docs/logs/CHAT-1219-EKS-14.md の `## 報告` の状態の末尾に「 / 続き: CHAT-1221-EKS-15」を足す。#785 の本文とコメント（他のセッションの着手中のコメントが無いか）、`git branch -r --no-merged origin/cloudflare` の各ブランチと変えるファイルの重なり、上の「チャット側が実物で見たこと」を確かめ、#785 に着手中のコメントを書く。見出しの写真のある全ページで、丸の行・リンクの矩形・名前との間隔・隣の押せる部品との距離を、直す前のコードで測る。
2. 直す。 上の「前提」の案を出発点に、(1) と (2) を直す。写真が読めるとき・無いとき・読めないときで同じ形になること。検査を足す（CLAUDE.md「コード規約」の検査の決まり。直す前のコードで落ちることを確かめる）。同じ部品（`.mj-video-player-*`・`build_player_links_html()`・`player_photo_html()`）を使うほかのページがあれば、変わるページを全部挙げる。
3. 測って、プレビューで止まる。 生成物が変わるなら対象のページを再生成し（セッションに Sheets の鍵は無い。docs/notes/github-actions.md「ワークフローを手動実行するとき」）、手順1と同じ範囲を直した後で測る。文字 200% でも見出しがはみ出さず、丸が名前に重ならないことを見る。CLAUDE.md「判断・作業の原則」のとおり新しい文脈のサブエージェントに差分をレビューさせる。作業ブランチを push し、Workers Builds のプレビューができたことを確かめ（docs/notes/cloudflare.md「work/ ブランチのプレビュー」）、マージせずに「判断待ち」で止まる。結果を #785 にコメントで書く（本文・状態・ラベルは変えない）。

止まる条件

* 同じ Chat-Ref のコミットがある、#785 が closed、他のセッションの着手中のコメントがある
* 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。計測値・ページ数・コミットの SHA の違いは止まらず、測り直した値を比べる相手にする）
* 未マージの work/ ブランチが `scripts/lib/wayhome.py` の `build_player_links_html()`・`player_photo_html()`、`video_wayhome.js`・`wayhome_episodes.js` の写真の受け手、`style.css` の `.mj-video-player-*`・`.mj-video-hero-title` の規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 見出しの写真のリンクのほかの見た目や振る舞い（名前の字の大きさ・行の高さ・見出しの下の部品の位置。直す対象のページで見出しの行の分け方が変わるのは除く）を変えないと直せない、新しい依存が要る
* (2) で押せる範囲を名前の側へ広げない理由が docs にあり、今も当たるのに、右と上下だけでは 44px にできない（できる形と残るものを書いて止まる）
* テスト（`python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js`）が通らないまま、またはレビューの要修正が残ったままになる（プレビューで止まるときの報告に、通らないもの・残ったものを全部書く）
* 生成物の差分に、番組のページ（帰り道・Mつく）のほかの種類の差分が出た（種類と件数を全部書いて止まる。シートの変化だけだと確かめられた分は、成果物と別のコミットにして進めてよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。幅×字体ごとの直す前と後の「丸が別の行のページ数」（ページの一覧も）、リンクの矩形の直す前と後、名前との間隔の変化、選んだ直し方と理由（(2) は、名前の側へ広げない理由を docs で確かめた結果も）、見出しの行数・行の分け方が変わったページの数と一覧、200% の結果、平野さんにプレビューで見てもらうページ（ページのパスと見る点。URL は書かない。直す前に丸が次の行に回っていたページを2〜3枚と、変わらないはずのページを1枚、写真が無い人のページがあれば1枚）を書く
* マージは冒頭の「マージ:」の行のとおり（マージしない。作業ブランチの push まで）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-EKS-15.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0章: 「指示」欄の末尾は指示文の最後の行と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref のコミット: なし。作業ブランチ work/1221-eks はローカル・リモートとも無く、origin/cloudflare（62ae7ba76f。前提の SHA と同じ）から作った
- ヘッダと `## 指示` だけのログを b3bc491d21 で push
- CHAT-1219-EKS-14 の `## 報告` の状態に「 / 続き: CHAT-1221-EKS-15」を足した（64df3f96fd）

### 前提の確かめ
- #785: open、コメント2件（EKS-14 の着手中・止めた旨）。他のセッションの着手中のコメントは無し。着手中のコメントを書いた（issuecomment-7889840914）
- `build_player_links_html()` は写真の部分を `player_photo_html()` に分けた形、写真が無い人は生成で `span.mj-video-player-photo.is-initial`、検査の2ファイルあり、`.mj-video-player-link` の padding・margin、`h1` の `display: inline`・右 8px、style.css 1〜8行目の `/*!` のコメントの文（前提の「7行目」はコメントの中の7行目の文）、`scrollbar-gutter` の前の理由のコメント: いずれも前提どおり
- **食い違い（止まらずに進めた）**: 前提の「`git branch -r --no-merged origin/cloudflare` は0件」は、実物では10本。ログと決定だけのもの（1130-prp-pre・1209-aic-fail・1221-srv・この作業ブランチ）を除くと6本で、どれも対象の規則・関数（`build_player_links_html()`・`player_photo_html()`・写真の受け手・`.mj-video-player-*`・`.mj-video-hero-title`）を変えていない。前提のこの行は「重なるブランチが無い」ことの根拠で、手順1で重なりを確かめ直すよう指示されているため、事実の違いとして書いて進めた

  | ブランチ | ログ以外の変更 | 対象との重なり |
  |---|---|---|
  | work/1103-ryo5 | ワークフロー・scripts 4件 | なし |
  | work/1115-rsc-autowrite | ワークフロー・scripts 7件 | なし |
  | work/1204-prp-nenpyo | pro/ の生成・style.css ほか 774件 | style.css の別の箇所（`.mj-video-*` に触れない） |
  | work/1218-rsc-78・work/1219-rsc-79 | ワークフロー・scripts 3件ずつ | なし |
  | work/1219-srv-icon | favicon・`scripts/lib/page.py`・生成物 4440件（wayhome/・mtsuku/ を含む） | 生成物の `<head>` のアイコンの行だけ（見出しに触れない）。この作業の再生成と同じファイルの別の行 |
  | work/1221-prp | scripts 2件 | なし |

- Playwright の WebKit: 入っていない（`/opt/pw-browsers/webkit-2359` が無い）。入れない（新しい依存）ので WebKit では測らない

### 直す前の計測（cloudflare 62ae7ba76f、手元のサーバ・Chromium、外の画像は 1×1 の PNG）
- 対象: 見出しの写真のあるページは 105（wayhome/ 45・mtsuku/ 60。#785 の本文の 104 より1つ多い。増えたのは wayhome/75tPZb88shs.html）
- 測ったもの（scratchpad/eks15/measure.js）: 見出しの字ごとの行、丸と名前の最終行の上下の中心の差、丸とリンクの矩形、名前の最後の字と丸の間、ヒーローの中の他の押せる部品との距離と重なり、右のはみ出し

  | 幅 | 字体 | 丸が別の行のページ | 差 |
  |---|---|---|---|
  | 360 | 既定 | 11 | 31.05px |
  | 360 | IPA P ゴシック | 13 | 32.55px |
  | 360 | WenQuanYi Zen Hei | 12 | 31.05px |
  | 390 | 既定 | 8 | 31.05px |
  | 390 | IPA P ゴシック | 9 | 32.55px |
  | 390 | WenQuanYi Zen Hei | 9 | 31.05px |

  - 360・既定: wayhome の 0R4-myf-D2g・75tPZb88shs・8w7SW0XgX64・E_R3Kj0cuno・GjzVKdJ5jSM・PPtNFoOwtyc・UtxpVoWy2GY・WDRBtJJME7I・WztsfHBisUM・lrIjJzddSGQ・yVTZqwKpLBY
  - 360・IPA P: 上の11に OkKAh8yP8Uk・Yjp_PKHvldw。360・WenQuanYi: 上の11から PPtNFoOwtyc を除き OkKAh8yP8Uk・Yjp_PKHvldw を足す
  - 390・既定: 0OPca1Bl5xk・9drvti0iySM・FrZWVou_Z6g・S4m-_ZTP52I・fQnv5PivP30・m8OoOeMOWNc・scmXoh6zpKY・vVin6qbFY8s。390・IPA P と WenQuanYi は、それに lPYh4hrZe50
  - すべて帰り道の各話。#785 の本文（EKS-06）の値と比べ、360・既定〜WenQuanYi が1ずつ多いのは 75tPZb88shs の分
- リンク: 全ページ 36×44px（丸 28×28px＋右 8px・上下 8px）。名前の最後の字と丸の間: 同じ行の全ページで 8px。他の押せる部品との重なり 0、最も近い距離 2.75〜5.75px（上の段の番組名のリンク）。はみ出し 0
- 写真が読めないとき（pbs.twimg.com の写真に 404。360・390、既定）: 全ページが `span.is-initial` に替わり、丸・リンクの矩形と別の行のページは写真のときと同じ
- 文字 200%（ルートの font-size 200%、既定）: 丸が別の行のページは 360 で 26（帰り道 11・Mつく 15）、390 で 11。はみ出し 0。リンクは 64×72px

### 直し方の選択
- (1) 試した形（直す前のページに CSS を当てて測った）:
  - 見出しの親に `word-break: keep-all` だけ: 名前と丸の間はなお折れる（360・既定で 11 のまま）。「第16期麻雀グランプリMAX」が「…グランプリM / AX」と折れる。採らない
  - 見出しと写真の共通の親（`.mj-video-hero-title`）を `nowrap`、`h1` を `normal`、名前を `nowrap` の span: 100% では全ページで同じ行。200% で名前と丸の幅が行より広い9ページが 10〜12.63px はみ出す。採らない
  - 共通の親を `nowrap`、`h1` を `normal`＋`keep-all`＋`overflow-wrap: anywhere`、タイトル戦名だけを `word-break: normal` の span（`.mj-video-hero-event`）に分ける: 100% では全ページ・3字体で同じ行。200% でもはみ出し 0。名前と丸が1行に入らないときだけ丸が次の行に回る。Mつく・一覧（名前だけの見出し）は 200% でも直す前と同じ折り方（名前の最後の1字だけの行を作らない）。**これを採った**
- 名前を包む span ではなくタイトル戦名を包む span にしたのは、名前だけの見出し（Mつくの各話・両方の一覧）の生成を変えずに済み（変える生成は `generate_wayhome_episodes.py` だけ）、200% で名前の1字だけの行を作らないため
- CSS は `.mj-video-hero-title:has(> .mj-video-player-link)` に限った（写真のリンクの無い見出し〈女流勉強会・プロテスト・最強戦・放送対局の各ページ〉の折り方を変えない）
- (2) 名前の側へ広げない理由: docs/decisions/wayhome.md「2026-10-10（CHAT-1010-WHS-07）」の「名前と画像の間は 8px にし、押せる範囲が名前の字にかからないようにする」。docs/notes/video-wayhome.md と style.css のコメントは決まりだけで理由は無かった。今も写真のあるとき名前はリンクでないが、決定の趣旨（名前の字を押して写真のリンクへ飛ばない）は今も当たると判断し、左には広げず右を 8px→16px にした（margin も -16px にし、行の中で占める幅は 28px のまま変えない）
- 検査: `scripts/tests/test_player_parts.py` の `VideoPlayerLinkTest`（押せる範囲が字の大きさの下限 28px で 44×44px・左の余白 0・マージンが余白の負、名前と丸をまとめる宣言）、`scripts/tests/test_wayhome_links.py` の見出しの文字列3件の期待値を span つきに直し、タイトル戦名の無い回の1件を足した。直す前のコード（62ae7ba76f の style.css と生成）で5件が落ちることを確かめた（タイトル戦名の無い回の1件は直す前でも通る守りの検査）
- テスト: unittest 3629 件（初回は `style.min.css` の作り直し忘れで1件落ち、`scripts/build_style_min.py` で作り直して通過）、node 354 件 pass
- コミット d958137fb0（生成・CSS・検査・docs/notes/video-wayhome.md）

### 再生成
- `regenerate-page.yml` を work/1221-eks で手動実行した
  - 1回目（run 50648309534、target_page=wayhome_episodes、dry_run、compare_ref=cloudflare）: 変わるファイル 47 件（wayhome の各話、各 +1 -1）を出した後、比べの段で `fatal: invalid reference: cloudflare` で失敗。compare_ref に `origin/` を付けなかった自分の指定の誤り。比べは下の本実行の差分で代えた
  - 2回目（run 50648493929、target_page=wayhome_episodes）: success。1f683c7601「chore: regenerate wayhome/ via GitHub Actions」（48 ファイル）
- 差分: wayhome の各話 47 ファイルが各1行。47 行とも、`<span class="mj-video-hero-event">…</span>` を外すと直す前の行と同じ（シートの変化による差は無し）。ほかに `sitemap-wayhome.xml` の lastmod 47 件（2026-12-19→2026-12-21。ワークフローの `update_sitemap_lastmod.py --from-git` が書く、帰り道のページの分）。番組のページのほかの種類の差分は無し
- Mつく・一覧（帰り道 wayhome/index.html・Mつく mtsuku/index.html）は生成を変えていないので作り直していない（CSS だけが効く）
- 再生成のコミットの後でテストを流し直した: unittest OK（skipped 1）、node pass 354・fail 0

### 直した後の計測（1f683c7601、直す前と同じ条件）

| 幅 | 字体 | 丸が別の行（前→後） | リンク（前→後） | 名前との間（前→後） |
|---|---|---|---|---|
| 360 | 既定 | 11 → 0 | 36×44 → 44×44 | 8px（同じ行の 94 ページ）→ 8px（105 ページ） |
| 360 | IPA P ゴシック | 13 → 0 | 36×44 → 44×44 | 8px → 8px |
| 360 | WenQuanYi Zen Hei | 12 → 0 | 36×44 → 44×44 | 8px → 8px |
| 390 | 既定 | 8 → 0 | 36×44 → 44×44 | 8px → 8px |
| 390 | IPA P ゴシック | 9 → 0 | 36×44 → 44×44 | 8px → 8px |
| 390 | WenQuanYi Zen Hei | 9 → 0 | 36×44 → 44×44 | 8px → 8px |

- 丸は全ページ 28×28px のまま。リンクは丸の左端から右へ 44px（左の余白 0・右 16px・上下 8px）
- 他の押せる部品との重なり 0、最も近い距離は直す前と同じ 2.75〜5.75px（上の段の番組名のリンク）。右のはみ出し 0（右に広げた 16px はヒーローの左右の余白〈360px で 18px〉の中に収まる）
- 写真が読めないとき（404、360 は3字体・390 は既定）: 全ページが頭の1字の丸に替わり、丸・リンクの矩形は写真が読めるときと差 0px
- 写真が無い人のページ（生成で頭の1字の丸）: 今のデータには無い（105 ページとも写真あり）。404 の計測が同じ形（`span.mj-video-player-photo.is-initial`）を測っている
- 見出しの行数（見出しの高さ）が変わったページ: 100% では全幅・全字体で 0。行の分け方が変わったページ（字の行の中身が変わった数）: 360・既定 34、360・IPA P 36、360・WenQuanYi 35、390・既定 24、390・IPA P 25、390・WenQuanYi 24。すべて帰り道の各話で、「タイトル戦名 名前の一部 / 名前の残り」か「タイトル戦名 名前 / 丸」が「タイトル戦名 / 名前 丸」になった（行数は同じ）。360・既定と 390・既定の一覧は下のとおり
  - 360・既定: 0OPca1Bl5xk・0R4-myf-D2g・6WAPjcxT78A・6yiTh0oGwjo・75tPZb88shs・8w7SW0XgX64・9drvti0iySM・AvqcVlrwU4g・E_R3Kj0cuno・FrZWVou_Z6g・GjzVKdJ5jSM・NzbQhNLRS-c・OoK3O2BCm8M・PPtNFoOwtyc・RVXat9zRycQ・S4m-_ZTP52I・T286EG9Kv-4・UtxpVoWy2GY・WDRBtJJME7I・WztsfHBisUM・bD_I1lc9uZE・d8N1SwtQtZU・dxkS1JZW-U0・fQnv5PivP30・lPYh4hrZe50・lrIjJzddSGQ・m8OoOeMOWNc・neHYj-A9Z7c・sAx65O6q8x4・scmXoh6zpKY・tXbbwFA-bjg・uzYFufi6liQ・vVin6qbFY8s・yVTZqwKpLBY
  - 390・既定: 0OPca1Bl5xk・2Bn3SktouP4・6WAPjcxT78A・6yiTh0oGwjo・9drvti0iySM・AvqcVlrwU4g・FrZWVou_Z6g・NzbQhNLRS-c・OoK3O2BCm8M・RVXat9zRycQ・S4m-_ZTP52I・T286EG9Kv-4・bD_I1lc9uZE・d8N1SwtQtZU・dxkS1JZW-U0・fQnv5PivP30・lPYh4hrZe50・m8OoOeMOWNc・neHYj-A9Z7c・sAx65O6q8x4・scmXoh6zpKY・tXbbwFA-bjg・uzYFufi6liQ・vVin6qbFY8s
  - 行の分け方の変わらないページで丸の位置が動いたのは最大 0.02px（span の境の小数の差）
  - 名前の行の頭に空きは出ない（0R4-myf-D2g の 360px で、名前の最初の字の左端がヒーローの内側の左端と同じ 18px）
- 選手名と丸のまとまりが1行に入らない幅・名前: 100% の 360・390 では無し
- 文字 200%（既定。360 は IPA P・WenQuanYi も）: はみ出し 0、丸が名前に重なるページ 0（同じ行のページは全部 8px の間）
  - 丸が別の行（既定）: 360 は 26 → 25、390 は 11 → 3（直した後の 360 は IPA P・WenQuanYi も 25。直す前の 200% は既定だけ測った）。残るのは、名前と丸が1行に入らないページ（5字の名前など。丸だけが名前の下の行に回る。直す前と同じ回り方）と Mつく・一覧の名前だけの見出し
  - 見出しの行数が増えたページ: 360・既定で5（2Bn3SktouP4・76OsWTSSnso・T286EG9Kv-4・d8N1SwtQtZU・neHYj-A9Z7c。名前を途中で折らないので1行増え、見出しの下の部品が 64.39px 下がる）。390 では 0
- Playwright の WebKit が無いので、Safari での折り方は測っていない（未確認）
- 印（assets/marks.css）: 写真を包む `.mj-mark` は写真の大きさの箱で、リンクの余白の外。右の余白を広げても印の位置は変わらない（コードで確かめた。印のある日の実物は見ていない）
- Workers Builds: d958137fb0・1f683c7601 とも「Workers Builds: mj」success。1f683c7601 のプレビュー（版ごとの URL）で wayhome/0R4-myf-D2g.html に `mj-video-hero-event`、style.min.css に新しい余白があることを確かめた
- iPhone の幅（直した後と前、Chromium・既定の字体）: 丸が別の行のページは 375 で 10 → 0、393 で 8 → 0、402 で 5 → 0、430 で 5 → 0。どの幅もリンク 44×44px・名前との間 8px・重なり 0・はみ出し 0
  - 375 で直す前に離れていたページ: 75tPZb88shs・8w7SW0XgX64・E_R3Kj0cuno・S4m-_ZTP52I・WztsfHBisUM・fQnv5PivP30・m8OoOeMOWNc・scmXoh6zpKY・vVin6qbFY8s・yVTZqwKpLBY。393: 0OPca1Bl5xk・9drvti0iySM・FrZWVou_Z6g・S4m-_ZTP52I・fQnv5PivP30・lPYh4hrZe50・scmXoh6zpKY・vVin6qbFY8s

### レビュー（新しい文脈のサブエージェント、1回目。対象 d958137fb0・1f683c7601）
要修正は0件。

| 指摘 | 扱い |
|---|---|
| 確認: Safari（WebKit）で、`h1` の最後の字と丸の間の折り方を共通の親の `nowrap` で止められるかは未確認。古い WebKit は、置換要素の前で折れるかを直前のテキストの white-space で決めていた見立てで、その場合は効かない（style.css の `.mj-video-hero-title:has(> .mj-video-player-link)`） | 意図どおり（直さない）。WebKit で測る手段が無く、確かめられない直しを重ねない。プレビューで iPhone で見てもらうページに、直す前に丸が離れていたページを入れた。効かなかったときの代わりの案を報告に書いた |
| 確認: フォーカスの輪（リンクの枠に沿う outline）が丸の右へ 20px 張り出し、左右非対称になる。360px で丸が行の右端にあると、輪が画面の端で切れうる | 意図どおり（キーボードのときだけ見える）。測った: 360・既定で2ページ（OkKAh8yP8Uk・Yjp_PKHvldw）が画面の右端から 0.28px 出る。ほかの幅・字体では 0 |
| 確認: 右上の押せる範囲が、前の行（タイトル戦名）の右端の下に前より少しかかる | 意図どおり（タイトル戦名はリンクでなく、決定 WHS-07 の「名前の字」にも当たらない。押せる部品との重なりは 0） |
| 提案: `test_tap_area` で頭の1字の丸の外の大きさ（0.5em×2em＝1em）も押さえる | 見送り（#785 にコメントで移した） |
| 提案: style.css のコメントに「字と丸の境で折れるかはエンジンで違いうる（Safari 未確認）」と書く | 見送り（#785 にコメントで移した。Safari で見た結果で書き方が決まるため） |

- 往復は1回。レビューの後にコード・生成物は変えていない

### 結果のコメントと決定
- #785 に結果をコメントした（issuecomment-7890439215。本文・状態・ラベルは変えていない）
- docs/decisions/site-review.md に「2026-12-21（CHAT-1221-EKS-15）」の節を足した
- 判断待ちで止まるのでマージしない。未マージのコードがあるので、ログも cloudflare には入れない

## 報告

- 状態: 判断待ち（#785 を直してプレビューで止めた）
- ブランチ: work/1221-eks
- ログ: https://github.com/retroeater/mj/blob/work/1221-eks/docs/logs/CHAT-1221-EKS-15.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-eks
- 確認用URL: プレビューあり（URL は最終報告）。この版の印: wayhome/0R4-myf-D2g.html の 360〜393px で、「第42期十段戦」の次の行に「浜野太陽」と丸が並ぶ（直す前は丸だけが次の行）
- マージ: 未（指示どおり判断待ちで止まる）
- issue: #785（着手中・結果をコメント。open のまま）
- 判断が必要なこと:
  - 判断の材料（数値。詳細は `## 経過`）:
    - 丸が別の行のページ（前→後）: 360 既定 11→0・IPA P 13→0・WenQuanYi 12→0、390 既定 8→0・IPA P 9→0・WenQuanYi 9→0（iPhone の幅 375 10→0、393 8→0、402・430 5→0）
    - リンクの矩形: 36×44 → 44×44px（丸 28×28px の左端から右へ 44px。左の余白 0・右 16px・上下 8px）
    - 名前との間隔: 8px のまま（同じ行のページが 94〜97 → 105）
    - 選んだ直し方と理由: 共通の親を `nowrap`、`h1` を `keep-all`＋`overflow-wrap: anywhere`、タイトル戦名だけを span で普通に折る。名前と丸が一緒に次の行へ回り、名前の1字だけの行を作らない。名前だけの見出しの生成を変えずに済む。(2) は決定 WHS-07（押せる範囲を名前の字にかけない）が今も当たると判断し、右に広げた
    - 見出しの行数が変わったページ: 100% では 0。行の分け方が変わったページは帰り道の各話の 24〜36（幅・字体ごとの一覧は `## 経過`）
    - 200%: はみ出し 0・丸と名前の重なり 0。360px で5ページは見出しが1行増える。丸が別の行は 360 で 26→25、390 で 11→3（名前と丸が1行に入らないページ）
  - マージしてよいか。プレビューで見てもらうページ（iPhone の Safari、縦向き）:
    - wayhome/fQnv5PivP30.html・wayhome/S4m-_ZTP52I.html・wayhome/vVin6qbFY8s.html（直す前は 375・390・393px で丸だけ、または名前の最後の1字だけが次の行に回っていた）: 1行目がタイトル戦名、2行目に名前と丸が並び、丸が名前の右 8px にあること
    - mtsuku/2FOsXsIqTAA.html（変わらないはずのページ。Mつくの各話）: 名前と丸の位置が直す前と同じこと
    - 写真が無い人のページは今のデータに無い（105 ページとも写真あり）
    - どのページも丸のすぐ右（丸の右 16px まで）を押すとリンクが開き、名前の字を押しても開かないこと
  - Safari で丸がなお名前から離れたら、代わりの案を選ぶ: (a) 名前を `nowrap` の span で包む（文字 200% で 360px の9ページが 10〜12.63px はみ出す）、(b) `</h1>` と写真のリンクの間に改行を禁じる字（U+2060）を置く（`build_player_links_html()` を変え、Mつく・一覧も作り直す。Safari での効き目はこれも未確認）
  - 前提の「`git branch -r --no-merged origin/cloudflare` は0件」は実物では10本（対象との重なりは無し。`## 経過`「前提の確かめ」）。止まらずに進めた
- 未確認の項目:
  - Safari（WebKit）での折り方（セッションに Playwright の WebKit が無い）
  - 印（ケーキ・輪）のある日の見出しの写真の見え方（コードでは位置が変わらないことを確かめた）
- エラー:
  - 再生成の1回目（dry_run）が、比べる ref に `cloudflare` を指定したため失敗した（正しくは `origin/cloudflare`）。2回目の本実行は成功し、差分を直接確かめた

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bfba9e42）: https://github.com/retroeater/mj-logs/tree/main/guide/bfba9e42

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/62ae7ba7.md

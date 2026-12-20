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

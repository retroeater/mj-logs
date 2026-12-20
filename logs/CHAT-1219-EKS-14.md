# CHAT-1219-EKS-14

- 着手日時: 2026-12-19
- 対象issue: #785, #779
- ブランチ: work/1219-eks
- 着手時HEAD: 686e97802a

## 指示

【Claude作成】Claude Code 向け指示：実機の確かめが済んだ #779 を閉じ、番組の見出しの写真のリンク（#785。丸が名前の次の行に回る・押せる幅が 44px に足りない）を直して、プレビューで止まる

Chat-Ref: CHAT-1219-EKS-14

マージ: 判断待ちで止まる

貼る時機: いつでも（CHAT-1219-EKS-13 はマージ済み）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1219-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-eks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
番組（帰り道 wayhome/・Mつく mtsuku/）の見出しの丸い写真のリンクの2点を直す（#785）。(1) 帰り道の各話の一部で、丸が名前の最終行の次の行に回る。(2) リンクの押せる幅が 36px で、最小の 44px に 8px 足りない。あわせて、実機の確かめが済んだ #779 を閉じる。

### 決定（2026-12-19、平野さん）
- #779 は iPhone の Safari で問題なし（2026-12-19 22:41、平野さんの申告。頼んだページは houou/players/・pro/・pro/compare/・live/・saikyo/vs/・houou/forecast/、見る点はキーボードを出したまま候補の一番下まで送れること・下の部品を押すと候補が閉じること）。閉じてよい

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: #785 を直すこと自体は、2026-12-18 の決定（丸が次の行に回る件は #783 では直さず新しい issue にする。docs/decisions/site-review.md の CHAT-1218-EKS-07・08 の節）の続きとして、チャット側が次の指示に置いた。見た目が変わるので、マージは事前に承認しない。Code が実装してプレビューで止まり、チャット側と平野さんがプレビューを見てからマージの可否を決める
- チャット側の判断: 「あるべき数値」の合否の条件は書かない。直す前を Code が測り、直した後と並べて報告する。目安は次のとおりで、届かないものがあっても止まらず、届かない理由と残るものを書く
  - (1) の目安: 見出しの写真のある全ページ（#785 の本文では 104 ページ。数が違えば今の数で）で、丸が名前の最終行と同じ行にある。360px・390px、既定の字体と docs/notes/design.md「字体の見込み」の幅の広い字体
  - (2) の目安: リンクの押せる範囲が 44×44px 以上。隣の押せる部品（もう1つの写真のリンク・名前のリンクがあればそれ）と重ならない
- チャット側の案（(1) の直し方。今の作りに合う形を Code が選んでよい。選んだ形と理由を報告に書く）: 名前の最後の1字（か最後の語）と丸を離さない形にし、行が埋まるときは最後の字と丸が一緒に次の行へ回るようにする。丸だけを絶対配置で浮かせる形・名前を省略する形は採らない
- チャット側の案（(2) の直し方）: `style.css` の `.mj-video-player-link` の前のコメントにあるとおり、押せる範囲は名前の側（左）には広げない作りになっている。見た目（丸の位置・名前との間隔）をできるだけ変えずに 44px にする形を選ぶ。幅を広げたことで (1) の折り返しが増えるなら、増えた数を報告に書く
- 写真が読めないときの丸（名前の頭の1字。#783 で直した）も、同じ位置・同じ押せる範囲になること（EKS-08 の A1 と同じ見方: 差し替えた丸の矩形が、写真が読めるときの丸の矩形と 0px の差）。読み上げの名前は変えない
- 対象の作り（#785 の本文と EKS-04〜08 のログから。チャット側は今の実物を見ていない。手順1で Code が確かめる）: 見出しは `h1` を `display: inline` にして、後ろに写真のリンク `a.mj-video-player-link`（inline-block）を続ける。生成は `scripts/lib/wayhome.py` の `build_player_links_html()`、JS は一覧が `video_wayhome.js`・各話が `wayhome_episodes.js`
- チャット側が実物（cloudflare の 686e978、2026-12-19 22時台）で見たこと: #779 は open でコメント 6 件、#785 は open でコメント 0 件
- 計測の条件は EKS-06〜08 と同じ（手元のサーバと Playwright の Chromium、外の画像は差し替え。測り方は docs/logs/CHAT-1218-EKS-06.md・CHAT-1218-EKS-08.md の `## 経過`。ログが消えていれば #785 の本文の表を比べる相手にする）

## 手順
1. **#779 を閉じ、直す前を測る。** #779 に、実機の確かめの結果（上の「決定」）をコメントで書いて閉じる（「状況:」ラベルが付いていれば外す。残る作業が本文・コメントに無いことを確かめ、あれば閉じずに報告に書く。EKS-13 のコメントの「残るもの」は平野さんが聞いたうえで認めたもので、残る作業に数えない）。#785 の本文とコメント（他のセッションの着手中のコメントが無いか）、`git branch -r --no-merged origin/cloudflare` の各ブランチと変えるファイルの重なりを確かめ、#785 に着手中のコメントを書く。見出しの写真のある全ページで、丸の行・リンクの矩形・名前との間隔・隣の押せる部品との距離を、直す前のコードで測る。
2. **直す。** 上の「前提」の案を出発点に、(1) と (2) を直す。写真が読めるとき・読めないときの両方で同じ形になること。検査を足す（CLAUDE.md「コード規約」の検査の決まり。直す前のコードで落ちることを確かめる）。同じ部品（`.mj-video-player-*`）を使うほかのページがあれば、変わるページを全部挙げる。
3. **測って、プレビューで止まる。** 生成物が変わるなら対象のページを再生成し（セッションに Sheets の鍵は無い。docs/notes/github-actions.md「ワークフローを手動実行するとき」）、手順1と同じ範囲を直した後で測る。文字 200% でも見出しがはみ出さず、丸が名前に重ならないことを見る。CLAUDE.md「判断・作業の原則」のとおり新しい文脈のサブエージェントに差分をレビューさせる。作業ブランチを push し、Workers Builds のプレビューができたことを確かめ（docs/notes/cloudflare.md「work/ ブランチのプレビュー」）、マージせずに「判断待ち」で止まる。結果を #785 にコメントで書く（本文・状態・ラベルは変えない）。

## 止まる条件
- 同じ Chat-Ref のコミットがある、#785 が closed、他のセッションの着手中のコメントがある
- 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。計測値・ページ数の違いは止まらず、測り直した値を比べる相手にする）
- 未マージの work/ ブランチが `scripts/lib/wayhome.py` の `build_player_links_html()`、`video_wayhome.js`・`wayhome_episodes.js` の写真の受け手、`style.css` の `.mj-video-player-*` の規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 見出しの写真のリンクのほかの見た目や振る舞い（名前の字の大きさ・行の高さ・見出しの下の部品の位置）を変えないと直せない、新しい依存が要る
- テスト（`python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js`）が通らないまま、またはレビューの要修正が残ったままになる（プレビューで止まるときの報告に、通らないもの・残ったものを全部書く）
- 生成物の差分に、番組のページ（帰り道・Mつく）のほかの種類の差分が出た（種類と件数を全部書いて止まる。シートの変化だけだと確かめられた分は、成果物と別のコミットにして進めてよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。幅×字体ごとの直す前と後の「丸が別の行のページ数」、リンクの矩形の直す前と後、名前との間隔の変化、選んだ直し方と理由、見出しの行数が変わったページの数、200% の結果、平野さんにプレビューで見てもらうページ（ページのパスと見る点。URL は書かない。直す前に丸が次の行に回っていたページを2〜3枚と、変わらないはずのページを1枚）を書く
- マージは冒頭の「マージ:」の行のとおり（マージしない。作業ブランチの push まで）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-EKS-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0章: ログの「指示」欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref のコミット: なし。`EKS` は既存の識別子の続き
- 作業ブランチ: work/1219-eks はローカル・リモートとも無かったので、origin/cloudflare（686e97802a）から作った
- ヘッダと `## 指示` だけのログを 552c29a422 で push

### #779
- open・コメント6件で前提と一致。本文・コメントに残る作業は無かった（コメントは着手中・結果・止まった旨・マージの報告。EKS-13 の「残るもの」は認められたもので数えない）
- 実機の確かめの結果（決定）をコメントして閉じた（issuecomment-7868251119、closed/completed）。ラベルは分野・対象だけで「状況:」は無し

### #785
- open・コメント0件で前提と一致。他のセッションの着手中のコメントは無し
- 着手中のコメントを書いた（issuecomment-7868251490）
- 測り方の出どころ: docs/logs/CHAT-1218-EKS-06.md・CHAT-1218-EKS-08.md は残っている

### 未マージのブランチと変えるファイルの重なり
`git branch -r --no-merged origin/cloudflare` は13本。変えるファイル（`scripts/lib/wayhome.py`・`video_wayhome.js`・`wayhome_episodes.js`・`style.css`）との重なり:

| ブランチ | 重なるファイル | 該当の箇所 |
|---|---|---|
| origin/work/1204-prp-nenpyo | style.css | `.mj-video-player-*` には触れていない（別の箇所） |
| origin/work/1215-prp | style.css | 同上 |
| origin/work/1219-lgs | style.css | 同上 |
| origin/work/1219-srv-img（CHAT-1219-SRV-70・73、判断待ち） | wayhome.py・video_wayhome.js・wayhome_episodes.js・style.css | 下のとおり。止まる条件に当たる |

work/1219-srv-img の差分（`git diff origin/cloudflare...origin/work/1219-srv-img`、先端 9cef3bddbc）:
- `scripts/lib/wayhome.py` の `build_player_links_html()`: 写真の `<img>` を新しい `player_photo_html()` に移し、写真が無い人（SNS ブックがまだ取っていない人）を `/img/avatar.svg` の `<img>` から `<span class="mj-video-player-photo is-initial" data-initial=… role="img" aria-label=…>` に替えている。`AVATAR_URL` を消している（2026-12-19 の `img/avatar.svg` の決定〈CHAT-1219-SRV-69 の節〉の実装）
- `video_wayhome.js`・`wayhome_episodes.js` の写真の受け手: `error` の受け手の後半を `useFallback()` に切り出し、受け手を置く前に壊れた画像を拾うループを `img[data-initial]` だけから `img[data-initial], img[data-fallback]` に広げている（`replaceWithInitial()` 自体は変えていない）
- `style.css`: `.mj-video-player-*` の規則は変えていない（別の箇所）
- 番組のページ（wayhome/・mtsuku/）の生成物も110ファイル変えている

止まる条件「未マージの work/ ブランチが `build_player_links_html()`、写真の受け手を変えている」に当たる。#785 の (1) は名前の最後の字と丸を離さない形にするので、見出しの写真の部品（`build_player_links_html()` の出力か、その前の名前の組み立て）を変える見込みが高く、同じ行で衝突する。また、指示の「写真が読めないときの丸も同じ位置・同じ押せる範囲」は、SRV-70 で写真が無い人の形が `<img>` から `<span>` に変わるので、どちらの形を相手に測るかがマージの順で変わる。

ここで止めた。直す前の計測・コードの変更はしていない（手順1の計測は未実施）。#785 に、重なりと進め方の案をコメントした（issuecomment-7868287647）。

### 決定の記録
- docs/decisions/site-review.md に「2026-12-19（CHAT-1219-EKS-14）」の節を足した

### ログと決定を cloudflare へ
- 差はログと決定だけなので、マージしない指示のログの手順で入れた。最初の確かめで origin/cloudflare が他のセッションの push で進んでいたため、`git merge origin/cloudflare` で取り込み（衝突なし）、作業ブランチへ push してから確かめ直した
- push の範囲: 06a865247d..a0595dcc05（work/1219-eks -> cloudflare）。この版のログは追いの push で入れる

## 報告

- 状態: 判断待ち（止まる条件に当たり、#785 の実装の前で止めた。#779 は閉じた） / 続き: CHAT-1221-EKS-15
- ブランチ: work/1219-eks
- ログ: https://github.com/retroeater/mj/blob/work/1219-eks/docs/logs/CHAT-1219-EKS-14.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-eks
- 確認用URL: なし（コードを変えていない）
- マージ: 未（指示どおり。コードの変更は無く、ログと決定だけを cloudflare へ入れた: 06a865247d..a0595dcc05 と追いの push）
- issue: #779（決定をコメントして閉じた）、#785（着手中と、止めた旨をコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  - 未マージの work/1219-srv-img（CHAT-1219-SRV-70・73、判断待ち）が `build_player_links_html()` と、video_wayhome.js・wayhome_episodes.js の写真の受け手を変えている（`## 経過`「未マージのブランチと変えるファイルの重なり」）。#785 をどう進めるか:
    - A（推奨）: work/1219-srv-img を先にマージしてから、#785 を cloudflare の上で直す。写真が無い人も読めない人も同じ `span.is-initial` になった後なので、「読めるとき・読めないときで差 0px」の検査を1つの形で書ける
    - B: #785 を work/1219-srv-img の先端から分けたブランチで直す（SRV-70 のマージを待たずに進められるが、SRV-70 の判断の結果で作り直すことがある）
    - C: 今の cloudflare の上で直し、後からマージする側が `build_player_links_html()` の衝突を解く
  - #785 を直すと style.css の宣言を変えるので、決定の「次に style.css の宣言を変える指示で一緒に直す」2件（7行目の `/*!` のコメント〈CHAT-1219-SRV-69 の節〉、`scrollbar-gutter` の理由のコメント〈CHAT-1219-SRV-72 の節〉）を #785 の指示に入れるか。SRV-70 も style.css を変えているので、そちらで入るかもしれない
- 未確認の項目:
  - #785 の直す前の計測（手順1の後半）。進め方が決まった後の指示で、その時点の cloudflare で測る
- エラー: なし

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

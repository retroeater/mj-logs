# CHAT-1223-EKS-17

- 着手日時: 2026-12-23
- 対象issue: #785
- ブランチ: work/1221-eks
- 着手時HEAD: c6b71d9917

## 指示

【Claude作成】Claude Code 向け指示：番組の見出しの丸い写真が Safari で名前の次の行に回るのを、改行を禁じる字（U+2060）で直し、WebKit でも測ってプレビューで止まる（#785、CHAT-1223-EKS-16 の続き）

Chat-Ref: CHAT-1223-EKS-17

マージ: 判断待ちで止まる

貼る時機: いつでも（CHAT-1223-EKS-16 は判断待ちで止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1221-eks を続けて使う（CHAT-1223-EKS-16 が止めた #785 の直しに足すため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
番組の見出しの丸い写真が、Safari（WebKit）で名前の次の行に回るのを直す（#785 の (1)）。CHAT-1223-EKS-16 の「判断が必要なこと」の案 A を work/1221-eks に足し、プレビューで止まる。

### 決定（2026-12-23、平野さん）
- #785 の (1) は、EKS-16 の案 A（今の直しに加え、名前と丸の間に改行を禁じる字〈U+2060〉を置く）で直す

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 2026-12-23 03:25 の「iPhone の Safari で問題なし、マージ可」（EKS-16 の「決定」）は取り下げる。頼んだ3ページが、幅の広い iPhone では見出しが1行に収まり、確かめにならなかった（EKS-16 の見立て。チャット側がページを選び誤った）。実機の確かめは、この指示のプレビューでやり直す
- チャット側の判断: マージは事前に承認しない。Code が実装してプレビューで止まり、チャット側が画像を見て、平野さんが実機で見てから決める
- チャット側の判断: 合否の目安は EKS-16 の試しの値（WebKit・Chromium とも、360px・390px で丸が別の行のページ 0、名前の途中での折れ 0、はみ出し 0、リンク 44×44px、名前との間 8px）。届かないものがあっても止まらず、届かない理由と残るものを書く
- チャット側の判断: U+2060 を置く場所は Code が決めてよい（EKS-16 の試しは `</h1>` と写真のリンクの間）。見出し（`h1`）の読み上げ・写真のリンクの名前（`alt`・`aria-label`）・ページの題（`<title>`）・検索や共有に出る文字に U+2060 が入らない置き方にする。入るなら、どこに入るかを書いて止まる
- チャット側が実物で見たこと（`origin/work/1221-eks` c6b71d9917 と `origin/cloudflare`、2026-12-23 8時台）: 作業ブランチは cloudflare を取り込み済み（0739f388fe）で、その後 cloudflare が 93 コミット進んでいる。#785 は open、コメント 6 件。EKS-16 の画像は docs/logs/CHAT-1223-EKS-16/ にある
- EKS-16 の「未確認の項目」の、Actions から pbs.twimg.com の名前解決に失敗した件は、この指示では扱わない（再生成でまた起きたら、起きた回数とそのときの扱いを報告に書く）

## 手順
1. **前のログをつなぎ、案 A を入れる。** docs/logs/CHAT-1223-EKS-16.md の `## 報告` の状態の末尾に「 / 続き: CHAT-1223-EKS-17」を足す。#785 に他のセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く。その時点の `origin/cloudflare` を取り込む。案 A を実装し、検査を足す（CLAUDE.md「コード規約」の検査の決まり。直す前のコードで落ちることを確かめる）。同じ部品を使うページ（帰り道・Mつくの各話と一覧、ほかにあれば全部）を挙げ、再生成する（セッションに Sheets の鍵は無い。docs/notes/github-actions.md「ワークフローを手動実行するとき」）。
2. **WebKit と Chromium で測る。** 見出しの写真のある全ページを、EKS-16 と同じ測り方で、WebKitGTK と Chromium の両方で測る（360・375・390・393・402・430・440px。文字 200% は 360・390px）。丸が別の行のページ、名前の途中で折れるページ、はみ出し、リンクの矩形、名前との間を、直す前（cloudflare）・今の直し（EKS-16 の値）・案 A で並べる。あわせて、幅ごとに「案 A で見出しが2行になり、直す前は丸だけが次の行だったページ」の一覧を出す（平野さんの実機で見るページを、その iPhone の幅で選ぶため）。
3. **レビューして、プレビューで止まる。** CLAUDE.md「判断・作業の原則」のとおり新しい文脈のサブエージェントに差分をレビューさせる。WebKitGTK の 390px と 430px で、案 A の前後を並べた画像を docs/logs/CHAT-1223-EKS-17/ に置く（各幅で、丸が次の行だったページを2枚と、変わらないはずの Mつくのページを1枚）。docs/logs/CHAT-1223-EKS-16/ は消す。作業ブランチを push し、Workers Builds のプレビューができたことを確かめ（docs/notes/cloudflare.md「work/ ブランチのプレビュー」）、マージせずに止まる。結果を #785 にコメントで書く（本文・状態・ラベルは変えない）。

## 止まる条件
- 同じ Chat-Ref のコミットがある、#785 が closed、他のセッションの着手中のコメントがある
- 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。コミットの数・SHA・コメントの件数の違いは止まらない）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 案 A で、名前の途中で折れるページ・はみ出すページ・丸が名前に重なるページが、文字 100% で1つでも出た（ページと幅を全部書いて止まる）
- U+2060 が、見出しの読み上げ・リンクの名前・`<title>`・JSON-LD・検索用のデータに入らないと置けない
- 未マージの work/ ブランチが、style.css の `.mj-video-hero-title`・`.mj-video-hero-event`・`.mj-video-player-*` の規則、scripts/lib/wayhome.py の `build_player_links_html()`・`player_photo_html()`、見出しを組み立てる生成スクリプトの同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- テスト・検査（check-assets）が通らないまま、またはレビューの要修正が残ったままになる（プレビューで止まるときの報告に、通らないもの・残ったものを全部書く）
- 再生成の差分に、見出しの写真の部品（U+2060 と `span.mj-video-hero-event`）と、その時点のシートの変化・cloudflare 側の変更で説明できるもののほかが出た（種類と件数を全部書いて止まる。シートの変化だけだと確かめられた分は、成果物と別のコミットにして進めてよい）
- WebKitGTK が入らない・測れない（Chromium だけで進めず、測れた所までを書いて止まる。この指示の目的が WebKit での直りのため）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手順2の表（ブラウザ×幅ごとの数とページの一覧）、U+2060 を置いた場所と読み上げ・題に入らないことの確かめ方、変わったページの種類と数、幅ごとの「実機で見るページ」の候補（ページのパスと見る点。URL は書かない）、画像のパスを書く
- マージは冒頭の「マージ:」の行のとおり（マージしない。作業ブランチの push まで）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0章: 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。同じ Chat-Ref のコミットなし。ログの先行 push は b933221736
- 作業ブランチ: ローカル・リモートとも c6b71d9917。#785 は open、コメント6件、着手中のコメントはこの系列（EKS-14〜16）だけ。着手中を書いた（issuecomment-7971957542）
- CHAT-1223-EKS-16 の `## 報告` の状態に「 / 続き: CHAT-1223-EKS-17」を足した
- 未マージの work/ ブランチ: style.css を変えているのは 1204-prp-nenpyo・1221-top・1223-abt・1223-gmf・1223-mbf・1223-uix-houou。どれも `.mj-video-hero-title`・`.mj-video-hero-event`・`.mj-video-player-*` に触れていない。scripts/lib/wayhome.py と帰り道・Mつくの生成スクリプトを変えているものは無い

### 取り込み（492e34e981、cloudflare は c1cf37b3c5）
- 衝突は docs/decisions/site-review.md の末尾の追記どうしだけ。両方の節を残した。解いた後の該当箇所（見出しの並び）:

  > ## 2026-12-23（CHAT-1223-EKS-16）
  > - 決定（平野さん）: …（作業ブランチ側のまま）
  > - 作業中の回答: なし
  >
  > ## 2026-12-23（CHAT-1223-UIX-07、UI の改善案9）
  > …（cloudflare 側のまま）
  >
  > ## 2026-12-23（CHAT-1223-YTA-03、/about/ の YouTube の表記、#740）
  > …（cloudflare 側のまま）

- style.min.css は取り込んだ後の style.css から作り直した

### 案 A の実装（e47456334e・b84b2c14a4・ddf76cfb16）
- 置いた場所: 見出しの閉じタグ（`</h1>`・一覧は `</h2>`）と写真のリンクの間。`scripts/lib/wayhome.py` の `NO_BREAK_HTML`（`<span class="mj-video-no-break" aria-hidden="true">&#8288;</span>`）を `build_player_links_html()` の先頭に足した。写真の無い人には出さない
- 素の文字で置かなかった理由: Chromium の読み上げの木に、見出しとリンクの間の独立した文字として出る。`aria-hidden` の span にすると出ない
- span の形は3回変えた。WebKit は、U+2060 の字が親と違う箱・スタイルを持つと折れ方が変わる（WebKitGTK、105 ページ）:

  | 形 | 100% の 360px で丸が別の行 | 200% で丸が右へはみ出す（360・390px） | 扱い |
  |---|---|---|---|
  | `aria-hidden` の span だけ | 0 | 25・1（390px は丸が半分画面の外） | やめた |
  | span に `white-space: normal` | 13 | 0・0 | やめた（効かない） |
  | span に `display: contents` | 0 | 0・0 | 採った |
  | `display: contents` に `user-select: none` を直接足す | 0 | 25・1 | やめた |
  | `display: contents` のまま、見出しと写真の親を `user-select: none`・見出しを `text` | 0 | 0・0 | 採った（名前のコピーに U+2060 を付けないため。レビュー1回目の要修正） |

- 検査: test_wayhome_player_links.py（置く位置・1つだけ・X と連盟プロの両方のリンク）、test_wayhome_links.py（ページ全体で1つだけ）、test_mtsuku.py（期待値）、test_player_parts.py（`display: contents`・`user-select`）。直す前の lib では前の3ファイルで5件が落ちた
- 期待値を変えた検査は test_mtsuku.py の test_heading_is_creator と test_wayhome_links.py の test_with_x_id_unchanged の2件。見出しと写真の間に span が入る決定のため
- テスト（最後のコード）: unittest 4058 件 OK（skipped 1）、node pass 435・fail 0。check-assets は success（run 51204213624、ddf76cfb16）

### U+2060 が読み上げ・題に入らないことの確かめ方
- 写真のある 105 ページ全部を機械で見た: `&#8288;` は1ページに1つ。`<head>` の中（題・説明・OG・canonical）・`h1`/`h2`・`alt`・`aria-label`・JSON-LD には無い
- リポジトリの中で U+2060 を持つのは、生成ページのほかは `scripts/lib/wayhome.py` と検査だけ（検索用の JSON には無い）
- 読み上げの木（Chromium の Accessibility.getFullAXTree、wayhome/fQnv5PivP30.html）に U+2060 を含む節は無く、見出しは「第20期女流桜花 清水香織」、リンクは「清水香織さんの連盟プロのページ」のまま。実機の VoiceOver は見ていない
- コピー: 両ブラウザとも、見出しと写真の親ごと選んだ文字列に U+2060 は無く、名前は欠けない（105 ページ）

### 再生成
- 部品を使うページは4種類（帰り道の一覧・各話、Mつくの一覧・各話）だけ。`:has(> .mj-video-player-link)` の規則も、ほかの番組のページ（プロテスト・女流勉強会など）には当たらない
- `regenerate-page.yml` を target_page=`video_wayhome wayhome_episodes mtsuku mtsuku_episodes` で2回実行し、どちらも success（run 51199478285 → f35e731db6、51200821709 → aa4d50734b）。pbs.twimg.com の名前解決の失敗は、2回とも起きなかった（0回）
- cloudflare（c1cf37b3c5）との差 108 ページ。U+2060 の span と `span.mj-video-hero-event` を除くと、全ページが cloudflare の版と同じ（シートの変化も無し）

  | 種類 | 変わったもの | 数 |
  |---|---|---|
  | Mつく（一覧1・各話59） | U+2060 | 60 |
  | 帰り道の各話 | U+2060 と `span.mj-video-hero-event` | 44 |
  | 帰り道の各話（写真の無い回） | `span.mj-video-hero-event` だけ | 3 |
  | 帰り道の一覧 | U+2060 | 1 |
  | sitemap-wayhome.xml・sitemap-mtsuku.xml | lastmod | 99 行 |

### 計測（写真のある 105 ページ。WebKitGTK と Chromium、既定の字体）
- 測り方の誤りを1つ直した: WebKit は行頭の字に、前の行の末尾の幅0の矩形を先に返す。はじめの計測がその字を落とし、「直す前」の数が多く出た（360px で 22）。直して測り直した下の値は、EKS-16 の値（360px で 13、390px で 8）と一致する
- 「直す前」は cloudflare（c1cf37b3c5）、「今の直し」は 492e34e981（U+2060 を足す前）、「案 A」は ddf76cfb16
- どの版・幅・ブラウザでも、はみ出し 0・丸と名前の重なり 0・名前との間 8px（丸が同じ行のページ）。リンクは直す前 36×44px、今の直しと案 A 44×44px

丸が別の行のページ数（直す前 → 今の直し → 案 A）と、名前の途中で折れるページ数:

| 幅 | WebKit 丸 | WebKit 折れ | Chromium 丸 | Chromium 折れ |
|---|---|---|---|---|
| 360 | 13 → 13 → **0** | 17 → 0 → 0 | 11 → 0 → **0** | 19 → 0 → 0 |
| 375 | 10 → 10 → **0** | 18 → 0 → 0 | 10 → 0 → **0** | 18 → 0 → 0 |
| 390 | 8 → 8 → **0** | 15 → 0 → 0 | 8 → 0 → **0** | 15 → 0 → 0 |
| 393 | 8 → 8 → **0** | 15 → 0 → 0 | 8 → 0 → **0** | 14 → 0 → 0 |
| 402 | 4 → 4 → **0** | 14 → 0 → 0 | 5 → 0 → **0** | 13 → 0 → 0 |
| 430 | 2 → 2 → **0** | 12 → 0 → 0 | 5 → 0 → **0** | 9 → 0 → 0 |
| 440 | 5 → 5 → **0** | 10 → 0 → 0 | 4 → 0 → **0** | 10 → 0 → 0 |
| 360（文字 200%） | 26 → 31 → 25 | 24 → 1 → 1 | 26 → 25 → 25 | 25 → 1 → 1 |
| 390（文字 200%） | 9 → 9 → 1 | 26 → 0 → 0 | 11 → 3 → 3 | 18 → 0 → 0 |

- 100% では、見出しの高さ（行数）は全ページで直す前と同じ
- 200% で残るもの: 名前と丸の幅の合計が1行に入らないページ。離さずに置くと画面の外へ出るので、丸を次の行に回す
  - 360px: 25 ページ（両ブラウザで同じ。5字以上の名前。うち Mつく 15）。名前が途中で折れる1ページは mtsuku/NJpTd5674gM.html（7字の名前だけで1行に入らない）
  - 390px: WebKit は mtsuku/NJpTd5674gM.html、Chromium はこれと wayhome/index.html・mtsuku/index.html
  - 360px の5ページ（wayhome の 2Bn3SktouP4・76OsWTSSnso・T286EG9Kv-4・d8N1SwtQtZU・neHYj-A9Z7c）は見出しが1行増える（EKS-15 と同じ）

直す前は丸だけが次の行で、案 A で見出しが2行になり丸が名前の右に来るページ（すべて wayhome/ の下の .html。「今の直し」の WebKit の一覧も直す前と同じ）:

| 幅 | WebKit |
|---|---|
| 360 | 0R4-myf-D2g・75tPZb88shs・8w7SW0XgX64・E_R3Kj0cuno・GjzVKdJ5jSM・OkKAh8yP8Uk・PPtNFoOwtyc・UtxpVoWy2GY・WDRBtJJME7I・WztsfHBisUM・Yjp_PKHvldw・lrIjJzddSGQ・yVTZqwKpLBY |
| 375 | 75tPZb88shs・8w7SW0XgX64・E_R3Kj0cuno・S4m-_ZTP52I・WztsfHBisUM・fQnv5PivP30・m8OoOeMOWNc・scmXoh6zpKY・vVin6qbFY8s・yVTZqwKpLBY |
| 390・393 | 0OPca1Bl5xk・9drvti0iySM・FrZWVou_Z6g・S4m-_ZTP52I・fQnv5PivP30・m8OoOeMOWNc・scmXoh6zpKY・vVin6qbFY8s |
| 402 | 0OPca1Bl5xk・9drvti0iySM・FrZWVou_Z6g・neHYj-A9Z7c |
| 430 | RVXat9zRycQ・lPYh4hrZe50 |
| 440 | 6WAPjcxT78A・6yiTh0oGwjo・AvqcVlrwU4g・RVXat9zRycQ・bD_I1lc9uZE |

| 幅 | Chromium |
|---|---|
| 360 | WebKit の一覧から OkKAh8yP8Uk・Yjp_PKHvldw を除いた 11 |
| 375 | WebKit と同じ 10 |
| 390 | WebKit と同じ 8 |
| 393 | WebKit の一覧の m8OoOeMOWNc が lPYh4hrZe50 に替わる 8 |
| 402 | WebKit の 4 と lPYh4hrZe50 の 5 |
| 430 | 6WAPjcxT78A・6yiTh0oGwjo・AvqcVlrwU4g・RVXat9zRycQ・bD_I1lc9uZE の 5 |
| 440 | WebKit の一覧から RVXat9zRycQ を除いた 4 |

### 画像（WebKitGTK。左が直す前〈cloudflare〉、右が案 A。`user-select` を足す前に撮ったが、折れ方は同じ）
- docs/logs/CHAT-1223-EKS-17/webkit-390-wayhome-fQnv5PivP30.png・webkit-390-wayhome-S4m-_ZTP52I.png・webkit-390-mtsuku-2FOsXsIqTAA.png
- docs/logs/CHAT-1223-EKS-17/webkit-430-wayhome-RVXat9zRycQ.png・webkit-430-wayhome-lPYh4hrZe50.png・webkit-430-mtsuku-2FOsXsIqTAA.png
- docs/logs/CHAT-1223-EKS-16/ は消した

### レビュー（新しい文脈のサブエージェント。2回）

| 指摘 | 扱い |
|---|---|
| 1回目・要修正: 見出しの名前をコピーすると末尾に U+2060 が付き、/pro/ の検索欄で見つからない（style.css の `.mj-video-no-break`） | 直した（ddf76cfb16）。案の「span に `user-select: none`」は WebKit の 200% ではみ出したので、親と見出しに当てる形にした |
| 1回目・提案: 同じ説明が style.css・wayhome.py・video-wayhome.md にある | 見送り（#785 に書いた）。コードの側は、消すと直しが戻る理由なので残す |
| 1回目・提案: 検査3本に `NO_BREAK_HTML` と同じ文字列を直書きしている | 見送り（#785 に書いた）。定数を使うと、形が変わっても検査が落ちない |
| 1回目・提案: cloudflare が進んでいる。マージのときに取り込みが要る | 意図どおり（マージの指示で行う。下の「未確認の項目」） |
| 2回目・要修正 | なし |
| 2回目・提案: Chromium で、丸の右の空きから左へドラッグしても名前を選べない（名前の上から・3回クリック・またぐ選択・全選択は効く。WebKit は効く） | 見送り（既知の制限として残す） |

### プレビュー
- Workers Builds の check-run は ddf76cfb16 で success。プレビューの帰り道2ページ・Mつく1ページに U+2060 の span があり、style.min.css が作業ブランチと同じことを確かめた

## 報告

- 状態: 判断待ち（案 A を入れ、WebKit・Chromium とも丸が名前から離れるページが 0 になった。プレビューで止めた） / 続き: CHAT-1223-EKS-18
- ブランチ: work/1221-eks
- ログ: https://github.com/retroeater/mj/blob/work/1221-eks/docs/logs/CHAT-1223-EKS-17.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-eks
- 確認用URL: ターミナルの最終報告に書いた（プレビュー。版は ddf76cfb16）
- マージ: 未（指示どおりプレビューで止めた）
- issue: #785（着手中と結果をコメント。open のまま）
- 判断が必要なこと:
  - work/1221-eks を cloudflare にマージしてよいか。**A（推奨）: 実機で下の「実機で見るページ」を見て、丸が名前の右にあればマージする**。B: 実機で離れていれば、そのページと iPhone の機種を添えて差し戻す
  - 計測の結果（写真のある 105 ページ。文字 100%）
    - 丸が別の行のページ: WebKit は 360・375・390・393・402・430・440px で 13・10・8・8・4・2・5 → 全部 0。Chromium は 11・10・8・8・5・5・4 → 全部 0
    - 名前の途中での折れ 0、はみ出し 0、丸と名前の重なり 0、リンク 44×44px、名前との間 8px（両ブラウザ・全幅）。合否の目安は全部満たした
    - 文字 200% では、名前と丸が1行に入らないページで丸が次の行に回る（360px で 25、390px で WebKit 1・Chromium 3）。離さずに置くと画面の外へ出るため。直す前（WebKit で 26・9）より少ない。表とページの一覧は「経過」の「計測」
  - U+2060 の場所: 見出しの閉じタグと写真のリンクの間に、読み上げに出さない span で置いた。105 ページ全部で、題・説明・OG・JSON-LD・見出し・`alt`・`aria-label` に無いことを機械で確かめ、読み上げの木（Chromium、1ページ）にも、名前のコピーにも入らないことを確かめた
  - 変わったページ: Mつく 60（一覧1・各話59）、帰り道 48（一覧1・各話47）。変わったのは見出しの部品だけで、シートの変化は無かった
  - 実機で見るページ（パスだけ。見る点はどれも同じ: 1行目がタイトル戦名、2行目が「選手名＋丸い写真」で、丸が名前のすぐ右にあるか。丸だけが2行目の左端にあれば直っていない）。機種は幅からの目安

    | iPhone の幅 | 見るページ |
    |---|---|
    | 375（SE・mini など） | /wayhome/fQnv5PivP30.html・/wayhome/S4m-_ZTP52I.html・/wayhome/8w7SW0XgX64.html |
    | 390・393（12〜16 の標準の大きさなど） | /wayhome/fQnv5PivP30.html・/wayhome/S4m-_ZTP52I.html・/wayhome/9drvti0iySM.html |
    | 402（16 Pro・17 など） | /wayhome/0OPca1Bl5xk.html・/wayhome/9drvti0iySM.html・/wayhome/FrZWVou_Z6g.html |
    | 430（Plus・14〜15 Pro Max など） | /wayhome/RVXat9zRycQ.html・/wayhome/lPYh4hrZe50.html・/wayhome/bD_I1lc9uZE.html |
    | 440（16・17 Pro Max など） | /wayhome/6WAPjcxT78A.html・/wayhome/AvqcVlrwU4g.html・/wayhome/bD_I1lc9uZE.html |
    | どの幅でも（変わらないはず） | /mtsuku/2FOsXsIqTAA.html（名前と丸が1行） |

    見出しが1行に収まって見えたページは確かめにならないので、本番の同じページで丸が離れているものを選ぶと確実（本番はまだ直す前）
  - 画像: docs/logs/CHAT-1223-EKS-17/ の webkit-390-*.png 3枚と webkit-430-*.png 3枚（左が直す前、右が案 A）
- 未確認の項目:
  - 実機の Safari（字体がヒラギノで、WebKitGTK と字の幅が違うことがある。上のページの選び方もずれうる）と VoiceOver
  - マージの前に要ること: cloudflare がさらに進んでいる（09:10 の時点で 48 コミット）。試すと衝突は docs/decisions/site-review.md だけ。共有の関数を変えたので、CLAUDE.md の決まりの「全ページの再生成で差分を確かめる」もマージの指示で行う（今回は部品を使う4種類だけ）
  - 既知の制限: パソコンの Chrome で、丸の右の空きから左へドラッグしても名前を選べない（名前の上からなら選べる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97f19706）: https://github.com/retroeater/mj-logs/tree/main/guide/97f19706

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/97f19706.md

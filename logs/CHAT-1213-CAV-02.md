# CHAT-1213-CAV-02

- 着手日時: 2026-12-13
- 対象issue: なし（#727・#728 は経緯の参照。どちらも closed）
- ブランチ: work/1213-cav-video
- 着手時HEAD: f9960834ba

## 指示

【Claude作成】Claude Code 向け指示：/calendar/ の告知動画の初版を作り、mp4 を送って止まる
Chat-Ref: CHAT-1213-CAV-02
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-cav-video を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
カレンダーのページ /calendar/（#727・#728、どちらも closed）の X での告知に付ける告知動画の初版を作り、mp4 を平野さんへ送る。進め方は docs/notes/page-announcement.md「進め方」の3（制作のスクリプトは作業ブランチに置き、マージしない。状態は判断待ち）。この指示に着手した時点から、/calendar/ の告知の期間が始まる。

### 決定（2026-12-13、平野さん）
- 見本の選手は白鳥翔（pro/ の告知動画と同じ選手）
- 選手の写真・名前・「（所属・入会期）」は、そのまま映してよい（白鳥翔と、検索の途中で候補に並ぶほかの選手）
- 動画の構成は次の表のとおり（約27秒・白地・縦長・曲は今までと同じ曲調 b）

| 秒 | 画面 | テロップ |
|---|---|---|
| 0〜2.5 | 題の2行「カレンダー」「大会と選手の予定を、自分のカレンダーに」 | なし |
| 2.5〜6 | /calendar/ の「連盟」「Mリーグ」「最強戦」の面に順に枠 | 連盟・Mリーグ・最強戦の予定を |
| 6〜9.5 | 「Mリーグ」の面の「試合日程」に押す印 → シート「Mリーグ 試合日程」が開く | 1つずつ選んで追加 |
| 9.5〜13 | シートの3つの選択肢（カレンダーのアプリ・Google カレンダー・URL をコピー）に順に枠 | iPhone・Android・PCに対応 |
| 13〜19 | シートを閉じ、「選手の予定」の検索欄に「白鳥翔」と入力 → 候補の白鳥翔を押す | 推しの選手の出演予定も |
| 19〜23.5 | 白鳥翔の予定のシートで止める | 追加した予定は自動で更新 |
| 23.5〜27 | 締め（img/ogp.png の「ryoei.pro」） | なし |

- 投稿文（平野さんが投稿する。この指示では使わないが、記録のために書く）:

```
「カレンダー」を公開しました。
https://ryoei.pro/calendar/

・連盟・Mリーグ・最強戦の予定を1つずつ選んで登録
・推しの選手の出演予定もカレンダーに追加
・登録した予定は自動で更新
・iPhone・Android・PCのカレンダーに対応
```

### 前提（チャット側。平野さんの決定ではない）
- 型は docs/notes/page-announcement.md「告知動画の型」（縦長 1080×1920・30fps・mp4・白地に黒字・最初のコマから題をはっきり出す・テロップの位置・本番を iPhone 13 の幅で開いて連番で撮る・締めの形・音量）。表に無い細目は型に従う
- チャット側の判断: 作りは scripts/promo_video/pro/（capture.mjs・compose.py・build.sh・setup.sh・composition/・README.md）を写し、場面を /calendar/ の操作に替える。置き場所は scripts/promo_video/calendar/。pro/・live/ のスクリプトは変えない。実物に合わせて、より近い手本があればそちらを写してよい
- チャット側の判断: 秒は目安。型の「テロップは1つ2秒以上」と操作の見やすさを優先し、全体が型の 15〜30秒に収まる範囲で場面の秒を動かしてよい（動かした秒は報告に書く）
- チャット側の判断: 撮るのは公開中の本番 https://ryoei.pro/calendar/ 。空の localStorage（新しい context）から開く（お気に入りが無く、「選手の予定」の入力前の行が空の状態）。UA に mj-internal を含める
- チャット側が 2026-12-13 に実物（その時点の origin/cloudflare の calendar/index.html）で確かめたこと: 見出し「連盟」の面に 予定表・放送対局・道場部ゲスト・誕生日・書籍、「Mリーグ」の面に 試合日程、「最強戦」の面に 試合日程。一覧の上に「すべての予定をカレンダー形式で見る」のリンク。シートの選択肢は「カレンダーのアプリ」「Google カレンダー（PCのみ）」「URL をコピー」。検索欄の placeholder は「選手を探す」。選手の検索とシートは assets/calendar.js の setupPlayers()・setupSheet()
- （要確認）白鳥翔の予定のシートの見出しの文言と、入力の途中で出る候補の件数・並び。撮る前に本番で確かめる
- チャット側が 2026-12-13 に確かめたこと: その時点の origin/cloudflare の白鳥翔の `pro/<slug>/plans.ics` には、2026-12-14 以降の予定が3件あった（撮る時点の件数は撮る前に確かめる）
- /calendar/ には専用の docs/notes の資料が無い（docs/notes/static-generation.md「ページの一覧」に行があるだけ）。「告知動画」の節と page-announcement.md「実例」の行は、動画が確定した後の指示で書く。この指示では作り直しの手順を scripts/promo_video/calendar/README.md にだけ書く

## 手順
1. docs/notes/page-announcement.md と scripts/promo_video/pro/README.md を読む。本番の /calendar/ を iPhone 13 の幅で開き、上の「前提」の実物の形（3つの見出しと7行・シートの3つの選択肢・検索欄・白鳥翔の候補とシート）を確かめ、食い違えば止まる。あわせて `git branch -r --no-merged origin/cloudflare` の各ブランチのうち、calendar/・assets/calendar.js・assets/calendar.css・/calendar/ の生成のスクリプトを変えているものを数え、名前を報告に書く（止まらない）。
2. scripts/promo_video/calendar/ に制作のスクリプトを作り、決定の表のとおりに撮って合成する。型の「テロップが名指すものは、そのテロップが出ている間に画面に映るコマがある」ことを、撮った後にコマを見て確かめる。白いままの写真のコマを残さない。撮った時点の事実（見出し・行の名前・シートの見出し・白鳥翔の予定の件数）は pro/ と同じ形で facts に残す。
3. 出来た mp4（音楽つき）を SendUserFile で平野さんへ送る。場面ごとの秒・テロップ・撮った日時・表から変えた点を報告に書き、作業ブランチに push して判断待ちで止まる（マージしない）。

## 止まる条件
- 本番の /calendar/ の形が「前提」と食い違う（見出し・行の名前・シートの選択肢・検索欄のどれか）
- 白鳥翔が候補に出ない、または白鳥翔の予定のシートが開かない
- 撮る時点で、白鳥翔の予定（plans.ics の当日以降）が0件（別の選手に替えず、止まって報告する）
- 撮るために本番のページ・assets・生成のスクリプトを変える必要が出た（変えずに止まる。この指示で変えてよいのは scripts/promo_video/calendar/ と docs/logs/・docs/decisions/ だけ）
- 新しい依存（npm・pip のパッケージ、外部のサービス）が pro/ の告知動画で使ったもののほかに要る
- 未マージの work/ ブランチが scripts/promo_video/calendar/ を既に作っている
- 型の 15〜30秒に収まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（制作のスクリプトはマージしない。差がログと決定だけの分は CLAUDE.md「作業ログ」節のとおり入れてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-CAV-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 56cd49b7）: https://github.com/retroeater/mj-logs/tree/main/guide/56cd49b7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/56cd49b7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/56cd49b7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/56cd49b7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/56cd49b7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/56cd49b7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/56cd49b7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md

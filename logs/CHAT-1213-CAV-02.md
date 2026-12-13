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

## 経過

- 0: このログの「## 指示」欄の末尾は、指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 着手前の確認: 同じ Chat-Ref のコミット無し。識別子 CAV は CHAT-1213-CAV-01（この会話の前の指示）だけで、重複ではない。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し。#727・#728 は経緯の参照で、着手・コメントの対象ではない（指示文にも issue の操作が無い）ので、issue に着手中のコメントは書いていない。「マージ:」は判断待ちで、条件つきの承認ではない。0章ゲート: 触るのは新しい scripts/promo_video/calendar/ だけ。下の未マージのブランチの確かめで重なり無し
- 作業ブランチ: origin/work/1213-cav-video もローカルも無かったので `git checkout -b work/1213-cav-video origin/cloudflare`（着手時 HEAD f9960834ba）
- 手順1（読む）: docs/notes/page-announcement.md と scripts/promo_video/pro/README.md・pro/ の6ファイルを読んだ
- 手順1（未マージのブランチ）: `git fetch --prune origin` の後、`git branch -r --no-merged origin/cloudflare` の各ブランチについて `git diff --no-renames --name-only origin/cloudflare...<branch> -- calendar/ assets/calendar.js assets/calendar.css scripts/generate_calendar_page.py scripts/promo_video/calendar/` を見た → 0本（該当なし）。scripts/promo_video/calendar/ を作っているブランチも無い
- 手順1（本番の形）: Playwright で本番 https://ryoei.pro/calendar/ を iPhone 13（390×664）・空の localStorage・UA に mj-internal で開いた（2026-12-13 20:3x JST）
  - 見出し: 連盟／Mリーグ／最強戦。行: 連盟 = 予定表・放送対局・道場部ゲスト・誕生日・書籍、Mリーグ = 試合日程、最強戦 = 試合日程。一覧の上は「すべての予定をカレンダー形式で見る」
  - Mリーグの「試合日程」を押す → シートの見出し「Mリーグ 試合日程」、選択肢「カレンダーのアプリ」「Google カレンダー（PCのみ）」「URL をコピー」
  - 検索欄の placeholder「選手を探す」。入力前の行は空（お気に入りなし）
  - （要確認だった点）1字ごとの候補: 「白」→ 白石ひより（東京・42期）・白鳥翔（東京・23期）・白銀紗希（東京・28期）の3人、「白鳥」「白鳥翔」→ 白鳥翔（東京・23期）だけ。白鳥翔のシートの見出しは「白鳥翔」（名前だけ。選択肢は同じ3つ、カレンダーのアプリの href は webcal://ryoei.pro/pro/sho.shiratori.23/plans.ics）
  - 前提と食い違い無し
- 手順1（白鳥翔の予定）: 本番の https://ryoei.pro/pro/sho.shiratori.23/plans.ics（200）の 2026-12-13 以降の予定は3件: 12/19【放送】第4期達人戦 決勝 初日／12/20【放送】2026麻雀日本シリーズ 決勝／2027/1/10【放送】第4期達人戦 決勝 最終日
- 環境: `bash scripts/promo_video/calendar/setup.sh <scratchpad>/cal` は最初 `fonts-noto-cjk` の取得に失敗（Unable to locate package）。README のとおり `apt-get update` の後に通った。使った依存は pro/ と同じ（hyperframes 0.8.114・gsap・Noto Sans JP・Playwright・ffmpeg）。新しい依存は無い。撮影中に static.cloudflareinsights.com がプロキシで拒否された（ページの計測のスクリプト。画面には出ない）
- 手順2（作り）: scripts/promo_video/calendar/ に pro/ を写して作った（commit d05117e633）
  - setup.sh・build.sh は pro/ の名前を替えただけ（出力は calendar-promo-<曲調>.mp4）
  - compose.py: 字幕5つ。長さの上限を pro/ の60秒から型の15〜30秒に戻し、下限も確かめる。2行の字幕は使わないので外した
  - composition/index.html: 題の2行を替えた。説明の行「大会と選手の予定を、自分のカレンダーに」は19字で、pro/ の 56px だと 1080px の幅に余白が無いので 50px にした
  - capture.mjs: 撮る前に plans.ics の撮る日以降の予定（0件なら止まる）、見出しと行・placeholder・Mリーグのシートの見出しと選択肢を確かめ、違えば止まる。枠は見出しと面をまとめて囲む。候補の行は style.css の mj-houou-rise（0.45秒）で現れるとみて、1フレームずつ時計を進めて撮った（誤り。下の自己レビュー1回目で外した）
- 手順2（撮影と合成）: `bash scripts/promo_video/calendar/build.sh <scratchpad>/cal b`。撮影 2026-12-13T11:36:41Z（20:36 JST）。81枚の連番、描画 810フレーム
  - 出力: 27.0秒・1080×1920・30fps・H.264 High・yuv420p・AAC 48kHz 2ch・2.1MB。ebur128 の Integrated は -15.9 LUFS
  - 場面ごとの秒とテロップ（表から変えた秒は無い）:

| 秒 | 画面 | テロップ |
|---|---|---|
| 0〜2.5 | 題「カレンダー」「大会と選手の予定を、自分のカレンダーに」 | なし |
| 2.5〜6 | 0.4秒そのまま → 連盟・Mリーグ・最強戦の見出しと面に1秒ずつ枠 | 連盟・Mリーグ・最強戦の予定を |
| 6〜9.5 | 0.3秒 → Mリーグの「試合日程」に押す印（0.6秒）→ シート「Mリーグ 試合日程」 | 1つずつ選んで追加 |
| 9.5〜13 | 3つの選択肢に約1.05秒ずつ枠（最後の枠は場面の終わりまで） | iPhone・Android・PCに対応 |
| 13〜19 | ✕ に押す印 → 閉じる → 下まで送る → 検索欄に押す印 →「白」（3人の候補、0.9秒）→「鳥」→「翔」→ 候補の白鳥翔に押す印 → 押す | 推しの選手の出演予定も |
| 19〜23.5 | 白鳥翔のシートで止める | 追加した予定は自動で更新 |
| 23.5〜27 | 白地に img/ogp.png の「ryoei.pro」が1秒で現れる | なし |

  - facts（capture-calendar/facts.json、作業フォルダ。コミットしない）: groups = 上の見出しと行／pickTitle「Mリーグ 試合日程」／options 3つ／suggest = 上の1字ごとの候補／playerTitle「白鳥翔」／plans 3件（上と同じ）／favStart null／initialMax 0（読めずに頭の1字に替わった写真は0）
  - テロップが名指すものの映り（facts の seen）: 3つの見出し = groups の場面／シート「Mリーグ 試合日程」= pick・options／3つの選択肢 = options／候補の白鳥翔 = search／白鳥翔のシート = player。合成後の mp4 から 0・3・7・8.5・10・12・13.2・14.5・16.5・18.5・21・23.6・26.9 秒のコマを抜いて目で見た（題は最初のコマから出る、写真は白くない、締めは 23.7秒から現れる）
  - 「追加した予定は自動で更新」の場面で映るのは白鳥翔のシート（見出しと3つの選択肢）で、予定そのもの（plans.ics の中身）は画面に出ない。表のとおりにした
- 手順3: mp4（calendar-promo-v1.mp4）を SendUserFile で送った。動画はコミットしない
- 決定: docs/decisions/page-release.md に「2026-12-13（CHAT-1213-CAV-02）」の節を足した（commit c61d072d23）。指示文の「決定」の欄は平野さんの判断と読める行だけで、チャット側の前提は分けて書いた
- 自己レビュー1回目（新しい文脈のサブエージェント。渡したもの: 目的・決定・`git diff origin/cloudflare...HEAD -- scripts/`・コード規約）: 要修正0件、提案5件

| 指摘 | 扱い |
|---|---|
| /calendar/ の行・候補には動きが無い（style.css 5790行台の `.mj-houou .mj-houou-card { animation: none }` が mj-houou-rise を打ち消す）のに、`RISE_MS`・`play()` で動きを待っている（capture.mjs:33・:301）。上の経過の「候補の行は mj-houou-rise で現れる」も誤り | 直した（6cd920e908）。style.css で `animation: none` を確かめた |
| plans.ics の HTTP の状態を見ていない（404・429 で「予定が0件」と誤った理由で止まる）（capture.mjs:221） | 直した（6cd920e908）。`ok()` が偽なら状態コードを添えて止まる |
| 白鳥翔のシートの選択肢を集めるだけで比べていない（capture.mjs:314・316）、README の facts に無い | 直した（6cd920e908） |
| JST のずれ `9 * 3600 * 1000` が数値のまま（capture.mjs:220） | 直した（6cd920e908、`JST_MS`） |
| 待ちの説明に「白鳥翔のシート」を直に書いている（capture.mjs:308） | 直した（6cd920e908、`${PLAYER}のシート`） |

- 直した後の検証: `node --check` 通過。`bash scripts/promo_video/calendar/build.sh <scratchpad>/cal b` で撮り直して合成（撮影 2026-12-13T11:44:53Z、67枚、27.0秒・1080×1920・30fps・H.264・AAC、場面の秒は初版と同じ、plans 3件・playerOptions 3つ・initialMax 0）。送った初版（d05117e633 で作った v1）と ffmpeg の psnr で比べると、810フレームのうち 35dB を下回るのは 16.1〜16.23秒の5フレーム（候補の白鳥翔に押す印を出す前の約0.17秒の待ちの違い）だけで、見た目は同じ。作り直した版は送っていない（送ったのは v1）
- 自己レビュー2回目（新しい文脈のサブエージェント。渡したもの: `git diff d05117e633 HEAD -- scripts/` と1回目の提案5件の対応）: 要修正0件、5件とも直っている。提案1件

| 指摘 | 扱い |
|---|---|
| capture.mjs:237 の `await advance(page, 800)` は、コメントを外したので何を待つのかが読めない（要るならコメント、要らないなら縮めるか消す） | 見送り（2回目の後にコードを変えるとレビューを経ない差分になるため。動画への影響は無い。報告の「判断が必要なこと」に書いた） |

## 報告

- 状態: 判断待ち / 続き: CHAT-1213-CAV-03
- ブランチ: work/1213-cav-video
- ログ: https://github.com/retroeater/mj/blob/work/1213-cav-video/docs/logs/CHAT-1213-CAV-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-cav-video
- 確認用URL: なし（変えたのは scripts/promo_video/calendar/ と docs/ だけで、ページは変えていない。動画は SendUserFile で送った calendar-promo-v1.mp4）
- マージ: 未（平野さんの判断待ち。制作のスクリプトは確定までマージしない）
- issue: なし（#727・#728 は経緯の参照。コメントしていない）
- 判断が必要なこと:
  - 初版（27.0秒、場面の秒は表のとおり・表から変えた点なし、撮影 2026-12-13 20:36 JST）を見て、直すか確定かを決める。題の説明の行は19字なので 50px にした（pro/ は 56px）
  - 「追加した予定は自動で更新」（19〜23.5秒）で映るのは白鳥翔のシート（見出し「白鳥翔」と3つの選択肢）で、予定そのものは画面に出ない（表のとおり）。このままでよいか
  - 手順1の数: 未マージの work/ ブランチで calendar/・assets/calendar.js・assets/calendar.css・scripts/generate_calendar_page.py・scripts/promo_video/calendar/ を変えているものは0本
  - 自己レビュー2回目の提案1件（capture.mjs の `advance(page, 800)` に理由のコメントが無い）は直していない。直すなら確定の指示で
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f980e949）: https://github.com/retroeater/mj-logs/tree/main/guide/f980e949

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md

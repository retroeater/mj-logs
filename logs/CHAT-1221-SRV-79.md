# CHAT-1221-SRV-79

- 着手日時: 2026-12-21
- 対象issue: #775
- ブランチ: work/1221-srv-mark（origin/cloudflare から作った）
- 着手時HEAD: ec2219b6a0（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の一覧で、今日が誕生日でない人にケーキが付き、写真の下に隠れる不具合を調べて直す（#775）
Chat-Ref: CHAT-1221-SRV-79
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-srv-mark を使う（work/1221-srv はマージ済みで片付けを待っているため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1221-SRV-78 で本番に入ったケーキの印が、平野さんの iPhone で、pro/ の一覧の今日が誕生日でない選手に付いて見え、しかも写真の下に隠れて形が崩れている。原因を調べて直し、プレビューで止まる。
決定（2026-12-21、平野さん）

* （報告）2026-12-21 13:42 JST、iPhone の Safari（暗い配色）で https://ryoei.pro/pro/ を「誕生月: 12月」で絞り込んだ一覧を見ると、今日が誕生日でない選手（平野さんが挙げた例は2人）にケーキが出ている。ケーキは写真の右の縁の下に隠れ、黄色い線の一部だけが見える。「最近見た選手」の行にもその選手がいる
* ケーキは「今日（日本時間）が誕生日の選手」にだけ付ける（docs/decisions/pros.md の #775 の節の決定のまま。変えない）

前提（チャット側。平野さんの決定ではない）

* 平野さんのスクリーンショットは、平野さんの手元にある（チャット側が見た）。一覧の行の写真の右の縁に、黄色い線が少しだけはみ出して見えるのは1行。ほかの例の行が画面のどこにあるかは要確認（「最近見た選手」の丸い写真の可能性がある）
* docs/notes/pro-pages.md の「丸い写真のケーキと輪」の節によると、`pro/marks.json` の誕生日のキーは昨日から3日後までの5日分。`assets/marks.js` が端末の今日のキーだけを引く作り（要確認）。今日でないキーを引いている、キーの作りや日付の扱いがずれている、などの疑いがある
* 隠れる件の疑い（要確認）: pro/ の一覧の写真の入れ物（表のセル）の `overflow` や重なりの順、iPhone の Safari だけの描き方。docs/notes/design.md の表の行全体のリンク（`::after` を行に広げる作り）の重なりとも関係しうる
* 選手の誕生日は氏名と結びつく属性なので、ログには名前と誕生日を並べて書かない。食い違った人は数で書く（docs/instruction-template.md の数の書き方）

手順

1. #775 に着手のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、`assets/marks.js`・`assets/marks.css`・pro/ の一覧の生成・style.css の pro/ の表の規則を変えている未マージの work/ が無いかを確かめる。本番の `pro/marks.json` の今日のキーと、本番の pro/ の一覧（「誕生月: 12月」の絞り込みと、絞り込みなし）と「最近見た選手」で印の付く写真の集まりを、WebKit（Playwright）と Chromium の 390px の明暗で比べる。今日のキーに無い人に印が付く数と、隠れる・崩れる写真の数を書く。原因をコードの関数と行で書く
2. 原因を直す。テストを足して流す（足したテストは、直しを外すと落ちることを確かめる）。生成物が変わるなら作り直す。ほかのページ（トップ・houou・title・saikyo・calendar・log）の丸い写真で、同じ原因で同じことが起きうるところも直し、直したページを書く
3. 直したところを WebKit と Chromium の 390px の明暗で撮る（印の付く状態は本番の今日のデータか、データを差し替えて作る）。印の無いページの撮り比べ（SRV-77 と同じ8ページ）をやり直し、判断待ちで止まる。止まるときに、本番で今も誤った印が出ていることを `## 報告` に書く

止まる条件

* #775 が閉じている、他セッションの着手中コメントがある
* 未マージの work/ ブランチが、変えるファイルの同じ関数・行・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 手順1で、平野さんの報告どおりのこと（今日のキーに無い人への印、隠れる印）が WebKit でも Chromium でも再現しない（推測で直さず、試した条件を全部書いて止まる）
* 直すには、決定（今日が誕生日の人だけ・写真の右上に重ねる線画）を変える必要がある
* 印の無いページの撮り比べで、既知のノイズ（CHAT-1213-SRV-55 などのログのとおり）のほかの違いが出た
* テストが通らない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SRV-79.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾と指示文の最後の行: 一致。同じ Chat-Ref のコミット: 無し。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #775: open。他セッションの着手中: 無し（最後のコメントは SRV-78 の完了）。着手コメント 7901916922
- work/1221-srv-mark はリモートに無かったので、origin/cloudflare から作った
- 未マージの work/ で、`assets/marks.js`・`assets/marks.css`・`assets/pro.js`・`scripts/generate_pro_pages.py`・`style.css` を変えているもの: work/1204-prp-nenpyo（pro.js・generate_pro_pages.py・style.css）、work/1221-eks（style.css）、work/1221-top（style.css）。直す箇所を決める前に止まったので、同じ行かは確かめていない

### 本番での再現の試み（2026-12-21 13:49 JST から）

- 本番の `pro/marks.json` の誕生日のキーは 12-20・12-21・12-22・12-23・12-24 の5日分（人数は 3・7・1・6・4）。放送は 2026-12-21・2026-12-22
- `assets/marks.js` の `todayMarks()` は、日本時間の今日のキー（`jstToday()` の月日。今日は 12-21）だけを引く。ほかの日のキーは読まない（コードを読んで確かめた）
- WebKit: この環境の Playwright には WebKit が入っていない（`/opt/pw-browsers` は Chromium だけ）。`playwright install` は禁止なので、WebKit では試せなかった
- Chromium で試した条件（どれも 390px、明・暗の両方。UA に mj-internal）:
  1. `/pro/`（絞り込みなし、1,097 行）と `/pro/?month=12`（誕生月 12月、106 行）。倍率 2
  2. 1 と同じページを、iPhone の Safari の UA と倍率 3 で開き、ケーキを1つずつ画面に送って、前後の行ごと撮った
  3. 「最近見た選手」に、今日が誕生日の2人と、昨日・明日・明後日が誕生日の人を1人ずつ入れて、`/pro/` と `/pro/?month=12` を開いた。検索欄も押した
- 結果:
  - 印の付いた写真はどの条件でも19（輪 12・ケーキ 7）
  - ケーキの7つは、どれも行の `data-birthday` が今日（12-21）で、marks.json の今日のキーにいる人。今日のキーに無い人へのケーキは 0
  - 撮った画像では、ケーキは写真の右上に、はみ出して全部見えた。写真やほかの行の下に隠れる・崩れるものは 0
  - 「最近見た選手」は 28px のチップ（`.mj-pro-recent-link`）で、決定8のとおり印は付かない（5人のうち今日が誕生日の2人にも付かない）。検索欄を押しても候補の一覧は出なかった
- ケーキの上の要素を `elementFromPoint` で調べると、行のリンク（`a.mj-pro-row-link`）が返った。ただしケーキは `pointer-events: none` なので、この方法では重なりの順を判断できない（画像では見えている）
- 撮った画像には選手の名前とケーキが一緒に写るので、ログには入れていない

### Safari だけで起きうる候補（確かめていない。直していない）

- pro/ の一覧は、名前のセル（`th`、`position: relative`）の中のリンク `a.mj-pro-row-link` に、写真と `::after`（`position: absolute`、幅 100vw で行に広げる）がある（style.css の `.mj-pro-table tbody th` と `.mj-pro-row-link::after`）
- この作りには、iOS の Safari だけで `::after` の広がりがずれた前例がある（CHAT-1209-PRP-145。style.css の同じ節のコメント）。ケーキの包み（`.mj-mark`、`position: relative`）が入ったことで、Safari では包みが `::after` の基準になる、あるいは重なりの順が変わる、などがありうる。その場合、ケーキが別の行の写真の縁に出て見えたり、隠れたりしうる
- 平野さんの画面の「今日が誕生日でない人」は、今日が誕生日の人のケーキが、隣の行の写真の縁に出て見えている可能性もある（Chromium では、ケーキは今日が誕生日の人の写真にだけ付いている）

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SRV-80
- ブランチ: work/1221-srv-mark
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SRV-79.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-srv-mark
- 確認用URL: なし（コードを変えていない）
- マージ: ログと決定のみ（コードは変えていない）
- issue: #775
- 判断が必要なこと:
  - 止まる条件に当たった。平野さんの報告（今日のキーに無い人へのケーキ、隠れて崩れるケーキ）は、Chromium では390px の明暗・iPhone の UA・倍率3・誕生月 12月の絞り込み・最近見た選手のどれでも再現しなかった。WebKit はこの環境に無く、入れるのは禁止なので試せなかった。推測では直していない
  - 先へ進めるには、次のどれかが要る
    - 平野さんのスクリーンショットで、ケーキが出た行と、その行の上下の行の写真の位置を見る（ケーキが、今日が誕生日の人の写真から隣の行へずれて見えていないか）
    - iPhone の Safari で、今日が誕生日の人の行の前後を拡大して見る
    - WebKit で確かめられる場所（WebKit の入ったセッションなど）で、同じ条件を試す
  - 本番では、今も平野さんの iPhone で誤った印が出ている見込み（申告値。ここからは検証できない）。Chromium の本番の画面では、印は正しい（今日が誕生日の7人にだけケーキ）
- 未確認の項目:
  - WebKit（iOS の Safari）での見え方。この環境では試せない
  - 未マージの3本（work/1204-prp-nenpyo・work/1221-eks・work/1221-top）と、直す箇所が重なるか（直す箇所が決まってから確かめる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 35747fdf）: https://github.com/retroeater/mj-logs/tree/main/guide/35747fdf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b221798f.md

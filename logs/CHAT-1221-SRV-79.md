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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ec2219b6）: https://github.com/retroeater/mj-logs/tree/main/guide/ec2219b6

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ec2219b6/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ec2219b6/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ec2219b6/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ec2219b6/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ec2219b6/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ec2219b6/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md

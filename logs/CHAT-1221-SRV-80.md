# CHAT-1221-SRV-80

- 着手日時: 2026-12-21
- 対象issue: #775
- ブランチ: work/1221-srv-mark2（origin/cloudflare から作った）
- 着手時HEAD: b6b86a3bad（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：iPhone の Safari で pro/ の一覧の2行に出る黄色い字の正体を突き止めて直す（#775、SRV-79 の続き）
Chat-Ref: CHAT-1221-SRV-80
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-srv-mark2 を使う（SRV-79 の work/1221-srv-mark はログだけでマージ済みのため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1221-SRV-79 は、Chromium では再現せず判断待ちで止まった。平野さんの iPhone の画面の録画で、出ているものの形が分かったので、その正体を突き止めて直し、プレビューで止まる。
決定（2026-12-21、平野さん）

* （報告）2026-12-21 21:45 JST、iPhone の Safari（暗い配色）で https://ryoei.pro/pro/?month=12 を送ると、「菊田政俊」と「安藤りな」の2行に同じものが出る。平野さんによると、菊田政俊さんの誕生日は今日ではない（2週間以上前）
* ケーキは「今日（日本時間）が誕生日の選手」にだけ付ける（docs/decisions/pros.md の #775 の節の決定のまま。変えない）

前提（チャット側。平野さんの決定ではない）

* チャット側が録画を拡大して見たこと:
   * 出ているのはケーキの線画ではなく、黄色い文字。英小文字の「a」に見える1字（その前に字が続いていて、写真に隠れている可能性がある）
   * 名前の字と同じ高さ（同じ基線）で、写真の右の縁と名前の間にあり、左側は写真の下に隠れている
   * 色はケーキの暗い配色の線の色 `#f2c230` に近い黄色（要確認）
   * 同じ画面のほかの行（青木いちな・赤木クロ・安東郁敬・池田来斗・石川愛など）には出ていない
   * 13:42 のスクリーンショット（安藤りなの行）と 21:45 の録画で同じ形
* SRV-79 の Chromium の撮影では、印は今日が誕生日の7人にだけ付き、隠れたものは 0。したがってこの文字は、Chromium では見えない（描かれない・切られる・別の字になる）ものの可能性が高い（要確認）
* 疑い（どれも要確認）: 読み上げ用の隠した字（`.visually-hidden` など。たとえば SRV-77 で足した読み上げの文や、名前の `data-name`）が Safari では切られずに出ている。ケーキの SVG が読めずに代わりの字が出ている。2行だけが持つ字（旧名・別名・slug の字など）が写真の下に入っている。この作りは #775 より前からあった可能性もある
* 2人の行の誕生日は、ログに名前と並べて書かない（数で書く）

手順

1. #775 に着手のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1221-SRV-79 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SRV-80` を足す。`git branch -r --no-merged origin/cloudflare` で、変えるファイルの同じ関数・行・規則を変えている未マージの work/ が無いかを確かめる
2. 本番の `/pro/?month=12` の HTML と、JS が組んだ後の DOM で、2人の行の名前のセル（写真と名前の間）に何があるかを、ほかの行と比べて書く。字・要素・クラス・計算済みスタイル（色・`position`・`clip`・`overflow`・`font`）を表にする。黄色い字の出どころ（生成のコード・JS・CSS の関数と行）と、#775 の前（SRV-65 の前の cloudflare）からあったかを書く。Chromium で見えない理由と、Safari で見える理由を、仕組みで説明する（WebKit で試せないときは、その旨と根拠を書く）
3. 原因を直す（Safari でも出ない作りにし、読み上げに要るものは残す）。テストを足して流す（足したテストは、直しを外すと落ちることを確かめる）。同じ作りがほかのページ（トップ・houou・title・saikyo・calendar・log）にあれば直し、直したページを書く。直したところを Chromium の 390px の明暗で撮り、印の無いページの撮り比べ（SRV-77 と同じ8ページ）をやり直して、判断待ちで止まる

止まる条件

* #775 が閉じている、他セッションの着手中コメントがある
* 未マージの work/ ブランチが、変えるファイルの同じ関数・行・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 手順2で、2人の行にだけある黄色い字の出どころが見つからない（推測で直さず、調べたものを全部書いて止まる）
* 直すには、決定（今日が誕生日の人だけ・写真の右上に重ねる線画）を変える必要がある
* 印の無いページの撮り比べで、既知のノイズ（CHAT-1213-SRV-55 などのログのとおり）のほかの違いが出た
* テストが通らない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SRV-80.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。#775 は open、他セッションの着手中コメントなし（最後は本セッションの SRV-79 の判断待ち）。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b221798f）: https://github.com/retroeater/mj-logs/tree/main/guide/b221798f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b221798f.md

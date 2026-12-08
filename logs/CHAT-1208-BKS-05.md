# CHAT-1208-BKS-05

- 着手日時: 2026-12-08
- 対象issue: #692
- ブランチ: work/1208-bks
- 着手時HEAD: e0183010

## 指示

【Claude作成】Claude Code 向け指示：「mj_書籍」カレンダーの同期を戻す前の調べ（今のシートで同期が動くか・公開設定・置き場所・使用量）。変更はログだけ Chat-Ref: CHAT-1208-BKS-05 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（調査だけの指示） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-bks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-bks を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1208-bks origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
「mj_書籍」カレンダーの予定を「書籍」シート（`scripts/lib/other_book.py` の `SPREADSHEET_ID` のブック）から自動で作る仕組み（2026-09-22 に凍結、ワークフローは 2026-10-14 に削除）を戻す。その前に、今の実物で何が動き何を直す必要があるかを調べ、平野さんに聞く判断の材料をそろえる。この指示ではコード・ワークフロー・カレンダー・シートを変えない。
決定（2026-12-08、平野さん）

* 「mj_書籍」の予定を「書籍」シートから自動で作るようにする（LVP のチャットで平野さんが要望。メニューの「カレンダー」を作り替える新しいページに、今の埋め込みの6つと mj_書籍の7つを載せるため）
* 予定の形・実行の頻度・置き場所・再開の時機はまだ決まっていない（この調べの後に平野さんに聞く）

前提（チャット側。平野さんの決定ではない）

* 同期の仕組みと戻し方は docs/notes/books-calendar.md・docs/notes/books-freeze.md「再開するときに戻す手順」の2・5。誕生日（sync-birthday-calendar）・道場部ゲスト（sync-dojo-calendar）は今は run-daily から呼ばれている（docs/notes/github-actions.md）
* LVP の伝言（2026-12-08）で分かっていること: `scripts/sync_books_calendar.py` は残っていて `lib/other_book` と `generate_books_pages` を読む。カレンダー ID は変数 `BOOKS_CALENDAR_ID`。今のシートは ISBN13 にハイフンが入り約110行、著者の列の見出しは「著者等」、「表示」の列がある（`other_book.BOOK_HIDDEN`）（いずれも要確認）
* カレンダー ID・シートの ID・サービスアカウントのメールアドレスはログに書かない（公開の mj-logs に写るため。変数名・定数名で呼ぶ）
* 鍵の要る読み取りは docs/notes/cloud-sessions.md「鍵」の方法で行う。この指示のために新しいワークフロー・Secret・変数を作らない。読めない項目は「未確認」として、読むのに何が要るかを書く

手順

1. #692 に他セッションの着手中コメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。`scripts/sync_books_calendar.py` が `generate_books_pages`・`lib/other_book` から何を読むか（見出しの照合・行数の範囲・ISBN13 の形の検査・発売日の形・「表示」の扱い・説明欄の URL の組み立て）を、関数名と行番号つきでログに表で書く。今の「書籍」シートで動かしたとき（dry-run）に止まる箇所・直す必要がある箇所を、実物を読めればその結果で、読めなければコードと docs から見込みで（見込みと明記して）書く。読めたら、行数・「表示」が N の行数・発売日が日まで入っている行数（N 以外のうち）・ISBN13 の重複と空の件数を表に書く。
2. 次を確かめてログに書く: (a) 「mj_書籍」が一般公開になっているか（カレンダーの公開用の iCal の URL を ID を伏せて取得して、200 か 404 かなど。確かめられなければ、平野さんが画面で見る場所の手順を書く）、(b) `BOOKS_CALENDAR_ID` と、サービスアカウントの「予定の変更権限」の共有が今も有効か（読めれば。予定の件数も）、(c) 予定の説明欄のリンク先 `https://ryoei.pro/books/<ISBN13>.html` が、今のシートの ISBN13（ハイフン入り）から組み立てると今の books/ のファイル名と合うか（合わない件数）。
3. 置き場所の選択肢（A: run-daily のジョブ、B: run-weekly のジョブ、C: 単体の定期実行、ほかにあれば）ごとに、Actions の使用量の見積もり（sync-birthday-calendar の最近の run の所要時間から、月の分数）と、docs/decisions/automation.md・operations.md の運行の決まりとの合い方を、表で書く。最後に、平野さんに聞く必要がある判断を「判断が必要なこと」に1つずつ、選択肢と事実を添えて並べる（推奨は書かなくてよい）。

止まる条件

* #692 に他セッションの着手中コメントがある
* 調べのために、コード・ワークフロー・カレンダーの予定・シートを変える必要が出た（変えずに、何が要るかを書いて止まる）
* 前提が実物と大きく食い違い、調べの対象が変わる（例: `sync_books_calendar.py` が無い）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-BKS-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3a50530f）: https://github.com/retroeater/mj-logs/tree/main/guide/3a50530f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3a50530f.md

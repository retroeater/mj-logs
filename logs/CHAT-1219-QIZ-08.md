# CHAT-1219-QIZ-08

- 着手日時: 2026-12-19
- 対象issue: #279
- ブランチ: work/1219-qiz
- 着手時HEAD: 87cba5b5da

## 指示

【Claude作成】Claude Code 向け指示：今日の一問のヒントから誕生月を外し、答えの画面（選手カード・共有のアイコン・投稿文）を直してマージする（#279、未公開のまま）
Chat-Ref: CHAT-1219-QIZ-08
マージ: 承認済み（チャットで。2026-12-19、下の「止まる条件」に当たらなければマージしてよい。変わるのは未公開のページ〈noindex・メニュー未掲載〉の /quiz/ の中だけ）。範囲は quiz/ の生成物（days.json・players.json・日ごとのページ・OGP 画像）・scripts/generate_quiz_pages.py・assets/quiz.js・assets/quiz.css・テスト（scripts/tests/）・docs（docs/decisions・docs/notes）
貼る時機: いつでも（CHAT-1218-QIZ-07 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-qiz の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-qiz を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1218-QIZ-07 の後、平野さんが本番の未公開のページ（#4、2026-12-19）を答え終えた画面と、X の投稿の画面を確かめた。

* ヒントに「誕生月: 7月」と「誕生日: 7月31日」が両方出る（同じことを2回聞いている）
* 外れたときの「残念、5回とも外れ」、答えの「今日の選手は 〇〇」（文字のリンク）、「X に投稿」「コピー」「共有」の文字のボタンが野暮ったい
* X の切り分け（QIZ-07 の見分け方①②）: URL だけを貼ると今日の一問のカードが出た。投稿文の全体を貼ると、1行目の「ryoei.pro」が X のリンクになり、トップのカード（題「日本プロ麻雀連盟の選手と大会のデータ | ryoei.pro」、画像なし）になった。原因は QIZ-07 の見立ての B

決定（2026-12-19、平野さん）

24. ヒントの種類から「誕生月」を外す（月日を出すときは常に「誕生日」）。正解にできる人が減ることは受け入れる（チャット側の数えで 850人 → 596人）。弱い値を出さない線（30%）と、ヒント5つ・答え5回の形は変えない
25. 外れたときは一言（今の「残念、5回とも外れ」）を出さず、答えの選手だけを見せる（Wordle と同じ）。当てたときの「正解！ …ヒントNつで正解」は今のまま
26. 答えの選手は、写真・名前・かなのカードで見せる。見た目は pro/ の個別ページの上部（.mj-pro-face の写真・名前・かな。写真が無い人は data-initial の頭文字）に合わせ、カード全体を押すと個別ページ（/pro/<slug>/）へ。X・note のアイコンやお気に入り☆は載せない
27. 共有のボタンは文字をやめてアイコンにし、X と共有の2つにする。共有（Web Share、navigator.share）が使えないブラウザでは、共有の代わりにコピーのアイコンを出す（今のコピーのボタンは、共有が使える端末では出さない）
28. 投稿文の1行目から「ryoei.pro」を外し「今日の一問 #N」にする（2行目のマスと「今月 N日目」、3行目の日ごとのページの URL は今のまま）

前提（チャット側。平野さんの決定ではない）

* チャット側の数え（決定24）: cloudflare（2026-12-19 00:20 JST ごろ）の workers/ask/data-profile.json・pro/compare.json・pro/search.json に、scripts/generate_quiz_pages.py の question_pool をそのまま使い、HINT_KINDS から「誕生月」の行だけを外して数えた。在籍者 1,097人、今 850人、外すと 596人。596人のうち search.json に写真の URL がある人は 529人（要確認。生成の時点で数え直してログに書く）
* 過去と今日の日（再生成の日〈JST〉まで）は、前の days.json の値を残す今の仕組み（schedule の previous、決定11）のまま変えない。今日 #4 などに残る「誕生月」のヒントはそのままでよい。誕生月が消えるのは明日以降の日
* 外す種類が減ると、明日以降の出題の並び（日付から決まる）が変わり、先の日の日ごとのページと OGP 画像が描き直される。これは見込みどおり
* 選手カードの写真は pro/search.json の写真の URL（今は X の 80×80。個別ページは 200×200 を使っている）を players.json か days.json に足して使う。どちらに足すか、大きさ（80 か 200 か）、頭文字の丸の出し方、「今日の選手」のような小さな見出しを付けるかは、個別ページの部品に合わせて Code が決めてよい（ログに書く）。外部の画像が読めないときに崩れないこと
* アイコンは、X は個別ページ（.mj-pro-sns）と同じ SVG、コピーは個別ページのカレンダーの「URL をコピー」と同じ SVG、共有は一般的な共有の形（矢印の出た箱など）。どのボタンにも読み上げ用の名前（aria-label「X に投稿」「共有」「コピー」）と title を付ける。コピーした後の「コピーしました」は、アイコンのボタンでも分かる形（title・読み上げ・短い表示など）で Code が決めてよい
* QIZ-07 の self-review の提案3件（テストの写しの並び・答える前のカードの下の余白 32px・CSS のコメント）は、この指示の差分で同じ箇所に触れるなら直してよい。余白は見た目が変わるので、直さない
* それ以外の QIZ-05 の仮置き（ヒントの文言・見た目・60日・OGP の形・FIRST_DAY など）は変えない

手順

1. 前提の確かめ: origin/cloudflare の scripts/generate_quiz_pages.py に HINT_KINDS の「誕生月」の行と BIRTHDAY_KIND があること、assets/quiz.js の結果の面に「残念、5回とも外れ」「コピー」と navigator.share の分岐、投稿文の1行目が「ryoei.pro 今日の一問」であることを確かめ、食い違えば止まる。未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）と、変えるファイルの重なりを見る
2. 決定24〜28 を入れる。誕生月を外して生成し、正解にできる人の数（見込み 596人）と写真のある人の数をログに書く。テストを直す・足す（決定ごとに、直しを外すと落ちる検査を1本以上。投稿文の1行目、外れたときに一言が無いこと、選手カードのリンク先、共有が無いときだけコピーが出ること、ヒントに「誕生月」が出ないこと〈明日以降の日〉）。画面は Playwright で、iPhone の幅（390×844）と PC（1920×1080）の、当てたとき・5回外れたとき・写真が無い選手のとき・navigator.share が無いときを、ライトとダークで画面写真に撮って見る
3. 記録とマージ: 決定24〜28 を docs/decisions/quiz.md に、答えの面と投稿文の仕様を docs/notes の /quiz/ の仕様に書く。#279 にコメントする。self-review（docs/notes/self-review.md）の後、止まる条件に当たらなければマージし、本番の未公開の URL で同じ4場面を確かめる

止まる条件

* 手順1の前提が食い違う。#279 にほかのセッションの着手中コメントがある
* 正解にできる人の数が 596人から ±20人を超えてずれる（シートの変化で説明できればログに書いて進めてよい）
* 再生成の日（JST）までの日の days.json の値（出題・ヒント）が変わる
* テストのどれかが落ちる、作業ブランチでの check-assets.yml の手動実行が success にならない
* quiz/ 以外の生成物に差分が出る（変更前の origin/cloudflare と比べて、シートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
* 直しに、既存のページ・共通の部品（navbar.js・pro/ の CSS など）・ワークフロー・配信の設定（_headers・_redirects・robots.txt）を変える必要が出る（個別ページの見た目に合わせるために pro/ の CSS を読む・同じ値を写すのはよい。pro/ 側のファイルを変えるなら止まる）
* self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、平野さんにもう一度見てもらう本番の未公開の URL（/quiz/ と今日の日ごとのページ）と、スマホでの「正しいときに見える形」（当てたとき・5回外れたとき・共有のボタン・X に投稿したときのカード）を書く。Code が決めた仮置き（写真の大きさ・見出しの有無・コピーした後の表示など）も並べる
* マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-QIZ-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj eb30465d）: https://github.com/retroeater/mj-logs/tree/main/guide/eb30465d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/eb30465d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/eb30465d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/eb30465d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/eb30465d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/eb30465d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/eb30465d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eb30465d.md

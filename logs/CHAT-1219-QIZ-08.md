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

## 経過

### 着手前の確認

- Chat-Ref の重複: CHAT-1219-QIZ-08 のコミットなし。QIZ は既存の続き（最初の指示ではない）
- 0章: ログの指示欄の末尾が指示文の最後の行と一致
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #279: open。他セッションの着手中コメントなし（直前は自分の QIZ-07 の完了コメント）。着手中コメントを書いた
- 未マージの work/ ブランチ: docs/notes/static-generation.md を触るのは work/1218-eks だけで、別の節（quiz の行ではない）。quiz/・generate_quiz_pages.py・assets/quiz.* を触るものはなし
- 前提: 在籍者 1097人、誕生月を入れた今の正解にできる選手 850人、誕生月を外すと 596人、そのうち写真あり 529人（チャット側の数と一致）

### 実装（008a2df4bb）

- 決定24: `HINT_KINDS` から誕生月を外した。正解にできる選手 596人（±20 の範囲）
- 決定25・26: 結果の面は「当てたときだけ一言」→「今日の選手」→選手のカード→投稿文→共有のアイコン。カードは `a.mj-quiz-player`（href は /pro/<slug>/）の中に写真（pro/ の `.mj-houou-player-photo` を写した 72px の丸）と名前（`.mj-pro-name`）・読み（`.mj-pro-sub`）。写真が無い・読み込みに失敗したときは頭の1字の丸（`is-initial`）に差し替える
- 読み・写真は `days.json` の各日に `kana`・`img` で持たせた（答えた後に開き直した日も players.json を読まずに出せるため）。写真は個別ページの名前の面と同じ 200×200。過去の日（残す日）も出題・ヒントは変えずに読み・写真だけ今の値で埋める（`with_faces`）
- 決定27: アイコンは生成時に HTML へ焼いた（X は `lib/sns_icons.py`、コピーは `lib/icons.py` の copy、共有は箱と矢印の新しい SVG）。JS は navigator.share が関数なら共有、無ければコピーを出す。各ボタンに aria-label と title（「X に投稿」「共有」「コピー」）
- 決定28: 投稿文の1行目を「今日の一問 #N」にした
- `assets/quiz.css` は pro/ の「推しの1年」のページ（scripts/pro_year_card.py）も読み、`.mj-quiz-share`・`.mj-quiz-btn` を使っている。この2つの規則は変えず、新しい部品は別のクラス（`.mj-quiz-icon` など）で足した。旧 `.mj-quiz-verdict.is-miss` だけ消した（使うのは quiz.js だけ）
- QIZ-07 のレビューの提案1（テストの dayPage の並びが実物と違う）は同じ箇所を触ったので直した（答えの欄をヒントの前へ）

### 生成物

- 再生成（OGP_FONT あり）: 在籍者 1097 / 正解にできる選手 596。days.json 369日（2026-12-16〜2027-12-19）、日ごとのページ 18、/quiz/ も共有のアイコンを焼くため変わった
- days.json の比較（前の版と）: 再生成の日（2026-12-19 JST）までの4日は出題・ヒントが同じ（読み・写真だけ足した）。今日の #4 の「誕生月: 7月」は残る。明日以降の 365日はすべて選び直し、誕生月は0件。写真の無い日は 46日（全日に読みあり）
- OGP 画像: 明日以降の14日分を新しく描いた（行が変わるため名前も変わる）。前の画像は消さない（決定11）ので quiz/ogp/ は 35 → 49枚
- quiz/ の外の生成物の差: なし

### 検査

- 決定ごとに直しを外すと落ちることを確かめた: 1行目を「ryoei.pro 今日の一問」に戻す → JS 3件落ちる／外れの一言を戻す → 1件／カードの href を変える → 2件／コピーを常に出す → 1件／HINT_KINDS に誕生月を戻す → Python 1件（明日以降の日に誕生月が無いことの検査は、再生成の前のデータでも落ちた）
- 全テスト: `python3 -m unittest discover -s scripts/tests` OK（3552、skipped 1）、`node --test scripts/tests/js/*.test.js` 315 pass、workers/ask 367 pass

### 画面（Playwright、ローカル）

- 390×844 と 1920×1080、ライトとダーク、当てた・5回外れた・写真の無い選手（days.json の今日の img を空にした）・navigator.share が無い、の16枚を撮って見た
- 16枚とも: 当てたときだけ一言、5回外れは一言なし、カードの href は /pro/ryosei.ota.40/、写真ありは 200px の画像が読めた、写真なしは「太」の丸、投稿文の1行目は「今日の一問 #4」、共有ありは X と共有（押すと navigator.share が1回呼ばれる）、共有なしは X とコピー（押すと「コピーしました」）
- ダークでは溝の色（`--mj-n-groove`）が面と同じ #1c1c1e でアイコンの丸が見えなかったので、`.mj-quiz-icon` に `--mj-n-line` の線を足した。投稿文の地もダークでは面と同じに見えるが、前からの見た目なので変えていない

### Code が決めた仮置き

- 写真: 200×200 の画像を 72px の丸で出す（pro/ の名前の面と同じ）
- 小見出し「今日の選手」をカードの上に置いた
- コピーした後: アイコンの横に「コピーしました」（失敗は「コピーできませんでした」）を文字で出す（role=status）。消さない
- 共有のアイコン: 44px の丸、溝の色の地と線

### 自己レビュー

1回目（新しい文脈のサブエージェント、`git diff origin/cloudflare...HEAD`）: 要修正なし。サブエージェントの実行: Python 3552 OK・JS 315 pass、days.json の再現（今作り直すとコミット済みと一致）、`git grep` で変更前の文言・キー（`残念、5回`・`SITE_LABEL`・`ryoei.pro 今日の一問`・`birthday_month`）の読む側が残っていないこと、推しの1年が使う quiz.css のクラスの規則が不変なこと。

| 指摘 | 扱い |
|---|---|
| 生成側の共有アイコンの id・aria-label・title を確かめる検査が無い（test_quiz_pages.py） | 直した（ce2c48b285、`test_share_icons`。aria-label を変えると落ちることを確かめた） |
| bindShare の `if (!share)` と playerCard の `if (entry.kana)` が未検査（quiz.js） | 直した（ce2c48b285、JS の検査2本。各分岐を外すと1件ずつ落ちる） |
| `簡略化:` の文に次の一手が無い（quiz.js bindShare） | 直した（ce2c48b285） |
| play() の上のコメントが古い（kana・img が無い） | 直した（ce2c48b285） |
| SHARE_ICON が line_icon の外枠を文字列で写している | 意図どおり（lib/icons.py に足すと共通部品の変更になる） |
| テストの dayPage の並びの入れ替えは決定と無関係 | 意図どおり（QIZ-07 のレビューの提案1。指示文で同じ箇所なら直してよいとされた） |

2回目（ce2c48b285 だけ）: 要修正なし。サブエージェントが足した検査それぞれについて直しを外すと落ちることを確かめた（Python 3553 OK・JS 317 pass）。

| 指摘 | 扱い |
|---|---|
| 古い HTML の検査が分岐を捕まえるのは fake_dom の click が例外を投げるため。showMonth の結果も見るとよい | 見送り（2回目の後にコードを直さない。#279 にコメントで移した） |
| `簡略化:` の「HTML の版を上げる」は版の仕組みが無く読み取りにくい | 見送り（同上、#279） |

### マージ前

- check-assets（手動実行、ce2c48b285）: success。Workers Builds（9940c44c71）: success
- プレビュー（別名 URL、UA に mj-internal）で同じ16場面を回し、ローカルと同じ結果（写真は CSP の下で 200px が読めた）
- #279 に完了のコメント（2回目の提案2件を含む）

### マージ

- cloudflare が2回進んでいたので取り込んだ（1回目: 上流の差は top_ask・style.css の応答の「次の問い」など、quiz と重ならない。衝突なし。取り込み後に Python OK・JS 319 pass、check-assets を 216227d245 で手動実行して success。2回目: 上流の差は docs/logs だけ）
- 再 fetch → `git merge-base --is-ancestor origin/cloudflare HEAD` OK → `git push origin work/1219-qiz:cloudflare`: `88197b9954..6d941f938d`

### 本番の確認

- Workers Builds（6d941f938d）: success。約1分後に https://ryoei.pro/quiz/2026-12-19/ が共有のアイコン（`id="quiz_copy"`）を含み、/assets/quiz.js が新しい1行目（「今日の一問」）を返した
- 本番で同じ16場面（390×844・1920×1080、ライト・ダーク、当てた・5回外れた・写真の無い選手・navigator.share が無い）を Playwright（UA に mj-internal）で回した: ローカル・プレビューと同じ結果（当てたときだけ一言、カードの href /pro/ryosei.ota.40/、写真 200px が読めた／写真なしは「太」の丸、1行目「今日の一問 #4」、共有あり → X と共有、共有なし → X とコピー〈押すと「コピーしました」〉）

## 報告

- 状態: 完了
- ブランチ: work/1219-qiz
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1219-QIZ-08.md
- 比較URL: https://github.com/retroeater/mj/compare/88197b9954...6d941f938d
- 確認用URL: なし（マージ済み。本番で確認した。この版の印: 答えた後に「今日の選手」の下に写真・名前・読みのカード、その下に丸いアイコンのボタン）
- マージ: 済み（`88197b9954..6d941f938d`。check-assets.yml の手動実行は 216227d245 で success。その後の差は cloudflare の docs/logs の取り込みだけ）
- issue: #279（着手中・完了と self-review 2回目の提案2件を移したコメント）
- 判断が必要なこと:
  - もう一度見てもらう本番の未公開の URL: https://ryoei.pro/quiz/ と https://ryoei.pro/quiz/2026-12-19/ （日付は今日〈JST〉に替える）
  - スマホでの「正しいときに見える形」:
    - 当てたとき: 緑の「正解！ …ヒントNつで正解」、その下に小見出し「今日の選手」と、写真（丸）・名前・読みのカード。カードのどこを押しても選手の個別ページへ。その下に投稿文（1行目「今日の一問 #N」）と丸いアイコンのボタン
    - 5回外れたとき: 一言は出ない。🟥 の札5つの下に、すぐ「今日の選手」とカード・投稿文・アイコン
    - 共有のボタン: iPhone（Safari）では X と共有（箱に上向きの矢印）の2つで、コピーは出ない。共有を押すと iOS の共有の画面が開く。共有の無いブラウザでは共有の代わりにコピー（四角が2枚重なった形）が出て、押すと横に「コピーしました」
    - X に投稿したときのカード: X のアイコンで開く投稿の画面に「今日の一問 #N」・マス・日ごとのページの URL が入り、カードはその日の今日の一問（og:title「今日の一問 #N」、ヒント①の画像）になる。1行目がリンクにならない
  - Code が決めた仮置き: 写真は 200×200 を 72px の丸で出す（pro/ の名前の面と同じ）／カードの上に小見出し「今日の選手」／コピーした後はアイコンの横に「コピーしました」（失敗は「コピーできませんでした」）の文字を出し、消さない／アイコンは 44px の丸で溝の色の地と線（ダークで丸が見えるように線を足した）
  - 写真の無い選手は 46日（全369日のうち）で、頭の1字の丸になる。投稿文の地がダークでは面と同じに見える（前からの見た目で、変えていない）
- 未確認の項目: 平野さんの iPhone の実機での見え方（上の4つ）と、X に投稿したときのカード（平野さんが X の投稿の画面で見る）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f14565db）: https://github.com/retroeater/mj-logs/tree/main/guide/f14565db

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6d941f93.md

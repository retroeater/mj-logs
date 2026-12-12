# CHAT-1212-SRV-43

- 着手日時: 2026-12-12
- 対象issue: #734
- ブランチ: work/1212-srv
- 着手時HEAD: 50d4c325da（origin/cloudflare に fast-forward）

## 指示

【Claude作成】Claude Code 向け指示：iPhone で「戻る」と検索欄だけが空になる件を、起きるページすべてで直す（プレビューで止まる） Chat-Ref: CHAT-1212-SRV-43 マージ: 判断待ちで止まる 作業ブランチ: クラウドセッションで実行する。work/1212-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1212-SRV-42 の洗い出しのとおり、iPhone（WebKit）でブラウザの「戻る」をすると、一覧は絞ったまま検索欄だけが空になるページを、live/ と同じ形で直す。作業ブランチのプレビューまで作って止まり、マージは平野さんが iPhone で見た後にする。
決定（2026-12-12、平野さん）

* SRV-42 の判断1（直す範囲）: 案A。起きるページをすべて直す。pro/・title/・log/・動画の一覧4つ（video_wayhome.js の1か所）・calendar/・houou 系の個人成績4つ（league.js の1か所）・saikyo/players/・共通ナビの「AI に質問」。pro/compare/・saikyo/vs/・houou/forecast/ は直さない（欄の値が表示を決めない）。欄の `autocomplete="off"` を外す案C は採らない
* SRV-42 の判断2（直す系列）: 案A。SRV が1本の指示でまとめて直す。受け持ちの JS は8つ（pro.js・title.js・log.js・video_wayhome.js・calendar.js・league.js・saikyo.js・top_ask.js か nav.js）。各 JS に、まねる方法の node の検査を1本ずつ残す。各系列の受け持ちのファイルを変えることを、この指示で許す（CHAT-1211-SRV-37 と同じ扱い）
* live/ は変えない（LVP の版が正）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: SRV-42 の判断3（saikyo/players/ の SRV-37 の pageshow が、WebKit が欄を空にする前に pinned() を見ているため、欄に途中の語を打ったまま離れて戻ると最近見た選手を出し直さない）は、SRV-37 のチャット側の直し漏れ。この直しと一緒に setTimeout(0) へ回して直す
* 直し方（live/ の CHAT-1212-LVP-117 と同じ形。実物に合わせて変えてよい）: pageshow（`e.persisted`）で、setTimeout(0) で次のタスクに回してから、表示の元の値（URL の q・状態・選んだ選手など）を欄へ戻して描き直す。見え方は変えない。まねる方法は SRV-42 の `## 経過` の 3
* 確かめ方（docs/instruction-template.md の入力の部品の行）: ページごとに、打つ → 行を開く → 戻る、をまねる検査を通す。ひらがな・変換中で離れたとき、候補を選んで離れたとき、絞り込みと文字を重ねて離れたときも試す。iPhone の実機は平野さんに頼む
* 未マージの work/ ブランチとの重なり（要確認）: 8つの JS と、それを生成物に入れる生成スクリプトを変えているもの。LVP の calendar/、SUG の #752（候補の部品）、PRP・TRP・TOP・AIC の作業ブランチを特に見る
* JS の変更に生成物の作り直しが要るとき（JS を生成物に埋め込んでいるページ）は、当たる系統を再生成する

手順

1. work/1212-srv を用意する。未マージの work/ ブランチのうち、8つの JS の同じ関数（pageshow・読み込みの初期化）を変えているものを表にする。SRV-42 の表と実物が食い違えば止まる。
2. 直す。各 JS に検査を1本ずつ足し、`python3 -m unittest discover -s scripts/tests` と JS の検査を回す。要れば当たる系統を再生成する。docs/decisions の分野のファイルに、この指示の決定を `## 2026-12-12（CHAT-1212-SRV-43）` の節で書く。
3. 確かめる: (a) 前提の確かめ方のとおりに試した表（ページごとに、操作・直す前・直した後）(b) 候補を出さないページの画面・計算済みスタイルが直す前と同じ（CHAT-1211-SRV-27 と同じ代表13ページ×明暗×390/1280。ノイズは SRV-27 のログの既知のもの）(c) 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか・setTimeout の回し方・検査の漏れ・受け持ちの外の変更）。要修正が出たら、直さずに止まる。作業ブランチを push し、`## 報告` の「判断が必要なこと」に、平野さんに iPhone で見てほしいページと操作（SRV-42 の判断4 の一覧と、saikyo/players/ で途中の語を打ったまま離れて戻る操作）を書いて止まる。マージはしない。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない
* SRV-42 の表と実物が食い違う
* 未マージの work/ ブランチが、この指示で変える同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* live/ を変える必要が出た（変えずに止まる）
* (b) で、ノイズ以外の違いが出た。レビューで要修正が出た
* 再生成で、Sheets API の 429 などによりページが欠けた

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（手順3 の (a) の表、プレビューで見てほしいページと操作を含める）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-SRV-43.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref のコミットは無い。#734 は open。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている
- work/1212-srv を origin/cloudflare（50d4c325da）から用意し、ログを先に push（8bdd945295）。#734 に着手中のコメント

### 1. 未マージの work/ ブランチとの重なり

`git branch -r --no-merged origin/cloudflare` の各ブランチで、8つの JS（assets/pro.js・title.js・log.js・calendar.js・league.js・saikyo.js・nav.js・top_ask.js、video_wayhome.js）を変えているものを見た。
JS は各ページが `<script src>` で読む別ファイル（生成物に埋め込んでいない）。

| ブランチ | 変えている JS | 変えている箇所 | pageshow・読み込みの初期化 |
|---|---|---|---|
| work/1204-prp-nenpyo | assets/pro.js | 年表の「もっと見る」で隠す行の数（893行あたり） | 触らない（同じファイルの別の箇所） |
| work/1212-tsf | assets/title.js | 頭から当てる引く語（readingKeys・searchRules）、検索結果を50人ずつ出す（pending・showMore） | 触らない（同じファイルの別の箇所） |

ほかの JS を変えている未マージのブランチは無い。止まる条件（同じ関数）に当たらないので全部を対象に進める。
SRV-42 の表（読み込みの初期化・pageshow の有無）を各 JS で読み直し、実物と一致した。

### 2. 直した内容

- 8つの JS（assets/pro.js・title.js・log.js・calendar.js・league.js〈initPlayers〉・saikyo.js〈個人成績〉・top_ask.js〈initAsk。共通ナビの「AI に質問」の欄は nav.js が作り top_ask.js が動かすので、動かす側に置いた〉、video_wayhome.js）に同じ形を足した:
  pagehide で欄の値を覚え、pageshow（persisted）で setTimeout(0) の後に、値が違えば入れ直す。bfcache は DOM ごと残すので、一覧・候補・成績は離れたときの値の表示のまま。欄だけを戻せば合う（描き直しはしない。見え方を変えない）
- live/ は URL から戻しているが、URL に語を書かないページ（title/・log/〈打つ間は書く〉・動画の一覧・calendar/・AI に質問）があるため、どのページも離れたときの欄の値から戻す形にそろえた（指示の「実物に合わせて変えてよい」）
- calendar.js: 既存の pageshow の refresh() を setTimeout(0) の中、入れ直しの後へ移した（欄が空なら行を読み直す判定を、WebKit が消した後の空で誤らないため）
- saikyo.js: 既存の pageshow の pinned() → showRecent() を setTimeout(0) の中、入れ直しの後へ移した（SRV-42 の判断3。途中の語を打ったまま戻ると語と候補のまま、空なら最近見た選手を描き直す）
- title.js: 1回目は2つ目の DOMContentLoaded（絞り込みの画面）の pageshow の隣に置き、filterInput が見えずに検査で落ちた。1つ目の DOMContentLoaded の末尾へ移した
- 検査: scripts/tests/js/bfcache_restore.test.js（pro.js・title.js・log.js・video_wayhome.js・league.js・saikyo.js・top_ask.js の7本と、bfcache でない pageshow では触らない7本）、calendar.test.js に1本。どれも pagehide → pageshow(persisted) → 欄を空にする → 時計を進める、で欄に語が戻るかを見る
  - scripts/tests/js/fake_dom.js: window.addEventListener を記録して window.fire で呼べるようにし、見つからない要素の代わりに空の要素を返す stubMissing を足した（ページの部品を全部作らずに読み込みの初期化を通すため。既定は今までどおり null）
  - calendar.test.js の既存の1本（bfcache から戻ったときに読み直す）は、読み直しが次のタスクになったので `await tick()` を足した
- 直す前のコードで落ちることの確かめ: 7つの JS を 50d4c325da の版に替えて bfcache_restore.test.js を回すと「入れ直す」の7本が落ち（not ok 1・3・5・7・9・11・13）、7本が通る。calendar.js を替えると追加の1本が落ちる（not ok 21）
- `node --test scripts/tests/js/*.test.js`: 130 件すべて通過。`python3 -m unittest discover -s scripts/tests`: 3234 件 OK（skipped=1）
- 再生成: 要らない。8つの JS は各ページが `<script src>` で読む別ファイルで、生成物に埋め込みもクエリの版付けも無い（`_headers` に JS の長いキャッシュの指定も無い）
- コミット e5e27681fd

### 3. 確かめ

#### (a) 離れて戻る操作のまね（直す前 50d4c325da／直した後 e5e27681fd）

Playwright の Chromium は bfcache を使わない（about/ → pro/ → 戻る で pageshow の persisted が false）ので、SRV-42 と同じくまねた:
ページで操作 → pagehide(persisted) を送る → 欄を空にする処理を setTimeout(0) で予約 → pageshow(persisted) を送る → 600ms 後に欄の値と本文（body の innerText のハッシュ）を見る。
変換中は CDP の Input.imeSetComposition で未確定のまま離れた。候補を選んで別ページへ移る pro/・AI に質問は、移り先を 204 で返して留まらせた。390×844・モバイル。2つの版を手元の http.server で出した。

| ページ | 操作 | 直す前（戻った後） | 直した後（戻った後） |
|---|---|---|---|
| pro/ | ひらがなで打つ | 欄「」・表示が変わる | 欄「せとくま」・表示が変わる |
| pro/ | 変換中(未確定)のまま | 欄「」・表示が変わる | 欄「かつまた」・表示が変わる |
| pro/ | 候補を選ぶ | 欄「」・表示そのまま | 欄「せとくまなおき」・表示そのまま |
| pro/?gender=（最初の値） | 絞り込み+文字 | 欄「」・表示が変わる | 欄「かつ」・表示が変わる |
| title/ | ひらがなで打つ | 欄「」・表示そのまま | 欄「かつまた」・表示そのまま |
| title/ | 変換中(未確定)のまま | 欄「」・表示そのまま | 欄「かつまた」・表示そのまま |
| title/?year=（最初の値） | 絞り込み+文字 | 欄「」・表示そのまま | 欄「勝又」・表示そのまま |
| log/ | ひらがなで打つ | 欄「」・表示そのまま | 欄「らーめん」・表示そのまま |
| log/ | 変換中(未確定)のまま | 欄「」・表示そのまま | 欄「しんじゅく」・表示そのまま |
| log/ | 候補を選ぶ | 欄「」・表示そのまま | 欄「」・表示そのまま |
| log/?pref=東京都 | 絞り込み+文字 | 欄「」・表示そのまま | 欄「らーめん」・表示そのまま |
| wayhome/ | ひらがなで打つ | 欄「」・表示そのまま | 欄「おがわ」・表示そのまま |
| wayhome/ | 変換中(未確定)のまま | 欄「」・表示そのまま | 欄「おがわ」・表示そのまま |
| exam/ | ひらがなで打つ | 欄「」・表示そのまま | 欄「しらとり」・表示そのまま |
| mtsuku/ | ひらがなで打つ | 欄「」・表示そのまま | 欄「うおたに」・表示そのまま |
| study/ | ひらがなで打つ | 欄「」・表示そのまま | 欄「あくつ」・表示そのまま |
| calendar/ | ひらがなで打つ | 欄「」・表示そのまま | 欄「かつまた」・表示そのまま |
| calendar/ | 変換中(未確定)のまま | 欄「」・表示そのまま | 欄「かつまた」・表示そのまま |
| calendar/ | 候補を選ぶ | 欄「」・表示そのまま | 欄「勝又」・表示そのまま |
| houou/players/ | ひらがなで打つ | 欄「」・表示そのまま | 欄「せとくま」・表示そのまま |
| houou/players/ | 変換中(未確定)のまま | 欄「」・表示そのまま | 欄「せとくま」・表示そのまま |
| houou/players/ | 候補を選ぶ | 欄「」・表示そのまま | 欄「瀬戸熊直樹」・表示そのまま |
| ouka/players/ | 候補を選ぶ | 欄「」・表示そのまま | 欄「わだ」・表示そのまま |
| jwrc/players/ | 候補を選ぶ | 欄「」・表示そのまま | 欄「勝又健志」・表示そのまま |
| wrcr/players/ | 候補を選ぶ | 欄「」・表示そのまま | 欄「勝又健志」・表示そのまま |
| saikyo/players/ | ひらがなで打つ | 欄「」・表示そのまま | 欄「かつまた」・表示そのまま |
| saikyo/players/ | 変換中(未確定)のまま | 欄「」・表示そのまま | 欄「かつまた」・表示そのまま |
| saikyo/players/ | 候補を選ぶ | 欄「」・表示そのまま | 欄「勝又健志」・表示そのまま |
| saikyo/players/ | 途中の語(1字) | 欄「」・表示そのまま | 欄「か」・表示そのまま |
| saikyo/players/ | 打たない | 欄「」・表示そのまま | 欄「」・表示そのまま |
| about/（共通ナビの「AI に質問」） | ひらがなで打つ | 欄「」・表示そのまま | 欄「せとくま」・表示そのまま |
| about/（共通ナビの「AI に質問」） | 変換中(未確定)のまま | 欄「」・表示そのまま | 欄「せとくま」・表示そのまま |
| about/（共通ナビの「AI に質問」） | 候補を選ぶ | 欄「」・表示そのまま | 欄「せとくまなお」・表示そのまま |

- 打った語・選んだ選手の名前は、直す前はすべて空になり、直した後はすべて離れたときの値に戻った。表示（本文）は両方の版で、離れたときのまま（pro/ を除く）
- pro/ の「表示が変わる」は両方の版で同じ: 件数の文が「1,098名」→「1名」（打つ間は件数の読み上げを遅らせる F-13 の遅れが、待ちの間に追いついたもの。直しによらない）
- log/ で候補を選ぶと、語はタグになって欄は空になる（直す前も直した後も空のまま。食い違いは起きない）
- ouka/players/ の「わだ」は候補を選べず語のまま（語の選び方のため。欄の戻りは確かめられている）
- saikyo/players/ の「打たない」: 直す前も直した後も欄は空のまま。最近見た選手の描き直しは入れ直しの後に回り、エラーなし
- ページのエラー（pageerror）は両方の版で0件

#### (b) 代表13ページ×明暗×390/1280 の画面・計算済みスタイル

SRV-27 の撮影の台本（s23.js・cmp.py。代表13ページ、明暗×幅 390/1280、画面の高さと全体の撮影・全要素の計算済みスタイル）で、直す前（b43、50d4c325da）と直した後（a43、e5e27681fd）を比べた。

- 計算済みスタイル: 52 組すべての全要素で一致（変わったカスタムプロパティも0）。ページのエラー0件
- 画素の違い（8枚）:
  - live/ の6枚（390 は x16〜374・y207〜834 の 1.491%／1.193%、1280 は x456〜824・y207〜834 の 0.460%／0.375%）: 番組の一覧の場所。SRV-27 の既知のノイズ（390）と同じ場所で、直す前の版を2回撮って比べても同じ6枚が出た（n1 と n2。1280 も撮るたびに変わる）。live/ は変えていない
  - pro/ayumu.shikata.39/ 明 1280 全体の 0.001%: SRV-27 の既知のノイズ
  - トップ（index.html）明 390 の 0.004%（x33〜71・y255〜283）: 既知の一覧には無い。直した後の版を撮り直した n3 と a43 を比べると同じ場所が出て、直す前の撮り直し n1 と直した後の撮り直し n3 は一致した。撮るたびの違い（ノイズ）と判断した
- ノイズのほかの違いは無い（止まる条件に当たらない）

#### (c) サブエージェントのレビュー（1回目）

docs/notes/self-review.md のとおり、目的・決定・`git diff origin/cloudflare...HEAD`（docs を除く）・コード規約を渡した。要修正は0件。

| 指摘 | 扱い |
|---|---|
| 範囲は決定どおり（live.js・compare/・vs/・forecast/ に触れない。league.js は createSearch でなく initPlayers に置いた） | 問題なし |
| setTimeout(0) と WebKit の reset の順、pagehide を使うことの妥当性、二重登録・スコープ、既存の pageshow との順 | 問題なし |
| 提案: 打ってから 120ms 以内（title/・動画の一覧の描画待ち）に離れると、止まったタイマーが戻った後に再開し、reset の後・入れ直しの前に空の欄で描き直すことがありうる（一覧は絞らず欄に語）。直すなら入れ直しの後で clearTimeout して描き直す、直さないなら `簡略化:` で残す | 直さない（指示は要修正で止まり、提案は直さない）。報告の「判断が必要なこと」2 |
| 提案: saikyo/players/ の pinned() を入れ直しの後で見る順を確かめる検査が無い（外から見える差はほぼ無い） | 直さない。報告の「判断が必要なこと」3 |
| 提案（軽微）: stubMissing で、ページが要る要素が無くても初期化を通るので検査が少し弱まる。stub() の `const key = selector` は不要な別名 | 直さない。報告の「判断が必要なこと」3 |
| 検査は直す前のコードで落ちる（レビュー側でも8本落ちを確かめた）、fake_dom の変更はほかの検査を壊さない（130 件通過）、コード規約、配信のキャッシュ | 問題なし |

往復は1回。要修正が無いので、ここで止める（マージしない指示）。

### 4. プレビュー

- e5e27681fd の Workers Builds（check-runs の「Workers Builds: mj」）は completed／success。プレビューの URL は最終報告にだけ書く
- 本番には反映していない（マージしない）


## 報告

- 状態: 中断（範囲の決定が置き換わり、平野さんが止めた） / 続き: CHAT-1212-SRV-44
- ブランチ: work/1212-srv
- ログ: https://github.com/retroeater/mj/blob/work/1212-srv/docs/logs/CHAT-1212-SRV-43.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1212-srv
- 確認用URL: プレビューあり（URL は最終報告）。見た目は変えていないので版の印は無い。iPhone で検索欄に打って別のページへ移り、戻ったときに欄に語が残っていればこの版
- マージ: 未（平野さんの判断待ち。指示のとおりプレビューで止まった）
- issue: #734（着手中・判断待ちのコメント）
- 判断が必要なこと:
  1. iPhone で見てほしいページと操作（どれも「打つ → 行や候補を開く → ブラウザの戻る」の後に、欄の語と一覧が合っているか。ひらがなで打つ・変換中のまま離れる、も1回ずつ）:
     - pro/: 欄に「かつまた」と打つ → 表の勝又健志の行を開く → 戻る。絞り込み（性別など）を付けてから打っても同じ
     - title/: 欄に選手の名前を打つ → 結果の選手を開く → 戻る
     - log/: 欄に「新宿」と打つ → 店のカードを開く → 戻る
     - wayhome/（帰り道）: 欄に「おがわ」と打つ → 動画のカードを開く → 戻る（exam/・mtsuku/・study/ も同じ JS）
     - houou/players/: 選手を選ぶ → 成績の中のリンク（個別ページなど）を開く → 戻る（ouka/・jwrc/・wrcr/ の players/ も同じ JS）
     - saikyo/players/: 選手を選ぶ → 成績の中のリンクを開く → 戻る。もう1つ、欄に途中の語（「か」など）を打ったまま、ナビで別のページへ移る → 戻る（語と候補のまま。欄を空にして離れたときは、最近見た選手が出る）
     - calendar/: 欄に名前を打つ → ナビで別のページへ → 戻る
     - 共通ナビの「AI に質問」: 質問して答えのリンクを開く → 戻る
     - 対照: live/（変えていない。欄が戻ること）
  2. レビューの提案（120ms の描画待ち）: 打ってから描画の待ち（title/・動画の一覧は 120ms、log/ は 200ms）の内に離れると、戻った後に空の欄で描き直し、一覧は絞らず欄に語、になりうる（pro/ の打つたびの絞り込みは待ちが無い）。案A: 今のままにして `簡略化:` のコメントを足す 案B: 入れ直しの後で待ちを止めて描き直す（live/ の形。見え方は変えない）。推奨は案A（打って 0.2 秒以内に別のページへ移る見込みは低い）
  3. レビューの軽い提案2件（saikyo/players/ の pinned() の順の検査が無い、fake_dom.js の stub() の不要な別名と stubMissing で検査が弱まる点）: 直さずにおくか。推奨は直さない（外から見える差は無く、検査が見るのは欄の入れ直しだけ）
- 未確認の項目: iOS の WebKit での実際の見え方（この環境に Playwright の WebKit が無く、Chromium は bfcache を使わないので、pagehide → 欄を消す処理の予約 → pageshow の順でまねて確かめた）。平野さんの iPhone で判断1 の操作を見れば済む。「AI に質問」は答えを Worker に問えないので、候補を出した状態でまねた
- エラー: なし


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 129da9d0）: https://github.com/retroeater/mj-logs/tree/main/guide/129da9d0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d7adea02.md

# CHAT-1212-SUG-01

- 着手日時: 2026-12-12
- 対象issue: #752
- ブランチ: work/1212-sug
- 着手時HEAD: dd31f34

## 指示

【Claude作成】Claude Code 向け指示：候補（サジェスト）の部品を1つにまとめる前に、今ある候補の部品を全部洗い出し、まとめ方の設計案と移す順を出す（調査だけ。#752） Chat-Ref: CHAT-1212-SUG-01 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1212-sug を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
サイトの各ページに写して作られた候補（サジェスト）の部品を1つにまとめるため（#752）、今ある候補の部品を全部洗い出し、まとめ方の設計案・差の解き方・移す順を出す。この指示ではコードを変えない（変えるのはログと docs/decisions だけ）。
決定（平野さん。docs/decisions/site-review.md の「2026-12-11（CHAT-1211-SRV-33）」「2026-12-11（CHAT-1211-SRV-34）」の節）

* 候補の部品を1つにまとめる issue（#752）を起こし、受け持ちは系列 SUG とする（SRV-32 の防ぐ案 P5 を採る）
* 部品を写したために生まれた差（CHAT-1211-SRV-32 の (b) の13・29〜33。変換を取り消す Esc で欄が空になる・閉じる／鳳凰戦の選手の検索で旧名が引けない／「戻る」で最近見た選手の一覧が古いまま残る／Esc・1件のときの Enter・Tab の回り方の違い／消すボタンを押す間に欄を離れない手当の有無）は、系列ごとには直さず、まとめる中で消す
* ナビの AI 検索と houou 系（SRV-32 の (b)13・25・29・32）は、#752 の中で扱う
* Esc と ↑↓ の動きを揃えるかは、SRV-32 の判断9 と同じ件として #752 で扱う
* iPhone の実機の切り分け（SRV-32 の見立て (a)〈変換中に押すと確定の input で候補の行が作り直され、押したことが捨てられる〉）は外した。見立て (a) は #752 の確かめの観点にとどめる

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 大きな変更なので、最初の指示は調べと設計案だけにし、移す作業は平野さんの答えの後に分けて出す
* 洗い出しの元は CHAT-1211-SRV-32 のログの `## 経過`「③」の表と `## 報告` の (b) の表（24〜33）。ただしその後に次がマージされ、候補の部品が変わっている（要確認。手順1で実物と突き合わせる）:
   * SRV-36（候補の見た目。`.mj-houou-suggest`・`.mj-log-suggest`・選んだ行の地・`.mj-saikyo-n-suggest`）
   * SRV-41（SRV-37 の検索の中身。saikyo/vs の読み、saikyo.js の最近見た選手の読み直し、動画の一覧の照合）
   * LVP-108〜LVP-119（live/ のタイトル戦の候補・候補の件数・↑↓・pageshow など。#751・#755・#759）
   * PRP の pro/ の直し（docs/decisions/pros.md の 2026-12-11〜12 の節。検索の重さの本当の原因〈ページ全体の描き直し・league.js の候補の描き直し・索引の読み込み〉は #752 の進み具合を見てから扱う、と決めてある）
* SRV-32 の表の行番号の多くはサブエージェントの読みで、確かめられていない（SRV-32 の `## 報告`「未確認の項目」）。この指示の表は実物で確かめた行番号で書く
* 候補の動きに関わる既決（チャット側が見つけたもの。ほかにもありうる）。まとめると、ページによってはこれと違う動きになるので、設計案では食い違いを明示する:
   * docs/decisions/live.md（LVP-84）: 候補を選ばずに Enter を押したときは全文検索のまま（候補が1件でも Enter だけでは選ばない）
   * docs/decisions/live.md（LVP-108〜110）: タイトル戦の候補を人名の候補より上に出す。候補の右端の件数は、絞り込みを掛けた後の数にする
   * docs/decisions/saikyo.md（HTH-08 の仮置きの確定）: saikyo/vs の「変更」は Esc・欄の外へ移る・外を押すの3つで元に戻る。検索欄の Tab・Enter・Shift+Tab の操作は残す
   * docs/decisions/pros.md: 入力欄を押したときに最近見た選手・お気に入りを候補の先頭に出す動きは残す（pro/compare）
   * docs/decisions/houou.md: 検索の候補の左端に X の画像を出す。WRC・WRC-R の候補の右端の文言
* 未マージの作業ブランチのうち、候補の部品と同じファイルに触れていそうなもの（チャット側が mj-logs から見たもの。要確認）: work/1212-tsf（CHAT-1212-TSF-04、title/ の検索の読み・ローマ字と結果の件数の上限。title.js・search_match.js・saikyo.js に触れる）。この指示はコードを変えないので止まらないが、設計案の「移す順」には入れる
* 確かめの観点は docs/instruction-template.md の入力の部品の行（ひらがな・変換中・指〈touch〉・絞り込みとの組み合わせ・遅い端末〈CPU を落とした計測〉。iPhone の実機は平野さんに見てもらうページと操作を書く）

手順

1. 着手前の確かめ（どれも食い違えば止まる、ではなく、食い違いをログに書いて進める。止まるのは「止まる条件」に当たったときだけ）:
   * #752 の本文・コメント・状態を読む（Open で、他のセッションの着手中のコメントが無いこと）。#752 に着手中のコメントを書く（本文・状態・ラベルは変えない）
   * 同じ論点の issue を、クローズ済みとコメントを含めて検索する（検索語の例: 候補・サジェスト・suggest・combobox・listbox・最近見た選手・Esc）。見つかった issue を番号と題で表にする
   * `git branch -r --no-merged origin/cloudflare` の各ブランチについて、cloudflare との差に手順2 で見つけた候補の部品のファイル（JS・CSS・生成スクリプト・テスト）が入っているかを表にする（ブランチ・ファイル・最後のコミットの Chat-Ref）
   * docs/decisions/ 全体を、候補・サジェスト・Esc・Enter・↑↓・最近見た選手・お気に入り の語で検索し、候補の動きを決めた行を、ファイルと節の見出しで表にする（上の「前提」の既決の一覧と突き合わせ、増えたもの・違うものを書く）
2. 今の候補の部品の棚卸し（読むだけ。読むだけのサブエージェントに分けてよいが、表の各行のファイル:行は自分で開いて確かめ、確かめていない行には印を付ける）:
   * `git grep` で、候補の部品を全部見つける（例: `role="listbox"`・`role="option"`・`aria-activedescendant`・`aria-autocomplete`・`suggest` の付くクラスや関数）。SRV-32 の10か所（live.js・league.js〈pro/ のトップ・houou 系 players/〉・pro/compare・saikyo.js〈saikyo/players・saikyo/vs〉・title.js〈最近見た選手〉・top_ask.js〈ナビの AI 検索〉・nav.js・log.js・calendar.js）のほかにあれば足す
   * 部品ごとに次を1つの表にする（列は増やしてよい）: ページ／ファイル:行／候補の要素（li・a・button）／データと索引の出どころ／照合（正規化・かなの読み・ローマ字・旧名）／出す条件（フォーカス）／閉じ方／input ごとに作り直すか／変換中の扱い（isComposing・keyCode 229）／↑↓・Enter・1件のときの Enter・Esc（変換を取り消す Esc を含む）・Tab／選んだときの動き（移る・絞る・欄に入れる）／最近見た選手・お気に入り／pageshow の読み直し／消すボタンの手当／aria／CSS のクラス／テストの有無／受け持ちの系列（最後に変えた Chat-Ref）
   * SRV-32 の (b) の13・24〜33 の各行が今も残っているか（直った・残る・形が変わった）を、行の番号ごとに書く
   * 打つたびの重さの今の値を、SRV-32 の `## 経過`「②」と同じ測り方（本番、ヘッドレス Chromium、390×844・hasTouch、CPU 6倍遅く、1文字ずつ 400ms おき、50ms 超のフレーム）で、候補のあるページごとに測る（打つ文字は SRV-32 と同じ「佐」「2」と、ひらがな1語）。まとめた後に同じ測り方で比べる基準にする
3. 設計案をログの `## 報告`「判断が必要なこと」に書く（コードは書かない）:
   * 共通の部品の形: 置き場所とファイル名の案、ページごとに差すもの（データ・照合・選んだときの動き・行の描き方・最近見た選手）と、部品の中に固定するもの（キー操作・閉じ方・変換中の扱い・aria・pageshow・消すボタンの手当）。WAI-ARIA の combobox の形に寄せるかどうかも書く。部品の作りが見立て (a)（変換中に押すと行が作り直される）をどう避けるかも書く
   * 差の解き方: 手順2 の表で部品ごとに違う動き（Esc・1件のときの Enter・Tab・閉じ方・出す条件・最近見た選手の扱い など）を1件ずつ並べ、揃える先の案（案A／案B…）と推奨・理由を書く。既決（手順1 の表）と食い違う案には、置き換える既決のファイルと節を添える
   * 移す順と指示の分け方: 1本の指示は3項目程度まで。各ページの受け持ちの系列と、手順1 の未マージのブランチとの重なりを見て、先に移すページの順と理由を書く。各段のマージ前の確かめ（instruction-template の入力の部品の観点、手順2 の重さの測り方での前後の比較、テストの置き場所）と、平野さんに iPhone で見てもらうページと操作を書く
   * 部品を写さないための検査（例: 候補の部品の作りがほかのファイルに再び書かれたら落ちるテスト）の要否の案

止まる条件

* #752 が閉じている、または他のセッションの着手中のコメントがある
* 同じ論点の open issue があり、#752 と受け持ちが重なる（番号と題を報告に書いて止まる）
* ログと docs/decisions のほかのファイルを変える必要が出た（変えずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（表は全件で書き、略さない）
* #752 に、ログへのリンクと判断待ちのコメントを書く（本文・状態・ラベルは変えない）
* マージは冒頭の「マージ:」の行のとおり（ログと docs/decisions だけを cloudflare へ入れる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-SUG-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子の確認: `CHAT-[0-9]{4}-SUG-` のコミット・`docs/logs/CHAT-*-SUG-*.md` の追加は全ブランチで0件。同じ Chat-Ref のコミットも0件
- work/1212-sug はローカル・リモートとも無し。`git checkout -b work/1212-sug origin/cloudflare` で用意（origin/cloudflare = dd31f34）
- #752: state=open、コメント0件
- 0. 指示欄の末尾は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り（欠けなし）
- #752 に着手中のコメント: https://github.com/retroeater/mj/issues/752#issuecomment-7653009038

### 手順1 着手前の確かめ

#### #752

- open・コメントは着手中の1件（私）だけ。ラベル「状況: 待ち」「分野: 整理・保守」「対象: 全ページ」
- 本文の「待つもの」（SRV の候補の見た目の直し・LVP の live/ の検索の直し〈#751 を含む〉のマージ）: どちらもマージ済み（SRV-36 の e45a5c3e0a〈style.css の `.mj-houou-suggest` 6079〜 に枠と影が戻っている〉、#751・#755・#759 は closed）
- 本文の「写した先」の一覧に無いもの: houou/forecast/（league.js の `createSearch` を `kind === 'forecast'` で使う。league.js:2320〜2322。未公開。work/1212-fcs-pub が公開の作業中）

#### 同じ論点の issue（REST の search/issues。題で 候補・サジェスト・suggest・combobox・listbox・最近見た・Esc・検索欄・変換・IME・正規化・読み、本文とコメントで 候補・サジェスト・suggest・combobox・listbox・最近見た選手・Esc）

本文・コメントまで広げた検索は 155件当たり、ほとんどが別の意味の「候補」（取り込みの候補・候補タブなど）だった。候補の部品に関わるものだけを挙げる。

| # | 状態 | 題 | #752 との関係 |
|---|---|---|---|
| 236 | closed | 「最近見た選手」を localStorage で表示する | 最近見た選手の元の issue |
| 248 | closed | 型Aの検索欄を常時表示にするか見直す | 経緯だけ |
| 415 | open | 選手名の絞り込みの正規化（空白・異体字）を全ページでそろえる | 照合（mjSearch の normalize）の側。部品の受け持ち（表示・キー・閉じ方）とは重ならない。部品は照合をページから差す形にするので、#415 の直しは search_match.js に入れれば部品の全ページに行き渡る |
| 614 | open | houou/・ouka/・jwrc/・wrcr/ で共有する内部の名前を大会に依らない名前にそろえる | `.mj-houou-suggest`・`houou_suggest` の名前。部品に移すときに名前を決めると重なる（判断が必要なこと 7） |
| 670 | closed | 最強戦の対戦成績の選手の入力欄を houou/ の検索欄の形にそろえる | 写した経緯（saikyo/vs） |
| 705 | closed | live/ の検索欄に人名の候補を出すか検討する | LVP-84 の既決の元 |
| 706 | closed | 検索欄の消去の ✕ が iPhone の Safari で出ない | 消すボタンの手当の元（TRP-06） |
| 707 | closed | ナビの AI 検索の欄で、入力中に選手名の候補を出す | top_ask.js の候補の元（AIC-80） |
| 708 | open | saikyo/vs/ の欄の入力のタイマー（120ms）が blur で止まらず、右の欄の候補が隠れることがある（推定） | 部品の閉じ方・タイマーの件。saikyo/vs を部品に移すときに消える。受け持ちは最強戦の系列で、#752 の受け持ちと重なるが、#752 の本文が「近い issue」として挙げているので止まらない（判断が必要なこと 7） |
| 715 | closed | live/ の検索の候補: 0件の文の書き直しの往復と LoadOrderTest の正規表現 | 経緯だけ |
| 730 | closed | /calendar/ に選手の予定の欄（検索＋お気に入り）を足す | calendar の選手の行の元 |
| 732 | closed | /calendar/ の選手の予定の行を候補・最近見た選手の行に合わせる | 同上 |
| 751 | closed | live/ のトップの検索欄にタイトル戦の候補を出す | LVP-108〜110 の既決の元 |
| 755 | closed | live/ のトップの全文検索をひらがな・ローマ字で引けるようにし、打つたびの処理を軽くする | 重さの直し（下の計測で「2」が 1,421ms → 102ms） |
| 759 | closed | live/ のトップで行を開いて戻ると、一覧は絞られたまま検索欄が空に見える（iPhone） | live.js の pageshow（LVP-119） |
| 734 | open | 全体の直し（包括レビュー 2026-12-09 の後） | #752 の親 |

止まる条件（同じ論点の open issue で受け持ちが重なる）には当たらないと判断した: open の #415・#614・#708 はどれも #752 の本文か親 #734 の流れで関係が書かれている、または照合・名前の側で部品の受け持ちと別。

#### 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`、2026-12-12 の fetch 後）

候補の部品のファイル（assets/live.js・league.js・pro.js・saikyo.js・title.js・top_ask.js・nav.js・log.js・calendar.js・search_match.js・video_wayhome.js・style.css・style.min.css・assets/calendar.css・生成スクリプト 7本・scripts/tests/・navbar.js）との重なり。

| ブランチ | 最後のコミットの Chat-Ref | 差のうち部品のファイル | 候補の部品に触れるか |
|---|---|---|---|
| origin/work/1103-ryo5 | CHAT-1103-RYO-05 | scripts/tests/test_survey_ryoei_photos.py | 触れない |
| origin/work/1115-rsc-autowrite | CHAT-1115-RSC-31 | scripts/tests/test_research_candidates.py | 触れない |
| origin/work/1130-prp-pre | CHAT-1201-PRP-32 | なし（ログと決定だけ） | 触れない |
| origin/work/1204-prp-nenpyo | CHAT-1204-PRP-72 | assets/pro.js・scripts/generate_pro_pages.py・scripts/tests/test_pro_pages.py・style.css | 年表の折りたたみ。候補の行（suggest・listbox・keydown・Escape・pageshow・aria）の差は無し（`git diff` の +/- 行を grep で確かめた）。2026-12-04 から止まっている |
| origin/work/1209-aic-fail | CHAT-1209-AIC-108 | なし（ログと決定だけ） | 触れない |
| origin/work/1212-fcs-pub | CHAT-1212-FCS-14 | scripts/generate_houou_pages.py・scripts/tests/test_houou_forecast.py・test_houou_pages.py・style.css・style.min.css | houou/forecast/ の公開。forecast は league.js の `createSearch` を使う（部品の使い手が1つ増える）。候補の行そのものの差は無し |
| origin/work/1212-prp-2 | CHAT-1212-PRP-175 | scripts/tests/test_feed_note_articles.py | 触れない |
| origin/work/1212-sug | CHAT-1212-SUG-01 | なし（このログ） | — |
| origin/work/1212-tsf | CHAT-1212-TSF-06 | assets/title.js・scripts/generate_title_pages.py・scripts/tests/test_ask_data.py・test_title_js.py・test_title_years.py・style.css・style.min.css | title/ の読み・結果の件数の上限（`readingKeys`・`RESULTS_STEP`・`nextPage`）。最近見た選手の候補の行（`recentRows` など）の中身は変えていないが、同じ title.js を変えている。指示文の前提の「saikyo.js・search_match.js に触れる」は今の差には無い（TSF-06 の時点） |
| origin/work/1212-wkp-saikyo | CHAT-1212-WKP-63 | scripts/tests/test_check_ampai.py・test_meibo.py・test_weekly_jobs.py | 触れない |

#### docs/decisions の候補の動きを決めた行（候補・サジェスト・Esc・Enter・↑↓・最近見た選手・お気に入り で検索し、部品の動きに関わる行だけ）

| ファイル | 節の見出し | 決めたこと | 指示文の前提の既決の一覧 |
|---|---|---|---|
| live.md | 2026-12-06（CHAT-1206-LVP-84、#705） | 候補を選ばずに Enter は全文検索のまま（候補が1件でも Enter だけでは選ばない）。在籍者だけを候補に。役ごとに1行で、選ぶと `?player=`・`?staff=` で絞る | 一致 |
| live.md | 2026-12-06（CHAT-1206-LVP-85、#705） | 候補が出ている間は 0件の文を出さない。候補を選んだ後に欄から離れる（キーボードを閉じる）動きは今のまま | 増えた |
| live.md | 2026-12-03（CHAT-1203-LVP-76、#695）・pros.md 2026-12-03（CHAT-1203-PRP-50） | live/ には最近見た選手を入れない（`mj:recent-players:live` は作らない） | 増えた |
| live.md | 2026-12-11（CHAT-1211-LVP-108、#751） | タイトル戦を候補に出し、選んだら絞り込みに足す（log/ の候補と同じ考え方）。タイトル戦を人名より上 | 一致 |
| live.md | 2026-12-11（CHAT-1211-LVP-109・110、#751） | 候補の右端の件数は絞り込みを掛けた後の数（タイトル戦は選んだ後に出る行の数） | 一致 |
| live.md | 2026-12-12（CHAT-1212-LVP-119、#759） | 「戻る」で候補の枠が開いたまま残る件を直す（pageshow で `hideBox()`） | 増えた |
| houou.md | 2026-10-09（CHAT-1008-HOU-03） | 候補は名前・読み・ローマ字で引く。並びは先頭一致 → 部分一致、それぞれ最後に出た期の新しい順。最大10件（HOU-01） | 増えた |
| houou.md | 2026-10-09（CHAT-1009-HOU-04・05） | 支部と入会期は候補にだけ出す。候補の左端に X の画像 | 一致（画像） |
| houou.md | 2026-10-12（CHAT-1012-HOU-30・31） | 最近見た選手は検索欄の下にプルダウンの形で、選手を選んでいない画面では最初から開いて出す（打つと同じ場所が候補に替わる）。履歴が無いときは現タイトルホルダーを1件 | 増えた（league.js の `pinned()`） |
| houou.md | 2026-10-17（CHAT-1017-OUK-01）・2026-10-18（OUK-10・WRC-10）・2026-10-19（WRR-05） | 最近見た選手は大会ごとに分ける。履歴が無いときの1件・候補の右端の文言（「19期 通過」「7期 2位」） | 一致（右端の文言） |
| houou.md | 2026-12-10（CHAT-1210-FCS-03） | 昇降級予測の候補は現役選手に限る | 増えた |
| pros.md | 2026-12-03（CHAT-1203-PRP-49） | 最近見た選手のキーは `mj:recent-players:<ページの slug>` | 増えた |
| pros.md | 2026-12-04（CHAT-1204-PRP-63・64・69） | 比較ページの候補の先頭に最近見た選手・お気に入りを出す動きは残す。「変更」は saikyo/vs にそろえる | 一致 |
| pros.md | 2026-12-05（CHAT-1205-PRP-81）・2026-12-06（PRP-108） | 比較ページの候補の「（東京・34期）」は短い書き方。候補の写真は 32px | 増えた |
| pros.md | 2026-12-11（CHAT-1211-PRP-169・170） | 候補が絞り込みを無視する件（SRV-32 (b)15）は #752 の進み具合を見てから聞く。検索の重さの本当の原因は #752 を見てから | 一致 |
| saikyo.md | 2026-10-23（CHAT-1023-HTH-09） | saikyo/vs の「変更」は Esc・欄の外へ移る・外を押すの3つで元に戻る。検索欄の Tab・Enter・Shift+Tab の操作は残す | 一致 |
| saikyo.md | 2026-10-22（CHAT-1022-HTH-03） | saikyo/vs の候補・行を押したらページを読み直す（`?name=` のリンク。候補が `<a href>` である理由） | 増えた |
| saikyo.md | 2026-10-23（CHAT-1023-SKP-02） | 最近見た選手のキー `mj:recent-players:saikyo`、無いときは最新の最強位の1件 | 増えた |
| title.md | 2026-12-03（CHAT-1203-TRP-01〜03、#236） | title/ の入口に最近見た選手。押すと title/ の中でその名前で検索して写真カードを開く。キー操作は最強戦の最近見た選手にそろえる（矢印・Delete）。選択なしから ↑ で最後から2つ目が選ばれるのは最強戦と同じなのでこのままでよい | 増えた（↑ の件は下の operations.md で置き換わった可能性。表の「↑↓」の列を参照） |
| title.md | 2026-12-11（CHAT-1211-TSF-01・02） | 絞り込み中の最近見た選手は絞り込みに当たる選手だけ。右の年は絞り込みの中の最後の年 | 増えた |
| operations.md | AIC-83 の節（3454 行付近） | 何も選んでいないときの ↑ は一番下の行（live.js・pro.js・ナビと同じ）。ほかの動きは変えない | 増えた |
| operations.md | MWG（3690・3783 行付近） | 変換を確定する Enter で候補を選ばない判定を4か所に足した（iPhone の Safari で「すべて OK」、申告値） | 増えた |
| top.md | 2026-12-08（CHAT-1208-TOP-49・50） | log/ の AI 検索の欄でも候補を出す。投稿のあるプロだけ。選ぶと log/ の投稿者の絞り込み（今の絞り込みを消さずに足す） | 増えた |
| top.md | 2026-12-06（CHAT-1206-TOP-36） | AI 検索のカードの写真 40px と候補の 32px のクラスを分ける | 増えた |
| page-release.md | 2026-12-09（CHAT-1209-LVP-100・103・104） | calendar/ の選手の行: 入力前は ★ → 最近見た選手（5人まで）、候補は印なしの同じ形、10人まで、照合は mjSearch。✕ は無くす（消すのはほかのページで） | 増えた |
| site-review.md | 2026-12-11（CHAT-1211-SRV-33・34・36・37） | #752 の起票と受け持ち、差は系列ごとに直さない、Esc と ↑↓ は #752 で、見立て (a) は確かめの観点。選んだ行の灰色の字を本文の色に。最近見た選手の ✕ は今のまま | 一致 |

前提の既決のうち「houou.md: WRC・WRC-R の候補の右端の文言」は WRC-10・WRR-05 の節で確かめた。違うものは無かった。

### 手順2 今の候補の部品の棚卸し（origin/cloudflare = dd31f34）

- 見つけ方: `git grep` で `role="listbox"`・`role="option"`・`setAttribute('role', 'option')`・`aria-activedescendant`・`aria-autocomplete`・`suggest`、加えて `type="search"`・`isComposing`・`keyCode === 229`。SRV-32 の10か所のほかに見つかったもの: houou/forecast/（league.js の `createSearch` の使い手。未公開）。video_wayhome.js（帰り道・exam・mtsuku・study）と calendar/ は候補の一覧を持たない絞り込み（calendar は「候補と同じ形の行」）なので、表には比べるために入れた
- 読み方: 読むだけのサブエージェント2本（live・league・pro compare・top_ask/nav と、saikyo・title・log・calendar・video）に分け、返ってきたファイル:行を私が `sed -n` で開いて確かめた。**私が開いて確かめていない行には ※ を付けた**
- サブエージェントの読みの訂正: 「log.js の normalize はカタカナを畳まない」は誤り（log.js:28〜30 で畳む）。「title.js・log.js は search_match.js を使わない」は正しい（独自の normalize。title.js:321〜323 はカタカナを畳まない）

#### 表A 部品ごとの作り（キー・閉じ方以外）

| # | ページ | ファイル:行（部品の範囲） | 候補の要素 | データと索引の出どころ | 照合 | 出す条件 | input ごとに作り直すか | 選んだときの動き | 最近見た選手・お気に入り | 受け持ち（最後に変えた Chat-Ref） |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | live/ | assets/live.js:600〜790 | `li[role=option]`（`live_option_<i>`。写真なし、種類・名前・件数） | タイトル戦は絞り込みシートのボタン（live.js:610）。人名は `../pro/search.json` を focus・最初の input で1回（735・741） | mjSearch（名前・読み・ローマ字・旧名） | 打ったときだけ。欄にフォーカスがあるときだけ件数を数えて描く（669） | する（`hideBox()` → `replaceChildren()`、674・648） | タイトル戦は絞り込みに足す、人名は `?player=`・`?staff=` で絞る（ページ内） | 無し（既決 LVP-76） | LVP（CHAT-1212-LVP-119） |
| 2 | pro/ トップ・houou/ouka/jwrc/wrcr の players/・houou/forecast/ | assets/league.js:274〜491（`createSearch`）、使い手 2319〜2322 ※ | `li[role=option]`（`houou_option_<i>`、写真・名前・添え字）。空は `li[aria-disabled]` ※ | `data-search-url`（pro は search.json、大会は `../search.json`）を focus・input で1回（435・436、loadIndex 236〜250） | mjSearch（keys に olds を渡すが、大会の search.json は8列で旧名の列が無い〈houou/ouka/jwrc/wrcr の4本を数えて旧名0件〉） | 空欄: `pinned()` または〈最近見た選手ありかつ欄にフォーカス〉なら最近見た選手（378）。語あり: フォーカスを見ない（384〜392） | する（`list.replaceChildren()`、393） | players/ は同じページで成績を出す、pro/ は個別ページへ移る、forecast は CustomEvent ※ | players/ だけ `mj:recent-players:<大会>`、✕（335〜348、mousedown で preventDefault 340）、Delete で消す（450） | HOU・PRO（CHAT-1208-MWG-02） |
| 3 | pro/compare/ | assets/pro.js:1053〜1361（`initCompare`） | `li[role=option]`（`pro_pick_option_<i>`、写真・名前・添え字）。0件は status の文 ※ | 開いたときに search.json と compare の2本（1339） | mjSearch（`pickCandidates` 417）。反対側の選手を除く。上限 20（341） | focus で出す（1299）。空欄なら最近見た選手（`mj:recent-players:pro`、52）と ★ を先頭（1221）。フォーカスの確かめは無し | する（`replaceChildren.apply`、1223） | 欄に選手を入れて表を描く、`replaceState` ※ | 読むだけ（✕ 無し） | PRP（CHAT-1208-MWG-02） |
| 4 | ナビの AI 検索（全ページ） | assets/top_ask.js:498〜662、欄は assets/nav.js:320〜345 | `li[role=option]`（`mj_nav_ask_option_<i>`、写真か頭文字・名前・添え字） | `/pro/search.json`（35）を focus・input で1回（619）。log/ の欄は `/log/search.json` の投稿者で絞る ※ | mjSearch（search_match.js を動的に読む ※）。上限 10（106） | 打ったときだけ。欄にフォーカスがあるときだけ描く（590） | する（`replaceChildren`、600） | 個別ページへ移る（log/ の欄は投稿者の絞り込みへ移る ※） | 無し | AIC・TOP（CHAT-1208-TOP-50。nav.js は CHAT-1209-TOP-58） |
| 5 | saikyo/players/ | assets/saikyo.js:784〜1216 | `li[role=option]`（`houou_option_<i>`、league.js と同じ形の写し）。空は `li[aria-disabled]` ※ | ページに焼いた JSON `#saikyo_players_data`（読み込み時、801 ※） | 独自（`normalize` 56・`playerKey` 766 でカタカナを畳む）。名前・読み・ローマ字・逆順（806）。旧名は引かない（最近見た選手の読み替えだけ ※） | 空欄で focus なら最近見た選手（1156）。`pinned()` か欄にフォーカスで最近見た選手（957） | する（`replaceChildren`、968。input → render は同期 1155） | 同じページで成績を出し `?name=` ※ | `mj:recent-players:saikyo`、✕（mousedown で preventDefault 934）、Delete | SRV（CHAT-1211-SRV-37。もとは HTH・SKP） |
| 6 | saikyo/vs/ | assets/saikyo.js:330〜759 | `ol.mj-saikyo-n-suggest` の `li > a.mj-saikyo-n-row`（`href=?name=A,B`）。role・aria-expanded 無し | 焼いた JSON `#saikyo_vs_data` ※ | 独自（vsKeys: 名前・読み・ローマ字・逆順 ※）。右は左の同卓者だけ ※。上限 8 ※ | focus で出す ※。片方に選手がいれば同卓者 | する（`replaceChildren` 588）。input の 120ms 後（704） | リンクでページを読み直す（既決 HTH-03） | 無し | SRV（CHAT-1211-SRV-37） |
| 7 | title/ の最近見た選手 | assets/title.js:500〜810 | `li[role=option]`（`title_recent_<i>`、`ul.mj-houou-suggest.mj-title-recent`） | `/title/search.json`（focus で読む 742） | 最近見た選手は照合しない（空欄のときだけ出す 605）。検索欄は独自 normalize（321。カタカナを畳まない） | 空欄かつデータあり（605）。打つと隠す（749） | する ※（`replaceChildren` 610 ※） | 欄に名前を入れて絞り、写真カードを開く ※ | `mj:recent-players:title`、✕（mousedown で preventDefault 582）、Delete | TRP・TSF（CHAT-1212-TSF-02） |
| 8 | log/ | assets/log.js:495〜595 | `ul.mj-log-suggest` の `li > button.mj-log-suggest-item`。role 無し | `search.json` を最初の focus で ※（581） | 独自 normalize（27〜30、カタカナを畳む）。種類ごとに3件（22） | 打ったとき（506）。input の 200ms 後（342） | する（`replaceChildren` 505 ※） | 絞り込みのタグに足して欄を空にする（513） | 無し | SRV（CHAT-1211-SRV-37。もとは LGN） |
| 9 | calendar/ | assets/calendar.js:223〜361 | `div.mj-houou-menu` の `button`（行を押すと選手のシート）。role 無し | `../pro/search.json` を focus・input・★/最近見た選手があれば開いたときに ※ | mjSearch（116） | 空欄で ★・最近見た選手が無ければ出さない（306） | する（`replaceChildren` 299。同期 326） | 選手のシートを開く | ★（`mj:favorites`）・`mj:recent-players:pro` を読むだけ。✕ 無し（既決 LVP-104） | LVP（CHAT-1209-LVP-104） |
| 10 | 帰り道・exam・mtsuku・study | video_wayhome.js ※ | 候補なし（カードの hidden を切り替える絞り込み） | — | mjSearch の normalize ※ | — | — | — | 無し | 動画の一覧（比べるためだけに載せた） |

#### 表B 部品ごとのキー・閉じ方・変換中・aria など

| # | 閉じ方 | 変換中の扱い | ↑↓ | Enter（選んでいる／選んでいない／1件） | Esc（変換を取り消す Esc を含む） | Tab | pageshow の読み直し | 消すボタンを押す間に欄を離れない手当 | aria | CSS のクラス | テスト |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 live/ | blur の 150ms 後（768） | 全キーで `isComposing`・229 を除く（747） | 回る、選んでいないときの ↑ は最後（753） | 選ぶ／閉じるだけ（全文検索のまま、764）／選ばない（既決 LVP-84） | 候補が開いていれば候補だけ閉じる（754）。閉じていれば document の Esc で欄を空にして blur（541〜556）。**document の Esc に変換中の除外が無い**（候補が開いていても欄の keydown は変換中に return するだけで、document の Esc が走る） | 何もしない | あり（776、persisted で枠を閉じる） | 無し（clearButton は click で close、771） | combobox（HTML）・expanded・activedescendant（715） | `.mj-houou-suggest.mj-live-suggest`・`.mj-log-suggest-kind`・`-count` | live.test.js・live_status.test.js ※ |
| 2 league.js | blur の 150ms 後、`pinned()` なら最近見た選手に戻す（465〜473） | Enter だけ（453） | 回る、↑ は `upFrom`（258〜261） | 選ぶ／何もしない／**選ぶ**（460） | `pinned()` でなければ候補を閉じる（446）。変換中の除外なし | 何もしない | **無し**（grep で確かめた） | **無し**（clear は click だけ、474） | combobox（HTML）・expanded（293）・activedescendant | `.mj-houou-suggest`・`-item`・`-photo`・`.mj-houou-recent-*` | ime_enter.test.js・test_houou_pages.py・test_league_candidates.py ※ |
| 3 pro/compare | `focusout` で移った先がカードか一覧の外なら戻す（1312） | Enter だけ（1324） | 回る（1319） | 選ぶ／何もしない／**選ぶ**（1329） | 候補を閉じ、「変更」の途中なら元の選手に戻す（1333）。変換中の除外なし | 何もしない | 無し（pro.js の pageshow は表の部分だけ ※） | あり（clear の mousedown、1304） | combobox（JS で付ける 1057）・expanded（1243）・activedescendant | `.mj-houou-suggest`・`.mj-saikyo-n-vs-input` | test_pro_compare.py・ime_enter.test.js ※ |
| 4 ナビの AI 検索 | blur の 150ms 後、フォーカスが欄に無ければ（647） | 全キーで除く（624） | 回る（`nextActive` ※） | 選ぶ／AI に送る（644）／選ばない | 候補だけ閉じる（633）。候補が閉じていればパネルの Esc で欄ごと閉じる。**変換中の除外あり**（nav.js:365） | 何もしない | 無し | 欄の消すボタンは無い | combobox（nav.js:331）・expanded・activedescendant | `.mj-houou-suggest` | test_top_page.py ※（ime_enter.test.js に入っていない ※） |
| 5 saikyo/players | blur の 150ms 後（1193） | Enter だけ（1181） | 回る、`upFrom` | 選ぶ／何もしない／**選ぶ**（1185 ※） | `pinned()` でなければ候補だけ閉じる（1174）。変換中の除外なし | 何もしない | **あり**（1162、persisted かつ pinned で最近見た選手を出し直す。SRV-37 で入った） | 無し ※（✕ の手当はある） | combobox（HTML）・expanded・activedescendant | league.js と同じ | ime_enter.test.js・test_saikyo_vs.py ※ |
| 6 saikyo/vs | 欄の blur・一覧の focusout（690）から `setTimeout 0` で外へ出たか見る（680）。外を押す document の pointerdown ※（663） | Enter だけ（738） | 無し | 候補が見えていれば先頭の `<a>` を押す（742）／同じ／同じ | 「変更」を戻す（734）。加えて document の Esc（`bindFilterKeys` 136〜145、片方の欄だけ 754）で欄を空にする。変換中の除外なし | 先頭の `<a>` へ移す（751）。Shift+Tab で欄へ戻る ※（既決 HTH-09） | 無し | あり（clear の pointerdown、716） | aria-controls だけ（role・expanded・activedescendant 無し ※） | `.mj-saikyo-n-suggest`・`.mj-saikyo-n-row` | test_saikyo_vs.py・ime_enter.test.js ※ |
| 7 title/ | blur したらすぐ `showRecent()`（754） | **無し** | 回る、`upFrom`（title.js:132〜135。最強戦と同じ式） | 選ぶ／何もしない ※／**選ぶ** ※（778〜） | document の Esc で欄を空にして blur（796〜808）。変換中の除外なし | 何もしない | 最近見た選手は読み直さない（1134 は ★ の絞り込みのときだけ ※） | 無し ※（✕ の手当はある 582） | combobox（HTML）・expanded ※・activedescendant ※ | `.mj-houou-suggest.mj-title-recent` | test_title_js.py・test_title_years.py ※ |
| 8 log/ | 閉じない（空にすると隠れる） | 無し | 無し | 無し（keydown なし ※） | 無し | ブラウザの既定 | 無し | 無し ※ | 無し（ul の aria-label だけ ※） | `.mj-log-suggest`・`-item`・`-kind`・`-count` | log.test.js・test_log_pages.py ※ |
| 9 calendar/ | 閉じない | 無し | 無し | 無し | 無し | ブラウザの既定 | あり（351） | 無し ※ | 行の button に aria-haspopup ※ | `.mj-houou-menu`・`.mj-cal-*` ※ | calendar.test.js・test_calendar_page.py ※ |
| 10 video_wayhome | — | 無し ※ | — | — | 欄を空にして blur ※ | — | 無し ※ | — | — | — | test_video_search.py ※ |

- 写した部品の関数（同じ式が別のファイルにある）: `upFrom` が league.js:258・saikyo.js:30・title.js:132 の3か所。`normalize` が search_match.js・saikyo.js:56・title.js:321・log.js:28 の4か所（カタカナを畳むのは search_match・saikyo の `playerKey`・log の3つ、title は畳まない）。最近見た選手の時計の SVG が saikyo.js・title.js・calendar.js の3か所 ※
- CSS: `.mj-houou-suggest` は style.css:3801 と 6079（SRV-36 で枠と影が戻った）、`.mj-saikyo-n-suggest` は 2214、`.mj-log-suggest` は 7461。候補の部品のクラスに `houou` が付いたまま全ページで使われている（#614）

#### SRV-32 の (b) の13・24〜33 の今

| # | SRV-32 の中身 | 今 | 根拠 |
|---|---|---|---|
| 13 | houou 系 players/ の search.json に旧名の列が無い | 残る | houou・ouka・jwrc・wrcr の search.json は8列、旧名0件（pro/search.json は1,098人中21人に旧名）。league.js は olds を keys に渡す（244）ので、データに列を足せば引ける |
| 24 | live.js・league.js で、変換中に押すと確定の input で li が作り直される（見立て a） | 残る | live.js:674・648、league.js:393。どちらも input ごとに `replaceChildren` |
| 25 | ナビの AI 検索も作り直す | 残る | top_ask.js:600 |
| 26 | saikyo/players も作り直す | 残る | saikyo.js:968（input → render は同期 1155） |
| 27 | title/ の最近見た選手は blur ですぐ作り直す | 残る | title.js:754 |
| 28 | pro/compare・saikyo/vs・log/・calendar は閉じ方が別。pro/compare は作り直す | 残る（形は同じ） | pro.js:1223・1312、saikyo.js:680・690、log.js・calendar.js に blur の処理なし |
| 29 | league.js に欄にフォーカスがあるときだけ出す手当が無い | 形が変わった（一部ある） | 空欄の最近見た選手の分岐だけ `document.activeElement === input` を見る（378、2026-10-12 から）。語のある分岐（384〜392）は見ない。SRV-32 の読みは空欄の分岐を見落としていた |
| 30 | 変換を取り消す Esc で欄が空になる・閉じる（nav.js だけ除外） | 残る。top_ask の候補も除外する（624 の早期 return のあとパネルの Esc も除外） | live.js:552（document の Esc）・title.js:804・league.js:446・pro.js:1333・saikyo.js:1174・saikyo.js:139（vs の document の Esc） |
| 31 | 消すボタンを押す間に欄を離れない手当が live・title・league・log・calendar に無い | 残る | 手当があるのは pro.js:1304（mousedown）と saikyo.js:716（pointerdown）だけ（`clear*.addEventListener('mousedown'|'pointerdown'` の grep） |
| 32 | league.js・saikyo.js の最近見た選手に pageshow の読み直しが無い | saikyo/players は直った（SRV-37 の 07aadf0913、saikyo.js:1162）。league.js は残る | grep で league.js に pageshow なし |
| 33 | Esc の結果・1件の Enter・Tab・★の読み直し・0件の文が欄によって違う | 残る | 表B の Esc・Enter・Tab の列 |

#### 打つたびの重さ（今の基準）

- 測り方: SRV-32 の `## 経過`「②」と同じ条件にそろえた。本番（https://ryoei.pro）、ヘッドレス Chromium（このセッションの Playwright）、390×844・hasTouch・isMobile、UA に `mj-internal`、読み込みが落ち着いてから欄にフォーカスし 1.5秒待ってから CPU を 6倍遅く（CDP `Emulation.setCPUThrottlingRate`）、1文字ずつ 400ms おき、その 400ms の間に始まった `long-animation-frame`（描画を含む）のうち 50ms 超の一番長いもの。0 は 50ms 超が無かったこと。漢字・かなは `keyboard.insertText`（IME の変換は起こせない。かなは変換を確定した文字を1字ずつ入れたのと同じ）、数字は `keyboard.press`。各1回だけ測った（ばらつきは測っていない）
- 「なつめ」は SRV-32 の「かな」に当たる語として選んだ（SRV-32 は語を書いていない）。値は1字ごと
- 「候補」はそのときの `[role="option"]` の数（saikyo/vs・log/・calendar は role が無いので 0 と出る。空の行〈aria-disabled〉も数える）

| ページ | 「佐」 | 「2」 | 「な」「つ」「め」 | SRV-32 の値 |
|---|---|---|---|---|
| live/ | 336ms | 102ms | 80 / 0 / 0ms | 「佐」476ms・「2」1,421ms・かな約55ms（#755 の LVP-115 の直しで「2」が下がった） |
| pro/ | 211ms | 174ms | 231 / 90 / 111ms | 233〜274ms |
| houou/players/ | 59ms | 0 | 0 / 0 / 0 | 50ms 超なし |
| ouka/players/ | 0 | 0 | 0 / 0 / 0 | 測っていない |
| pro/compare/ | 149ms | 0 | 107 / 0 / 0 | 測っていない |
| saikyo/players/ | 50ms | 0 | 0 / 0 / 0 | 測っていない |
| saikyo/vs/ | 0 | 0 | 0 / 0 / 0 | 測っていない |
| title/ | 57ms | 0 | 0 / 0 / 0 | 「2」770ms・432ms（TSF の直しの後） |
| log/ | 106ms | 192ms | 198 / 52 / 0 | 297ms |
| calendar/ | 60ms | 0 | 0 / 0 / 0 | 測っていない |
| ナビの AI 検索（pro/ で開く） | 143ms | 0 | 125 / 291 / 176ms | 測っていない |
| ナビの AI 検索（log/ で開く） | 51ms | 51ms | 0 / 0 / 0 | 測っていない |

- 読み: 候補の部品そのものより、同じ input で走るページの描き直し（live/ の表、pro/ の1,098行、log/ の店）が重い。ナビの AI 検索（pro/ で開く）の「なつめ」が 125〜291ms なのは、pro/ の表の描き直しではなく（欄はナビの中で pro/ の表の欄ではない）、候補の描き直しと写真の読み込みの可能性がある（内訳は測っていない）。初めの1字（「佐」「な」）が重いのは索引の読み込みと重なるため（live/・pro/compare/）と見られるが、内訳は測っていない
- 最初の試しでナビの AI 検索を `/` で開けなかった（`[aria-controls="mj_nav_ask_panel"]` はパネルを作るまで付かない）。`#mj_nav_ask` を押して開く形に直して pro/ と log/ で測った
- 計測のスクリプト（scratchpad はセッションとともに消え、`scripts/` へのコミットはこの指示の範囲〈ログと docs/decisions だけ〉の外なので、ログに写す。後の指示で同じ測り方をするときはこれを使う）:

```js
// 打つたびの重さ: 本番・390x844・hasTouch・CPU 6倍・1文字ずつ400msおき・50ms超の long-animation-frame
const { chromium } = require('playwright')
const BASE = 'https://ryoei.pro'
const UA = 'Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 mj-internal'
const PAGES = [
	['live/', '#live_filter'], ['pro/', '#houou_search'], ['houou/players/', '#houou_search'], ['ouka/players/', '#houou_search'],
	['pro/compare/', '#pro_vs_a_input'], ['saikyo/players/', '#houou_search'], ['saikyo/vs/', '#saikyo_vs_left_input'],
	['title/', '#title_filter'], ['log/', '#log_search'], ['calendar/', '#cal_players_q'], ['pro/', 'NAV_ASK'], ['log/', 'NAV_ASK'],
]
const WORDS = [['佐'], ['2'], ['な', 'つ', 'め']]

async function run(browser, path, sel, word) {
	const ctx = await browser.newContext({ viewport: { width: 390, height: 844 }, hasTouch: true, isMobile: true, userAgent: UA, deviceScaleFactor: 1 })
	const page = await ctx.newPage()
	await page.addInitScript(() => {
		window.__loaf = []
		new PerformanceObserver(l => { for (const e of l.getEntries()) { window.__loaf.push([e.startTime, e.duration]) } }).observe({ type: 'long-animation-frame', buffered: true })
	})
	await page.goto(BASE + '/' + path, { waitUntil: 'networkidle', timeout: 60000 })
	const cdp = await ctx.newCDPSession(page)
	let target = sel
	if (sel === 'NAV_ASK') {
		await page.click('#mj_nav_ask')
		await page.waitForSelector('#mj_nav_ask_panel input.mj-houou-ask-input', { state: 'visible' })
		await page.waitForTimeout(1500)
		target = '#mj_nav_ask_panel input.mj-houou-ask-input'
	}
	const ok = await page.evaluate(s => { const el = document.querySelector(s); if (!el) { return false } el.focus(); return document.activeElement === el }, target)
	if (!ok) { await ctx.close(); return { err: 'no input' } }
	await page.waitForTimeout(1500)
	await cdp.send('Emulation.setCPUThrottlingRate', { rate: 6 })
	const res = []
	for (const ch of word) {
		const t0 = await page.evaluate(() => performance.now())
		if (/[0-9a-z]/.test(ch)) { await page.keyboard.press(ch) } else { await page.keyboard.insertText(ch) }
		await page.waitForTimeout(400)
		const t1 = await page.evaluate(() => performance.now())
		const long = await page.evaluate(([a, b]) => window.__loaf.filter(x => x[0] >= a - 5 && x[0] < b && x[1] > 50).map(x => Math.round(x[1])), [t0, t1])
		res.push(long.length ? Math.max(...long) : 0)
	}
	const sugg = await page.evaluate(() => document.querySelectorAll('[role="option"]:not([hidden])').length)
	await ctx.close()
	return { res, sugg }
}

;(async () => {
	const browser = await chromium.launch()
	for (const [path, sel] of PAGES) {
		const row = []
		for (const w of WORDS) {
			const r = await run(browser, path, sel, w)
			row.push(r.err ? r.err : `${w.join('')}:${r.res.join('/')}ms(候補${r.sugg})`)
		}
		console.log('/' + path + '\t' + sel + '\t' + row.join('\t'))
	}
	await browser.close()
})()
```


### 書き終えての確かめ

- 変えたファイルはこのログと docs/decisions/site-review.md だけ（止まる条件の「ログと docs/decisions のほか」は出ていない）。コードは変えていない
- `## 指示` 欄は push 前に着手時のコミットの版と比べて変わっていないことを確かめた
- cloudflare の取り込み: push 直前の fetch で origin/cloudflare が進んでいた（CHAT-1212-SRV-42 のログと決定）。`git merge origin/cloudflare` で docs/decisions/site-review.md が衝突（両方の末尾への追記）。両方を残し、日付の同じ節を SRV-42 → SUG-01 の順にした。SRV-42 の中身が #752 と重なるので `## 報告` の判断12 に足した
- cloudflare へ入れた: 再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真、差が docs/logs と docs/decisions だけなのを確かめて `git push origin work/1212-sug:cloudflare`（`2af1876ef6..333c85088a`）。この行は追いの push で入れる
- #752 に判断待ちのコメント: https://github.com/retroeater/mj/issues/752#issuecomment-7653166677


## 報告

- 状態: 判断待ち / 続き: CHAT-1212-SUG-02
- ブランチ: work/1212-sug
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1212-SUG-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1212-sug
- 確認用URL: なし
- マージ: ログと決定のみ（333c85088a。調べだけの指示。ログと docs/decisions/site-review.md を cloudflare へ入れた。最終ログは追いの push）
- issue: #752（着手中と判断待ちのコメント。本文・状態・ラベルは変えていない）。関係: #415・#614・#708（open。止まる条件には当たらないと判断。`## 経過`「同じ論点の issue」）
- 判断が必要なこと:
  - 0. 棚卸しの要点（詳細は `## 経過` の表A・表B・(b) の今・重さの表）
    - 候補の部品は9か所（live.js／league.js〈pro/ トップ・houou/ouka/jwrc/wrcr の players/・houou/forecast/〉／pro.js の compare／top_ask.js〈ナビ〉／saikyo.js の players と vs／title.js の最近見た選手／log.js／calendar.js）。#752 の本文に無い使い手は houou/forecast/（league.js の写しではなく同じ関数を使う。work/1212-fcs-pub が公開の作業中）
    - 形は3つに分かれる: (i) `li[role=option]` の listbox（live・league・compare・ナビ・saikyo/players・title の6か所）、(ii) `<a href>` の並び（saikyo/vs）、(iii) `<button>` の並び（log/・calendar/）。(ii)(iii) は role も ↑↓ も無い
    - league.js と saikyo.js の players はほぼ同じ作りの別の実装（`upFrom`・最近見た選手・✕・Delete・`pinned()`）。照合は saikyo.js・title.js・log.js が独自の normalize を持つ（title.js はカタカナを畳まない）
    - SRV-32 の (b) のうち、直ったのは 32 の saikyo/players だけ（SRV-37）。29 は「空欄の最近見た選手の分岐にだけ手当がある」が正しい形だった。ほかは残る
    - 打つたびの重さは、候補の部品より同じ input で走るページの描き直し（live/ の表・pro/ の1,098行・log/ の店）が大きい。live/ の「2」は 1,421ms → 102ms（LVP-115）
  - 1. 共通の部品の形（推奨を先に書く）
    - 置き場所: 案A `assets/suggest.js`（推奨。search_match.js と同じく `globalThis.mjSuggest` と `module.exports` の2つの出口にし、node のテスト〈`scripts/tests/js/suggest.test.js`。check-assets の `node --test scripts/tests/js/*.test.js` で回る〉で動きを確かめられる形）／案B 各ページの JS に残し、共通の関数だけ search_match.js に足す（写しの差は減らない）
    - ページが差すもの: ①候補を返す関数（語 → 行の配列。照合と索引の読み込みはページ側。Promise も受ける）②空欄のときの行（最近見た選手・★・既定の1件。無ければ空欄では出さない）③行の中身を描く関数（写真・名前・添え字・件数）④選んだときの動き（移る・絞る・欄に入れる）⑤消す（✕・Delete）を許すときの関数⑥設定: 上限の件数、1件のときの Enter で選ぶか、選んでいない画面で最初から開いておくか（houou の `pinned`）、0件の文を出すか
    - 部品の中に固定するもの: ↑↓（回る・選んでいないときの ↑ は最後）、Enter（選んでいるときだけ選ぶ）、Esc（下の判断2）、Tab（閉じてブラウザの既定のまま移る）、変換中（全キーで `isComposing`・`keyCode 229` を除き、document の Esc にも同じ除外を掛ける）、閉じ方（下の判断6）、欄にフォーカスがあるときだけ描く、pageshow（persisted で枠を閉じ、空欄の行を読み直す）、消すボタンと行の mousedown（pointerdown）の preventDefault、aria
    - WAI-ARIA の combobox: 寄せる（推奨）。今の listbox の6か所はほぼ ARIA 1.2 の「リストの自動補完」の形（入力に `role=combobox`・`aria-expanded`・`aria-controls`・`aria-activedescendant`、一覧に `listbox`・`option`・`aria-selected`）なので、部品が付ける。(ii)(iii) を移すかは判断5
    - 見立て (a)（変換中に押すと確定の input で行が作り直され、押した先が消える）の避け方: 案A 行を指で押し始めて（pointerdown）から click までは描き直しを持ち越し、押し終えてから1回描く（推奨。押した行は必ず残る）＋同じ候補が並ぶときは `li` を使い回す（キーで突き合わせ、変わった行だけ替える）／案B `compositionend` まで描き直しを待つ（変換中にかなで候補を出すという今の動き〈LVP-84 の「なつめ」〉が変わる）。どちらも iPhone の実機でしか確かめられない（見立て (a) は確かめの観点）
    - CSS のクラス: 移す段では今の `.mj-houou-suggest*` を使い続け、名前を大会に依らない名前（例 `.mj-suggest*`）にするかは #614 と一緒に決める（下の判断7）
  - 2. Esc（SRV-32 の判断9 と同じ件、SRV-34 の決定で #752 で扱う）
    - 今: 候補だけ閉じる（live・ナビ）／`pinned` でなければ閉じる（league・saikyo/players）／欄を空にして blur（title・live の候補が閉じているとき・saikyo/vs の片方の欄）／「変更」を元に戻す（pro/compare・saikyo/vs）／何もしない（log・calendar）
    - 案A（推奨）: 1回目の Esc は候補だけ閉じる。候補が閉じているときの Esc はページの既定（live・title は欄を空にして blur、pro/compare・saikyo/vs は「変更」を戻す）。理由: 候補を閉じたいだけの人が語を失わない。ARIA の combobox の形と同じ
    - 案B: Esc 1回で今の各ページの動き（候補も欄も同時に）
    - 既決との食い違い: 案A は saikyo.md「2026-10-23（CHAT-1023-HTH-09）」の「変更は Esc で元に戻る」と pros.md「2026-12-04（CHAT-1204-PRP-69）」の「saikyo/vs にそろえる」を「候補が開いていれば1回目は候補を閉じ、2回目で戻る」に置き換える
    - 変換を取り消す Esc は、どの案でも何もしない（nav.js:365 の形を全部に。既決なし）
  - 3. 1件のときの Enter
    - 今: 選ぶ（league・saikyo/players・pro/compare・title）／選ばない（live〈既決 LVP-84〉・ナビ〈Enter は AI に送る〉）
    - 案A（推奨）: 部品の設定にし、欄が「選手を選ぶだけ」のページ（houou 系 players/・pro/ トップ・saikyo/players・pro/compare・title の最近見た選手）は選ぶ、Enter に別の意味があるページ（live の全文検索・ナビの AI への送信）は選ばない。理由: 両方の既決（LVP-84 と、league 系の1件の Enter）をそのまま残せる
    - 案B: 全部で選ばない（LVP-84 に合わせる。live.md「2026-12-06（CHAT-1206-LVP-84、#705）」は変えず、league 系の動きが変わる）
    - 案C: 全部で選ぶ（live.md「2026-12-06（CHAT-1206-LVP-84、#705）」の「候補が1件でも Enter だけでは選ばない」を置き換える）
  - 4. Tab
    - 今: どの listbox も何もしない（ブラウザの既定で次へ移り、blur で閉じる）。saikyo/vs だけ Tab で候補の先頭の `<a>` へ、Shift+Tab で欄へ戻る（既決 HTH-09）
    - 案A（推奨）: Tab は候補を閉じて次の要素へ（ARIA の形。↑↓ で選ぶ）。saikyo/vs も移すときに同じにする。置き換える既決: saikyo.md「2026-10-23（CHAT-1023-HTH-09）」の「検索欄の Tab・Enter・Shift+Tab の操作は残す」
    - 案B: saikyo/vs は Tab の操作を残し、部品の外にする（判断5 の案B と組む）
  - 5. 部品に入れる範囲
    - 案A（推奨）: listbox の6か所を部品に移す。saikyo/vs は部品に移し、行を `li[role=option]` にして選んだら `location.assign(?name=)` で今と同じく読み直す（HTH-03 の「ページを読み直す」は保てる）。log/ と calendar/ は移さない（log/ は候補を押すと絞り込みのタグに足して欄に戻る「チップの候補」、calendar は行がシートを開くボタンで、候補の一覧とは別の部品。差は (b)31 の消すボタンの手当だけ足す）
    - 案B: listbox の6か所だけ。saikyo/vs・log・calendar は今のまま
    - 案C: 9か所すべて（log/ の `<button>` と calendar の行も option にする。log/ の候補の ↑↓ が使えるようになるが、TOP-49・50 の log/ の決めた動きの確かめが要る）
  - 6. 閉じ方
    - 今: blur の 150ms 後（live・league・ナビ・saikyo/players）／blur ですぐ（title）／focusout で移った先を見る（pro/compare）／setTimeout 0 と document の pointerdown（saikyo/vs。#708 のタイマーの件）／閉じない（log・calendar）
    - 案A（推奨）: 欄と一覧の `focusout` で移った先（`relatedTarget`）が欄・一覧の中でなければ閉じる。行と消すボタンは mousedown（pointerdown）で preventDefault してフォーカスを欄に残す（今も league・compare・ナビ・title・saikyo/players の行はそうしている）。理由: 150ms の待ちが無くなり、#708 のような待ちと次の入力の競り合いが起きない
    - 案B: blur の 150ms 後に、フォーカスが欄に無ければ閉じる（ナビの形）。今の多くと同じで変わりが小さい
    - 既決との食い違い: 無し（saikyo/vs の「欄の外へ移る・外を押すで戻る」は案A でも保てる）
  - 7. 名前（#614 との重なり）
    - 案A（推奨）: 部品の JS・関数・id の名前は新しく大会に依らない名前（`mjSuggest`・`*_suggest`）にし、CSS のクラス `.mj-houou-suggest*` と localStorage のキーは変えない。CSS の改名は #614 で全部まとめて行う（部品が先にできれば、#614 の改名は1か所の差し替えで済む）
    - 案B: 部品を作るときに CSS の改名もする（#614 の一部を先に行う。style.css・7つの生成スクリプト・テストの文字列の検査に触れる）
  - 8. 照合と (b)13（旧名）
    - 照合は部品に入れずページが差す（推奨。SRV-33 の「検索の中身の直しは各受け持ち」と合わせる）。ただし (b)13（houou 系の search.json に旧名の列が無い）は SRV-33 の決定で #752 の中で消すので、houou 系を移す段で `generate_houou_pages.py` の search.json に旧名の列を足す（league.js は既に `olds` を引く）。saikyo.js・title.js の独自の normalize を mjSearch に寄せるかは、それぞれ SRV（最強戦）・TRP の検索の中身なので、移す段では寄せない（案A。推奨）／移す段で mjSearch に寄せる（案B。title/ はカタカナで引けるようになる）
  - 9. 移す順と指示の分け方（1本3項目まで。各段の受け持ちの系列・重なるブランチ）
    - SUG-02（段1）: ①`assets/suggest.js` と node のテスト（キー・閉じ方・変換中・aria・pageshow・押している間の描き直しの持ち越し）②league.js（pro/ トップ・houou 系 players/・houou/forecast/）を移す ③saikyo/players を移す（league.js の写しなので一緒に消す）。理由: 写しが一番多い2つを先に消せる。重なる: work/1212-fcs-pub（houou/forecast/ の公開。league.js そのものは変えていないので、FCS-14 のマージを待つかを指示文で決める）。受け持ち: HOU・PRO・SRV（最強戦）へ伝言
    - SUG-03（段2）: ①houou 系の search.json に旧名の列（(b)13。`generate_houou_pages.py`、全4大会の再生成）②pro/compare を移す ③ナビの AI 検索（top_ask.js）を移す。重なる: work/1204-prp-nenpyo（pro.js。2026-12-04 から止まっている。候補の部分の差は無い）、work/1212-fcs-pub（generate_houou_pages.py）。受け持ち: PRP・AIC/TOP
    - SUG-04（段3）: ①live.js を移す（タイトル戦の行・件数・0件の文〈LVP-85〉・pageshow〈LVP-119〉を残す）②title.js の最近見た選手を移す。重なる: work/1212-tsf（title.js。TSF のマージを待ってから）。受け持ち: LVP・TRP/TSF。live/ を後にする理由: 直前まで LVP が直していて既決が一番多く、段1・2で部品が固まってから移す方が往復が少ない
    - SUG-05（段4）: ①saikyo/vs（判断4・5 次第。#708 はここで消える）②log/・calendar の消すボタンの手当（判断5 の案A のとき）③写さないための検査（判断10）
    - 各段のマージ前の確かめ: (1) node のテスト（`scripts/tests/js/suggest.test.js` と既存の ime_enter.test.js・live.test.js・live_status.test.js などを部品の形に合わせる）と `python3 -m unittest discover -s scripts/tests`、(2) ヘッドレス Chromium で 390×844・hasTouch: ひらがな（「なつめ」「さとう」）・変換中（`compositionstart`・`isComposing` の Enter と Esc を模したイベント。実際の IME は起こせない）・指（`page.tap` で候補の行と ✕）・絞り込みとの組み合わせ（live/・pro/ の絞り込みを掛けて候補を選ぶ）・「戻る」（bfcache で最近見た選手が新しくなっているか）、(3) 重さ: `## 経過` のスクリプトで移す前（この表）と後を同じ条件で比べる（候補の部品の分は下がるか同じのはず。上がったら止まる）、(4) 新しい文脈のサブエージェントの差分のレビュー
    - 平野さんに iPhone で見てもらうページと操作（各段のプレビュー）: ①そのページで、かなを打ち変換しないまま候補の行を指で押す（見立て (a)。1回で選べるか）②確定してから押す ③候補を出したまま ✕（消すボタン）を押す（欄から離れず空になるか）④最近見た選手の ✕ を押す ⑤候補を選んで移った先から「戻る」（最近見た選手が新しいか・候補の枠が開いたままでないか）⑥変換中に「完了」・キーボードを閉じる（候補が残らないか）。段1は houou/players/ と saikyo/players/ と pro/、段2は pro/compare とナビ（pro/ で開く）、段3は live/ と title/、段4は saikyo/vs
  - 10. 写さないための検査
    - 案A（推奨）: `scripts/tests/` に、`assets/*.js` のうち `assets/suggest.js` 以外に `setAttribute('role', 'option')`・`aria-activedescendant` が書かれていたら落ちるテストを置く。移す途中は「まだ移していないファイル」の許可リストを持ち、段ごとに減らす（段1で入れれば、段2以降で新しく写すのも止まる）
    - 案B: 全部を移し終えた段4で入れる
    - 案C: 入れない（docs/notes/self-review.md の観点に書くだけ）
  - 11. 続きの指示の本数: この指示は #752 の最初の指示（SRV-33 で起票された issue の1本目）。数えると前の指示は無く、知らせは要らない
  - 12. CHAT-1212-SRV-42（「戻る」で autocomplete="off" の欄が空になる件の調べ。この指示の最後の cloudflare の取り込みで見つけた）との重なり
    - SRV-42 は直すページに、候補の部品を使う欄（league.js の houou 系の個人成績・pro/ トップ・saikyo/players・ナビの「AI に質問」）を含め、直し方を「pageshow〈persisted〉で setTimeout 0 に回し、表示の元の値を欄へ戻す」としている（SRV-42 の判断1・2）。saikyo/players の pageshow が WebKit の欄の空けより先に `pinned()` を見る件（SRV-42 の判断3）も、部品の pageshow と同じ所
    - 案A（推奨）: SRV-42 の判断2 の案C を採る。候補の部品を使う欄は、部品の pageshow（persisted で setTimeout 0 に回し、ページが差す「欄に戻す値」を入れてから空欄の行を読み直す）で SUG-02・SUG-03 の中で直し、絞り込みの欄（title/・log/・動画の一覧・calendar/）は SRV が直す。理由: league.js・saikyo.js・top_ask.js の pageshow を SRV と SUG が同じ時期に別々に書くと、移す段で書き直しになる
    - 案B: SRV が先に全部を直し、SUG は移すときにその形を部品へ写す（SRV-42 の判断2 の案A。部品の段が SRV の直しのマージを待つ）
- 未確認の項目:
  - 見立て (a) は確かめていない（ヘッドレスでは実際の IME と指の操作が起こせない。SRV-34 の決定で確かめの観点にとどめた）。各段のプレビューで平野さんが iPhone で判断9 の①②を見れば確かめられる
  - 重さは各1回の計測で、ばらつきは測っていない。WebKit・実機は測っていない。初めの1字が重い内訳（索引の読み込みか描き直しか）、ナビの AI 検索（pro/ で開く）の「なつめ」が 125〜291ms の内訳は測っていない。段1の指示で、移す前に同じスクリプトを3回回して幅を取れば確かめられる
  - 表A・表B のうち ※ の付いた行（サブエージェントの読みで、私が開いていないもの）
  - 指示文の前提の「work/1212-tsf は saikyo.js・search_match.js に触れる」: 今の差（TSF-06 の時点）には無かった。前の版で触れていたかは見ていない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj eaa5eff5）: https://github.com/retroeater/mj-logs/tree/main/guide/eaa5eff5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eaa5eff5.md

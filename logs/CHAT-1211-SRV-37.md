# CHAT-1211-SRV-37

- 着手日時: 2026-12-11
- 対象issue: #734
- ブランチ: work/1211-srv
- 着手時HEAD: 0af029260f（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：最強戦・動画の一覧・log/ の検索を直す（読みで探せる・「戻る」で読み直す・重さ。プレビューで止まる）
Chat-Ref: CHAT-1211-SRV-37
マージ: 判断待ちで止まる
作業ブランチ: クラウドセッションで実行する。work/1211-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1211-SRV-32 で見つかった検索の不具合のうち、いま動いているチャットが無い系列（最強戦・動画の一覧・log/）の分を、SRV が直す。作業ブランチのプレビューまで作って止まり、マージは平野さんがプレビューを見た後にする。

### 決定（2026-12-11、平野さん）

- 動いているチャットが無い系列（最強戦〈HTH・SKD・SKP〉・動画の一覧〈WHS、video_wayhome.js〉・log/〈LGN〉）の分は、SRV が全体の直し（#734）の続きとして直す（案A）
- 直すもの（SRV-32 の (b) の番号。SRV-32 の判断6・7 で、伝言して直すと決めたもの）:
  - (b)8 saikyo/vs（左右の欄）: 名前だけで照合していて、読み・ローマ字で探せない（ひらがな「かつまた」で候補が0件。SRV-35 の判断4 も同じ件）
  - (b)32 のうち saikyo.js の最近見た選手: pageshow の読み直しが無く、ブラウザの「戻る」で戻ると古い一覧が残りうる（league.js の分は #752 で扱う）
  - (b)10 動画の一覧（帰り道・プロテスト・Mつく・女流勉強会、video_wayhome.js）: `toLowerCase` だけで、全角半角・カタカナとひらがなを寄せず、出演者の読みも持たない
  - (b)11 log/: 駅名にだけ読みを持たせる（案A）。店名には持たせない（使われ方を見てから足す）
  - (b)22 log/ の結果と候補: 打つたびに店1,595・投稿2,305を走査している（297ms）
- 最近見た選手の行の消すボタン「✕」は、操作の印（図形）として 3:1 の段で扱い、今のまま（CHAT-1211-SRV-36 の判断1・案B）

### 前提（チャット側。平野さんの決定ではない）

- 直し方の案（SRV-32 の (b) の「直し方の案」の列。実物に合わせて変えてよい）:
  - (b)8: `saikyo_vs_data` に読み・ローマ字を足し、照合を search_match.js の `mjSearch`（normalize）に寄せる。読みの出どころは、pro/ の search.json と同じ選手マスタ
  - (b)32: pro/・calendar と同じ形で、pageshow（`persisted`）で最近見た選手を読み直す
  - (b)10: 照合を search_match.js の normalize に寄せ、出演者の読みを `data-info` に足す（4番組の生成スクリプトのうち、出演者を書く1か所ずつ）
  - (b)11: 駅名の読みの表を1つ作り（log/ に出る駅だけ。表の置き場は docs/notes/log-page.md の決まりに合わせる）、生成のときに検索の索引へ足す。読みは確かな出典で作り、出典の分からない駅は空のままにして報告に一覧を書く
  - (b)22: 店と投稿の検索の索引を前もって作り（生成時か読み込み時に1回）、打つたびの走査をやめる
- 確かめ方（docs/instruction-template.md の入力の部品の行）: 直した欄ごとに、ひらがな・カタカナ・ローマ字・全角半角で打つ、変換中、指（touch）、絞り込みとの組み合わせを試す。遅い端末（CPU 6倍遅く、SRV-32 と同じ計測）で、log/ の打つたびの時間を直す前後で比べる。「戻る」は saikyo/players で、選手のページへ移ってから戻る操作を試す
- 候補の見た目は CHAT-1211-SRV-36 で直した（ed39588765）。この指示では見た目を変えない
- 動きの差（Esc・Enter・Tab など）は #752 で扱うので、この指示では変えない
- 未マージの work/ ブランチとの重なり（要確認）: 最強戦・動画の一覧・log/ のファイルを変えているもの。JBK（女流勉強会）は動いているので、video_wayhome.js と勉強会の生成スクリプトの重なりは特に確かめる
- 全ページの再生成が要るとき（`data-info`・索引を変えるため、当たる系統の再生成）は CLAUDE.md「判断・作業の原則」のとおり

## 手順

1. work/1211-srv を用意する。未マージの work/ ブランチのうち、変えるファイル（saikyo.js・saikyo/vs の生成・video_wayhome.js と4番組の生成スクリプト・log/ の JS と生成）の同じ関数を変えているものを表にする。前提の直し方の案が実物と食い違えば止まる。
2. 直す。当たる系統を再生成し、`python3 -m unittest discover -s scripts/tests` と、当たる JS のテストを回す。直した照合には、ひらがな・カタカナ・ローマ字・全角半角で引けることを確かめるテストを足す。docs/decisions の分野のファイルに、この指示の決定を `## 2026-12-11（CHAT-1211-SRV-37）` の節で書く。
3. 確かめる: (a) 前提の確かめ方のとおりに試した表（欄ごとに、打った語・直す前の結果・直した後の結果）(b) log/ の打つたびの時間の前後 (c) 駅名の読みの表の件数と、空のままにした駅の一覧 (d) 候補を出さないページで、画面・計算済みスタイルが直す前と同じ（CHAT-1211-SRV-27 と同じ代表13ページ×明暗×390/1280。ノイズは SRV-27 のログの既知のもの）(e) 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか・照合の寄せ方の漏れ・読みの出典・受け持ちの外の変更）。要修正が出たら、直さずに止まる。作業ブランチを push し、`## 報告` の「判断が必要なこと」に、平野さんに iPhone で見てほしいプレビューのページと操作（saikyo/vs で「かつまた」と打つ・帰り道で出演者の読みで打つ・log/ で「しんじゅく」と打つ・saikyo/players で選手へ移って戻る、など）を書いて止まる。マージはしない。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない
- 前提の直し方の案が実物と食い違う
- 未マージの work/ ブランチが、この指示で変える同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 最強戦・動画の一覧・log/ のほかの系列の受け持ちのファイルを変える必要が出た（変えずに止まる）
- (d) で、ノイズ以外の違いが出た。レビューで要修正が出た
- 再生成で、Sheets API の 429 などによりページが欠けた

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（手順3 の (a)〜(c) の表、プレビューで見てほしいページと操作を含める）
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-37.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。冒頭の雛形の行（Chat-Ref・マージ・作業ブランチ・片付け・貼る時機・共通手順）に欠けは無い
- work/1211-srv はローカルとリモートが同じ 0af029260f で、origin/cloudflare が祖先。ログ先行の push は 941a77c1ec。#734 に着手中のコメント（issuecomment-7622504588）

### 1. 未マージの work/ ブランチとの重なり

| ブランチ | 変えるファイルとの重なり |
|---|---|
| work/1204-prp-nenpyo | style.css だけ。この指示で変えるファイル（saikyo.js・saikyo/vs の生成・video_wayhome.js と4番組の生成・log.js）は変えていない |
| ほかの未マージの work/ | 当たるファイルの変更なし |

- JBK（女流勉強会）の分: video_wayhome.js・generate_study.py を変える未マージのブランチは無い。generate_study.py は指示文が直す対象に挙げた「出演者を書く1か所」だけを変えた

### 2. 直したもの（07aadf0913）

- (b)8 saikyo/vs: `build_vs_data` の選手の行に読み・ローマ字を足した（`[名前, 画像, 1x, 相手, 読み, ローマ字]`）。出どころは generate_saikyo_pages.load_profiles()（名簿と連盟プロ以外のシート。個人成績と同じ）。名簿は main で1回だけ読み、write_vs と write_menu に渡す。照合は saikyo.js に `vsKeys()`（名前・読み・ローマ字の姓名と名姓を playerKey〈normalize と同じ値。既存のテストで担保〉で寄せる）を足し、左右の候補と右の欄の候補に使った。完全一致の順位は名前のまま
- (b)32: saikyo.js の最近見た選手に `pageshow`（`persisted`）で読み直す行を足した（pro.js・calendar.js と同じ形。選手を出しておらず入力が空のときだけ）
- (b)10: video_wayhome.js の照合を `mjSearch.normalize` に寄せ（語ごとに分けて全部を含むか）、4番組の一覧の生成で出演者の読み・ローマ字を data-info に足した（scripts/lib/wayhome.py に `reading_words()`・`list_scripts()`。読みは pro/search.json の在籍者）。4ページとも search_match.js を video_wayhome.js の前に読む
- (b)22: log.js の prepare() で、タグの値ごとの店の集合と座標のある店、候補の突き合わせの語を1回だけ作り、候補の店数を `countShops()`（集合の重なり）で数えるようにした。読んだ後の初回の候補を2回数えないようにした。結果を出す search() の1回（全店）は残る
- (b)11: 入れていない（下の 3 (c)）
- テスト: test_saikyo_vs.py に読みで右の欄を引くテスト（かつまた・カツマタ・ｶﾂﾏﾀ・katsumata・ＫＡＴＳＵ・kenjikatsu・ひさと・sasaki hisato など）、新しく test_video_search.py（reading_words・読む順・videoMatches のかな・ローマ字・全角半角・AND・search_match.js が無いとき）、log.test.js に countShops と search().length の一致を足した。いずれも直す前のコードでは通らない形
- `python3 -m unittest discover -s scripts/tests`: OK（skip 1）。`node --test scripts/tests/js/*.test.js`: 103件成功
- 対局が0件のときに名簿を読みにいって test_saikyo_check が落ちたので、対局があるときだけ読むようにした

### 3. 再生成

- dry_run（run 48798186908）: 変わるのは5ファイル（exam 23行・mtsuku 97行・saikyo/vs 2行・study 81行・wayhome 91行）。429 なし。生成のログで 読みのある選手 437名 / 無い 25名
- 本実行（run 48798657515）成功、コミット edf3ad0c87。saikyo/vs のデータは選手 462名、読みあり 437名、ローマ字あり 158名
- Workers Builds の check-run（edf3ad0c87）: success

### 4. 確かめ

#### (a) 欄ごとの検索（直す前 = 941a77c1ec の作業ツリー、直した後 = edf3ad0c87。Playwright 390×844・touch）

| 欄 | 打った語 | 直す前 | 直した後 |
|---|---|---|---|
| saikyo/vs 左 | かつまた・カツマタ・ｶﾂﾏﾀ・katsumata・ＫＡＴＳＵＭＡＴＡ・kenji katsumata | 該当なし | 勝又健志（46人） |
| saikyo/vs 左 | 勝又 | 勝又健志 | 勝又健志 |
| saikyo/vs 左 | 変換中「かつま」 | 候補なし | 勝又健志・勝間和代 |
| saikyo/vs 左 | 「かつまた」→ 先頭の候補を指で押す | ページは移らない | ?name=勝又健志 へ移る |
| saikyo/vs 右（左 = 勝又健志） | ささき・sasaki・ｻｻｷ | 該当なし | 佐々木寿人（2回） |
| saikyo/vs 右（左 = 勝又健志） | たろう | 名前に含む選手だけ | 内川幸太郎も出る |
| 帰り道 | おがわなおや・オガワ・ｵｶﾞﾜ・ogawa・ＯＧＡＷＡ・naoya ogawa | 0/46 | 1/46 |
| 帰り道 | 小川尚哉 | 1 | 1 |
| 帰り道 | ｗｒｃ | 0 | 9（wrc-r と同じ） |
| 帰り道 | 変換中「あくつ」 | 0/46 | 1/46 |
| プロテスト | しらとり・シラトリ・shiratori | 0/13 | 1/13 |
| Mつく | うおたに・uotani・ウオタニ・「うおたに 連盟」 | 0/61 | 4/61 |
| Mつく | ?name=うおたに | 0/61 | 4/61 |
| 女流勉強会 | あくつ・akutsu・ｱｸﾂ | 0/40 | 15/40 |
| log/ | 新宿 | 候補6 | 候補6 |
| log/ | ラーメン・らーめん・ﾗｰﾒﾝ | 候補3 | 候補3 |
| log/ | しんじゅく | 0 | 0（(b)11 を入れていないため） |
| log/ | 駅=新宿 ＋ ラーメン | 候補2・18店、候補を押すと ?station=新宿&store=… | 同じ |
| saikyo/players | 選手へ移って戻る | headless の Chromium では bfcache が使われず、どちらも同じ一覧（確かめられない） | 同じ |
| saikyo/players | 一覧を出した後に最近見た選手を足し、pageshow（persisted）を送る | 佐々木寿人だけのまま | 勝又健志・佐々木寿人に読み直す |

- ページのエラー: なし

#### (b) log/ の打つたびの時間

- node（実データ、遅くしない）: 候補 1回 1.5〜4.1ms → 0.05〜0.45ms。結果の search() は 1回 約1〜1.6ms で変わらない
- 一致: 実データで条件 3,990 通り、countShops と search().length の不一致 0
- ブラウザ（390×844、CPU 6倍遅く、1字ずつ入力、long-animation-frame の最大 ms、3回ずつ）:

| 打った語 | 直す前 | 直した後 |
|---|---|---|
| 新宿 | 新 673/471/631・宿 392/287/345 | 新 356/455/368・宿 194/196/352 |
| らーめん（1字目） | 466〜557 | 462/575/424 |
| た | 514/465/434 | 449/362/378 |
| 2 | 405/493/382 | 372/348/238 |

- 残りの大半は結果のカード20件と画像を描く時間（プロファイルで照合の自己時間は小さく、long-animation-frame ではタイマーの後に約200ms のマイクロタスク）

#### (c) 駅名の読みの表

- 件数: 0（作っていない）。log/ に出る駅は 427
- 確かな出典に届かなかった: 駅データ.jp は読みを持つが、ダウンロードは会員登録が要り、www.ekidata.jp はこのセッションの通信で遮断される（docs/notes/log-page.md にも使わないとある）。空の表だけを置くのは「後のための雛形」になるので置かなかった
- 空のままにした駅: 427 駅すべて（一覧は出典が決まったら作る）

#### (d) 候補を出さないページ（SRV-27 と同じ13ページ×明暗×390/1280、画面と計算済みスタイル）

- 違い: light_390 live/（1.49%、full 1.19%）と dark_1280 pro/ayumu（full 0.001%）だけ。どちらも SRV-27 の既知のノイズ。計算済みスタイルの違いは 0、変わった変数 0。ページのエラーなし

#### (e) サブエージェントのレビュー（1回目）

- 実行したこと: unittest 3159件 OK（skip 1）、node のテストはファイルごとに全件成功、実データで countShops と search().length の一致 3,994 通り不一致 0、data-info の読みが出演者と合うこと

| 指摘 | 扱い |
|---|---|
| 要修正1: exam・study の一覧も pro/search.json を読むようになったが、scripts/regenerate.py の RUN_LAST に無く、`all` で pro/ より先に作られうる。wayhome.py の reading_words の `簡略化:`（「pro/ より先に作るので」）も実際と合わない | 直さずに止まった（実物で確かめた: RUN_LAST に exam_episodes・study_episodes はあるが exam・study が無い）。判断が必要なこと 1 |
| 要修正2: generate_saikyo_pages.py の main で名簿を読む対象を careers()（結果のある出場だけ）にしたため、組み合わせ発表後・対局前の初出場の選手に読みが入らない（今のデータでは該当0人） | 直さずに止まった（実物で確かめた: careers() は `p.result` の無い出場を飛ばす）。判断が必要なこと 1 |
| 提案3: saikyo/vs は search_match.js を読まず、mjSearch.keys と同じ処理を vsKeys として書いた（saikyo.js の既存の playerKey の形。normalize と同じ値をテストで担保） | 意図どおり（saikyo.js は既に playerKey で寄せている）。報告に残す |
| 提案4: ローマ字が1語の人で同じ語が2回入る | 照合に害なし。続きの指示で一緒に直せる |
| 提案5: 既存の mtsuku・study の search_text のテストが実際の pro/search.json に依る | 続きの指示で一緒に直せる（_members の差し替え） |
| 提案6: log/ は候補の店数の走査をやめた範囲で、結果の search() の1回は残る。countShops の一致は「全店が投稿を1件以上持つ」に依る | 報告に範囲を書いた。前提のコメントは続きの指示で足せる |
| 問題なし: video_wayhome.js の入口（?name= を含む）・pageshow・左右の候補・render・受け持ちの外の変更・直す前のコードで通らないこと | — |

- 要修正があったので、指示の止まる条件どおり直さずに止まった
- 決定の節は docs/decisions/site-review.md（c658dafd24）

## 報告

- 状態: 判断待ち（サブエージェントのレビューで要修正2件。直さずに止まった） / 続き: CHAT-1212-SRV-38
- ブランチ: work/1211-srv
- ログ: docs/logs/CHAT-1211-SRV-37.md
- 比較URL: https://github.com/retroeater/mj/compare/0af029260f...work/1211-srv
- 確認用URL: 作業ブランチのプレビュー（URL はターミナルの最終報告にだけ書く）
- マージ: 未（指示が「判断待ちで止まる」）
- issue: #734 にコメント
- 判断が必要なこと:
  1. レビューの要修正2件の直し方。案A: 次の SRV の指示で両方を直す。直すのは、scripts/regenerate.py の RUN_LAST に exam・study を足してコメントを直し、wayhome.py の `簡略化:` を実際に合わせること。もう1つは、名簿を読む対象を careers() と latest_photos() の名前の和に広げ、テストを1本足すこと。あわせて提案4〜6も直す。regenerate.py は共有の部品なので、直したら全ページを再生成して差分を確かめる。案B: 要修正2（対局前の初出場の選手。今は0人）は簡略化として残し、1だけ直す
  2. (b)11 駅名の読みは入れていない（確かな出典に届かない）。案A: 平野さんが駅データ.jp に登録し、読みの列を渡す。案B: 手で入れる（427 駅）。案C: 別の出典を指定する。案D: 店名と同じく、使われ方を見てから足す
  3. log/ の打つたびの時間は、候補の店数の走査（suggest 1回 1.5〜4.1ms → 0.05〜0.45ms）は消えた。ただ、遅い端末の1フレームの最大は 約470〜670ms → 約360〜450ms（「新」の場合）までしか下がらない。残りは結果のカード20件と画像を描く時間で、指示の前提（走査が主な原因）とは違う。描く量を減らす（件数・画像の遅延）かは別の判断
  4. saikyo/vs は search_match.js を読まず、saikyo.js の既存の playerKey（normalize と同じ値）で寄せた（決定の「mjSearch に寄せる」の文言との差。挙動は同じ）
  5. iPhone でプレビューを見てほしいページと操作:
     - saikyo/vs: 左の欄に「かつまた」「katsumata」と打ち、候補を指で押す。左を選んだ後、右の欄に「ささき」と打つ
     - 帰り道（wayhome/）: 「おがわ」「ogawa」と打つ
     - プロテスト（exam/）: 「しらとり」と打つ
     - Mつく（mtsuku/）: 「うおたに」と打つ
     - 女流勉強会（study/）: 「あくつ」と打つ
     - log/: 「新宿」「らーめん」を打ち、打つときの重さを直す前の本番と比べる（「しんじゅく」は (b)11 を入れていないので0件のまま）
     - saikyo/players: 選手を開き、選手のページへ移ってから「戻る」で戻り、最近見た選手の一覧に今見た選手が出ているか
- 未確認の項目: 「戻る」の読み直し（headless の Chromium では bfcache が使われず、実際の戻る操作では確かめられなかった。pageshow を送って読み直すことは確かめた）。iPhone の実機での見え方と重さ
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8d2b7712）: https://github.com/retroeater/mj-logs/tree/main/guide/8d2b7712

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e79fc99b.md

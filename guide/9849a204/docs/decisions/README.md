# 決定の記録

平野さんの決定（指示文の「決定」節と、作業中に平野さんが答えたこと。grill を含む）を、分野ごとに1ファイルで残す。
経過・理由の詳しい話は各ログ（`docs/logs/<Chat-Ref>.md`）と issue に書き、ここには**決まったことだけ**を書く。

このフォルダは mj-logs の `guide/<SHA>/docs/decisions/` へ写り、写したログの末尾の「ガイド文書」のリンクから読める（`scripts/sync_guides.py`）。
**mj-logs は public**。ログと同じ基準で、公開してよい内容だけを書く（プレビューの URL・鍵やトークンの値・人の個人情報は書かない）。

## 分野の一覧

| ファイル | 分野 |
|---|---|
| [aio.md](aio.md) | AI 検索・AIO（AI 検索での言及の計測、#230 系） |
| [automation.md](automation.md) | 自動化（GitHub Actions の予約実行とその起動、#491 系） |
| [broadcast-calendar.md](broadcast-calendar.md) | 放送対局の公開カレンダー「mj_放送対局」・連盟の予定表の取り込み（#448 系） |
| [cloudflare.md](cloudflare.md) | Cloudflare（Workers Builds の起動条件・配信基盤、#171 系。ボット系の設定・Security の提案） |
| [design-renewal.md](design-renewal.md) | 新サイトのデザインの基本の形（面・強調色・選ぶ部品・文字の大きさ・共通ナビ、houou/ が最初の題材、#107） |
| [dojo-guest.md](dojo-guest.md) | 道場部ゲスト（「mj_道場部ゲスト」カレンダーの取り込み、#390・#426） |
| [features.md](features.md) | 新機能の行き先（現行サイトで作るか、新サイト #296 送りか） |
| [houou.md](houou.md) | 鳳凰戦（houou_*.html、順位変動 #507 系、新ページ houou/ #518 系） |
| [live.md](live.md) | 放送対局ページ（/live の名前の登録・層2の規則、#475・#490 系） |
| [mtsuku.md](mtsuku.md) | Mつく（新しい一覧 /mtsuku/・各話 mtsuku/、帰り道と同じ形、#569 系） |
| [operations.md](operations.md) | 運用（チャット側と Claude Code のやり取り・指示文の書き方） |
| [page-release.md](page-release.md) | 新しいページ・メニューの公開（未公開で入れる段と公開の段、#507 系） |
| [pros.md](pros.md) | プロ一覧（jpml_pros.html） |
| [quiz.md](quiz.md) | クイズ（今日の一問 /quiz/、#279 系） |
| [publishing.md](publishing.md) | 配信の対象（`.assetsignore`・`assets-check.yml`、#133・#331） |
| [ryoei.md](ryoei.md) | 良栄（r/・成績・成績詳細、#389） |
| [saikyo.md](saikyo.md) | 最強戦（saikyo/、選手写真のリンク切れ #499 系） |
| [security.md](security.md) | セキュリティ（点検・診断・道具・Security Guidance プラグイン、#598 系） |
| [seo-bing.md](seo-bing.md) | SEO・Bing（Bing Webmaster Tools・Search Console・title・h1・description・OGP 画像、#126・#486・#5・#457・#581 系） |
| [sns.md](sns.md) | 選手「SNS」ページ（X・YouTube・note のランキングと新着、#792） |
| [site-review.md](site-review.md) | サイト全体の横断レビューと DESIGN.md（#296 の要件の洗い出し）、サイト全体の共有ボタンの見直し（#530） |
| [study.md](study.md) | 女流勉強会（一覧 /study/・各話 study/、帰り道と同じ形、#575 系） |
| [exam.md](exam.md) | プロテスト（一覧 /exam/・各話 exam/、女流勉強会と同じ形、旧 jpml_test.html の動画、#612 系） |
| [title.md](title.md) | タイトル戦（title/、「タイトル」タブのデータ・公開後の残件、#222 系） |
| [top.md](top.md) | サイトのトップ（index.html の作り直し、#101 系。お気に入り #287） |
| [wayhome.md](wayhome.md) | 帰り道（一覧 /wayhome/・各話 wayhome/、共有ボタン #530・呼称・新しい回の取り込み #194・一覧の OGP #340） |

## 書き方

- 見出しは `## YYYY-MM-DD（Chat-Ref）` で、日付の古い順に並べる。1つの指示の決定を1つの見出しにまとめる
- 決定は1項目1行（長ければ2行）の箇条書きで、平野さんの言葉に近い形で書く。理由は1行まで。関係する issue の番号を添える
- grill の決定は「（grill Qn）」を添える
- 前の決定を置き換えた・取り下げたときは、**前の決定を消さずに**行末に「→ 置き換え: YYYY-MM-DD（Chat-Ref）」「→ 取り下げ: …」を付け（採否を後で判断するとした決定を、採らないと決めたときは「→ 見送り: …」）、新しい決定の側に「（YYYY-MM-DD の〜を置き換える）」と書く
- 振り返りの記録を operations.md に書くときは、決定と分けて書く（量の上限と書く中身は docs/notes/chat-routines.md「申送り」）
- 実装がまだの決定は、そのことが分かるように書く（例: 「未マージ」）。実装が済んだかどうかの追記はしない（状態は issue で見る）

## 書く時機

- Claude Code が、指示の完了時（完了・判断待ち・中断の最後の push）に、その指示の「決定」節と作業中の平野さんの回答を該当の分野のファイルへ足す（ログと同じコミットでよい。マージする指示ではマージより前のコミットに入れ、マージの後の追いの push を docs/logs だけにする。docs/notes/branch-operations.md「マージするとき」）
- 分野が無ければファイルを作り、上の一覧に1行足す。/live・title/・運用など、ほかの分野も対象にする。分野のファイルは、その分野で次に決定が出たときに作る（前もってまとめては作らない）
- この仕組み（置き場所・書き方・書く時機）そのものの決定は、分野のファイルではなく下の「この仕組みの決定」に書く

## この仕組みの決定

### 2026-09-30（CHAT-0930-CAL-14）

- 置き場所・書き方・書く時機はこの README の案（CHAT-0930-CAL-13）のとおりにする
- ほかの分野（/live・title/・運用など）にも広げる。ただし分野のファイルは、その分野で次に決定が出たときに作る（今まとめては作らない）
- `docs/notes/decisions-2026-09-13-review.md` は今は動かさない
- 分野の単位は、当面「放送対局カレンダー・予定表」の1ファイルのままとする
- CLAUDE.md と docs/notes/chat-side-operations.md への追記は、work/0930-hkg-04 のマージの後に別の指示で行う → 済: 2026-09-30（CHAT-0930-CAL-17）

### 2026-09-30（CHAT-0930-CAL-17）

- CLAUDE.md「作業ログ」節と docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」に、決定の記録の書く時機と読み方を足した

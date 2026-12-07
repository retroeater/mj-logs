# CHAT-1208-MAP-05

- 着手日時: 2026-12-08
- 対象issue: #725
- ブランチ: work/1208-map-uikit
- 着手時HEAD: 0e6837fdd4

## 指示

【Claude作成】Claude Code 向け指示：#725 log/ の店のカードを Places UI Kit で出すか（案5・案6）の採否を決めるための調べ
Chat-Ref: CHAT-1208-MAP-05
マージ: ドキュメントのみ（ログ・docs/decisions）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-map-uikit を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-map-uikit の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-map-uikit を使う（work/1208-map は CHAT-1208-MAP-04 でマージ済みのため、別の名前にする）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#725（log/ の店のカードを Places UI Kit で出すか、案5・案6）の採否を平野さんが決めるための材料を集める。費用・規約・ブラウザに出す API キーの守り方・CSP・表示の速さ・今のカードの作りを調べ、採る形の案を比較の表にして #725 にコメントする。この指示ではコード・ワークフロー・`_headers`・シートは変えず、ブラウザに出す鍵も作らない。

### 決定（2026-12-08、平野さん）
- 案5＋案6（#725）の採否の判断に進む。最初の指示は調べだけにする

### 前提（チャット側。平野さんの決定ではない）
- 案5 は「log/ の店のカードで、営業時間・写真・評価などを保存せずに Google の部品（Places UI Kit）で出す」、案6 は「ジャンル（#665、保留中）の代わりに、その部品に出る Google のジャンルを表示する」。どちらも 2026-12-07 の決定で「案1・案2 が済んだ後に採否を判断する」（docs/decisions/operations.md の CHAT-1207-MAP-01 の節）
- 変えない決定: Google から保存するのは place_id だけ（docs/notes/log-page.md、2026-10-29）。log/ の末尾の利用条件（#663）
- CHAT-1207-MAP-01 のログ「手順2: 規約と費用」の案5 の行（agentic data visualization token は保存した place_id から出すカードには使えず、通常の Places UI Kit の SKU〈Places UI Kit Query・Places UI Kit Pro〉の課金になる。無料の枠と単価）を出発点にする。値はここに写さない。今の公式の文書で確かめ直す
- チャット側が確かめられていないこと（要確認。手順2で公式の文書から確かめる）
  - place_id を渡して店の詳細を出す部品（Place Details の Compact などの要素）が、どの SKU で、いつ課金されるか（読み込みごとか、表示する項目で SKU が変わるか）
  - 部品に出せる項目（ジャンル・営業時間・営業中かどうか・評価・写真・住所など）と、日本語での表示、項目を選べるか
  - 見た目を変えてよい範囲と、帰属表示（Google マップの表示）の決まり。地図なしで使ってよいか
  - ブラウザに出す API キーの守り方（HTTP リファラーの制限・API の制限・App Check が要るか）と、要る API（Maps JavaScript API・Places UI Kit など）の有効化
  - 利用者の情報（IP アドレスなど）が Google に送られること、利用条件・プライバシーの表示に要る文
- CSP: 今の `_headers` の `Content-Security-Policy` は、外部のスクリプトを Web Analytics だけに絞っている（docs/notes/cloudflare.md の `_headers` の節。チャット側は mj-logs の guide の写しで読んだ）。Places UI Kit（Maps JavaScript API の読み込み）に要る `script-src`・`connect-src`・`img-src`・`style-src`・`font-src`・`worker-src` などの値と、`'unsafe-eval'`・`'unsafe-inline'` が要るかを、Google の CSP の案内で確かめる
- 鍵の台帳は #601。ブラウザに出す鍵は、今の Places の鍵（サーバー側、アプリケーションの制限なし）とは分ける必要がある見込み（要確認）
- 採る形の案（チャット側の案。調べの結果で足し引きしてよい）: (A) 店のページで、利用者が押したときだけ部品を読み込む (B) 店のページを開いたら読み込む (C) 見送る（今のカードのまま）。案6 は A・B のどちらでも「表示だけ」で、検索の候補・タグには使えない（保存できないため）

## 手順
1. 同じ論点の issue を検索する（Open とクローズ済み。検索語「UI Kit」「Places」「CSP」「ジャンル」「API キー」）。#725 が open であること、他セッションの着手中コメントが無いことを確かめ、#725 に着手中のコメントを書く（本文・状態・ラベルは変えない）。関係する issue（#665・#663・#601・#9 など）は番号・題・状態・関係する決定の表にしてログの `## 経過` に書く
2. 次を調べ、項目ごとに「分かったこと・根拠のページの URL と最終更新日・分からなかったこと」を表にしてログの `## 経過` に書く
   - 上の「チャット側が確かめられていないこと」の各行と CSP の行（公式の文書。読めないページは「読めない」と書く）
   - 今の log/ の店のカードとページの作り（どのファイル・関数が出しているか、店のページ・一覧・検索の結果のどこにカードが出るか、1ページに出るカードの数の最大と中央の値）
   - 費用の見込み: 案 A・B それぞれで、月の課金の回数を決める式（何を1回と数えるか）と、無料の枠に収まる条件。log/ の閲覧数は Code から見られないので、「月に何回の表示までなら無料の枠か」の形で書く
   - 表示の速さ: 読み込むスクリプトの大きさ・要求の数の公式の値があれば書く（実測はしない。ブラウザに出す鍵が無いため）
3. 採る形の案（A・B・C。調べで足し引きしたもの）を、費用・規約・手間（平野さんの手作業と指示の本数の見込み）・残る負債・利用者に見えるものの比較の表にし、#725 にコメントする（数と事実は、この指示のログのどの節の表から引用するかを添える。推奨は書かず、判断に要る材料だけにする）。docs/decisions/operations.md に見出し `## 2026-12-08（CHAT-1208-MAP-05）` で上の「決定」を書く

## 止まる条件
- #725 が open でない、他セッションの着手中コメントがある、同じ論点の別の open issue がある
- 調べの結果、place_id だけを保存して部品を出す使い方が、今の規約・公式の文書で認められていないと分かった（比較の表は作らず、根拠を「判断が必要なこと」に書く）
- 差分が docs/decisions/ と docs/logs/ のほかに出る（コード・`_headers`・ほかの docs の食い違いを見つけても直さず、報告か #725 のコメントに書く）
- 上のほかの前提の食い違い（SKU の名前・無料の枠・要る API・CSP の値など）では止まらず、実物の値で進めて報告に書く
- 公式の文書の取得の一時的な失敗は、1回やり直して通れば止まらない
- 未マージの work/ ブランチが docs/decisions/operations.md の同じ節を変えている、または取り込みで衝突する（末尾の追記どうしなど、両方の変更が両立する衝突は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-MAP-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確かめ・手順1

- 指示欄の末尾: 指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref のコミット: 無し。`MAP` は CHAT-1207-MAP-01 からの系列（最初の指示ではない）。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 4行とも有り
- 作業ブランチ: `work/1208-map-uikit` はローカル・リモートとも無かったので `git checkout -b work/1208-map-uikit origin/cloudflare`（0e6837fdd4）で作った
- #725: open、コメント0件（他セッションの着手中は無し）。着手中のコメントを書いた（issuecomment-7499168427）。本文・状態・ラベルは変えていない
- 同じ論点の issue の検索（open・closed、`is:issue` を付けて検索語ごと）: 「UI Kit」は #725・#723 だけ。「Places」「CSP」「ジャンル」「API キー」で出た open の issue のうち、店のカードを Google の部品で出す論点のものは #725 だけ（同じ論点の別の open の issue は無い。止まる条件に当たらない）
- 関係する issue:

| issue | 題 | 状態 | 関係する決定・事実 |
|---|---|---|---|
| #665 | ログ: Claude でジャンルを付ける | open（状況: 保留） | 2026-10-29（CHAT-1029-LGN-09）: log/ から Google の座標・営業状況・ジャンルを外す。2026-11-04: Claude で付けるジャンル（固定の一覧から選ぶ）は公開の後に行う。#665 は保留（優先順位が低い）。今の `log/search.json` の1,593店のジャンルはすべて空 |
| #663 | ログ: log/ の末尾に Google マップの利用条件を載せる | closed（2026-11-04） | 2026-11-04: log/ の末尾の「利用条件・出典」に、Google Maps Platform 規約 3.2.2(a)(i) の知らせ（Google マップの機能・内容を含むこと、Google マップ／Google Earth 追加利用規約と Google プライバシーポリシーが適用されること）を出す（`scripts/generate_log_pages.py` の `TERMS_HTML`） |
| #601 | 認証情報（トークン・サービスアカウント・API キー）の一覧を作り、棚卸しする | open | 鍵の台帳。ブラウザに出す鍵を作るなら、ここに足す（名前・制限は docs/notes に書かない、2026-11-04 の決定〈docs/notes/google-cloud.md の冒頭〉） |
| #9 | CSP(Content-Security-Policy)を設定する | closed（2026-10-19） | 今の `_headers` の `/*` の CSP。外部のスクリプトは `https://static.cloudflareinsights.com` だけ、`connect-src 'self' https://cloudflareinsights.com`、`img-src 'self' data: https:`、`font-src 'self'`、`style-src-elem 'self'`、`frame-src https://www.youtube-nocookie.com`。CLAUDE.md「外部ドメインへの依存を増やさない（CSP の許可を足すことになるため）」 |
| #639・#640 | log/ を作る・公開する | closed（2026-11-03・04） | log/ の今の作り（下の「今の log/ の作り」） |
| #723 | log/: Google マップの URL・店名から place_id を引く | closed（2026-12-08） | 案1 取り下げ・案3 見送り・案2（mode resolve）を入れた。2026-12-07 の決定「案5・案6 は案1・案2 が済んだ後に採否を判断する」の前提が済んだ |
| #550 | アクセス解析の導入を検討する | open | log/ の閲覧数は Code から見られない（Web Analytics はダッシュボードだけ）。費用の見込みは「月に何回の表示までなら無料の枠か」で書く |
| #543 | データ・コンシェルジュに Turnstile（ボット判定）を入れるか検討する | open | 外部のスクリプトを CSP に足すかの判断が同じ形の論点（主題は別） |

### 今の log/ の作り（cloudflare 0e6837fdd4）

| 項目 | 分かったこと（根拠） |
|---|---|
| ページ | log/ は `log/index.html` の1枚と `log/search.json` だけ。店ごとの HTML のページは無い。「店のページ」は `?shop=<鍵>` の URL で、`assets/log.js` がその店1件の結果を描く |
| トップのカード | `scripts/generate_log_pages.py` の `categories_html()`・`card_html()` が、カテゴリの行（新着・初出・投稿回数の多い店、`CATEGORIES`）に `CATEGORY_SIZE = 10` 枚ずつ焼き込む。今の `log/index.html` は **30枚**（`class="mj-log-card"` を数えた）。カードは X の写真・店名・駅・日付か回数で、Google のデータは使わない。押すと `?shop=` へ |
| 探した結果のカード | `assets/log.js` の `shopCard()` が店ごとに `<article class="mj-log-shop">`（店名〈Google マップへのリンクと地図のピンのアイコン〉・駅・投稿の一覧）を描く。`PAGE_SIZE = 20` 店ずつ出し、「もっと見る」で20店ずつ足す |
| 1ページのカードの数 | トップ: 30枚（固定）。`?shop=`: 1店。探した結果: 最大 20店（「もっと見る」ごとに +20）。駅のタグで探したときの店の数は、296駅で中央の値 **2店**・最大 **75店**（20店を超える駅は14駅）（`log/search.json` から数えた） |
| 店の数 | `log/search.json` に **1,593店**、すべて place_id を鍵に持つ（「p<投稿ID>」の店は0。place_id の無い店は生成で外れているか、今は無い）。ジャンルの値はすべて空 |
| 利用条件 | `TERMS_HTML`（#663）。ページ末尾の「利用条件・出典」。今の文は「店の Google マップの ID と、Google マップへのリンク」を含むと書く |
| CSP | `_headers` の `/*` の1本（log/ だけの節は無い）。部品を足すなら、全ページの CSP を広げるか、`/log/*` の節を足す形になる（`_headers` で同じヘッダの節が2つ当たるときの扱いは確かめていない） |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25ade946）: https://github.com/retroeater/mj-logs/tree/main/guide/25ade946

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25ade946/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25ade946/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25ade946/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25ade946/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/25ade946/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/25ade946/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ee18d97.md

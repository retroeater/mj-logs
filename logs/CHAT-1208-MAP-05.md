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

### 手順2: 公式の文書の調べ（2026-12-07 UTC に取得）

- 取り方: 新しい文脈のサブエージェント2つ（課金・部品・規約と、鍵・CSP・プライバシー）が Google の公式の文書（developers.google.com・cloud.google.com）を英語版で取り、UA に `mj-internal` を付けた。要の文（16.1・SKU の課金の単位・place_id の保存・料金の行）は、取った本文で自分でも引き直して確かめた
- 各ページ冒頭の自動の「Page Summary」は本文と食い違う所があった（overview の要約に「Experimental (pre-GA)」、Maps JS の policies の要約に「プライバシーポリシーが必須」。どちらも本文に無い）ので、根拠にしていない
- 読めなかったページ: `places-ui-kit/usage-and-billing`・`places-ui-kit/policies`（どちらも 404。内容は下の SKU 詳細・Maps JS の policies・サービス別規約で代えた）

| 項目 | 分かったこと | 根拠（URL・最終更新） | 分からなかったこと |
|---|---|---|---|
| 課金の SKU と単位 | place_id を渡す Place Details の部品（全体版 `gmp-place-details`・コンパクト版 `gmp-place-details-compact`）は **Places UI Kit Query**（Essentials、SKU 0678-4F72-DA7C）。課金は部品の要求ごと（「per component instantiation」）で、出す項目では変わらない（「regardless of what fields are displayed in the UI Kit」）。Place Search の部品も同じ SKU。Advanced 系の部品は **Places UI Kit Pro**（42AB-1FB3-B56A） | https://developers.google.com/maps/billing-and-pricing/sku-details/places （2026-12-07）・https://developers.google.com/maps/documentation/javascript/places-ui-kit/overview （2026-11-19）・…/places-ui-kit/place-details （2026-11-24） | 同じページで部品を作り直したとき（探し直しで結果を描き直すなど）に何回と数えるか。読み込みに失敗した部品が課金されるか |
| 無料の枠と単価（月、1,000回あたり USD） | Query: 無料 **10,000回**、超えた分 $1.00（〜10万）・$0.80・$0.60・$0.30・$0.08。Pro: 無料 5,000回、$5.00（〜10万）〜。Dynamic Maps（地図）は「Successful map load」で課金（地図を作らなければ課金されない、と読める） | https://developers.google.com/maps/billing-and-pricing/pricing （2026-11-19）・…/sku-details/maps （2026-11-19）・https://developers.google.com/maps/faq （2026-11-19） | 地図を作らずに Maps JavaScript API を読み込むだけなら課金されない、と直接書いた文は無い（推論。請求の画面で確かめる） |
| 出せる項目・選び方 | コンパクト版: 名前・住所・評価・種類（type）・価格帯・車椅子の入口・営業中かどうか・写真1枚。全体版は加えて営業時間・混雑・Web サイト・電話・要約・口コミ・設備など。直下に置いた子要素（`gmp-place-name`・`gmp-place-type` など）だけが出る。順は固定。`gmp-place-standard-content`・`gmp-place-all-content` でまとめて指定（`gmp-place-content-config` は非推奨） | …/places-ui-kit/place-details （2026-11-24）・https://developers.google.com/maps/documentation/javascript/reference/place-widget-child-elements （2026-11-19） | 種類（`gmp-place-type`）がどの表記（primaryType の表示名か）で出るか |
| 日本語での表示 | 部品には言語の属性が無い。読み込みの `language` は「controls, copyright notices, … and the responses to service requests」に効く | https://developers.google.com/maps/documentation/javascript/load-maps-js-api （2026-11-24） | 部品の文言・種類の名前が `language=ja` で日本語になるか（描いて確かめる要あり。鍵が無いので未確認） |
| 見た目と帰属表示 | CSS のカスタムプロパティ（色・フォント・間隔・星の色・角丸）と要素の背景・枠は変えてよい。部品の中の Google マップの帰属は消す・変える・隠すのは不可。Google の内容とほかの内容を枠・背景・影・余白で見分けられるようにする。推奨の幅はコンパクト版（横）180〜500px（350px 未満は写真が出ない）、全体版 250〜400px | …/places-ui-kit/custom-styling （2026-11-24）・https://developers.google.com/maps/documentation/javascript/policies （2026-11-24） | — |
| 地図なしで使えるか | 使える。サービス別規約 16.1「Customer may use Places UI Kit in Customer Applications with or without any map, including a non-Google Map」 | https://cloud.google.com/maps-platform/terms/maps-service-terms （最終更新の表示なし。本文に「Last modified November 24, 2026」） | — |
| place_id だけを保存して部品を出してよいか | よい。「place ID … is exempt from the caching restrictions. You can therefore store place ID values indefinitely」「Store exempt identifiers such as the place ID to fetch fresh details when a user interacts with a place」。部品の内容（店名・住所・口コミなど）は保存・索引・書き写し不可（セッションの外で店名を保存すると scraping）。緯度経度は30日まで（16.2）。何が Google の内容かを利用者に分かるようにする（16.3(d)） | https://developers.google.com/maps/documentation/javascript/policies （2026-11-24）・サービス別規約（同上） | 「部品の中でしか出してはいけない」と書いた文は無い（保存・書き写しの禁止から、実質は部品の中だけ） |
| agentic data visualization token | search_places・search_along_route の応答にだけ付き、発行から10分、その応答の同じ人への表示だけ。保存した一覧・キャッシュした一覧には使えない（「saved lists, bookmarks, or cached directories」）。log/ には使えない | https://developers.google.com/maps/ai/agentic-data-visualization-token （2026-12-01） | — |
| 有効にする API | 「Places UI Kit」（`placewidgets.googleapis.com`）を有効にする。Maps JavaScript API（`maps-backend.googleapis.com`）は Maps JS を読むので有効にする（Places UI Kit のページは明示していない）。Places API (New) が要るとは書かれていない。提供の段階: 本文・リファレンスに pre-GA の表示は無い（Pro の部品は 2026-10-22 に weekly で GA と release notes にある） | …/places-ui-kit/get-started （2026-11-19）・https://developers.google.com/maps/documentation/javascript/reference/places-widget （2026-11-19）・https://developers.google.com/maps/documentation/javascript/get-api-key （2026-11-19）・https://developers.google.com/maps/documentation/javascript/releases （2026-12-03） | Maps JavaScript API を無効のままで動くか。Essentials の部品が GA だと明記した文 |
| ブラウザに出す鍵の守り方 | アプリケーションの制限（Web サイト: スキーム・ホスト・ポート、`https://*.example.com` の形も可。パスまでの制限は効かないことがある）と API の制限（Maps JavaScript API は常に許可）を両方かける。用途ごとに鍵を分ける。サーバー側とブラウザ側は**別のプロジェクトに分けるのを推奨**。不正な利用には1日の割り当てを下げる（予算のアラートは止めない）。Places UI Kit の割り当ては Place Details と Place Search を合わせて 1プロジェクト 6,000回/分 | https://developers.google.com/maps/api-security-best-practices （2026-11-30）・…/get-api-key （2026-11-19）・https://developers.google.com/maps/documentation/javascript/usage-and-billing （2026-11-19） | API の制限に「Places UI Kit」を入れる必要があるか（明記なし。鍵を作った後にブラウザのエラーで確かめる） |
| App Check | Maps JS API 用・Place class 用の手順があり、Firebase と reCAPTCHA（Enterprise は月10,000件を超えると有料）が要る。強制は既定で無効。強制の前に同じプロジェクトの Web Service の呼び出しを OAuth に移す必要がある（今のサーバー側の鍵〈`convert_x_posts.py` の Places・Resolution〉が同じプロジェクトなら影響する。推論） | https://developers.google.com/maps/documentation/javascript/maps-app-check （2026-11-19）・…/places-app-check （2026-11-19） | Places UI Kit の部品の要求に App Check が効くか（名指しの記載なし）。入れると Firebase・reCAPTCHA の外部ドメインが CSP に増える（推論） |
| 利用者の情報と表示の文 | 規約 3.2.2(a)(i): サイトの利用条件で、Google マップの機能・内容を含むことと、Google マップ／Google Earth 追加利用規約・Google プライバシーポリシーが適用されることを知らせる（今の log/ の `TERMS_HTML` が出している〈#663〉。文の「店の Google マップの ID と、Google マップへのリンク」は、部品を出すなら直す）。3.2.2(b): 帰属を変えない。4.4(a): Google は利用者から検索語・IP アドレス・緯度経度などを受け取る。4.4(c): プライバシーの法令・EU の同意のポリシーを守る | https://cloud.google.com/maps-platform/terms （最終更新の表示なし。本文に「Last modified August 26, 2026」） | 「スクリプトを読んだ時点で」IP アドレスが送られると名指しした文は無い（4.4(a) は一般の書き方）。サイト側のプライバシーポリシーが要るとは本文に無い |
| CSP | Google の例は2つ。nonce 版（推奨）: `script-src 'nonce-…' 'strict-dynamic' https: 'unsafe-eval' blob:`・`style-src 'nonce-…' https://fonts.googleapis.com`（style にも nonce が要る）。許可リスト版: `script-src 'self' 'unsafe-inline' 'unsafe-eval' https://*.googleapis.com https://*.gstatic.com *.google.com https://*.ggpht.com *.googleusercontent.com blob:`・`style-src 'self' 'unsafe-inline' https://fonts.googleapis.com`。どちらも `img-src 'self' https://*.googleapis.com https://*.gstatic.com *.google.com *.googleusercontent.com data:`・`connect-src 'self' https://*.googleapis.com *.google.com https://*.gstatic.com data: blob:`・`font-src https://fonts.gstatic.com`・`worker-src blob:`・`frame-src *.google.com`。**`'unsafe-eval'` はどちらの例にも入る**。許可リスト版は XSS を防がないと文書が注意している。読み込みのスクリプトは自前の .js に置いてもよい（インラインでなくてよい） | https://developers.google.com/maps/documentation/javascript/content-security-policy （2026-11-19）・…/places-ui-kit/get-started （2026-11-19） | Place Details だけに要る最小の組（`frame-src`・`worker-src` を省けるか）、`'unsafe-eval'` を外せるか、hash で代えられるか。log/ は静的な配信で、応答ごとに nonce を作れない（nonce 版は Worker で HTML を書き換える形になる。推論） |
| 表示の速さ | スクリプトの大きさ・要求の数の公式の値は無い。読み込みは bootstrap loader → `google.maps.importLibrary('places')`。`v` を書かなければ weekly | …/places-ui-kit/get-started （2026-11-19）・…/load-maps-js-api （2026-11-24） | 大きさ・要求の数（実測が要る。ブラウザに出す鍵が無いので測っていない） |

### 手順2: 費用の見込みの式

- 数え方: Places UI Kit Query は部品1つの要求ごとに1回（上の表）。月の無料の枠は **10,000回**、超えた分は1,000回あたり $1.00（10万回まで）
- log/ の閲覧数は Code から見られない（#550）ので、「月に何回までなら無料の枠か」の形で書く。部品を作り直したときに数え直すかは文書に無いので、作り直しも1回と数える（多めに見る）

| 形 | 月の課金の回数の式 | 無料の枠に収まる条件 |
|---|---|---|
| A: 店ごとに、利用者が押したときだけ部品を出す | 押された回数 | 押されるのが月 10,000回まで |
| B1: `?shop=`（店1件の表示）を開いたら部品を出す | `?shop=` の表示の回数（トップのカード・検索・共有の URL から開いた回数） | `?shop=` の表示が月 10,000回まで |
| B2: 探した結果のすべての店に部品を出す | 結果を描いた回数 × 出した店の数（最大20、「もっと見る」ごとに +20。入力のたびに描き直す） | 20店の結果なら描画が月 500回まで（駅のタグの中央の値 2店なら 5,000回まで） |
| （参考）トップの30枚に出す | トップの表示の回数 × 30 | トップの表示が月 333回まで |

- 超えたときの例（Query）: 月 20,000回なら $10、月 110,000回なら $100 + 10,000回分 × $0.80/1,000 = $108（単価の段は上の料金表）
- 歯止め: 1日の割り当てを下げる（Google の推奨。予算のアラートは止めない）。割り当てを超えた日は部品が出なくなる

### 手順3: 採る形の案の比較

- 案の足し引き: B を B1（`?shop=` を開いたら出す）と B2（探した結果のすべての店に出す）に分けた。A は `?shop=` と探した結果のカードのどちらに押す所を置いても、費用の式は同じ（押された回数）
- 案6（Google のジャンル）は A・B のどちらでも、部品の中の `gmp-place-type` の表示だけになる。保存・書き写しが不可（「place_id だけを保存して部品を出してよいか」の行）なので、検索の候補・タグ・絞り込みには使えない。#665（固定の一覧から選ぶジャンル）の代わりになるのは「見るだけ」の用途に限る。どの表記（日本語の種類の名前か）で出るかは未確認
- 手間の見込みは、Google Cloud の画面の操作（平野さん）と、Code への指示の本数（チャット側の見込みの粒度。実装・確かめ）で書いた

| | A: 押したときだけ出す | B1: `?shop=` を開いたら出す | B2: 探した結果の全店に出す | C: 見送る |
|---|---|---|---|---|
| 費用（月） | 押された回数が 10,000回まで無料。超えた分 $1.00/1,000回 | `?shop=` の表示が 10,000回まで無料。超えた分は同じ | 20店の結果の描画が月 500回で無料の枠を使い切る（駅のタグの中央の値 2店なら 5,000回）。入力のたびの描き直しも数えると多めに出る | 0 |
| 規約 | 地図なしで可（16.1）。保存は place_id だけで可。部品の帰属を消さない・Google の内容を枠で見分ける（16.3(d)）。`TERMS_HTML` の文を直す（3.2.2(a)(i)）。利用者の IP アドレスなどが Google に送られる（4.4(a)）のは押した人だけ | A と同じ。Google に送られるのは `?shop=` を開いた全員 | B1 と同じ。探した人の全員 | 変わらない（今の `TERMS_HTML` のまま） |
| 手間（平野さん） | ブラウザ用の鍵を作る（サーバー側と別のプロジェクトを推奨）・Places UI Kit API と Maps JavaScript API を有効にする・Web サイトの制限と API の制限・1日の割り当てを下げる・予算のアラート・#601 の台帳。本番での見え方（日本語・CSP のエラー）の目視 | A と同じ | A と同じ（割り当ての値の決め方が難しくなる） | なし |
| 手間（指示の本数の見込み） | 2〜3本: 実装（`assets/log.js`・`_headers` の CSP・`TERMS_HTML`・鍵の置き場所）1本、本番で確かめて直す 1〜2本 | A と同じ | A と同じ（描き直しの数を抑える工夫が要ればさらに +1） | 0〜1本（#725 を閉じる・決定の記録） |
| 残る負債 | CSP に Google の複数のドメインと `'unsafe-eval'`（Google の例のどちらにも入る）を足す。`/log/*` だけに絞れるかは未確認。外部ドメインを増やさない原則（CLAUDE.md）との食い違い。鍵の管理と課金・割り当ての見張り。weekly の版の変更に付いていく。ブラウザ用の鍵は配信する JS に出る（Web サイトの制限が守り） | A と同じ。加えて閲覧が増えると費用が閲覧に比例する | B1 と同じで、費用の伸びが最も大きい | #665（ジャンル）は保留のまま。営業時間・評価などは Google マップへのリンクの先で見る（今のまま） |
| 利用者に見えるもの | 押す所（例: 「Google の情報を見る」）。押すと部品（コンパクト版なら名前・住所・評価・種類・価格帯・営業中かどうか・写真1枚。全体版なら営業時間・口コミなども）と Google の帰属。読み込みの待ち | `?shop=` を開くと部品が出る（読み込みの待ちは公式の値が無い）。割り当てを超えた日は出ない | 結果の各店に部品。幅の推奨（コンパクト版 横 180〜500px）に合わせた並びの変更 | 今のまま（店名・駅・投稿・Google マップへのリンク） |

- 引用元: 費用は「手順2: 費用の見込みの式」、規約・鍵・CSP・内容・速さは「手順2: 公式の文書の調べ」の各行、カードの数・`TERMS_HTML`・CSP の節は「今の log/ の作り」

### #725 へのコメント・決定・取り込み

- #725 に調べの要点と比較の表をコメントした（推奨は書いていない。各事実にログの節を添えた）: https://github.com/retroeater/mj/issues/725#issuecomment-7499347567
- docs/decisions/operations.md に `## 2026-12-08（CHAT-1208-MAP-05）` を足した
- 未マージの work/ ブランチ（1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1205-top・1208-pcr・1208-snb）は docs/decisions/operations.md を変えていない
- origin/cloudflare（25ade94630、CHAT-1208-GDV-03 の4コミット）を取り込み、docs/decisions/operations.md の末尾の追記どうしが衝突した。両方を残して解いた（GDV-03 の節の後に MAP-05 の節）。解いた後の該当箇所:

```
## 2026-12-08（CHAT-1208-GDV-03）

- CLAUDE.md「作業ログ」のログ先行 push の項の括弧を、共通手順の順（作業ブランチの用意 → ログの push）に合わせて直す（案A。今のまま残す案B は採らない、#492）
- マージは条件つきで承認する。…（略）
- 作業中の回答: なし

## 2026-12-08（CHAT-1208-MAP-05）

- 案5＋案6（#725）の採否の判断に進む。最初の指示は調べだけにする（材料と比較の表は #725 にコメントした: https://github.com/retroeater/mj/issues/725#issuecomment-7499347567 ）
- 作業中の回答: なし
```

- cloudflare へマージした: `git push origin work/1208-map-uikit:cloudflare`（push の直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が通った）で `25ade94630..b7cd8ee75d`
- 取り込んだ後の origin/cloudflare との差は docs/decisions/operations.md（+5行）と docs/logs/CHAT-1208-MAP-05.md だけ。自己レビュー（新しい文脈のサブエージェント）は、コード・生成物・ワークフロー・配信設定を変えていないので行っていない

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと: #725 の採否（A: 押したときだけ／B1: `?shop=` を開いたら／B2: 結果の全店／C: 見送る）。比較の表は #725 のコメントとログ「手順3: 採る形の案の比較」。前提との食い違い（止まらずに進めたもの）: 案6 の Google のジャンルは部品の中の表示だけで、#665 の代わりになるのは「見るだけ」の用途に限る（前提の書き方どおり）／CSP は Google の例のどちらにも `'unsafe-eval'` が要る（前提は「要るか」を問うていた）／ブラウザ用の鍵はサーバー側と別のプロジェクトに分けるのが Google の推奨（前提は「鍵を分ける見込み」）。いずれも A・B を採るなら CLAUDE.md の「外部ドメインへの依存を増やさない」とぶつかる

## 報告

- 状態: 完了
- ブランチ: work/1208-map-uikit
- ログ: https://github.com/retroeater/mj/blob/work/1208-map-uikit/docs/logs/CHAT-1208-MAP-05.md
- 比較URL: https://github.com/retroeater/mj/compare/25ade94630...b7cd8ee75d
- 確認用URL: なし（ページは変えていない）
- マージ: 済（`25ade94630..b7cd8ee75d`。ドキュメントのみ〈docs/decisions・docs/logs〉の変更。最終ログは docs/logs のみの追いの push で入れる）
- issue: #725（着手中と、調べの材料・比較の表をコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと: なし
- 未確認の項目: 部品の文言とジャンルが `language=ja` で日本語になるか／部品を作り直したときの数え方と、失敗した読み込みの課金／鍵の API の制限に Places UI Kit を入れる必要があるか・Maps JavaScript API を無効のままで動くか／CSP の最小の組と `'unsafe-eval'` を外せるか／`_headers` で同じヘッダの節が2つ当たるときの扱い／スクリプトの大きさ・要求の数（いずれもブラウザ用の鍵が無いので確かめられない）。読めなかった公式のページ: places-ui-kit/usage-and-billing・places-ui-kit/policies（404）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md

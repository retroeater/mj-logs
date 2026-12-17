# CHAT-1217-EKS-02

- 着手日時: 2026-12-17
- 対象issue: なし
- ブランチ: work/1217-eks
- 着手時HEAD: cd3c23a

## 指示

【Claude作成】Claude Code 向け指示：現実にある最悪のデータを生成物から拾って崩れを測り、連盟プロと連盟プロ以外で最悪値を分けて持つべきかを調べる（調査だけ）
Chat-Ref: CHAT-1217-EKS-02
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1217-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1217-eks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1217-EKS-01 で中断した手順2（現実にある最悪のデータでの崩れ）を、データの取り方を替えて行う。あわせて、名前の最悪値を「連盟プロ」と「連盟プロ以外」に分けて持つ方がよいかを判断する材料を出す。**コード・生成物・ガイド文書は変えない（変わるのはログと docs/decisions だけ）。**

### 決定（2026-12-17、平野さん）
- EKS-01 の手順2は、生成済みの HTML・JSON から両端の値を拾う形で行う（EKS-01 の報告の「判断が必要なこと」の (c)）
- 「連盟プロ」の最悪値と「連盟プロ以外」の最悪値を別々に管理した方がよいかを調べる。平野さんの推測: 多くの画面は連盟プロしか表示されず、「連盟プロ以外」の最悪値に引きずられる必要は無いのではないか（推測であって決定ではない。調べた結果で判断する）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: シートは読まない（鍵はセッションに置かない決まり。EKS-01 の中断の理由）。拾う元は、作業ブランチにある生成済みの HTML と、ページが読む JSON だけ
- チャット側の判断: 連盟プロかどうかは「在籍」に当たる属性なので、人の名前の値はログに書かせない（EKS-01 の指示の「表示名の最長・最短は値を書いてよい」は、人の名前については取り下げる。大会名・番組の題・店名は書いてよい）
- チャット側の案: 生成物の中での見分けは「pro/ の個別ページ（またはそこへのリンク）がある名前＝連盟プロ、無い名前＝連盟プロ以外」が使えそう（要確認。非表示の選手・退会した選手で外れうる。使った見分け方と外れる場合を報告に書く。もっと確かな印〈生成物の属性・JSON の項目〉があればそれを使う）
- チャット側が実物（cloudflare の cd3c23a、2026-12-17）で見たこと: docs/notes/live-page-design.md「1-4.「連盟プロ以外」タブと「別名」タブ」に、「連盟プロ以外」は「プロ」にいない選手（退会・他団体・一般）とある。どのページの型が「連盟プロ以外」を読むかは全部は見ていない（要確認。手順2で数える）
- 崩れの合否の基準は EKS-01 と同じ（docs/notes/design.md「3. 文字・寸法」の「最小の画面幅」「字体の見込み」「文字の拡大」「余白の下限」「部品の状態ごとの高さ」）。計測は手元のサーバと Playwright
- 変えるのはログと決定だけなので、未マージの work/ ブランチとの重なりは見ていない

## 手順
1. CHAT-1217-EKS-01 のログの `## 報告` を読み、状態の末尾に ` / 続き: CHAT-1217-EKS-02` を足す（`## 指示` 欄は変えない）。
2. **名前がどの型のページに出るかを数える。** 生成済みのページを型（docs/notes/static-generation.md「ページの一覧」の型）ごとに見て、人の名前が出る部品（一覧の行・カード・表のセル・見出し・候補・ピル・グラフのラベルなど）を全件の表にする: 型・部品（クラス名）・1行に収める部品か折り返してよい部品か・出る名前が「連盟プロだけ」「連盟プロ以外だけ」「両方」のどれか・その型のページ数。あわせて2群それぞれの、名前の数（重複を除く）、長さの分布（文字数ごとの人数）、最長と最短の文字数、文字の種類ごとの人数（漢字とかなだけ・カタカナだけ・英字を含む・空白や中黒を含む）、幅の広い字体（design.md「字体の見込み」）での表示の幅（px）の最大と 95 パーセンタイルを出す。人の名前の値・ページのパスは書かず、数だけを書く。
3. **両端の値で崩れを測る。** 人の名前は手順2の2群を分けて、ほかの項目（大会名・番組の題・店名などの表示名の最長と最短、件数・点数・順位の最大と最小と 0 と 1、任意の項目〈写真・所属・リンク・日付〉が欠けた行、一覧が 0 件・1 件・最大件数のページ）は EKS-01 の指示の手順2と同じ見方で、その値が出ている生成済みのページを 360px・390px と、ルートの文字の大きさ 200% で開き、はみ出し・切れ・重なり・つぶれ（丸い写真の変形を含む）・省略されて全文を読む手段が無い・区切りや単位だけが残る・1行に収める部品の折り返しを記録する。結果は全件の表（項目・群〈連盟プロ／連盟プロ以外／人の名前でない〉・値の種類と長さ・ページの型・部品・幅・崩れの有無と中身・直し方の案〈切る／折り返す／行数で止める／そのまま〉）。人の名前の行は、値とページのパスを書かず、長さと型と部品で書く。「連盟プロ以外」の最長が今は出ていない部品（連盟プロだけの部品）については、連盟プロの最長で測るだけにし、仮の値を差し込んで測らない。

報告（`## 報告`）には、表の件数と、崩れのあった行の一覧（略さない。表の本体は `## 経過`）に加えて、次を書く。
- 平野さんの推測の確かめ: 「連盟プロだけ」の部品の数・型の数・ページ数と、「両方」「連盟プロ以外だけ」の部品の数・型の数・ページ数。2群の最長の差（文字数と px）
- 崩れを群で分けた数: 連盟プロの最長で崩れる部品、連盟プロ以外の最長でだけ崩れる部品、どちらでも崩れない部品
- 「判断が必要なこと」に、最悪値の持ち方の選択肢ごとの得失を今回の数から書く: (1) 分けずに全体の最長1つで持つ (2) 「連盟プロ」と「連盟プロ以外」の2つで持ち、部品ごとにどちらを当てるか決める (3) 最悪値を決めて持たず、部品ごとに実データの最長を毎回引くテストにする。それぞれ、今回当たった件数・後で連盟プロ以外が出る部品が増えたときに気づけるか・持つ値が古くなるかを添える
- 直す候補を重い順に（読めない・押せないものを上に）。それぞれ、既にある issue（クローズ済みも検索）と docs/decisions の既決との重なり
- EKS-01 の報告の「直す候補」と合わせた通し番号は付けない（別の表のままにする）

## 止まる条件
- 同じ Chat-Ref のコミットがある、CHAT-1217-EKS-01 のログが作業ブランチにも `origin/cloudflare` にも無い
- 生成物の中で連盟プロと連盟プロ以外を見分ける手がかりが見つからない（シートを読む・鍵を使う・ワークフローを足すなどの別の手段を試さず、手順2の「名前が出る部品の表」までを報告して止まる）
- ログと docs/decisions のほかを変える必要が出た（変えずに「判断が必要なこと」に書く）。issue の起票・本文や状態やラベルの変更もしない
- Playwright が動かない（別の手段を試さず、済んだ項目までを報告して止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-EKS-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: 0件。EKS-01 のログは cloudflare にある（cd3c23a）。CLAUDE.md は着手時から変わっていない（`git log HEAD..origin/cloudflare -- CLAUDE.md` が0件）
- 作業ブランチ: work/1217-eks（EKS-01 で使い cloudflare にマージ済み。`git merge --ff-only origin/cloudflare` で Already up to date）
- 0章: 「指示」欄の末尾と指示文の末尾は一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けはなし
- 指示文の issue: なし（state の確かめは対象なし）
- 手順1: EKS-01 の `## 報告` の状態（ファイルの最後の `## 報告` の行）の末尾に ` / 続き: CHAT-1217-EKS-02` を足した（`## 指示` 欄は変わっていないことを diff で確かめた）

### 連盟プロの見分け方と、外れる場合

- 使った印: `pro/search.json` の選手（「プロ」のシートの「表示」が Y の在籍者。`scripts/generate_pro_pages.py` の docstring）1,098 名と、`workers/pros-redirect/data.json` の別名 33（同じ slug を指す別の表記）。この和集合を「連盟プロ」、名前の全体からそれを除いたものを「連盟プロ以外」とした
- 名前の全体: 生成物の JSON（各大会の search.json・ask-players.json・race・forecast・quiz・top・title/search.json の選手、workers/ask/data*.json の選手の項目）から集めた 2,196（連盟プロ 1,131・以外 1,065）。workers/ask/data-schedule.json の aliases は大会名だったので外した
- チャット側の案（pro/ の個別ページがある名前＝連盟プロ）と同じ結果になる（個別ページは在籍者 1,098 名だけ）。JSON の項目を直接使った
- 外れる場合:
  - 「表示」が Y でない在籍者（非表示）は「連盟プロ以外」に入る
  - 別名で書かれた名前は連盟プロに数えた（別名だけの名前は画面に出る名前の集まりから外した）
  - 名前の混ざる部品（動画の題に名前が入るものなど）では、名前の全体に一致した名前だけを数えた。全体に無い名前（JSON に無い人）は数えていない

### 手順2: 名前が出る部品

- 静的な部品: 公開の HTML 3,818 枚（`scripts/check_asset_limits.published_files` の .html）を html.parser で走査し、要素を「タグ.最初のクラス」で束ね、文字が名前の全体に一致する葉の要素を拾った。外側の入れ物（カード・行・パンくず・読み上げ用の文字）は除いた。型はパスの先頭以外の段を `<x>` にしたもの
- JS が描く部品: assets/*.js から名前を描くクラスを拾い、データの元の JSON で群を決めた
- 1行か折り返しかは、計算済みのスタイル（white-space・text-overflow・-webkit-line-clamp）で決めた。`2行まで` は line-clamp: 2 の部品（写真に重ねる名前）
- 名前の値とページのパスは書かない。「名前の出るページ数」は静的な部品でその名前の部品があるページの数、JS の部品は測り方を書いた


- 部品の数（型×部品）: 59（静的 40・JS 19）。連盟プロだけ 35（型 27・その型のページ数の和 1,252）、両方 24（型 16・2,359）、連盟プロ以外だけ 0
  - 「型」は型×部品の行の型を群ごとに重ねずに数えた。1つの型が両方の群に出ることがある（index.html・mtsuku/<x>・title/index.html など）

#### 2群の統計（画面に出る名前。別名だけの名前を除く）

幅は canvas の measureText で、16px の IPA P ゴシックと WenQuanYi Zen Hei の大きい方（palt は当たらない）。

| | 連盟プロ | 連盟プロ以外 |
|---|---|---|
| 名前の数 | 1,098 | 1,064 |
| 最長の文字数 | 11 | 17 |
| 最短の文字数 | 2 | 1 |
| 幅 px の最大 | 137.8（11字の名前） | 189.1（12字の名前） |
| 幅 px の 95 パーセンタイル | 81.1 | 81.9 |

- 文字数ごとの人数（連盟プロ）: 2字 6、3字 176、4字 758、5字 145、6字 10、7字 1、8字 1、11字 1
- 文字数ごとの人数（連盟プロ以外）: 1字 1、2字 10、3字 197、4字 682、5字 117、6字 23、7字 8、8字 2、10字 5、12字 5、13字 3、14字 3、15字 1、16字 3、17字 4
- 文字の種類（重なってよい数え方）
  - 連盟プロ: 漢字とかなだけ 1,096、カタカナだけ 6、英字を含む 2
  - 連盟プロ以外: 漢字とかなだけ 1,028、カタカナだけ 37、英字を含む 33、空白や中黒を含む 24、そのほかの記号を含む 3
- 連盟プロ以外の 10字以上（24名）はすべて英字の名前（国際大会の出場者）か、カタカナ・記号を含む名前。英字の名前は字数のわりに幅が狭く、字数の最長（17字）と幅の最長（12字）が別の名前になる
- データの元ごとの幅の最長（連盟プロ / 以外）: 最強戦 97.5px（6字） / 189.1px（12字）、タイトル戦の検索 98.3px（6字） / 129.7px（17字）、live の写真カード 98.3px（6字） / 145.5px（17字）、鳳凰戦の race 113.9px（7字） / 98.3px（6字）、連盟プロの一覧・個別 137.8px（11字） / なし

### 手順3: 両端の値で崩れを測る

- 手元のサーバ（リポジトリの根で `python3 -m http.server 8790 --bind 127.0.0.1`）と Playwright（Chromium）。外への要求は止め、画像は 1×1 の PNG を返して「読めた」形にした（外の画像を読まないと、写真の欠けと同じ形になり結果が汚れるため。写真の欠けは別に 404 を返して測った）
- 条件: 幅 360・390px × ルートの文字の大きさ 100%・200%（`html{font-size:200%}`）× 字体 2 種（`*{font-family:… !important}` で IPA P ゴシック・WenQuanYi Zen Hei）＝ 8 条件
- 名前: 静的な部品は、部品×群ごとに幅の最長・最短の名前が出る最初のページ（56 組×2）。JS の部品は URL の引数（`?name=`・`?q=`・`?a=&b=`・`?store=`・`?shop=`）か、検索欄に名前を打ち込んで出した候補で測った。連盟プロだけの部品に連盟プロ以外の値は入れていない
- 名前でない項目: 大会名・番組の題（型×部品ごとの最長・最短）、順位・点の最大と最小、店名（log/ の最長 40字・最短 1字）、一覧の件数（ul/ol の項目が最少・最多のページ。1件〜52件。title/ の入口は 0件のページも）、写真の欠け
- 隠れている部品（トップの日替わりの面・クイズの選択肢・最強戦の対戦の行）は、その要素の祖先の hidden を外し、同じ並びのほかの面を隠して（その日・その問に当たる形にして）測った
- 記録した値: 要素とその祖先 3 段で overflow が hidden・clip の箱の切れ（scrollWidth − clientWidth）、文字の右端が画面の外か、ページの横のはみ出し（documentElement の scrollWidth − 幅）、同じ入れ物の葉の要素との重なり（2px 超）、1行の部品の折り返しと右の余白、丸い写真の縦横、省略のときの title の有無
- 判定から外したもの（画像で確かめた）:
  - 写真に重ねる作りの名前（.mj-saikyo-name・.mj-title-holder-name）・動画の見出し（背景の写真に重ねる）と写真の重なり
  - 見出しの h1 とパンくずのリンクの箱の 2〜3px の重なり（字の箱の重なりで、字と字は離れている）
  - 右寄せのセル（td.mj-houou-rank-value）の右の余白 0
  - 横に送る列（ul.mj-video-track、overflow: auto）の中で画面の右に出るカード
  - 読み上げ用の文字（.visually-hidden）の字の箱
  - houou/forecast の行のリンクの面（::after を表の overflow: clip が切る作り）
- スクリプトは使い捨て（scratchpad。リポジトリには入れていない）

#### 崩れの中身（8件）

1. **番組の見出しの X の写真が読めないとき**（mtsuku/<x>・mtsuku/index・wayhome/<x>・wayhome/index、写真のある 104 ページ）: 名前の後ろの丸い写真（`a.mj-video-player-link > img.mj-video-player-photo`）が 404 になると、写真が名前から離れて上へ動く（360px・100% で約 300px 上、名前の行と別の位置）。200% では名前の最後の1字が約 600px 下へ落ち、見出しの間が空く。写真が読めれば崩れない。名前の長さ・群に依らない（最短の名前でも起きる）。番組のページには画像の失敗の差し替えが無い
2. **houou/forecast の表、200%**: 表が 493px になり、ページが横に 105〜169px はみ出す。昇級・降級の確率の列が画面の外（横に送れば見える）
3. **pro/index の並べ替えのボタンとリーグのチップ、200%**: ページが横に 68〜105px はみ出す（`button.mj-pro-sort`・`span.mj-houou-lgchip`）
4. **pro/<x> の属性のチップ、200%**: 3列の同じ幅のチップ（`a.mj-pro-chip`、nowrap）の文字がチップの外へ出る。最長の値（6字）で 360px は 30px、390px は 25px。100% では収まる
5. **pro/<x> の本の題、200%**: 75字の題（`span.mj-houou-card-title`）の後ろの読み上げ用の文字（「新しいタブで開く」）が右へ押し出され、ページが横に 36〜81px 送れる（見た目の文字は切れない）
6. **トップの予定のカード、200%**: カードの本文（`span.mj-houou-card-body`、overflow: hidden）で題が右で切れる。360px で最大 41px、390px で 11px
7. **live の大会の入口・年度の一覧、360px・200%**: 期の行の日付（`span.mj-date-part`、例「2026年7月24日〜」）が右の › に重なり、行の右端で切れる（`ol.mj-saikyo-n-match` の切れ 9〜29px）。390px では起きない
8. **r/index の「数字で見る」、200%**: 数字（`span.ryoei-fact-num`）が枠からはみ出し、ページが横に 16〜42px 送れる

#### 崩れでないが、余裕の少ないもの

- 写真カードの名前（`.mj-saikyo-name`、2行まで）は、連盟プロ以外の最長（17字・12字）で 360・390px の 100% に 2行になる。2行に収まり省略はされない。これより長い名前が入ると 3行目が省略され、全文を読む手段は無い（title 属性なし）。連盟プロの最長（6字）は 1行
- houou/forecast の予想の表の名前（`td.mj-fc-name`）は、連盟プロの最長（7字）で 360px に 2行になる（折り返してよい部品）
- 200% の最強戦の行（`span.mj-saikyo-n-name`）は、連盟プロ以外の 12字の名前が 2字ずつ 6行になる（折り返しで崩れではない）

#### 未測定にしたもの

- start/ の候補（入力欄が閉じた面の中）、live/ の候補（打ち込んでも候補が出なかった）、トップの誕生日・お気に入りの予定の名前（日付と保存した★に依る）
- ouka・jwrc・wrcr の players の候補（houou/players と同じ部品・同じ作り）
- race の名前は開いたときの期だけ（連盟プロ以外が出る古い期は開いていない。連盟プロ以外の race の最長は 6字・98.3px で、開いた期の連盟プロの最長 7字・113.9px より短い）
- pro/<x> の成績など JS が描く数値の両端、文字の大きさ 150%、iPhone の実機（Safari）

#### 手順2の表（名前が出る部品、59件）

| # | 出どころ | 型 | 部品 | 1行か折り返しか | 群 | 型のページ数 | 名前の出るページ数 | 名前の数（連盟プロ / 以外） |
|---|---|---|---|---|---|---|---|---|
| 1 | 静的 | exam/<x> | span.mj-saikyo-name | 2行まで（3行目から省略） | 連盟プロだけ | 13 | 11 | 17 / 0 |
| 2 | 静的 | exam/index.html | span.mj-video-card-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 17 / 0 |
| 3 | 静的 | houou/ranking/<x>/index.html | a.mj-houou-rank-name | 折り返し可 | 連盟プロだけ | 8 | 8 | 293 / 0 |
| 4 | 静的 | houou/ranking/total/index.html | a.mj-houou-rank-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 100 / 0 |
| 5 | 静的 | index.html | span.mj-houou-card-title | 折り返し可 | 連盟プロだけ | 1 | 1 | 19 / 0 |
| 6 | 静的 | index.html | span.mj-top-face-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 37 / 0 |
| 7 | 静的 | jwrc/ranking/<x>/index.html | a.mj-houou-rank-name | 折り返し可 | 連盟プロだけ | 8 | 8 | 115 / 0 |
| 8 | 静的 | jwrc/ranking/total/index.html | a.mj-houou-rank-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 50 / 0 |
| 9 | 静的 | live/<x>/<x>/<x> | span.mj-saikyo-name | 2行まで（3行目から省略） | 両方 | 971 | 971 | 474 / 240 |
| 10 | 静的 | mtsuku/<x> | h1.mj-video-hero-player | 折り返し可 | 両方 | 61 | 61 | 28 / 22 |
| 11 | 静的 | mtsuku/<x> | span.mj-video-prevnext-title | 折り返し可 | 両方 | 61 | 61 | 28 / 22 |
| 12 | 静的 | mtsuku/<x> | span.mj-saikyo-name | 2行まで（3行目から省略） | 両方 | 61 | 61 | 53 / 51 |
| 13 | 静的 | mtsuku/<x> | span.mj-video-card-name | 折り返し可 | 両方 | 61 | 22 | 7 / 4 |
| 14 | 静的 | mtsuku/index.html | h2.mj-video-hero-player | 折り返し可 | 連盟プロだけ | 1 | 1 | 1 / 0 |
| 15 | 静的 | mtsuku/index.html | span.mj-video-card-name | 折り返し可 | 両方 | 1 | 1 | 28 / 22 |
| 16 | 静的 | ouka/ranking/<x>/index.html | a.mj-houou-rank-name | 折り返し可 | 連盟プロだけ | 7 | 7 | 86 / 0 |
| 17 | 静的 | ouka/ranking/total/index.html | a.mj-houou-rank-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 50 / 0 |
| 18 | 静的 | pro/<x>/index.html | h1.mj-pro-name | 折り返し可 | 連盟プロだけ | 1098 | 1098 | 1098 / 0 |
| 19 | 静的 | pro/index.html | span.mj-pro-row-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 1098 / 0 |
| 20 | 静的 | pro/<x>/index.html | p.mj-pro-sub | 折り返し可 | 連盟プロだけ | 1098 | 6 | 6 / 0 |
| 21 | 静的 | quiz/<x>/index.html | button.mj-quiz-choice | 折り返し可 | 両方 | 16 | 16 | 31 / 20 |
| 22 | 静的 | r/index.html | h1.ryoei-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 1 / 0 |
| 23 | 静的 | saikyo/<x>/<x> | span.mj-saikyo-name | 2行まで（3行目から省略） | 両方 | 891 | 666 | 161 / 310 |
| 24 | 静的 | saikyo/<x>/<x> | span.mj-saikyo-n-name | 折り返し可 | 両方 | 891 | 225 | 158 / 304 |
| 25 | 静的 | saikyo/<x>/index.html | span.mj-saikyo-n-name | 折り返し可 | 両方 | 16 | 16 | 53 / 73 |
| 26 | 静的 | saikyo/ranking/<x>/index.html | a.mj-houou-rank-name | 折り返し可 | 両方 | 6 | 6 | 36 / 44 |
| 27 | 静的 | saikyo/vs/index.html | span.mj-saikyo-n-unit | 折り返し可 | 両方 | 1 | 1 | 14 / 10 |
| 28 | 静的 | saikyo/years/index.html | span.mj-saikyo-n-name | 折り返し可 | 両方 | 1 | 1 | 6 / 7 |
| 29 | 静的 | study/<x> | span.mj-saikyo-name | 2行まで（3行目から省略） | 連盟プロだけ | 40 | 40 | 9 / 0 |
| 30 | 静的 | study/index.html | span.mj-video-card-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 7 / 0 |
| 31 | 静的 | title/<x>/<x> | span.mj-saikyo-n-name | 折り返し可 | 両方 | 366 | 366 | 298 / 285 |
| 32 | 静的 | title/<x>/index.html | span.mj-saikyo-n-name | 折り返し可 | 両方 | 21 | 21 | 119 / 82 |
| 33 | 静的 | title/index.html | span.mj-title-holder-name | 2行まで（3行目から省略） | 両方 | 1 | 1 | 16 / 2 |
| 34 | 静的 | wayhome/<x> | span.mj-video-prevnext-title | 折り返し可 | 連盟プロだけ | 46 | 46 | 31 / 0 |
| 35 | 静的 | wayhome/<x> | span.mj-video-card-name | 折り返し可 | 連盟プロだけ | 46 | 21 | 7 / 0 |
| 36 | 静的 | wayhome/<x> | h1.mj-video-hero-player>a | 折り返し可 | 連盟プロだけ | 46 | 2 | 1 / 0 |
| 37 | 静的 | wayhome/index.html | h2.mj-video-hero-player | 折り返し可 | 連盟プロだけ | 1 | 1 | 1 / 0 |
| 38 | 静的 | wayhome/index.html | span.mj-video-card-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 31 / 0 |
| 39 | 静的 | wrcr/ranking/<x>/index.html | a.mj-houou-rank-name | 折り返し可 | 連盟プロだけ | 8 | 8 | 89 / 0 |
| 40 | 静的 | wrcr/ranking/total/index.html | a.mj-houou-rank-name | 折り返し可 | 連盟プロだけ | 1 | 1 | 50 / 0 |
| 41 | JS | pro/index.html | span.mj-houou-suggest-name（候補） | 折り返し可 | 連盟プロだけ | 1 | 測った | — |
| 42 | JS | pro/compare/index.html | span.mj-houou-suggest-name（候補） | 折り返し可 | 連盟プロだけ | 1 | 測った | — |
| 43 | JS | calendar/index.html | span.mj-houou-card-title（選手の候補） | 折り返し可 | 連盟プロだけ | 1 | 測った | — |
| 44 | JS | start/index.html | span.mj-houou-suggest-name（候補） | ? | 連盟プロだけ | 1 | 未測定（入力欄が閉じた面の中） | — |
| 45 | JS | live/index.html | span.mj-houou-suggest-name（候補） | ? | 連盟プロだけ | 1 | 未測定（候補が出なかった） | — |
| 46 | JS | houou/players/index.html | span.mj-houou-suggest-name（候補） | 折り返し可 | 連盟プロだけ | 1 | 測った | — |
| 47 | JS | houou/forecast/index.html | span.mj-houou-suggest-name（候補） | 折り返し可 | 連盟プロだけ | 1 | 測った | — |
| 48 | JS | ouka・jwrc・wrcr の players | span.mj-houou-suggest-name（候補） | 折り返し可 | 連盟プロだけ | 3 | houou/players と同じ部品・同じ作り（測っていない） | — |
| 49 | JS | saikyo/players/index.html | span.mj-houou-suggest-name（候補） | 折り返し可 | 両方 | 1 | 測った | — |
| 50 | JS | saikyo/vs/index.html | [role=option]（候補） | 折り返し可 | 両方 | 1 | 測った | — |
| 51 | JS | houou・ouka・jwrc・wrcr の players | h2.mj-houou-name（個人成績の見出し） | 折り返し可 | 連盟プロだけ | 4 | 測った | — |
| 52 | JS | saikyo/players/index.html | h2.mj-houou-name | 折り返し可 | 両方 | 1 | 測った | — |
| 53 | JS | houou・ouka・jwrc・wrcr の race | span.mj-race-name | 折り返し可 | 両方 | 4 | 開いたときの期だけ測った | — |
| 54 | JS | houou/forecast/index.html | span.mj-race-name（td.mj-fc-name） | 折り返し可 | 両方 | 1 | 測った | — |
| 55 | JS | pro/compare/index.html | span.mj-saikyo-n-vs-name | 折り返し可 | 連盟プロだけ | 1 | 測った | — |
| 56 | JS | saikyo/vs/index.html | span.mj-saikyo-n-vs-name | 折り返し可 | 両方 | 1 | 測った | — |
| 57 | JS | title/index.html | span.mj-saikyo-n-name（検索の結果） | 折り返し可 | 両方 | 1 | 測った | — |
| 58 | JS | index.html | top.js の誕生日・お気に入りの予定の名前 | ? | 連盟プロだけ | 1 | 未測定（日付と保存した★に依る） | — |
| 59 | JS | quiz/index.html | button.mj-quiz-choice（quiz.js） | 折り返し可 | 両方 | 1 | quiz/<x> の同じ部品で測った | — |

#### 手順3の表（256件）

「幅」の「2字体」は IPA P ゴシックと WenQuanYi Zen Hei。「崩れ1〜8」は上の「崩れの中身」の番号。直し方の案は報告の「直す候補」に崩れの番号ごとに書いた。

| # | 項目 | 群 | 値の種類と長さ | ページの型 | 部品 | 幅 | 崩れの有無と中身 |
|---|---|---|---|---|---|---|---|
| 1 | 人の名前 | 連盟プロ | 最長 5字・81.1px | exam/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 2 | 人の名前 | 連盟プロ | 最短 2字・32px | exam/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 3 | 人の名前 | 連盟プロ | 最長 5字・81.1px | exam/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 4 | 人の名前 | 連盟プロ | 最短 2字・32px | exam/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 5 | 人の名前 | 連盟プロ | 最長 7字・113.9px | houou/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 6 | 人の名前 | 連盟プロ | 最短 2字・32px | houou/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 7 | 人の名前 | 連盟プロ | 最長 7字・113.9px | houou/ranking/total/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 8 | 人の名前 | 連盟プロ | 最短 3字・48px | houou/ranking/total/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 9 | 人の名前 | 連盟プロ | 最長 6字・97.5px | index.html | span.mj-houou-card-title | 360・390 × 100・200%（2字体） | なし |
| 10 | 人の名前 | 連盟プロ | 最短 3字・48px | index.html | span.mj-houou-card-title | 360・390 × 100・200%（2字体） | なし |
| 11 | 人の名前 | 連盟プロ | 最長 5字・81.1px | index.html | span.mj-top-face-name | 360・390 × 100・200%（2字体） | なし |
| 12 | 人の名前 | 連盟プロ | 最短 2字・32px | index.html | span.mj-top-face-name | 360・390 × 100・200%（2字体） | なし |
| 13 | 人の名前 | 連盟プロ | 最長 6字・97.5px | jwrc/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 14 | 人の名前 | 連盟プロ | 最短 2字・32px | jwrc/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 15 | 人の名前 | 連盟プロ | 最長 6字・97.5px | jwrc/ranking/total/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 16 | 人の名前 | 連盟プロ | 最短 3字・48px | jwrc/ranking/total/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 17 | 人の名前 | 連盟プロ | 最長 6字・98.3px | live/<x>/<x>/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 18 | 人の名前 | 連盟プロ | 最短 2字・32px | live/<x>/<x>/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 19 | 人の名前 | 連盟プロ以外 | 最長 17字・145.5px | live/<x>/<x>/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし（100% で2行に折り返す。2行までの部品で収まる） |
| 20 | 人の名前 | 連盟プロ以外 | 最短 1字・16px | live/<x>/<x>/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 21 | 人の名前 | 連盟プロ | 最長 5字・81.1px | mtsuku/<x> | h1.mj-video-hero-player | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 22 | 人の名前 | 連盟プロ | 最短 3字・48px | mtsuku/<x> | h1.mj-video-hero-player | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 23 | 人の名前 | 連盟プロ以外 | 最長 6字・97.5px | mtsuku/<x> | h1.mj-video-hero-player | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 24 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | mtsuku/<x> | h1.mj-video-hero-player | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 25 | 人の名前 | 連盟プロ | 最長 5字・81.1px | mtsuku/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 26 | 人の名前 | 連盟プロ | 最短 3字・48px | mtsuku/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 27 | 人の名前 | 連盟プロ以外 | 最長 6字・97.5px | mtsuku/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 28 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | mtsuku/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 29 | 人の名前 | 連盟プロ | 最長 5字・81.1px | mtsuku/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 30 | 人の名前 | 連盟プロ | 最短 3字・48px | mtsuku/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 31 | 人の名前 | 連盟プロ以外 | 最長 5字・81.1px | mtsuku/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 32 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | mtsuku/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 33 | 人の名前 | 連盟プロ | 最長 5字・80px | mtsuku/<x> | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 34 | 人の名前 | 連盟プロ | 最短 3字・48px | mtsuku/<x> | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 35 | 人の名前 | 連盟プロ以外 | 最長 5字・80.4px | mtsuku/<x> | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 36 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | mtsuku/<x> | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 37 | 人の名前 | 連盟プロ | 最長 5字・80px | mtsuku/index.html | h2.mj-video-hero-player | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 38 | 人の名前 | 連盟プロ | 最短 5字・80px | mtsuku/index.html | h2.mj-video-hero-player | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 39 | 人の名前 | 連盟プロ | 最長 5字・81.1px | mtsuku/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 40 | 人の名前 | 連盟プロ | 最短 3字・48px | mtsuku/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 41 | 人の名前 | 連盟プロ以外 | 最長 6字・97.5px | mtsuku/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 42 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | mtsuku/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 43 | 人の名前 | 連盟プロ | 最長 5字・81.1px | ouka/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 44 | 人の名前 | 連盟プロ | 最短 2字・32px | ouka/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 45 | 人の名前 | 連盟プロ | 最長 5字・81.1px | ouka/ranking/total/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 46 | 人の名前 | 連盟プロ | 最短 2字・32px | ouka/ranking/total/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 47 | 人の名前 | 連盟プロ | 最長 11字・137.8px | pro/<x>/index.html | h1.mj-pro-name | 360・390 × 100・200%（2字体） | なし |
| 48 | 人の名前 | 連盟プロ | 最短 2字・32px | pro/<x>/index.html | h1.mj-pro-name | 360・390 × 100・200%（2字体） | なし |
| 49 | 人の名前 | 連盟プロ | 最長 11字・137.8px | pro/index.html | span.mj-pro-row-name | 360・390 × 100・200%（2字体） | 名前はなし（200% の並べ替え・チップのはみ出しは崩れ3） |
| 50 | 人の名前 | 連盟プロ | 最短 2字・32px | pro/index.html | span.mj-pro-row-name | 360・390 × 100・200%（2字体） | 名前はなし（200% の並べ替え・チップのはみ出しは崩れ3） |
| 51 | 人の名前 | 連盟プロ | 最長 6字・98.3px | pro/<x>/index.html | p.mj-pro-sub | 360・390 × 100・200%（2字体） | なし |
| 52 | 人の名前 | 連盟プロ | 最短 3字・49.1px | pro/<x>/index.html | p.mj-pro-sub | 360・390 × 100・200%（2字体） | なし |
| 53 | 人の名前 | 連盟プロ | 最長 5字・80px | quiz/<x>/index.html | button.mj-quiz-choice | 360・390 × 100・200%（2字体） | なし |
| 54 | 人の名前 | 連盟プロ | 最短 3字・48px | quiz/<x>/index.html | button.mj-quiz-choice | 360・390 × 100・200%（2字体） | なし |
| 55 | 人の名前 | 連盟プロ以外 | 最長 4字・64px | quiz/<x>/index.html | button.mj-quiz-choice | 360・390 × 100・200%（2字体） | なし |
| 56 | 人の名前 | 連盟プロ以外 | 最短 5字・42.9px | quiz/<x>/index.html | button.mj-quiz-choice | 360・390 × 100・200%（2字体） | なし |
| 57 | 人の名前 | 連盟プロ | 最長 4字・64px | r/index.html | h1.ryoei-name | 360・390 × 100・200%（2字体） | 名前はなし（200% の数字のはみ出しは崩れ8） |
| 58 | 人の名前 | 連盟プロ | 最短 4字・64px | r/index.html | h1.ryoei-name | 360・390 × 100・200%（2字体） | 名前はなし（200% の数字のはみ出しは崩れ8） |
| 59 | 人の名前 | 連盟プロ | 最長 6字・97.5px | saikyo/<x>/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 60 | 人の名前 | 連盟プロ | 最短 2字・32px | saikyo/<x>/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 61 | 人の名前 | 連盟プロ以外 | 最長 12字・189.1px | saikyo/<x>/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし（100% で2行に折り返す。2行までの部品で収まる） |
| 62 | 人の名前 | 連盟プロ以外 | 最短 3字・25.9px | saikyo/<x>/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 63 | 人の名前 | 連盟プロ | 最長 6字・97.5px | saikyo/<x>/<x> | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 64 | 人の名前 | 連盟プロ | 最短 2字・32px | saikyo/<x>/<x> | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 65 | 人の名前 | 連盟プロ以外 | 最長 12字・189.1px | saikyo/<x>/<x> | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 66 | 人の名前 | 連盟プロ以外 | 最短 3字・25.9px | saikyo/<x>/<x> | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 67 | 人の名前 | 連盟プロ | 最長 5字・81.1px | saikyo/<x>/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 68 | 人の名前 | 連盟プロ | 最短 2字・32px | saikyo/<x>/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 69 | 人の名前 | 連盟プロ以外 | 最長 6字・97.9px | saikyo/<x>/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 70 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | saikyo/<x>/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 71 | 人の名前 | 連盟プロ | 最長 5字・81.1px | saikyo/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 72 | 人の名前 | 連盟プロ | 最短 3字・48px | saikyo/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 73 | 人の名前 | 連盟プロ以外 | 最長 6字・97.5px | saikyo/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 74 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | saikyo/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 75 | 人の名前 | 連盟プロ | 最長 5字・81.1px | saikyo/vs/index.html | span.mj-saikyo-n-unit | 360・390 × 100・200%（2字体） | なし |
| 76 | 人の名前 | 連盟プロ | 最短 3字・48px | saikyo/vs/index.html | span.mj-saikyo-n-unit | 360・390 × 100・200%（2字体） | なし |
| 77 | 人の名前 | 連盟プロ以外 | 最長 4字・64.8px | saikyo/vs/index.html | span.mj-saikyo-n-unit | 360・390 × 100・200%（2字体） | なし |
| 78 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | saikyo/vs/index.html | span.mj-saikyo-n-unit | 360・390 × 100・200%（2字体） | なし |
| 79 | 人の名前 | 連盟プロ | 最長 5字・80px | saikyo/years/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 80 | 人の名前 | 連盟プロ | 最短 3字・48px | saikyo/years/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 81 | 人の名前 | 連盟プロ以外 | 最長 4字・64px | saikyo/years/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 82 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | saikyo/years/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 83 | 人の名前 | 連盟プロ | 最長 5字・80px | study/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 84 | 人の名前 | 連盟プロ | 最短 2字・32px | study/<x> | span.mj-saikyo-name | 360・390 × 100・200%（2字体） | なし |
| 85 | 人の名前 | 連盟プロ | 最長 5字・80px | study/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 86 | 人の名前 | 連盟プロ | 最短 2字・32px | study/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 87 | 人の名前 | 連盟プロ | 最長 6字・98.3px | title/<x>/<x> | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 88 | 人の名前 | 連盟プロ | 最短 2字・32px | title/<x>/<x> | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 89 | 人の名前 | 連盟プロ以外 | 最長 17字・129.7px | title/<x>/<x> | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 90 | 人の名前 | 連盟プロ以外 | 最短 2字・32.8px | title/<x>/<x> | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 91 | 人の名前 | 連盟プロ | 最長 6字・97.5px | title/<x>/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 92 | 人の名前 | 連盟プロ | 最短 2字・32px | title/<x>/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 93 | 人の名前 | 連盟プロ以外 | 最長 6字・97.1px | title/<x>/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 94 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | title/<x>/index.html | span.mj-saikyo-n-name | 360・390 × 100・200%（2字体） | なし |
| 95 | 人の名前 | 連盟プロ | 最長 5字・81.1px | title/index.html | span.mj-title-holder-name | 360・390 × 100・200%（2字体） | なし |
| 96 | 人の名前 | 連盟プロ | 最短 3字・48px | title/index.html | span.mj-title-holder-name | 360・390 × 100・200%（2字体） | なし |
| 97 | 人の名前 | 連盟プロ以外 | 最長 4字・64px | title/index.html | span.mj-title-holder-name | 360・390 × 100・200%（2字体） | なし |
| 98 | 人の名前 | 連盟プロ以外 | 最短 3字・48px | title/index.html | span.mj-title-holder-name | 360・390 × 100・200%（2字体） | なし |
| 99 | 人の名前 | 連盟プロ | 最長 5字・80.8px | wayhome/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 100 | 人の名前 | 連盟プロ | 最短 2字・32px | wayhome/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 101 | 人の名前 | 連盟プロ | 最長 5字・80.8px | wayhome/<x> | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 102 | 人の名前 | 連盟プロ | 最短 3字・48px | wayhome/<x> | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 103 | 人の名前 | 連盟プロ | 最長 4字・64px | wayhome/<x> | h1.mj-video-hero-player>a | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 104 | 人の名前 | 連盟プロ | 最短 4字・64px | wayhome/<x> | h1.mj-video-hero-player>a | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 105 | 人の名前 | 連盟プロ | 最長 4字・64px | wayhome/index.html | h2.mj-video-hero-player | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 106 | 人の名前 | 連盟プロ | 最短 4字・64px | wayhome/index.html | h2.mj-video-hero-player | 360・390 × 100・200%（2字体） | 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる） |
| 107 | 人の名前 | 連盟プロ | 最長 5字・80.8px | wayhome/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 108 | 人の名前 | 連盟プロ | 最短 2字・32px | wayhome/index.html | span.mj-video-card-name | 360・390 × 100・200%（2字体） | なし |
| 109 | 人の名前 | 連盟プロ | 最長 5字・81.9px | wrcr/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 110 | 人の名前 | 連盟プロ | 最短 2字・32px | wrcr/ranking/<x>/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 111 | 人の名前 | 連盟プロ | 最長 5字・81.1px | wrcr/ranking/total/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 112 | 人の名前 | 連盟プロ | 最短 2字・32px | wrcr/ranking/total/index.html | a.mj-houou-rank-name | 360・390 × 100・200%（2字体） | なし |
| 113 | 人の名前（JS） | 連盟プロ | 最長 11字・137.8px | pro/compare | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 114 | 人の名前（JS） | 連盟プロ | 最長 11字・137.8px | pro/index | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 115 | 人の名前（JS） | 連盟プロ | 最長 7字・113.9px | houou/players | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 116 | 人の名前（JS） | 連盟プロ | 最長 7字・113.9px | houou/forecast | 候補の名前 | 360・390 × 100・200%（2字体） | 名前はなし（200% の表のはみ出しは崩れ2） |
| 117 | 人の名前（JS） | 連盟プロ | 最長 6字・97.5px | saikyo/players | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 118 | 人の名前（JS） | 連盟プロ | 最長 6字・97.5px | saikyo/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 119 | 人の名前（JS） | 連盟プロ | 最長 6字・98.3px | title/index.html | span.mj-saikyo-n-name（検索の結果） | 360・390 × 100・200%（2字体） | なし |
| 120 | 人の名前（JS） | 連盟プロ以外 | 最長 12字・189.1px | saikyo/players | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 121 | 人の名前（JS） | 連盟プロ以外 | 最長 12字・189.1px | saikyo/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 122 | 人の名前（JS） | 連盟プロ以外 | 最長 17字・129.7px | title/index.html | span.mj-saikyo-n-name（検索の結果） | 360・390 × 100・200%（2字体） | なし |
| 123 | 人の名前（JS） | 連盟プロ | 最長 7字・113.9px | houou/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 124 | 人の名前（JS） | 連盟プロ | 最長 6字・98.3px | ouka/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 125 | 人の名前（JS） | 連盟プロ | 最長 7字・113.9px | jwrc/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 126 | 人の名前（JS） | 連盟プロ | 最長 7字・113.9px | wrcr/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 127 | 人の名前（JS） | 連盟プロ | 最長 7字・113.9px | houou/forecast | td.mj-fc-name | 360・390 × 100・200%（2字体） | なし（360px で2行に折り返す。折り返してよい部品） |
| 128 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | pro/compare | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 129 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | pro/index | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 130 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | houou/players | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 131 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | houou/forecast | 候補の名前 | 360・390 × 100・200%（2字体） | 名前はなし（200% の表のはみ出しは崩れ2） |
| 132 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | saikyo/players | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 133 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | saikyo/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 134 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | title/index.html | span.mj-saikyo-n-name（検索の結果） | 360・390 × 100・200%（2字体） | なし |
| 135 | 人の名前（JS） | 連盟プロ以外 | 最短 3字・25.9px | saikyo/players | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 136 | 人の名前（JS） | 連盟プロ以外 | 最短 3字・25.9px | saikyo/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 137 | 人の名前（JS） | 連盟プロ以外 | 最短 2字・32.8px | title/index.html | span.mj-saikyo-n-name（検索の結果） | 360・390 × 100・200%（2字体） | なし |
| 138 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | houou/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 139 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | ouka/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 140 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | jwrc/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 141 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | wrcr/players | h2.mj-houou-name | 360・390 × 100・200%（2字体） | なし |
| 142 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | houou/forecast | td.mj-fc-name | 360・390 × 100・200%（2字体） | 名前はなし（200% の表のはみ出しは崩れ2） |
| 143 | 人の名前（JS） | 連盟プロ以外 | 最長 12字・189.1px | saikyo/vs | span.mj-saikyo-n-vs-name | 360・390 × 100・200%（2字体） | なし |
| 144 | 人の名前（JS） | 連盟プロ | 最長 6字・97.5px | saikyo/vs | span.mj-saikyo-n-vs-name | 360・390 × 100・200%（2字体） | なし |
| 145 | 人の名前（JS） | 連盟プロ | 最長 11字・137.8px | pro/compare | span.mj-saikyo-n-vs-name | 360・390 × 100・200%（2字体） | なし |
| 146 | 人の名前（JS） | 連盟プロ以外 | 最長 12字・189.1px | saikyo/vs | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 147 | 人の名前（JS） | 連盟プロ | 最長 6字・97.5px | saikyo/vs | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 148 | 人の名前（JS） | 連盟プロ | 最長 11字・137.8px | calendar | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 149 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | saikyo/vs | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 150 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | pro/compare | span.mj-saikyo-n-vs-name | 360・390 × 100・200%（2字体） | なし |
| 151 | 人の名前（JS） | 連盟プロ以外 | 最短 3字・25.9px | saikyo/vs | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 152 | 人の名前（JS） | 連盟プロ | 最短 2字・32px | calendar | 候補の名前 | 360・390 × 100・200%（2字体） | なし |
| 153 | 大会名・番組の題 | — | 最短 26字 | exam/<x> | div.mj-video-hero-title | 360・390 × 100・200%（2字体） | なし（背景の写真に重ねる作り） |
| 154 | 大会名・番組の題 | — | 最長 47字 | exam/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 155 | 大会名・番組の題 | — | 最長 47字 | exam/<x> | div.mj-video-hero-title | 360・390 × 100・200%（2字体） | なし（背景の写真に重ねる作り） |
| 156 | 大会名・番組の題 | — | 最短 26字 | exam/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 157 | 大会名・番組の題 | — | 最長 47字 | exam/index.html | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 158 | 大会名・番組の題 | — | 最短 26字 | exam/index.html | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 159 | 大会名・番組の題 | — | 最長 26字 | houou/ranking/<x>/index.html | h1.mj-race-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 160 | 大会名・番組の題 | — | 最短 24字 | houou/ranking/<x>/index.html | h1.mj-race-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 161 | 数値 | — | 最長 3字 | houou/ranking/<x>/index.html | td.mj-houou-rank-no | 360・390 × 100・200%（2字体） | なし |
| 162 | 数値 | — | 最短 1字 | houou/ranking/<x>/index.html | td.mj-houou-rank-no | 360・390 × 100・200%（2字体） | なし |
| 163 | 数値 | — | 最長 6字 | houou/ranking/<x>/index.html | td.mj-houou-rank-value | 360・390 × 100・200%（2字体） | なし（右寄せのセルで右の余白0は作りのとおり。切れ・はみ出しなし） |
| 164 | 数値 | — | 最短 2字 | houou/ranking/<x>/index.html | td.mj-houou-rank-value | 360・390 × 100・200%（2字体） | なし（右寄せのセルで右の余白0は作りのとおり。切れ・はみ出しなし） |
| 165 | 数値 | — | 最長 7字 | houou/ranking/total/index.html | td.mj-houou-rank-value | 360・390 × 100・200%（2字体） | なし（右寄せのセルで右の余白0は作りのとおり。切れ・はみ出しなし） |
| 166 | 数値 | — | 最短 6字 | houou/ranking/total/index.html | td.mj-houou-rank-value | 360・390 × 100・200%（2字体） | なし（右寄せのセルで右の余白0は作りのとおり。切れ・はみ出しなし） |
| 167 | 大会名・番組の題 | — | 最長 75字 | index.html | span.mj-houou-card-title | 360・390 × 100・200%（2字体） | なし |
| 168 | 大会名・番組の題 | — | 最短 12字 | index.html | span.mj-houou-card-title | 360・390 × 100・200%（2字体） | 崩れ6（200% で予定のカードの題が右で切れる） |
| 169 | 大会名・番組の題 | — | 最長 16字 | live/<x>/<x> | h1.mj-saikyo-n-page-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 170 | 大会名・番組の題 | — | 最短 6字 | live/<x>/<x> | h1.mj-saikyo-n-page-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 171 | 大会名・番組の題 | — | 最長 27字 | live/<x>/<x>/<x> | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 172 | 大会名・番組の題 | — | 最短 2字 | live/<x>/<x>/<x> | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 173 | 数値 | — | 最長 4字 | live/<x>/index.html | span.mj-live-n-label | 360・390 × 100・200%（2字体） | なし |
| 174 | 数値 | — | 最短 3字 | live/<x>/index.html | span.mj-live-n-label | 360・390 × 100・200%（2字体） | なし |
| 175 | 大会名・番組の題 | — | 最長 22字 | mtsuku/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 176 | 大会名・番組の題 | — | 最短 7字 | mtsuku/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 177 | 大会名・番組の題 | — | 最長 18字 | mtsuku/index.html | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 178 | 大会名・番組の題 | — | 最短 3字 | mtsuku/index.html | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 179 | 大会名・番組の題 | — | 最長 75字 | pro/<x>/index.html | span.mj-houou-card-title | 360・390 × 100・200%（2字体） | 崩れ5（200% で読み上げ用の文字が右へ押し出され、ページが横に 36〜81px 送れる） |
| 180 | 大会名・番組の題 | — | 最短 3字 | pro/<x>/index.html | span.mj-houou-card-title | 360・390 × 100・200%（2字体） | なし |
| 181 | 大会名・番組の題 | — | 最長 32字 | saikyo/<x>/<x> | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし（横に送る列の中で画面の右へ出る。送れば読める） |
| 182 | 大会名・番組の題 | — | 最短 2字 | saikyo/<x>/<x> | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 183 | 大会名・番組の題 | — | 最長 41字 | saikyo/<x>/<x> | h1.mj-saikyo-n-page-title | 360・390 × 100・200%（2字体） | なし |
| 184 | 大会名・番組の題 | — | 最短 13字 | saikyo/<x>/<x> | h1.mj-saikyo-n-page-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 185 | 大会名・番組の題 | — | 最長 8字 | saikyo/<x>/<x> | h2.mj-saikyo-n-table-title | 360・390 × 100・200%（2字体） | なし |
| 186 | 数値 | — | 最長 1字 | saikyo/<x>/<x> | span.mj-saikyo-n-rank | 360・390 × 100・200%（2字体） | なし |
| 187 | 数値 | — | 最短 1字 | saikyo/<x>/<x> | span.mj-saikyo-n-rank | 360・390 × 100・200%（2字体） | なし |
| 188 | 大会名・番組の題 | — | 最短 2字 | saikyo/<x>/<x> | h2.mj-saikyo-n-table-title | 360・390 × 100・200%（2字体） | なし |
| 189 | 大会名・番組の題 | — | 最長 32字 | saikyo/<x>/index.html | span.mj-saikyo-n-title-text | 360・390 × 100・200%（2字体） | なし |
| 190 | 大会名・番組の題 | — | 最短 3字 | saikyo/<x>/index.html | span.mj-saikyo-n-title-text | 360・390 × 100・200%（2字体） | なし |
| 191 | 大会名・番組の題 | — | 最長 32字 | saikyo/ranking/<x>/index.html | h1.mj-race-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 192 | 大会名・番組の題 | — | 最短 29字 | saikyo/ranking/<x>/index.html | h1.mj-race-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 193 | 大会名・番組の題 | — | 最長 6字 | study/index.html | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 194 | 大会名・番組の題 | — | 最短 6字 | study/index.html | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 195 | 大会名・番組の題 | — | 最長 31字 | title/<x>/<x> | h1.mj-saikyo-n-page-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 196 | 大会名・番組の題 | — | 最短 16字 | title/<x>/<x> | h1.mj-saikyo-n-page-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 197 | 大会名・番組の題 | — | 最長 6字 | title/<x>/<x> | span.mj-title-video-tag | 360・390 × 100・200%（2字体） | なし |
| 198 | 大会名・番組の題 | — | 最短 1字 | title/<x>/<x> | span.mj-title-video-tag | 360・390 × 100・200%（2字体） | なし |
| 199 | 大会名・番組の題 | — | 最長 27字 | title/<x>/index.html | h1.mj-saikyo-n-page-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 200 | 大会名・番組の題 | — | 最短 12字 | title/<x>/index.html | h1.mj-saikyo-n-page-title | 360・390 × 100・200%（2字体） | なし（パンくずのリンクの箱との重なりの判定に当たったが、画像で離れていた） |
| 201 | 大会名・番組の題 | — | 最長 12字 | title/index.html | span.mj-title-holder-taikai | 360・390 × 100・200%（2字体） | なし |
| 202 | 大会名・番組の題 | — | 最短 3字 | title/index.html | span.mj-title-holder-taikai | 360・390 × 100・200%（2字体） | なし |
| 203 | 大会名・番組の題 | — | 最長 21字 | wayhome/<x> | div.mj-video-hero-title | 360・390 × 100・200%（2字体） | なし（背景の写真に重ねる作り） |
| 204 | 大会名・番組の題 | — | 最短 9字 | wayhome/<x> | div.mj-video-hero-title | 360・390 × 100・200%（2字体） | なし（背景の写真に重ねる作り） |
| 205 | 大会名・番組の題 | — | 最長 21字 | wayhome/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 206 | 大会名・番組の題 | — | 最短 9字 | wayhome/<x> | span.mj-video-prevnext-title | 360・390 × 100・200%（2字体） | なし |
| 207 | 大会名・番組の題 | — | 最長 17字 | wayhome/index.html | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 208 | 大会名・番組の題 | — | 最短 6字 | wayhome/index.html | span.mj-video-card-title | 360・390 × 100・200%（2字体） | なし |
| 209 | 一覧の件数 | — | 最多 4件 | exam/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 210 | 一覧の件数 | — | 最少 1件 | exam/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 211 | 一覧の件数 | — | 最多 7件 | index.html | ul/ol.mj-top-faces | 360・390 × 100・200%（2字体） | 崩れ6（200% で予定のカードの題が右で切れる） |
| 212 | 一覧の件数 | — | 最少 1件 | index.html | ul/ol.mj-top-faces | 360・390 × 100・200%（2字体） | 崩れ6（200% で予定のカードの題が右で切れる） |
| 213 | 一覧の件数 | — | 最多 5件 | live/<x>/<x> | ul/ol.mj-saikyo-n-match | 360・390 × 100・200%（2字体） | 崩れ7（360px・200% で日付が › に重なり右で切れる） |
| 214 | 一覧の件数 | — | 最少 1件 | live/<x>/<x> | ul/ol.mj-saikyo-n-match | 360・390 × 100・200%（2字体） | 崩れ7（360px・200% で日付が › に重なり右で切れる） |
| 215 | 一覧の件数 | — | 最多 30件 | live/<x>/<x>/<x> | ul/ol.mj-live-grid | 360・390 × 100・200%（2字体） | なし |
| 216 | 一覧の件数 | — | 最少 1件 | live/<x>/<x>/<x> | ul/ol.mj-live-grid | 360・390 × 100・200%（2字体） | なし |
| 217 | 一覧の件数 | — | 最多 40件 | live/<x>/<x>/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 218 | 一覧の件数 | — | 最少 1件 | live/<x>/<x>/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 219 | 一覧の件数 | — | 最多 4件 | live/<x>/<x>/<x> | ul/ol.mj-video-track | 360・390 × 100・200%（2字体） | なし |
| 220 | 一覧の件数 | — | 最少 1件 | live/<x>/<x>/<x> | ul/ol.mj-video-track | 360・390 × 100・200%（2字体） | なし |
| 221 | 一覧の件数 | — | 最多 17件 | live/<x>/index.html | ul/ol.mj-saikyo-n-match | 360・390 × 100・200%（2字体） | 崩れ7（360px・200% で日付が › に重なり右で切れる） |
| 222 | 一覧の件数 | — | 最少 1件 | live/<x>/index.html | ul/ol.mj-saikyo-n-match | 360・390 × 100・200%（2字体） | 崩れ7（360px・200% で日付が › に重なり右で切れる） |
| 223 | 一覧の件数 | — | 最多 4件 | mtsuku/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 224 | 一覧の件数 | — | 最少 3件 | mtsuku/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 225 | 一覧の件数 | — | 最多 1件 | mtsuku/<x> | ul/ol.mj-video-track | 360・390 × 100・200%（2字体） | なし |
| 226 | 一覧の件数 | — | 最少 1件 | mtsuku/<x> | ul/ol.mj-video-track | 360・390 × 100・200%（2字体） | なし |
| 227 | 一覧の件数 | — | 最多 4件 | saikyo/<x>/<x> | ul/ol.mj-saikyo-n-rows | 360・390 × 100・200%（2字体） | なし |
| 228 | 一覧の件数 | — | 最少 4件 | saikyo/<x>/<x> | ul/ol.mj-saikyo-n-rows | 360・390 × 100・200%（2字体） | なし |
| 229 | 一覧の件数 | — | 最多 7件 | saikyo/<x>/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 230 | 一覧の件数 | — | 最少 1件 | saikyo/<x>/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 231 | 一覧の件数 | — | 最多 4件 | saikyo/<x>/<x> | ul/ol.mj-video-track | 360・390 × 100・200%（2字体） | なし |
| 232 | 一覧の件数 | — | 最少 1件 | saikyo/<x>/<x> | ul/ol.mj-video-track | 360・390 × 100・200%（2字体） | なし |
| 233 | 一覧の件数 | — | 最多 8件 | saikyo/<x>/index.html | ul/ol.mj-saikyo-n-rows | 360・390 × 100・200%（2字体） | なし |
| 234 | 一覧の件数 | — | 最少 1件 | saikyo/<x>/index.html | ul/ol.mj-saikyo-n-rows | 360・390 × 100・200%（2字体） | なし |
| 235 | 一覧の件数 | — | 最多 17件 | saikyo/<x>/index.html | ul/ol.mj-saikyo-n-sheet-list | 360・390 × 100・200%（2字体） | なし |
| 236 | 一覧の件数 | — | 最少 17件 | saikyo/<x>/index.html | ul/ol.mj-saikyo-n-sheet-list | 360・390 × 100・200%（2字体） | なし |
| 237 | 一覧の件数 | — | 最多 3件 | study/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 238 | 一覧の件数 | — | 最少 1件 | study/<x> | ul/ol.mj-saikyo-players | 360・390 × 100・200%（2字体） | なし |
| 239 | 一覧の件数 | — | 最多 5件 | title/<x>/<x> | ul/ol.mj-saikyo-n-match | 360・390 × 100・200%（2字体） | なし |
| 240 | 一覧の件数 | — | 最少 1件 | title/<x>/<x> | ul/ol.mj-saikyo-n-match | 360・390 × 100・200%（2字体） | なし |
| 241 | 一覧の件数 | — | 最多 14件 | title/<x>/<x> | ul/ol.mj-title-videos | 360・390 × 100・200%（2字体） | なし |
| 242 | 一覧の件数 | — | 最少 1件 | title/<x>/<x> | ul/ol.mj-title-videos | 360・390 × 100・200%（2字体） | なし |
| 243 | 一覧の件数 | — | 最多 52件 | title/<x>/index.html | ul/ol.mj-saikyo-n-match | 360・390 × 100・200%（2字体） | なし |
| 244 | 一覧の件数 | — | 最少 1件 | title/<x>/index.html | ul/ol.mj-saikyo-n-match | 360・390 × 100・200%（2字体） | なし |
| 245 | 一覧の件数 | — | 最多 21件 | title/index.html | ul/ol.mj-title-holders | 360・390 × 100・200%（2字体） | なし |
| 246 | 一覧の件数 | — | 最少 0件 | title/index.html | ul/ol.mj-title-holders | 360・390 × 100・200%（2字体） | なし |
| 247 | 一覧の件数 | — | 最多 5件 | wayhome/<x> | ul/ol.mj-video-track | 360・390 × 100・200%（2字体） | なし |
| 248 | 一覧の件数 | — | 最少 1件 | wayhome/<x> | ul/ol.mj-video-track | 360・390 × 100・200%（2字体） | なし |
| 249 | 任意の項目の欠け（写真） | 両方（mtsuku）・連盟プロだけ（wayhome） | X の写真が読めない（404） | mtsuku/<x>・mtsuku/index・wayhome/<x>・wayhome/index（104ページ） | a.mj-video-player-link > img.mj-video-player-photo | 360・390 × 100・200% | 崩れ1 |
| 250 | 任意の項目の欠け（写真） | 両方 | 写真が読めない（404） | 名前の部品のある全ページの型（上の表の静的の部品すべて） | 写真の部品 | 360・390 × 100・200%（2字体） | なし（崩れ1のほか） |
| 251 | 表の列（数値） | 両方 | 昇級・降級の確率の列 | houou/forecast/index.html | table.mj-fc-table | 360・390 × 200% | 崩れ2 |
| 252 | ボタン・チップ | 連盟プロだけ | 並べ替えのボタン・リーグのチップ | pro/index.html | button.mj-pro-sort・span.mj-houou-lgchip | 360・390 × 200% | 崩れ3 |
| 253 | 属性のチップ（所属・出身地など） | 連盟プロだけ | 最長 6字 | pro/<x>/index.html | a.mj-pro-chip | 360・390 × 100・200%（2字体） | 100%: なし。200%: 崩れ4 |
| 254 | 数値 | — | 数字で見る（3桁） | r/index.html | span.ryoei-fact-num | 360・390 × 100・200%（2字体） | 100%: なし。200%: 崩れ8 |
| 255 | 店名 | — | 最長 40字 | log/index.html（?store=） | h2.mj-log-shop-name | 360・390 × 100・200%（2字体） | なし（2行に折り返す） |
| 256 | 店名 | — | 最短 1字 | log/index.html（?shop=） | h2.mj-log-shop-name | 360・390 × 100・200%（2字体） | なし |

### 途中で直したこと（解決済み）

- `published_files()` に根の引数が要った。`pathlib.Path('.')` を渡した
- 名前の全体を集めるとき、値が None の項目で並べ替えが落ちた。文字列だけに絞った
- 動画の見出し・カードの名前を「名前だけの部品」にしたら、動画の題が連盟プロ以外の名前として数えられた。2つを「名前の混ざる部品」へ移した
- 最初の計測で、写真を読まない（外への要求を止めた）形にしたため、番組の見出しで写真が名前から離れた。写真を 1×1 の PNG で返す形に直して測り直し、404 を返す形を別に測って、崩れ1が写真の欠けのときだけ起きることを確かめた（選手の写真と背景のサムネイルを分けて 404 にし、選手の写真の方が元と確かめた）
- 重なりの判定が読み上げ用の文字の字の箱を拾った。その文字を外して測り直した
- `page.fill` が閉じた面の入力欄で 30 秒待ち続けた。5 秒で切り、出せないものは未測定にした
- 外の画像の取得を止めずに1回だけ hero の確かめを走らせ、pbs.twimg.com などへ数件の要求が出た（UA は mj-internal を含めた。本番には送っていない）。以降は外への要求をすべて止めた

### 既存の issue と既決（クローズ済みを含めて検索）

- REST の search/issues で「チップ」「文字の拡大」「200%」「写真 読み込み 失敗」「Xの写真」「はみ出し」「並べ替え ボタン」「最悪値」「長い名前」「字体」を検索した
- #411（open）: 写真の読み込み失敗の取りこぼし。コメントで、wayhome/ のヒーロー・動画のサムネイルに差し替えが無い件（G3-04）は範囲外とし #529 に入れたとある
- #529（open）: 新サイトの要件（画像失敗を含む）。G3-04 を含む
- #589（closed）: 文字を大きくしたときの /live の絞り込みのバー。崩れ7 とは別の部品
- #525（closed）: スマホの個別の崩れ（第3弾）。写真カードの文字を大きくしたときの形（is-text-large）はここで入った
- docs/decisions/live.md（2026-11-29、CHAT-1129-LVP-58）: 「番組の入口で、375px の端末を 200% にズームしたときに動画のカードが横にはみ出す件は直さない（200% にするのは稀）」
- docs/decisions/houou.md: 「字 200% で ⓘ が部門名にくっつく点は、直せれば直す（200% はまれなので、難しければそのままでよい）」
- docs/decisions/site-review.md: 「文字の拡大（150%・200%）で次の行に回る作りは崩れとみなさない」
- 最悪値の持ち方（名前の長さの基準）を決めた issue・既決は見つからなかった

### cloudflare へ入れる

- 報告のコミット（7e236c30cb）を push した後の再 fetch で、cloudflare が別のセッションのログ（CHAT-1217-BPR-01、docs のみ）の分だけ先へ進んでいた。`git merge --no-edit origin/cloudflare` で取り込んだ（衝突なし）
- 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真、送る差が docs/logs（EKS-01・EKS-02）と docs/decisions/site-review.md だけであることを確かめ、`git push origin work/1217-eks:cloudflare` で 9fd63ac442..8de2fe704e
- この節を足した最終ログは docs/logs だけの追いの push で入れる


## 報告

- 状態: 判断待ち / 続き: CHAT-1218-EKS-03
- ブランチ: work/1217-eks
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1217-EKS-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-eks
- 確認用URL: なし
- マージ: ログと決定のみ（cloudflare へ 9fd63ac442..8de2fe704e。この最終ログは追いの push）
- issue: なし
- 表の件数: 手順2の名前の部品 59件（静的 40・JS 19。うち未測定 4）、手順3の計測 256件（崩れの記述のある行 30件、崩れの中身は 8件）
- 崩れのあった行（手順3の表の番号。「名前はなし」はその行の名前では崩れず、同じページの別の部品が崩れた行）:
  - #21 人の名前・連盟プロ・最長 5字・81.1px・mtsuku/<x>・h1.mj-video-hero-player: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #22 人の名前・連盟プロ・最短 3字・48px・mtsuku/<x>・h1.mj-video-hero-player: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #23 人の名前・連盟プロ以外・最長 6字・97.5px・mtsuku/<x>・h1.mj-video-hero-player: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #24 人の名前・連盟プロ以外・最短 3字・48px・mtsuku/<x>・h1.mj-video-hero-player: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #37 人の名前・連盟プロ・最長 5字・80px・mtsuku/index.html・h2.mj-video-hero-player: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #38 人の名前・連盟プロ・最短 5字・80px・mtsuku/index.html・h2.mj-video-hero-player: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #49 人の名前・連盟プロ・最長 11字・137.8px・pro/index.html・span.mj-pro-row-name: 名前はなし（200% の並べ替え・チップのはみ出しは崩れ3）
  - #50 人の名前・連盟プロ・最短 2字・32px・pro/index.html・span.mj-pro-row-name: 名前はなし（200% の並べ替え・チップのはみ出しは崩れ3）
  - #57 人の名前・連盟プロ・最長 4字・64px・r/index.html・h1.ryoei-name: 名前はなし（200% の数字のはみ出しは崩れ8）
  - #58 人の名前・連盟プロ・最短 4字・64px・r/index.html・h1.ryoei-name: 名前はなし（200% の数字のはみ出しは崩れ8）
  - #103 人の名前・連盟プロ・最長 4字・64px・wayhome/<x>・h1.mj-video-hero-player>a: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #104 人の名前・連盟プロ・最短 4字・64px・wayhome/<x>・h1.mj-video-hero-player>a: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #105 人の名前・連盟プロ・最長 4字・64px・wayhome/index.html・h2.mj-video-hero-player: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #106 人の名前・連盟プロ・最短 4字・64px・wayhome/index.html・h2.mj-video-hero-player: 写真あり: なし。X の写真が読めないとき: 崩れ1（写真が読めないとき、丸い写真が名前から離れる）
  - #116 人の名前（JS）・連盟プロ・最長 7字・113.9px・houou/forecast・候補の名前: 名前はなし（200% の表のはみ出しは崩れ2）
  - #131 人の名前（JS）・連盟プロ・最短 2字・32px・houou/forecast・候補の名前: 名前はなし（200% の表のはみ出しは崩れ2）
  - #142 人の名前（JS）・連盟プロ・最短 2字・32px・houou/forecast・td.mj-fc-name: 名前はなし（200% の表のはみ出しは崩れ2）
  - #168 大会名・番組の題・—・最短 12字・index.html・span.mj-houou-card-title: 崩れ6（200% で予定のカードの題が右で切れる）
  - #179 大会名・番組の題・—・最長 75字・pro/<x>/index.html・span.mj-houou-card-title: 崩れ5（200% で読み上げ用の文字が右へ押し出され、ページが横に 36〜81px 送れる）
  - #211 一覧の件数・—・最多 7件・index.html・ul/ol.mj-top-faces: 崩れ6（200% で予定のカードの題が右で切れる）
  - #212 一覧の件数・—・最少 1件・index.html・ul/ol.mj-top-faces: 崩れ6（200% で予定のカードの題が右で切れる）
  - #213 一覧の件数・—・最多 5件・live/<x>/<x>・ul/ol.mj-saikyo-n-match: 崩れ7（360px・200% で日付が › に重なり右で切れる）
  - #214 一覧の件数・—・最少 1件・live/<x>/<x>・ul/ol.mj-saikyo-n-match: 崩れ7（360px・200% で日付が › に重なり右で切れる）
  - #221 一覧の件数・—・最多 17件・live/<x>/index.html・ul/ol.mj-saikyo-n-match: 崩れ7（360px・200% で日付が › に重なり右で切れる）
  - #222 一覧の件数・—・最少 1件・live/<x>/index.html・ul/ol.mj-saikyo-n-match: 崩れ7（360px・200% で日付が › に重なり右で切れる）
  - #249 任意の項目の欠け（写真）・両方（mtsuku）・連盟プロだけ（wayhome）・X の写真が読めない（404）・mtsuku/<x>・mtsuku/index・wayhome/<x>・wayhome/index（104ページ）・a.mj-video-player-link > img.mj-video-player-photo: 崩れ1
  - #251 表の列（数値）・両方・昇級・降級の確率の列・houou/forecast/index.html・table.mj-fc-table: 崩れ2
  - #252 ボタン・チップ・連盟プロだけ・並べ替えのボタン・リーグのチップ・pro/index.html・button.mj-pro-sort・span.mj-houou-lgchip: 崩れ3
  - #253 属性のチップ（所属・出身地など）・連盟プロだけ・最長 6字・pro/<x>/index.html・a.mj-pro-chip: 100%: なし。200%: 崩れ4
  - #254 数値・—・数字で見る（3桁）・r/index.html・span.ryoei-fact-num: 100%: なし。200%: 崩れ8
- 推測の確かめ（「多くの画面は連盟プロしか表示されない」）:
  - 連盟プロだけの部品: 35（型 27・その型のページ数の和 1,252）
  - 両方の部品: 24（型 16・2,359）。連盟プロ以外だけの部品: 0
  - 部品の数では推測のとおり連盟プロだけが多い。ページ数では両方の型の方が多い（最強戦の卓 891 枚・live の対局 971 枚・タイトル戦の決勝 366 枚など、写真カードと行の部品）
  - 2群の最長の差: 字数で 6字（連盟プロ 11字・以外 17字）、幅で 51.3px（16px で 137.8px と 189.1px。幅の最長は以外では 12字の名前）。95 パーセンタイルの差は 0.8px（81.1px と 81.9px）で、差は上の端の 24名（10字以上）だけ
- 崩れを群で分けた数（測った名前の部品 55）:
  - 連盟プロの最長で崩れる部品: 0
  - 連盟プロ以外の最長でだけ崩れる部品: 0
  - どちらでも崩れない部品: 55（ただし番組の見出しの4部品は、写真が読めないと名前の長さに依らず崩れる＝崩れ1）
  - 余裕: 連盟プロ以外の最長は、写真カードの名前（2行まで）で 2行になり上限に当たっている。連盟プロの最長は同じ部品で 1行
- 直す候補（重い順。番号は手順3の「崩れの中身」）:
  1. 崩れ1（番組の見出しの X の写真が読めないとき、104 ページ、100% でも起きる）: 名前と写真がばらばらになる。直し方の案: ほかのページと同じく、失敗した写真を名前の頭の1字の丸に差し替えるか、写真を消す。重なり: #529 の G3-04（ヒーロー・動画のサムネイルに差し替えが無い。選手の丸い写真に触れているかは読み取れない）、#411
  2. 崩れ4（pro/<x> の属性のチップ、200%、1,098 ページ）: 直し方の案: チップの文字を折り返せるようにする（white-space: normal と行の高さ）か、200% で 2列にする。重なり: 既決・issue なし
  3. 崩れ7（live の入口・年度の一覧の日付、360px・200%、型のページ数 199〈live/<x>/index 21・live/<x>/<x> 178〉。日付の長い行のあるページで起きる）: › に重なり切れる。直し方の案: 日付の部分を折り返せるようにする（span.mj-date-part の nowrap を「〜」の前後で分ける）。重なり: live.md の「番組の入口の 200% のはみ出しは直さない（200% は稀）」に近いが、対象は番組の入口の動画のカードで、この一覧ではない
  4. 崩れ2（houou/forecast の表、200%、1 ページ）: 列が画面の外。直し方の案: 表を横に送る入れ物に入れるか、200% で確率の列の幅を縮める。重なり: houou.md の「200% はまれなので、難しければそのままでよい」
  5. 崩れ6（トップの予定のカード、200%、1 ページ）: 題が切れて全文を読めない。直し方の案: カードの本文の overflow: hidden をやめて折り返す。重なり: なし
  6. 崩れ3（pro/index の並べ替え・チップ、200%、1 ページ）: 直し方の案: 並べ替えのボタンを折り返す。重なり: なし
  7. 崩れ8（r/index の数字、200%、1 ページ）: 直し方の案: 数字の字の大きさを clamp で上限を付ける。重なり: なし（#657 の作り直しで変わる部分）
  8. 崩れ5（pro/<x> の本の題の読み上げ用の文字、200%）: 見た目は切れないが横に送れる。直し方の案: 読み上げ用の文字を持つ要素に position: relative を付ける。重なり: なし
- 判断が必要なこと:
  - 名前の最悪値の持ち方（今回、名前の長さで崩れた部品は 0 件なので、どれを選んでも今回の当たりは 0 件）
    - (1) 分けずに全体の最長1つ（17字・幅 189.1px）で持つ: 当たった件数 0。連盟プロだけの部品（35）にも以外の値で確かめることになり、存在しない値で直しを迫られうる（今回の指示が禁じた仮の値の差し込みと同じ形）。後で連盟プロ以外が出る部品が増えても、すでに一番長い値で測っているので気づく必要がない。持つ値は、もっと長い名前が入ると古くなる
    - (2) 2つ（連盟プロ 11字・137.8px / 以外 17字・189.1px）で持ち、部品ごとにどちらを当てるか決める: 当たった件数 0。部品ごとの割り当て（今回の 59 行）を持つことになり、部品が連盟プロ以外を出し始めても割り当てを直さない限り気づけない。持つ値はどちらも古くなる
    - (3) 最悪値を持たず、部品ごとに実データの最長を毎回引く: 当たった件数 0。部品が以外を出し始めれば自動で拾うので気づける。値は古くならない。今回のように生成物と JSON から部品ごとの最長を引く仕組みが要る。幅（px）で測るにはブラウザが要り、標準ライブラリのテストでは字数でしか比べられない
    - 今回の数での見え方: 連盟プロ以外の長い名前は写真カード・最強戦・タイトル戦・live の「両方」の部品にだけ出て、その部品は折り返し（2行まで）で受けている。連盟プロだけの部品は 11字（137.8px）で足りる
  - 直す候補 1〜8 を直すかどうか（どれも起票していない。200% の崩れは既決の「200% は稀」の扱いに入れるか）
- 未確認の項目:
  - start/・live/ の候補、トップの誕生日・お気に入りの予定の名前（未測定の理由は経過）。ouka・jwrc・wrcr の players の候補は houou/players と同じ部品として測っていない
  - race で連盟プロ以外が出る古い期、pro/<x> の成績など JS が描く数値の両端、文字の大きさ 150%
  - iPhone の実機（Safari）での見え方。手元の Chromium と字体の差し替えでの結果で、実機は見ていない
  - 名前の混ざる部品で、名前の全体（JSON）に無い名前は数えていない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cbe241b1）: https://github.com/retroeater/mj-logs/tree/main/guide/cbe241b1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/cbe241b1.md

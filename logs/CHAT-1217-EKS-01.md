# CHAT-1217-EKS-01

- 着手日時: 2026-12-17
- 対象issue: なし
- ブランチ: work/1217-eks
- 着手時HEAD: a4b2878

## 指示

【Claude作成】Claude Code 向け指示：操作の後のずれ・最悪のデータ・動きの3点を現行の代表ページで点検し、直さずに報告する（調査だけ）
Chat-Ref: CHAT-1217-EKS-01
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1217-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1217-eks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
外の skill 集（emilkowalski/skills、MIT）の点検の観点のうち、ryoei.pro の今の基準に無い3点（操作の後のレイアウトのずれ・現実にある最悪のデータでの崩れ・動きの棚卸し）で現行のページを1回だけ点検し、何件当たるかを数える。採るかどうか・どう採るかは、この結果を見て平野さんが決める。**コード・生成物・ガイド文書は変えない（変わるのはログと docs/decisions だけ）。**

### 決定（2026-12-17、平野さん）
- emilkowalski/skills の観点を、調査だけの指示1本で試すことを認めた。採るかどうかは結果を見て決める

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 進め方は Modern Web Guidance を試したとき（docs/notes/skills.md「Modern Web Guidance（必要なときだけ引く資料）」）にならう。plugin・skill としては入れない。この指示では skill の本文を取りに行かない（`github.com` の git はセッションの許可ドメインに無い見込み〈要確認〉。届くかを試さない）。観点は下の手順に自分の言葉で書いた
- チャット側の判断: 押したときに縮める動き（`scale`）は提案に入れない（docs/decisions/site-review.md の 2026-12-09 の D6「縮める動きはやめる」が既決）。動きの方針は同じ節の D5
- チャット側が実物（cloudflare の a4b2878、2026-12-17）で見たこと:
  - docs/notes/perf-baseline.md「スクリプトの全文」の CLS の計測は `hadRecentInput` が真の layout-shift を足していない（操作の直後のずれは数えていない）
  - `style.css` に `scrollbar-gutter: stable`・`-webkit-tap-highlight-color: transparent`・`touch-action: manipulation`・`max-height: 85dvh` がある。`transition` を含む行は 12 行。`assets/` の CSS・JS の動きは数えていない（要確認）
  - 同じ主題の issue: #381（最強戦の 390px の CLS、closed）。操作の後のずれ・最悪のデータの点検の issue は題名の検索（CLS・レイアウトシフト・最悪）では見つからなかった（本文は検索していない）
  - #734（全体の直し）・#528（デザインの不足・不整合）は open
- 代表のページは docs/notes/perf-baseline.md「測り方」の「代表のページ」を基本にし、操作できる部品（絞り込み・検索欄・並べ替え・切り替え・下からのシート・質問欄・≡）を持つページを優先して 10〜15 枚に絞ってよい（選んだページと理由を報告に書く）
- 計測は手元のサーバ（perf-baseline.md と同じ `python3 -m http.server`）と Playwright で行う。本番へまとめて要求を送る場合の UA は CLAUDE.md「判断・作業の原則」のとおり
- 変えるのはログと決定だけなので、未マージの work/ ブランチとの重なりは見ていない

## 手順
1. **操作の後のずれ。** 選んだ代表のページを、スマホ幅 390px と PC 幅 1280px、キャッシュなし・回線を絞った条件（perf-baseline.md「測り方」の 6 の条件を使えれば使う。使えなければ使った条件を書く）で開き、layout-shift を `hadRecentInput` の真偽を分けて記録する。読み込みの後に、そのページの操作できる部品を1つずつ操作し（絞り込みを選ぶ・外す、検索欄に入力して消す〈ひらがな・変換中を含む〉、並べ替え、切り替え、シートと質問欄と ≡ の開閉、ページ送り、グラフに触れる）、操作ごとに「動いた要素・動いた量（px）・操作から何 ms 後か」を記録する。API が拾わない動き（押した部品そのものの幅や位置の変化、ラベルの文言が変わって幅が変わる、件数の桁が増えて隣が動く、hover・focus・選択で枠の分だけ動く、スクロールバーの有無で横に動く、画像・SVG に寸法が無くて後から広がる）は、操作の前後で部品の `getBoundingClientRect()` を比べて拾う。結果は全件の表（ページ・幅・操作・動いた要素・量・分類）にし、分類は「利用者が頼んだ動き（開いた先が広がる等。ずれに数えない）」「頼んでいない動き（ずれ）」「判断がつかない」の3つ。ずれには原因（寸法の予約が無い・幅が中身で決まる・遅れて届く・数字が等幅でない等）と直し方の案を1行ずつ添える。
2. **現実にある最悪のデータ。** 画面に出る項目ごとに、生成に使うデータ（生成と同じ経路で読む。ブックは `scripts/` の定数名で呼び、ID・URL は書かない）から現実の両端の値を拾う: 表示名（選手名・大会名・番組の題・店名など）の最長と最短、件数・点数・順位の最大と最小と 0 と 1、任意の項目（写真・所属・リンク・日付）が欠けた行、一覧が 0 件・1 件・最大件数のページ。その値が出ている生成済みのページを、360px・390px と、ルートの文字の大きさ 200% で開き、はみ出し・切れ・重なり・つぶれ（丸い写真の変形を含む）・省略されて全文を読む手段が無い・区切りや単位だけが残る・1行に収める部品の折り返しを記録する（合否の基準は docs/notes/design.md「3. 文字・寸法」の「最小の画面幅」「字体の見込み」「文字の拡大」「余白の下限」「部品の状態ごとの高さ」）。結果は全件の表（項目・拾った値の種類と長さ・ページの型・幅・崩れの有無と中身・直し方の案〈切る／折り返す／行数で止める／そのまま〉）。表示名の最長・最短は値を書いてよい（公開のページに出ている表示名）。写真の有無・記録の有無など氏名と結びつく属性は、名前・ページのパスと結びつけず数とページの型だけを書く（CLAUDE.md「作業ログ」）。
3. **動きの棚卸しと、スマホの静的な洗い出し。** `style.css`・`assets/` の CSS と JS・`navbar.js`・手書きのページから、`transition`・`animation`・`@keyframes`・JS のアニメーション（`animate()`・`requestAnimationFrame`・`scrollTo`/`scrollIntoView` の `smooth`）を全件の表にする（場所〈ファイルと節の見出し・セレクタ〉・対象のプロパティ・時間・カーブ・`prefers-reduced-motion` で止まるか・何のための動きか〈手応え／状態の変化／位置関係／説明／飾り〉・どのくらいの頻度で目にするか）。あわせて件数と場所の一覧を出す: `transition: all`（プロパティを書いていないものを含む）、`ease-in`、300ms を超えるもの、`transform`・`opacity` 以外（`width`・`height`・`top`・`left`・`margin` 等）を動かすもの、reduced-motion で止まらないもの、`@media (hover: hover)` の外にある `:hover` の規則、`font-size` が 16px 未満の `input`・`textarea`・`select`（iOS が拡大する）、`100vh`、押せる部品のうち `:active` の見た目が無いもの。ここは洗い出しだけで、良し悪しの判定は「D5 に照らして残す理由が書けない動き」の候補を挙げるところまで。

報告（`## 報告`）には、3つの表の件数と名前の一覧（略さない。表の本体は `## 経過`）に加えて、次を書く。
- 直す候補を重い順に（利用者が押し間違える・読めないものを上に）。それぞれ、既にある issue（#734・#528・#186 ほか、クローズ済みも検索）と docs/decisions の既決との重なり
- 3つの観点のうち、今のテスト（`scripts/tests/`）や docs/notes/design.md・docs/new-page-checklist.md に足せば機械で確かめられるものと、目で見るしかないもの（案であって、この指示では足さない）
- 「判断が必要なこと」に、採り方の選択肢（何も採らない／観点だけを design.md・new-page-checklist.md に自分の言葉で足す／必要なときだけ引く資料として skills.md に節を置く／テストにする）ごとの、今回当たった件数から見た得失

## 止まる条件
- 同じ Chat-Ref のコミットがある、識別子 EKS が使用済み、同じ目的（操作の後のずれ・最悪のデータ・動きの棚卸しの点検）の open issue か未マージの work/ ブランチがある
- 上の「チャット側が実物で見たこと」が実物と食い違う（食い違いを書いて止まる。`transition` の行数の増減だけなら止まらずログに書く）
- ログと docs/decisions のほかを変える必要が出た（変えずに「判断が必要なこと」に書く）。issue の起票・本文や状態やラベルの変更もしない
- Playwright が動かない・生成に使うデータを読めない（別の手段を試さず、済んだ項目までを報告して止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-EKS-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-17）

- 0 章: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 起動時の CLAUDE.md: `git log --oneline HEAD..origin/cloudflare -- CLAUDE.md` は0件（古くない）
- 同じ Chat-Ref のコミット・識別子 EKS: `git log --all -E --grep 'CHAT-[0-9]{4}-EKS-'` と `docs/logs/CHAT-*-EKS-*.md` の追加の履歴はどちらも0件
- 作業ブランチ: `origin/work/1217-eks` もローカルも無かったので `git checkout -b work/1217-eks origin/cloudflare`（a4b2878）
- 未マージの work/ ブランチ（14本）の件名・差分のファイルを見た。操作の後のずれ・最悪のデータ・動きの棚卸しの点検を目的とするものは無い
- issue の検索（REST の search/issues、`is:issue`、クローズ済みを含む。語: レイアウトシフト・CLS・最悪・transition・アニメーション・ずれ・reduced-motion・hover・はみ出し・長い名前）: 同じ目的の open issue は無い。近いもの: #593（rh_results_detail の 1100px の表の行のずれ、open）・#529（表のリンクの大きさ・画像失敗・並べ替えの表示ほか、open）・#381（closed）・#74（prefers-reduced-motion、closed）・#734・#528（open）
- 指示文の issue の state: #381 closed・#734 open・#528 open・#186 open（指示文の記述と一致。経緯の参照なので止まる対象ではない）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 「チャット側が実物で見たこと」の照合（a4b2878）: すべて一致
  - docs/notes/perf-baseline.md「スクリプトの全文」の m6_lab.js は `if (!e.hadRecentInput)` のときだけ CLS に足す
  - style.css に `scrollbar-gutter: stable`（1件）・`-webkit-tap-highlight-color: transparent`（2件）・`touch-action: manipulation`（1件）・`max-height: 85dvh`（1件）。`transition` を含む行は 12 行
  - docs/decisions/site-review.md の D5・D6 は指示文のとおり

### 手順2: 生成に使うデータを読めない（止まる条件）

- 生成と同じ経路は `scripts/lib/sheets.py`（Sheets API。鍵は環境変数 `SHEETS_READER_SA_KEY`）。このセッションの環境変数に無い
- 同じ経路で1回だけ試した（`sheets.fetch_sheet(pro_sheet.SPREADSHEET_ID, pro_sheet.SHEET_NAME, ...)`）: `SheetsReadError 環境変数 SHEETS_READER_SA_KEY がありません(シートは sheets-reader の鍵で読む。Claude Code の環境には置かないので、確かめはワークフローで行う。docs/notes/sheets-reader.md)`
- 指示文の止まる条件「生成に使うデータを読めない（別の手段を試さず、済んだ項目までを報告して止まる）」に当たる。生成物の JSON・HTML から拾うなどの別の手段は試していない。手順2は行っていない
- 手順3（静的な棚卸し）は、手順2に当たる前に新しい文脈のサブエージェントに並行して始めていた（データを読まない・ファイルを変えない）。手順1（Playwright）は動いている。この2つは済ませて報告する

### 手順1: 操作の後のずれ

#### 選んだ代表のページ（15 枚）と理由

docs/notes/perf-baseline.md「測り方」の代表のページ（とその m6_lab.js の coverage の 24 枚）を基本に、操作できる部品を数える小さなスクリプトで 28 枚を見て、部品の種類が重ならないように選んだ。

| ページ | 理由（主な部品） |
|---|---|
| index.html | ≡・質問欄（入力を含む）・ⓘ（使い方）・もっと見る。全ページ共通の帯の代表 |
| pro/index.html | 検索欄・絞り込み（下からのシートの2段の面）・並べ替え 5 個・details（お気に入りの保存）。1,098 行の表 |
| pro/hisato.sasaki.22/index.html | ☆お気に入り（文言が変わる）・カレンダーに追加のシート・もっと見る（perf-baseline の最大の個別ページ） |
| pro/compare/index.html | 2 つの欄の候補（選ぶと表が出る） |
| title/index.html | 検索欄・絞り込みのシート |
| live/index.html | 検索欄・絞り込みのシート（年） |
| houou/race/index.html | 期・リーグのシート・再生・節のボタン・表に触れて止める（グラフの代わり。順位変動はグラフでなく動く表） |
| houou/forecast/index.html | 期・リーグのシート・前の節／次の節・検索欄 |
| houou/players/index.html | 鳳凰戦の個人成績の検索欄（候補） |
| saikyo/2025/index.html | 年度のシート |
| saikyo/vs/index.html | 2 つの欄の候補・もっと見る |
| log/index.html | 検索欄・現在地から探す・details（利用条件） |
| calendar/index.html | 選手の検索欄・カレンダーの行（シート） |
| wayhome/index.html | 絞り込みの欄（帰り道。Mつく・女流勉強会・プロテストの一覧と同じ部品） |
| quiz/index.html | 選択肢（答えると状態が変わる） |

外したもの: resource_dictionary.html（切り替えのボタン 3 個。15 枚に収めるため）、houou/ のトップ・saikyo/ のトップ・rh_results*（帯のほかに操作できる部品が無い）。ページ送りの部品は 15 枚のどれにも無かった（「もっと見る」で代えた）。

#### 条件と測り方

- 手元のサーバ（リポジトリの根で `python3 -m http.server 8790 --bind 127.0.0.1`、a4b2878 の生成物）に Playwright（Chromium、headless）
- 幅 390px（高さ 844、isMobile・hasTouch、DPR 1）と 1280px（高さ 900、マウス、DPR 1）。perf-baseline.md「測り方」の 6 の条件のうち、回線（RTT 150ms・下り 1.6Mbps・上り 750Kbps）・CPU 4 倍遅く・キャッシュなし（回ごとに新しいコンテキスト）を両方の幅に掛けた。画面の大きさ（412x823・DPR 1.75）は指示の 390px・1280px に替えた
- Cloudflare Web Analytics のビーコンは止めた。外の画像（pbs.twimg.com など）は止めていない（assets.st-note.com は許可ドメインに無く届かない。log/ の写真の一部）
- UA は `mj-internal eks` を含めた（本番には要求を送っていない）
- 読み込み: `load` の後 5 秒待ち、layout-shift を `hadRecentInput` の偽・真に分けて足した
- 操作: 部品をあらかじめ画面に入れ（scrollIntoViewIfNeeded、0.3 秒待つ）、画面に入っている要素の矩形をすべて記録してから操作し、50・150・300・600・1000・1600・2500ms 後に同じ要素の矩形を取り直した。差が 1px 以上の要素のうち、親が同じだけ動いたものを省いた「外側の要素」を出した。ms は「動いたのが初めて見えた取り直しの時刻」（操作の始まりから）。同じ間の layout-shift を `hadRecentInput` の真偽に分けて足した
- 文字の入力: ひらがなの変換中は CDP の `Input.imeSetComposition`（「さ」など）、確定は `Input.insertText`（「さとう」など）、消すのは `fill('')` と Backspace
- hover と focus: 画面内の最初の 12 個の操作部品にマウスを乗せ、Tab で 14 回 focus を送り、部品と前後の兄弟・親の矩形を比べた（絞りなし）
- 4 本を並べて動かした（CPU の取り合いがあるので ms は目安）。1 回目は 8 本並べ、Playwright のクリックが画面外の部品へ自動でスクロールして前後の比較が汚れた（例: 「お気に入りの保存」でスクロール 30,502px）ので、上の「あらかじめ画面に入れる」を足し、シートの値の選び方（「すべて」が隠れた行にも当たった）を直して 2 回目を正とした
- 分類はまず機械で当て（表の列の幅・押した部品の幅・押した部品より上が動く・入力から 500ms 後以降の layout-shift）、それを手で見直した（直した行は「原因の見立て」に理由を書いた）。押した summary が動くかと検索欄の幅は別のスクリプトで確かめ直した（下の「確かめ直したこと」）

#### 確かめ直したこと

- details（pro/ の「お気に入りの保存」・log/ の「利用条件・出典」）: 押した summary の矩形は開閉の前後で変わらない（details が `display: inline` なので details の箱が動いて見えただけ）→ 頼んだ動きに直した
- 検索欄: live/・title/ は文字を打つと ✕（`.mj-houou-clear`）が欄の横に出て、入力欄が 281→233px（390px）・291→243px（1280px）に縮む。wayhome/ は 390px では縮まない（306px のまま、✕ は欄の右に重なる）が、1280px では 1139→973px に縮む
- quiz/ の選択肢: `assets/quiz.css` の `.is-correct`・`.is-wrong` が枠を 1px→2px にする（下の選択肢が 2px 下がる）
- 下の 3 つの読み込みのずれ（操作の前）の元: houou/forecast/ の `#fcTable` は生成物では見出しの行だけで、`assets/houou_forecast.js` が JSON を読んでから行を描く。houou/race/ の `.mj-race-table` は空で、`assets/league_race.js` が JSON を読んでから描く。どちらも表の下の説明文（`.mj-lead`）が押し下がる。トップ（index.html）は `top/updates.json` を止めても 0.1714（止めないと 0.1765）で残り、元は特定していない（`nav.mj-houou-menu` が 143px 下がる。日付の出し分けか、ほかの JSON の後の描き直しの見込み。要確認）
- hover・focus（390px・1280px とも、部品 12 個×15 枚の hover・Tab 14 回×15 枚）: 部品・兄弟の矩形が変わったものは 0 件。出たのは、画面の外のカードに hover したときのスクロール（2 件×2 幅）と、スキップリンク（`visually-hidden-focusable`）が focus で現れるもの（設計どおり）だけ。title/ の保持者カードの hover の拡大は、シートを閉じた後の指の位置で操作の表に出た（下の表）

#### 測れなかった操作（14 件）

- houou/forecast/ の「前の節」「次の節」（2 幅×2）: クリックが 5 秒で終わらない（最新の節でボタンが押せない状態と見立て。確かめていない）
- houou/race/ のシートの「後期」（2 幅）: 押せる「後期」が見つからない（シートの中のボタンの名前の付け方と合わなかった）
- pro/hisato.sasaki.22/ の「もっと見る」（2 幅）: 画面に出ていない（1 回目の 390px の部品の一覧では見えていた。開いていない面の中と見立て）
- pro/compare/ の「入力を消す」（2 幅）: 選んだ後の欄に書き込めない（選ぶと欄が選手名の表示に替わる）
- saikyo/vs/ の候補を選ぶ（左・右、2 幅×2）: 選ぶとページを移る（`?` 付きの URL へ）ので、前後の比較ができない

#### 全件の表

#### 読み込みの layout-shift（操作の前）

| ページ | 幅 | CLS（hadRecentInput 偽） | 同（真） | 一番大きいずれの時刻 ms | 動いた要素 |
|---|---|---|---|---|---|
| calendar/index.html | 390 | 0 | 0.0259 | 1248 | button.mj-houou-card |
| calendar/index.html | 1280 | 0.0101 | 0 | 1253 | p.mj-lead |
| houou/forecast/index.html | 390 | 0.4474 | 0.0069 | 1792 | div.mj-lead |
| houou/forecast/index.html | 1280 | 0.0948 | 0 | 2623 | table#fcTable.mj-fc-table |
| houou/players/index.html | 390 | 0.0207 | 0 | 2552 | p.mj-lead |
| houou/players/index.html | 1280 | 0.004 | 0 | 2438 | p.mj-lead |
| houou/race/index.html | 390 | 0.1252 | 0.0001 | 2619 | p.mj-lead |
| houou/race/index.html | 1280 | 0.0248 | 0 | 2555 | p.mj-lead |
| index.html | 390 | 0.1765 | 0 | 2909 | nav.mj-houou-menu |
| index.html | 1280 | 0.0368 | 0 | 3012 | nav.mj-houou-menu |
| live/index.html | 390 | 0 | 0 |  |  |
| live/index.html | 1280 | 0 | 0 |  |  |
| log/index.html | 390 | 0 | 0 |  |  |
| log/index.html | 1280 | 0 | 0 |  |  |
| pro/compare/index.html | 390 | 0 | 0 |  |  |
| pro/compare/index.html | 1280 | 0 | 0 |  |  |
| pro/hisato.sasaki.22/index.html | 390 | 0 | 0 |  |  |
| pro/hisato.sasaki.22/index.html | 1280 | 0 | 0 |  |  |
| pro/index.html | 390 | 0.0123 | 0.0113 | 2572 | td |
| pro/index.html | 1280 | 0.002 | 0 | 2808 | td |
| quiz/index.html | 390 | 0.0012 | 0 | 1667 | p#quiz_q.mj-quiz-q |
| quiz/index.html | 1280 | 0.0002 | 0 |  |  |
| saikyo/2025/index.html | 390 | 0 | 0 |  |  |
| saikyo/2025/index.html | 1280 | 0 | 0 |  |  |
| saikyo/vs/index.html | 390 | 0 | 0 |  |  |
| saikyo/vs/index.html | 1280 | 0 | 0 |  |  |
| title/index.html | 390 | 0 | 0 |  |  |
| title/index.html | 1280 | 0 | 0 |  |  |
| wayhome/index.html | 390 | 0 | 0 |  |  |
| wayhome/index.html | 1280 | 0 | 0 |  |  |

#### 操作ごと（d は [x, y, 幅, 高さ] の変化 px、ms は操作から初めて動いたのが見えた時刻）

| ページ | 幅 | 操作 | 動いた要素（外側の2つまで） | 量 | ms | 分類 | 原因の見立て・layout-shift | 直し方の案 |
|---|---|---|---|---|---|---|---|---|
| calendar/index.html | 390 | 変換中「さ」 | p.mj-lead「日本プロ麻雀連盟・Mリーグ・」 | [0, 545, 0, 0] | 1250 | 判断がつかない | 候補の一覧が本文の流れの中に出て説明文を 545px 押し下げる（約 1.2 秒後）。LS 入力あり 0・入力なし 0.0742 | 候補を重ねて出す／JSON を先に読む |
| calendar/index.html | 390 | 確定「さとう」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| calendar/index.html | 390 | 入力を消す |  |  |  | 動きなし | LS 入力あり 0.0742・入力なし 0 |  |
| calendar/index.html | 390 | カレンダーの行を押す |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| calendar/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| calendar/index.html | 1280 | 変換中「さ」 | p.mj-lead「日本プロ麻雀連盟・Mリーグ・」 | [0, 545, 0, 0] | 1181 | 判断がつかない | 候補の一覧が本文の流れの中に出て説明文を 545px 押し下げる（約 1.2 秒後）。LS 入力あり 0・入力なし 0.0143 | 候補を重ねて出す／JSON を先に読む |
| calendar/index.html | 1280 | 確定「さとう」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| calendar/index.html | 1280 | 入力を消す |  |  |  | 動きなし | LS 入力あり 0.0143・入力なし 0 |  |
| calendar/index.html | 1280 | カレンダーの行を押す |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| calendar/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/forecast/index.html | 390 | 期・リーグを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/forecast/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/forecast/index.html | 390 | 前の節 | （操作できず） |  |  | 測れず | locator.click: Timeout 5000ms exceeded. |  |
| houou/forecast/index.html | 390 | 次の節 | （操作できず） |  |  | 測れず | locator.click: Timeout 5000ms exceeded. |  |
| houou/forecast/index.html | 390 | 変換中「さ」 | table#fcTable.mj-fc-table「順位名前累計昇級降級 1一一」 | [0, 459, 0, 0] | 1719 | 判断がつかない | 候補の一覧が本文の流れの中に出て下を押し下げる。検索の JSON が遅れると入力から 500ms 後以降になり CLS に入る。LS 入力あり 0・入力なし 0.3454 | 候補を重ねて出す／JSON を先に読む |
| houou/forecast/index.html | 390 | 確定「さとう」 | li#mj_suggest_1_0.mj-houou-suggest-item「佐藤孝行（東京・35期）43」 / img.mj-houou-suggest-photo | [0, -89, 0, -1] / [0, -90, 0, 0] | 78 / 78 | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.1786 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| houou/forecast/index.html | 390 | 入力を消す | table#fcTable.mj-fc-table「順位名前累計昇級降級 1一一」 | [0, -144, 0, 0] | 109 | 頼んだ動き | LS 入力あり 0.1084・入力なし 0 |  |
| houou/forecast/index.html | 1280 | 期・リーグを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/forecast/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/forecast/index.html | 1280 | 前の節 | （操作できず） |  |  | 測れず | locator.click: Timeout 5000ms exceeded. |  |
| houou/forecast/index.html | 1280 | 次の節 | （操作できず） |  |  | 測れず | locator.click: Timeout 5000ms exceeded. |  |
| houou/forecast/index.html | 1280 | 変換中「さ」 | table#fcTable.mj-fc-table「順位名前累計昇級降級 1一一」 | [0, 459, 0, 0] | 1723 | 判断がつかない | 候補の一覧が本文の流れの中に出て下を押し下げる。検索の JSON が遅れると入力から 500ms 後以降になり CLS に入る。LS 入力あり 0・入力なし 0.0733 | 候補を重ねて出す／JSON を先に読む |
| houou/forecast/index.html | 1280 | 確定「さとう」 | li#mj_suggest_1_0.mj-houou-suggest-item「佐藤孝行（東京・35期）43」 / img.mj-houou-suggest-photo | [0, -89, 0, -1] / [0, -90, 0, 0] | 75 / 75 | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.039 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| houou/forecast/index.html | 1280 | 入力を消す | table#fcTable.mj-fc-table「順位名前累計昇級降級 1一一」 | [0, -144, 0, 0] | 133 | 頼んだ動き | LS 入力あり 0.023・入力なし 0 |  |
| houou/players/index.html | 390 | 変換中「さ」 | p.mj-lead「日本プロ麻雀連盟の鳳凰戦（第」 | [0, 384, 0, 0] | 198 | 判断がつかない | 候補の一覧が本文の流れの中に出て下を押し下げる。検索の JSON が遅れると入力から 500ms 後以降になり CLS に入る。LS 入力あり 0.1281・入力なし 0 | 候補を重ねて出す／JSON を先に読む |
| houou/players/index.html | 390 | 確定「さとう」 | li#mj_suggest_1_0.mj-houou-suggest-item「佐藤孝行（東京・35期）43」 / img.mj-houou-suggest-photo | [0, -89, 0, -1] / [0, -90, 0, 0] | 77 / 77 | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.1052 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| houou/players/index.html | 390 | 入力を消す | p.mj-lead「日本プロ麻雀連盟の鳳凰戦（第」 | [0, -68, 0, 0] | 144 | 頼んだ動き | LS 入力あり 0.018・入力なし 0 |  |
| houou/players/index.html | 1280 | 変換中「さ」 | p.mj-lead「日本プロ麻雀連盟の鳳凰戦（第」 | [0, 384, 0, 0] | 202 | 判断がつかない | 候補の一覧が本文の流れの中に出て下を押し下げる。検索の JSON が遅れると入力から 500ms 後以降になり CLS に入る。LS 入力あり 0.0248・入力なし 0 | 候補を重ねて出す／JSON を先に読む |
| houou/players/index.html | 1280 | 確定「さとう」 | li#mj_suggest_1_0.mj-houou-suggest-item「佐藤孝行（東京・35期）43」 / img.mj-houou-suggest-photo | [0, -89, 0, -1] / [0, -90, 0, 0] | 73 / 73 | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.0203 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| houou/players/index.html | 1280 | 入力を消す | p.mj-lead「日本プロ麻雀連盟の鳳凰戦（第」 | [0, -68, 0, 0] | 159 | 頼んだ動き | LS 入力あり 0.0035・入力なし 0 |  |
| houou/race/index.html | 390 | 期・リーグを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/race/index.html | 390 | シートで「後期」 | （操作できず） |  |  | 測れず | locator.click: Timeout 5000ms exceeded. |  |
| houou/race/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/race/index.html | 390 | 再生 | a.visually-hidden-focusable「本文へスキップ」 / nav.mj-nav-new.mj-nav-band「R」 | [0, -1, 0, 0] / [0, -1, 0, 0] | 141 / 141 | 頼んだ動き | 再生で表までの滑らかなスクロールと行の入れ替わり（帯が 1px 動くのはスクロール）。LS 入力あり 0.0109・入力なし 0・スクロール 1 | そのまま |
| houou/race/index.html | 390 | 再生中 | div.mj-race-row「7位吉吉野敦志+15.0」 / div.mj-race-row.z-up「1位、昇級中中村毅+86.0」 | [0, -68, 0, 0] / [0, 2, 0, 0] | 5075 / 5075 | 頼んだ動き | 再生で表までの滑らかなスクロールと行の入れ替わり（帯が 1px 動くのはスクロール）。LS 入力あり 0・入力なし 0 | そのまま |
| houou/race/index.html | 390 | 表に触れる（止める） |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/race/index.html | 390 | 第3節の終わりへ | div.mj-race-row「5位吉吉野敦志+47.3」 / div.mj-race-row.z-up「2位、昇級高高橋良介+98.」 | [0, -68, 0, 0] / [0, -136, 0, 0] | 725 / 137 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| houou/race/index.html | 1280 | 期・リーグを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/race/index.html | 1280 | シートで「後期」 | （操作できず） |  |  | 測れず | locator.click: Timeout 5000ms exceeded. |  |
| houou/race/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/race/index.html | 1280 | 再生 | div.mj-race-row「9位吉吉野敦志+6.6」 / div.mj-race-row.z-up「1位、昇級中中村毅+26.0」 | [0, 306, 0, 0] / [0, -34, 0, 0] | 1984 / 2907 | 頼んだ動き | 再生で表までの滑らかなスクロールと行の入れ替わり（帯が 1px 動くのはスクロール）。LS 入力あり 0.0038・入力なし 0 | そのまま |
| houou/race/index.html | 1280 | 再生中 | div.mj-race-row「7位吉吉野敦志+15.0」 / div.mj-race-row.z-up「1位、昇級中中村毅+83.3」 | [0, -68, 0, 0] / [0, 9, 0, 0] | 4179 / 5095 | 頼んだ動き | 再生で表までの滑らかなスクロールと行の入れ替わり（帯が 1px 動くのはスクロール）。LS 入力あり 0・入力なし 0 | そのまま |
| houou/race/index.html | 1280 | 表に触れる（止める） |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| houou/race/index.html | 1280 | 第3節の終わりへ | div.mj-race-row「5位吉吉野敦志+47.3」 / div.mj-race-row.z-up「2位、昇級高高橋良介+98.」 | [0, -68, 0, 0] / [0, -136, 0, 0] | 710 / 120 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| index.html | 390 | ≡ を開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 390 | 質問欄を開く | main#main「ryoei.pro お知らせ」 | [0, 116, 0, 0] | 231 | 頼んだ動き | LS 入力あり 0.1296・入力なし 0 |  |
| index.html | 390 | 変換中「つぎ」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 390 | 確定「次の決勝」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 390 | 入力を消す |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 390 | 質問欄を閉じる | main#main「ryoei.pro お知らせ」 | [0, -116, 0, 0] | 173 | 頼んだ動き | LS 入力あり 0.1296・入力なし 0 |  |
| index.html | 390 | ⓘ（使い方）を開く | h2#top_dojo.mj-pro-heading「道場部ゲスト」 / nav.mj-houou-menu「今日 · 12月16日（水）」 | [0, 53, 0, 0] / [0, 53, 0, 0] | 185 / 185 | 頼んだ動き | LS 入力あり 0.0453・入力なし 0 |  |
| index.html | 390 | ⓘ（使い方）を閉じる | h2#top_dojo.mj-pro-heading「道場部ゲスト」 / nav.mj-houou-menu「今日 · 12月16日（水）」 | [0, -53, 0, 0] / [0, -53, 0, 0] | 163 / 163 | 頼んだ動き | LS 入力あり 0.0453・入力なし 0 |  |
| index.html | 390 | もっと見る | button.mj-houou-card.mj-houou-ask-more「もっと見る」 / h2#top_birthdays.mj-pro-heading「誕生日12月17日（木）」 | [0, 294, 0, 0] / [0, 294, 0, 0] | 205 / 205 | 頼んだ動き | 開いた行が押したボタンの上に入り、ボタンが 294px 下がる（押した部品が指の下から動く）。LS 入力あり 0.1471・入力なし 0 | そのまま（開いた後に押した位置を保つかは判断） |
| index.html | 1280 | ≡ を開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 1280 | 質問欄を開く | main#main「ryoei.pro お知らせ」 | [0, 116, 0, 0] | 226 | 頼んだ動き | LS 入力あり 0.0858・入力なし 0 |  |
| index.html | 1280 | 変換中「つぎ」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 1280 | 確定「次の決勝」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 1280 | 入力を消す |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| index.html | 1280 | 質問欄を閉じる | main#main「ryoei.pro お知らせ」 | [0, -116, 0, 0] | 150 | 頼んだ動き | LS 入力あり 0.0858・入力なし 0 |  |
| index.html | 1280 | ⓘ（使い方）を開く | h2#top_dojo.mj-pro-heading「道場部ゲスト」 / nav.mj-houou-menu「今日 · 12月16日（水）」 | [0, 53, 0, 0] / [0, 53, 0, 0] | 146 / 146 | 頼んだ動き | LS 入力あり 0.0095・入力なし 0 |  |
| index.html | 1280 | ⓘ（使い方）を閉じる | h2#top_dojo.mj-pro-heading「道場部ゲスト」 / nav.mj-houou-menu「今日 · 12月16日（水）」 | [0, -53, 0, 0] / [0, -53, 0, 0] | 136 / 136 | 頼んだ動き | LS 入力あり 0.0095・入力なし 0 |  |
| index.html | 1280 | もっと見る | button.mj-houou-card.mj-houou-ask-more「もっと見る」 / h2#top_birthdays.mj-pro-heading「誕生日12月17日（木）」 | [0, 294, 0, 0] / [0, 294, 0, 0] | 178 / 178 | 頼んだ動き | 開いた行が押したボタンの上に入り、ボタンが 294px 下がる（押した部品が指の下から動く）。LS 入力あり 0.0326・入力なし 0 | そのまま（開いた後に押した位置を保つかは判断） |
| live/index.html | 390 | 変換中「さ」 | （途中だけ）input#live_filter.mj-saikyo-n-search-input「対局の検索」 | [0, 0, -48, 0] | 199 | ずれ | ✕ が欄の横に出て入力欄が 48px 縮む（押した部品そのものの幅）。結果の描き直しは入力から 500ms 後以降（CLS に入る）。LS 入力あり 0・入力なし 0.3879 | ✕ の場所を最初から取る（欄の内側に重ねる） |
| live/index.html | 390 | 確定「さとう」 | section「第21期女流桜花 決定戦20」 | [0, -308, 0, -90617] | 136 | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.7824 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| live/index.html | 390 | 入力を消す | section「第21期女流桜花 決定戦20」 | [0, 683, 0, -657] | 159 | 頼んだ動き | LS 入力あり 0.1224・入力なし 0 |  |
| live/index.html | 390 | 絞り込みを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 390 | シートで「年」 | div#live_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻る年★お気に入りすべて」 / h2#live_sheet_title.mj-houou-sheet-title「年」 | [0, 125, 0, -125] / [174, 125, -49, 0] | 293 / 293 | 判断がつかない | シートの高さが面の中身で決まり、上端が 125px 動く。LS 入力あり 0.0863・入力なし 0 | シートの高さをそろえる |
| live/index.html | 390 | シートで「2025年」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 390 | 絞り込みを開く(2) |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 390 | シートで「年」 | div#live_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻る年★お気に入りすべて」 / h2#live_sheet_title.mj-houou-sheet-title「年」 | [0, 125, 0, -125] / [174, 125, -49, 0] | 239 / 239 | 判断がつかない | シートの高さが面の中身で決まり、上端が 125px 動く。LS 入力あり 0.0863・入力なし 0 | シートの高さをそろえる |
| live/index.html | 390 | シートで「すべて」 | section「第21期女流桜花 決定戦20」 | [0, 777, 0, -21079] | 266 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 1280 | 変換中「さ」 | （途中だけ）input#live_filter.mj-saikyo-n-search-input「対局の検索」 | [0, 0, -48, 0] | 201 | ずれ | ✕ が欄の横に出て入力欄が 48px 縮む（押した部品そのものの幅）。結果の描き直しは入力から 500ms 後以降（CLS に入る）。LS 入力あり 0・入力なし 0.0814 | ✕ の場所を最初から取る（欄の内側に重ねる） |
| live/index.html | 1280 | 確定「さとう」 | section「第21期女流桜花 決定戦20」 | [0, -308, 0, -87714] | 147 | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.231 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| live/index.html | 1280 | 入力を消す | section「第21期女流桜花 決定戦20」 | [0, 683, 0, -633] | 187 | 頼んだ動き | LS 入力あり 0.0292・入力なし 0 |  |
| live/index.html | 1280 | 絞り込みを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 1280 | シートで「年」 | div#live_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻る年★お気に入りすべて」 / h2#live_sheet_title.mj-houou-sheet-title「年」 | [0, 125, 0, -125] / [179, 125, -49, 0] | 225 / 225 | 判断がつかない | シートの高さが面の中身で決まり、上端が 125px 動く。LS 入力あり 0.0171・入力なし 0 | シートの高さをそろえる |
| live/index.html | 1280 | シートで「2025年」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 1280 | 絞り込みを開く(2) |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 1280 | シートで「年」 | div#live_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻る年★お気に入りすべて」 / h2#live_sheet_title.mj-houou-sheet-title「年」 | [0, 125, 0, -125] / [179, 125, -49, 0] | 173 / 173 | 判断がつかない | シートの高さが面の中身で決まり、上端が 125px 動く。LS 入力あり 0.0171・入力なし 0 | シートの高さをそろえる |
| live/index.html | 1280 | シートで「すべて」 | section「第21期女流桜花 決定戦20」 | [0, 777, 0, -20430] | 324 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| live/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| log/index.html | 390 | 変換中「らー」 |  |  |  | 動きなし | LS 入力あり 0.0858・入力なし 0 |  |
| log/index.html | 390 | 確定「ラーメン」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| log/index.html | 390 | 入力を消す | div.mj-lead「日本プロ麻雀連盟の麻雀プロが」 | [0, 630, 0, 0] | 315 | 頼んだ動き | LS 入力あり 0.0858・入力なし 0 |  |
| log/index.html | 390 | 現在地から探す |  |  |  | 動きなし | LS 入力あり 0.1388・入力なし 0 |  |
| log/index.html | 390 | 利用条件を開く | section#log_result.mj-log-result「探した結果」 / div.mj-lead「日本プロ麻雀連盟の麻雀プロが」 | [0, -27, 0, 3995] / [0, 3967, 0, 185] | 2675 / 2675 | 判断がつかない | 前の操作「現在地から探す」の結果が約 2.7 秒後に届き、説明文の上に差し込まれた（遅れて届く）。押した summary は動かない。LS 入力あり 0・入力なし 0.3341 | 結果の欄の場所を先に取る／読み込み中の表示を出す |
| log/index.html | 390 | 利用条件を閉じる | main#main「ログ × ×現在地 1587」 / details.mj-log-terms「利用条件・出典このページは 」 | [0, 185, 0, -185] / [240, 185, -259, -189] | 183 / 183 | 頼んだ動き | ページの末尾で閉じたのでスクロールの位置が 185px 戻る（押した summary は動かない）。LS 入力あり 0.0001・入力なし 0・スクロール -185 | そのまま |
| log/index.html | 1280 | 変換中「らー」 | div.mj-lead「日本プロ麻雀連盟の麻雀プロが」 | [0, -630, 0, 0] | 518 | 頼んだ動き | LS 入力あり 0.0241・入力なし 0 |  |
| log/index.html | 1280 | 確定「ラーメン」 |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| log/index.html | 1280 | 入力を消す | div.mj-lead「日本プロ麻雀連盟の麻雀プロが」 | [0, 630, 0, 0] | 369 | 頼んだ動き | LS 入力あり 0.0241・入力なし 0 |  |
| log/index.html | 1280 | 現在地から探す | div.mj-lead「日本プロ麻雀連盟の麻雀プロが」 | [0, -586, 0, 0] | 173 | 頼んだ動き | LS 入力あり 0.0299・入力なし 0 |  |
| log/index.html | 1280 | 利用条件を開く | section#log_result.mj-log-result「探した結果」 / div.mj-lead「日本プロ麻雀連盟の麻雀プロが」 | [0, -27, 0, 3974] / [0, 3946, 0, 185] | 2725 / 2725 | 判断がつかない | 前の操作「現在地から探す」の結果が約 2.7 秒後に届き、説明文の上に差し込まれた（遅れて届く）。押した summary は動かない。LS 入力あり 0・入力なし 0.0979 | 結果の欄の場所を先に取る／読み込み中の表示を出す |
| log/index.html | 1280 | 利用条件を閉じる | main#main「ログ × ×現在地 1587」 / details.mj-log-terms「利用条件・出典このページは 」 | [0, 185, 0, -185] / [174, 185, -269, -189] | 142 / 142 | 頼んだ動き | ページの末尾で閉じたのでスクロールの位置が 185px 戻る（押した summary は動かない）。LS 入力あり 0・入力なし 0・スクロール -185 | そのまま |
| pro/compare/index.html | 390 | 変換中「さ」 | p#pro_compare_status.mj-pro-fav-empty / p.mj-lead「日本プロ麻雀連盟の在籍する麻」 | [0, 909, 0, 0] / [0, 909, 0, 0] | 215 / 215 | 頼んだ動き | LS 入力あり 0.1149・入力なし 0 |  |
| pro/compare/index.html | 390 | 確定「ささき」 |  |  |  | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.0858 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| pro/compare/index.html | 390 | 候補の1件目を選ぶ | p#pro_compare_status.mj-pro-fav-empty / p.mj-lead「日本プロ麻雀連盟の在籍する麻」 | [0, -279, 0, 0] / [0, -279, 0, 0] | 129 / 129 | 頼んだ動き | LS 入力あり 0.076・入力なし 0 |  |
| pro/compare/index.html | 390 | 変換中「た」 | p#pro_compare_status.mj-pro-fav-empty / p.mj-lead「日本プロ麻雀連盟の在籍する麻」 | [0, 909, 0, 0] / [0, 909, 0, 0] | 201 / 201 | 頼んだ動き | LS 入力あり 0.1149・入力なし 0 |  |
| pro/compare/index.html | 390 | 確定「たき」 |  |  |  | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.0518 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| pro/compare/index.html | 390 | 候補の1件目を選ぶ | p#pro_compare_status.mj-pro-fav-empty / p.mj-lead「日本プロ麻雀連盟の在籍する麻」 | [0, -459, 0, 0] / [0, -54, 0, 0] | 158 / 158 | 頼んだ動き | LS 入力あり 0.0103・入力なし 0 |  |
| pro/compare/index.html | 390 | 入力を消す | （操作できず） |  |  | 測れず | locator.fill: Timeout 30000ms exceeded. |  |
| pro/compare/index.html | 1280 | 変換中「さ」 | p#pro_compare_status.mj-pro-fav-empty / p.mj-lead「日本プロ麻雀連盟の在籍する麻」 | [0, 909, 0, 0] / [0, 909, 0, 0] | 217 / 217 | 頼んだ動き | LS 入力あり 0.0239・入力なし 0 |  |
| pro/compare/index.html | 1280 | 確定「ささき」 |  |  |  | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.0166 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| pro/compare/index.html | 1280 | 候補の1件目を選ぶ | p#pro_compare_status.mj-pro-fav-empty / p.mj-lead「日本プロ麻雀連盟の在籍する麻」 | [0, -279, 0, 0] / [0, -279, 0, 0] | 124 / 124 | 頼んだ動き | LS 入力あり 0.0147・入力なし 0 |  |
| pro/compare/index.html | 1280 | 変換中「た」 | p#pro_compare_status.mj-pro-fav-empty / p.mj-lead「日本プロ麻雀連盟の在籍する麻」 | [0, 909, 0, 0] / [0, 909, 0, 0] | 145 / 145 | 頼んだ動き | LS 入力あり 0.0239・入力なし 0 |  |
| pro/compare/index.html | 1280 | 確定「たき」 |  |  |  | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.0118 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| pro/compare/index.html | 1280 | 候補の1件目を選ぶ | p#pro_compare_status.mj-pro-fav-empty / p.mj-lead「日本プロ麻雀連盟の在籍する麻」 | [0, -459, 0, 0] / [0, -54, 0, 0] | 177 / 177 | 頼んだ動き | LS 入力あり 0.0022・入力なし 0 |  |
| pro/compare/index.html | 1280 | 入力を消す | （操作できず） |  |  | 測れず | locator.fill: Timeout 30000ms exceeded. |  |
| pro/hisato.sasaki.22/index.html | 390 | お気に入りを押す |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/hisato.sasaki.22/index.html | 390 | お気に入りを外す |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/hisato.sasaki.22/index.html | 390 | カレンダーに追加を開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/hisato.sasaki.22/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/hisato.sasaki.22/index.html | 390 | もっと見る | （操作できず） |  |  | 測れず | locator.click: Timeout 5000ms exceeded. |  |
| pro/hisato.sasaki.22/index.html | 1280 | お気に入りを押す |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/hisato.sasaki.22/index.html | 1280 | お気に入りを外す |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/hisato.sasaki.22/index.html | 1280 | カレンダーに追加を開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/hisato.sasaki.22/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/hisato.sasaki.22/index.html | 1280 | もっと見る | （操作できず） |  |  | 測れず | locator.click: Timeout 5000ms exceeded. |  |
| pro/index.html | 390 | 変換中「さ」 | p#pro_count.visually-hidden「198名」 / table.mj-pro-table「在籍する選手の一覧 名前所属」 | [0, 459, 0, 0] / [0, 459, 0, -47700] | 1949 / 1949 | ずれ | 候補の一覧が本文の流れの中に出て表を 459px 押し下げる（入力から約 1.9 秒後、検索の JSON の到着待ち）。表の列の幅も中身で決まり、見出しが横に動く。LS 入力あり 0.644・入力なし 0.3993 | 候補を表の上に重ねて出す／列の幅を固定する |
| pro/index.html | 390 | 確定「さとう」 | th「所属」 / th「入会期」 | [-6, 0, 4, 0] / [-2, 0, 4, 0] | 222 / 222 | ずれ | 表の列の幅が中身で決まる（見出しが横に 2〜6px 動く）。LS 入力あり 0・入力なし 0.174 | 列の幅を固定する（table-layout: fixed か列ごとの幅） |
| pro/index.html | 390 | 入力を消す | p#pro_count.visually-hidden「1,098名」 / table.mj-pro-table「在籍する選手の一覧 名前所属」 | [0, -459, 0, 0] / [0, -459, 0, 57664] | 1633 / 1633 | ずれ | 表の列の幅が中身で決まる（見出しが横に 8〜20px 動く）。LS 入力あり 0.7341・入力なし 0 | 列の幅を固定する |
| pro/index.html | 390 | 並べ替え: 所属 | tr「藍ありさ北陸42期」 / tr「合澤雄貴九州38期」 | [0, 56392, 0, 0] / [0, 6095, 0, 0] | 1272 / 1272 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 390 | 並べ替え: 入会期 | tr「安里静竜沖縄42期」 / tr「宇都ちょめのすけ沖縄42期」 | [0, 52205, 0, 0] / [0, 52894, 0, 0] | 1547 / 1547 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 390 | 並べ替え: 名前 | tr「荒荒正義東京1期」 / tr「伊藤優孝東京1期」 | [0, 2809, 0, 0] / [0, 6307, 0, 0] | 941 / 941 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 390 | 絞り込みを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 390 | シートで「所属」 | div#pro_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻る所属 ★お気に入りす」 / h2#pro_sheet_title.mj-houou-sheet-title「所属」 | [0, 350, 0, -350] / [166, 350, -33, 0] | 461 / 461 | 判断がつかない | シートの高さが面の中身で決まり、面を替えると上端が 350px 動く。LS 入力あり 0.284・入力なし 0 | シートの高さを面によらずそろえる |
| pro/index.html | 390 | シートで「東京」 | p#pro_count.visually-hidden「585名」 / table.mj-pro-table「在籍する選手の一覧 名前所属」 | [0, 48, 0, 0] / [0, 48, 0, -27189] | 836 / 836 | ずれ | 表の列の幅が中身で決まる（見出しが横に 5〜15px 動く）。表が 48px 下がるのは絞り込みの表示（頼んだ動き）。LS 入力あり 0.1844・入力なし 0 | 列の幅を固定する |
| pro/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 390 | 絞り込みを開く(2) |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 390 | シートで「所属」 | div#pro_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻る所属 ★お気に入りす」 / h2#pro_sheet_title.mj-houou-sheet-title「所属」 | [0, 350, 0, -350] / [166, 350, -33, 0] | 349 / 349 | 判断がつかない | シートの高さが面の中身で決まり、面を替えると上端が 350px 動く。LS 入力あり 0.284・入力なし 0 | シートの高さを面によらずそろえる |
| pro/index.html | 390 | シートで「すべて」 | p#pro_count.visually-hidden「1,098名」 / table.mj-pro-table「在籍する選手の一覧 名前所属」 | [0, -48, 0, 0] / [0, -48, 0, 27189] | 816 / 816 | ずれ | 表の列の幅が中身で決まる。LS 入力あり 0.2766・入力なし 0 | 列の幅を固定する |
| pro/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 390 | お気に入りの保存を開く | details.mj-log-terms「お気に入りの保存お気に入り（」 | [-30, 0, 245, 74] | 1344 | 頼んだ動き | 開いた説明が出る（押した summary は動かない。別に確かめた）。LS 入力あり 0・入力なし 0 | そのまま |
| pro/index.html | 390 | お気に入りの保存を閉じる | details.mj-log-terms「お気に入りの保存お気に入り（」 | [30, 0, -245, -74] | 286 | 頼んだ動き | 開いた説明が出る（押した summary は動かない。別に確かめた）。LS 入力あり 0・入力なし 0 | そのまま |
| pro/index.html | 1280 | 変換中「さ」 | p#pro_count.visually-hidden「198名」 / table.mj-pro-table「在籍する選手の一覧 名前所属」 | [0, 459, 0, 0] / [0, 459, 0, -47700] | 1941 / 1941 | ずれ | 候補の一覧が本文の流れの中に出て表を 459px 押し下げる（入力から約 1.9 秒後、検索の JSON の到着待ち）。表の列の幅も中身で決まり、見出しが横に動く。LS 入力あり 0.2076・入力なし 0.0837 | 候補を表の上に重ねて出す／列の幅を固定する |
| pro/index.html | 1280 | 確定「さとう」 | th「所属」 / th「入会期」 | [-6, 0, 4, 0] / [-2, 0, 4, 0] | 173 / 173 | ずれ | 表の列の幅が中身で決まる（見出しが横に 2〜6px 動く）。LS 入力あり 0・入力なし 0.069 | 列の幅を固定する（table-layout: fixed か列ごとの幅） |
| pro/index.html | 1280 | 入力を消す | p#pro_count.visually-hidden「1,098名」 / table.mj-pro-table「在籍する選手の一覧 名前所属」 | [0, -459, 0, 0] / [0, -459, 0, 57664] | 1206 / 813 | ずれ | 表の列の幅が中身で決まる（見出しが横に 8〜20px 動く）。LS 入力あり 0.2335・入力なし 0 | 列の幅を固定する |
| pro/index.html | 1280 | 並べ替え: 所属 | tr「藍ありさ北陸42期」 / tr「合澤雄貴九州38期」 | [0, 56392, 0, 0] / [0, 6095, 0, 0] | 1268 / 1268 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 1280 | 並べ替え: 入会期 | tr「安里静竜沖縄42期」 / tr「宇都ちょめのすけ沖縄42期」 | [0, 52205, 0, 0] / [0, 52894, 0, 0] | 1368 / 1368 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 1280 | 並べ替え: 名前 | tr「荒荒正義東京1期」 / tr「伊藤優孝東京1期」 | [0, 2809, 0, 0] / [0, 6307, 0, 0] | 1178 / 1178 | 頼んだ動き | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 1280 | 絞り込みを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 1280 | シートで「所属」 | div#pro_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻る所属 ★お気に入りす」 / h2#pro_sheet_title.mj-houou-sheet-title「所属」 | [0, 350, 0, -350] / [171, 350, -33, 0] | 341 / 341 | 判断がつかない | シートの高さが面の中身で決まり、面を替えると上端が 350px 動く。LS 入力あり 0.0549・入力なし 0 | シートの高さを面によらずそろえる |
| pro/index.html | 1280 | シートで「東京」 | p#pro_count.visually-hidden「585名」 / table.mj-pro-table「在籍する選手の一覧 名前所属」 | [0, 48, 0, 0] / [0, 48, 0, -27189] | 497 / 497 | ずれ | 表の列の幅が中身で決まる（見出しが横に 5〜15px 動く）。表が 48px 下がるのは絞り込みの表示（頼んだ動き）。LS 入力あり 0.058・入力なし 0 | 列の幅を固定する |
| pro/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 1280 | 絞り込みを開く(2) |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 1280 | シートで「所属」 | div#pro_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻る所属 ★お気に入りす」 / h2#pro_sheet_title.mj-houou-sheet-title「所属」 | [0, 350, 0, -350] / [171, 350, -33, 0] | 242 / 242 | 判断がつかない | シートの高さが面の中身で決まり、面を替えると上端が 350px 動く。LS 入力あり 0.0549・入力なし 0 | シートの高さを面によらずそろえる |
| pro/index.html | 1280 | シートで「すべて」 | p#pro_count.visually-hidden「1,098名」 / table.mj-pro-table「在籍する選手の一覧 名前所属」 | [0, -48, 0, 0] / [0, -48, 0, 27189] | 742 / 742 | ずれ | 表の列の幅が中身で決まる。LS 入力あり 0.058・入力なし 0 | 列の幅を固定する |
| pro/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 1280 | お気に入りの保存を開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| pro/index.html | 1280 | お気に入りの保存を閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| quiz/index.html | 390 | 選択肢を押す | button.mj-quiz-choice「椎名大介」 / button.mj-quiz-choice「河野高志」 | [0, 2, 0, 0] / [0, 2, 0, 0] | 153 / 153 | ずれ | 答えた選択肢の枠が 1px→2px になり、下の選択肢が 2px 下がる（選択で枠の分だけ動く）。LS 入力あり 0・入力なし 0 | 枠の太さをそろえ、色か内側の影で示す |
| quiz/index.html | 1280 | 選択肢を押す | button.mj-quiz-choice「椎名大介」 / button.mj-quiz-choice「河野高志」 | [0, 2, 0, 0] / [0, 2, 0, 0] | 159 / 159 | ずれ | 答えた選択肢の枠が 1px→2px になり、下の選択肢が 2px 下がる（選択で枠の分だけ動く）。LS 入力あり 0・入力なし 0 | 枠の太さをそろえ、色か内側の影で示す |
| saikyo/2025/index.html | 390 | 年度を開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| saikyo/2025/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| saikyo/2025/index.html | 1280 | 年度を開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| saikyo/2025/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| saikyo/vs/index.html | 390 | 変換中「さ」 | div#saikyo_vs_initial「対戦回数の多いペア森井出洋介」 / p.mj-lead「麻雀最強戦（2011～202」 | [0, 465, 0, 0] / [0, 465, 0, 0] | 246 / 246 | 頼んだ動き | LS 入力あり 0.3222・入力なし 0 |  |
| saikyo/vs/index.html | 390 | 確定「ささき」 | li#mj_suggest_1_0.mj-saikyo-n-suggest-item「佐々木寿人66人」 / div.mj-saikyo-n-row「佐々木寿人66人」 | [0, -56, 0, -1] / [0, -57, 0, 0] | 88 / 88 | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.195 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| saikyo/vs/index.html | 390 | 候補の1件目を選ぶ | （操作できず） |  |  | 測れず | page.evaluate: TypeError: Cannot read properties o |  |
| saikyo/vs/index.html | 390 | 右の欄を押す |  |  |  | 動きなし | LS 入力あり 0.0979・入力なし 0 |  |
| saikyo/vs/index.html | 390 | 右の候補の1件目 | （操作できず） |  |  | 測れず | page.evaluate: TypeError: Cannot read properties o |  |
| saikyo/vs/index.html | 390 | もっと見る |  |  |  | 動きなし | LS 入力あり 0.0889・入力なし 0 |  |
| saikyo/vs/index.html | 1280 | 変換中「さ」 | div#saikyo_vs_initial「対戦回数の多いペア森井出洋介」 / p.mj-lead「麻雀最強戦（2011～202」 | [0, 465, 0, 0] / [0, 465, 0, 0] | 214 / 214 | 頼んだ動き | LS 入力あり 0.0689・入力なし 0 |  |
| saikyo/vs/index.html | 1280 | 確定「ささき」 | li#mj_suggest_1_0.mj-saikyo-n-suggest-item「佐々木寿人66人」 / div.mj-saikyo-n-row「佐々木寿人66人」 | [0, -56, 0, -1] / [0, -57, 0, 0] | 83 / 83 | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.0427 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| saikyo/vs/index.html | 1280 | 候補の1件目を選ぶ | （操作できず） |  |  | 測れず | page.evaluate: TypeError: Cannot read properties o |  |
| saikyo/vs/index.html | 1280 | 右の欄を押す |  |  |  | 判断がつかない | 入力から500ms後以降のずれ（CLS に入る）。LS 入力あり 0.0189・入力なし 0.0153 |  |
| saikyo/vs/index.html | 1280 | 右の候補の1件目 | （操作できず） |  |  | 測れず | page.evaluate: TypeError: Cannot read properties o |  |
| saikyo/vs/index.html | 1280 | もっと見る |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| title/index.html | 390 | 変換中「さ」 | （途中だけ）input#title_filter.mj-saikyo-n-search-input「決勝メンバーの検索」 | [0, 0, -48, 0] | 144 | ずれ | ✕ が欄の横に出て入力欄が 48px 縮む。LS 入力あり 0.0889・入力なし 0.0889 | ✕ の場所を最初から取る |
| title/index.html | 390 | 確定「さとう」 |  |  |  | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.0889 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| title/index.html | 390 | 入力を消す | p.mj-lead「日本プロ麻雀連盟のタイトル戦」 | [0, 2005, 0, 0] | 216 | ずれ | ✕ が消えて入力欄が 48px 広がる（押した部品そのものの幅）。LS 入力あり 0.0889・入力なし 0 | ✕ の場所を最初から取る |
| title/index.html | 390 | 絞り込みを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| title/index.html | 390 | シートで「タイトル戦」 | div#title_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻るタイトル戦★お気に入」 / h2#title_sheet_title.mj-houou-sheet-title「タイトル戦」 | [0, -272, 0, 272] / [141, -272, 17, 0] | 130 / 130 | 判断がつかない | シートの高さが面の中身で決まり、上端が 272px 動く。LS 入力あり 0.1871・入力なし 0 | シートの高さをそろえる |
| title/index.html | 390 | シートで「鳳凰戦」 | div.mj-title-content「お気に入りの選手はまだいませ」 | [0, 48, 0, -1910] | 129 | 頼んだ動き | LS 入力あり 0.7383・入力なし 0 |  |
| title/index.html | 390 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| title/index.html | 390 | 絞り込みを開く(2) |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| title/index.html | 390 | シートで「タイトル戦」 | div#title_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻るタイトル戦★お気に入」 / h2#title_sheet_title.mj-houou-sheet-title「タイトル戦」 | [0, -272, 0, 272] / [141, -272, 17, 0] | 198 / 198 | 判断がつかない | シートの高さが面の中身で決まり、上端が 272px 動く。LS 入力あり 0.1871・入力なし 0 | シートの高さをそろえる |
| title/index.html | 390 | シートで「すべて」 | div.mj-title-content「お気に入りの選手はまだいませ」 / li.mj-title-holder「鳳凰戦白鳥翔」 | [0, -48, 0, 1910] / [0, 1480, 0, 0] | 189 / 189 | 頼んだ動き | LS 入力あり 0.7383・入力なし 0 |  |
| title/index.html | 390 | シートを閉じる | a.mj-title-holder-card「十段戦岡本和也」 / span.mj-title-holder-name「岡本和也」 | [-3, -5, 5, 5] / [-3, -1, 5, 2] | 116 / 116 | ずれ | シートを閉じた指の位置の保持者カードに hover の持ち上げ・拡大（scale 1.03）が当たる。hover: hover の外なのでタッチでも残る。LS 入力あり 0・入力なし 0 | hover を @media (hover: hover) に入れる（D6 の既決） |
| title/index.html | 1280 | 変換中「さ」 | （途中だけ）input#title_filter.mj-saikyo-n-search-input「決勝メンバーの検索」 | [0, 0, -48, 0] | 169 | ずれ | ✕ が欄の横に出て入力欄が 48px 縮む。LS 入力あり 0.026・入力なし 0.0197 | ✕ の場所を最初から取る |
| title/index.html | 1280 | 確定「さとう」 |  |  |  | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.0174 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| title/index.html | 1280 | 入力を消す | p.mj-lead「日本プロ麻雀連盟のタイトル戦」 | [0, 2060, 0, 0] | 222 | ずれ | ✕ が消えて入力欄が 48px 広がる（押した部品そのものの幅）。LS 入力あり 0.026・入力なし 0 | ✕ の場所を最初から取る |
| title/index.html | 1280 | 絞り込みを開く |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| title/index.html | 1280 | シートで「タイトル戦」 | div#title_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻るタイトル戦★お気に入」 / h2#title_sheet_title.mj-houou-sheet-title「タイトル戦」 | [0, -272, 0, 272] / [146, -272, 17, 0] | 156 / 156 | 判断がつかない | シートの高さが面の中身で決まり、上端が 272px 動く。LS 入力あり 0.0362・入力なし 0 | シートの高さをそろえる |
| title/index.html | 1280 | シートで「鳳凰戦」 | div.mj-title-content「お気に入りの選手はまだいませ」 | [0, 48, 0, -1960] | 130 | 頼んだ動き | LS 入力あり 0.2347・入力なし 0 |  |
| title/index.html | 1280 | シートを閉じる |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| title/index.html | 1280 | 絞り込みを開く(2) |  |  |  | 動きなし | LS 入力あり 0・入力なし 0 |  |
| title/index.html | 1280 | シートで「タイトル戦」 | div#title_sheet.mj-houou-sheet.mj-pro-sheet「‹ 戻るタイトル戦★お気に入」 / h2#title_sheet_title.mj-houou-sheet-title「タイトル戦」 | [0, -272, 0, 272] / [146, -272, 17, 0] | 142 / 142 | 判断がつかない | シートの高さが面の中身で決まり、上端が 272px 動く。LS 入力あり 0.0362・入力なし 0 | シートの高さをそろえる |
| title/index.html | 1280 | シートで「すべて」 | div.mj-title-content「お気に入りの選手はまだいませ」 / li.mj-title-holder「鳳凰戦白鳥翔」 | [0, -48, 0, 1960] / [0, 1520, 0, 0] | 135 / 135 | 頼んだ動き | LS 入力あり 0.2347・入力なし 0 |  |
| title/index.html | 1280 | シートを閉じる | a.mj-title-holder-card「十段戦岡本和也」 / span.mj-title-holder-name「岡本和也」 | [-3, -5, 5, 5] / [-3, -1, 5, 2] | 123 / 123 | ずれ | シートを閉じた指の位置の保持者カードに hover の持ち上げ・拡大（scale 1.03）が当たる。hover: hover の外なのでタッチでも残る。LS 入力あり 0・入力なし 0 | hover を @media (hover: hover) に入れる（D6 の既決） |
| wayhome/index.html | 390 | 変換中「さ」 |  |  |  | 動きなし | LS 入力あり 0.0734・入力なし 0 |  |
| wayhome/index.html | 390 | 確定「さとう」 | section.mj-video-episodes.mj-fullbleed「エピソード（全46回） 総再」 | [0, 29, 0, -1512] | 176 | 判断がつかない | 確定で候補・結果を描き直す。入力から 500ms 後以降のずれがある（CLS に入る）。LS 入力あり 0・入力なし 0.0052 | 候補を重ねて出す／描き直す範囲の高さを保つ |
| wayhome/index.html | 390 | 入力を消す | section.mj-video-episodes.mj-fullbleed「エピソード（全46回） 総再」 | [0, -29, 0, 14071] | 241 | 頼んだ動き | LS 入力あり 0.0052・入力なし 0 |  |
| wayhome/index.html | 1280 | 変換中「さ」 |  |  |  | 動きなし | LS 入力あり 0.0882・入力なし 0 |  |
| wayhome/index.html | 1280 | 確定「さとう」 | button#info_filter_clear.mj-houou-clear「入力を消す」 | [-166, 0, 0, 0] | 180 | ずれ | 入力欄が 166px 縮み ✕ が出る（390px では欄は縮まない）。LS 入力あり 0・入力なし 0.0193 | ✕ の場所を最初から取る |
| wayhome/index.html | 1280 | 入力を消す | p.mj-lead「YouTubeチャンネル「日」 | [0, 3089, 0, 0] | 239 | 頼んだ動き | LS 入力あり 0.0461・入力なし 0 |  |

分類の件数（見直し後）: {'動きなし': 75, '頼んだ動き': 54, 'ずれ': 21, '判断がつかない': 36, '測れず': 14}  操作の総数: 200


### 手順3: 動きの棚卸しとスマホの静的な洗い出し

新しい文脈のサブエージェント（読むだけ、ファイル・git は触らない）に任せ、返ってきた表を写した。主張のうち次を実物で確かめた: style.css の `transition` を含む行が 12 行（2333・2351・2532・2549・3076・3091・3106・3158・3181・3197・5463・6113）、`:root { scroll-behavior: smooth }` が `@media (prefers-reduced-motion: no-preference)` の中（28〜32 行）、`.mj-pro-ics-url` の `font-size: 0.8125rem`（4563 行）、assets/title.js:491 の `window.scrollBy(0, …)` に `behavior` が無い。

対象: 作業ツリーの現物（読むだけ。2026-12-17）。`style.min.css` は `scripts/build_style_min.py` が `style.css` からコメントと空白を落として書く写し（一致は `scripts/tests/test_style_min.py` が確かめる。規則の並べ替え・値の書き換えはしない）なので二重に数えず、行番号は `style.css` で書く。
`style.css` の `transition` を含む行は 12 行（2333・2351・2532・2549・3076・3091・3106・3158・3181・3197・5463・6113。うち 3181・3197・2351・2549・5463 は `transition: none`、6113 はコメント）で、指示文の「12 行」と一致する。
`assets/` の CSS で動きがあるのは `assets/ryoei/world.css` だけ（`calendar.css`・`quiz.css`・`top.css`・`resource_dictionary.css`・`start/start.css` には `transition`・`animation` が無い）。手書きのページ（`404.html`・`start/index.html`）には `<style>` も style 属性も無い。生成スクリプト（`scripts/generate_*.py`・`scripts/lib/`）が埋め込む CSS・JS の文字列には動きが無い（`scripts/promo_video/` は動画の撮影用でページに出ないので外した）。

#### 3-1. 動きの全件

25 件（CSS 13・JS 12）。

| # | 場所（ファイル:行・節／セレクタ） | 対象のプロパティ | 時間 | カーブ | reduced-motion で止まるか（根拠） | 何のための動きか | 頻度 |
|---|---|---|---|---|---|---|---|
| M1 | style.css:28-32 Reboot（Bootstrap から移した規則）`:root` | `scroll-behavior: smooth`（ページ内リンク・`behavior` を書かない JS のスクロールが滑らかになる） | ブラウザ任せ | ブラウザ任せ | 止まる（規則そのものが `@media (prefers-reduced-motion: no-preference)` の中、28 行） | 位置関係 | 全ページ（本文へのスキップリンク・ページ内リンク・下の J10〜J12 のスクロール） |
| M2 | style.css:2332-2339 最強戦の卓・写真カード `a.mj-saikyo-card`（:hover は 2336） | `box-shadow`・`transform`（:hover で `translateY(-2px) scale(1.03)`） | .2s | 既定（ease） | 止まる（2349-2357 で `transition: none`・:hover の `transform: none`。影の変化は残る） | 手応え（hover） | 写真カードがリンクのページでマウスを乗せたとき（saikyo/ の卓・対局、live/ の出演者、mtsuku/・study/ の各話）。`hover: hover` の外なのでタッチでも押した後に残る |
| M3 | style.css:2531-2538 タイトル戦の保持者カード `a.mj-title-holder-card`（:hover は 2535） | `box-shadow`・`transform`（同上 `translateY(-2px) scale(1.03)`） | .2s | 既定（ease） | 止まる（2547-2555） | 手応え（hover） | title/ の入口の保持者カード（21 枚）にマウスを乗せたとき。タッチでも残る |
| M4 | style.css:3072-3077 順位変動の土台 `.mj-race-table` | `height` | 0.45s | `var(--mj-race-ease)` = `cubic-bezier(0.2, 0.8, 0.2, 1)`（2974） | 止まる（3192-3199） | 状態の変化（人数・帯の有無で表の高さが変わる。assets/league_race.js:383 が高さを書く） | race/（鳳凰戦・女流桜花・WRC・WRC-R）で期・リーグを替えたとき、再生で帯が入るとき |
| M5 | style.css:3080-3092 同 `.mj-race-rk`（順位のマス） | `transform`（league_race.js:376 が `translateY`）・`background-color` | 0.45s／0.3s | 同上 cubic-bezier／既定（ease） | 止まる（3192-3199） | 位置関係（帯が入ると下へずれる）・状態の変化（帯の範囲の色） | race/ で再生したとき・表を組み直したとき |
| M6 | style.css:3094-3107 同 `.mj-race-row`（選手の行） | `transform`（league_race.js:471 が `translateY`）・`background-color` | 0.45s／0.3s | 同上 cubic-bezier／既定（ease） | 止まる（3192-3199。再生自体も J5 のとおり最終の状態だけ出す） | 位置関係（順位の入れ替わり） | race/ で再生したとき |
| M7 | style.css:3147-3159 同 `.mj-race-band`（昇級・降級の帯。入替戦の帯は 4159-4165 が同じ動きを使う） | `transform`（`translateX(±102%)` から滑り込む。3170-3176） | 0.55s | 同上 cubic-bezier | 止まる（3192-3199） | 状態の変化（再生の始まりに帯が入る） | race/ で再生を押したとき |
| M8 | assets/ryoei/world.css:99-113 「良栄」の入口 `.ryoei-enter`（`@keyframes ryoei-breathe` 121-126） | `animation`（`box-shadow`・`opacity` 0.75 まで） | 3.2s・**無限** | ease-in-out | 止まる（555-561 で `animation: none`。加えて reduce では world.js:38 が「入る」を出さない） | 飾り（「入る」へ誘う） | r/（未公開）を開いている間ずっと（**自動再生**） |
| M9 | assets/ryoei/world.css:258-266 動画の一覧 `.ryoei-media-link img`（:hover/:focus-visible は 268-271） | `filter`（灰色寄り → なし） | 0.3s | 既定（ease） | **止まらない**（555-561 に入っていない。一覧は reduce でも出る） | 手応え・飾り | r/ の一覧の動画の写真にマウスを乗せた・フォーカスしたとき。`hover: hover` の外 |
| M10 | assets/ryoei/world.css:310-317 空間の暗転 `.ryoei-fade`（`.is-open` で 0、319-321） | `opacity` | 1.6s | ease | CSS では止まらない（555-561 に無い）。ただし reduce では空間そのものを出さない（world.js:38-39）ので実質止まる | 状態の変化（空間に入るときの暗転明け） | r/ で「入る」を押したとき |
| M11 | assets/ryoei/world.css:361-375 操作のヒント `.ryoei-hint`（`:empty` で 0、378-380） | `opacity` | 0.4s | 既定（ease） | M10 と同じ（CSS では止まらない・空間を出さないので実質止まる） | 説明（ヒントが消える） | r/ の空間でヒントが入れ替わる・消えるとき |
| M12 | assets/ryoei/world.css:444-454 前面 `.ryoei-viewer`（`@keyframes ryoei-rise` 537-541） | `opacity`（0 から） | 0.5s | ease-out | 止まる（555-561） | 状態の変化（前面が開く） | r/ の空間で動画・出演を開いたとき |
| M13 | assets/ryoei/world.css:501-513 紙片 `.ryoei-note`（`@keyframes ryoei-note` 530-535） | `opacity`・`transform`（`translate(-50%,-20%) rotate(6deg) scale(0.9)` から） | 0.7s | cubic-bezier(0.2, 0.8, 0.2, 1) | 止まる（555-561） | 飾り・状態の変化（紙片が浮かぶ） | r/ の空間で牌に触れたとき |
| J1 | assets/league.js:1736-1897 リーグの推移のグラフ `leagueChart` の `start()`・`frame()`（requestAnimationFrame） | SVG のカメラ（`transform` の行列）・山の帯の `y`/`height`（SVG 属性、1601-1605）・`opacity`・顔の位置 | 落下 900ms（1139）＋寄る・生える 2200ms（1140）＋止まる 1200ms（1141）＋1期 350〜1000ms（1144-1145、昇級・降級は＋500ms）＋ズームアウト 1100ms（1143）。全体の上限 25,000ms（1146） | 落下は縦が2乗（重力・ease-in 相当）で着地で弾む（1795-1800）、寄りは ease-in-out の2次（1807・1836）、生える・ズームアウトは ease-out の3次（1830・1834・1880）、カメラの追従は 260ms の指数（1149・1868） | 止まる（1229 で matchMedia、1676 で reduce なら再生ボタンを隠す、1729 で reduce なら始めない） | 説明（その選手のリーグの道のりを見せる） | houou/・ouka/・wrcr/ の個人成績の「リーグ」タブで ▶ を押したとき（jwrc/ は `noLeagues` でタブ無し、71 行） |
| J2 | assets/league.js:1651-1664 到達の王冠 `follow()`・`arrive()` | SVG の `transform`・`opacity`（sin で出て消える） | 1200ms | sin | 止まる（J1 の中だけで動く） | 飾り・説明（鳳凰位・決勝への到達） | J1 の再生で到達した期 |
| J3 | assets/league.js:1576-1597 写真の写しが落ちる `dropStart()`/`dropAt()` | HTML の `transform`（translate＋scale） | J1 の落下 900ms | J1 と同じ | 止まる（J1 の中だけ） | 位置関係（名前の面の写真からグラフへ） | J1 の再生の最初 |
| J4 | assets/league.js:1546-1560 `bringIntoView()` | `window.scrollBy({ behavior: 'smooth' })` | ブラウザ任せ | ブラウザ任せ | 止まる（`start()` からだけ呼ばれ、`start()` は reduce では呼ばれない、1729） | 位置関係（グラフを画面に入れる） | J1 の再生を押したとき、グラフの下が画面の外なら |
| J5 | assets/league_race.js:532-583 順位変動の再生 `kick()`/`tick()`（requestAnimationFrame） | ポイントの数字（数え上げ）・節のラベルの塗り（`--p` → `clip-path`、515 と style.css:3063-3070）・行の `translateY`（M6 の transition で動く）・`.rise` の影（466-469、480ms で外す） | 1節 3000ms（8 行 COUNT_MS）、節の間 700ms（9 行）、帯が入るのを待つ 650ms（10 行）。節の数だけ続く | 数え上げは等速（線形、563） | 止まる（41 で matchMedia、591-593 で reduce なら最後の状態へ跳ぶ） | 説明（期の順位の移り変わり） | race/ で再生を押したとき |
| J6 | assets/league_race.js:597-603 再生の始まりに表まで送る | `window.scrollBy({ behavior: 'smooth' })` | ブラウザ任せ | ブラウザ任せ | 止まる（591 の reduce の return より後） | 位置関係 | race/ で再生を押したとき、表が下にあれば |
| J7 | assets/ryoei/world.js:1521-1566 空間の描画のループ（requestAnimationFrame） | WebGL の描画（歩く・見回す・カメラ）・水面の光を流す（1555-1558）・粒子を 8コマ/秒で揺らす（1559-1564、`.ryoei-grain` の `transform` を乱数で） | 入っている間ずっと | — | 止まる（world.js:38-39 で reduce なら空間を出さない） | 操作の結果（歩く）・飾り（水面・粒子の揺れ） | r/ で「入る」を押した後 |
| J8 | assets/ryoei/world.js:1532-1534 | requestAnimationFrame の次に `.ryoei-fade` へ `is-open`（M10 を起こす） | M10 | M10 | 止まる（J7 と同じ） | 状態の変化 | r/ で「入る」を押したとき |
| J9 | assets/ryoei/world.js:1356-1359 空間を閉じた後、いた場所の節へ戻す | `target.scrollIntoView()`（`behavior` 無し → M1 の smooth を継ぐ） | ブラウザ任せ | ブラウザ任せ | 止まる（M1 が no-preference のときだけ） | 位置関係 | r/ で空間を閉じたとき |
| J10 | assets/title.js:478-494 `closeOthers()` | `window.scrollBy(0, Δ)`（`behavior` 無し → M1 の smooth を継ぐ） | ブラウザ任せ | ブラウザ任せ | 止まる（M1 が no-preference のときだけ） | 位置関係（上の行を閉じても押した行の画面上の位置を保つ補正） | title/ の検索結果で、別の人の行を開いているときに行を開いたとき |
| J11 | assets/suggest.js:114-116 候補を ↑↓ で選んだとき | `scrollIntoView({ block: 'nearest' })`（`behavior` 無し。一覧の箱の中は一瞬、ページ全体が動くときは M1 の smooth を継ぐ） | ブラウザ任せ | ブラウザ任せ | 止まる（M1 と同じ） | 位置関係 | `scrollActive` を渡すページ（pro.js:1306 の比べる欄）で ↑↓ を押したとき |
| J12 | assets/league_race.js:459-469（render の中） | `.rise`（手前に出す影）を付けて 480ms 後に外す | 480ms（影は transition なしで付く・消える） | — | 一部（reduce でも J5 の `jump()` が `render()` を呼ぶので、上がった行に影が 480ms 付く） | 位置関係（追い越した行を手前に） | race/ の再生中 |

表に入れなかったもの（止めている根拠として使った・動きではない）:
- `transition: none`: style.css:2351・2549・3181（`.snap` で動きなしで最初の並びに戻す）・3197・5463（`.mj-houou-term-chev`。打ち消す元の transition は現行の CSS に無い）。world.css:559 の `animation: none`。
- `behavior: 'instant'` を明示して M1 の smooth を打ち消しているスクロール: assets/league.js:548（タブを替えてもタブの行の位置を保つ）・1103（?name= の行へ送る）、assets/saikyo.js:968（league.js:548 と同じ形）。
- JS が位置を書くが動かすための時間を持たないもの: league.js:1026・1939-1940（吹き出しの位置）、league_race.js:380（帯の `top`）・493（再生ボタンの `top`）、world.js:1086-1104（スティックが指に付いていく）。

#### 3-2. 件数と場所

| 項目 | 件数 |
|---|---|
| a. `transition: all`・プロパティを書いていない transition | 0 |
| b. `ease-in` | 0（`ease-in-out` は 1） |
| c. 300ms を超える transition・animation | CSS 9（style.css 4・world.css 5）＋ JS 2（J1・J5） |
| d. `transform`・`opacity` 以外を動かすもの | レイアウトを動かすもの 1（CSS）＋参考 1（JS の SVG）／色系 6 |
| e. reduced-motion で止まらないもの | 1（ほかに CSS では止まらないが実質止まる 2・一部 1） |
| f. `@media (hover: hover)` の外にある `:hover` の規則 | 23（中にあるのは 4） |
| g. `font-size` が 16px 未満の `input`・`textarea`・`select` | 1 |
| h. `100vh` | 0（`dvh`・`svh`・`vh` は別記 3） |
| i. 押せる部品のうち `:active` の見た目が無いもの | 67 クラス（有り 18・一部 1） |

**a. `transition: all`・プロパティなし: 0 件。** 書かれている transition はすべてプロパティを名指ししている（M2〜M7・M9〜M11）。

**b. `ease-in`: 0 件。** `ease-in-out` は 1 件: world.css:112 `.ryoei-enter`（ryoei-breathe）。参考に、JS の J1 の落下は縦が2乗の加速（ease-in 相当、league.js:1795-1800「重力で落ち」）、J1 の寄りは ease-in-out の2次（1807・1836）。

**c. 300ms を超えるもの: CSS 9 件・JS 2 件。**
- style.css:3076 `.mj-race-table` height 0.45s
- style.css:3091 `.mj-race-rk` transform 0.45s
- style.css:3106 `.mj-race-row` transform 0.45s
- style.css:3158 `.mj-race-band` transform 0.55s
- world.css:112 `.ryoei-enter` animation 3.2s 無限
- world.css:316 `.ryoei-fade` opacity 1.6s
- world.css:374 `.ryoei-hint` opacity 0.4s
- world.css:454 `.ryoei-viewer` animation 0.5s
- world.css:512 `.ryoei-note` animation 0.7s
- JS: J1 league.js のリーグの推移（段ごとに 900〜2200ms、全体で最長 25 秒）・J2 王冠 1200ms／J5 league_race.js の順位変動（1節 3000ms＋700ms）・J12 の影 480ms。J7（空間の描画）は時間で区切らない常時のループ。
- 300ms ちょうど（超えないので数えない）: style.css:3091・3106 の background-color 0.3s、world.css:265 の filter 0.3s。

**d. `transform`・`opacity` 以外を動かすもの。**
- レイアウトを動かすもの（幅・高さ・位置・余白）: 1 件。style.css:3076 `.mj-race-table` の `height` 0.45s（表の下の中身ごと動く）。参考: J1 は SVG の中の `y`・`height` 属性を毎フレーム書く（league.js:1601-1605。SVG の中なのでページのレイアウトは動かない）。
- 色系（レイアウトを動かさない）: 6 件。style.css:2333 `a.mj-saikyo-card` の box-shadow、2532 `a.mj-title-holder-card` の box-shadow、3091 `.mj-race-rk` の background-color、3106 `.mj-race-row` の background-color、world.css:265 `.ryoei-media-link img` の filter、world.css:121-126 `ryoei-breathe` の box-shadow（opacity と一緒）。
- スクロール位置（レイアウトではない）: M1・J4・J6・J9・J10・J11。

**e. reduced-motion で止まらないもの: 1 件。**
- world.css:258-266 `.ryoei-media-link img` の filter 0.3s（r/ の一覧は reduce でも出る。555-561 の reduce の規則に入っていない）。
- CSS では止まらないが、reduce では空間そのものを出さないので実質止まる（2 件）: world.css:316 `.ryoei-fade`、world.css:374 `.ryoei-hint`（world.js:38-39）。
- 一部（1 件）: J12 league_race.js:466-469 の `.rise` の影（reduce の `jump()` でも付いて 480ms で消える。動きの補間は無い）。
- 止まる側の根拠: style.css:28（M1）、2349-2357（M2）、2547-2555（M3）、3192-3199（M4〜M7）、world.css:555-561（M8・M12・M13）、league.js:1229・1676・1729（J1〜J4）、league_race.js:41・591-593（J5・J6）、world.js:38-39（J7・J8・M10・M11）。

**f. `@media (hover: hover)` の外の `:hover`: 23 件**（見た目を付ける 17・打ち消す 6）。中にあるのは 4 件（style.css:4137 `.mj-houou-race .mj-race-nd:hover`、4142 `a.mj-race-chip:hover`、6153 `.mj-race-round:not(:disabled):hover`、6157 `.mj-race-seg button…:hover`）。`any-hover` は使われていない。
- 見た目を付ける（17）:
  - style.css:129 `a:hover`（Bootstrap のリンク色）
  - style.css:458 `.mj-table tbody tr:hover > td, … > th`（#d6e9f8）
  - style.css:542 `body.mj-nav-only-page .mj-table tbody tr:hover > td, … > th`（`prefers-color-scheme: dark` の中）
  - style.css:833 `.mj-video-player-link:hover .mj-video-player-photo`（:focus-visible と同じ規則）
  - style.css:900 `.mj-video-btn:hover`
  - style.css:904 `.mj-video-btn-primary:hover`
  - style.css:979 `.mj-video-card-link:hover`
  - style.css:1260 `.mj-video-hero a.mj-video-back:hover`
  - style.css:1318 `.mj-video-prevnext-link:hover`
  - style.css:2336 `a.mj-saikyo-card:hover`（持ち上げ・拡大。M2）
  - style.css:2535 `a.mj-title-holder-card:hover`（持ち上げ・拡大。M3）
  - style.css:2698 `.mj-title-video:hover .mj-title-video-tag`（下線。:focus-visible と同じ規則）
  - style.css:5240 `.mj-houou-suggest-item:hover`（`[aria-selected="true"]` と同じ規則）
  - style.css:5246 `.mj-houou-suggest-item:is(:hover, [aria-selected="true"]) :is(…)`（字の色）
  - style.css:7046 `.mj-houou-forecast .mj-fc-table tr.has-link:hover td`（地をページの地に）
  - world.css:115 `.ryoei-enter:hover`（:focus-visible と同じ規則）
  - world.css:268 `.ryoei-media-link:hover img`（:focus-visible と同じ規則。M9）
- 打ち消す（6。前の規則の hover を消すためのもの）:
  - style.css:2354 `a.mj-saikyo-card:hover`（reduce の中、transform: none）
  - style.css:2552 `a.mj-title-holder-card:hover`（reduce の中、transform: none）
  - style.css:5158 `.mj-houou .mj-houou-card:hover`（background: none）
  - style.css:5395 `.mj-houou-term-hit:hover`（background: none）
  - style.css:5663 `.mj-houou-chiplink:hover`（background: none）
  - style.css:5782 `.mj-houou-rank tbody tr:hover td`（background: none）

**g. `font-size` が 16px 未満の入力欄: 1 件。**
- style.css:4563-4574 `.mj-pro-ics-url`（`font-size: 0.8125rem` = 13px、`type="text" readonly`）。出る場所: pro/ の個別ページ（約 1,100 枚）・calendar/・start/ のカレンダー登録のシート。ふだんは `hidden` で、コピーに失敗したときだけ出して `focus()`・`select()` する（assets/pro.js:936-941、assets/calendar.js:90-94）。readonly の欄に iOS が拡大するかは実機で確かめていない。
- 16px 以上のもの（確かめた）: `.mj-houou-search-input` 1rem（style.css:3262、コメントに iPhone の拡大の理由）、`.mj-saikyo-n-search-input` 16px（1788）、`.mj-saikyo-n-vs-input` 16px（1985）、`.mj-filterbar .mj-filter-input` 16px（1141。`.mj-filter-input` 4 枚はすべて `.mj-filterbar` の中、scripts/lib/wayhome.py:309-313）、`.mj-houou-ask-input` 16px（6334）。根は `:root { font-size: 1rem }`（style.css:11）で、入力欄は Reboot の `font-size: inherit`（166）だが上の5つはすべて明示している。`textarea`・`select` は生成物にも JS にも無い。

**h. `100vh`: 0 件。** 別記: `vh` 1 件（style.css:747 `.mj-video-hero` の `min-height: clamp(420px, 72vh, 640px)`、帰り道・Mつく・女流勉強会・プロテストの各話のヒーロー）、`dvh` 1 件（style.css:6030 `.mj-houou-sheet` の `max-height: 85dvh`）、`svh` 1 件（world.css:50 `.ryoei-hero` の `min-height: calc(100svh - 72px)`）。JS・生成スクリプトに vh は無い。

**i. 押せる部品と `:active`。** `:active` の規則は 20 件（style.css 18・quiz.css 1・resource_dictionary.css 1。すべて地を `--mj-n-pressed` にするか写真を `opacity: 0.7` にする。`transform` を使うものは無い）。部品のクラス（生成済みの HTML の `<button>`・`<summary>`・class 付きの `<a>`・`role="button"` と、JS が作る同じもの）ごとに:

| クラス | 要素 | 主な場所 | `:active` | 根拠（style.css の行。ほかのファイルは名を書く） |
|---|---|---|---|---|
| mj-houou-card（ask-more・ask-player・start-row を含む） | a・button | houou/ ほか・pro/・calendar/・トップ・start/ | 有り | 5163 `.mj-houou .mj-houou-card:active` |
| mj-houou-div-row | a（JS） | 部門別の行（league.js・saikyo.js） | 有り | 5826、1715（最強戦は写真も） |
| mj-houou-player-link | a（JS） | 最近見た選手（league.js・saikyo.js） | 有り | 3363（子を opacity 0.7） |
| mj-houou-term-hit | a・button（JS） | 期別の行（league.js） | 有り | 5386（`:has`） |
| mj-houou-rank-name | a | ランキングの表の名前 | 有り（行） | 5786-5790 `.mj-houou-rank tbody tr:active` |
| mj-pro-row-link | a | pro/ の一覧の名前 | 有り（行） | 4837 `.mj-pro-table tbody tr:active` |
| mj-pro-ics-copy | button | カレンダー登録のシート | 有り | 4534（`:has`） |
| mj-houou-ask-next-chip | button（JS） | 質問の答えの次の質問（top_ask.js） | 有り | 6457 |
| mj-nav-row | a（JS）・button | ≡ のメニューの行（nav.js）・live/・title/ | 有り | 6295 |
| mj-log-suggest-item | button（JS） | log/ の候補 | 有り | 6613 |
| mj-saikyo-n-row-link（mj-saikyo-n-row） | a | live/・saikyo/・title/ の行 | 有り | 1832 |
| mj-saikyo-n-sheet-item | a | saikyo/ のシートの行 | 有り | 1578 |
| mj-saikyo-n-suggest-item | li（JS） | saikyo/ の候補 | 有り | 1916 |
| mj-saikyo-n-more | button | saikyo/・title/ の「もっと見る」 | 有り | 1961 |
| mj-title-result-toggle | button（JS） | title/ の検索結果の行 | 有り | 2580 |
| mj-title-result-period | a（JS） | title/ の期の一覧 | 有り | 2617 |
| mj-quiz-choice | button | quiz/ の選択肢 | 有り | quiz.css:56 |
| mj-dic-btn | button | resource_dictionary.html・start/ | 有り | resource_dictionary.css:32 |
| mj-saikyo-card | a | saikyo/ の卓・対局、live/、mtsuku/・study/ の各話 | 一部 | 1715 は `.mj-saikyo-table-page .mj-live-players:not(.mj-live-staff)` の中だけ（live/・各話の出演者には無い） |
| mj-cal-row | button | calendar/・start/ | 無し | — |
| mj-houou-ask-submit | button（JS） | 質問欄の送信（nav.js、全ページ） | 無し | — |
| mj-houou-ask-summary | summary（JS） | 質問欄（nav.js） | 無し | — |
| mj-houou-chiplink | a | houou/・ouka/・jwrc/・wrcr/・saikyo/ のチップ | 無し | 5663 は hover を消すだけ |
| mj-houou-clear | button | 検索欄の ✕（14 の型） | 無し | — |
| mj-houou-floor-toggle | button | 部門の規定の ⓘ | 無し | — |
| mj-houou-lg-replay | button（JS） | J1 の再生ボタン | 無し | — |
| mj-houou-picker | button | race/ の期・リーグ ▾ | 無し | — |
| mj-houou-race-retry | button（JS） | race/ の読み込み直し | 無し | — |
| mj-houou-recent-remove | button（JS） | 最近見た選手の ✕（suggest.js） | 無し | — |
| mj-houou-seg-btn | button（JS） | 個人成績のタブ（league.js・saikyo.js） | 無し | — |
| mj-houou-sheet-done（mj-nav-sheet-close） | button | シートの「閉じる」（≡・絞り込み、約 1,100 枚） | 無し | — |
| mj-houou-suggest-item・mj-houou-suggest-link | li・a（JS） | 検索の候補（suggest.js・title.js） | 無し | 5240 は :hover と `aria-selected` だけ |
| mj-live-more | a | live/・saikyo/（約 7,300 個） | 無し | — |
| mj-live-n-row | a | live/ の行（約 2,100 個） | 無し | — |
| mj-log-card | a | log/・live/ | 無し | — |
| mj-log-geo | button | log/ | 無し | — |
| mj-log-more | button（JS） | log/ の「もっと見る」 | 無し | — |
| mj-log-post-photo | a（JS） | log/ の写真 | 無し | — |
| mj-log-tag | button（JS） | log/ の絞り込みを外すタグ | 無し | — |
| mj-log-terms-button | summary | log/・pro/ | 無し | — |
| mj-nav-band-ask | button（JS） | 共通ナビの帯の質問（navbar.js、全ページ） | 無し | — |
| mj-nav-band-menu | button（JS） | 共通ナビの ≡（navbar.js、全ページ） | 無し | — |
| mj-nav-band-logo | a（JS） | 共通ナビのロゴ（navbar.js） | 無し | — |
| mj-pro-action | button | pro/ の個別ページ（約 1,100）・live/・title/ | 無し | — |
| mj-pro-book-cover | a | pro/・トップの書籍 | 無し | — |
| mj-pro-cat | button | 絞り込みのカテゴリの行 | 無し | — |
| mj-pro-chip | a | pro/ の個別ページのチップ（約 6,200 個） | 無し | — |
| mj-pro-compare-link（-value） | a | pro/ の比べる | 無し | — |
| mj-pro-fav | button | pro/ の ★・start/ | 無し | — |
| mj-pro-filter-btn | button | 絞り込みのアイコン（pro/・live/・title/） | 無し | — |
| mj-pro-filter-clear | button | 「絞り込みを解除」 | 無し | — |
| mj-pro-plan | a | pro/・トップの予定 | 無し | — |
| mj-pro-recent-link・mj-pro-recent-remove | a・button（JS） | pro/ の最近見た選手 | 無し | — |
| mj-pro-sheet-back | button | 絞り込みの「‹ 戻る」 | 無し | — |
| mj-pro-sheet-close | button | シートの ✕（約 1,100 枚） | 無し | — |
| mj-pro-sns | a | pro/ の個別ページの SNS | 無し | — |
| mj-pro-sort | button | pro/ の並べ替え | 無し | — |
| mj-pro-value | button | 絞り込みの値の行 | 無し | — |
| mj-pro-vs-link | a（JS） | pro/ の比べる | 無し | — |
| mj-quiz-link-btn | button | quiz/ | 無し | — |
| mj-race-nd | button（JS） | race/ の節のラベル | 無し | 4137 は hover: hover の中の :hover だけ |
| mj-race-play | button（JS） | race/ の再生 | 無し | — |
| mj-race-round | button | race/ の ‹ › | 無し | 6153 は hover: hover の中の :hover だけ |
| mj-saikyo-hero-link | a | saikyo/（約 630 個） | 無し | — |
| mj-saikyo-n-picker・mj-saikyo-n-sheet-done | button | saikyo/ の絞り込み・閉じる | 無し | — |
| mj-saikyo-n-title-link | a | saikyo/ | 無し | — |
| mj-saikyo-n-vs-change | button（JS） | saikyo/vs/・pro/ の「変更」 | 無し | — |
| mj-start-back・mj-start-next・mj-start-close | button・a | start/ | 無し | — |
| mj-title-cat | button | title/ | 無し | — |
| mj-title-holder-card | a | title/ の入口 | 無し | 2535 は :hover だけ |
| mj-title-video | a | title/（約 700 個） | 無し | 2698 は :hover だけ |
| mj-top-face | a | トップ | 無し | — |
| mj-video-back | a | 帰り道・Mつく・女流勉強会・プロテストの各話 | 無し | 1260 は :hover だけ |
| mj-video-btn（-primary） | a | 同上・live/・saikyo/ | 無し | 900・904 は :hover だけ |
| mj-video-card-link | a | 同上の一覧と各話（約 32,000 個） | 無し | 979 は :hover だけ |
| mj-video-player-link | a | mtsuku/・wayhome/ | 無し | 833 は :hover だけ |
| mj-video-prevnext-link | a | 各話の前後 | 無し | 1318 は :hover だけ |
| ryoei-close・ryoei-enter・ryoei-media-link・ryoei-menu-exit・ryoei-sns-link | button・a | r/（未公開） | 無し | world.css:115・268 は :hover だけ |

数え方: 「無し」は上の表の行ではなくクラスで 67（`mj-houou-sheet-done` と `mj-nav-sheet-close` は同じ部品なので 1、`mj-pro-recent-link`/`-remove` などまとめた行は 2 と数えた）。除いたもの: スキップリンク `visually-hidden-focusable`、修飾だけのクラス（`is-next`・`is-prev`・`mj-video-btn-primary`・`mj-saikyo-n-row`）、class の無い `<button>`（`.mj-race-seg button` など親のセレクタで当たるもの）。

#### 3-3. D5 に照らした候補

D5（docs/decisions/site-review.md:400）「意味のある動きだけ、短く、reduced-motion で止める、自動再生はしない」と D6（401）「縮める動きはやめる。hover は `hover: hover` のときだけ」（D6 は未実装）に照らして、残す理由が書けない動きの候補。良し悪しは判定しない。

候補 8 件:

1. **world.css:112 `.ryoei-enter` の ryoei-breathe（3.2s・無限）**: 開いている間ずっと自分で動く（自動再生）。「入る」へ誘う飾りで、ボタンがあることは動きが無くても分かる。r/ は未公開。
2. **style.css:2332-2339・2531-2538 写真カードの hover の持ち上げ・拡大（`translateY(-2px) scale(1.03)`）**: リンクであることは写真と名前で分かっていて、浮かせる意味が書きにくい（飾り寄り）。`hover: hover` の外なので、タッチでは押した後に浮いたまま残る（D6 の hover の行に当たる）。拡大で縮めはしない。
3. **world.css:258-266 `.ryoei-media-link img` の filter 0.3s**: reduce で止まらない唯一の動き（D5 の「reduced-motion で止める」に当たる）。灰色から色へ戻す飾りで、`hover: hover` の外。
4. **style.css:3072-3077 `.mj-race-table` の height 0.45s**: 再生と関係なく、期・リーグを替えたときも表の高さが 0.45s かけて変わり、表の下の中身（説明文など）がその間動く。レイアウトを動かす唯一の transition。「短く」より長い。
5. **style.css:28-32 `:root { scroll-behavior: smooth }` を継ぐ JS のスクロール（J10 title.js:491-493、J9・J11）**: J10 は「押した行の画面上の位置を保つ」補正（コメントの意図は位置を保つこと）なのに `behavior` を書いていないので滑らかに動き、補正の途中が見える。league.js:548・saikyo.js:968 は同じ補正に `behavior: 'instant'` を付けているので、そろっていない。
6. **assets/league.js の J1 リーグの推移（全体で最長 25 秒、王冠 J2・写真の落下 J3）**: 押したときだけ動く（自動再生ではない）が、「短く」とは言えない長さ。落下の弾み（1795-1800）・王冠は飾り寄り。一時停止はある。説明として残す理由を書けるかは判断が要る。
7. **assets/league_race.js の J5 順位変動の再生（1節 3000ms＋700ms、行 0.45s・帯 0.55s）**: 押したときだけ動き、表を押せば止まる。説明が目的なので理由は書けそうだが、時間は「短く」を大きく超える。
8. **r/ の空間の中の動き（world.css M10 暗転明け 1.6s・M13 紙片 0.7s の回転と拡大・M12 前面 0.5s、world.js J7 の粒子の揺れ 8コマ/秒）**: 空間に入った後の演出で、紙片の回転・粒子の揺れは飾り。300ms を超える。reduce では空間ごと出さないので止まる。r/ は未公開で、D5 の例外とするかは決まっていない。

D6 の既決「縮める動きはやめる」に当たるもの: **0 件**。CSS の `:active` 20 件はどれも `transform` を使わず、地の色か写真の opacity だけ。`scale(` が残る場所は押したときの動きではない（style.css:2338・2537 は hover の拡大 1.03、world.css:533 は紙片の出てくるときの 0.9 から、league.js:1535・1590・1619 はグラフの中の写真と字の倍率）。

#### 3-4. 拾い方

使ったコマンド（リポジトリのルートで。読むだけ）:

```
wc -l style.css style.min.css; sed -n 1,40p scripts/build_style_min.py
grep -nE "transition|animation|@keyframes|scroll-behavior|prefers-reduced-motion" style.css assets/*.css assets/ryoei/world.css resource_dictionary.css start/start.css
grep -nE "transition|animation|@keyframes|\.animate\(|requestAnimationFrame|smooth|scrollTo|scrollIntoView|scrollBy|matchMedia|reduced-motion|reduce" assets/*.js assets/ryoei/world.js navbar.js resource_dictionary.js table.js video_wayhome.js wayhome_episodes.js start/start.js 404.html start/index.html
grep -nE "transition|animation|@keyframes|\.animate\(|requestAnimationFrame|behavior: ?'smooth'|scroll-behavior|reduced-motion" scripts/generate_*.py scripts/lib/*.py
grep -nE "<style|style=\"" 404.html start/index.html
grep -nE "style\.(transition|animation|transform|height|width|top|left|opacity)|\.style\.setProperty|classList\.(add|toggle)" （JS 一式）
grep -nE "scrollTop *=|scrollLeft *=|\.scroll\(|scrollIntoView|scrollBy|scrollTo|location\.hash *=|\.focus\(" （JS 一式）
grep -nE "scale\(|translate" （CSS 一式）;  grep -nE "[0-9]+(d|s|l)?vh" （CSS・JS・生成スクリプト）
```

f・g・i は CSS を規則ごとに分ける小さなスクリプト（コメント・文字列を飛ばし、`{}` の入れ子で囲む `@media` を持たせる）で 7 ファイル・1,217 規則を JSON 行にし、`:hover`・`:active`・入力欄のクラスと `font-size` をセレクタで照らした。入力欄と押せる部品のクラスは、生成済みの HTML 全部（docs・scripts・workers・assets/vendor を除く）の `<input>`・`<button>`・`<summary>`・class 付きの `<a>`・`role="button"` と、JS の `el('button', …)`・`element(…)`・`createElement` ＋ `className` から集めた。

拾い漏れがあり得る点:
- `transition`・`animation` を JS が文字列で組み立てる形（`'transi' + …` など）は grep で拾えない（見た範囲には無い）。Three.js（assets/vendor）の中の動きは対象外。
- `behavior` を書かないスクロールが滑らかになるかは、スクロールする箱の `scroll-behavior` で決まる。`:root` だけを見て判断した（J9〜J11）。`focus()` に伴うスクロールは数えていない。
- i は「部品のクラスに `:active` を含む規則があるか」をクラス名の一致で見た。親の行の `:active`（`tr:active` など）は分かったもの（mj-houou-rank-name・mj-pro-row-link）だけ「有り（行）」にした。ほかに親の `:active` で地が変わる部品があっても拾えていない。`:hover` が `hover: hover` の外にある部品は、タッチでは押した後に hover の見た目が残る（押した手応えに見える）が、`:active` が無いものとして数えた。class の無い `<button>` は表に入れていない。
- g は明示の `font-size` だけを見た。生成物に無く JS が後から作る入力欄は `nav.js` の `.mj-houou-ask-input` だけを確かめた。ルートの文字の大きさを変える設定（`is-text-large` など）での実際の値は測っていない。
- 行番号は 2026-12-17 の作業ツリーのもの。


### スクリプトの置き場所

手順1のスクリプト（`shift.js`・表にする `table.py`・部品の一覧と確かめ直しの小さなスクリプト）は scratchpad に置いた使い捨て（コンテナとともに消える）。この指示はログと決定のほかを変えないので `scripts/` へは入れていない。測り方は上の「条件と測り方」に書いた。

### cloudflare へ入れた（ログと決定のみ）

- push の直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真、送る分は `docs/decisions/site-review.md` と `docs/logs/CHAT-1217-EKS-01.md` だけ
- `git push origin work/1217-eks:cloudflare`: `a4b2878d84..68e8379a09`。この最終ログは docs/logs だけの追いの push で入れる

## 報告

- 状態: 中断（エラー） / 続き: CHAT-1217-EKS-02
- ブランチ: work/1217-eks
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1217-EKS-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-eks
- 確認用URL: なし
- マージ: ログと決定のみ（cloudflare へ入れた、a4b2878d84..68e8379a09。この最終ログは追いの push）
- issue: なし（起票・変更はしていない）
- 中断の理由: 手順2で、生成と同じ経路（`scripts/lib/sheets.py` の Sheets API、鍵は `SHEETS_READER_SA_KEY`）でデータを読めなかった（鍵はセッションに置かない決まり。docs/notes/sheets-reader.md）。止まる条件のとおり別の手段を試さず、手順2は行っていない。手順1（Playwright）と手順3（静的な棚卸し。手順2に当たる前に並行して始めていた）は済んだので報告する
- 3つの表の件数（表の本体は `## 経過`）:
  - 表1 操作の後のずれ: 15 枚×2 幅で操作 200 件。ずれ 21・判断がつかない 36・頼んだ動き 54・動きなし 75・測れず 14。hover・focus は部品の動き 0 件。ほかに、読み込み（操作の前）の layout-shift が 0 でないもの 14 件
    - ずれ（21）: live/ 390 変換中「さ」、live/ 1280 変換中「さ」、pro/ 390 変換中「さ」、pro/ 390 確定「さとう」、pro/ 390 入力を消す、pro/ 390 シートで「東京」、pro/ 390 シートで「すべて」、pro/ 1280 変換中「さ」、pro/ 1280 確定「さとう」、pro/ 1280 入力を消す、pro/ 1280 シートで「東京」、pro/ 1280 シートで「すべて」、quiz/ 390 選択肢を押す、quiz/ 1280 選択肢を押す、title/ 390 変換中「さ」、title/ 390 入力を消す、title/ 390 シートを閉じる、title/ 1280 変換中「さ」、title/ 1280 入力を消す、title/ 1280 シートを閉じる、wayhome/ 1280 確定「さとう」
    - 判断がつかない（36）: calendar/ 390 変換中「さ」、calendar/ 1280 変換中「さ」、houou/forecast/ 390 変換中「さ」、houou/forecast/ 390 確定「さとう」、houou/forecast/ 1280 変換中「さ」、houou/forecast/ 1280 確定「さとう」、houou/players/ 390 変換中「さ」、houou/players/ 390 確定「さとう」、houou/players/ 1280 変換中「さ」、houou/players/ 1280 確定「さとう」、live/ 390 確定「さとう」、live/ 390 シートで「年」（2 回）、live/ 1280 確定「さとう」、live/ 1280 シートで「年」（2 回）、log/ 390 利用条件を開く、log/ 1280 利用条件を開く、pro/compare/ 390 確定「ささき」、pro/compare/ 390 確定「たき」、pro/compare/ 1280 確定「ささき」、pro/compare/ 1280 確定「たき」、pro/ 390 シートで「所属」（2 回）、pro/ 1280 シートで「所属」（2 回）、saikyo/vs/ 390 確定「ささき」、saikyo/vs/ 1280 確定「ささき」、saikyo/vs/ 1280 右の欄を押す、title/ 390 確定「さとう」、title/ 390 シートで「タイトル戦」（2 回）、title/ 1280 確定「さとう」、title/ 1280 シートで「タイトル戦」（2 回）、wayhome/ 390 確定「さとう」
    - 測れず（14）: houou/forecast/ 390・1280 の前の節・次の節（4）、houou/race/ 390・1280 シートで「後期」（2）、pro/compare/ 390・1280 入力を消す（2）、pro/hisato.sasaki.22/ 390・1280 もっと見る（2）、saikyo/vs/ 390・1280 の左・右の候補を選ぶ（4。選ぶとページを移る）
    - 読み込みの layout-shift（hadRecentInput 偽／真）: houou/forecast/ 390 0.4474／0.0069、index.html 390 0.1765／0、houou/race/ 390 0.1252／0.0001、houou/forecast/ 1280 0.0948／0、index.html 1280 0.0368／0、calendar/ 390 0／0.0259、houou/race/ 1280 0.0248／0、houou/players/ 390 0.0207／0、pro/ 390 0.0123／0.0113、calendar/ 1280 0.0101／0、houou/players/ 1280 0.004／0、pro/ 1280 0.002／0、quiz/ 390 0.0012／0、quiz/ 1280 0.0002／0
  - 表2 現実にある最悪のデータ: 0 件（行っていない。上の中断の理由）
  - 表3 動きの全件: 25 件（CSS 13・JS 12）。M1 `:root` の scroll-behavior: smooth、M2 `a.mj-saikyo-card` の hover の持ち上げ・拡大、M3 `a.mj-title-holder-card` の同じ動き、M4 `.mj-race-table` の height 0.45s、M5 `.mj-race-rk` の transform・地の色、M6 `.mj-race-row` の transform・地の色、M7 `.mj-race-band` の滑り込み 0.55s、M8 r/ の `.ryoei-enter` の呼吸（3.2s・無限）、M9 r/ の `.ryoei-media-link img` の filter、M10 r/ の `.ryoei-fade` 1.6s、M11 r/ の `.ryoei-hint` 0.4s、M12 r/ の `.ryoei-viewer` 0.5s、M13 r/ の `.ryoei-note` 0.7s、J1 league.js のリーグの推移の再生（最長 25 秒）、J2 同じ王冠、J3 同じ写真の落下、J4 同じ bringIntoView の smooth、J5 league_race.js の順位変動の再生（1節 3000ms）、J6 同じ表まで送る smooth、J7 r/ の空間の描画のループ、J8 同じ暗転明けの起動、J9 r/ を閉じた後の scrollIntoView、J10 title.js の closeOthers の scrollBy（smooth を継ぐ）、J11 suggest.js の候補の scrollIntoView、J12 league_race.js の `.rise` の影 480ms
    - a. `transition: all`・プロパティなし 0 件／b. `ease-in` 0 件（`ease-in-out` 1 件: `.ryoei-enter`）
    - c. 300ms を超える 11 件: `.mj-race-table`・`.mj-race-rk`・`.mj-race-row`・`.mj-race-band`・`.ryoei-enter`・`.ryoei-fade`・`.ryoei-hint`・`.ryoei-viewer`・`.ryoei-note`（CSS 9）、J1・J5（JS 2）
    - d. `transform`・`opacity` 以外: レイアウトを動かすもの 1 件（`.mj-race-table` の height）、色系 6 件（`a.mj-saikyo-card`・`a.mj-title-holder-card` の box-shadow、`.mj-race-rk`・`.mj-race-row` の background-color、`.ryoei-media-link img` の filter、`ryoei-breathe` の box-shadow）
    - e. reduced-motion で止まらない 1 件（`.ryoei-media-link img` の filter）。CSS では止まらないが実質止まる 2 件（`.ryoei-fade`・`.ryoei-hint`）、一部 1 件（`.rise` の影）
    - f. `@media (hover: hover)` の外の `:hover` 23 件。見た目を付ける 17: `a:hover`、`.mj-table tbody tr:hover`、`body.mj-nav-only-page .mj-table tbody tr:hover`（暗色）、`.mj-video-player-link:hover .mj-video-player-photo`、`.mj-video-btn:hover`、`.mj-video-btn-primary:hover`、`.mj-video-card-link:hover`、`.mj-video-hero a.mj-video-back:hover`、`.mj-video-prevnext-link:hover`、`a.mj-saikyo-card:hover`、`a.mj-title-holder-card:hover`、`.mj-title-video:hover .mj-title-video-tag`、`.mj-houou-suggest-item:hover`、`.mj-houou-suggest-item:is(:hover, …)` の字の色、`.mj-houou-forecast .mj-fc-table tr.has-link:hover td`、`.ryoei-enter:hover`、`.ryoei-media-link:hover img`。打ち消す 6: `a.mj-saikyo-card:hover`・`a.mj-title-holder-card:hover`（reduce の中）、`.mj-houou .mj-houou-card:hover`、`.mj-houou-term-hit:hover`、`.mj-houou-chiplink:hover`、`.mj-houou-rank tbody tr:hover td`
    - g. 16px 未満の入力欄 1 件（`.mj-pro-ics-url` 13px、readonly。コピーに失敗したときだけ出る）
    - h. `100vh` 0 件（別に `72vh`・`85dvh`・`100svh` が 1 件ずつ）
    - i. 押せる部品のうち `:active` の見た目が無いもの 67 クラス（有り 18・一部 1）: mj-cal-row、mj-houou-ask-submit、mj-houou-ask-summary、mj-houou-chiplink、mj-houou-clear、mj-houou-floor-toggle、mj-houou-lg-replay、mj-houou-picker、mj-houou-race-retry、mj-houou-recent-remove、mj-houou-seg-btn、mj-houou-sheet-done（mj-nav-sheet-close）、mj-houou-suggest-item、mj-houou-suggest-link、mj-live-more、mj-live-n-row、mj-log-card、mj-log-geo、mj-log-more、mj-log-post-photo、mj-log-tag、mj-log-terms-button、mj-nav-band-ask、mj-nav-band-menu、mj-nav-band-logo、mj-pro-action、mj-pro-book-cover、mj-pro-cat、mj-pro-chip、mj-pro-compare-link、mj-pro-compare-value、mj-pro-fav、mj-pro-filter-btn、mj-pro-filter-clear、mj-pro-plan、mj-pro-recent-link、mj-pro-recent-remove、mj-pro-sheet-back、mj-pro-sheet-close、mj-pro-sns、mj-pro-sort、mj-pro-value、mj-pro-vs-link、mj-quiz-link-btn、mj-race-nd、mj-race-play、mj-race-round、mj-saikyo-hero-link、mj-saikyo-n-picker、mj-saikyo-n-sheet-done、mj-saikyo-n-title-link、mj-saikyo-n-vs-change、mj-start-back、mj-start-next、mj-start-close、mj-title-cat、mj-title-holder-card、mj-title-video、mj-top-face、mj-video-back、mj-video-btn、mj-video-card-link、mj-video-player-link、mj-video-prevnext-link、ryoei-close、ryoei-enter、ryoei-media-link、ryoei-menu-exit、ryoei-sns-link（67 はサブエージェントの数え方〈同じ部品の別名を 1 と数えた。`## 経過` の 3-2 の i〉。この列挙は名前を分けたので 69 個）
    - D5 に照らした候補 8 件: `.ryoei-enter` の呼吸（自動再生）、写真カードの hover の持ち上げ・拡大、`.ryoei-media-link img` の filter（reduce で止まらない）、`.mj-race-table` の height 0.45s、`:root` の smooth を継ぐ JS のスクロール（title.js:491 は位置を保つ補正なのに滑らか。league.js:548・saikyo.js:968 は同じ補正に `instant`）、リーグの推移の再生（最長 25 秒）、順位変動の再生、r/ の空間の中の演出。D6 の既決「縮める動き」は 0 件
- 直す候補（重い順。押し間違える・読めないものを上に）:
  1. 検索の候補・結果が遅れて本文の流れの中に差し込まれ、下の表・説明が数百 px 押し下がる（pro/ 459px・約 1.9 秒後、houou/forecast/ 459px・約 1.7 秒後〈入力なしの layout-shift 0.35〉、calendar/ 545px、live/ の確定で 0.78、houou/players/・pro/compare/・saikyo/vs/）。押そうとした行が動く。重なり: live/ は「候補を重ねて出す」の既決あり（docs/decisions/live.md の LVP 系）だが今回の計測では確定後の結果の描き直しが入力から 500ms 後以降に出た。#529（読み込み中）・#734。ほかのページの候補の出し方の既決は見つけていない
  2. 読み込みのずれ（操作の前）: houou/forecast/ 390px 0.4474、トップ 390px 0.1765、houou/race/ 390px 0.1252（表を JSON の後に描き、高さの予約が無い。トップは元が未特定）。重なり: #381（closed、最強戦の 390px の CLS。同じ型）・#593（open、rh_results_detail）・#262（open、CWV の月次）。perf-baseline.md の 6 は本番の 5 枚だけで、この 3 枚は測っていない
  3. 絞り込みのシートの上端が面を替えるたびに 125〜350px 動く（pro/・live/・title/）。押そうとした値が動く。重なり: 既決・issue は見つけていない（#528 の不足・不整合の範囲）
  4. pro/ の表の列の幅が絞り込み・検索で横に 2〜20px 動く（`table-layout` が中身で決まる）。重なり: #529（表）・#734
  5. title/ の保持者カードの hover の持ち上げ・拡大がタッチで残る（シートを閉じた指の位置で出た）。重なり: D6 の既決「hover は hover: hover のときだけ」（未実装）、表3 の f の 23 件、#734・#528
  6. 検索欄が ✕ の出入りで 48px（wayhome/ の 1280px は 166px）縮む・戻る。重なり: docs/decisions/design-renewal.md の TRP-04 の決定（自前の ✕ にそろえる。場所の予約は決めていない）
  7. `:active` の見た目が無い押せる部品 67 クラス（表3 の i）。重なり: D6 の既決「押した手応えを1つの規則にまとめて全部品に当てる」（未実装、Bootstrap を外す段の後）
  8. `.mj-race-table` の height 0.45s（期・リーグを替えるたびに下の中身が動く）と title.js:491 の滑らかな補正。重なり: D5
  9. quiz/ の選択肢の枠が 1px→2px で下が 2px 動く。重なり: 見つけていない
  10. `.mj-pro-ics-url` の 13px（コピーに失敗したときだけ出る readonly の欄。iOS が拡大するかは未確認）・`.ryoei-media-link img` の filter（r/ 未公開）
- 機械で確かめられるもの／目で見るしかないもの（案。この指示では足していない）:
  - 機械（scripts/tests/ の静的な検査）: 表3 の a・b・c・e・f・g・h・i（CSS を規則に分けて照らすだけで足りる。f は D6 の「共通のクラスとテストで確かめる」と同じ置き場所）。JS の `scrollBy`・`scrollTo`・`scrollIntoView` に `behavior` が書いてあるか
  - 機械（Playwright。今の scripts/tests/ の外で、依存は増えないがセッションの Chromium に頼る）: 表1 の型（操作の前後の矩形の比べ、入力から 500ms 後以降の layout-shift、読み込みの CLS）。代表のページと操作の一覧を固定すれば回せる。ただし ms は CPU の取り合いで揺れ、分類（頼んだ動きか）は機械だけでは決まらない（今回 200 件のうち手で直したものが多い）
  - 目で見るしかないもの: 表1 の「頼んだ動きか、ずれか」の判断、動きの「何のための動きか」と D5 の残す理由、表2（最悪のデータでの崩れ。はみ出し・重なりの一部は矩形で拾えるが、省略して全文を読む手段があるか・区切りだけが残るかは目で見る）
  - docs/notes/design.md・docs/new-page-checklist.md に足せる観点: 「候補・結果・JSON の後に描く面は高さを予約するか重ねて出す」「絞り込みのシートの高さを面でそろえる」「✕ の場所を最初から取る」「選んだ状態で枠の太さを変えない」「表の列の幅を中身で決めない」
- 判断が必要なこと:
  - 手順2（最悪のデータ）をどうするか: (a) 行わない、(b) 鍵のあるワークフロー（GitHub Actions）で両端の値を拾う指示を別に出す（ワークフローの追加・変更になる）、(c) 生成物（焼き込んだ HTML・`search.json` などの JSON）から拾うことを認める（生成と同じ経路ではない。別の手段なので今回は試していない）
  - 採り方の選択肢ごとの得失（今回当たった件数から）:
    - 何も採らない: 手間 0。ただし表1 のずれ 21 件（うち候補・結果の遅い差し込みと、読み込みのずれ 3 枚は押し間違いにつながる）と判断がつかない 36 件は、今の基準（perf-baseline の CLS は操作の後を数えない）では見つからないまま残る
    - 観点だけを design.md・new-page-checklist.md に自分の言葉で足す: 手間が小さく、新しいページで同じ型（候補を流れに出す・シートの高さ・✕ の幅・枠の太さ）を防げる。今あるずれ 21 件は直らない（別に直す指示が要る）。確かめは目に頼る
    - 必要なときだけ引く資料として skills.md に節を置く: 本文を取りに行く手間と、`github.com` の取得が要る（今回は本文を読んでいない）。今回の 3 観点は自分の言葉で書けたので、資料の写しの得は小さい
    - テストにする: 表3 の静的な項目（f 23 件・i 67 クラス・c 11 件など）は今すぐ機械で数えられ、D6 の「共通のクラスとテストで確かめる」とも合う。表1 は Playwright で回せるが、分類を機械で決められず、ms が揺れるので、合否より「増えたら知らせる」形が向く。今は当たる件数が多いので、先に直さないとテストは赤のままになる
  - 上の「直す候補」を issue にするか、#734・#528・#529 のどれに載せるか（この指示では起票・変更をしていない）
- 未確認の項目:
  - 本番での見え方（手元のサーバと Chromium の絞りの条件だけ。iPhone の Safari・実機は見ていない）。誰が: 平野さんか後の指示で、候補の差し込み（pro/・houou/forecast/）と読み込みのずれ（houou/forecast/・トップ・houou/race/）を実機で
  - トップの読み込みのずれ（0.1765）の元（`top/updates.json` を止めても残る）。後の指示で、要素の差分を取って確かめる
  - iOS が readonly の 13px の欄（`.mj-pro-ics-url`）を拡大するか（実機）
  - 測れなかった 14 件の操作（前の節・次の節、race のシートの「後期」、pro/compare/ の消す、個別ページのもっと見る、saikyo/vs/ の候補を選んだ後）
- エラー: 手順2で生成に使うデータを読めない（`SheetsReadError 環境変数 SHEETS_READER_SA_KEY がありません`）。止まる条件に当たり、手順2は行っていない

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ca25335d）: https://github.com/retroeater/mj-logs/tree/main/guide/ca25335d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca25335d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca25335d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca25335d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca25335d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca25335d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca25335d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/cd3c23a2.md

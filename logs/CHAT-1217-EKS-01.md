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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a4b2878d）: https://github.com/retroeater/mj-logs/tree/main/guide/a4b2878d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a4b2878d.md

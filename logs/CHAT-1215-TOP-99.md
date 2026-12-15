# CHAT-1215-TOP-99

- 着手日時: 2026-12-15
- 対象issue: なし（起票する）
- ブランチ: work/1215-top
- 着手時HEAD: 6d1809dec7

## 指示

【Claude作成】Claude Code 向け指示：「はじめての方へ」/start/（1画面×5ステップ）を起票し、未公開で作って本番に入れる
Chat-Ref: CHAT-1215-TOP-99
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1215-TOP-98 のマージは済んでいる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
初めて来た人が、連盟を知り、推しを見つけ、★を付け、カレンダーに入れ、ホーム画面に置くまでを、1画面ずつ試しながら進められる「はじめての方へ」を作る。この指示では未公開（noindex・どこからも辿れない形）で本番に入れるところまで。

### 決定（2026-12-15、平野さん）
- 「はじめての方へ」を採用する（「Duolingo の知見からの改善案」のチャットの案8）。形は1画面×5ステップ: 連盟とは → 推しを見つける → ★ → カレンダー登録 → ホーム画面に追加
- Web App Manifest は足さない（PWA 化の却下はそのまま。案12 は案A）。ホーム画面に追加する手順を最後のステップに載せる
- 60秒のアニメーション（#747、保留）を待たずに作る。2026-12-08 の「入口と『初めての方へ』のページは、60秒のアニメーションを見てから決め直す（それまで作らない）」（docs/decisions/top.md の CHAT-1209-TOP-52 の節）は、この採用で置き換える
- 入口は2つ: トップの上の帯（★が1件も無い端末だけに出し、×で消せる）と、≡ のメニューの末尾の1行。どちらも公開の issue で足す（この指示では足さない）。`/about/`（#740）の冒頭のボタンは、#740 の公開に合わせて後で足せる
- 5ステップの中身（チャットで図を見て決めた。文言は案で、プレビューで直す前提）:
  1. 連盟とは — 「日本プロ麻雀連盟のプロの成績と予定を、このサイトでまとめて見られます。」部品: 所属プロの人数
  2. 推しを見つける — 「名前の一部を入れると、プロが見つかります。」部品: 名前の検索欄
  3. ★を付ける — 「★を付けると、その人の予定がトップに並びます。」部品: 2で選んだ人の ★（その場で付く）
  4. カレンダーに入れる — 「放送対局の予定を、いつものカレンダーで受け取れます。」部品: /calendar/ への登録ボタン
  5. ホーム画面に置く — 「アプリのように1回で開けます。」部品: 端末に合わせた手順（iPhone・Android）
  - 共通: 上に5本の進み具合の線と「n / 5」、下に「戻る」「次へ」、最後は「トップへ」。どこでも「とばす」で終われる
- この指示のマージは承認済み（未公開のページだけが変わるため。2026-12-09 の決定の例外。条件は下の止まる条件）

### 前提（チャット側。平野さんの決定ではない）
- 「はじめての方へ」の issue は今は無い（#746 は 2026-12-11 に「共通ナビの右上の ⓘ → /about/」に中身が替わった。#747 はアニメーション、#740 は /about/ の公開）。起票前にクローズ済みも含めて同じ主題を検索する
- チャット側の判断: URL は `/start/`（最上位の新しいフォルダ）。docs/new-page-checklist.md「作る段の確かめ」の最上位のフォルダの項（navbar.js の分岐・`assets/nav.js` の `ASK_SECTION_DIRS`・`workers/ask/src/ask.mjs` の `SECTIONS`・docs/notes/ask-worker.md の表・check-assets.yml の許可リスト・.assetsignore）は実物で確かめ、要るものを同じマージで足す。AI 検索の系統に足すか除くかは、既存の未公開のページの扱いに合わせる（要確認）。navbar.js の分岐を足しても、既存のページの見た目は変えない
- チャット側の判断: 手書きの HTML と同名の JS（CLAUDE.md「構成」）。シートは読まない。検索欄・人数・★は、pro/ が既に使っているデータと部品（検索の照合・`mj:favorites`）を使う（要確認）。新しい依存・外部ドメイン・ワークフローは足さない
- ステップ3の★は `mj:favorites` に足すので、トップの「お気に入りの予定」とトップの帯の出し分け（★0件）に、そのまま効く
- ステップ5の手順の文は、端末の判定（iPhone・iPad・Android・その他）で出し分ける。iPhone の文は Safari の共有ボタンから「ホーム画面に追加」、Android は Chrome のメニューから（文言は実物の OS の表記に合わせ、平野さんにプレビューで確かめてもらう）
- 公開の時期は決めていない（公開の issue に「平野さんが決める」と書く）。カレンダーへの期日は、公開の時期が決まったらチャット側が入れる
- 2026-12-15 夜の時点の未マージの work/ との重なりは見ていない。手順2で確かめる

## 手順
1. CLAUDE.md「issueの着手ルール」のとおり、同じ目的の issue（クローズ済みを含む）と未マージの `work/` ブランチを確かめ、見つかったら作る前に止まる。無ければ「はじめての方へ」/start/ を作る issue と、その公開の issue（docs/new-page-checklist.md「段2」を写し、入口の2つ〈トップの帯・≡ の末尾〉・公開の時期は平野さんが決める・作る issue を待つ、を書く）を起票し、作る issue に着手中のコメントを書く。#746 に、2つの issue の番号と「入口の『?』の決め直しは案8 の採用で置き換えた」をコメントする
2. docs/new-page-checklist.md「作る段の確かめ」と「段1」のとおりに /start/ を作る（noindex・navbar・サイトマップ・llms.txt に載せない・既存のページからリンクしない・docs/notes/static-generation.md「ページの一覧」に未公開と公開の issue を書く）。ステップの切り替え・「とばす」・★の追加・端末の判定には検査を足し（`scripts/tests/js/`、fake_dom）、確かめる対象を外すと落ちることを確かめる。キーボードと読み上げ（進み具合と「n / 5」、ステップの題へのフォーカス）を最初から入れる。docs/decisions/top.md に上の決定を足す（2026-12-08 の決定を置き換えた旨を含む）
3. 未マージの work/ ブランチとの重なりを確かめ（止まる条件のとおり）、テスト（`python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js`）を回し、プレビューで 360px・PC の幅・1920×1080 の見え方とステップ1〜5を操作して確かめ、各ステップの画面の写しをログに付ける。差分のレビューを CLAUDE.md「判断・作業の原則」のとおり行い、止まる条件に当たらなければ cloudflare へマージし、本番で /start/ が noindex で開くことを確かめる

## 止まる条件
- 同じ目的の issue か未マージの work/ ブランチがある
- 決定と docs/decisions・docs/notes の記述が食い違い、どちらが正か判断が要る（2026-12-08 の決定の置き換えは上の決定のとおりで、止まらない）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所なら止まらずログに書く）
- 新しい依存・外部ドメイン・ワークフロー、またはシートの読み取りが要る
- 既存の公開中のページの見た目・動き・生成物が変わる（navbar.js・AI 検索の一覧・check-assets の許可リストへの、/start/ を足すだけの追記は除く。追記で既存のページの表示が変わらないことをプレビューで確かめる）
- /start/ が noindex でない、または navbar・サイトマップ・llms.txt・既存のページのどこかから辿れる
- テストが1件でも落ちる、または差分のレビューに要修正が残る（往復は CLAUDE.md のとおり2回まで）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。判断が必要なことには、プレビューで平野さんに見てほしい点（文言・端末ごとの手順の文）を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-TOP-99.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 2026-12-15 着手。同じ Chat-Ref のコミット無し。TOP は既存の識別子（TOP-98 まで）で最初の指示ではない
- origin/work/1215-top はマージ済み（cloudflare の祖先）でローカルに無いため `git checkout -b work/1215-top origin/cloudflare` で用意
- 指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 0. 「指示」欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致

### 手順1: 同じ目的の確認と起票

- issue の検索（`is:issue`、クローズ済みを含む）: 「はじめての方へ」「初めての方へ」「start」「オンボーディング」「チュートリアル」「案8」「ホーム画面」。
  同じ目的の issue は無し（当たったのは #746〈ⓘ → /about/〉・#747〈アニメーション〉・#202〈apple-touch-icon の展開〉など別の目的）
- 未マージの work/ ブランチ（ログと決定だけのものを除く）: 1103-ryo5・1115-rsc-autowrite・1204-prp-nenpyo・1215-anl・1215-prp・1215-rsc-en。
  件名とファイルに「はじめての方へ」・`start/` は無し（1215-anl は計測の hit.js を全ページに足す作業で、目的が違う。ファイルの重なりは手順3で見る）
- 起票: 作る issue #770（「はじめての方へ」/start/ を作る〈未公開〉）・公開の issue #771（段2 の写し・入口の2つ・時期は平野さんが決める・#770 を待つ）
- #770 に着手中と #771 の番号をコメント。#746 に2つの番号と「入口の『?』の決め直しは案8 の採用で置き換えた」をコメント

## 報告

- 状態: 対応中
- ブランチ: work/1215-top
- ログ: https://github.com/retroeater/mj/blob/work/1215-top/docs/logs/CHAT-1215-TOP-99.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-top
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6d1809de）: https://github.com/retroeater/mj-logs/tree/main/guide/6d1809de

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d1809de/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d1809de/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d1809de/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d1809de/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d1809de/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6d1809de/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/526bfa6e.md

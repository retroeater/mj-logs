# CHAT-1204-PRP-63

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: 4983c66e8（origin/cloudflare は 18件先）

## 指示

【Claude作成】Claude Code 向け指示：pro/ のカレンダーのシートを1行の見出しにまとめ、比較ページに「最近見た選手」を出す（プレビューで止まる）
Chat-Ref: CHAT-1204-PRP-63
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1204-PRP-62 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、作業ブランチ work/1204-prp への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-prp を続けて使う（CHAT-1204-PRP-62 の続き。リモートにあり未マージのはず）。リモートに無い、またはマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら止まる。origin/cloudflare が先に進んでいれば取り込んでから始める。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1204-PRP-62 のプレビューへの平野さんの直しを入れる。pro/ は未公開のまま。

### 決定（2026-12-04、平野さん。PRP-62 の同じ項目を置き換え）
カレンダーのシート
- 見出しと説明を1行にまとめる: 「出演予定をカレンダーに追加（自動更新）」（「予定をカレンダーに追加」と「選手の出演予定が自動で入ります」の2つを置き換え）
- 行の文字: 「カレンダーのアプリ」・「Google カレンダー（PCのみ）」・「URL をコピー」（頭のアイコンはスマホ・ノートPC・コピーのまま）
- 「URL をコピー」を押したら、「コピーしました」を同じ行の中に出す（行の外に出さない）
- 下の注記「Google カレンダーは PC からのみ追加できます」は外す
比較ページ
- 比較ページで選手を入れ替えるボタンの文字「替える」は「変更」にする
- VS を個別ページから外したので、比較ページで選手を選ぶ候補の先頭に「最近見た選手」を出す（個別ページを見た選手をすぐ選べるように）
閉じる操作
- pro/ の外で文字の「閉じる」を使う2か所（`assets/nav.js` の共通ナビのシート、`assets/ryoei/world.js`）も ✕ にそろえる。「完了」で閉じる4か所はそのまま。ただし共通ナビは全ページに出るので、この指示では直さない（pro/ の第1弾の残りの後に別の指示で、プレビューで見てから入れる）。`assets/ryoei/world.js`（r/）は RYO の系列に伝言で任せる

### 前提（チャット側。平野さんの決定ではない）
- 「最近見た選手」は pro/ のキー `mj:recent-players:pro`（2026-12-03 の決定）を読む。並びは新しい順、出す数は既存の「最近見た選手」の欄と同じ。既に1人目・2人目に選んでいる選手は除く。保存が無いときは欄を出さない（2026-12-03 の仮置き「キーが渡されないページでは欄を出さない」と同じ考え方）
- 「替える」が比較ページのほかの場所にもあれば、すべて「変更」にそろえ、場所をログに書く
- 決定の記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-63）の節を足し、置き換えの印を付ける。`docs/notes/pro-pages.md` も直す。前のログ `docs/logs/CHAT-1204-PRP-62.md` の `## 報告` の状態の末尾に ` / 続き: CHAT-1204-PRP-63` を足す

## 手順
1. カレンダーのシート: 上の決定のとおりに直す（見出しの1行、行の文字、コピーの後の表示を同じ行に、注記を外す）。テストを直す・足す
2. 比較ページ: 「替える」を「変更」にし、選手を選ぶ候補の先頭に「最近見た選手」を出す。テストを直す・足す
3. 確かめ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）。作業ブランチの ref で pro/ を作り直し、pro/ 以外の生成物が変わらないことを確かめる。プレビューを headless Chrome で、390px と PC の幅・明るい配色と暗い配色で、カレンダーのシート（開いた状態とコピーの後）と比較ページ（最近見た選手が3人ある状態と無い状態）をスクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-63/` に置く（選手の名前と属性を結び付けた一覧はログに書かない）

## 止まる条件
- 上の手順3 のテストの止まる条件
- pro/ 以外の公開中のページの生成物に差が出た
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（cloudflare へは入れない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-63.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子: 同じ Chat-Ref のコミット無し。0章: 指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠け: なし。#641 は open（着手中コメント済み）
- work/1204-prp はリモートにあり未マージ。origin/cloudflare（18件先）を取り込み（衝突なし）
- **前提と実物の食い違い（比較ページの「最近見た選手」）**: 比較ページの選ぶ欄は、語が空のとき既に `mj:recent-players:pro`（最近見た選手、新しい順・最大5件）と `mj:favorites`（お気に入り）をこの順で先頭に出している（`assets/pro.js` の `showCandidates()`・`pickCandidates()`、見出し「最近見た選手・お気に入り」、どちらも無ければ欄を出さない。docs/notes/pro-pages.md の比較ページの項にも記述あり）。指示文は無いものとして足す前提なので、CLAUDE.md「Chat-Ref」節のとおり手を入れず報告する。前提の細目との差: (1) 見出しが「最近見た選手」単独でなくお気に入りと一緒 (2) 除くのは反対の側の選手だけで、入れ替える側の今の選手は除かない（「変更」を押したときに今の選手が候補に出る）(3) 数は最近見た選手は保存の上限の5件で前提と同じ
- 実装:
  - カレンダーのシート（fb4874417）: 見出し「出演予定をカレンダーに追加（自動更新）」、説明の行と下の注記を外した（`ICS_LEAD`・`ICS_GOOGLE_NOTE`・`.mj-pro-ics-lead` を削除）。行の文字「Google カレンダー（PCのみ）」。「コピーしました」をコピーの行の右端に出す
  - 比較ページ: 「替える」→「変更」（`assets/pro.js` の `drawSide()` のボタンの文字と aria-label「<名前>を変更」、Escape の処理のコメント）。比較ページのほかに「替える」は無い（生成の HTML・pro.js・pro-pages.md を検索）
  - レビュー1回目の指摘で、`pro_ics_status` をボタンの子から外し、行の包み `.mj-pro-ics-copy-row` の中でボタンの兄弟にした（9adf83478）。レビュー2回目の指摘で、押したときの背景を包みごと塗り、区切りの線は前に行があるときだけ引く（93b0ee2e7、CSS のみ）
  - テスト: test_pro_ics の見出し・注記・Google の行・コピーの行の構造を直した。修正前のコードに当てると failures=1・errors=1（worktree で確認）
- テスト: `python3 -m unittest discover -s scripts/tests` 2613 OK（AI 検索の player・redo などの失敗なし）。node --test: ask は1回目に 236 pass・1 fail（失敗したテストの名前は出力を残しておらず不明）。その後4回続けて 243 pass・0 fail で、再現しない。pros-redirect 8・scheduler 47 pass。ask は今回の変更の範囲外（workers/ を触っていない）
- 再生成: regenerate-page.yml を work/1204-prp で pro_pages を指定して2回実行（run 47294631295・47295562193、どちらも success）。生成のコミット 1711489cd・7e72ab3ea はどちらも 1098 ファイルで、すべて pro/ の中。pro/ 以外の公開中のページの生成物の差: 0
- プレビュー（Workers Builds、headless Chrome。URL はターミナルの報告にだけ書く）:
  - シート: 見出しは1行の文言、行は3つ、注記なし。「URL をコピー」で「コピーしました」がコピーの行の右端に出て、行の高さは 44px のまま（行の外に出ない）。押したときは行の包みごと塗られ、区切りの線は 1px
  - 見出しの折り返し: 390px では1行、375px と 360px では2行に折れる（✕ と並ぶため。横はみ出しは無し）
  - 比較ページ: 保存が無いときは候補の欄も見出しも出ない。個別ページを3人見た後は「最近見た選手・お気に入り」の見出しで3人が新しい順に出る。2人を選んだ状態のボタンは「変更」
- スクリーンショット（`docs/logs/CHAT-1204-PRP-63/`、各 390-light・390-dark・pc-light・pc-dark の4枚）: sheet・sheet-copied・compare-recent・compare-none（16枚）
- レビュー（新しい文脈のサブエージェント）:

  | 回 | 対象 | 観点 | 結果 |
  |---|---|---|---|
  | 1 | fb4874417・docs のコミット | 決定との一致・文言と定数の残り・role=status をボタンに入れた影響・コピー失敗時の表示・テスト・docs | 要修正1: ボタンの子の role=status は live region として扱われないことがあり、ボタン名も変わる → 9adf83478 で兄弟に。任意: 375px 以下で見出しが2行（実測で確認、判断が必要なことへ）・「変更」のテストは無し（文字だけのため足さない） |
  | 2 | 9adf83478・docs のコミット | 線・押したときの背景・フォーカス・setupIcs・Tab の巡回・テスト・docs | 要修正1: 押したときの背景がボタンだけで右端まで届かない → 93b0ee2e7 で包みごと塗る。任意: 区切りの線を前の行があるときだけにする（同じコミットで反映）・フォーカスリングがボタンの周りだけ（そのまま） |

  93b0ee2e7 は往復の上限（2回）のためレビューに出していない。プレビューで押したときの包みの背景と線を確かめた
- 決定の記録: docs/decisions/pros.md に 2026-12-04（CHAT-1204-PRP-63）の節（置き換えの印付き）。docs/notes/pro-pages.md を直した。docs/logs/CHAT-1204-PRP-62.md の状態の末尾に ` / 続き: CHAT-1204-PRP-63` を足した
- pro/ の外の「閉じる」2か所（`assets/nav.js`・`assets/ryoei/world.js`）は決定のとおりこの指示では直していない

## 報告

- 状態: 判断待ち / 続き: CHAT-1204-PRP-64
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-63.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: プレビューあり（Workers Builds の別名 URL。ターミナルの最終報告に書いた）
- マージ: 未（指示のとおり判断待ちで止まる。CHAT-1204-PRP-60〜62 の分も未マージで同じブランチにある）
- issue: #641
- 判断が必要なこと:
  - **前提の食い違い**: 比較ページの選ぶ欄は、既に語が空のとき最近見た選手（新しい順・最大5件）→お気に入りの順で先頭に出している（見出し「最近見た選手・お気に入り」。保存が無ければ欄を出さない）。指示文は無いものとして足す前提だったので手を入れていない。変えるなら次のどれか: (a) 今のまま (b) 見出しを「最近見た選手」だけの欄とお気に入りの欄に分ける (c) 入れ替える側の今の選手も候補から除く（今は反対の側の選手だけを除く）
  - カレンダーのシートの見出し「出演予定をカレンダーに追加（自動更新）」は 390px では1行、375px・360px では2行に折れる（iPhone SE・mini などの幅）。そのままでよいか
  - iPhone で見てほしい点: シートの見出しの1行、「Google カレンダー（PCのみ）」の行、「コピーしました」が行の右端に出る見え方、比較ページの「変更」と候補の欄
  - 雛形の行の欠け: なし
- 未確認の項目: iPhone の実機での見え方。ask の node テストの1回目の1件の失敗（名前不明、その後4回再現せず）。Google カレンダーの「URL で追加」での購読（PRP-62 から引き続き）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6772993d）: https://github.com/retroeater/mj-logs/tree/main/guide/6772993d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6772993d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6772993d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6772993d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6772993d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6772993d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6772993d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

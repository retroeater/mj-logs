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

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-63.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 09553913）: https://github.com/retroeater/mj-logs/tree/main/guide/09553913

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

# CHAT-1204-PRP-66

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp（マージ済みのローカルを origin/cloudflare へ fast-forward）
- 着手時HEAD: 1d31f9aad（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の比較ページの残りの直し、最強戦の「対戦成績」の VS のアイコン、共通ナビのメニューの ✕（プレビューで止まる）
Chat-Ref: CHAT-1204-PRP-66
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1204-PRP-65 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
pro/ の比較ページの残りの直しと、pro/ で決めた見た目（VS のアイコン・✕ の閉じる操作）を公開中のページにそろえる。公開中のページの見た目が変わるので、プレビューで止まる。

### 決定（2026-12-04、平野さん）
比較ページ（CHAT-1204-PRP-64 の判断待ちへの回答）
- WRC・WRC-R の行の名前は「WRCリーグ出場」「WRC-Rリーグ出場」にそろえる（ほかの行の「の」を外した形と同じ）
- 放送対局の値（出演の数）を、live/ のその選手の出演の一覧（`/live/?player=<名前>`）へのリンクにする
- 値のリンクの見た目は今のまま（色だけ。表の中のほかのリンクにそろえる）
公開中のページ
- 最強戦の「対戦成績」の vs（今は丸の中の文字の「VS」）を、`scripts/lib/icons.py` の `line_icon("vs")`（pro/ のトップの VS と同じ部品）に替える（2026-12-03 の決定「最強戦の対戦成績の vs と同じアイコンにそろえる」）
- 共通ナビのメニューのシート（`assets/nav.js`）の閉じる操作を、文字の「閉じる」から ✕ のアイコンにする（2026-12-04 の決定。pro/ のシートと同じ形。「完了」で閉じる4か所〈鳳凰戦・ライブ・最強戦・タイトルの年の選択〉はそのまま。r/ の `assets/ryoei/world.js` は RYO に伝言済みなので触らない）

### 前提（チャット側。平野さんの決定ではない）
- 最強戦で vs を使っている場所は1か所とは限らない。`git grep` で「対戦成績」の VS の表示を洗い、すべて同じ部品に替え、場所をログに書く。読み上げの名前・長押しの説明は今の文字の意味（対戦成績）を保つ
- ナビの ✕ は、pro/ のシートの ✕ と同じ絵・大きさ（44px 以上）・読み上げの名前「閉じる」にする。ナビは全ページに出るので、生成物の差は全ページに出る見込み（差がナビの部分だけであることを確かめる）
- 決定の記録: `docs/decisions/pros.md`（比較ページ）と、最強戦・ナビの決定の置き場（`docs/decisions/saikyo.md`・`docs/decisions/design-renewal.md` など。実物で決める）に 2026-12-04（CHAT-1204-PRP-66）の節を足す。前のログ `docs/logs/CHAT-1204-PRP-64.md` の `## 報告` の状態の末尾に ` / 続き: CHAT-1204-PRP-66` を足す

## 手順
1. 比較ページ: WRC・WRC-R の行の名前を直し、放送対局の値をリンクにする。テストを直す・足す
2. 公開中のページ: 最強戦の「対戦成績」の VS を部品に替え、共通ナビのシートの閉じる操作を ✕ にする。テストを直す・足す
3. 確かめ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）。作業ブランチの ref で該当のページ（pro/・saikyo/・ナビを含む全ページ）を作り直し、公開中のページの生成物の差が、VS とナビの ✕ の分だけであることを確かめる（サイトマップの `<lastmod>` の揺れが出たら、origin/cloudflare の版に戻すコミットで消す。CHAT-1204-PRP-65 と同じ）。プレビューを headless Chrome で、390px と PC の幅・明るい配色と暗い配色で、最強戦の対戦成績の VS・ナビのメニューを開いた状態・比較ページをスクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-66/` に置く。最新のコミットの `Workers Builds: mj` が success かを確かめる

## 止まる条件
- 上の手順3 のテストの止まる条件
- 公開中のページの生成物に、VS とナビの ✕ のほかの差が出た
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、平野さんに iPhone で見てほしいページの場所を書く
- マージは冒頭の「マージ:」の行のとおり（cloudflare へは入れない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-66.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-66.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1d31f9aa）: https://github.com/retroeater/mj-logs/tree/main/guide/1d31f9aa

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3a03d456.md

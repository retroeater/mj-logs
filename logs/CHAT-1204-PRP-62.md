# CHAT-1204-PRP-62

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: c71485962（origin/cloudflare は 46件先）

## 指示

【Claude作成】Claude Code 向け指示：pro/ のアイコンの置き場所（☆・カレンダーは SNS の行、VS はトップ）とカレンダーのシートの文言・アイコンを直す（プレビューで止まる）
Chat-Ref: CHAT-1204-PRP-62
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1204-PRP-61 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、作業ブランチ work/1204-prp への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-prp を続けて使う（CHAT-1204-PRP-61 の続き。リモートにあり未マージのはず）。リモートに無い、またはマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら止まる。origin/cloudflare が先に進んでいれば取り込んでから始める。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1204-PRP-60・61 のプレビューを平野さんが iPhone で見て決めた直しを入れる。pro/ は未公開のまま。

### 決定（2026-12-04、平野さん）
置き場所（2026-12-03・04 の「名前の面の右上」「SNS の行の右端に3つ」を置き換え）
- ☆（お気に入り）とカレンダーの2つは、X・YouTube などの SNS のアイコンの行の右端に置く（名前の行には何も置かない。SNS の無い選手も同じ行の右端）
- VS（選手を比べる）は個別ページから外し、pro/ のトップの検索欄の段の右端に置く（押すと比較ページ pro/compare/ へ。2026-12-03 の「比較ページへの入口はトップに置かない」を置き換え）
カレンダーのシート
- 見出し: 「予定をカレンダーに追加」
- 説明の1行: 「選手の出演予定が自動で入ります」
- 行の文字と頭のアイコン: 「カレンダーのアプリ」（スマホの絵）・「Google カレンダー」（ノートPC の絵）・「URL をコピー」（コピーの絵）。会社のロゴ（Apple・Google）は商標の決まりのため使わない。行の補足（「iPhone・Mac」「ほかのアプリ」「PC：…」）は外す
- 下の注記: 「Google カレンダーは PC からのみ追加できます」
- 「URL をコピー」を押したら、コピーできたことだけを小さく短く出す（例「コピーしました」）。貼り先などの説明は出さない
- 「カレンダーのアプリ」（`webcal://`）は iPhone で購読の画面が出ることを平野さんが確かめた（OK）
- 閉じる操作は、文字の「閉じる」をやめて ✕ のアイコンにする。pro/ のほかのシート（トップの絞り込みのシートなど）も同じ ✕ にそろえる
年表
- 年の見出しは「2026年」ではなく「2026」と書く（年表を見本1の形に直すときもこの形）

### 前提（チャット側。平野さんの決定ではない）
- 「Google カレンダー」の行を押したときの動き（PRP-60 で作った、PC の「URL で追加」の設定の画面を新しいタブで開く形）はそのまま。平野さんが PC で試している（結果で直すことがある）
- アイコンの絵は `scripts/lib/icons.py` に足す（スマホ・ノートPC・コピー・✕）。VS の部品はそのままトップで使う。押せる大きさは 44px 以上。✕ とアイコンだけの部品には、読み上げの名前（「閉じる」「選手を比べる」「お気に入り」「カレンダーに追加」）と、長押し・マウスを乗せたときの説明を付ける
- SNS が3つの選手でも、SNS と右の2つが間を空けて1行に収まるかを 390px と 360px で確かめる。収まらない幅があれば、右の2つを次の行の右端に回す（2026-12-04 の問い21 の案A の考え方）。結果をログに書く
- 「他も揃える」は pro/ の中のシートをこの指示でそろえる。pro/ の外（公開中のページ）で文字の「閉じる」を使うシート・パネルは、場所の一覧だけをログに書く（直すかは次に平野さんに聞く。公開中のページを変えるため）
- 決定の記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-62）の節を足し、置き換えの印を付ける。`docs/notes/pro-pages.md` も直す。前のログ `docs/logs/CHAT-1204-PRP-61.md` の `## 報告` の状態の末尾に ` / 続き: CHAT-1204-PRP-62` を足す
- `docs/logs/CHAT-1204-PRP-61.md` にあるサイトマップの `<lastmod>` の揺れは、この指示では扱わない

## 手順
1. 置き場所: 個別ページの名前の面で、☆・カレンダーを SNS の行の右端に置き、VS を外す。pro/ のトップの検索欄の段の右端に VS を置く。テストを直す・足す
2. シートと年表: カレンダーのシートの見出し・説明・行・注記・コピーの後の表示・✕ を上の決定のとおりに直す。pro/ のほかのシートの閉じる操作も ✕ にそろえる。年表の年の見出しを「2026」の形にする。pro/ の外で文字の「閉じる」を使う場所を洗い出す（一覧だけ）。テストを直す・足す
3. 確かめ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）。作業ブランチの ref で pro/ を作り直し、pro/ 以外の生成物が変わらないことを確かめる。プレビューを headless Chrome で、390px と PC の幅・明るい配色と暗い配色で、トップ（検索欄の段）・個別ページ（名前が5字以上・SNS が3つ・SNS が無い選手）・カレンダーのシート（開いた状態とコピーの後）をスクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-62/` に置く（選手の名前と属性を結び付けた一覧はログに書かない）

## 止まる条件
- 上の手順3 のテストの止まる条件
- pro/ 以外の公開中のページの生成物に差が出た
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、pro/ の外で文字の「閉じる」を使う場所の数と、iPhone で見てほしい点を書く
- マージは冒頭の「マージ:」の行のとおり（cloudflare へは入れない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-62.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-62.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 51ce0bad）: https://github.com/retroeater/mj-logs/tree/main/guide/51ce0bad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/51ce0bad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/51ce0bad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/51ce0bad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/51ce0bad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/51ce0bad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/51ce0bad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

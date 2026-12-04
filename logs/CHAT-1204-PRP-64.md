# CHAT-1204-PRP-64

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: d39af6c9c（origin/cloudflare は 12件先）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の比較ページの行の名前を直し、値を各大会の個人成績へのリンクにして、PRP-60〜64 を cloudflare にマージする
Chat-Ref: CHAT-1204-PRP-64
マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、pro/ 以外の公開中のページの生成物が変わらないこと）
貼る時機: いつでも（CHAT-1204-PRP-63 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、作業ブランチ work/1204-prp への push と cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-prp を続けて使う（CHAT-1204-PRP-63 の続き。リモートにあり未マージのはず）。リモートに無い、またはマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら止まる。origin/cloudflare が先に進んでいれば取り込んでから始める。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1204-PRP-63 のプレビューへの平野さんの直しを入れ、PRP-60〜64 の分（pro/ のトップと個別ページの見た目、カレンダーのシート、比較ページ）をまとめて cloudflare に入れる。pro/ は未公開のまま。

### 決定（2026-12-04、平野さん）
- 比較ページの「最近見た選手・お気に入り」の欄は今のまま（PRP-63 の (a)。問い29 の狙い〈個別ページで見た選手をすぐ選べる〉は既に満たされていた）
- カレンダーのシートの見出し「出演予定をカレンダーに追加（自動更新）」が 375px・360px で2行に折れるのは受け入れる
- 比較ページの行の名前を直す: 「鳳凰戦のリーグ」→「鳳凰戦」、「鳳凰戦の出場」→「鳳凰戦出場」、「女流桜花のリーグ」→「女流桜花」、「女流桜花の出場」→「女流桜花出場」、「麻雀最強戦の出場」→「麻雀最強戦出場」、「タイトル戦の決勝」→「タイトル戦決勝」
- 比較ページの値（「12回」など）を押すと、それぞれの大会の個人成績のページへ飛ぶようにする
- PRP-60〜64 を cloudflare にマージしてよい（上の条件つき）

### 前提（チャット側。平野さんの決定ではない）
- 行き先は、個別ページの「成績」の行のリンク（鳳凰戦・女流桜花・最強戦の個人成績）と同じ URL を使う。「タイトル戦決勝」は大会ごとの個人成績のページが無い見込みなので、個別ページの「獲得タイトル」などで既に使っている title/ の行き先があればそれを使い、無ければ押せない値のままにする（どちらにしたかをログに書く）
- 値が無い（出場なし・「—」など）の欄は押せない。リンクの見た目は、サイトの既存の表の中のリンクにそろえる
- 決定の記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-64）の節を足す。`docs/notes/pro-pages.md` も直す。前のログ `docs/logs/CHAT-1204-PRP-60.md`〜`CHAT-1204-PRP-63.md` の `## 報告` の状態の末尾に ` / 続き: CHAT-1204-PRP-64` を足す（既に続きの書かれたものは、最後の行き先を PRP-64 にする必要は無い。PRP-63 にだけ足せばよい）

## 手順
1. 比較ページの行の名前を直し、値を各大会の個人成績へのリンクにする。テストを直す・足す
2. 確かめ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため。PRP-63 で1回だけ出て再現しなかった ask の node テストの失敗が出たら、テストの名前を書く）。作業ブランチの ref で pro/ を作り直し、pro/ 以外の生成物が変わらないことを確かめる。比較ページを 390px の明るい配色で1枚スクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-64/` に置く
3. マージ: 条件を満たせば cloudflare へマージし、マージの push で動く作り直しが success か、本番の pro/ が noindex のままかを確かめる

## 止まる条件
- 上の手順2 のテストの止まる条件
- pro/ 以外の公開中のページの生成物に差が出た
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-64.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-64.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6dbd0275）: https://github.com/retroeater/mj-logs/tree/main/guide/6dbd0275

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6dbd0275/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6dbd0275/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6dbd0275/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6dbd0275/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6dbd0275/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6dbd0275/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

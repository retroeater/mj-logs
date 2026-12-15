# CHAT-1215-TOP-96

- 着手日時: 2026-12-15
- 対象issue: #275（#748 の続き）
- ブランチ: work/1215-top
- 着手時HEAD: 0dc2026c8f

## 指示

【Claude作成】Claude Code 向け指示：#275 RSS（Atom）を「R_更新情報」の表示 Y の行から /feed.xml に出す
Chat-Ref: CHAT-1215-TOP-96
マージ: 判断待ちで止まる
貼る時機: CHAT-1215-TOP-95 のマージの後（TOP-95 の成果物〈Y に替えた自動の行の日時の書き直し・種類の検査〉が cloudflare に入っていること。入っていなければ何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#748 の続きとして、「R_更新情報」で平野さんが表示を Y にした行だけを流す RSS（Atom）を作る。自動で足した N の行は流さず、「届くものは必ず読む価値がある」状態を保つ。

### 決定（2026-12-15、平野さん）
- #275 の RSS を採用する（「Duolingo の知見からの改善案」のチャットの案11）。元データは「R_更新情報」の「表示」が Y の行だけ。項目を見分ける値は ID の列（docs/notes/updates-feed.md）
- 置き場所は `/feed.xml`（サイトの直下）
- `<link rel="alternate" type="application/atom+xml">` はトップ（`/`）にだけ入れる
- 載せるのは新しい順に20件
- この指示のマージは判断待ちで止まる（プレビューで中身を見てから決める）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 形式は Atom（#275 の本文どおり）。項目の日時は「日時」の列（TOP-95 の後は、自動の行では Y にした朝の時刻）。項目の題は「題」、リンクは「URL」。URL の無い行の扱い（トップの URL にする・載せない）は実物に合わせて決め、報告に書く
- チャット側の判断: 生成は top/updates.json と同じ朝の運行（update-sns-book.yml の updates のジョブ、scripts/feed_updates.py）で、同じ読み取りの結果から作る（シートを二度読まない）。新しいワークフロー・新しい依存は足さない
- `_headers` に `/feed.xml` の `Content-Type: application/atom+xml; charset=utf-8` を足す（`/llms.txt`・`/robots.txt` と同じ理由、#161・#175）（要確認）
- #275 の本文は 2026-09-13 の前提（帰り道・放送対局・#224 の changes.json を対象に各 generate スクリプトで作る・全ページに link rel）のままで、今日の決定と食い違う。英語の RSS（#226）・UTM（#282）の関連の行は残す
- #239（最終更新日）は別の主題なので、この指示では触らない
- 2026-12-15 午後の時点で、REST で未マージの work/ ブランチと _headers・_redirects・robots.txt・llms.txt・index.html・scripts/generate_top_page.py・scripts/feed_updates.py・update-sns-book.yml の重なりを見た。重なりは無かった
- `/feed.xml` は公開のファイル。中身は Y の行（公開しているページ・記事・本の題と URL、手で書いた知らせ）だけ

## 手順
1. #275 に着手中のコメントを書く。docs/notes/updates-feed.md・docs/decisions/top.md の #748 の節を読み、上の決定と食い違えば止まる。#275 の本文を今の決定（元データ・置き場・link rel・件数・形式）に書き直す（関連の #226・#282 の行は残す）
2. scripts/feed_updates.py で `/feed.xml` を書く（JSON と同じ Y の行・種類の検査を通った行から、新しい順に20件）。feed の id は項目ごとに ID から作り、行の題や URL が変わっても同じ項目と見られるようにする。トップの `<head>` に link rel を足し、`_headers` に Content-Type を足す。docs/notes/static-generation.md「ページの一覧」・llms.txt・サイトマップに載せるかは、docs/new-page-checklist.md と各文書の決まりに合わせ、載せないなら理由を報告に書く。検査を足し（20件で切る・N の行を出さない・ID から id を作る・XML の特殊文字のエスケープ）、確かめる対象を外すと落ちることを確かめる
3. 作業ブランチで本物のシートに書かない形（dry run）で updates のジョブを動かし（`.claude/rules/workflows.md` と docs/notes/github-actions.md「ワークフローを手動実行するとき」のとおり）、出た `/feed.xml` の項目を表（ID・日時・種類・題）で全件ログに書く。プレビューで `/feed.xml` の Content-Type とトップの link rel を確かめる。docs/notes/updates-feed.md を直す。差分のレビューは CLAUDE.md「判断・作業の原則」のとおり

## 止まる条件
- CHAT-1215-TOP-95 の成果物が cloudflare に無い
- 決定と docs/decisions・docs/notes の記述が食い違い、どちらが正か判断が要る
- #275 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所なら止まらずログに書く）
- フィードの生成に新しい依存・新しいワークフロー・シートの二度目の読み取りが要る
- dry run の `/feed.xml` に、表示が Y でない行が1件でも出る
- 本物のシートに書く操作が要る（この指示では書かない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-TOP-96.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0dc2026c）: https://github.com/retroeater/mj-logs/tree/main/guide/0dc2026c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dc2bd9f7.md

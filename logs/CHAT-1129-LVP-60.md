# CHAT-1129-LVP-60

- 着手日時: 2026-11-29
- 対象issue: #362
- ブランチ: work/1129-lvp-tbl
- 着手時HEAD: d67317d87

## 指示

【Claude作成】Claude Code 向け指示：LVP-59 の続き（実況・解説も卓ごとに分ける。桜蕾戦12期・若獅子戦12期 C・D 卓の【3】に足す値の一覧を出す。プレビューで止まる）
Chat-Ref: CHAT-1129-LVP-60
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1129-lvp-tbl への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。CHAT-1129-LVP-59 の続きなので、リモートの work/1129-lvp-tbl を使う（LVP-59 のログがある。マージ済みでないことを `git merge-base --is-ancestor origin/work/1129-lvp-tbl origin/cloudflare` が偽であることで確かめる。真なら止まる）。origin/cloudflare を取り込んでから始める（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
LVP-59 で、A・B 卓などを続けて配信した動画の対局者を卓ごとに分けた（プレビューで判断待ち）。同じ作りで実況・解説も卓ごとに分け、もう一度プレビューで止まる。あわせて、LVP-59 の「判断が必要なこと」への平野さんの答えを入れる。

### 決定（2026-11-29、平野さん）
- 実況・解説も、対局者と同じく概要欄に基づいて卓ごとに分ける（LVP-59 の続きで入れ、もう一度プレビューで止まる）
- 桜蕾戦12期・若獅子戦12期のベスト16 C・D 卓の動画は、平野さんが【3】の P 列（対局者）に D 卓の4人を足す
- マージのときは、live/ と一緒に pro/ も作り直す

### 前提（チャット側。平野さんの決定ではない）
- チャット側が層1（data/live_channel_raw.jsonl、cloudflare）で LVP-58 の該当の動画の概要欄を数えた結果（Code が確かめ直す）:
  - 卓の行（「Ａ卓：…」）のすぐ下に、その卓の「解説：」「実況：」がある: 78本
  - 解説・実況が全部の卓の後ろに1組だけ: 7本（2RNxpjCOrYs・9bg6b7PImBc・EgfVDNLQLCU・FE05Kq4Cz8U・MDx0S4_qRfM・iml4k2OESf8・yjX-3duubqU。FE05Kq4Cz8U は「※放送はＢ卓となります。」）
  - 卓ごとと1組だけが混ざる: 1本（QIs6eyrBpzw、WRC-R 2期 b16。4卓のうち2卓にだけある）
  - 卓のラベルが無い: 2本（マスターズ 32・33期）
- 扱いの案: 卓ごとにある78本はその卓の分だけ出す。1組だけ・混ざる・ラベル無しは、今のまま全部の卓に同じ実況・解説を出す（混ざる1本は、卓の分があればそれ、無ければ今のまま、でもよい。Code が実物を見て決め、理由を書く）
- 実況・解説の検索の語・`?q=` の当たり方・各選手の「他の対局」（実況・解説として当たる分）も、対局者と同じく卓ごとにする（LVP-59 の決定の延長）。名前の食い違い（別名・【3】での訂正）の扱いも対局者と同じ
- 桜蕾戦12期の C・D 卓の概要欄は D 卓に「※放送卓」と書かれている。【3】に今入っている4人が本当に C 卓の4人か、どの行（動画）が当たるかはチャット側は確かめていない（要確認）
- 【3】に値を入れてもらうときは「入力用」シート（A 列を書式なしテキスト、D2 に VLOOKUP の ARRAYFORMULA、E1 で件数の確かめ、値のみ貼り付け）。【3】の末尾に行を足さない。シートを読む実行は、ほかの読み書きの実行が無いことを見てから

## 手順
1. 実況・解説を卓ごとに分ける（前提の扱いの案）。テスト（卓ごと・1組だけ・混ざる・ラベル無し）を足してテストを通す。docs/notes/live-page-design.md・docs/decisions/live.md（LVP-60 の決定）を直す
2. 桜蕾戦12期・若獅子戦12期のベスト16 C・D 卓の動画について、【3】の行（行番号・動画ID・題名・今の P 列の値・概要欄の C 卓・D 卓の4人・足したあとの P 列の値〈C 卓の4人に続けて D 卓の4人〉）を表にしてログに書く。平野さんが「入力用」シートに貼れる形（A 列に動画ID、B 列に足したあとの P 列の値）も、コードブロックで1つ書く。シートには書かない
3. 全ページの dry run で差分を数え、作業ブランチで live/ を生成する。プレビューで、LVP-59 の確認用のページ（若獅子戦11期 b16-a・b、WRC 14期 b16-a・b など）の実況・解説が卓ごとになっていること、1組だけの動画（FE05Kq4Cz8U など）が今のままであること、トップの検索（実況・解説の名前で別の卓のページが出ないこと）を headless Chrome（375px と 1280px）で確かめ、表にする。平野さんに見てもらう URL と、この版の印をログの「確認用URL」に書く。#362 に進み具合をコメントする

## 止まる条件
- 他セッションの着手中コメントが #362 にあり、まだ終わっていない
- 実況・解説を分ける手間が、LVP-59 の作りの延長を大きく超える（読み込み・検索の作りを変える量が100行を超えるなど）。案と見込みを書いて止まる
- 卓ごとにある78本（前提の数）のうち、正しく分けられないものが出て、理由が説明できない
- dry run で、LVP-58 の該当のページとそのトップ・期のページ・検索の行・実況解説の個人の一覧のほかに変わるページがあり、理由が説明できない
- 未マージの work/ ブランチが今回の変更と同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。work/1101-prp-pub の build_individual の近くは LVP-56 の前提のとおり止まる理由にしない）
- テスト・check-assets.yml が今回の変更で落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい。自分の変更で落ちると分かっているテストは直してよい）
- 生成物が `git diff --stat` で +10% を超えて大きくなる

## 完了条件
- プレビューの確かめが済んだら、判断待ちで止まる（マージしない）。マージは平野さんがプレビューを見た後に、別の指示で出す
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1129-LVP-60.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 11554cda）: https://github.com/retroeater/mj-logs/tree/main/guide/11554cda

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6591c16c.md

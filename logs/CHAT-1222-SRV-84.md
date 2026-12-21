# CHAT-1222-SRV-84

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-404（origin/cloudflare から作った）
- 着手時HEAD: 6d4bd28dac

## 指示

【Claude作成】Claude Code 向け指示：404 のページに「もしかして」（P1）と入口4つ（P3）を足し、プレビューで止まる
Chat-Ref: CHAT-1222-SRV-84
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1222-srv-404 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
404 のページを、迷った人が次へ進めるページにする。開こうとした URL から選手・大会の候補を出す「もしかして」（P1）と、よく使う入口4つ（P3）を足す。あわせて、VTR の提案の docs の1行（title-pages.md の search.json の `s`）を足す。
決定（2026-12-15、平野さん。CHAT-1215-SRV-63 の前後のチャット）

* 404 のページは工夫する。モチーフ（キャラクター）は使わない。「ちょっと気の利いた、実用的」な形にする
* 入れるもの: P1（開こうとした URL から選手・大会の候補を出す「もしかして」）、P3（連盟プロ・タイトル戦・放送対局・カレンダーの入口4つ）
* 入れないもの: 牌で 404 を表す絵、「流局」の一言、「山から1枚引く」、廃止の案内、今日の一問への入口
* P4（404 が出た URL を数える）は ANL の受け持ちで、Cloudflare の側のデータで数える（CHAT-1215-ANL-04）。404 のページには計測を足さない
* 受け持ち: 404 の工夫は SRV（CHAT-1215-SRV-63 の担当の決定）

前提（チャット側。平野さんの決定ではない）

* `404.html` は手書きで、再生成の対象外（CHAT-1219-SRV-71・CHAT-1222-SRV-83 で head のアイコンの宣言を手で足した）。右の余白は `.mj-margin-text` で直した（docs/decisions/site-review.md の 2026-10-09 の決定）。今の中身・読み込む CSS と JS・CSP の扱いは要確認
* 候補の元は、新しいデータを作らず、今ある索引を読む形を想定（要確認）: pro/search.json（添字8が slug）、title/search.json、houou などの search.json。404 のページで読むのは、URL の形から当たりの付くものだけにして、最初の表示を重くしない
* URL の形の例（要確認・Code が実物から決める）: `/pro/<slug>/…` の slug の打ち間違い、旧 URL（`*.html` のページ。docs/notes/redirects.md の転送の一覧）、大会名・選手名の一部。候補の出し方（一致の度合い・出す数）は Code が決め、理由を書く
* 検索の部品 `assets/suggest.js` は SUG の受け持ち。この作業では変えない（使うだけならよい。変えるのが要るなら止まる）
* 404 のページはどの深さの URL でも出るので、相対パスに頼らない（今の `404.html` の `/favicon.svg` のような根からのパス）
* 入口4つの行き先: /pro/・/title/・/live/・/calendar/（要確認）。言い回しはサイトのナビと同じ語にする
* docs の1行: docs/notes/title-pages.md の search.json の鍵を説明している行に、`s`（slug）の説明を足す（CHAT-1221-VTR-02 の提案。`build_search_data()` の docstring と pro-pages.md に説明がある）

手順

1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で `404.html`・`assets/suggest.js`・`docs/notes/title-pages.md` を変えている未マージの work/ が無いかを確かめる。今の `404.html` と、本番で 404 が出たときの配信（Workers の扱い・CSP）を読み、候補の元に使える索引と大きさを表にする。CHAT-1215-ANL-04 のログの上位のパスを見て、P1 が当たりを付けられる URL の形を3〜5種類に分ける
2. `404.html` に P1 と P3 を足す。P1 は候補が無いときは出さない（空の枠を見せない）。テストを足して流す（URL の形ごとに候補が出ること・出ないこと。足したテストは、直しを外すと落ちることを確かめる）。docs/notes/title-pages.md に `s` の説明の1行を足す。404 のページの作りを docs/notes/ の当たる文書に書く
3. プレビューで、手順1の URL の形ごとに1つずつ（候補が出る形と、出ない形を含む）を開き、Chromium の 390px・1280px の明暗で撮る。WebKit が使えれば 390px の明も撮る（CHAT-1221-SRV-80 の WebKitGTK の手順）。判断待ちで止まり、平野さんがプレビューで開く URL を報告に並べる

止まる条件

* #734 が閉じている、他セッションの着手中コメントがある
* 未マージの work/ ブランチが `404.html`・`docs/notes/title-pages.md` の同じ箇所を変えている
* P1 に、新しいデータの生成・ワークフローの変更・`assets/suggest.js` の変更が要る
* 404 のページで読むデータが、1つの URL で合わせて 300KB（圧縮前）を超える（大きさと、減らす案を書いて止まる）
* CSP のために、P1 の作りに `_headers` の変更が要る
* テストが通らない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-84.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。#734 は open、他セッションの着手中コメントなし（最後は SRV-83 の結果）。指示欄の末尾は指示文の最後の行と一致。雛形の行は揃っている。未マージの work/ で `404.html`・`assets/suggest.js`・`docs/notes/title-pages.md` を変えているもの、件名に 404 を含むものは無い

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj aab46a83）: https://github.com/retroeater/mj-logs/tree/main/guide/aab46a83

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6d4bd28d.md

# CHAT-1223-UIX-07

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-uix-pro
- 着手時HEAD: e8a13770f7

## 指示

【Claude作成】Claude Code 向け指示：選手ページの獲得タイトルに年・属性の字の色、連盟プロの「先頭へ戻る」、最強戦の卓の題名の左端（プレビューまで）

Chat-Ref: CHAT-1223-UIX-07

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-uix-pro を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-uix-pro の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-uix-pro を使う（同じ系列の work/1223-uix・work/1223-uix-live と分けるため）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
UI の改善案（CHAT-1222-UIX-01 の続き）のうち、選手ページと連盟プロの3件（案1・12・14）と、最強戦の卓の左端の1件を作り、プレビューで止まる。

### 決定（2026-12-23、平野さん）
- 案1: 選手ページの「獲得タイトル」の行に年を添える（docs/decisions/pros.md の K21「獲得タイトルに年を添える（B13 と一緒）」を、B13〈同じ年の並び、#408 の後〉を待たずに先に行う形へ置き換える）
- 案12: 選手ページの名前の面の属性（所属・入会期・段位・誕生日・性別・出身地）の字をリンクの色にする
- 案14: 連盟プロのトップ /pro/ に、先頭へ戻る丸いボタンを右下に置く（#251 の選択肢3）
- 最強戦の卓のページも、題名と再生ボタンの左端を下の本文にそろえる（CHAT-1222-UIX-01 の放送対局の個別ページと同じ直し）
- 案9（メニューの項目に短い説明を付ける）は、画面のイメージを見て却下。docs/decisions/site-review.md に記録する

### 前提（チャット側。平野さんの決定ではない）
チャット側で cloudflare（b83d62b1e。`titles_panel()` は 08fe82cae でも）のコードと生成物を読んだ。
- 案1: `scripts/generate_pro_pages.py` の `titles_panel()` が `title_wins()` の（名前, URL）を `row_link()` に渡す。年は `title/search.json` の `m` の3番目（全367期が4桁）で、`title_wins()` は並べ替えにだけ使って捨てている。`row_link()` の `text`（「成績」の「22期出場」と同じ所）に「2024年」の形で出す案。名前に西暦が入っている大会には付けない（CHAT-1223-AIV-01 の大会ページの年と同じ扱い）。`title_wins()` はほかに説明文と AI 検索のデータが使うので、そちらの出力は変えない
- 案12: `style.css` の `.mj-pro-chip` の `color` を `--mj-n-accent` に。地（`--mj-n-chip`）・大きさ・並びは変えない
- 案14 の細目の案: 1画面分ほど送ったら出し、先頭に近づいたら消す。本文の列の右下（端末の下端の安全域を空ける）、押せる大きさ 44px 以上、読み上げ「先頭へ戻る」、上向きの矢印の SVG（既にある形をそろえる）。絞り込みのシートと暗幕（z-index 1040・1041）より下。押したら先頭へ送り、キーボードの人が迷わないようフォーカスも先頭側へ移す。検索欄に移してスマホのキーボードを出すことはしない。動きを減らす設定では滑らかに送らない。印刷では出さない。JS が動かなければ出さない
- 最強戦の卓: `style.css` の `.mj-live-detail .mj-video-hero-content` の規則に `.mj-saikyo-table-page` を足すだけの見込み（CHAT-1222-UIX-01 の報告。ずれは 1280px で 82.5px、1920px で 402.5px）
- 大会ページの行の年と、優勝の無い人の見出し「決勝進出」（`titles_heading()`）は CHAT-1223-AIV-01・02 で cloudflare に入っている。その形は変えず、優勝の行に年を足すだけにする
- 生成は CHAT-1223-UIX-03 と同じく、作業ブランチで `regenerate-page.yml` を手動実行する（dry_run で範囲を見てから本実行）。日付が進んだ分・シートの変更の分の差は想定内とし、件数を報告に書く

対象の数（2026-12-23 01:55 ごろの cloudflare の生成物で数えた）: 「獲得タイトル」か「決勝進出」の面がある選手ページ 298、うち優勝の行があるのは 119ページ・238行。名前に西暦が入る 15行を除く 223行に年が付く見込み。最強戦の卓は 666ページ（変わるのは CSS だけ）

## 手順
1. #251 の state と着手中コメントを確かめて着手コメントを残す（本文・状態・ラベルは変えない）。案1・12 を直し、`pro/` を作り直す。年を足した行と付けなかった行の数を数え、上の「対象の数」と比べる。年の検査を1本足す
2. 案14 を作る（置く形に決定に無い分かれ目が出たら、前提の案で作り、「判断が必要なこと」に書く）。最強戦の卓の左端を直す
3. 直した所を前後で撮り、`docs/logs/CHAT-1223-UIX-07/` に置く: 選手ページ（優勝の多い人・優勝の無い人）と /pro/ のトップ（送る前・送った後・シートを開いた状態）は 390px の明・暗、最強戦の卓は 390px・1280px・1920px。属性の字と地のコントラスト比（WCAG 2.x の相対輝度、明・暗）、ボタンが表の字や右端の列に重なる量、最強戦の卓の題名と本文の左端の差（px）を表に書く。全テスト（Python・JS）を通し、プレビューで止まる

## 止まる条件
- #251 に他セッションの着手中コメントがある（案14 だけ外して進め、報告に書く）
- 属性の字のコントラスト比が 4.5:1 に届かない（案12 だけ外して進め、値を報告に書く）
- 年を足した行の数が、上の見込みから ±5件を超えてずれる
- 未マージの work/ ブランチが `.mj-pro-chip`・`.mj-video-hero-content`・`assets/pro.js` のトップの表の処理の同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-UIX-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e8a13770）: https://github.com/retroeater/mj-logs/tree/main/guide/e8a13770

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/31e1216a.md

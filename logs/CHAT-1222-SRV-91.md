# CHAT-1222-SRV-91

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-base
- 着手時HEAD: 168d1a6b00

## 指示

【Claude作成】Claude Code 向け指示：Bootstrap への依存を無くす（1本目）: style.css の先頭の書き直しと `--bs-*` の廃止

Chat-Ref: CHAT-1222-SRV-91

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-srv-base を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1222-SRV-89 の調べのとおり、`style.css` の先頭の Bootstrap から写した規則を自前の基本の規則に書き直し、`--bs-*` を全部無くす（#734）。3本に分けた1本目で、HTML と生成スクリプトは変えない（アイコン・コメント・クレジットは2本目と3本目）。CHAT-1222-SRV-90 は送る前に差し替えたため欠番。

### 決定（2026-12-22、平野さん）
- 50問目は A: 良栄の成績・成績詳細・牌効率・404 の、明るい配色の本文の色（`#212529`）を、ほかのページと同じ `--mj-n-text`（`#1d1d1f`）にそろえる。成績詳細の表の X のアイコンも同じ
- 51問目は A: この1本目は、撮り比べの違いが予定の2つだけ・WebKit で入力欄とボタンが変わらない・全テストと check-assets と自己レビューが通る、を満たせば、プレビューを見ずにマージしてよい（マージの可否を単独で聞いた答え）
- 48問目は A: 虫眼鏡は、レンズが大きく柄が短い形（CHAT-1222-SRV-89 の「虫眼鏡 A」）。使うのは2本目
- 49問目は A: 「一覧に戻る」の矢印は、横線と「く」の字の形（同「矢印 A」）。使うのは2本目

### 前提（チャット側。平野さんの決定ではない）
- 規則ごとの扱いは、CHAT-1222-SRV-89 のログの「style.css の先頭の規則（手順2）」の3つの表の案のとおりにする。表と実物が食い違えば実物を正とし、変えた扱いと理由をログに書く
- 見た目が変わってよいのは次の2つだけ:
  - (ア) `rh_results.html`・`rh_results_detail.html`・`resource_efficiency.html`・`404.html` の、明るい配色の本文の色と、成績詳細の表のアイコンの色（`#212529` → `#1d1d1f`）
  - (イ) 最強戦・live/・title/ の暗い配色で、フォーカスした「本文へスキップ」の色（紺 → `#8ab4f8`。SRV-89 で見つけた不具合の直し）
- チャット側の判断: 4ページの白い地（`#fff`）は変えず、値を直に書く。リンクのホバーの色は今の値（明 `#0d2f6e`・暗 `#aecbfa`）を保つ。変数を足すか直に書くかは Code が選ぶ
- リンクの色を `--mj-n-accent` に寄せるとき、この変数が定義されていないページで色が消えないようにする（`style.css` の 5083 行目あたりの定義は、当たるページが限られる）。公開の HTML の全種類で、リンクの計算済みの色が直す前と同じこと（(イ) を除く）を確かめる
- 先頭の Bootstrap の表示（MIT の注記）は、この指示では残す。3本目でクレジットの行と一緒に消す。注記の下の経緯の文は、書き直した後の実物に合わせて直してよい
- `visually-hidden` のクラス名は変えない（残すかは平野さんに後で伺う）。規則は同じ働きのまま持つ
- 未マージの work/1221-top・work/1221-eks も `style.css`・`style.min.css` を変えているが、SRV-89 の調べでは先頭と `--bs-*` の行には触れていない。この指示を先にマージしてよい（2つのブランチでは、取り込みで `style.min.css` を書き直せば済む見込み）
- 配信するのは `style.min.css`（`python3 scripts/build_style_min.py` で書き出す）。`style.css` を変えてもページの再生成は起きない見込み（要確認）

## 手順
1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。直す前の状態で、代表の 20 ページ（SRV-89 と同じ）と `rh_results.html`・start/・r/・houou/race/・houou/forecast/・saikyo/2025/ を、Chromium の 390px と 1280px・明暗で撮る。同じ条件で2回撮り、揺れる所を先に記録する
2. `style.css` を直し、`style.min.css` を書き出す。`--bs-` が `style.css`・`style.min.css` に1つも残らないことを確かめるテストを1本足し（直す前のコードで落ちることも確かめる）、`scripts/tests/test_rh_results_detail.py` の正規表現を合わせる。`style.css` の中の、Bootstrap の既定や変数に触れた古いコメントと、docs/notes/design.md の `--bs-*`・本文の色の行を、実物に合わせて直す
3. 確かめる。(1) 1 と同じ条件で撮り比べ、違いを (ア)(イ)・揺れ・それ以外に分けて全件を表にする。(2) 全要素の計算済みスタイルも比べ、画面に出ない違いは理由を書く。(3) リンクとボタンのホバー、クリックした後のボタンの輪、フォーカスした検索欄の輪、字を入れた検索欄の ✕ を、Chromium の明暗で前後を比べる。(4) docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり WebKitGTK の 390px・明暗で、検索欄とボタンのあるページ（houou/players/・calendar/・saikyo/vs/・pro/ の個別）と 404 を前後で比べる。無ければ入れて試す。(5) (イ) の直した後の対比を測って書く。続けて docs/notes/self-review.md のとおり差分をレビューさせ、全テストと作業ブランチでの check-assets の手動実行を通し、CLAUDE.md「ブランチ運用」の手順でマージする。マージの後、本番の `style.min.css` が作業ブランチのものと一致するかを確かめる（15分で古いままなら「未確認の項目」に回して完了にする）。#734 に結果をコメントする

## 止まる条件
- #734 が閉じている、他セッションの着手中コメントがある（SRV の系列の、終わった指示のものは除く）
- 撮り比べで (ア)(イ) と揺れのほかに、画面の違いが1つでも残る（直せるものは直してから撮り直す。直し切れなければ、マージせずに画像の違いを報告する）
- WebKit で、検索欄・ボタンの見え方が直す前と違う。または WebKitGTK が入らず、確かめられない
- (イ) の直した後の対比が 4.5:1 に届かない
- 自己レビューの上限（往復2回）の後に要修正が残る。生成物・画面を変えない要修正は、直して上限の中で再レビューしてよい
- 差分に `style.css`・`style.min.css`・`scripts/tests/`・docs のほかのファイルが入る、または入れる必要が出た
- テストか check-assets が落ちる。今回の変更と無関係な失敗なら、原因を報告に書いて止まる
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `style.css` の先頭の節（およそ 1〜302 行目）か `--bs-*` の行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。CHAT-1222-SRV-89 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1222-SRV-91` を足す
- 決定を docs/decisions/site-review.md に記録する
- 撮った画像はコミットしない（選手の名前が写るため）。マージせずに止まるときは、違いの場所と大きさを文で書く
- マージは冒頭の「マージ:」の行のとおり。「止まる条件」に1つでも当たったら、マージせずに判断待ちで止まる
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-91.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。指示欄の末尾は指示文の最後の行と一致

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 168d1a6b）: https://github.com/retroeater/mj-logs/tree/main/guide/168d1a6b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/168d1a6b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/168d1a6b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/168d1a6b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/168d1a6b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/168d1a6b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/168d1a6b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

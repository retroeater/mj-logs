# CHAT-1222-SRV-92

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-base
- 着手時HEAD: 03c1c0283b

## 指示

【Claude作成】Claude Code 向け指示：Bootstrap への依存を無くす（1本目の続き）: 最後の直しのレビューと、`style.css` の書き直しのマージ

Chat-Ref: CHAT-1222-SRV-92

マージ: 承認済み（チャットで。この指示文を貼ることが承認）

貼る時機: いつでも（CHAT-1222-SRV-91 は判断待ちで止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1222-srv-base を続けて使う（CHAT-1222-SRV-91 の書き直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1222-SRV-91 は、自己レビューの2回の上限の後に1つ直した（47d8e83b23）ため、マージせずに止まった。この差分だけのレビューを受け、最新の cloudflare を取り込んで確かめ直し、マージする（#734）。新しい直しは入れない。

### 決定（2026-12-22、平野さん）
- CHAT-1222-SRV-91 の判断待ちへの回答: 47d8e83b23 の差分だけのレビューを1回受け、要修正が無ければマージする
- 52問目は A: `visually-hidden`・`visually-hidden-focusable` のクラス名は変えずに残す
- 53問目は A: 選手ページの YouTube のアイコンは、公式の小さい用のアイコンを、今の 22px のまま使う。使うのは2本目

### 前提（チャット側。平野さんの決定ではない）
- 47d8e83b23 の中身は、成績詳細の X のアイコンの色の代わりの値（`#1d1d1f`）・テストの期待値・コメントの対比の数字だけ
- SRV-91 が最後に取り込んだ後、cloudflare に未公開のページ `pro/sns/`（11 ページ前後）と `style.css`・`style.min.css` の追加が入った。`git merge-tree` では衝突は出ず、取り込んだ後の両方の CSS に `--bs-` は無く、`style.min.css` は書き出し直しと一致した（2026-12-22 14:50 ごろの cloudflare で確かめた）
- SRV-91 の「操作した状態」と 188 ページの計算済みスタイルの比べは、af21da7758 の前の版のもの。最後の版で小さく確かめ直す（手順2）
- 見た目が変わってよいのは、SRV-91 の (ア)(イ) の2つだけ（SRV-91 のログの指示欄）

## 手順
1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。docs/notes/self-review.md「収束」のとおり、47d8e83b23 の差分だけを新しい文脈のサブエージェントにレビューさせる。並行して cloudflare を取り込み、`python3 scripts/build_style_min.py` で書き出した `style.min.css` が、コミットするものと同じかを確かめる
2. 取り込んだ後の版で、その時点の `origin/cloudflare` の CSS と比べる。(1) Chromium の 390px・1280px・明暗で、`pro/sns/` の全ページと、SRV-91 で使った代表のページのうち種類の違う 10 ページ以上（成績・成績詳細・牌効率・404 を含む）の絵を比べる。(2) 同じページの全要素の計算済みスタイルを比べる。(3) リンクとボタンのホバー、クリックした後のボタン、フォーカスした検索欄、字を入れた検索欄の ✕、「本文へスキップ」を、houou/players/・saikyo/ の1ページ・live/ の1ページで明暗とも比べる。続けて全テストと、作業ブランチでの check-assets の手動実行を通す
3. CLAUDE.md「ブランチ運用」の手順でマージする。マージの後、本番の `style.min.css` が作業ブランチのものと一致するかを確かめる（15分で古いままなら「未確認の項目」に回して完了にする）。#734 に結果をコメントする

## 止まる条件
- #734 が閉じている、他セッションの着手中コメントがある（SRV の系列の、終わった指示のものは除く）
- 手順1のレビューで要修正が出る（実装に影響しない書き方の提案は直さず、#734 のコメントに移して進む）
- 手順2で、SRV-91 の (ア)(イ) と揺れのほかに、画面の違いが1つでも残る（直さずに、違いの場所と大きさを文で報告して止まる）
- 取り込んだ後の `style.css`・`style.min.css` に `--bs-` が残る
- cloudflare との差分に、`style.css`・`style.min.css`・`scripts/tests/`・docs のほかのファイルが入る
- テストか check-assets が落ちる。今回の変更と無関係な失敗なら、原因を報告に書いて止まる
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。`style.min.css` の衝突は、`style.css` を解いてから書き出し直す。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。CHAT-1222-SRV-91 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1222-SRV-92` を足す
- 決定を docs/decisions/site-review.md に記録する
- 撮った画像はコミットしない（選手の名前が写るため）
- マージは冒頭の「マージ:」の行のとおり。「止まる条件」に1つでも当たったら、マージせずに判断待ちで止まる
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-92.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 85414887）: https://github.com/retroeater/mj-logs/tree/main/guide/85414887

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

# CHAT-1205-TOP-30

- 着手日時: 2026-12-05
- 対象issue: #101
- ブランチ: work/1205-top-nav
- 着手時HEAD: 9c2d5be75

## 指示

【Claude作成】Claude Code 向け指示：共通ナビの帯の中身（ロゴ・🔎・≡）を、PC 幅でそのページの本文の幅にそろえる（#101）
Chat-Ref: CHAT-1205-TOP-30
マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-top-nav の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-top-nav を使う（work/1205-top は新トップの公開のブランチで、公開の日まで待たせているので使わない）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-top-nav origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

白地の新しい形のページの共通ナビ（細い帯）は、PC 幅でロゴ「R」が画面の左端、🔎 と ≡ が右端に出て、真ん中の本文の列から離れて使いにくい。帯の背景は画面いっぱいのまま、中身（ロゴと右のボタン）の左右の端を、そのページの本文の左右の端にそろえる。

### 決定（2026-12-05、平野さん。TOP 系列のチャットで）

- 帯の中身を、そのページの本文の幅に合わせる（案A）。本文が 400px のページは 400px、広いページはその幅、画面いっぱいのページ（帰り道の一覧のように絵が画面いっぱいのもの）は今のまま
- 帯の背景は画面いっぱいのまま。スマホ幅（本文が画面いっぱいになる幅）では今と同じ
- 「帯の中身を全ページ 400px にそろえる」（案B）・「PC 幅だけ帯にメニューを横に並べる」（案C）は採らない

### 前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

- チャット側が本番で見た（2026-12-05、PC 幅 1681px）: 帯は `nav.navbar.mj-nav-new.mj-nav-band`（`style.css` の `.navbar.mj-nav-band` 6956行目付近）で、中身は `a.mj-nav-band-logo` と `div.mj-nav-band-actions`、左右の余白は 16px。houou/ の本文は 400px の列。live/ の一覧も 400px（`.mj-saikyo` の `--mj-saikyo-max-w`）。帰り道の一覧は絵が画面いっぱい（`.mj-video-hero-content` 720px）。`style.css` には ほかに 720px・960px（最強戦の表）・1100px（番組の各話の一覧）・1200px（書籍）の本文の幅がある（要確認）
- 本番の houou/ で帯の左右の余白を `max(16px, calc((100vw - 400px) / 2))` にしてみると、ロゴと 🔎 ≡ が本文の列の上に並んだ（見本は平野さんに見せ済み）。本文の内側の余白（16px）とロゴの位置もそろえる
- 作り方の案: ページの種類ごとに本文の幅を CSS の変数（例 `--mj-page-w`）で持たせ、帯の左右の余白をそこから出す。変数の無いページは今のまま（画面いっぱい）。幅の値を2か所に書かない（本文の幅を決めている既存の変数・値を参照する）。変数を置く場所（`body` のクラス・各ページの生成・`navbar.js` の対象パスの判定など）は既存の形に合わせて選び、選んだ形と理由をログに書く
- 1ページの中で本文の幅が場所によって違うページ（例: 見出しは 400px・表は 960px）は、ページの主な列（見出し・パンくず）の幅に合わせる。どの幅にしたかをページの種類ごとに表にする
- AI 検索の欄（帯の下に開く、本文と同じ 400px、CHAT-1104-TOP-13）と ≡ のシート（中央に最大 560px）は、この指示では変えない。帯の中身の幅と食い違って見える組み合わせがあれば、画面とともに書く（直さない）
- 未マージの work/ ブランチ: work/1205-top（新トップの公開のブランチ）・title/ の作り直し（TTL 系列）・r/（RYO 系列）などが `style.css`・`navbar.js`・`assets/nav.js` を変えている見込み。同じ行・規則を変えているものを一覧にする

## 手順

1. 白地の新しい形のページの種類ごとに、本文の主な列の幅と帯の今の見え方（PC 幅）を表にする（`navbar.js` の白地の対象パスの一覧から洗い出す）。未マージの work/ ブランチで、変えるファイル（`style.css` の帯の規則・`navbar.js`・`assets/nav.js`・各ページの生成で変数を置く所）の同じ行・規則を変えているものを一覧にする。#101 に着手中コメント
2. 直し、検査（変数のあるページで帯の余白がその幅から出ること、無いページは今のまま）を足す。`docs/notes/design.md`（帯の記述）・`docs/notes/top-page.md` と `docs/decisions/top.md`（上の決定）を直す。全ページを生成し直して差分を確かめる
3. 自己レビュー（docs/notes/self-review.md）・`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝origin/cloudflare。差の出た生成物の一覧。楽天の書影の取り直しによる差は分けて書く）・画面の確かめ（1の表のページを 1366px と 1920px、明暗。スマホ幅 360px では今と同じ）。ブランチ名の別名 URL でプレビューできる状態にし、cloudflare との差分の一覧をログに書いて止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件

- 帯の作りが上の前提と違う（違いを書いて止まる）
- 未マージの work/ ブランチが帯の規則（`style.css` の `.mj-nav-band` まわり）・`navbar.js` の白地の判定・`assets/nav.js` の同じ行・関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
- 古い表のページ（黒地のナビ）の見た目が変わる
- PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）を変える必要が出た（変数を置くためでも、変えずに pro/ を表で「今のまま」として報告する）
- #101 に他セッションの着手中コメントがある

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-TOP-30.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-05）

- Chat-Ref の重複: `git log --all --grep=CHAT-1205-TOP-30` は0件。work/1205-top-nav はローカル・リモートとも無く、origin/cloudflare（9c2d5be75）から作った
- 指示欄の末尾は指示文の最後の行と一致。冒頭の雛形の行: 欠けなし

## 報告

- 状態: 対応中
- ブランチ: work/1205-top-nav
- ログ: https://github.com/retroeater/mj/blob/work/1205-top-nav/docs/logs/CHAT-1205-TOP-30.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-top-nav
- 確認用URL:
- マージ: 未
- issue: #101
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9c2d5be7）: https://github.com/retroeater/mj-logs/tree/main/guide/9c2d5be7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9c2d5be7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9c2d5be7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9c2d5be7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9c2d5be7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9c2d5be7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9c2d5be7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md

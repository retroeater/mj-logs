# CHAT-1206-TOP-36

- 着手日時: 2026-12-06
- 対象issue: #101・#696
- ブランチ: work/1206-top
- 着手時HEAD: 5728fd6bd

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の選手のカードの写真の丸を 40px にし、選手の部品の検査に top_ask.js を入れる（#101・#696）
Chat-Ref: CHAT-1206-TOP-36
マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-top を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-top origin/cloudflare` が真。TOP-35 でマージ済みの見込み）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

AI 検索（`assets/top_ask.js`）の答えに出る選手のカードの写真の丸は、「選手を探す」の候補と同じクラスを使っていて 32px になっている（`<img>` の `width`/`height` 属性は 40 で、CSS とずれている）。全ページでそろえた選手の部品（#696）の「行」の形に合わせて 40px にし、ずれも消す。あわせて、選手の部品の検査に `assets/top_ask.js` を入れ、以後ずれないようにする。

### 決定（2026-12-06、平野さん。AIC 系列のチャットで決め、TOP 系列に依頼された）

- 写真の丸を、行の形の 40px にする。今のクラス `.mj-houou-suggest-photo`（32px）と分け、`img` の属性とのずれも消す
- 選手の部品の検査 `scripts/tests/test_player_parts.py` に `assets/top_ask.js` を入れる（40px・行全体のリンクと右端の ›・頭文字の丸・下の「残す違い」を確かめる）。写真の丸の直しと同じ指示で足す
- 直さない（残す）こと: 押した先は答えた大会の個人成績のまま（予定の答えと5大会に記録の無い在籍者は pro/ の個別ページ）／個人成績のページの無い人はカードにしない／「選手×大会」で1枚、名前の上に大会のチップ（12px）、3枚まで・4枚目から「ほか N件」。AIC 系列が CHAT-1206-AIC-71 で docs/notes/design.md の「選手の部品」の行に書く
- いつ直すかは TOP 系列が決める（2026-12-06、TOP 系列のチャットで、すぐ直す）

### 前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

- チャット側が cloudflare（8963873868、2026-12-06）で読んだ: `assets/top_ask.js` の 212行目付近（頭文字の丸）・219行目付近（写真の `<img>`）が `mj-houou-suggest-photo` を使う。`style.css` の `.mj-houou-suggest-photo` は 3683・5007・5474・5800・5918行目付近にあり、pro/ の行（`.mj-pro-recent-link`・`.mj-pro-row-link`）でも使われている。頭文字の丸の共通の規則は 5789行目付近（`:is(.mj-houou-avatar, .mj-houou-suggest-photo, .mj-houou-player-photo).is-initial`）
- AIC-70 のログ（`## 経過`「2. 突き合わせの表」）で、カードを描く箇所は `initialMark()`・`photoMark()`・`playerCard()`。画面の値は写真の丸 32×32px、行全体が `<a>`、右端に ›、名前 16px、チップ 12px（390px と 1280px で同じ）。頭文字の丸・›・名前の大きさはすでに選手の部品の形と同じ
- 作り方の案: 選手の部品で 40px の行の丸に使っているクラス（`.mj-houou-player-photo` か pro/ の行の丸。#696 の design.md の「選手の部品」の行で確かめる）があれば、それを使う。無ければ AI 検索のカード用のクラスを足し、頭文字の丸の共通の規則（`:is(...)`）に入れる。値を2か所に書かない
- 「選手を探す」の候補の一覧の丸（32px）は正（design.md の残す違い）なので変えない。`.mj-houou-suggest-photo` の規則と、それを使うほかのページ（pro/ の行など）の見た目を変えない
- AIC 系列の #707（入力中に選手名の候補を出す、pro/ の公開の後）も `assets/top_ask.js` を変える。未マージの work/ ブランチで `assets/top_ask.js`・`style.css` の同じ規則・`scripts/tests/test_player_parts.py` を変えているものを一覧にする
- 検査は `test_player_parts.py` の既存の形（ほかのページの部品の確かめ方）に合わせる。`top_ask.js` は描画を JS で行うので、既存の JS の検査（`scripts/tests/test_top_page.py` の node で動かす形）を使うか、CSS とクラスの対応を静的に確かめるかは、既存の形で選び、ログに書く

## 手順

1. 上の前提を実物で確かめ、`## 経過` に書く（クラスの読み手の表、未マージの work/ ブランチの一覧）。#101 に着手中コメント
2. 直し、`test_player_parts.py` に `top_ask.js` の確かめ（40px・行全体のリンクと右端の ›・頭文字の丸・残す違い）を足す。修正前のコードでは 40px の検査が落ちることを先に確かめる。`docs/decisions/top.md` に上の決定を足す（design.md の「選手の部品」の行は AIC-71 が書くので、食い違いがあれば書かずにログに書く）
3. 自己レビュー（docs/notes/self-review.md）・`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝origin/cloudflare。差の出た生成物の一覧。楽天の書影の取り直しによる差は分けて書く）・画面の確かめ（houou/ の AI 検索で、写真のある選手と頭文字の選手が出る答えの見本を流し込み、390px と 1280px、明暗。「選手を探す」の候補・pro/ の行の丸が今のままであること）。ブランチ名の別名 URL でプレビューできる状態にし、cloudflare との差分の一覧をログに書いて止まる

## 止まる条件

- カードの描き方・クラスの使われ方が上の前提と違う（違いを書いて止まる）
- 未マージの work/ ブランチが `assets/top_ask.js` の `initialMark()`・`photoMark()`・`playerCard()`、`style.css` の同じ規則、`test_player_parts.py` の同じ検査を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 「選手を探す」の候補・pro/ の行など、ほかの部品の見た目が変わる
- Worker（`workers/ask/`）・PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）を変える必要が出た
- #101 に他セッションの着手中コメントがある

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-TOP-36.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

（作業中）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 13391c1c）: https://github.com/retroeater/mj-logs/tree/main/guide/13391c1c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/13391c1c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d6dfc544.md

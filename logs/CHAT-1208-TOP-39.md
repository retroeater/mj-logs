# CHAT-1208-TOP-39

- 着手日時: 2026-12-08
- 対象issue: #101・#696
- ブランチ: work/1208-top
- 着手時HEAD: dbc0886d81

## 指示

【Claude作成】Claude Code 向け指示：トップ top/ の顔写真を行の 40px の部品にそろえ、お気に入り（★）の保存の注記を置く（#101・#696）
Chat-Ref: CHAT-1208-TOP-39
マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

未公開のサイトのトップ top/ を、直近1週間の変更（選手の部品の 40px の丸〈#696、TOP-36〉・pro/ の ★ の保存の注記〈PRP〉）にそろえる。新しいトップの公開（work/1205-top、公開の日まで判断待ち）の前に cloudflare 側で直しておく。

### 決定（2026-12-08、平野さん。TOP 系列のチャットで）

- ① 誕生日とお気に入りの予定の顔写真を、AI 検索のカード（CHAT-1206-TOP-36）と同じく行の 40px の部品のクラスに替え、選手の部品の検査（`scripts/tests/test_player_parts.py`）にトップを入れる。見た目は変えない
- ② pro/ のトップの説明文の末尾にある ★ の保存の注記（「お気に入り（★）…この端末のブラウザにだけ保存されます」）を、同じ ★（`mj:favorites`）を使うサイトのトップにも置く
- ①②を1本の指示で行い、プレビューで止める（マージは別に聞く）

### 前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

- チャット側が cloudflare（dbc0886d、2026-12-08）で読んだ:
  - 誕生日の行は `scripts/generate_top_page.py` の `pro_pages.photo_html(..., "mj-houou-suggest-photo mj-top-photo", PHOTO_SIZE)`（231行目付近）、お気に入りの予定の行は `assets/top.js` の `const cls = 'mj-houou-suggest-photo mj-top-photo'`（334行目付近）と頭の1字への差し替え（284行目付近 `img.className + ' is-initial'`）。「選手を探す」の候補の 32px のクラスを、`assets/top.css` の `.mj-top .mj-houou-card .mj-top-photo { flex: 0 0 40px; width: 40px; height: 40px; }` で 40px に上書きしている
  - 行の 40px の丸のクラスは `.mj-saikyo-n-avatar`（`test_player_parts.py` の PHOTO_SIZES の「行」。頭の1字の丸 `.is-initial` の規則もある。TOP-36 で AI 検索のカードも使う）。pro/ の一覧の行は `assets/pro.js` で `photoEl(..., 'mj-saikyo-n-avatar', 40)`
- 作り方の案: 生成と JS のクラスを `mj-saikyo-n-avatar` にし、`top.css` の上書きの規則を消す（値を2か所に書かない）。`.mj-top-photo` に別の読み手（ほかの規則・JS の選択子・検査）が残るなら、消すか残すかをログに書く。`mj-houou-card` の中に `.mj-saikyo-n-avatar` を置いたときの余白・縮み（flex）が今の見た目と変わるなら、変わらない形にする
- 検査の案: `test_player_parts.py` の既存の形に合わせる。生成物（`top/index.html`）は `published_pages()` が読むので、誕生日の行の写真が行のクラスであることを確かめる。`assets/top.js` は `ScriptPartsTest` の静的な確かめ（TOP-36 の `test_ask_cards` と同じ形）で、候補の 32px のクラスを使わないこと・頭の1字の丸が行のクラスであることを確かめる。`scripts/tests/test_top_page.py` にクラス名を見る検査があれば合わせて直す
- ★ の注記の案: `scripts/generate_pro_pages.py` の `FAV_NOTE_HTML`（`<details class="mj-log-terms">`、2026-11-30 の決定 K11）を、トップの末尾の説明文（`.mj-lead`）の文末に同じ形で置く。文面は pro/ と同じにするか、トップは「最近見た選手」を使わないので「お気に入り（★）は、この端末のブラウザにだけ保存されます（ほかの端末には引き継がれません）」にするかは、既存の形（定数の共有のしかた）を見て選び、ログに書く。同じ文を2か所に書かない形（pro_pages の定数を使う・文だけ差し替える）がよい見込み
- `docs/notes/top-page.md`（構成・お気に入りの予定・誕生日の行）と、必要なら `docs/notes/design.md`「選手の部品」の行（トップの行を足す）を直す。design.md の同じ行は AIC 系列も直しているので、今の内容を読んでから足す

## 手順

1. 上の前提を実物で確かめ、`## 経過` に書く（`mj-houou-suggest-photo`・`mj-top-photo` の読み手の表、未マージの work/ ブランチで `assets/top.js`・`assets/top.css`・`scripts/generate_top_page.py`・`scripts/tests/test_player_parts.py`・`scripts/tests/test_top_page.py` を変えているものの一覧）。#101 に着手中コメント
2. ①②を直し、検査を足す。修正前のコードでは新しい検査が落ちることを先に確かめる。上の決定を `docs/decisions/top.md` に足す
3. 自己レビュー（docs/notes/self-review.md）・`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝origin/cloudflare。差の出た生成物の一覧。見込みは `top/index.html` だけ。楽天の書影の取り直しによる差は分けて書く）・画面の確かめ（`/top/` を 390px と 1280px、明暗で。localStorage の `mj:favorites` に写真のある選手・無い選手を入れ、誕生日の行・お気に入りの予定の行の丸が直す前と同じ 40px であること、★ の注記が開閉すること。pro/ の行・「選手を探す」の候補が今のままであること）。ブランチ名の別名 URL でプレビューできる状態にし、cloudflare との差分の一覧をログに書いて止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件

- 写真のクラス・★ の注記の実物が上の前提と違う（違いを書いて止まる）
- 直した後に、トップの行の丸の大きさ・余白、またはほかの部品（pro/ の行・「選手を探す」の候補・AI 検索のカード）の見た目が変わる
- 未マージの work/ ブランチ（work/1205-top を除く）が `assets/top.js` の写真の部分・`assets/top.css` の `.mj-top-photo` の規則・`generate_top_page.py` の誕生日の行・`test_player_parts.py` の同じ検査を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。work/1205-top（新しいトップの公開のブランチ）との重なりは止まらずにログに書く（公開の指示で取り込む）
- PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）を、定数を読む以外に変える必要が出た
- #101 に他セッションの着手中コメントがある

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-TOP-39.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

（作業中）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dbc0886d）: https://github.com/retroeater/mj-logs/tree/main/guide/dbc0886d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbc0886d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dbc0886d.md

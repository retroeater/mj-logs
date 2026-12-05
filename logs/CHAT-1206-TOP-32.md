# CHAT-1206-TOP-32

- 着手日時: 2026-12-06
- 対象issue: #101
- ブランチ: work/1206-top
- 着手時HEAD: 0afac1119

## 指示

【Claude作成】Claude Code 向け指示：共通ナビの ≡ のメニューの幅を、帯の中身（そのページの本文の列）にそろえる（#101）
Chat-Ref: CHAT-1206-TOP-32
マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-top を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-top origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

TOP-30・31 で、PC 幅の共通ナビの帯の中身（ロゴ・🔎・≡）をそのページの本文の列（`--mj-page-w`）にそろえた。≡ を押して開くメニュー（下から出るシート）は今も中央に最大 560px で、400px の列のページでは帯より左右に 96px 広く出る。メニューの幅も同じ列にそろえ、帯・AI 検索の欄・メニューの左右の端を一致させる。

### 決定（2026-12-06、平野さん。TOP 系列のチャットで）

- ≡ のメニューの幅を、帯の中身と同じ「そのページの本文の列」にそろえる（今の 560px のままにする案は採らない）
- TOP-31 で本番に入った帯の見え方は、平野さんがブラウザで確かめ済み

### 前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

- チャット側が cloudflare（846f456dd、2026-12-06）で読んだ: メニューのシートは `style.css` の `.mj-houou-sheet`（6804行目付近、`max-width: 560px`・`margin: 0 auto`・`padding: 8px 16px …`）。帯は `.navbar.mj-nav-band` が `--mj-nav-band-side: max(0px, (100% - var(--mj-page-w, 100%)) / 2)` で列の外の余白を出している（6995行目付近）。`--mj-page-w` は 400px の列のページ（`--mj-saikyo-max-w` から）や順位変動（`--mj-race-w`）などに置かれている（要確認）
- `.mj-houou-sheet` は共通ナビのメニューのほかにも使われている見込み（大会のページの絞り込みのシートなど。要確認）。直すのは共通ナビのメニューのシートだけにする（ほかの用途の幅は変えない）。読み手を洗い出して表にする
- 作り方の案: 共通ナビのメニューのシートの `max-width` を `var(--mj-page-w, 560px)` のように、列を持つページでは列の幅、持たないページ（r/・番組の絵が画面いっぱいのページ）では今の 560px にする。値を2か所に書かない。シートの左右の内側の余白（16px）と、帯のロゴの左の余白（16px）が同じ位置に来ることを画面で確かめる
- 400px の列では項目（選手・大会・動画・リソース・良栄のまとまりと各項目）が収まる見込み。収まらない項目（折り返す・はみ出す）があれば、画面とともにログに書く（文言は変えない）
- 未マージの work/ ブランチ: work/1205-top（新トップの公開、待たせている）・PRP 系列（work/1204-prp-nenpyo など、`style.css` を変えている）・TTL・RYO 系列。`.mj-houou-sheet`・`.navbar.mj-nav-band` の同じ規則を変えているものを一覧にする

## 手順

1. 上の前提を実物で確かめ、`.mj-houou-sheet` の読み手と、変える規則を変えている未マージの work/ ブランチを `## 経過` に表で書く。#101 に着手中コメント
2. 直し、検査（列を持つページでメニューの幅が列の幅になる・持たないページは 560px のまま・ほかの用途のシートは変わらない）を足す。`docs/notes/design.md`（共通ナビの行）と `docs/decisions/top.md`（上の決定）を直す
3. 自己レビュー（docs/notes/self-review.md）・`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝origin/cloudflare。差の出た生成物の一覧。楽天の書影の取り直しによる差は分けて書く）・画面の確かめ（houou/・title/・最強戦のランキング・live/・r/ で ≡ を開いた状態を 1366px と 1920px、明暗。360px では今と同じ。大会のページの絞り込みのシートなど、ほかの用途が変わらないこと）。ブランチ名の別名 URL でプレビューできる状態にし、cloudflare との差分の一覧をログに書いて止まる

## 止まる条件

- メニューのシートの作りが上の前提と違う（違いを書いて止まる）
- 未マージの work/ ブランチが `.mj-houou-sheet`・`.navbar.mj-nav-band` の同じ規則を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- ほかの用途のシートの見た目が変わる、古い表のページ（黒地のナビ）の見た目が変わる
- PRP・RYO・TTL 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下・`assets/ryoei/` 配下など）を変える必要が出た
- #101 に他セッションの着手中コメントがある

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-TOP-32.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

（作業中）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2a4ba750）: https://github.com/retroeater/mj-logs/tree/main/guide/2a4ba750

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

# CHAT-1223-UIX-03

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-uix-live
- 着手時HEAD: f7e53e0cb4

## 指示

【Claude作成】Claude Code 向け指示：放送対局のトップで決勝の段を一番上にし、横スクロールバーを細くする

Chat-Ref: CHAT-1223-UIX-03

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-uix-live を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-uix-live の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-uix-live を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
UI の改善案（2026-12-22 のチャット、識別子 UIX）の6と8。放送対局のトップで同じカードが2回出るのを減らし、PC で太いスクロールバーがカードより目立つのを直す。

### 決定（2026-12-23、平野さん）
- 案8: 段の順は「決勝」を一番上にし、「ライブ」の段から決勝を除く（採用。docs/decisions/live.md の「段は上から『ライブ』『動画』『決勝』」〈CHAT-1125-LVP-40 の決定1 を改めた 2026-11-26 の決定〉の順を置き換える）
- 案6: 横に送る段のスクロールバーを、PC で細く、地になじむ色にする（採用）

### 前提（チャット側。平野さんの決定ではない）
- 確かめた版は cloudflare の 43ce22eb。関数・行は動くので、実物で確かめ直す
- 案8:
  - 段は `scripts/generate_live_pages.py` の `build_top_rows()`。決勝の判定は `p.slug == FINAL_SLUG`（決勝・決定戦のまとめ単位）、ライブは `v.is_live`
  - 2026-12-22 の本番では、「決勝」の12枚のうち4枚が「ライブ」、2枚が「動画」にも出ていた。決定は「ライブ」から除くことだけなので、「動画」は今のまま残し、除いた後に残る重なりの枚数を報告に書いて「判断が必要なこと」に入れる
  - 直した後の順は「決勝」「ライブ」「動画」。見出し・枚数（`TOP_ROW_LIMIT`）・カードの形は変えない
- 案6:
  - 部品は `style.css` の `.mj-log-cat-row`（`live/` のトップと `log/` で共有）。`log/` にも同じく効かせる
  - `scrollbar-width: thin` と `scrollbar-color`（色は `--mj-n-*` の変数、地は透明）の見込み。バーは消さない（続きがあることと、マウスで送れることの手がかりのため）。つまみの色は面の境の線と同じくらい控えめにしつつ、明暗どちらの配色でも見分けられる値を選び、理由をログに書く
  - 指で送る端末（iPhone・Android）では見え方が変わらない見込み（要確認）
- 平野さんの確かめ用に、直した所の画像を作業ブランチの `docs/logs/CHAT-1223-UIX-03/` に置く（置き場所と読み方は docs/notes/cloudflare.md「work/ ブランチのプレビュー」）

## 手順
1. 案8 を入れる。`live/index.html` の生成物も作業ブランチに入れ、プレビューで見えるようにする（シートの鍵が無いときの作り方は docs の決まりに従う）。直す前と後の3段のカード（題と日付）を全件の表で書き、決勝がライブの段に残っていないことを数える
2. 案6 を入れる。`live/` のトップと `log/` を、PC 幅（1280px）の明暗と 390px で撮り比べる。スクロールバーの幅で段の高さが変わる分（px）を測り、後ろの段がずれて見えないことを確かめる。ブラウザの違い（Chromium・Firefox・WebKit。用意できるものだけ）で効くかも書く
3. 関係するテストと docs/notes/live-page-design.md・docs/notes/design.md を直し、自己レビュー（docs/notes/self-review.md）を受けてから止まる。撮り比べには WebKit の 390px を入れ、無ければ docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり入れて試す

## 止まる条件
- 前提の関数・要素が実物に無い
- 同じ論点の open issue か、着手中のコメントがある
- 未マージの work/ ブランチが、上に挙げた関数・CSS の規則の同じ箇所を変えている（同じファイルの別の箇所なら止まらず、ログに書く。重なる件だけ外して進め、全部が重なるときだけ止まる）
- `live/` のトップと `log/` の段のほかの見た目が変わる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-UIX-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f7e53e0c）: https://github.com/retroeater/mj-logs/tree/main/guide/f7e53e0c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/808cb0c4.md

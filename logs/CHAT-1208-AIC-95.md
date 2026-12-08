# CHAT-1208-AIC-95

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-aic-css
- 着手時HEAD: ca790802bb

## 指示

【Claude作成】Claude Code 向け指示：404 の共通ナビを新しい形にした後の片付け（当たらなくなった style.css の規則と古いコメント・design.md の括弧書き） Chat-Ref: CHAT-1208-AIC-95 マージ: 承認済み（チャットで、条件つき。2026-12-08、平野さん）。条件は「止まる条件」のマージの項目。1つでも外れたらマージせずに止まる 貼る時機: いつでも（CHAT-1208-AIC-92 のマージ〈08f7399be2〉は済んでいる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic-css を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-css の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic-css を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-AIC-89・92 で 404 のページの共通ナビを新しい形にした（`navbar.js` の `mj-404` の分岐）。その結果、古い濃色の帯を前提にした `style.css` の規則が当たらなくなり、コメントと docs/notes/design.md の一部が実物と合わなくなった。見た目を変えずに、これを片付ける。
決定（2026-12-08、平野さん）

* AIC-89 で見つかった後片付けは、AIC-92 のマージの後に小さな指示1本でまとめて直す（直さない案は採らない）
* マージは条件つきで承認（条件は止まる条件のマージの項目）

前提（チャット側。平野さんの決定ではない）

* 片付ける所は CHAT-1208-AIC-89 のログ `## 報告`「判断が必要なこと」と `## 経過`「自己レビュー」の表にある（行番号は 1ec67248d9〜896e102b16 の時点。着手時に実物で確かめ直す）:
   * `style.css` の暗い配色の `@media` の中の `body.mj-404 .navbar-dark .dropdown-menu`（5753行付近）。404 では帯が `navbar-dark` でなくなったので当たらない（要確認: 本当にどのパスの 404 でも当たらないかを、`navbar.js` の分岐と規則のセレクタで確かめる。当たる場合が残れば消さずにログに書く）
   * `style.css` 5678〜5683行・5713〜5714行のコメント（「/pro/ などの URL の 404 は navbar.js が白地のナビにする」など）
   * `404.html` 20行のコメント（`mj-404` は style.css の目印とだけ書いている。今は `navbar.js` の分岐にも使う）
   * docs/notes/design.md の部品の表「共通ナビの 404 とドロップダウンの配色」の行の「（残すかは CHAT-1208-AIC-89 の判断待ち）」の括弧書き
* 規則を消したら、design.md の同じ行の、その規則を説明している部分も実物に合わせる
* 404 で AI 検索の context がパスの大会・選手になる件（`assets/nav.js` の `askContext()`・`askPlaceholder()`、TOP 系列の受け持ち）は、この指示では扱わない

手順

1. 上の4か所を実物で確かめ、`body.mj-404 .navbar-dark .dropdown-menu` がどのパスの 404 でも当たらないことを確かめてから消す。コメント3か所と design.md の行を実物に合わせて直す
2. テスト（`python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js`）を流す。作業ブランチのプレビュー（docs/notes/cloudflare.md「work/ ブランチのプレビュー」）で `/404.html`・無いパス・`/pro/` の下の無いパスを、明るい配色と暗い配色で開き、帯の地・下の線・ロゴの字・≡ のシートの地の色を、本番（今の版）と並べて表でログに書く（別名 URL はログに書かない）
3. 止まる条件のマージの項目をすべて満たせば、docs/decisions に決定を書いてマージする

止まる条件

* 前提の事実が実物と食い違い、どちらが正かで変える範囲が変わる（当の規則が当たる場合が残る、など）
* 未マージの work/ ブランチが同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件（1つでも外れたらマージせずに止まる）:
   * (1) 差分が `style.css`（当の規則とコメントだけ）・`404.html`（コメントだけ）・docs/notes/design.md・docs/logs・docs/decisions の範囲に収まる
   * (2) テストと check-assets の `check` が通る（docs/notes/branch-operations.md「マージするとき」）
   * (3) 手順2 の表で、プレビューの色がすべて本番と同じ
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの後の追いの push を含む）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-95.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1ea3081b）: https://github.com/retroeater/mj-logs/tree/main/guide/1ea3081b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

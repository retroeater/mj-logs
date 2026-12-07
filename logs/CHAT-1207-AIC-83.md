# CHAT-1207-AIC-83

- 着手日時: 2026-12-07
- 対象issue: #707（コメントのみ）
- ブランチ: work/1207-aic-up
- 着手時HEAD: 11c950af53

## 指示

【Claude作成】Claude Code 向け指示：何も選んでいないときの ↑ で下から2番目が選ばれる不具合を、すべての画面で直す Chat-Ref: CHAT-1207-AIC-83 マージ: 承認済み（チャットで。条件つき。2026-12-07 に平野さんが単独の問いで承認。下の「マージの条件」をすべて満たしたときだけ。決定に無い形を選ぶ必要が出たら、マージせずに止まる）。本番で外れたら、マージのコミットを revert して cloudflare へ入れ、止まる（手順3） 貼る時機: CHAT-1207-AIC-82（#707 のマージ）の完了の後。新しいセッションでも続きでもよい（任意） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-aic-up の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-aic-up を新しく作る（origin/cloudflare から）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
候補・一覧の combobox で、何も選んでいないとき（active が -1）に ↑ を押すと、一番下ではなく下から2番目が選ばれる不具合を、サイトのすべての画面で直す（CHAT-1207-AIC-80 の報告の「範囲外」で見つかった）。
決定（2026-12-07、平野さん）

* houou/ の「選手を探す」（`assets/league.js`）の ↑ の不具合を直す。同じ不具合がほかの画面に無いかも確かめ、あれば同じように直す
* 何も選んでいないときの ↑ は、一番下の行を選ぶ（`assets/live.js` の人名の候補・`assets/pro.js` の比較ページ・#707 のナビの候補と同じ動き）。それ以外の動き（↓・選んでいるときの ↑ の回り込み・Enter・Esc）は変えない

前提（チャット側。平野さんの決定ではない）

* チャット側が cloudflare（2026-12-07 16:40 ごろ）の `assets/*.js` を `ArrowUp` で grep した見立て（行番号は要確認）:
   * 不具合の形（`active = -1` から `setActive(active - 1)` → `(i + n) % n` で n-2）: `assets/league.js`（`setActive()` 381行目・↑ 404行目）、`assets/saikyo.js`（`setActive()` 966行目・↑ 1150行目）、`assets/title.js`（`stepActive()` 128行目・`setActive()` 559行目・↑ 683行目、「最近見た」の一覧）
   * 正しい形（-1 のときは一番下）: `assets/pro.js`（1301〜1304行目）、`assets/live.js`（601〜604行目）、#707 のナビの候補（`assets/top_ask.js`、AIC-82 で cloudflare に入る）
* `assets/` の外（生成のスクリプトが HTML に埋める JS など）にも同じ形があるかは未確認
* `assets/title.js` は 2026-12-07 に FLT 系列（#720、題名のプルダウンを絞り込みアイコンに替える作業）が触っている
* 見た目は変わらない直しなので、プレビューの目視は要らず、テストとキー操作の確かめで合否を決める

手順

1. `assets/` と `scripts/`（生成のスクリプトのテンプレートを含む）で、`ArrowUp` を扱う箇所をすべて洗い出し、表（ファイル・関数・行・何も選んでいないときの ↑ の動き・直すか）を `## 経過` に書く。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、直す関数を変えているものがあるかを見て、表に足す
2. 不具合のある箇所を決定のとおりに直す（直し方は、そのファイルの今の書き方に合わせる。`stepActive()` のような共有の関数を変えるときは、参照をすべて洗い出して、ほかの呼び出しの動きが変わらないことを確かめる）。直した箇所ごとに node のテスト（何も選んでいないときの ↑ で一番下・↓ で一番上・選んでいるときの回り込みが今のまま）を足すか、既存のテストに足す。既存のテストがすべて通ることを確かめる。直した画面の仕様の文書（docs/notes/ の該当の節）に動きが書いてあれば直し、決定を docs/decisions に記録する
3. push し、作業ブランチのプレビューを headless Chrome で、直した画面ごとに確かめる（候補・一覧を出して、何も選ばずに ↑ → 一番下が選ばれる、続けて ↓ → 一番上に回る）。下の「マージの条件」をすべて満たせば cloudflare へマージする。マージの後、本番（`?v=<マージの SHA>`）で同じ確かめをする。本番に新しい版が出たかは、そのコミットか後のコミットの check-run「Workers Builds: mj」で見る。15分で本番が古いままなら「未確認の項目」に回して完了にする。本番で ↑・↓・Enter のどれかが期待と違えば、マージのコミットを revert して cloudflare へ入れ、止まる

マージの条件

* 変えたのは、何も選んでいないときの ↑ で選ぶ行だけ（決定のとおり。ほかの動き・見た目は変えていない）
* node のテストと既存のテストがすべて通る
* 手順3 のプレビューの確かめが、直した画面のすべてで期待どおり
* 未マージの work/ ブランチ（FLT の title.js の作業を含む）が、直した関数と同じ関数を変えていない。docs/notes・docs/decisions の衝突は、両方の変更が両立するとき（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

止まる条件

* マージの条件のどれかを満たさない（マージせずに止まる）
* 決定に無い形を選ぶ必要が出た（例: ↑ で一番下を選ぶと、その画面のほかの動きと食い違う）（マージせずに止まる）
* 本番で外れた（手順3 のとおり revert して止まる）
* cloudflare への push が権限判定で3回とも実行されない（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直した画面の一覧と、直さなかった箇所とその理由を書く）
* マージは冒頭の「マージ:」の行のとおり
* #707 に、この直しの結果を1件コメントする（#707 の状態は変えない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-AIC-83.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 11c950af）: https://github.com/retroeater/mj-logs/tree/main/guide/11c950af

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

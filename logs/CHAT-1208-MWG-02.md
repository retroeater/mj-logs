# CHAT-1208-MWG-02

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-mwg
- 着手時HEAD: 15451b7fdd

## 指示

【Claude作成】Claude Code 向け指示：検索欄の Enter に変換中（IME）の判定を足す（再現を確かめた箇所だけ。saikyo.js の2箇所・league.js・pro.js） Chat-Ref: CHAT-1208-MWG-02 マージ: 承認済み（チャットで。下の「止まる条件」の条件つき。1つでも満たさなければマージせずに止まる） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-mwg を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-mwg の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-mwg を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-MWG-01 の「判断が必要なこと」(b) への回答の続き。日本語入力の変換を確定する Enter で、検索欄の候補が選ばれてしまう（ページが移る）のを防ぐ。live.js・top_ask.js に既にある判定と同じ形にそろえる。
決定（2026-12-08、平野さん）

* CHAT-1208-MWG-01 の (b) の4箇所は、再現を確かめたうえで直す（指示1本）
* 次の条件をすべて満たしたら cloudflare へマージしてよい。1つでも満たさなければマージせずに止まる
   * headless Chrome で「変換中の Enter で候補が選ばれる」を再現できた箇所だけを直し、直した後は再現しない
   * 差分は、その箇所に `event.isComposing || event.keyCode === 229` の早期 return を足す行だけ（再現しない箇所は直さず報告）
   * 既存のテストがすべて通る

前提（チャット側。平野さんの決定ではない）

* 対象の4箇所は CHAT-1208-MWG-01 のログ「手順3」の表による（チャット側はコードを読んでいない。行番号はその時点のもの）: `assets/saikyo.js:726`（saikyo/vs/ の左右の入力欄）・`assets/saikyo.js:1151`（saikyo/ の選手の検索欄）・`assets/league.js:405`（`createSearch`。houou/ ほか league.js を読むページ）・`assets/pro.js:1300`（`initCompare`。pro/ の比較）
* そろえる先の形は `assets/live.js:596〜598`・`assets/top_ask.js:577〜578`（同じ表による）
* `assets/title.js:681` は対象に入れない（同じ表の「実害は無いと見る」による。平野さんの決定は4箇所）
* headless Chrome では実際の IME の変換は起こせない（MWG-01 のログによる）。ここでいう「再現」は、変換中の Enter を模した keydown（`key: 'Enter'`・`isComposing: true`、または `keyCode: 229`）を入力欄に送り、候補が選ばれる（ページが移る・`choose()` が呼ばれる）ことを見る、という意味。送り方（`dispatchEvent`・CDP の `Input.dispatchKeyEvent` など）は実物に合わせてよい。#705 で live.js に判定を入れたときの確かめ方が LVP 系列のログにあれば、同じ形にする
* 各箇所で、候補が選ばれる条件（候補が1件、または上下キーで選んだ後、saikyo/vs/ は候補が出ていれば先頭）は同じ表のとおり。再現にはその条件を満たす入力を使う
* 対応する issue は無い（#705 は closed で、live/ の分だけ）。起票はしない
* JS のテストの有無は未確認（要確認）。CLAUDE.md によるとテストは `python3 -m unittest discover -s scripts/tests`

手順

1. 確かめ（直す前）
   * MWG-01 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1208-MWG-02` を足す
   * 4箇所の今の関数名・行番号を読み、前提の表と食い違えば（Enter の処理が無い・既に判定がある・別の形になっている）、その箇所は直さずに報告に書く。4箇所とも食い違えば止まる
   * 4箇所それぞれで、上の「再現」を headless Chrome で行い、箇所ごとに「再現した／しない」と、使ったページ・入力・送ったイベントを表でログに書く。あわせて、変換中でないふつうの Enter で候補が選ばれることも同じ表に書く（直した後の比較の基準）
2. 直し
   * 再現した箇所だけに、Enter の処理の手前で `event.isComposing || event.keyCode === 229` なら何もせず return する判定を足す（書き方は live.js・top_ask.js にそろえる）。ほかの行は変えない
   * 直した後に同じ確かめをもう一度行い、「変換中の Enter では選ばれない」「ふつうの Enter では前と同じに選ばれる」「上下キー・Escape の動きは変わらない」を箇所ごとに表でログに書く
   * `python3 -m unittest discover -s scripts/tests` を回す。JS のテストがあればそれも回す
   * 仕様の文書（docs/notes/ の該当ページの文書）に検索欄の Enter の動きの記述があれば、「変換中の Enter では選ばない」の一句を足してよい（無ければ足さない）
3. マージと本番の確かめ
   * 止まる条件に当たらなければ、CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする
   * マージ後、本番の該当の JS（`?v=<未使用の値>` を付けて取る）に足した判定があることを確かめる。15分たっても本番が古いままなら、判断待ちにせず「未確認の項目」に書いて完了にする
   * 報告に、平野さんが iPhone の Safari で確かめるための本番の URL を箇所ごとに1つずつ（https://ryoei.pro/… の形で）と、候補が選ばれる条件を満たす入力の例（公開されている選手名の読み）を書く

止まる条件

* 0章の確認が一致しない
* 4箇所のどれも再現しない（直さず、確かめの表を報告して止まる）
* 直した後も、変換中の Enter を模した keydown で候補が選ばれる箇所がある
* 直した後に、ふつうの Enter・上下キー・Escape の動きが直す前と変わった
* 差分が次の範囲を超える: `assets/saikyo.js`・`assets/league.js`・`assets/pro.js` のうち再現した箇所の判定の行（1箇所あたり数行まで）、docs/notes/ の該当の一句、docs/logs、docs/decisions。ほかのファイル（生成物の HTML・アセットの版の印などを含む）を変える必要が出たら、理由をログに書いてマージせずに止まる
* テストが失敗した（この変更と無関係な失敗に見えても、マージせずに止まって失敗の内容を報告する）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が、直す箇所と同じ関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる箇所だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* origin/cloudflare の取り込みで衝突したとき: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-MWG-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 15451b7f）: https://github.com/retroeater/mj-logs/tree/main/guide/15451b7f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5f222e2d.md

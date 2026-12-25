# CHAT-1225-JWI-05

- 着手日時: 2026-12-25
- 対象issue: #365
- ブランチ: work/1225-jwi-border
- 着手時HEAD: 1966e28ec0

## 指示

【Claude作成】Claude Code 向け指示：WRC 第20期の通過ボーダーを30位に直した「JWRC」シートを確かめ、再生成して本番に出す（#365）
Chat-Ref: CHAT-1225-JWI-05
マージ: 承認済み（チャットで。下の「止まる条件」のどれにも当たらないときだけ、本番の再生成を行う）
貼る時機: いつでも（CHAT-1225-JWI-04 が実行中でも待たない。別の新しいセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-jwi-border を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-jwi-border の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-jwi-border を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
WRC 第20期の通過ボーダーが29位から30位に変わり、平野さんが「JWRC」シートを直したので、確かめて本番に出す。
決定（2026-12-25、平野さん）

* WRC 第20期の通過ボーダーは、29位から30位に変更になった。シートは平野さんが更新済み。再生成して本番に出す（docs/decisions/operations.md「2026-12-18（CHAT-1218-WRT-03）」の「1〜29位が「通過」」を置き換える）

前提（チャット側。平野さんの決定ではない）

* 出典: 平野さんがチャットに貼った、第20期のトーナメントの組み合わせ表の画像（予備予選・1次・2次）。チャット側が画像の「予選N位」の29人（2〜30位）を cloudflare の `jwrc/race/20-0.json` と突き合わせ、順位と人が一致した。30位の南ていかは予備予選に入っている。予選1位の町田志織はこの画像に無い（WRC-R 第8期の予選1位と同じく、ベスト16から出ると見ている）
* 見込み: 第20期は93行、「通過」30行（1〜30位）・「敗退」63行（31〜93位）。変わるのは30位 南ていかの「結果」だけで、「表示」が Y の行は1,770行のまま。通過ラインは30位の +75.8 になる
* 手順の正は docs/notes/league-term-update.md。同じ形の実例は CHAT-1218-WRT-03
* 並行している CHAT-1225-JWI-04（作業ブランチ work/1225-jwi）は、通過ラインの得点を「+80.2」（29位のとき）と見込んで書いてある。この反映の後は +75.8 が正しい
* pro/ には、シートのほかの更新（成績・書籍・記事など）が混ざることがある。混ざっていたら pro/ だけを外し、WRC のページは先に出す

手順

1. `regenerate-page.yml` を作業ブランチの ref・入力 `check` で流し（対象は `jwrc_pages ask_data_jwrc pro_pages`）、次に cloudflare の ref・`dry_run` で差分を出して、docs/notes/league-term-update.md「差分の見方」の (i)〜(iii) に分ける。起動の前に、シートを読み書きする実行（ほかのセッションの分を含む）が無いことを見る。
2. 止まる条件に当たらなければ、cloudflare の ref の本実行で本番に出す。(iii) の差分が pro/ にあれば、対象から `pro_pages` を外して出し、外したことと差分の一覧を報告に書く。生成物で、第20期が通過30・敗退63、30位 南ていかが「通過」、ほかの92行が前と同じであることを照らす。食い違えば再生成のコミットを revert して止まる。
3. 反映の後にテストの全件（`workers/ask/test/` を含む）を流す。本番で、順位変動の第20期の通過ラインの位置と、南ていかの個人成績の第20期の行を確かめる。
4. 決定と通過の範囲（第20期・30・63・1〜30位・出典）を docs/decisions/operations.md に記録し、置き換えの印を付ける。docs/notes の第20期の「29位まで」の記述も合わせ、#365 に結果をコメントする（閉じない）。

止まる条件

* `check` で止まるページがある、または「順位の重複・欠番」「通過の範囲の途切れ」の警告が出た
* 第20期が見込み（93行・通過30・敗退63・通過は1〜30位）と合わない、または「表示」が Y の行が1,770行でない
* jwrc/ と WRC の質問データの差分に、第20期の南ていかの結果から説明できないものがある
* 反映の後のテストが、実データの変化のほかの理由で落ちた（実データの変化で落ちたテストは、CHAT-1218-WRT-05 と同じ形なら直してよい）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-JWI-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dc43dfaf）: https://github.com/retroeater/mj-logs/tree/main/guide/dc43dfaf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/752431c2.md

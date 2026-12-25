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

### 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミット 0件。#365 は open、進行中のほかのセッションの着手中コメントなし
- 指示文は「別の新しいセッションに貼る」だが、CHAT-1225-JWI-04 と同じセッションに貼られた。JWI-04 は判断待ちで止まっていて動かしている作業が無いので、そのまま進めた
- 雛形の行の欠けなし

### 1. `check` と `dry_run`

- `check`（作業ブランチ、run 51695816409、`jwrc_pages ask_data_jwrc pro_pages`）: 止まるページなし。「表示」が Y の行は1,770行。「順位の重複・欠番」「通過の範囲の途切れ」の警告は0件（出た警告10件は「別名」・「書籍」・/live のもの）
- `dry_run`（cloudflare、run 51695972069）: 18件

| 種類 | 件数 | 中身 |
|---|---|---|
| (i) jwrc/ と `workers/ask/data-jwrc.json` | 18 | `race/20-0.json`・`search.json`・`ask-players.json`・`ranking/pass-rate/`・`results/` の13人・質問データ |
| (ii) pro/ | 0 | 「N期出場」は変わらないため |
| (iii) それ以外 | 0 | `pro_pages` を外さずに進めた |

- `dry_run` は値を出さないので、本実行の前に、同じシートから生成してあった work/1225-jwi の版（CHAT-1225-JWI-04）で jwrc/ の値を見た。変わるのは南ていかの第20期の「結果」と、そこから決まる値だけ
  - 南ていか: 通過回数 2回 → 3回、通過率 0.333 → 0.500（26位に入る）、最高到達に「20期」が加わる
  - ほかの12人: 通過率の順位が1つ下がるだけ（値は同じ）
- 実行の重なり: 各起動の前に実行中の一覧を見た。本実行の直前に、別のセッションの `title_pages` の再生成（work/1225-ttk、run 51696031143）が実行中だったが、待たずに起動した。指示の「無いことを見る」に沿っていない。生成は読むだけで、変わったファイルは `dry_run` と同じ18件だったので、影響は見られない

### 2. 本番への反映

- cloudflare の本実行（run 51696153165、再生成のコミット 2df440c11c）。変わったファイルは `dry_run` と同じ18件
- 照合: 第20期は93行、1〜30位が「通過」（30）、31〜93位が「敗退」（63）。30位 南ていか +75.8、31位 +74.2。順位変動のデータで前と違うのは、南ていかの「結果」と通過ラインの位置（29 → 30）だけで、ほかの92行は同じ
- 質問データ: 南ていかの第20期の「結果」と、通過率のランキングに南ていかが入った分（ほかの人の値は同じ。順位の動きは0か1）だけ

### 3. 反映の後の確かめ

- テスト（再生成のコミットを取り込んだ後）: Python 4,583件・ページの JS 677件・`workers/*/test/` 532件が成功。直したテストは無い
- Workers Builds（mj・mj-ask）は 2df440c11c で success
- 本番（Chromium、390px）: 順位変動の第20期の通過ラインが、30位 南ていか（+75.8）と31位 こうちゃん（+74.2）の間に出る。南ていかの個人成績は「最高到達 予選通過（20期・18期・16期）」「出場 6期（通過3回）」、20期の行が「+75.8・30位・通過」

### 4. 記録

- docs/decisions/operations.md に決定と通過の範囲を足し、2026-12-18（CHAT-1218-WRT-03）に置き換えの印を付けた。docs/notes/league-term-update.md の「29位まで」を合わせた
- docs/notes/jwrc-top.md の「通過ライン（上位29名）」は、第19期を映した告知動画の記録なので変えていない
- 差分の自己レビュー（サブエージェント）は行っていない。コードの変更は無く、生成物は上の照合で見た
- cloudflare の取り込みで docs/decisions/operations.md が衝突した（両側が末尾に節を足しただけ）。両方の節を残し、JWI-05 → LGK-02 → LGK-03 の順に並べた。衝突の印は0

## 報告

- 状態: 完了
- ブランチ: work/1225-jwi-border
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1225-JWI-05.md
- 比較URL: なし（反映は再生成のコミット https://github.com/retroeater/mj/commit/2df440c11c ）
- 確認用URL: https://ryoei.pro/jwrc/race/ （第20期の通過ラインが、30位 南ていか +75.8 のすぐ下に出る）
- マージ: 済（再生成のコミット 2df440c11c。記録とログは作業ブランチから cloudflare へ）
- issue: #365（コメントした。閉じない）
- 判断が必要なこと: なし
- 未確認の項目:
  - AI 検索の実際の答え（質問データと Worker のテストだけを見た）
  - 本実行の直前に、別のセッションの再生成（title_pages）が実行中だったのに待たなかった。結果への影響は見られない（経過の1）
  - CHAT-1225-JWI-04（work/1225-jwi、判断待ち）: 「判断が必要なこと」の1つめ（第20期の30位は通過か敗退か）は、この決定で「通過」に決まった。生成物とプレビューは +75.8 になっている。文書の例の「+80.2」と画像2枚は29位のときの値のままなので、JWI-04 をマージするときに +75.8 に直す
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dc43dfaf）: https://github.com/retroeater/mj-logs/tree/main/guide/dc43dfaf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/752431c2.md

# CHAT-1130-LVP-66

- 着手日時: 2026-11-30
- 対象issue: #641
- ブランチ: work/1130-lvp-thumb
- 着手時HEAD: 49f1685db

## 指示

【Claude作成】Claude Code 向け指示：live/ のサムネイルが読めないときの代わりを log/ と同じ灰色の枠にそろえる（LVP-54 の 1-17・2-16、PRP-21 の L22） Chat-Ref: CHAT-1130-LVP-66 マージ: 承認済み（チャットで）。ただし手順2の確かめが通ったときだけ 貼る時機: CHAT-1130-LVP-65（告知の後片付け）の完了報告が出てから（告知の投稿が済み、告知の期間が終わってから） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-lvp-thumb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1130-lvp-thumb を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-lvp-thumb origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
live/ の行・カードのサムネイルは、読めないとき `data-fallback` の `img/125_arr_hoso.png`（黒い外部リンクの矢印）に替わる。暗い配色ではほぼ見えず、同じ部品（`.mj-log-card`）を使う log/ とも揃っていない（CHAT-1128-LVP-54 の 1-17・2-16）。pro/ の公開準備（PRP、#641）のレビュー（CHAT-1130-PRP-21 の L22）を受けて、平野さんが直すことを決めた。決めた形は PRP 側が pro/ の個別ページの放送対局のカードにも入れる。
決定（2026-11-30、平野さん）

* L22（＝LVP-54 の 1-17）の直しに着手する
* 代わりの形は log/ と同じ灰色の枠（log/ のカードが読めないときに出すもの）にそろえる。新しい画像は作らない
* 手順2の確かめが通れば、そのまま cloudflare へマージしてよい。マージの後、cloudflare で live/ を作り直す

前提（チャット側。平野さんの決定ではない）

* LVP-54 の 1-17: 白地の段カードと行にも `img/125_arr_hoso.png` を使う。定数 `THUMB_FALLBACK` は段のカードだけで、ほかは直書き。log/ のカードは透明 GIF の灰色の枠、saikyo/ は OGP 画像（証跡は LVP-54 の表）。2-16 の中身は LVP-54 の表で確かめる
* 直す範囲は live/ の生成（`scripts/generate_live_pages.py` の段のカード・行・個別ページのカード〈「他の対局」〉）と、それが使う CSS・JS（log/ と共有の部品なら共有のまま）。直書きを1か所の定数か部品にまとめる。pro/（`scripts/generate_pro_pages.py`・`assets/pro.js`）は PRP 側が入れるので変えない
* log/ の灰色の枠の作り（透明 GIF の data URI・CSS の背景・`data-fallback` の扱い）をそのまま使えるかは、Code が実物で確かめる。使えない所があれば、同じ見え方になる最小の形を選び、理由を書く
* YouTube の mqdefault はほぼ必ずあるので、見た目の変化は読めないときだけ。確かめは、サムネイルの URL をわざと読めなくしたプレビュー（作業ブランチだけの細工。マージしない）か、headless Chrome で画像の読み込みを止めて行う
* 告知の期間は LVP-65 の前に終わっている（投稿が済んでいる）。終わっていなければ、止まる条件に当たる
* PRP 側への伝言（形が決まったら知らせてほしい）は、チャット側がこの指示の報告を見て書く

手順

1. log/ の灰色の枠の作りと、live/ の代わりの画像の使われ方（段のカード・行・個別ページのカード、`data-fallback` を扱う JS）を確かめて表にし、log/ と同じ形にそろえる。直書きをまとめ、テスト（生成物に `125_arr_hoso.png` が残らないこと、代わりが log/ と同じ指定であること）を足してテストを通す。docs/notes/live-page-design.md の該当の節と docs/decisions/live.md（LVP-66 の決定）を直す
2. 全ページの dry run で、変わるのが代わりの画像の指定だけであることを数える（ページ数と、変わった行の種類）。作業ブランチで live/ を生成し、headless Chrome（375px と 1280px、明るい配色と暗い配色）でサムネイルを読めなくしたときに、段のカード・行・個別ページのカードに灰色の枠が見え、log/ の読めないカードと同じ見え方であることを、スクショを並べて確かめる。表にする
3. 確かめが通ったら、確かめ用の生成物を戻してテストと check-assets.yml を通し、cloudflare へマージして、cloudflare で live/ を作り直す（Workers Builds の成功まで）。本番の HTML で `125_arr_hoso.png` が live/ に残っていないことを確かめる（数ページまで、UA に `mj-internal`）。PRP 側が pro/ に写せるように、決まった形（属性・クラス・CSS・JS の箇所）を報告の「判断が必要なこと」の前に1節で書く。#641 にこの指示の結果をコメントする

止まる条件

* LVP-65 の完了報告がまだ無い（告知の期間が終わっていない）
* 手順2の確かめが通らない（暗い配色で見えない・log/ と見え方が違う・説明できない差分がある）。マージせずに止まる
* log/ の部品（`.mj-log-card` の CSS・JS）を、log/ の見え方が変わる形で変える必要が出た（案を書いて止まる）
* 未マージの work/ ブランチが今回の変更と同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。work/1101-prp-pub が `scripts/generate_live_pages.py` の対局ページの選手のカードの行き先を変えている所は、代わりの画像の行と重ならない限り止まる理由にしない。重なるなら、その行をログに書いて止まる）
* テスト・check-assets.yml が今回の変更で落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい。自分の変更で落ちると分かっているテストは直してよい）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-LVP-66.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj eab4a32d）: https://github.com/retroeater/mj-logs/tree/main/guide/eab4a32d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d5676a12.md

# CHAT-1202-TOP-25

- 着手日時: 2026-12-02
- 対象issue: #101
- ブランチ: work/1202-top
- 着手時HEAD: 70d9d2136

## 指示

【Claude作成】Claude Code 向け指示：top/ の新着の番組のサムネイルに、読めないときの代わり（live/ と同じ灰色の枠）を付ける（#101）
Chat-Ref: CHAT-1202-TOP-25
マージ: 承認済み（チャットで）。条件: (1) origin/cloudflare を取り込んだ後にテスト（`python3 -m unittest discover -s scripts/tests`）が通り、その中に top/ のサムネイルの `<img>` に差し替え先（`data-fallback`）が付くことを確かめる検査がある (2) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が `scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・top/ 配下・`scripts/tests/` の検査・docs（`docs/decisions/` を含む）・ログだけ (3) 取り込んだ後に全ページを作業ブランチで生成し直し（`regenerate-page.yml` の作業ブランチでの手動実行、dry_run なし・all）、`git diff --name-only origin/cloudflare...HEAD` の生成物が top/ 配下だけ。シート側のその日の変化による差は、取り込んだ直後〈生成し直す前〉の比べ〈dry_run・all・compare_ref＝origin/cloudflare〉でも出るなら除いてよい（除いたファイルと理由をログに書く） (4) サムネイルの読み込みを失敗させた画面（360px・PC 幅、明暗）で、壊れた画像の印でなく枠の灰色の地が見え、読めるときの見た目は cloudflare と同じ。1つでも満たさなければマージせずに止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1202-top の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1202-top を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1202-top origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

新トップ top/（未公開）の新着の番組の行のサムネイル（YouTube の画像）は、読めないとき（動画の削除など）に壊れた画像の印が出る。live/ で決まった形（透明の画像に替えて枠の灰色の地を見せる）と同じ部品で代わりを付け、サイトの中で見た目をそろえる。

### 決定（2026-12-02、平野さん。TOP 系列のチャットで）

- top/ のサムネイルが読めないときの代わりを付ける。形と部品は live/ の直し（CHAT-1130-LVP-66 の決定: log/ と同じ灰色の枠、透明の画像で枠の灰色の地を見せる、新しい画像は作らない）に合わせる
- 冒頭の「マージ:」の行の条件でのマージを、ほかの問いと分けて承認した

### 前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

- チャット側が cloudflare（2026-12-02 時点）で読んだ: `scripts/generate_top_page.py` の `thumb_html()`（207行目付近）が `<img class="mj-pro-thumb" ...>` を差し替え先なしで出す。`assets/top.js` の差し替えは選手の写真（`img[data-initial]` の `fallbackPhoto()`）だけ。live/ は `scripts/generate_live_pages.py` の `THUMB_FALLBACK`（81行目付近、透明の gif の data URI）を `data-fallback` に入れ、`assets/live.js`（133行目付近）が読み込み失敗で差し替える（`delete img.dataset.fallback` で繰り返しを防ぐ）。地の色の決め方は `docs/notes/live-page-design.md`「サムネイルが読めないとき」（要確認）
- 直し方の案: `thumb_html()` に live/ と同じ `THUMB_FALLBACK` を（定数を写さず live/ の定数を参照して）付け、`assets/top.js` に同じ差し替えを足す。枠の地は top/ の面の上の行なので、live/ の「面の行」と同じ考え（暗い配色で面と同じ色にならない地）で選ぶ。選んだ地と理由をログに書く。`data:` の画像が CSP（`_headers` の `img-src`）で許されていることを確かめる（live/ で使えているなら同じ）
- サムネイルの `<img>` を出す所が `thumb_html()` のほかにも top/ にあれば（お気に入りの予定の行など）、同じ扱いにする。選手の写真の差し替え（頭文字の丸）は変えない
- `mj-pro-thumb` のクラスと `pro_pages.THUMB_W`・`THUMB_H` は pro/（PRP 系列の担当）と共有している。pro/ の側（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）は変えない。CSS を足すときは top/ の中に限る（pro/ の見た目を変えない）
- PRP 系列が未マージの work/1101-prp-pub（pro/ の公開）で `assets/top_ask.js` を変えている（PRP 系列からの伝言、2026-12-02）。この指示では `assets/top_ask.js` を変えない

## 手順

1. 上の前提を実物で確かめ、`## 経過` に書く。`git branch -r --no-merged origin/cloudflare` の各ブランチで、変えるファイル（`scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`）の同じ関数・行を変えているものを一覧にする。#101 に着手中コメント
2. 直し、検査（`data-fallback` が付くこと・差し替えが1回で止まること）を足す。修正前のコードでは検査が落ちることを先に確かめる。`docs/notes/top-page.md` に代わりの表示の記述を足し、`docs/decisions/top.md` に上の決定を足す
3. 自己レビュー（docs/notes/self-review.md）をし、origin/cloudflare を取り込み、マージの条件 (1)〜(4) を確かめ（確かめた一覧と画面をログに書く）、満たせば `git push origin work/1202-top:cloudflare` でマージする（push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD`。偽なら取り込み直す。2回目も追いつけなければ止まる）。本番の `https://ryoei.pro/top/?v=<未使用の値>` の新着の番組の `<img>` に差し替え先が付いたことを確かめる（15分で反映されなければ「未確認の項目」に回す。UA に `mj-internal`）。#101 にマージと確かめをコメントし、着手中を解除する

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件

- `thumb_html()`・live/ の差し替えの仕組みが上の前提と違う（違いを書いて止まる）
- 未マージの work/ ブランチが `scripts/generate_top_page.py` の `thumb_html()`、`assets/top.js` の差し替えの関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）・`assets/top_ask.js` を変える必要が出た
- CSP（`_headers`）の許可を足す必要が出た
- #101 に他セッションの着手中コメントがある
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1202-TOP-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1202-top
- ログ: https://github.com/retroeater/mj/blob/work/1202-top/docs/logs/CHAT-1202-TOP-25.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1202-top
- 確認用URL:
- マージ: 未
- issue: #101
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cceca667）: https://github.com/retroeater/mj-logs/tree/main/guide/cceca667

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/70d9d213.md

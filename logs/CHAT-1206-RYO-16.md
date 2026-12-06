# CHAT-1206-RYO-16

- 着手日時: 2026-12-06
- 対象issue: #657（着手中・マージのコメント）・#656・#101（1行のコメント）
- ブランチ: work/1206-ryo
- 着手時HEAD: c0bd428191

## 指示

【Claude作成】Claude Code 向け指示：r/ の本文の列の幅を --mj-page-w で持たせ、共通ナビの帯と ≡ のメニューを PC 幅で r/ の列にそろえて cloudflare へマージする（r/ は未公開のまま）
Chat-Ref: CHAT-1206-RYO-16
マージ: 承認済み（チャットで。2026-12-06 に平野さんが、変わる範囲〈assets/ryoei/world.css の数行。共通ナビの帯の中身〈R・🔎・≡〉と ≡ のメニューが PC 幅で r/ の本文の列〈560px〉にそろう。本文の見た目と 360px の幅は今のまま。r/ は未公開のまま〉を示した問いに単独で「マージしてよい」と回答。下の止まる条件で機械的に確かめる）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-ryo を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-ryo origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
TOP 系列（#101）で、共通ナビの帯の中身と ≡ のメニューを、PC 幅でそのページの本文の列にそろえる仕組みが入った（本文の列の幅を CSS の変数 `--mj-page-w` で持つページだけが効く）。r/ はまだ `--mj-page-w` を持たないので、帯が画面いっぱいのまま。r/ の側で列の幅を `--mj-page-w` で持たせ、帯とメニューを r/ の列にそろえる。

### 決定
- 2026-12-06、平野さん（TOP 系列のチャットで決め、伝言で受けた）: r/ も、共通ナビの帯の中身（R・🔎・≡）と ≡ のメニューの左右の端を、PC 幅で本文の列にそろえる
- 2026-12-06、平野さん: 確かめがすべて通れば、判断待ちにせずそのまま cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-06 に REST で cloudflare を読んだ:
  - `assets/ryoei/world.css` の `.ryoei` が `max-width: 560px; margin: 0 auto; padding: 0 16px 64px;`。r/ の色の変数は `:root:has(.ryoei)` に置いている
  - `style.css` の帯（`.navbar.mj-nav-band`）は `--mj-nav-band-side: max(0px, (100% - var(--mj-page-w, 100%)) / 2)` で列の外の余白を出す。≡ のメニューとシートは `max-width: min(560px, var(--mj-page-w, 100%))` の形
  - 例: 最強戦は `--mj-page-w: var(--mj-saikyo-max-w)`、順位変動は `--mj-page-w: var(--mj-race-w)` と、列の幅を決めている値を参照している（値を2か所に書かない）
- 作り方の案: `:root:has(.ryoei)`（帯は `.ryoei` の外にあるので、帯から見える所）に r/ の列の幅の変数を1つ置き、`.ryoei` の `max-width` と `--mj-page-w` の両方がそれを参照する形（560px を2か所に書かない）。帯のロゴ・≡ と本文の端の合わせ方（`.ryoei` の左右の `padding` 16px を列に含めるか）は、ほかの `--mj-page-w` のページ（最強戦・順位変動）と同じ考え方にそろえる。実物を読んで合わせ、どうしたかをログに書く
- 確かめ（作業ブランチのプレビューか本番で、headless Chrome。本番は UA に `mj-internal`、`?v=<未使用の値>` 付き）:
  - 1366px・1920px: 帯のロゴ「R」の左端が r/ の見出しの左端と、🔎・≡ の右端が本文の列の右端と、それぞれ 1px 以内でそろう。≡ のメニューを開くと r/ の列の幅で開く。「入る」の後の空間の前面（動画・メニュー）は変わらない
  - 360px: 帯・本文・メニューが今と同じ（直す前と後の画面で差が無い）
  - 直す前と後の画面（1366px・360px）を並べて `docs/logs/CHAT-1206-RYO-16/` に置く
- 入ったら #656 と #101 にそれぞれ1行のコメントを書く（TOP の系列がそれを読む）。#657 には着手中とマージのコメントを書く（どれも閉じない）

## 手順
1. #656・#657・#101 の状態と他セッションの着手中コメントを確かめ、#657 に着手中コメントを書く。上の「前提」の実物（world.css の列の幅・style.css の帯とメニューの式・ほかのページの `--mj-page-w` の置き方）を確かめ、食い違えば止まる
2. world.css を直し、直す前と後で上の確かめを流す。`python3 -m unittest discover -s scripts/tests`・`scripts/check_asset_limits.py` を流し、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする
3. check-run と本番を確かめ、#656・#101・#657 にコメントする

## 止まる条件
- 上の「前提」が実物と食い違う（帯・メニューの式が `--mj-page-w` を読まない、など）
- 差分が `assets/ryoei/world.css`（と docs・ログ）の外に出る。`style.css`・`assets/nav.js`・`navbar.js` は変えない（TOP 系列の担当）
- 1366px・1920px で帯の端と列の端のずれが 1px を超える、または 360px で直す前と後の画面に差が出る
- テスト・`check_asset_limits.py` が通らない
- 未マージの work/ ブランチが `assets/ryoei/world.css` の同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- マージ後の check-run の失敗が今回の変更によるもの、または本番の `/r/` で CSP の違反が出る（無関係な失敗は原因を報告に書いたうえで残りの手順を進めてよい）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-RYO-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミットなし。`RYO` は既存の識別子。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。「マージ: 承認済み（チャットで）」がある
- 0: 「指示」欄の末尾はこの指示文の最後の行と一致
- `work/1206-ryo` はローカル・リモートとも無かったので `git checkout -b work/1206-ryo origin/cloudflare`（c0bd428191）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c0bd4281）: https://github.com/retroeater/mj-logs/tree/main/guide/c0bd4281

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c0bd4281/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c0bd4281/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c0bd4281/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c0bd4281/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c0bd4281/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c0bd4281/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c0bd4281.md

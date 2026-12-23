# CHAT-1223-GDI-08

- 着手日時: 2026-12-23
- 対象issue: #492
- ブランチ: work/1223-gdi-tidy
- 着手時HEAD: 47ba236c

## 指示

【Claude作成】Claude Code 向け指示：許可ドメインを表にし、文書に埋めたスクリプトを scripts/ へ移し、退役した文書への参照を片付ける（#492 の案16・17・18）
Chat-Ref: CHAT-1223-GDI-08
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi-tidy を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi-tidy の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-gdi-tidy を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
ガイド文書の棚卸しの改善案（#492）のうち、規則を変えない片付け3つ。文書を読む量を減らし、今の状態と過去の経緯を見分けやすくする。
決定（2026-12-22、平野さん）

* 案16・17・18を行う（20案をすべて採用。docs/decisions/operations.md「2026-12-22（CHAT-1223-GDI-01、#492）」）

前提（チャット側。平野さんの決定ではない）

* 実物は 2026-12-23 14:10 ごろの origin/cloudflare で読んだ。案ごとに分けた作業で、CHAT-1223-GDI-07（案9、完了）の続きではない。同じ論点の往復は起きていない
* 3つとも、規則・手順の中身・環境の設定は変えない。文書の形、スクリプトの置き場所、参照の文だけを変える
* 案16: docs/notes/cloud-sessions.md「ネットワーク」の「環境に追加した許可ドメイン」は、今許可しているホストと、外したホストの経緯が同じ箇条書きに混ざっている。ホストの一覧ではない行（PC のローカルのセッションの行）も1つ混ざっている
* 案17: 埋め込みは2か所。docs/notes/perf-baseline.md「スクリプトの全文」と、docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」の wk390.py。どちらも「写して使う」と書かれ、今も使う手順（#734 は open で、直した後に同じ測り方で比べる）
* 案18: docs/new-site-design.md は退役済みで、有効な決まりは移し終えている（docs/decisions/site-review.md）。直すのは、退役した文書を今の正のように指している文だけ。「退役した〜から移した」のような由来の記述と、docs/decisions/・docs/lighthouse-baseline.md・docs/astro-migration-study.md・handover-archive-2026.md の記録、文書そのものは変えない

手順

1. 案16: 許可ドメインの一覧を「今許可しているホスト」の表（ホスト・足した日・使い道・記録の場所）と「外したホスト」の表（ホスト・外した日・理由）に分ける。日付・用途・未確認の注記・気をつけること（足したときに既存の一覧が置き換わった件、Wayback の読めなかった件など）は落とさず、表に入らない長い経緯は表の下に短くまとめる。ホストの一覧ではない行は合う節へ文面のまま移す。get_environment で実物を読めるなら照らし、違いがあれば環境は変えずに、文書を直せる分は直して報告に書く。
2. 案17: 埋め込みのスクリプトを scripts/ の下のファイルにする（置き場所と名前は Code が決める。perf-baseline の一式は1つのディレクトリにまとめる）。中身は変えない（置き場所が変わって動かなくなる所だけ直してよく、直した行をログに書く）。文書からは全文を消し、ファイルの場所と動かし方を書く。`.assetsignore` で公開の対象外になっていること、文書から取り出した元の文とファイルが一致すること、perf-baseline の手元で動くもの（本番へ要求を送るものを除く）と wk390.py（WebKitGTK を入れられれば）が動くことを確かめる。scripts/ の説明の一覧に載せる決まりがあれば従う。
3. 案18: docs/new-site-design.md を指す文を全部探し、上の前提のとおり直す所と残す所に分けて、一覧をログに書く。直す所は、有効な内容が今ある場所を指す文に替える。移し先が無い・今も有効か決められない決まりが見つかったら、直さずに報告に書く。 3つが済んだら、docs/decisions/operations.md の CHAT-1223-GDI-01 の節の案16・17・18に「→ 済」（この指示）の注記を付ける。マージの後、#492 に結果をコメントする（閉じない）。

止まる条件

* 前提が食い違う、#492 に作業中の着手中コメントがある（CHAT-1223-GDI-01〜07 のものを除く）
* 規則・手順の中身を変える必要が出た、または環境の設定を変える必要が出た（その案だけ外して残りを進め、報告に書く）
* origin/cloudflare との差分が次の範囲を出る: docs/notes/cloud-sessions.md、docs/notes/perf-baseline.md、scripts/（新しく置くファイルと、要るならそのテスト）、docs/notes/static-generation.md（スクリプトの説明）、案18で直す docs/notes/ の行、docs/handover.md（関連文書の表と、この3つを指す行）、`.claude/rules/webkit.md`（手順を指す文が変わるとき）、docs/decisions/operations.md、docs/logs/。範囲の外の食い違いは直さずに報告か issue に書き、範囲の内の直しは「マージ:」の行のとおり進める
* 新しい依存を足す必要が出た
* 未マージの work/ ブランチが、変える文書の同じ節を変えている（重なる案だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。#492・#734 は open。#492 の着手中コメントは CHAT-1223-GDI-01〜07 のものだけ。着手中コメント: https://github.com/retroeater/mj/issues/492#issuecomment-7981940166
- 未マージの work/ ブランチの重なり: docs/notes/design.md（work/1221-top・work/1223-abt の「共通ナビ」の行）と docs/notes/static-generation.md（同じ2本の「ページの一覧」）は、この指示で変えた行と別の所。同じ節を変えているものは無いので、外した案は無い

### 案16（許可ドメイン）

- get_environment の実物は 25個。文書に無かった4個を表に足した: `docs.x.com`・`developer.x.com`・`www.help-note.com`（2026-12-19、docs/decisions/sns.md の CHAT-1219-SNR-01 の節）、`docs.github.com`（2026-12-23、CHAT-1223-GHF-03 のログ）。文書にあって実物に無いホストは無し。環境は変えていない
- 前の版の一覧にあったホスト・日付・issue 番号・Chat-Ref・文書の名前 91種類が、直した後の節に全部あることを機械で確かめた（`2026-11-13` だけ落ちていたので戻した）。表の「今許可しているホスト」は実物の 25個と一致
- 補い: `www.ma-jan.or.jp`・`x.com`・`pbs.twimg.com`・`*.youtube.com`・`ryoei.pro`・`thumbnail.image.rakuten.co.jp` の「使い道」は元の文に無く、今のスクリプトと文書から書いた
- 平野さんの PC のローカルのセッションの行は、文面のまま「始め方」の末尾へ移した

### 案17（スクリプト）

- 置き場所: `scripts/perf_baseline/`（10ファイル）と `scripts/wk390.py`。中身は1文字も変えていない（前の版の文書から取り出した全文と `cmp` で11ファイルとも一致）。直した行は無し
- 公開の対象外: `.assetsignore` の `scripts` に入る。`check_asset_limits.published_files()` に scripts/ のファイルは0件
- 動かし方のコマンドは、スクリプトの場所 `P` と結果の置き場所 `O` に分けた（結果の JSON がリポジトリに混ざらないように）
- 測った時点の版（0009b4b5eb）の木で、取り出した元の文と移した後のファイルを両方動かし、m1・m2・m2b・m3・m4・m6（coverage、5ページ）・m6b の結果が一致した。文書の値とも合う（3,791 枚、style.css 216,611 / 58,352 / 46,701、1件あたり /pro/ 701.5・/live/ 1,319.5 バイト、1-1 の表は差なし）。tables.py は、m5・m6 を作り物の値にして出力が一致
- 本番へ要求を送る `m5_prod.py` と `m6_lab.js prod` は動かしていない
- **今の版では m2・m2b・m6b（Bootstrap のファイルを #734 で消したため）と m4（live/ の行の形が変わったため）が止まり、tables.py も動かない。** 移す前からの状態で、perf-baseline.md「スクリプト」に書いた
- `wk390.py`: WebKitGTK をコンテナに入れ、手元のサーバの `/title/` で明・暗とも動いた（幅 390、`prefers-color-scheme: dark` は false と true、UA に `mj-internal`、PNG は 390×844）
- docs/notes/static-generation.md「メンテナンス用スクリプトの詳細」に2行足し、docs/handover.md の関連文書の表の perf-baseline.md の行を直した。`.claude/rules/webkit.md` は節の名前で指しているので変えていない

### 案18（new-site-design.md への参照）

| 場所 | 扱い |
|---|---|
| docs/notes/design.md「濃色トークン（7個）」 | 直した: `style.css` の「カラートークン」の節 |
| 同「濃色のコントラスト」「トークンの命名」 | 直した: 値・名前は `style.css` の「カラートークン」の節、決まりは退役した文書から移したものと明記 |
| 同「共有ボタン」 | 直した: 部品は消してあるので、出典を #409・#191・#530 にした |
| docs/notes/video-wayhome.md の #162 の節（ページ固有の情報量） | 直した: docs/notes/pro-pages.md「個別ページ」 |
| docs/notes/design.md「画面設計の原則」（2か所）「スパークライン」「data-bs-theme」、ogp.md、redirects.md、static-generation.md、video-wayhome.md の濃色固定の項（2か所） | 残した: 「退役した」と書いた由来の記述 |
| docs/notes/video-wayhome.md の #102 第2段の節（2か所） | 残した: 当時の記録で、直後に退役したと書いてある |
| docs/handover.md「現行サイトを育てて新サイトにする」 | 残した: 退役したという記述 |
| docs/decisions/、docs/lighthouse-baseline.md、docs/astro-migration-study.md、退役した文書そのもの | 残した: 記録（指示のとおり） |
| scripts/tests/test_doc_references.py の除外の一覧 | 残した: 検査が使う値 |
| style.css のコメント2か所（「カラートークン」の節、`.mj-video-hero-content` の前） | 範囲の外なので直していない（報告に書いた） |

- 移し先の無い決まり・今も有効か決められない決まりは無し

### 自己レビュー（サブエージェント、1回）

| 指摘 | 扱い |
|---|---|
| 要修正: `ssl.gstatic.com` の「許可したことが無い」は元の文「許可していない」と意味が違う | 直した |
| design.md の2行は、決まりの中身が style.css に無い | 直した（退役した文書から移したと添えた） |
| 測った時点の版では相対パスの P で動かない | 直した（P を絶対パスにすると書き、m1・m2b・m4 で動くことを確かめた） |
| 承認で足したホストに `docs.github.com` が無い | 直した |
| 使い道の補いをログに書く | 書いた（上） |
| ログの経過が無い | 書いた（この節） |
| 省かれた事実（`ekidata.jp` の 200、`note.com` の 2026-12-13 の確認） | 戻した |

- 直しは文書だけなので、2回目のレビューはしていない

### マージ

- check-assets（手動実行、run 51265695251、dbcc4c85be）: success。その後のコミットは cloudflare の取り込み2回だけ（衝突なし）
- 取り込んだ後のテストの全件: 4251 件 OK
- マージの push の範囲: `fd74271b10..5b0311efea`
- #492 に結果をコメントした: https://github.com/retroeater/mj/issues/492#issuecomment-7982258907

## 報告

- 状態: 完了
- ブランチ: work/1223-gdi-tidy
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-GDI-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-gdi-tidy
- 確認用URL: なし
- マージ: 済（5b0311efea）
- issue: #492（コメントのみ。open のまま）
- 判断が必要なこと: なし
- 未確認の項目:
  - 計測の一式は、今の版では半分ほど動かない（`m2_bootstrap.py`・`m2b_source_classes.py`・`m6b_bs_rules.py`・`m4_items.py`・`tables.py`）。Bootstrap のファイルを消したのと、/live/ の行の形が変わったためで、移す前から同じ。測った時点の版では動く。#734 の直しの後に今の版を同じ測り方で比べるなら、先にスクリプトの直しが要る
  - 本番へ要求を送る `m5_prod.py` と `m6_lab.js prod` は動かしていない
  - style.css のコメント2か所（「カラートークン」の節と `.mj-video-hero-content` の前）も、退役した docs/new-site-design.md を指している。差分の範囲の外なので直していない
  - 仮置き: スクリプトの置き場所は `scripts/perf_baseline/` と `scripts/wk390.py`／ほかの案: wk390.py も1つのディレクトリに入れる／戻し方: ファイルを動かし、文書の場所の記述を直す
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a8176822）: https://github.com/retroeater/mj-logs/tree/main/guide/a8176822

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8176822/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8176822/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8176822/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8176822/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md

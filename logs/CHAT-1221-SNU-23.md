# CHAT-1221-SNU-23

- 着手日時: 2026-12-21
- 対象issue: なし（#775 の差分を読むだけ。コメントしない）
- ブランチ: work/1221-snu-vs
- 着手時HEAD: fced9ef5d5

## 指示

【Claude作成】Claude Code 向け指示：SRV の未マージの差分（work/1221-srv、#775）のうち最強戦の分を読み、入れてよいかを調べる（調査だけ）
Chat-Ref: CHAT-1221-SNU-23
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1221-SNU-22 とは別のセッションに貼る。並行してよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snu-vs の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snu-vs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
SRV の系列から、未マージの work/1221-srv（CHAT-1221-SRV-76・77、#775 の誕生日のケーキと放送対局の輪）のうち最強戦の受け持ちのファイルについて、「入れてよいか」を返してほしいと伝言があった。チャット側は mj を読めないので、Code に差分を読ませ、最強戦の今の作りや決定と食い違わないかを調べる。work/1221-srv にはコミットしない。#775・#754 にもコメントしない。変わるのはこの指示のログ（docs/logs）だけ。
決定（2026-12-21、平野さん）

* （この指示についての平野さんの決定は無い）

前提（チャット側。平野さんの決定ではない）

* SRV の伝言の要点（CHAT-1221-SRV-77 のログの「受け持ちの外のファイルの差分の要点」の最強戦の項。中身は実物で確かめる）:
   * `scripts/generate_saikyo_pages.py`: 行の写真と頭の1字の丸に `data-slug`、ペアの写真に `data-name`（slug のある人だけ）。対戦成績のデータ（`build_vs_data`）の選手の行に7列目として slug（個別ページの無い人は空）。ランキングの `tr` に `data-slug`
   * `assets/saikyo.js`: 読めない写真を頭の1字に替えるときに `data-slug`・`data-name` を引き継ぐ。vs の選手のカードと個人成績の写真にも slug を付ける
   * 生成物: saikyo/ の 236 ファイル（属性と vs のデータの列が増えただけ、と SRV の報告にある）
   * 平野さんの決定（SRV の伝言から。docs/decisions で確かめる）: 印は丸い写真だけ・在籍の連盟プロだけ
* チャット側が気にしている点（案。ほかに見つけたら足す）:
   * `build_vs_data` の列を足したことで、そのデータを添字で読んでいる所（saikyo.js のほか、質問欄・AIコンシェルジュの Worker や saikyo/ のほかの生成・テスト）が漏れていないか
   * #754 の案1（CHAT-1219-SNU-19）で `build_player_html()` の srcset に足した原寸の 3x が、差分で消えたり壊れたりしていないか
   * 写真が読めないときの頭の1字への差し替え（SRV-70 の `.is-initial`）と、印の付け方が食い違わないか
   * docs/decisions/saikyo.md の決定（対局のページにヒーローを置かない等）と食い違う見た目の変化が無いか
* CHAT-1221-SNU-22（docs/decisions/saikyo.md・docs/notes/sns-book.md の追記）が並行して動く。この指示はそれらを変えない

手順

1. `git fetch` で origin/work/1221-srv を取り、`git diff origin/cloudflare...origin/work/1221-srv` のうち `scripts/generate_saikyo_pages.py`・`assets/saikyo.js`・最強戦に関わるテストを全部読む。work/1221-srv の最新のログの状態が「判断待ち」でなければ止まる
2. 上の「気にしている点」を1つずつ確かめる。`build_vs_data` の出力を読む所は、リポジトリ全体を grep して一覧にする（ファイル・関数・行番号）。saikyo/ の生成物の差分は、属性と vs のデータの列のほかに変わったものが無いかを数で確かめる（変わったファイルの数・種類。ほかの変化があれば例を3つまで引用）
3. 結果をログに書く。最後に「最強戦の分は入れてよいか」を、入れてよい／直してほしい点ありのどちらかで書き、直してほしい点は、ファイル・行と直し方の案で書く（SRV への返事にそのまま使える形）

止まる条件

* 貼る時機・着手前の確認で食い違いがある、origin/work/1221-srv がリモートに無い
* work/1221-srv の最新のログの状態が「判断待ち」でない（マージ済み・作業中）
* 調べるだけで済まず、コードや生成物を直さないと答えられない（直さずに報告する）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNU-23.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97b7eca0）: https://github.com/retroeater/mj-logs/tree/main/guide/97b7eca0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/619e9013.md

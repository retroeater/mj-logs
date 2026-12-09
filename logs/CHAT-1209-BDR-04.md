# CHAT-1209-BDR-04

- 着手日時: 2026-12-09
- 対象issue: #735
- ブランチ: work/1209-bdr
- 着手時HEAD: 2788820a0e

## 指示

【Claude作成】Claude Code 向け指示：鳳凰戦の半期のリーグで、各節の終了時点の選手ごとの昇級・降級の確率を出し、1ファイル抜きで当たり具合を測る（#735、調べだけ）
Chat-Ref: CHAT-1209-BDR-04
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（変わるのは docs/logs と docs/decisions だけ）
貼る時機: CHAT-1209-BDR-03 のマージの後（2026-12-09 にチャット側が REST で、work/1209-bdr が cloudflare より先に進んでいない〈ahead 0〉ことを確かめた）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-bdr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1209-bdr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。リモートに BDR-03 の work/1209-bdr が残っていれば、それを使い、`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1209-BDR-03（判断待ち）の続き。BDR-03 で、最終ボーダーは期の始めに人数比でほぼ決まり、節が進んでも予測が数点しか良くならないと分かった。毎節動く「各選手の昇級・降級の見込み」を、第1〜4節の各節の終了時点で確率として出し、過去のデータで当たり具合を測る。サイトには何も出さない。

### 決定（2026-12-09、平野さん）
- 次の段は「選手ごとの見込み」に広げる: 第k節の時点の各選手の点と予測ボーダーの差、残りの節数から、昇級・降級の確率を出し、過去のデータで1ファイルずつ抜いて当たり具合を確かめる（BDR-03 の判断待ちへの答え）
- 最終的にしたいのは、全5節の対局で1節が終わるごとに、その時点のスコア・人数・ボーダーを基に予測すること（BDR-03 の決定のまま）

### 前提（チャット側。平野さんの決定ではない）
- 対象は半期のリーグ（B1〜E3、405 行、すべて全5節）。A1・A2 は対象にしない。ボーダーの定義・途中抜けの扱いは docs/decisions/houou.md の BDR-02・BDR-03 の節のとおり。結果（昇級したか・降級したか）は result のまま（途中抜けで降級した選手も「降級した」に数える）
- 比べるモデル（チャット側の案。2通りと基準に限る）。昇級・降級は別々、第k節（k=1〜4）ごとに作る:
  - 基準「枠の割合」: 全員に 昇級人数÷人数（降級は 降級人数÷人数）を答える
  - Q0「順位の実績」: 第k節の時点の順位と枠の差（昇級なら「順位 − 昇級人数」、降級なら「（人数 − 順位 + 1）− 降級人数」。0以下が圏内）ごとに、残りのファイルで実際に昇級（降級）した割合を答える。差の値に過去の行が5人未満なら、隣の差とまとめる（まとめ方をログに書く）
  - Q1「正規分布の近似」: 昇級の確率 = Φ( (その時点の累計 − 予測した最終ボーダー) ÷ √(σ² × 残りの節数 + τ_k²) )。降級は Φ( (予測した最終ボーダー − その時点の累計) ÷ 同じ分母 )。予測した最終ボーダーは BDR-03 の P2（第k節の係数）、σ は1節あたりの点の標準偏差（残りのファイルの半期の全選手の節ごとの増分から取る）、τ_k は P2 の外れの標準偏差（残りのファイルで取る）。残りの節の点の平均は0とする（増分の平均が0から大きく離れていれば、値をログに書く）
- すべて1ファイル抜き（抜いたファイルの選手を、残り60ファイルで作ったモデル・σ・τ・割合で当てる）
- 当たり具合の測り方: Brier スコア（確率と実際〈1か0〉の差の2乗の平均。小さいほど良い）と対数損失（確率は 0.001〜0.999 に丸める）。あわせて、確率を10%刻みの10区分に分けた区分ごとの「件数・確率の平均・実際の割合」（較正の表）
- 例として、いちばん新しい半期のファイル（43-1）の B1 の第3節の時点の表を出す（選手名・その時点の累計・順位・Q1 の昇級・降級の確率・Q0 の昇級・降級の確率・最終の result。選手名と成績は公開済みのデータなので出してよい）
- 分析のスクリプトはリポジトリに入れず、全文をログの `## 経過` に載せる。グラフはチャット側がログの表から描く

## 手順
1. CHAT-1209-BDR-03 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1209-BDR-04` を足す（このログと同じ docs/logs のみの push で入れる）。#735 の state が open で、他のセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。BDR-03 のスクリプト（そのログの `## 経過`）で P0・P2 の第1節の外れの平均（昇級 13.2・13.1）を再現できることを確かめ、できなければ止まる
2. 基準・Q0・Q1 を第1〜4節×昇級／降級ごとに1ファイル抜きで当て、ログの `## 経過` に次の表を載せる: (a) モデル×節×昇級／降級ごとの件数・Brier スコア・対数損失、(b) Q0 と Q1 の較正の表（第1節と第4節、昇級・降級）、(c) 1ファイル抜きの各回で使った σ・τ_k の範囲（最小・最大）と増分の平均、(d) 確率が95%以上（または5%以下）だった選手のうち結果が逆になった件数と、その全件の行（ファイル・リーグ・選手名・節・累計・確率・result）
3. 43-1 B1 の第3節の時点の例の表を載せる。そのうえで #735 に、決定（上の「決定」節）と (a) の表を、ログの `## 経過` から引用したコメントを書く（本文・状態・ラベルは変えない）

## 止まる条件
- #735 が closed、または他のセッションの着手中のコメントがある
- 手順1で BDR-03 の数を再現できない
- 確率を出すのに JSON に無いデータ（元のスプレッドシートなど）が要ると分かった（作らずに、何が足りないかを報告して止まる）
- docs/logs と docs/decisions の外のファイルを変える必要が出た

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-BDR-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 同じ Chat-Ref のコミット: `git log --all --grep "CHAT-1209-BDR-04"` は0件
- 作業ブランチ: origin/work/1209-bdr・ローカルともに origin/cloudflare の祖先なので `git merge --ff-only origin/cloudflare` で進めた（2788820a0e）
- 0章（指示欄の末尾）: 指示欄の最後の行は指示文の最後の行と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り（欠けなし）
- 続きの指示の本数: BDR-02 → BDR-03 → BDR-04 で3本目（BDR-01 は欠番。4本目以降ではない）

## 報告

- 状態: 対応中
- ブランチ: work/1209-bdr
- ログ: https://github.com/retroeater/mj/blob/work/1209-bdr/docs/logs/CHAT-1209-BDR-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-bdr
- 確認用URL: なし
- マージ: 未
- issue: #735
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2788820a）: https://github.com/retroeater/mj-logs/tree/main/guide/2788820a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md

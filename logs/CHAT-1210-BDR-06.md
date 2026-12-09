# CHAT-1210-BDR-06

- 着手日時: 2026-12-10
- 対象issue: #735・#376
- ブランチ: work/1210-bdr
- 着手時HEAD: 61ce39a370

## 指示

【Claude作成】Claude Code 向け指示：鳳凰戦の A1・A2（通年）にもシミュレーション（Q2）を当てて確かめ、Q2 を採るモデルとして記録して #735 を閉じる（調べと記録） Chat-Ref: CHAT-1210-BDR-06 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい（変わるのは docs/logs と docs/decisions だけ） 貼る時機: CHAT-1210-BDR-05 のマージの後（2026-12-10 にチャット側が REST で、work/1210-bdr が cloudflare より先に進んでいない〈ahead 0〉ことを確かめた） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-bdr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1210-bdr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。リモートに BDR-05 の work/1210-bdr が残っていれば、それを使い、`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1210-BDR-05（判断待ち）の続きで、#735 の試しの最後の段。半期のリーグで最も良かったシミュレーション（Q2）を、節数のまちまちな通年のリーグ（A1・A2）にも当てて確かめ、Q2 を採るモデルとして記録し、#735 を閉じる。サイトへの組み込みは #376 で別に進めるので、この指示ではサイトに何も足さない。
決定（2026-12-10、平野さん）

* A1・A2 にも Q2 を当てて確かめてから、#735 の試しを終える（BDR-05 の判断待ちへの答え）
* 選手ごとの昇級・降級の確率を、ウェブサイトに組み込んで出せるようにしたい（組み込みの形は #376 で詰める）

前提（チャット側。平野さんの決定ではない）

* Q2 の形・1ファイル抜き・当たり具合の測り方は、CHAT-1210-BDR-05 のログの `## 経過`「計算の決めごと」のとおり。乱数の種は 20261210、N = 10000
* 対象は A1・A2 の行（ファイル `<期>-0`、各 20 期分）。昇級の側は、A1 は result が「決定戦」の選手を「昇級」と同じに扱い（BDR-02 の前提のとおり）、枠は `up.count`。枠が0・null の側は確率を出さない
* 1ファイル抜きは A1・A2 のファイル（`<期>-0`）ごと。σ は2通りを並べる: (i) 残りの `<期>-0` の A1・A2 の増分から取った σ（通年用）、(ii) BDR-05 と同じ半期の増分から取った σ。モデルの種類はこの2通りだけ
* 節数が期によって違う（8〜13）ので、節ごとではなく「残り節数」（1・2・3・4・5〜）ごとにまとめて出す
* 基準（枠の割合）も同じまとめ方で出す
* 分析のスクリプトはリポジトリに入れず、全文をログの `## 経過` に載せる

手順

1. CHAT-1210-BDR-05 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1210-BDR-06` を足す（docs/logs のみの push で入れる）。CHAT-1209-BDR-03・CHAT-1209-BDR-04 のログの状態は変えない（続き先が完了になれば自動で片付く）。#735 の state が open で、他のセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。BDR-05 のスクリプトで、半期の Q2 の第1節の Brier スコア（昇級 0.1459・降級 0.1293）を再現できることを確かめ、できなければ止まる
2. A1・A2 で、基準・Q2(i)・Q2(ii) を1ファイル抜きで当て、ログの `## 経過` に次の表を載せる: (a) リーグ×残り節数×昇級／降級ごとの件数・Brier スコア・対数損失、(b) Q2(i)・Q2(ii) の較正の表（残り節数をすべてまとめたもの、昇級・降級）、(c) 確率が95%以上（または5%以下）で結果が逆になった件数と全件の行、(d) σ(i)・σ(ii) の範囲（最小・最大）。あわせて、いちばん新しい A1 の期の、残り3節の時点の例の表（選手名・その時点の累計・順位・Q2(i)・Q2(ii) の昇級・降級の確率・最終の result、確率の合計の行）を載せる
3. docs/decisions/houou.md に、#735 の結論の節を足す: 上の「決定」節、採るモデルは Q2（半期は BDR-05 の結果、通年は手順2の結果で σ の取り方 (i)・(ii) のどちらがよかったか）、モデルの中身（第k節の時点の全選手の累計に、残りの節の点を1節ごとに平均0・標準偏差 σ の正規分布で足し、順位で昇級・降級を決める試行を N 回くり返した割合）、σ の値、試したが採らなかったモデル（M0〜M2・P0〜P2・Q0・Q1）とその理由を各1行。そのうえで #735 に、結論とログの `## 経過` の (a) の表を引用したコメントを書き、#735 を閉じる。#376 に、#735 の結論の節（docs/decisions/houou.md）を指すコメントを書く（#376 の本文・状態・ラベルは変えない）

止まる条件

* #735 が closed、または他のセッションの着手中のコメントがある
* 手順1で BDR-05 の数を再現できない
* A1・A2 の `cum` から節ごとの累計を取れない行がある（件数と行を書いて止まる）
* 確率を出すのに JSON に無いデータ（元のスプレッドシートなど）が要ると分かった（作らずに、何が足りないかを報告して止まる）
* docs/logs と docs/decisions の外のファイルを変える必要が出た

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-BDR-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 同じ Chat-Ref のコミット: `git log --all --grep "CHAT-1210-BDR-06"` は0件
- 作業ブランチ: origin/work/1210-bdr・ローカルともに origin/cloudflare の祖先なので `git merge --ff-only origin/cloudflare` で進めた（61ce39a370）
- 0章（指示欄の末尾）: 指示欄の最後の行は指示文の最後の行と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り（欠けなし）
- 続きの指示の本数: BDR-02 → 03 → 04 → 05 → 06 で5本目（BDR-01 は欠番）。指示文の「前提」にこの知らせへの回答が無いので、`## 報告` の「判断が必要なこと」に書く

## 報告

- 状態: 対応中
- ブランチ: work/1210-bdr
- ログ: https://github.com/retroeater/mj/blob/work/1210-bdr/docs/logs/CHAT-1210-BDR-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1210-bdr
- 確認用URL: なし
- マージ: 未
- issue: #735・#376
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 61ce39a3）: https://github.com/retroeater/mj-logs/tree/main/guide/61ce39a3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/61ce39a3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/61ce39a3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/61ce39a3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/61ce39a3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/61ce39a3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/61ce39a3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b324a3a6.md

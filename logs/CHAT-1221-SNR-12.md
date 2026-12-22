# CHAT-1221-SNR-12

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1221-snr-agg
- 着手時HEAD: d0c8ed8535

## 指示

【Claude作成】Claude Code 向け指示：【5】X数値の値を、作業ブランチだけに足した集計で1回出す（上位の表・区分ごとの数字。X API は呼ばない。コードはマージしない。CHAT-1221-SNR-10 の続き）

Chat-Ref: CHAT-1221-SNR-12

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（集計のコードは作業ブランチだけに置き、cloudflare に入れない）

貼る時機: いつでも（CHAT-1221-SNR-10 の判断待ちの後。CHAT-1221-SNR-11 とは別のセッションで並行してよい。SNR-10 と同じセッションでよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-agg の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-snr-agg を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手「SNS」ページ（#792）で、どのランキング・区分を載せるかを決めるための数字を出す。【5】X数値（CHAT-1221-SNR-10 の 2026-12-21 の取り直しの値）を、作業ブランチだけに足した一回きりの集計で読む。

### 決定（2026-12-21、平野さん）
- 区分ごとの数字（性別・入会期・所属）は、作業ブランチだけで dry-run に名前を出さない集計を足す形で出す（CHAT-1221-SNR-11 の「決定」に書いたもの。SNR-09 のログの経過「読む手段の案」の (a)）
- プロの登録名・SNS のアカウントは公開情報なので、ログに書いてよい（docs/decisions/sns.md の CHAT-1221-SNR-05 の節）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: SNR-10 の判断待ち（上位20人の表などをどの方法で読むか）にも、区分ごとの数字と同じ (a) の方法を使う（平野さんが区分ごとの数字で選んだ方法を、同じ【5】の読み取りに当てた）。X API は呼ばない（理由: 費用。値は【5】に書かれている）。集計のコードはマージしない（理由: どのランキングを載せるかが決まる前なので、ページの生成の形に合わせて後で作る）
- チャット側の判断: 上位の表（名前・X の ID・値）と、区分ごとの数字（名前を出さない）は、別の表に分け、1つの表で名前と性別・入会期・所属を結びつけない
- 区分の値は生成済みの `pro/index.html` の各行の `data-place`・`data-joined`・`data-gender` から名前で【5】の行と突き合わせられる（SNR-09 のログの経過「手順1: 区分の値の読み方」）。集計の中で `pro/index.html` を読むか、`scripts/generate_pro_pages.py` と同じ読み方でシートから読むかは Code が既存の形に合わせて決める
- 【5】は SNR-10 で 28列の新しい見出しになったはず（SNR-10 の「未確認の項目」）。表示名（`name`）の列に値があるか、文の項目が改行を含んでも1行に収まっているかも、この集計で確かめられる
- 実行の出力（run のログ・Summary）は private のリポジトリの Actions に残る。ログ（公開の mj-logs に写る）には、下の手順で決めたものだけを写す

## 手順
1. SNR-10 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1221-SNR-12` を足す。#792 の state を REST で引く。cloudflare の `scripts/fetch_x_metrics.py` の `HEADER` と、SNR-10 で足した列を確かめる
2. 作業ブランチで、mode `metrics`・`dry_run` 真のときだけ動く一回きりの集計を足し（X API を呼ばない道筋のまま）、`update-sns-book.yml` を mode `metrics`・`dry_run` 真で1回実行する。集計の中身:
   - (A) 【5】の形: 見出しの列の数と名前、行の数、表示名の列に値のある人数、文の項目で改行を含む値の人数と、そのうち1つのセルに収まっていない行の数
   - (B) 数の項目（フォロワー数・フォロー数・投稿数・リストに入っている数・いいねした数・メディアの数）と派生（継続日数・1日あたりの投稿数・メディアの割合・リストに入っている数 ÷ フォロワー数）ごとに: 上位20人（名前・X の ID・値）の表、0 の人数、中央値、最大値、フォロワー数の上位50位との重なりの人数
   - (C) 開設が新しい順の上位20人（名前・X の ID・開設日）
   - (D) 印の項目（`verified`・`verified_type`・`is_identity_verified`）の値ごとの人数。文の項目（自己紹介・URL など）は値のある人数と、自己紹介に「連盟」を含む人数（文そのものは出さない）
   - (E) 区分ごとの数字（名前を出さない）: 性別・入会期・所属の値ごとに、取得済みの人数、フォロワー数の上位5人の値、中央値、全体の上位50位に入る人数。入会期は、取得済みが5人未満の期の数も。全体の上位50位に1人も入らない区分の値の数
   - (F) 非公開の4人の名前と X の ID（SNR-10 で書けなかったもの）
3. run の出力から、(A)〜(F) をログの `## 経過` に表で写す（(E) には名前を書かない）。平野さんに伺うことを「判断が必要なこと」に書く（どのランキングに数が足りないか、区分ごとのランキングで上位が全体と変わるか、を材料として添える）。#792 に、ログの `## 経過` の集計の節を指してコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- #792 が閉じている、または他のセッションの着手中のコメントがある
- cloudflare の `scripts/fetch_x_metrics.py` が SNR-10 の報告（マージ 1100c794ff）と食い違う
- 【5】X数値が読めない、または行の数が 857 から ±5 を超えて違う
- 集計の実行が X API を呼ぶ道筋に入る（呼ぶ前に止まる）。dry-run の実行で SNS ブックに書き込みが起きる
- 集計のコードを cloudflare に入れる必要が出た（入れずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ログと決定だけを入れ、集計のコードは入れない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 1. 着手前の確認

- Chat-Ref の重複: `git log --all --grep=CHAT-1221-SNR-12` は0件、`docs/logs/CHAT-1221-SNR-12.md` も履歴に無い（この指示は今まで着手されていない。CHAT-1222-SNR-15・16 の指示文は「work/1221-snr-agg はマージしない集計」と書いていたが、そのブランチはリモートに無かった）
- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 作業ブランチ: `work/1221-snr-agg` はローカルにもリモートにも無かったので `git checkout -b work/1221-snr-agg origin/cloudflare`（d0c8ed8535）
- #792: open。他のセッションの着手中のコメントは無い（最後の着手中は CHAT-1221-SNR-13 のもので、同じセッション。その後に SNR-13〜17 の終わりのコメントがある）
- 続きの指示の本数: CHAT-1221-SNR-08（続きではない）→ SNR-10 → SNR-12 の3本目
- SNR-10 のログの `## 報告` の状態に ` / 続き: CHAT-1221-SNR-12` を足した（「指示」欄が変わっていないことを確かめた）

### 2. 前提の確かめ（ここで止めた）

- 止まる条件「cloudflare の `scripts/fetch_x_metrics.py` が SNR-10 の報告（マージ 1100c794ff）と食い違う」に当たる: 1100c794ff の後に、このファイルは8コミット変わった（CHAT-1221-SNR-13〜CHAT-1222-SNR-16。a1007d22d1・90906f1f0f・bb769621f3・e95f8d34a1・551a6c6336・471a8e10db・0e92c4d02a・388155a7ac。253行の追加・5行の削除）。足されたのは【6】X数値の履歴・「ランキングに載せない」の印・`--sync`・消す人の上限・取得日の確かめ
  - 【5】の見出し（`HEADER`。名前・X・X数値ID・状態・取得日と7つの値・前回の8列・文と印の項目）は 1100c794ff と同じ。【5】の値は SNR-10 の 2026-12-21 の取り直しのまま（その後の書く実行は SNR-13 の sync だけで、【5】から消した行は0行。CHAT-1222-SNR-16 の dry-run でも【5】の対象 857人・値のある行 853人）
- 指示文とガイド文の食い違い（ルールの側を優先して止めた）: 手順3は (B)・(C) の上位20人の表（名前・X の ID・値）と (E) の区分ごとの値をログの `## 経過` に写すとしているが、ログは公開の mj-logs に写る。この指示文の後にできた `docs/notes/sns-book.md`「X の数値」の「履歴」（CHAT-1221-SNR-13）は、取った値を「そのまま公開しない（Restricted uses「Redistribution of X content」）。リポジトリには置かない」とし、docs/decisions/sns.md の CHAT-1222-SNR-16 の節も「X の規約が取った値を公開のリポジトリに出さないよう求めている」としている。値を写すとこの扱いと食い違う
  - (F) 非公開の4人の名前と X の ID は、プロの登録名と SNS のアカウントは公開情報（CHAT-1221-SNR-05 の節）なので食い違わないが、指示全体を止めたので出していない
- 集計のコードは書いていない。ワークフローは起動していない（X API を呼んでいない・シートに書いていない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1222-SNR-18
- ブランチ: work/1221-snr-agg
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SNR-12.md
- 比較URL: https://github.com/retroeater/mj/compare/d0c8ed8535...work/1221-snr-agg
- 確認用URL: なし（ページ・コードは変えていない）
- マージ: ログと決定のみ
- issue: #792
- 判断が必要なこと:
  - 止まる条件に当たった: `scripts/fetch_x_metrics.py` は SNR-10 のマージ 1100c794ff の後に SNR-13〜16 で変わっている（【6】・印・sync など。【5】の見出しと値は SNR-10 のまま）。この変化を踏まえて集計を進めてよいか
  - 集計の値（上位20人の名前・X の ID・値、区分ごとの数字）を公開の mj-logs に写すのは、`docs/notes/sns-book.md` と CHAT-1222-SNR-16 の決定の「取った値を公開のリポジトリに出さない」と食い違う。進めるなら、値の写し先をどうするか（例: private の Actions の実行の出力だけに残し、ログには数の大小が分かる要約〈数が足りるかどうか・区分の上位が全体と変わるか〉と実行の番号だけを書く）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1546f8d2）: https://github.com/retroeater/mj-logs/tree/main/guide/1546f8d2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fd0c618f.md

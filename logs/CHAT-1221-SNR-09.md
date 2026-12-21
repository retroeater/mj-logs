# CHAT-1221-SNR-09

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-survey
- 着手時HEAD: 36bbe5330f

## 指示

【Claude作成】Claude Code 向け指示：X の数値を性別・入会期・所属で分けたときの数字を出し、X の規約で数値の履歴を持てるかを調べる（調査だけ。X API は呼ばない）

Chat-Ref: CHAT-1221-SNR-09

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも（CHAT-1221-SNR-08 とは別のセッションで並行してよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-survey の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-snr-survey を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手「SNS」ページ（#792）で、区分ごとのランキングと、長い期間の増加のランキングを載せるかを決める材料を出す。コード・ワークフロー・生成物は変えない。

### 決定（2026-12-21、平野さん）
- 区分ごとのランキング（性別ごと・入会期ごと・本部と支部ごと）は、載せる方向で、実際の数字を見てから決める
- 3か月・1年の増加のランキングを載せる。そのために数値の履歴を持つ方向で検討する（2026-12-19 の「前回の値だけを持つ」〈docs/decisions/sns.md の CHAT-1219-SNR-02 の節〉の見直しの候補。この指示では置き換えない）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: X API は呼ばない（理由: 費用。数字は今ある【5】X数値〈2026-12-21 の取得〉で足りる）。区分ごとの数字は、氏名と結びつく属性の一覧にならないよう、名前を出さずに数だけで書く
- 区分の値（所属・入会期・性別）は、`scripts/generate_pro_pages.py` の絞り込み（`FACETS`、118行目。所属・入会期・性別があり、支部・入会期は名簿から読む〈8行目・76行目のコメント〉）と同じ読み方で取れる見込み（要確認）
- X の規約の既存の調べは CHAT-1219-SNR-01 のログの経過の「(d) 規約」と、docs/decisions/sns.md の CHAT-1219-SNR-02 の節の「X の履歴」の行にある

## 手順
1. 確かめ
   - #792 の state を REST で引く。【5】X数値を読み、取得日・状態ごとの件数（名前は不要）をログに書く。CHAT-1221-SNR-08 が先に取り直していたら、どちらの日の値を使ったかを書く
   - 区分の値の読み方を `scripts/generate_pro_pages.py` の実物で確かめる。読めない区分はその区分だけ外して進める
2. 区分ごとの数字（性別・入会期・所属〈本部と支部〉）
   - 区分の値ごとに表で書く: X が取得済みの人数、フォロワー数の上位5人の値（名前は書かない）、中央値、全体のフォロワー数の上位50位に入る人数
   - 入会期は人数が少ない期が多い見込みなので、期ごとの表に加えて、1期あたりの取得済みの人数の分布（5人未満の期の数など）を書く
   - 区分ごとに上位を出すと、全体の上位50位と顔ぶれがどれだけ変わるか（全体の上位50位に1人も入らない区分の値の数）を書く
3. X の規約で数値の履歴を持てるか
   - X の Developer Agreement・Developer Policy（Content compliance・データの保存・削除の義務・Restricted uses の「tracking」「Individual profiling」）を読み、月ごとの数値を13か月分持ち、3か月・1年の増加を出すことが許されるかを、条文の場所と原文（短く）を添えて書く。決まらない点は「条文からは決まらない」と書く
   - 持つ場合の形の案（置き場・持つ期間・消えた・非公開になったアカウントの過去の値の扱い）を2〜3案、得・損を添えて書く。推奨を1つ
   - 平野さんに伺うことを「判断が必要なこと」に書く。#792 に、ログの `## 経過` の2と3の節を指してコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- #792 が閉じている、または他のセッションの着手中のコメントがある
- 【5】X数値が読めない（シートが無い・見出しが違う）
- X の文書が取得できない（3だけ外して2を進め、取得できなかったページと理由を報告に書く）
- コード・ワークフロー・生成物を変える必要が出た（変えずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-21）

- 同じ Chat-Ref のコミット: なし。`XXX`（SNR）は続きの指示
- 作業ブランチ: work/1221-snr-survey はローカル・リモートとも無く、`git checkout -b work/1221-snr-survey origin/cloudflare`（36bbe5330f）
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。貼られた文の先頭にあった貼り付けのラベル「document:」は指示文の一部でないとみなし、「指示」欄に写していない
- #792: open（REST）。最後のコメントは CHAT-1221-SNR-08 の判断待ち（このセッション、08:30 UTC）。他セッションの着手中コメントなし

### 手順1: 区分の値の読み方（`scripts/generate_pro_pages.py`、cloudflare 36bbe5330f）

- `FACETS`（118〜119行目）に `("place", "所属")`・`("joined", "入会期")`・`("gender", "性別")` がある。8行目のコメント「在籍者（「プロ」の「表示」が Y）・読み・英字の姓名・支部・入会期・誕生日はシート（「プロ」・名簿）から読む」、76行目「英字の姓名・支部・入会期・誕生日は名簿から（#536）」
- 一覧の各行の属性（1634〜1636行目）: `data-place="{pro.office}"`・`data-joined="{pro.joined}"`・`data-gender="{pro.gender}"`。生成済みの `pro/index.html`（cloudflare）で数えると、在籍者 1,097行、所属の値 12（東京 584・関西 99・中部 95・九州 70・北海道 56・東北 38・四国 36・北陸 34・静岡 30・山口 20 ほか）、入会期の値 41、性別 男 872・女 225。`data-sns` に x を持つ行は 857（SNR-08 の dry-run の対象 857人と同じ）
- 3つの区分は、シートを読まずに生成物の属性から名前で【5】の行と突き合わせられる（読めない区分は無い）

### 手順1: 【5】X数値を読めるか

- このセッションには Sheets API の鍵（`sheets-reader`・`LIVE_SHEETS_SA_KEY`）が無い（docs/notes/session-network.md「シートの行番号を取る手順」の「Claude Code の環境には鍵が無いので、行番号はワークフロー…の出力で取る」。環境変数にも Google の認証情報は無い）。gcloud の認証の一覧を見ようとしたコマンドは自動の判定（Unauthorized Access）で止められ、やり直していない
- 【5】の値を出す既存のワークフローは無い: `update-sns-book.yml` の mode `metrics`・dry_run は人数・費用・前回の値のある人数・数値 ID を持つ人数だけを出し、値と名前は出さない（`scripts/fetch_x_metrics.py` の `main()`）。`check-sheets-reader.yml` はタブ名・行数・列数（入力 headers で見出しと「表示」の値ごとの行数）だけ。2026-12-21 の全件の取得（CHAT-1221-SNR-03、run 50698347695）のログも状態ごとの件数だけで、フォロワー数は出ていない
- 【5】の値を読むには、作業ブランチでスクリプトかワークフローを変えて集計を出させる必要がある。止まる条件「【5】X数値が読めない」「コード・ワークフロー・生成物を変える必要が出た（変えずに止まる）」に当たるので、手順2・3に進まずに止めた（「X の文書が取得できない」のときだけが2を進めてよい形で、この場合の部分の進め方は指示文に無い）
- 【5】の取得日・状態ごとの件数は、今わかるもの: 2026-12-21 の初回（CHAT-1221-SNR-03）の取得済み 845・凍結 3・アカウントなし 6・非公開 4（858行）。その後に書く実行は無い（CHAT-1221-SNR-08 は判断待ちで取り直していない。08 の作業ブランチの dry-run で「前回の値のある人: 858人」）
- コード・ワークフロー・シートは変えていない。X API は呼んでいない

### 読む手段の案（判断が必要なことの材料）

- (a) 作業ブランチだけで、`scripts/fetch_x_metrics.py` の dry-run の道筋に、【5】と pro/index.html の属性を名前で突き合わせた集計（区分の値ごとの取得済みの人数・上位5人の値・中央値・全体の上位50位に入る人数。名前は出さない）を出す一回きりの分岐を足し、`update-sns-book.yml` の mode metrics・dry_run 真で1回動かす。マージしない。得: X API を呼ばない・既存のワークフローの権限（SNS ブックの読み取り）のまま。損: コードを変える（この指示の範囲の外）。実行ログは private のリポジトリの Actions に残る
- (b) (a) と同じ集計を、テストを付けて cloudflare にマージする（月次の実行のサマリにも出る）。得: 次の月も同じ数字が出る。損: 区分ごとのランキングを載せるか決まる前に入れる
- (c) 平野さんが【5】をスプレッドシートの画面で並べ替えて上位の値を見る。得: コードを変えない。損: 区分ごとの集計は手作業になり、数が多い（入会期 41）
- 推奨は (a)。手順3（X の規約の調べ）はシートを読まずにできるので、(a) と同じ続きの指示で行うか、先に別に行うかも決めてほしい

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SNR-11
- ブランチ: work/1221-snr-survey
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SNR-09.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-snr-survey
- 確認用URL: なし
- マージ: ログと決定のみ（ログだけ）
- issue: #792（判断待ちのコメント）
- 判断が必要なこと:
  - このセッションからは【5】X数値を読めない（Sheets API の鍵が無く、値を出す既存のワークフローも無い）ので、手順2（区分ごとの数字）・手順3（X の規約）に進まずに止めた。区分（所属・入会期・性別）は生成済みの pro/index.html の属性から読める
  - 【5】の値の読み方: (a) 作業ブランチだけで dry-run に名前を出さない集計を足して1回動かす（マージしない。推奨）／(b) 同じ集計をテスト付きでマージする／(c) 平野さんがシートの画面で見る。案の得・損は経過の「読む手段の案」
  - 手順3（X の規約で履歴を持てるか）は【5】を読まずにできる。(a) と同じ続きの指示で行うか、先に別に行うか
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b221798f）: https://github.com/retroeater/mj-logs/tree/main/guide/b221798f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/559e40eb.md

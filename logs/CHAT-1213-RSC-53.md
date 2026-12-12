# CHAT-1213-RSC-53

- 着手日時: 2026-12-13
- 対象issue: #388
- ブランチ: work/1213-rsc（調べのコードと実行。マージしない）・work/1213-rsc-log（ログと決定）
- 着手時HEAD: 86313b26b1（work/1213-rsc に origin/cloudflare を取り込んだもの）

## 指示

【Claude作成】Claude Code 向け指示：Wikipedia に本人の記事が無い在籍の連盟プロ全員（試しの30人を除く約910人）を、Claude API の Web 検索で出演映画を調べる（一度きり、シートは読むだけ、合計の上限 $25） Chat-Ref: CHAT-1213-RSC-53 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示〉（このログと決定の記録だけを work/1213-rsc-log から入れる。work/1213-rsc のコードはマージしない） 作業ブランチ: クラウドセッションで実行する。未マージの work/1213-rsc を続けて使う（種別 M・N のコードがあるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。ログと決定は work/1213-rsc-log を使い、マージ済みなら origin/cloudflare から作り直す（`checkout -B` は使わない） 作業ブランチの片付け: work/1213-rsc-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1213-rsc はマージせず、削除もしない（終わったら平野さんが画面で消す） 貼る時機: いつでも（2026-12-17 9:00 JST までに終える。11月分のクレジットがそこで失効する） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-rsc と work/1213-rsc-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-RSC-52 の試し（30人、当たりは平野良栄の1人だけ、1人 $0.0214）を見て、Wikipedia に記事の無い在籍のプロの残り全員を同じ調べ方で回すことにした。返った作品をこのログに表で書き、平野さんとチャット側が絞って「映画」シートに足す。
決定（2026-12-13、平野さん）

* Wikipedia に記事の無い在籍のプロ（940人）の全員を、種別 N（CHAT-1213-RSC-51・52）で回す。試しの当たりは無作為の29人で0人だったが、12/17 に失効する11月分のクレジットで払えるので回す（01:30 ごろ、チャット側の推奨のとおり）
* 合計の上限は $25（見込み $0.0214 × 940 ≒ $20.1）

前提（チャット側。平野さんの決定ではない）

* RSC-52 で調べた30人（種 20261213 の29人と平野良栄）は調べ直さない。残りの約910人を回す（人数はログに書く）。RSC-52 の30人の結果は、この表に「RSC-52 の結果」として平野良栄の1行だけを足す
* research_candidates.py の1回の上限 `MAX_COST_LIMIT` は $5（CHAT-1213-RSC-51 のログ）。値は変えず、1回 $5 までに収まる人数（200人前後）ずつ、何回かに分けて回す。合計が $25 に届いたら、そこで止める
* 種別 N の時間の上限は60分（RSC-51 で H と同じにした）。1回の人数は、時間にも収まるように決める（RSC-52 の30人の run の所要時間から当たりを付ける）。Code の待機の上限15分（CLAUDE.md）を超える run は、終わりを待つ形を CLAUDE.md のとおりにする
* 作品が1件も返らなかった人の名前はログに書かない（RSC-52 では選んだ30人の名前が `## 経過` に載った。在籍の人ごとの「記事が無い」「出演作が無い」はログに書かない）。表に出るのは作品が返った人だけ
* 利用の上限: ワークスペース ryoei-pro-oneoff の上限は $120（2026-12-13 01:02 の平野さんのスクリーンショットで使用済み $63.58。その後 RSC-52 で $0.65）

手順

1. 前提を確かめる（調べ済みの30人の除き方、1回あたりの人数）。1回目を回して、所要時間と実額を見てから、残りの回の人数を決める
2. 残りの全員を回し、このログの `## 経過` に書く:
   * 回ごとの run の番号・人数・実額・所要時間、合計の人数・実額・1人あたり
   * 作品が1件以上返った人の数と割合、返った作品の数、「同名の可能性」の印の付いた作品の数
   * 表（返った作品を全件。登録名の五十音順〈「プロ」シートのソートキー〉、人の中は公開年の新しい順）: `登録名｜作品の題｜公開年｜出演の形｜同名の可能性｜出典 URL`
   * 分岐: 利用の上限・クレジット不足のエラーが返った → その応答の本文と、そこまでの結果を書いて止まる（ほかのキーは試さない）。一時的な失敗の回は1回だけ回し直してよい
3. work/1213-rsc-log でこのログを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-13（CHAT-1213-RSC-53、…、#388）」の節で書き、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。#388 に、回した人数・当たりの人数・作品の数・実額だけをコメントする（本文・状態・ラベルは変えない）

止まる条件

* 合計の実額が $25 に届いた（そこまでの結果をログに書いて止まる。手順3は進めてよい）
* 手順2の分岐で止まるとき
* どのシートにも書く処理が動いた
* work/1213-rsc-log の差分が、このログ・docs/decisions/pros.md の外に出る
* docs/decisions の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1213-rsc-log だけ。work/1213-rsc はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-RSC-53.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章ゲート: 指示文の最後の行（「この行が指示文の最後の行です。」）まで貼られていることを確かめた
- 同じ Chat-Ref のコミット: なし。`RSC` は RSC-51・52 の続き
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の行がある（`##` の見出しではなく本文の行で貼られていた）
- #388: open
- work/1213-rsc: リモートに a28078633c で残っていた。origin/cloudflare を取り込み（86313b26b1）、CHAT-1213-RSC-52 のログの add/add の衝突は cloudflare 側（`--theirs`。cloudflare 側が work/1213-rsc 側を含む最終版）で解いた。解いた後のログは origin/cloudflare と差なし
- work/1213-rsc-log: origin/cloudflare にマージ済み（0a086389f8）。手順3で origin/cloudflare へ早送りしてから使う

### 前提の確かめと、回し方のコード（work/1213-rsc のみ）

- RSC-52 の30人の run（48995713349）は 404 秒（セットアップ・Wikipedia 込み）。1人 11 秒前後。1回 200人で約40分（上限60分の内）、額は $0.0214 × 200 ≒ $4.3（上限 $5 の内）と見込んだ
- ワークフローの concurrency は `research-candidates`・`cancel-in-progress: false` で、同時には走らない（待ちは1つまで）。回は1つずつ順に回す
- 種別 N に、targets の `range:<開始>-<終わり>[:<digest>]` を足した（aacd4f19eb・ca0c5c0ace・f3c9b63e26）:
  - 記事の無い人から、RSC-52 で調べた30人（名前を定数に固定。記事の有無が回の間に変わっても選び直しがずれないため）を除き、「プロ」シートのソートキー順に並べた残りの番号で絞る
  - 残りの並びの digest を出し、targets に digest を書いたときは一致しなければ止まる（回の間で番号がずれないことの確かめ）
  - 作品の返らなかった人の名前は出さない（番号だけ）。作品の表はソートキー順・公開年の新しい順。「同名の可能性」の印の数を出す
- テスト: run_films を差し替えで通す検査などを足し、全体 OK（skipped=1）。新しい検査は直す前のコード（ca0c5c0ace）では落ちる（failures=2・errors=1）ことを確かめた
- 新しい文脈のサブエージェントのレビュー（2往復）:
  - 1回目の要修正: range の読み取りを種別 M の関数に入れていた（ca0c5c0ace で直した。dry-run 48998291171 が「在籍に無い名前」で止まったことでも分かった）
  - 2回目の要修正: (1) 試しの30人を毎回選び直すと、記事の無い人が1人変わるだけで総入れ替えになる → 名前を定数に固定し digest を照合するようにした (2) 上限で止まったときに次の人の名前が出る → 番号にした
  - 任意: 終わりの番号を丸めたときの一言、「1人ごと」の見出しに0件を省く旨 → どちらも入れた
- dry-run 48998771282（f3c9b63e26）: 在籍 1098人・記事のある人 158人・記事の無い人 940人・試しを除いた残り 910人（digest 01785701b5d5）

### 回し方の切り替え（200人 → 70〜90人）

- 1回目を 200人（range:1-200）で起動した（48999200527）が、所要が約40分で CLAUDE.md の待機の上限15分を超えるため、起動から 22 秒で自分で取り消した（HTTP 202、cancelled）。セットアップの途中で、Claude API の要求の前（出力は最後にまとめて出すため run の出力からは確かめられない。額は $0 の見込み）
- 1回の人数を、起動から終わりまでが15分に収まる 70〜90人にした（1人 約8.5 秒 + 起動・Wikipedia 約1分）。額は1回 $2 未満

### 回ごとの結果（途中）

| 回 | run | 範囲 | 人数 | 実額 | 所要 | 作品が返った人 | 作品 |
|---|---|---|---|---|---|---|---|
| 1 | 48999295249 | 1〜70 | 70 | $1.4160 | 10分55秒 | 1 | 1 |
| 2 | 49000435901 | 71〜150 | 80 | $1.5401 | 11分39秒 | 0 | 0 |
| 3 | 49001653493 | 151〜240 | 90 | $1.7762 | 12分38秒 | 1 | 1 |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5aacb9a1）: https://github.com/retroeater/mj-logs/tree/main/guide/5aacb9a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5aacb9a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5aacb9a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5aacb9a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5aacb9a1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5aacb9a1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5aacb9a1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md

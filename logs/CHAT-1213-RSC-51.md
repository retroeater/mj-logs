# CHAT-1213-RSC-51

- 着手日時: 2026-12-13
- 対象issue: #388
- ブランチ: work/1213-rsc（調べのコードと実行。マージしない）・work/1213-rsc-log（ログと決定）
- 着手時HEAD: 42ea2c62a3（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：Wikipedia に本人の記事が無い在籍の連盟プロから30人を選び、Claude API の Web 検索で出演映画を試しに調べる（一度きり、シートは読むだけ、上限 $3） Chat-Ref: CHAT-1213-RSC-51 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示〉（このログと決定の記録だけを work/1213-rsc-log から入れる。work/1213-rsc のコードはマージしない） 作業ブランチ: クラウドセッションで実行する。調べのコードは work/1213-rsc、ログと決定は work/1213-rsc-log を使う。どちらもマージ済み・削除済みなら origin/cloudflare から作り直す。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: work/1213-rsc-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1213-rsc はマージせず、削除もしない（全員の実行の指示で使い続けるか、平野さんが画面で消す） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-rsc と work/1213-rsc-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-RSC-50 で、日本語版 Wikipedia に本人の記事がある158人の出演映画を拾った。記事の無い在籍のプロ（約940人）を Claude API の Web 検索で調べる前に、30人で試して、当たりの数・割合と1人あたりの実額を確かめる。全員を回すかは、この結果を見て平野さんが決める。
決定（2026-12-13、平野さん）

* Wikipedia に記事の無い在籍のプロの出演映画を、Claude API の Web 検索で調べる。まず30人で試し、結果を見て全員を回すかを決める（00:41 ごろ）
* コードは一度きりで使い終える（2026-12-13 の CHAT-1213-RSC-50 の決定と同じ扱い。本番のコード・ワークフローには残さない）
* 範囲は CHAT-1211-RSC-45 の決定のまま（劇場公開の映画と配信オリジナル。テレビ番組と声だけの出演は入れない）
* 平野さんが「映画」シートに CHAT-1213-RSC-50 の結果から42行（萩原聖人の追加14行、ほかの12人の28行）を表示 N で足した（チャット側が 00:40 の書き出しで照合済み。121行）。work/1213-rsc は平野さんが画面で削除した

前提（チャット側。平野さんの決定ではない）

* 費用: 11月分のプロモーションクレジットの残りは $135.62（2026-12-17 9:00 JST に失効）、購入分は $4.81（2026-12-13 00:40 の平野さんのスクリーンショット）。使うキーは ryoei-pro-oneoff（Secret `ANTHROPIC_API_KEY_ONEOFF`、ワークスペースの上限 $80。今月は SNB で $27 以上使った）。この試しの上限は $3 にする（research_candidates.py の `max_cost` の仕組み。要確認）
* 単価の目安: 種別 G（SNS の調べもの）は1人 $0.042（CHAT-1209-SNB-11 のログ、要確認）
* 30人の選び方: 在籍の1,098人（「プロ」の「表示」Y、種別 J・M と同じ読み方）から、Wikipedia に本人の記事がある158人を除き、残りから乱数の種を固定して29人を無作為に選び、平野良栄を足して30人にする。平野良栄は出演作が分かっている（Amazon Prime Video の「Mind Games - The Experiment」、日本題「マインドアスリート 彼らが挑む実験ドキュメンタリー」）ので、拾えるかの確かめに使う
* 記事の有無の見分けは CHAT-1213-RSC-50 の種別 M と同じ（ログの `## 経過`「手順2 コード」）。種別 M のコードは work/1213-rsc（最後のコミット a6e190e506）にあったが、ブランチは削除された。`git fetch origin a6e190e506` で取れればそこから戻し、取れなければ記事の特定の部分だけを作り直す（Wikipedia の API を Actions から引く）。どちらにしたかをログに書く
* 調べ方の案（実物に合わせて変えてよい。変えたらログに書く）:
   * research_candidates.py に一度きりの種別を足し、`gh workflow run research-candidates.yml --ref work/1213-rsc` で Actions から起動する。モデル・`web_search` の使い方は種別 G の既定に合わせる（要確認）。候補タブにも、どのシートにも書かない（結果は実行サマリに出し、ログへ写す）
   * 1人1回の問い合わせで、「<登録名> 麻雀 プロ 出演 映画」の形の検索から、その人（日本プロ麻雀連盟のプロ）が出演した映画・配信作品を、題・公開年・役か出演の形（本人役・声・ナレーションなど）・出典の URL で返させる。同名の別人の作品は返させない（迷うものは「同名の可能性」の印で返させる）
* 未マージの work/ ブランチのうち research_candidates.py・research-candidates.yml を変えているのは work/1115-rsc-autowrite だけの見込み（要確認）

手順

1. 前提の「要確認」を確かめる。食い違ったときの分岐:
   * 単価・モデルの既定が前提と違う → 実物をログに書いて進めてよい（上限の $3 は変えない）
   * `max_cost` のような費用の上限が効く仕組みが無い → 止まる
   * Wikipedia・Claude API が Actions から届かない → 止まる（ほかの手段を試さない）
2. 平野良栄の1人だけで試して（実際に API を引く）、結果と実額をログに書く。マインドアスリート（Mind Games）が拾えなくても止まらず、そのまま30人を回す（拾えなかったことは報告の「判断が必要なこと」に書く）
3. 30人で回し、このログの `## 経過` に次を書く:
   * 記事の無い人の数（1,098 − 158 の見込みとの差）、選んだ30人のうち出演作が1件以上返った人の数と割合、実額の合計と1人あたり、全員（記事の無い人数）を回したときの見込みの費用
   * 表（返った作品を全件）: `登録名｜作品の題｜公開年｜出演の形｜同名の可能性｜出典 URL`。作品が返らなかった人の名前は書かない
4. work/1213-rsc-log を origin/cloudflare から作り直し、このログを写し、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-13（CHAT-1213-RSC-51、…、#388）」の節で書いて cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。#388 には、試しの人数・当たりの数・実額だけをコメントする（本文・状態・ラベルは変えない）

止まる条件

* 手順1の分岐で止まるとき
* 実額が $3 に届いた（その時点までの結果をログに書いて止まる。手順4は進めてよい）
* どのシートにも書く処理が動いた
* work/1213-rsc-log の差分が、このログ・docs/decisions/pros.md の外に出る
* docs/decisions の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 未マージの work/ ブランチ（work/1115-rsc-autowrite を除く）が research_candidates.py・research-candidates.yml の同じ関数・行を変えている（同じファイルの別の箇所ならログに書いて進める）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1213-rsc-log だけ。work/1213-rsc はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-RSC-51.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0章: 「指示」欄の末尾が指示文の最後の行（「不明な点があれば…この行が指示文の最後の行です。」）と一致した。
- 同じ Chat-Ref のコミットは無かった。`RSC` は同じチャットの連番。
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無かった。
- 指示文は見出しの `##` が無い形で貼られていたが、そのまま写した。
- ブランチの状態:
  - work/1213-rsc はリモートに無かった（平野さんが削除済み）。
  - work/1213-rsc-log はマージ済み。

### 作業ブランチの用意と種別 M のコード
- このコンテナのローカルに work/1213-rsc が残っていた（af3819d4c5）。種別 M のコードを含み、指示の a6e190e506 より1つ新しい（RSC-50 のログに表を足したコミット。コードは同じ）。
  - 指示の a6e190e506 は、RSC-50 のログを書いた時点の最後のコミット。表を足すコミットはその後に入った。
  - `git fetch origin a6e190e506` は使わずに、このローカルのブランチを使った。
- そのブランチに origin/cloudflare を取り込んだ（24d3e259b5）。
  - docs/logs/CHAT-1213-RSC-50.md が add/add で衝突した。cloudflare 側（work/1213-rsc-log で仕上げた最終の版）を採って解いた。work/1213-rsc 側の版は、その途中の版。
  - 取り込んだ後の cloudflare との差は、research_candidates.py・research-candidates.yml・test_research_candidates.py の3ファイルだけ。
- 未マージの work/ で research_candidates.py・research-candidates.yml を変えているのは origin/work/1115-rsc-autowrite だけ（RSC-50 で確かめたまま。新しいブランチは無い）。

### 手順1 前提の確かめ
- 費用の上限の仕組み: research_candidates.py の `Budget`（`--max-cost`、上限は `MAX_COST_LIMIT` = $5）がある。
  - 要求の前に「ここまでの実額 ＋ 次の要求の最大の見込み」が上限を超えるなら、呼ばずに `StopCalls` で止まる。呼んだ後は usage で実額を足す。
  - この試しは `--max-cost 3` で起動した。
- モデルの既定: ワークフローの入力 model の既定は claude-haiku-5-5。検索・取得の回数の既定は 2（`SEARCH_MAX_USES`）。種別 G と同じ既定を使った。
- 単価の目安: CHAT-1209-SNB-11 のログの記録では、区分1（1,051人）で $42.24、1人あたり約 $0.040。前提の $0.042 と大きくは違わない。
- Claude API のキー: ワークフローは、どの種別でも `ANTHROPIC_API_KEY` に Secret `ANTHROPIC_API_KEY_ONEOFF` を渡している（前提のとおり）。

### 種別 N のコード（work/1213-rsc。マージしない）
- d323ec19cf で足した。
- 記事の無い人の出し方: 種別 M の `wp_search` に `films=False` を足し、記事の見分けだけをして parse は引かない形にした。
- 30人の選び方: 記事の無い人を名前で並べ替え、`random.Random(20261213).sample` で29人を選び、平野良栄を足す。
- 調べ方: 1人1回の問い合わせ。種別 G と同じ `research()`・`Budget`・Web 検索と取得のツール（ryoei.pro を外す）を使う。
  - 答えのツールは films の配列で、項目は title・year・role・maybe_other・source_url。
  - system には次を書いた: 範囲（劇場公開と配信オリジナル。テレビ番組と対局の配信は入れない）、「<名前> 麻雀 プロ 出演 映画」の形の検索、同名の別人を返さない、迷うものは maybe_other を true にする。
- ワークフロー: choice に N を足した。時間の上限を、H と同じく N も60分にした。
- テスト: FilmTest を2本足した（選び方が並び順に依らず30人になる。films=False で parse を引かない）。`python3 -m unittest discover -s scripts/tests` は OK。
- どのシートにも書かない（N の経路にシートの書き込みは無い）。

### 手順2 平野良栄の1人での試し（止まる条件に当たった）
- run 48993853198（d323ec19cf）: 要求の前に「Claude API のエラー(HTTP 400)」で止まった。実額は $0、要求は0回。
  - 共通の `claude_error`（scripts/convert_x_posts.py）は、HTTP 400 の本文を出さない。
  - 原因を見るため、この一度きりのブランチでだけ本文の先頭を出すようにした（0230dad831。マージしない）。
- run 48994000526（0230dad831）: 同じく要求の前に止まった。実額は $0。応答の本文:
  - `invalid_request_error`「You have reached your specified workspace API usage limits. You will regain access on 2027-01-01 at 00:00 UTC.」
- ryoei-pro-oneoff のワークスペースの利用の上限（前提では $80）に、今月はもう届いている。
- 手順1の分岐「Claude API が Actions から届かない」に当たるとみて、止まった。ほかのキー・手段は試していない。30人の実行はしていない。
- Wikipedia はこの試しでは引いていない（targets を指定すると Wikipedia を引かない形のため）。

### 手順4 work/1213-rsc-log とマージ
- work/1213-rsc-log はマージ済みだったので、`git merge --ff-only origin/cloudflare` で origin/cloudflare に合わせた（33f51708c9）。
- このログを work/1213-rsc から写した。
- docs/decisions/pros.md の末尾（CHAT-1213-RSC-50 の節の後）に「## 2026-12-13（CHAT-1213-RSC-51、…、#388）」の節を足し、決定の4点を書いた。今の内容との矛盾は無い。
- #388 にはコメントしていない。試しを回していないので、書く人数・当たりの数・実額が無いため。
- work/1213-rsc（最後のコミット b01c78cd07）は、マージも削除もしていない。種別 M・N のコードと、HTTP 400 の本文を出す一時の直しが入っている。
- 新しい文脈のサブエージェントによる種別 N のレビューは、していない。Claude API の要求が1回も通らず、中断したため。続きの指示で実行するときに、レビューしてから回す。
- cloudflare へ push した（33f51708c9..a4ce5b55cc）。差分はこのログと docs/decisions/pros.md だけ。

## 報告

- 状態: 中断 / 続き: CHAT-1213-RSC-52
- ブランチ:
  - work/1213-rsc: 種別 N のコード。マージしない。指示のとおり残した（全員の実行の指示で使い続けるか、平野さんが画面で消す）。
  - work/1213-rsc-log: このログと決定。cloudflare へ入れた。
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1213-RSC-51.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-rsc
- 確認用URL: なし（生成物・ページは変えていない）
- マージ: ログと決定のみ（a4ce5b55cc。work/1213-rsc-log から。work/1213-rsc のコードはマージしない）
- issue: なし（#388 にはコメントしていない。試しを回していないため）
- 判断が必要なこと:
  1. Claude API のキー ryoei-pro-oneoff のワークスペースが、利用の上限に届いていた。応答は HTTP 400 で「You have reached your specified workspace API usage limits. You will regain access on 2027-01-01 at 00:00 UTC.」。
     - 平野良栄の1人の試しも、要求の前に止まった。実額は $0。
     - 進めるには、ワークスペースの上限を上げる・別のキーを使う・1月まで待つ、のどれかが要る。どれにするかを決めてほしい。
     - 11月分のクレジットは 2026-12-17 に失効する（前提）。
  2. マインドアスリート（Mind Games）が拾えるかは、まだ確かめられていない（1人の試しが動かなかったため）。
- 未確認の項目:
  - 記事の無い人の数（1,098 − 158 の見込みとの差）。Wikipedia を引く前に止まったため。
  - 30人の当たりの数と実額。
  - 種別 N の差分のレビュー（中断のため、していない）。
- エラー: Claude API が HTTP 400（ワークスペースの利用の上限）を返した（run 48993853198・48994000526）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0a086389）: https://github.com/retroeater/mj-logs/tree/main/guide/0a086389

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0a086389/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0a086389/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0a086389/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0a086389/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0a086389/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0a086389/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md

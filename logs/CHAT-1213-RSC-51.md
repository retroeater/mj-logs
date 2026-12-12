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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 33f51708）: https://github.com/retroeater/mj-logs/tree/main/guide/33f51708

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/33f51708/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/33f51708/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/33f51708/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/33f51708/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/33f51708/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/33f51708/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md

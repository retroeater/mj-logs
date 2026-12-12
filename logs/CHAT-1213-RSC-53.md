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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a100c611）: https://github.com/retroeater/mj-logs/tree/main/guide/a100c611

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a100c611/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md

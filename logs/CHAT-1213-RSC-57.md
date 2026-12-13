# CHAT-1213-RSC-57

- 着手日時: 2026-12-13
- 対象issue: #388
- ブランチ: work/1213-rsc-b（調べのコード。origin/cloudflare から作り、種別 I のコミットを cherry-pick。マージしない）・work/1213-rsc-log（ログと決定）
- 着手時HEAD: f41e2de514（work/1213-rsc-log を origin/cloudflare へ早送りしたもの）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1213-RSC-56 で「6件以上（件数だけ）」にした49人の本を、楽天ブックスで引き直して一覧にする（一度きり、シートは読むだけ、Claude API は使わない） Chat-Ref: CHAT-1213-RSC-57 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示〉（このログと決定の記録だけを work/1213-rsc-log から入れる。work/1213-rsc-b のコードはマージしない） 作業ブランチ: クラウドセッションで実行する。調べのコードは新しい作業ブランチ work/1213-rsc-b を origin/cloudflare から作り（`checkout -B` は使わない）、RSC-56 の種別 I のコミット（41e9fa837e・013cc8da07。このコンテナのローカルの work/1213-rsc にある）を cherry-pick する。ローカルに無ければ（新しいセッションなど）、RSC-56 のログの `## 経過`「種別 I」のとおりに作り直す。ローカルの work/1213-rsc・work/1213-rsc-old には触らない（名前も変えない）。ログと決定は work/1213-rsc-log を使う（マージ済みなら origin/cloudflare へ早送り）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり 作業ブランチの片付け: work/1213-rsc-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1213-rsc-b はマージせず、削除もしない（終わったら平野さんが画面で消す） 貼る時機: いつでも（RSC-56 と同じセッションに貼ると、種別 I のコミットをそのまま使える） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-rsc-b と work/1213-rsc-log の作成と push、ローカルの種別 I のコミットの cherry-pick を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-RSC-56 の表B のうち、1人6件以上の49人（1375件）は件数しか分からず、本人の本（麻雀の本・写真集・エッセイなど）が埋もれている。49人を引き直し、本人の本を拾える形で一覧にする。
決定（2026-12-13、平野さん）

* RSC-56 で件数だけにした49人の本を、名前を指定して出させる（20:18）
* 「書籍」シートに、チャット側の TSV（書籍シートに足す行-楽天-2026-12-13.tsv、56行）を足して、採否を確かめている最中（20:18。チャット側が 20:18 の書き出しで数え、56行のうち52行がシートにある）

前提（チャット側。平野さんの決定ではない）

* 対象の49人は RSC-56 のログの「表B 麻雀以外の本（6件以上の人は件数だけ）」の表の登録名（targets で名前を渡せるようにする。在籍の名簿と照らし、合わない名前はログに書く）
* 引き方・除き方（シートにある・独自の番号・本でない・著者に名前が無い）は RSC-56 の種別 I と同じ。「書籍」シートは読むだけ（20:18 の時点で239行）
* 出し方（同名の別人の本で表が膨らむのを避ける）:
   * 件数が10件以下の人（RSC-56 の件数で18人の見込み）: 全件を書く
   * 11件以上の人: 次のどれかに当たる本だけを書き、残りは件数だけ
      * 題・副題・シリーズ名・キャプション・出版社に、「麻雀」「マージャン」「マ-ジャン」「マ－ジャン」「雀」「牌」「Mリーグ」「写真集」「フォトブック」「プロ雀士」「日本プロ麻雀連盟」のどれかを含む
      * 出版社が竹書房・マイナビ出版・近代麻雀の関係（題やシリーズに「近代麻雀」）
* RSC-56 の「麻雀の印」は「麻雀」だけで付けたため、「マージャン」と書く本（灘麻太郎・東幸一郎）が漏れた。この指示の印は上の語の一覧で付ける（印の列を「麻雀らしい」にする）

手順

1. ブランチを用意し、種別 I に「名前の一覧で対象を渡す」入力と、上の出し方・印を足す（テスト・新しい文脈のサブエージェントのレビュー。要修正は直す）。まず沖ヒカル（6件）と佐藤学（104件）の2人で回し、返る形をログに書く。分岐:
   * 楽天が届かない・認証や上限のエラー → 応答を書いて止まる
   * 沖ヒカルの6件が RSC-56 と違う件数で返る → 止まらず進め、差をログに書く
2. 49人を回し（待機の上限15分に収まるように分ける）、このログの `## 経過` に書く:
   * run の番号・人数・要求の数・エラーの数・所要時間
   * 表C（全件を書いた人の本。登録名の五十音順〈「プロ」シートのソートキー〉・人の中は発売日の新しい順）: `登録名｜タイトル｜著者表記｜出版社｜発売日（楽天の表記）｜ISBN13｜共著｜麻雀らしい`
   * 表D（11件以上の人で、上の条件に当たった本。同じ形）
   * 表E（11件以上の人の残りの件数）: `登録名｜件数`
3. work/1213-rsc-log でこのログを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-13（CHAT-1213-RSC-57、…、#388）」の節で書き、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。issue へのコメントはしない

止まる条件

* 手順1の分岐で止まるとき
* どのシートにも書く処理が動いた・Claude API を呼んだ
* ローカルの種別 I のコミットを cherry-pick して衝突した（解かずに止まる）
* work/1213-rsc-log の差分が、このログ・docs/decisions/pros.md の外に出る
* docs/decisions の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1213-rsc-log だけ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-RSC-57.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f41e2de5）: https://github.com/retroeater/mj-logs/tree/main/guide/f41e2de5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41e2de5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41e2de5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41e2de5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41e2de5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41e2de5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41e2de5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md

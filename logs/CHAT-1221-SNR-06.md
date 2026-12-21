# CHAT-1221-SNR-06

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr
- 着手時HEAD: 446176518c

## 指示

【Claude作成】Claude Code 向け指示：選手「SNS」ページ（#792）の範囲を X だけにし、YouTube と note を別の issue に分ける（決定の記録と issue の起票だけ）

Chat-Ref: CHAT-1221-SNR-06

マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-snr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-snr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手「SNS」ページは、今回は X だけを実装する。YouTube と note は別の issue に分け、後日改めて検討する。これまでに調べたこと・決めたことを、分けた先の issue で読める形にしておく。コード・ワークフロー・生成物は変えない。

### 決定（2026-12-21、平野さん）
- 今回は X だけを実装する。YouTube と note は別の issue にして、後日改めて検討する

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 2026-12-19 の YouTube・note についての決定（docs/decisions/sns.md の CHAT-1219-SNR-01・CHAT-1219-SNR-02 の節。YouTube は監査を申請し結果が出るまで「新着」だけを出す、note は「新規開設（仮称）」と「新着記事（RSS）」だけ、など）は取り消しではなく、後日の検討に持ち越す扱いにする。docs/decisions には「2026-12-21 に後日の検討へ持ち越した」と分かる参照を足し、元の節は書き換えない。持ち越しの間、YouTube の監査の申請は行わない
- チャット側の判断: #792 は X のランキングのページの issue として続ける。題と本文を範囲に合わせて直す（題の案:「選手『SNS』ページ（X のランキング）を作る」。実物に合わせて変えてよい）
- チャット側の判断: 起票は YouTube と note で1件ずつ、計2件にする（検討の時期と論点が違うため）。題の案は「選手『SNS』ページに YouTube を足す（新着・ランキング、監査の申請）」「選手『SNS』ページに note を足す（新規開設・新着記事）」
- 2026-12-21 にチャット側が確かめたこと:
  - #792 は open で、題は「選手「SNS」ページ（X・YouTube・note のランキングと新着）を作る」、ラベルは「状況: 待ち」「分野: 自動化」「分野: データ」（REST）
  - docs/decisions/sns.md には CHAT-1219-SNR-01 から CHAT-1221-SNR-05 までの5つの節がある（cloudflare の実物）
- YouTube の issue に書いておく材料（チャット側が調べたこと。出どころを添えて本文に入れる）:
  - CHAT-1219-SNR-01 のログの YouTube の調査の結果（派生の値と30日を超える保存は API Compliance Audit の修正条項の受け入れが条件、対象は 78チャンネル、「新着」は制約なく出せる、など）
  - CHAT-1219-SNR-02 のログの「YouTube Data API の呼び出し箇所」の表
  - 監査の申請フォーム（https://support.google.com/youtube/contact/yt_api_form ）の必須の項目（チャット側が 2026-12-19 に読んだ。保存された写しで取得日は 2026-12-16）: 住所、Google Cloud のプロジェクト番号、プライバシーポリシーの URL と画面（YouTube の節・Google のプライバシーポリシーへのリンク・削除の方針）、トップページの画面、利用規約の文書、「Analytics & Reporting」を選ぶ場合は機能の画面。今のサイトには YouTube API Services について書いたプライバシーポリシーのページが無い（チャット側が 2026-12-19 に mj の実物で確かめた）
  - 用途の説明の英文の下書きは、チャット側が平野さんに渡してある（「SNS申請文の下書き-2026-12-19.md」。リポジトリには無い）
- note の issue に書いておく材料: CHAT-1219-SNR-01 のログの note の調査の結果（RSS は今の robots.txt で許されている、フォロワー数・スキ数は取らない、開設日は RSS に無いので ID を初めて見た日で代える、対象は 205人、既存の連盟公式の RSS の仕組み〈#741〉）

## 手順
1. `docs/decisions/sns.md` に上の「決定」を足し、前提のとおり持ち越しの参照を入れる
2. 起票の前に、同じ目的の issue をクローズ済みも含めて REST の `search/issues` で確かめる（検索語に「YouTube」「note」「SNS」「新着」「監査」を入れる。#741・#740・#275 は本文を読み、重なりを新しい issue の本文に書く）
3. YouTube と note の issue を1件ずつ起票する。本文に、決定（持ち越したもの）・調べたこと（ログへの参照つき）・再開するときに最初に決めること、を分けて書く。ラベルは既存のものから合うものだけを付け、「状況:」は保留に当たるものがあればそれを付ける。合うものが無ければ付けずに報告に書く
4. #792 の題と本文を X だけの範囲に直し、分けた先の issue の番号をコメントに書く（末尾に `Chat-Ref:` の行）。本文は書き換える前の内容を失わないよう、消す部分は分けた先の issue に写してから直す

## 止まる条件
- 前提が食い違う（#792 の状態、docs/decisions/sns.md の節）
- 同じ目的（選手の YouTube または note の新着・ランキング）の open issue がすでにある（その issue は起票せず、見つけた issue を報告して止まる。もう片方は進めてよい）
- #792 に他セッションの着手中コメントがある
- コード・ワークフロー・生成物・ガイド文書の規則を変える必要が出た（変えずに報告する。変わるのは docs/logs と docs/decisions だけ）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-21）

- 同じ Chat-Ref のコミット: なし。`XXX`（SNR）は続きの指示で重複ではない
- 作業ブランチ: origin/work/1221-snr は cloudflare にマージ済みで、手元はその祖先だったので `git merge --ff-only origin/cloudflare`（446176518c）。セッションに割り当てられた claude/… のブランチは使っていない
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0章: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば…この行が指示文の最後の行です。」）と一致。なお、貼られた文の先頭にあった貼り付けのラベル「document:」は指示文の一部でないとみなし、「指示」欄に写していない
- 前提: #792 は open、題「選手「SNS」ページ（X・YouTube・note のランキングと新着）を作る」、ラベル「状況: 待ち」「分野: 自動化」「分野: データ」（REST）。docs/decisions/sns.md に SNR-01〜SNR-05 の5節。どちらも指示文の前提と一致
- #792 の最後のコメントは CHAT-1221-SNR-05 の完了（このセッション）。他セッションの着手中コメントなし
- 変えるのは docs/logs と docs/decisions だけで済む見込み（コード・ワークフロー・生成物・ガイド文書の規則は変えない）

### 手順2: 同じ目的の issue の確かめ（2026-12-21）

- REST の `search/issues`（`repo:retroeater/mj is:issue`、クローズ済みを含む）。最初は `is:issue` を付けずに 422（「is:issue か is:pull-request が要る」）になり、付けて引き直した。検索語: 「YouTube SNS」「note SNS」「YouTube 新着」「note 新着」「監査」「YouTube ランキング」「note 新規開設」「選手 SNS」「YouTube 登録者」「Compliance Audit」
- 同じ目的（選手の YouTube または note の新着・ランキング）の open issue は #792 のほかに無い（止まらない）
- 関係する issue: #741（連盟公式 note の新着、常設）・#748（更新情報）・#724（SNS ブックの空欄、closed）・#641（pro/ の公開）・#699（YouTube の 500）・#601（認証情報）・#740（about/）・#275（フィード、closed）
- #741・#740・#275 の本文を読んだ重なり:
  - #741: 連盟公式 note（jpml）の新着を run-daily → `update-sns-book.yml` の job `note` が「記事」シートへ書く。選手の note の RSS を同じ job・同じ `disallowed()` に乗せる設計案 (d) と重なる → #795 に書いた
  - #740: about/ は、YouTube の利用規約・Google のプライバシーポリシーへのリンク・「YouTube API Services を使う」旨を置く案（SNR-01 の設計案 (e)）の置き場。監査の申請に要るプライバシーポリシーの置き場と重なる → #794 に書いた
  - #275: サイト自身の Atom フィード（/feed.xml）。note の RSS を読む側とは重ならない → #795 に「重ならない」と書いた

### 手順3: 起票（2026-12-21）

- ラベルの一覧（REST）に「状況: 保留」（意図的に後回しにしている）がある。2件とも「状況: 保留」と、#792 と同じ「分野: 自動化」「分野: データ」を付けた。「対象:」は SNS ページに当たるものが無いので付けていない（SNR-01 と同じ）
- #794「選手「SNS」ページに YouTube を足す（新着・ランキング、監査の申請）」: 決定（持ち越したもの: SNR-01・SNR-02 の YouTube の分と今回の持ち越し）／調べたこと（SNR-01 の YouTube の調べと設計案 (c)、SNR-02 の「YouTube Data API の呼び出し箇所」の表、監査の申請フォームの必須の項目〈チャット側が 2026-12-19 に読んだ、写しの取得日 2026-12-16〉、YouTube API Services のプライバシーポリシーのページが無いこと、英文の下書きは平野さんの手元）／重なり（#740）／再開するときに最初に決めること（監査を申請するか・新着だけを出すか・今の値の表を出すか・X との並べ方）
- #795「選手「SNS」ページに note を足す（新規開設・新着記事）」: 決定（SNR-01 の note の分と今回の持ち越し）／調べたこと（205人、robots.txt、フォロワー数・スキ数は取らない、RSS 25件で開設日なし、ID を初めて見た日で代える、設計案 (d)）／重なり（#741・#275・#748）／再開するときに最初に決めること（「新規開設」の日の取り方・頻度・出す場所）
- 本文の末尾に `Chat-Ref: CHAT-1221-SNR-06`

### 手順4: #792 を X だけに直した（2026-12-21）

- 書き換える前の本文は手元に保存してから直した（消した YouTube・note の決定と調べは #794・#795 に写した）
- 題: 「選手「SNS」ページ（X・YouTube・note のランキングと新着）を作る」→「選手「SNS」ページ（X のランキング）を作る」
- 本文: X の決定（2026-12-19〜21）・X の調べ・進み（SNR-02〜05）・次に決めること（ページの作り）・関係（#794・#795 を足した）に直した。YouTube・note の決定は #794・#795 へ持ち越した旨を1行。PATCH の後に取り直した本文が送った本文と一致
- ラベルは変えていない（「状況: 待ち」のまま。指示に変える指定が無いため）
- コメント（分けた先の番号、末尾に `Chat-Ref: CHAT-1221-SNR-06`）: https://github.com/retroeater/mj/issues/792#issuecomment-7900734577

### 手順1: 決定の記録（2026-12-21）

- 起票した番号を書くため、手順3・4の後に書いた
- docs/decisions/sns.md に「2026-12-21（CHAT-1221-SNR-06、範囲を X だけにし YouTube・note を分ける）」の節を足した。決定・持ち越しの参照（SNR-01・SNR-02 の節の該当の行を名指し、#794・#795）・作業中の回答（なし）・チャット側の前提（持ち越しの間は監査を申請しない、など）。元の節は書き換えていない
- 変えたのは docs/logs と docs/decisions だけなので、サブエージェントのレビューの対象外

### マージ（2026-12-21）

- 差は docs/decisions/sns.md と docs/logs/CHAT-1221-SNR-06.md だけ（`git diff --name-only origin/cloudflare...HEAD`）
- 最初の祖先の確かめは偽（ほかのセッションの push があった、db94029475）。`git merge --no-edit origin/cloudflare` で取り込み（衝突なし、9ad23d100e）、作業ブランチへ push して再 fetch し、真
- `git push origin work/1221-snr:cloudflare`: db94029475..9ad23d100e。この追いの push はログだけ

## 報告

- 状態: 完了
- ブランチ: work/1221-snr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SNR-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-snr
- 確認用URL: なし
- マージ: 済（9ad23d100e、cloudflare db94029475..9ad23d100e。ドキュメントのみ）
- issue: #792（題と本文を X だけに直した）・#794（YouTube、起票）・#795（note、起票）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 77aa6dad）: https://github.com/retroeater/mj-logs/tree/main/guide/77aa6dad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/77aa6dad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/77aa6dad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/77aa6dad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/77aa6dad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/77aa6dad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/77aa6dad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md

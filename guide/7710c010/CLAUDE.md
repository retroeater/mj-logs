# CLAUDE.md

# ryoei.pro

## 概要

日本プロ麻雀連盟の選手データベースを含む個人サイト。

### 引き継ぎ

経緯・現状・次にやることは docs/handover.md（文脈が要るときはまず読む）。
起動時に読み込んだこのファイルは古いことがある（確かめ方: docs/notes/cloud-sessions.md「起動時に読み込んだ CLAUDE.md が古くないか確かめる」）。

### 構成
- 静的HTML。ビルド工程なし。ページの一覧はdocs/notes/static-generation.md「ページの一覧」（件数の正は`python3 scripts/regenerate.py --list`）
- `llms.txt`（AIクローラー向けのページ索引）は手書き（生成スクリプトなし、#161）
- Cloudflare Workersの静的アセットとして配信（`wrangler.jsonc`、assets.directory は `./`）
- 本番反映は Cloudflare Workers Builds（ダッシュボードのGit連携）が `cloudflare` への push を検知して行う（`chore: regenerate ...` も。
  Actionsにデプロイのジョブは無い、#169。docs/notes/cloudflare.md「本番反映（デプロイ）の仕組み」）
- Bootstrap は読まない（使う規則は `style.css` の先頭へ移した、#734）。CDNは使わない
- ページ本体（HTML）とロジック（JS）は分ける（手書きのページは同名の `.js`〈例: `resource_dictionary.js`〉、生成のページは `assets/<名前>.js`）。`<body>` 直下で navbar.js を読み込んで共通ナビを描画する
- 手書きHTMLを新規に追加する前にdocs/notes/static-generation.md「navbar.js と検索欄」を読む（hrefはルート相対〈#162〉）
- skill（`.claude/skills/`）と git の hook（`.claude/hooks/`）の導入・入れ直し、claude.ai のアカウントの plugin の扱いはdocs/notes/skills.md

### データの流れ
- 選手データ・成績データはすべてGoogleスプレッドシートが正本。ビルド時生成のページは`scripts/generate_<ページ名>.py`が読んで焼き込む
  （型ごとのページと仕組みはdocs/notes/static-generation.md「ページの一覧」「現行の仕組み」）
- 選手のプロフィール画像はX(pbs.twimg.com)など外部ドメインに依存し、リンク切れしやすい

### メンテナンス用スクリプト（scripts/）
- `scripts/`は`.assetsignore`で公開対象外。説明・使い方はdocs/notes/static-generation.md「メンテナンス用スクリプトの詳細」
- ページの再生成は`python3 scripts/regenerate.py <ページ名>`（`all`で全ページ、`--list`で対象一覧、`--changed`で変更ファイルから判定）

## 方針

### 応答について
- 日本語で応答すること

### 判断・作業の原則
- **セッションから到達できない領域（Cloudflareダッシュボード、ブラウザでの本番の見え方など）の状態を、到達できないことを根拠に「無い」と結論づけない。**
  確かめられる手段（check-runs、issueの検索など）を試し、残りは平野さんに確認する（#169）。平野さんの目視申告値は
  「申告値ではこうなっている。ここからは検証できない」と書く（#312）。文書の「できない」を実測の代わりにしない
- ガイド文（CLAUDE.md・docs/handover.md・docs/notes/）と既存のコードが食い違ったら、既存のコードの形に従う（動いているコードを記述に合わせて書き換えない）。
  見つけた食い違いは、同じ指示で直せる記述（docs のみ）は成果物と別のコミットで直し、残りは issue へ移すか、判断待ちにして `## 報告` の「判断が必要なこと」に列挙する（完了なら「なし（#NNN に移した）」。docs/logs/_template.md）。指示文の前提との食い違いは「Chat-Ref」節のとおり止まる
- check-runsの成功だけで「本番反映を確認した」と報告しない（確認できる範囲は docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」）
- 修正の検証は、先に「修正前のコードでも通らないか」を確かめる（#310）。実データに依存する検証は、実施時点で前提を確かめる
- コード・生成物・ワークフロー・配信設定を変えた指示では、最終報告の前に新しい文脈のサブエージェントに差分をレビューさせる（対象・観点・往復の上限・証跡の書き方は docs/notes/self-review.md）
- やり直せる判断は、止まらずに推奨案で進め、仮置きとして `## 報告` の「未確認の項目」にまとめて書く（形は docs/logs/_template.md）。「止めるもの」（docs/notes/branch-operations.md「条件つき承認の条件と止めるもの」）に当たる判断は仮置きで進めない。止まる条件・着手前の確認・前提の食い違いでは、今までどおり止まる
- 外部ドメインへの依存を増やさない（CSP〈`_headers`〉の許可を足すことになるため）
- 本番へまとめて要求を送るとき（一括取得・HEAD の確かめ・Playwright での巡回）は UA に `mj-internal` を含める（#568）
- `.assetsignore` に開発用ファイルを列挙。公開対象を増やさない。新しいディレクトリ・ファイルは公開してよいか確認し、公開しないものは追加する（#133）。
  最上位に足したら、マージしない指示でも作業ブランチで check-assets を手動実行する（最上位の許可リストで落ちる。マージの指示で初めて落ちた、#734）
- 外部の状態を待つ待機は上限15分（超えたら状態を書き「未確認の項目」に回して進む。自分のコマンドの実行は対象外）。共有の定数・関数を変えるときは参照を洗い出し、
  マージ前に全ページを再生成して差分を確かめる（docs/notes/github-actions.md「ワークフローを手動実行するとき」、docs/notes/static-generation.md「生成スクリプトの構成」）
- ビルド・lint の自動化コマンドはなし（描画・寸法などの見た目はブラウザで確かめる）。テストは`scripts/tests/`（標準ライブラリと requests）を`python3 -m unittest discover -s scripts/tests`、ページの JS の検査は`scripts/tests/js/`（DOM は依存なしの`fake_dom.js`）を`node --test scripts/tests/js/*.test.js`で回す（CI は docs/notes/github-actions.md「ワークフローの一覧」の check-assets.yml と「共通の部品」）。
  `workers/<名前>/test/`は check-assets（`workers/`を変えた作業ブランチのマージ前の手動実行）と毎朝の run-daily が回す（#713）

### 禁止事項（理由は参照先）
- `CLOUDFLARE_API_TOKEN` をGitHub Secretに登録しない。到達できても `wrangler deploy` しない（二重デプロイ。docs/notes/cloudflare.md「本番反映（デプロイ）の仕組み」）
- `_redirects` 先頭の `/  /index.html  200` を消さない（トップページが404になる。docs/notes/cloudflare.md「配信設定: html_handling・_redirects・canonical・_headers」）
- `wrangler dev` は必ず `npx wrangler dev --port 8789 --ip 127.0.0.1 --persist-to /tmp/wrangler-state` で起動する（素だと無限リロード。docs/notes/cloudflare.md「ローカル確認（wrangler dev）」）
- assets/vendor 配下に `sourceMappingURL` コメントを残さない（#99）。更新時はファイルのパスを変える（30日キャッシュ、#92）
- sitemap の lastmod を手で書き換えない（`scripts/update_sitemap_lastmod.py --from-git`が導出する。docs/notes/sitemap-lastmod.md、#265）
- `git stash`・`reset --hard`・`clean`・`checkout .` は mj-git-guard が止める（docs/notes/skills.md「git の hook」。戻し方は docs/notes/branch-operations.md「未コミットの変更を戻すとき」）

## ブランチ運用

複数セッションが並行編集するため、セッションごとに作業ブランチを分ける（#198）。場面ごとの手順はdocs/notes/branch-operations.md。
チャット側の指示文がこの節と食い違う（`cloudflare`上での直接作業など古い前提を含む）ときは、指示文には従わずこの節に従うこと（#205）。

- **`cloudflare`: 統合・デプロイ専用。セッションはここへ直接pushしない**（マージ＝本番反映）
- `work/<識別子>`: セッションの作業ブランチ。 識別子は Chat-Ref から取る（`CHAT-0913-QMX-02`なら`work/0913-qmx`）。指示文に指定が無くても切る。
  複数issueを1ブランチで扱ってよいが、作業に関係しない独立した変更（ルール追記・ドキュメントのみの修正等）は別ブランチに分ける
- Code はクラウドセッションで実行する。ブランチの用意・GitHub の操作（`gh` は REST だけ）などの手順はdocs/notes/cloud-sessions.md
- **成果物の`cloudflare`へのマージの可否は、指示文の「マージ:」の行で決まる。** 既定の「条件つき承認」は、条件をすべて満たせば Code がマージし、「止めるもの」に当たれば判断待ちで止まる（正はdocs/notes/branch-operations.md「条件つき承認の条件と止めるもの」）。
  行が無ければ判断待ちで止まる（規則を変えないドキュメントだけの変更は、無くてもマージしてよい）。承認は処理中に求めない。どの行でも、確認が1つでも通らない・止まる条件に当たった・
  前提が崩れたときはマージせずに報告する（細目は docs/notes/branch-operations.md「マージするとき」）
- マージは、push 直前に`python3 scripts/check_before_merge.py merge`（再 fetch・祖先・送るファイル）を通し、出た`git push origin <作業ブランチ>:cloudflare`で行う（docs/notes/branch-operations.md「マージするとき」）
- `.github/workflows/`を追加・変更する作業では、マージ前に作業ブランチで手動実行して確かめる。実行できなければ報告して判断を仰ぐ。ただし新規追加で作業ブランチから起動できないときは、`.claude/rules/workflows.md`の手順でマージして確かめる（細目は`.claude/rules/workflows.md`。着手時に読む。ワークフローのファイルを開くと読み込まれる）
- 長期間マージされないブランチは、定期的に`cloudflare`を取り込んで乖離を小さく保つ
- `origin/cloudflare`の取り込みで衝突したら、docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」に従う（そこに挙げた衝突のほかは止まる）
- リモートのブランチは削除しない（消す push は mj-git-guard が止める。マージ済みの `work/*` は `cleanup-branches.yml` が消す。docs/notes/branch-operations.md「ブランチを削除するとき」）
- このブランチ運用ルールに反した作業（自他を問わない）は#176にコメントで記録する（記録対象と書式は#176の「スコープ変更」節）

## Chat-Ref

チャット（claude.ai）で作った指示文に付く識別子（`CHAT-MMDD-XXX-nn`: 発行日・チャットセッション識別子・連番）。新しい識別子は英大文字3文字。
既存の2文字の識別子も有効で、重ねない（#474）。チャット側の規則はdocs/notes/chat-side-operations.md。

受け取る側（Claude Code）:

- 着手前の確認: 同じ Chat-Ref のコミット／`XXX` の重複（最初の指示）／0章ゲート（実装を含む指示、#265・#336）／指示文の issue の state／洗い出させる対象と差分の範囲（止まる条件）の食い違いの5点。同じ Chat-Ref のコミットと`XXX`の重複の2点は最初のログの push の前、残りは push の直後に行う。当たれば着手せず報告して止まる（細目は docs/notes/branch-operations.md「Chat-Ref の着手前の確認」）。平野さんの `マージ可 <Chat-Ref>` の1行は指示文でないので当てず、同「「マージ可」の1行を受けたとき」に従う
- 指示文に書かれた事実はチャット側が会話の記憶から書いたもので、誤っていることがある（#319）。前提と実物が食い違ったら、指示に合わせて手を入れず、中断して報告する
- 指示文の記述同士が食い違ったときは、個別の指定より前提・ルールの側を優先し、その旨を報告する
- ガイド文（CLAUDE.md・handover.md・docs/notes/ のチャット側の文書）に規則を足す指示に「知見 → 選んだ層 → 理由」の表が無ければ、着手せず報告して止まる（#492）
- 着手時に、指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順、docs/instruction-template.md）の欠けを確かめ、欠けた行の名前を止まらずにログの経過と `## 報告` の「未確認の項目」に書く（これだけで判断待ちにしない）
- 実行しない判断をした指示も、その旨を平野さんに伝える
- コミットメッセージの末尾にはトレーラをこの並びで入れる（`Chat-Ref`はChat-Refを含む指示のときだけ。`Claude-Session`は常に付ける。
  モデル名は例を写さず、実際に動作しているもの）:

  ```
  Chat-Ref: CHAT-MMDD-XXX-nn
  Co-Authored-By: <モデル名> <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_<ID>
  ```
- コミットを伴わない指示（issueの起票・編集のみ、確認のみ）では、関係するissueのコメント末尾に`Chat-Ref:`行を書く
- 撤回されたChat-Refの番号は欠番とし、再利用しない

## 作業ログ

指示1件ごとの経過と報告を残す。書き方・最終報告の形は`docs/logs/_template.md`、寿命はdocs/notes/branch-operations.md「作業ログの寿命」。
`docs/logs/`は公開されないが、push したログと、ガイド文書の一部（`scripts/sync_guides.py`の`ALLOWED_PATHS`）は public の`retroeater/mj-logs`に写る（仕組みは docs/notes/scheduler-worker.md、#440・#298）。
**ログに人の個人情報（氏名と結びついた属性など）・鍵やトークンの値・非公開の URL（Claude Code のセッション URL は可）を書かない。**
プレビューの URL（Workers Builds の別名 URL など）も非公開として扱い、ターミナルへの最終報告にだけ書く。

- 1指示につき1ファイル。パスは`docs/logs/<Chat-Ref>.md`
- ログのpushは、調査・計測・実装より先に行う最初の手順とする。 Chat-Refの重複確認の直後に、ヘッダと`## 指示`だけのログを
  単独でコミットしてpushし、それが済むまで他の作業（読み込み・計測・編集。作業ブランチの用意は除く）を始めない（issueの着手コメントだけは同時でよい）。
  以降は節目ごとに追記してpushし、完了時に仕上げてpushする
- 構成は ヘッダ・`## 指示`〈貼られた指示文をそのまま〉・`## 経過`〈詳細はすべてここ〉・`## 報告`（`_template.md`をコピー）。
  `## 報告`はログの末尾に置き、作業の最後に更新してpushする。項目を省かず、該当が無ければ「なし」と書く（チャット側はこの節だけを読む。書き方は`_template.md`）
- ログの節を書き換えるときは、`## 指示`欄より後ろの見出しを相手にし（`## 報告`はファイルの最後の一致）、push 前に`## 指示`欄が変わっていないことを確かめる（理由は`_template.md`）
- ログは作業ブランチにpushし、成果物と別のコミットにする。`cloudflare`へは指示の最後のマージで成果物と一緒に入れ、マージの結果を書いた最終ログも docs/logs のみの追いのpushで入れる。マージしない指示も、差がログと決定だけなら状態に関わらず最後のログ（と決定）を同じ手順で入れる（手順は docs/notes/branch-operations.md「マージするとき」）
- 後の指示で使うスクリプト・中間データの置き場所は docs/notes/cloud-sessions.md「作業ファイルの置き場所」（scratchpad とコンテナは消える）
- ターミナルへ返す最終報告は`_template.md`「ターミナルへ返す最終報告」の形（例外もそこ）
- 指示の完了時（完了・判断待ち・中断の最後の push）に、その指示の「決定」節と作業中の平野さんの回答（grill を含む）を
  `docs/decisions/<分野>.md` に足す（ログと同じコミットでよい。マージする指示ではマージより前のコミットに入れる。書き方は`docs/decisions/README.md`）

## issueの着手ルール
- issueに着手したら、コードを触る前にそのissueへ「着手中」のコメントを残す。
  セッションのURL（`Claude-Session` と同じ。取得できなければ Chat-Ref の `XXX`）を含める
- 着手する前に、そのissueに他セッションの着手中コメントが無いか確認する。 あれば着手せず、ユーザーに確認する（#157）
- issueを新規作成する前に、同じ主題のissueをクローズ済みも含めて検索する（REST の `search/issues`。docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」）。
  issue の起票やページ・機能を作る指示では、着手の前に同じ目的の issue と未マージの `work/` ブランチ（`git branch -r --no-merged origin/cloudflare` の各ブランチの
  コミットの件名とログ。ログと決定だけが未マージのものは除く）を確かめ、見つかったら作る前に止まって報告する（除くものは docs/notes/branch-operations.md「ログと決定だけが未マージのブランチ」）
- 作業を中断・放棄したときも、その旨をコメントに残す
- issueをクローズするときは「状況:」ラベル（待ち/対応中/保留）を外す（#112）
- タスク管理は docs/handover.md「タスク管理」（期日はカレンダー「ryoei.pro」）

## コード規約
- 着手中のissueと無関係なコードは触らない。自分が書いた・変更した箇所以外にコメントを足さない。変更行数は最小にする
- 書く前に、既存の形（同じ型のページ・`scripts/`の共通関数・定数・生成の仕組み）で足りるか確かめ、あれば使う。
  実装が1つだけの抽象化・「後のため」の雛形・変わらない値の設定化は作らない
- 新しい依存（npm・pipのパッケージ、CDN、外部API、新しいワークフロー）は足さない。要るときは足さずに止まって報告する（判断は平野さん）
- 上限を分かって選んだ簡略化（素朴な走査・固定値・一部の場合だけの対応など）には、`簡略化:`のコメントで上限と次の一手を1行残す
  （`grep 簡略化:`で台帳にするため語を変えない）
- 分岐・ループ・解析（文字列・日付・HTMLの読み取り）・金銭・セキュリティに関わるロジックを足す・変えるときは、検査を1本残す
  （置き場所と実行は「判断・作業の原則」のテストの行）。自明な一行には要らない
- 繰り返し使う値・意味のある値（列番号、画像サイズ、URL、閾値）は定数にする。一度きりで自明な値はインラインでよい
- ネストを深くしない。早期return / continueを使う
- JSのif文は1行でも必ず`{}`を付ける
- コメントは「何を・なぜ」を短く。「どうやって」はコードに語らせる
- 人が読む文章（コメント、コミットメッセージ、応答）は、読み手に要る事実と判断だけを最小限の語数で書く
- スプレッドシートのファイルは「スプレッドシート」、タブは「シート」と書く。ほかの語（ワークフロー・定期実行・本実行など）も docs/notes/glossary.md に従う（新しく書く文から）

## コミットのルール
- コミット前に `git status` / `git diff --stat` を確認し、着手中のissueと無関係なファイル・ハンクを含めない。
  複数の変更が混ざっていたらissueごとに分けてコミットする（#157）
- コミットメッセージ: 件名は50字目安（72字上限）・命令形・末尾ピリオドなし、空行を挟んで本文に「何を・なぜ」。
  既存の`chore:`等の接頭辞形式を維持し、トレーラは「Chat-Ref」節のとおり入れる
- 閉じるキーワード＋`#番号`は、hook が見ない経路（GitHub MCP のコミット・PR の本文）でも書かない（Bash の git は mj-git-guard が止める。docs/notes/skills.md「git の hook（mj-git-guard）」、#556）。issue を閉じるのは REST の `PATCH`（state=closed。docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」）
- 文章（ログ・issue本文・コメント・コミットメッセージ）をシェル経由で書かない（`$`・バッククォートが展開される）。ファイルは Write / Edit、
  コミットメッセージは `git commit -F - <<'EOF'`（引用符付き）。渡し方の細目は docs/notes/branch-operations.md「文章をコマンドに渡すとき」

## CLAUDE.md / handover.md の更新ルール
- ページの移行・追加・削除を行ったときは、同じコミットで docs/notes/static-generation.md「ページの一覧」の件数・ページ列挙と`llms.txt`を更新する。
  新しいページは未公開で入れ、`llms.txt`・navbar・サイトマップには公開の issue で載せる（docs/new-page-checklist.md、#243）。
  CLAUDE.md にはページを列挙しない。型が増えたときだけ「データの流れ」を直す（#136）
- 記述を更新するときは古い記述を消して置き換える（追記型にしない）。同じ内容を2箇所に書かず、片方は参照にする
- テスト・hook・ワークフローで確かめるようにした規則は、同じコミットでガイド文から消し、参照だけ残す（#492）
- handover.md / CLAUDE.md をissueやコメントから参照するときは、行番号ではなく節・項目の見出しで書く
- ガイド4文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）を直すときの規則（handover に書くもの・「最終更新」・上限・Chat-Ref）は`.claude/rules/guide-docs.md`（4文書のどれかを開くと読み込まれる）

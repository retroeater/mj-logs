# スプレッドシートの読み取り用サービスアカウント（#557）

ryoei.pro のスプレッドシートをすべて非公開（一般的なアクセスを「制限付き」）にするため、生成・検査がシートを Sheets API で読むときに使う、
読み取り専用のサービスアカウントの用意の手順（2026-10-18 の平野さんの決定。`docs/decisions/security.md`「2026-10-18（CHAT-1018-PRV-02）」）。
読み手の一覧（17冊）と案の比較は #557 のコメントと `docs/logs/CHAT-1018-PRV-01.md`（ログは定期削除される。要点は #557 にある）。

既存のサービスアカウント（`birthday-calendar`・`gsc-export`・`live-channel-writer`・`mj-ask`）は使い回さない（用途が混ざると見分けがつかなくなるため。
`docs/notes/live-channel-write.md` の冒頭と同じ理由）。

## 使う値（提案。平野さんが変えてもよい）

| 種類 | 名前 | 中身 |
|---|---|---|
| サービスアカウント | `sheets-reader` | ryoei.pro のシートを読むだけ。ロールは付けない |
| Secret（GitHub Actions） | `SHEETS_READER_SA_KEY` | サービスアカウントの鍵（JSON ファイルの中身そのまま） |
| スコープ（コードの側で指定） | `https://www.googleapis.com/auth/spreadsheets.readonly` | 「See all your Google Sheets spreadsheets」（[Sheets API のスコープ](https://developers.google.com/workspace/sheets/api/scopes)） |

- 読めるかどうかは、ブックを**閲覧者**で共有するかで決まる（ロールでは与えない）。コードもスコープを読み取りに絞るので、鍵が漏れても書けない
- 鍵は GitHub Actions のシークレットにだけ置き、Claude Code の環境（コンテナ）には置かない（2026-10-18 の決定 (c)、`docs/notes/cloud-sessions.md`「鍵」）
- プロジェクトは `live-channel-writer`・`mj-ask` と同じもの（Google Sheets API は有効にしてある。平野さんの申告、`docs/notes/ask-worker.md`「C1」）

## 設定手順（平野さん、Windows のブラウザで。1〜6 は 2026-10-21 に済み、名前は下の表の案のまま。平野さんの申告）

画面の名前は Google・GitHub の公式の文書で確かめた（出典は各手順の末尾）。既存の `live-channel-write.md`・`birthday-calendar.md` の手順との違いは「既存の手順との違い」に書いた。

### 1. プロジェクトと Google Sheets API を確かめる

1. https://console.cloud.google.com/ を開き、画面上部で `live-channel-writer` と同じプロジェクトが選ばれていることを確かめる
2. 左上のメニュー →「API とサービス」→「ライブラリ」→「Google Sheets API」を開き、「有効にする」のボタンが出ていたら押す（「管理」と出ていれば有効にしてある）
   - 有効にするのはサービスアカウントを作るプロジェクトの側。シートの持ち主の側では要らない
   - 出典: [API を有効にする](https://docs.cloud.google.com/apis/docs/getting-started?hl=ja)（「API ライブラリ」で API を選び、「有効にする」）。
     「API とサービス」のメニューの名前は文書に無く、既存の手順（live-channel-write.md「1.」）の画面の名前による。「管理」の表示は**要確認**

### 2. サービスアカウントを作る

1. 「IAM と管理」→「サービス アカウント」→「サービス アカウントを作成」
2. 「サービス アカウント名」に `sheets-reader` を入れる（ID は名前から作られ、**作った後に変えられない**）。説明は任意（例: `ryoei.pro のシートの読み取り専用（#557）`）
3. 「作成して続行」を押し、**ロールは選ばずに**「続行」→「完了」（ロールは任意。シートを読む権限は手順4の共有で与える）
   - 「作成して続行」を押さずに「完了」を押しても同じ（ロールを付けずに作られる）
4. 一覧に出たメールアドレス（`sheets-reader@<Google Cloud のプロジェクト ID>.iam.gserviceaccount.com` の形）を控える
- 出典: [サービス アカウントを作成する](https://docs.cloud.google.com/iam/docs/service-accounts-create?hl=ja)（「アクセス制御を今すぐ設定しない場合は『完了』」「ロールの付与は任意」「ID は作成後に変更できません」）

### 3. JSON の鍵を作る

1. 一覧で `sheets-reader` のメールアドレスを押して開く
2. 「キー」タブ →「鍵を追加」→「新しい鍵を作成」→ キーのタイプ「JSON」→「作成」。JSON ファイルがダウンロードされる
   - **鍵のファイルは後からダウンロードし直せない。** 失くしたら、その鍵を消して作り直す
   - **作れない（組織のポリシーで止められている）と出たら、ここで止めて Claude Code に伝える。** 制約 `iam.disableServiceAccountKeyCreation` がプロジェクトにかかっていると作れない。
     `live-channel-writer`・`mj-ask` は同じプロジェクトで作れたので、出ない見込み
- 出典: [サービス アカウント キーを作成、削除する](https://docs.cloud.google.com/iam/docs/keys-create-delete?hl=ja)（「[キー] タブ」「[鍵を追加]」「[新しい鍵を作成]」「[JSON]」「[作成]」、再ダウンロードできないこと、組織のポリシーの制約）。
  既存の手順は「鍵」タブと書いているが、公式の文書の表記は「キー」タブ（画面の表記は**要確認**。どちらでも同じタブ）

### 4. 鍵を GitHub の Secret に登録する

1. https://github.com/retroeater/mj/settings/secrets/actions を開く（Settings →「Secrets and variables」→「Actions」→「Secrets」タブ）
2. 「New repository secret」→ Name に `SHEETS_READER_SA_KEY`、Secret に手順3の JSON ファイルの中身を全部貼る（メモ帳で開いて Ctrl+A → Ctrl+C）→「Add secret」
- 出典: GitHub Docs「Using secrets in GitHub Actions」（https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets ）。
  Claude Code のセッションのネットワークからは docs.github.com を開けないため、検索結果の抜粋（Settings →「Secrets and variables」→「Actions」→「Secrets」タブ →「New repository secret」→「Name」「Secret」→「Add secret」）で確かめた。既存の手順と同じ

### 5. ダウンロードした鍵のファイルを消す

1. 手順4で登録したら、ダウンロードした JSON ファイルを PC から消し、ごみ箱も空にする（メモ帳に貼った写しも閉じて保存しない）
2. リポジトリ・チャット・issue・メールに鍵の中身を貼らない。貼ってしまったら `docs/notes/security.md`「鍵が漏れた・意図しない操作が起きたとき」の順に進める（鍵の作り直しは手順3の画面、Secret の入れ替えは手順4）
- 出典: [サービス アカウント キーを管理するためのベスト プラクティス](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys?hl=ja)（ダウンロード フォルダに鍵の写しを残さない、リポジトリに送ってしまったら IAM で速やかに鍵を削除する、定期的なローテーション、使わない鍵の削除）
- 鍵の期限と差し替えの予定は、認証情報の台帳（#601）に載せる

### 6. 最初の1冊だけを閲覧者で共有する

最初に共有するのは、影響の小さい「20210430_「孤立牌」と「1メンツ+1」の比較」（`scripts/generate_resource_efficiency.py` の `SPREADSHEET_ID`、読み手は1ページだけで更新されない）の1冊だけ。
残りの14冊は、Claude Code が Sheets API で読めることをワークフローの手動実行で確かめてから共有する（`docs/notes/chat-routines.md`「外部サービスの設定を頼むとき」。確かめは検証用の非公開のブックで行う、下の「段取りと今の状態」の1）。連盟員名簿は持ち主が連盟で、非公開化の対象外（共有もしない。2026-10-18 の決定）。
**一般的なアクセス（この段の時点の「リンクを知っている全員」）は、この段では変えない。**

1. Google ドライブでそのスプレッドシートを開き、右上の「共有」
2. 「ユーザーやグループを追加」の欄に手順2の4のメールアドレスを入れる → 権限「**閲覧者**」
3. 通知のチェックボックスを外す（サービスアカウントはメールを受け取らない）→「共有」（チェックを外さないときのボタンは「送信」）
4. 共有の画面に、`sheets-reader@…` が「閲覧者」で並んだことを確かめる
- 出典: [Google ドライブのファイルを共有する](https://support.google.com/drive/answer/2494822?hl=ja)（メールアドレスを入れて「閲覧者」「閲覧者（コメント可）」「編集者」から選ぶ、通知しないときはチェックボックスをオフ、「送信」または「共有」、一般的なアクセスの「制限付き」）

### 7. 共有が止められたときの見分け方と対処（`ryoei.net` の Workspace）

サービスアカウント（`…gserviceaccount.com`）は組織外のアカウントの扱いになる。ブックの持ち主が `ryoei.net`（Workspace）のアカウントで、管理コンソールで外部共有が「オフ」、
または「許可リスト登録済みドメイン」に限られていると、手順6で共有できない。

- 見分け方: 手順6の4で `sheets-reader@…` が一覧に出ない、または共有の画面に組織外への共有ができない旨の表示が出る。**表示の文言は公式の文書に無い（要確認）**ので、文言を写すかスクリーンショットをチャットに渡す
- 先に見込み: `live-channel-writer`（組織外の同じ種類のアカウント）は 4・5・6・7・11 の5冊に編集者で共有できているので、同じ持ち主のブックなら止められない見込み
- 対処（平野さんの判断。止まった時点で Claude Code に伝え、勝手に緩めない）: 管理コンソール（https://admin.google.com/ ）→ メニュー →「アプリ」→「Google Workspace」→「ドライブとドキュメント」→「共有設定」→「共有オプション」で、
  外部共有が「オン」か、「許可リスト登録済みドメイン」に限っているかを見る。限っているなら、組織部門・グループの範囲を絞って許すか、別の手段（Workload Identity Federation など）にするかを決める
- 出典: [組織の外部共有を管理する](https://knowledge.workspace.google.com/admin/drive/manage-external-sharing-for-your-organization?hl=ja)（「アプリ」→「Google Workspace」→「ドライブとドキュメント」→「共有設定」→「共有オプション」、外部共有のオン・オフ、「許可リスト登録済みドメイン」、外部共有がオフのときは外部ユーザーを招待できない）

### 8. Claude Code に伝える

サービスアカウントのメールアドレスのうち `@` より前（`sheets-reader`）と、Secret を登録したこと、手順6の1冊を共有したことをチャットに伝える。
プロジェクト ID・鍵の中身は伝えない（要らない）。

## 本番のブックの公開は「Public」フォルダから受け継いでいる（2026-10-21）

平野さんの画面で見た1冊の例: 「20210430_「孤立牌」と「1メンツ+1」の比較」の一般的なアクセスを「制限付き」にしようとしたとき、
「親フォルダからアクセス権を削除しますか？ このアイテムのリンクを削除すると、親フォルダのリンクも削除されます」という確認が出て、
親の「Public」フォルダが「リンクを知っている全員 → 制限付き」と表示された（平野さんは取り消した）。
この1冊の「リンクを知っている全員」はファイルの設定ではなく、「Public」フォルダから受け継いでいる。ほかのブックも同じかは確かめていない（要確認）。

- ファイルを「Private」のフォルダへ移すと公開リンクで読めなくなり、**移した時点で今の生成（gviz・htmlview・CSV エクスポート）が止まる**
- そのため、**フォルダへの移動も Sheets API への切り替えが済むまで行わない**（PRV-01 の段取りの「フォルダへの移動は各段の『制限付き』の後でよい（ID・共有は変わらない見込み）」を置き換える。2026-10-18 にチャット側が「移動では外れない」と伝えたのは誤りだった）
- 「Public」フォルダの中で1冊だけを「制限付き」にしようとすると、上の確認のとおりフォルダごとの公開が外れる。1冊ずつ非公開にするときは、ファイルの共有ではなくフォルダの移動で行う形になる見込み（要確認）

## 段取りと今の状態（2026-10-22 に完了、#557 は閉じた）

2026-10-21 の平野さんの決定: sheets-reader への共有はフォルダごと。専用フォルダ「【本番環境】」（一般的なアクセスは「リンクを知っている全員（閲覧者）」、`sheets-reader@…` は閲覧者）を用意し、本番のブックをすべて移した（09:58）。
上の節の「Public」「Private」のフォルダと「1冊ずつ Private へ移す」案は、この段取りに置き換わった。

1. **移動は済み**。読めるかの確かめは `check-sheets-reader.yml`（`scripts/check_sheets_reader.py`）。コードが ID を持つ全ブック（`BOOKS`。ブックを足したら `BOOKS` にも足す。`scripts/tests/test_check_sheets_reader.py` がコードの ID と突き合わせる）について、
   ログインなしの gviz・htmlview と、sheets-reader の `spreadsheets.get`・各タブの `values.get` の成否を実行サマリーに表で出す（題・タブ名・行数・列数と成否だけ）。入力 `headers` を真にしたときだけ、各タブの1行目（見出し）と「表示」の列の値ごとの行数も出す（2026-12-06。見出し以外のセルの値は出さない）。入力 `variants` を真にしたときだけ、字体の表（`assets/search_match.js` の `VARIANTS`）でそろえると同じになるが元の表記が違うセルの組（そろえた後の表記・元の表記ごとの出現数・各出現のブック・タブ・セル）と、表の字を含むセルのタブごとの数も出す（#415、CHAT-1214-ITJ-02。値は空白を含まない20文字以下のときだけ出し、`VARIANTS_SKIPPED` のブック〈AIボット・「孤立牌」・R_候補〉は読まない。R_候補は出典の写しで、表記ゆれを直す対象にしない、CHAT-1216-ITJ-09）。入力によらず、混み合い（HTTP 429）・サーバーの失敗（5xx）で読めないブック・タブを65秒あけて2回まで読み直す。読み直しても読めないもの、読み直さない失敗（403・404 など、トークンを取れない〈`GoogleAuthError`〉、接続の失敗）が1つでもあれば、一覧を出して失敗で終わる（走査が完全でないことを見落とさないため、CHAT-1216-ITJ-09。2026-12-19 に入力なしの実行にも広げた、#789）。
   起動は https://github.com/retroeater/mj/actions/workflows/check-sheets-reader.yml の「Run workflow」（ブランチは `cloudflare`。入力 `headers` は既定の偽のまま。見出しが要るときだけ真にする。1行目を見出しとして出すので、1行目からデータのタブがあると値が出る。入力 `variants` も既定の偽のまま。表記ゆれの一覧が要るときだけ真にする）、Claude Code の起動は docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」（ref `cloudflare`）。結果は #557
2. **Sheets API への一括の切り替え**（「一括＋差分0」、2026-10-21 の決定）: CHAT-1021-PRV-06 で行った。`lib/sheets.py` の中身と `generate_title_pages.fetch_tab()` を Sheets API に替え、
   シートを読むワークフローすべてに `SHEETS_READER_SA_KEY` を渡した。`regenerate-page.yml` の `dry_run`・`compare_ref` で、同じジョブの中の新旧の全ページの生成の差分0を確かめてマージした。
   読み方の規則は docs/notes/static-generation.md「シートの読み方（Sheets API）」
3. **専用フォルダを「制限付き」にした**（平野さん、2026-10-21）: 中のブックがまとめて非公開になった。CHAT-1021-PRV-07 で `scripts/check_sheets_reader.py` の `FOLDER_PUBLIC` を偽にし、
   `check-sheets-reader.yml` で専用フォルダのブックが「ログインなし: 読めない」「sheets-reader: 成功」、`regenerate-page.yml` の dry_run・all で生成が読めることを確かめた（結果は #557）
4. **完了**（2026-10-22）: 非公開の後の初回の毎朝の `run-daily.yml` で、シートを読むジョブはすべて成功した（失敗した `dojo / sync` は連盟サイトの HTTP 403 で、シートと無関係。#390、CHAT-1022-PRV-08）。元の「Public」フォルダは平野さんが削除した（2026-10-21）
5. **読み取りの上限（1分あたり）の 429**: #662 で対策し、閉じた（2026-11-05）。`regenerate.py` の1回の実行の中でページをまたいで読み取りを共有するキャッシュで、全ページの生成1回の呼び出しは 545 回から 105 回に減り、毎朝の運行は 37分41秒（11/04）から 16分14秒（11/05）になった。
   batchGet・上限の引き上げ申請・ワークフローをまたぐ concurrency group は行っていない。**キャッシュの後も 429 でページを飛ばすことが起きたら、新しい issue で扱う**（2026-11-05 の決定）。
   `lib/sheets.py` は、待って繰り返すたびに `Sheets API <状態>: n 回目、m 秒待つ(<メソッド>)` を stderr に1行出し、シートを読んだプロセスの終わりに`Sheets API の呼び出し: 合計 N(spreadsheets.get a・values.get b)、キャッシュ k 回、上限(429・403)の待ち c 回・合計 d 秒、ほかの待ち e 回・合計 f 秒、経過 g 秒` を1行出す（#662）。`regenerate.py` ではページごとの `== <ページ> ==` の区切りの中に出る。
   合計 N は API を実際に呼んだ回数、k は `regenerate.py` の実行の中でほかのページが読んだ結果を使った回数（docs/notes/static-generation.md「シートの読み方（Sheets API）」の「読む回数」）
- 戻し方: フォルダの一般的なアクセスを「リンクを知っている全員」に戻す（生成は Sheets API で読むので、戻しても止まらない）。コードを戻すとき（gviz に戻す）は、切り替えのコミット（8bcb3a6e2 と 095f36810）を revert する（フォルダが公開に戻っていることが前提）
- 連盟員名簿は対象外（2026-10-18 の決定）。今の共有のまま読む
- 「ryoei.pro_AIボット」は専用フォルダにあり、ほかと同時に非公開になった。検証用のブック「R_検証_sheets-reader」（専用フォルダの外で非公開）は、sheets-reader から HTTP 404 になり役目も済んだので、2026-12-19 に `BOOKS` から外した（CHAT-1219-WKP-70。ドライブのブック本体はこの直しでは触っていない）

## 既存の手順との違い

| 箇所 | live-channel-write.md・birthday-calendar.md | この手順 | 今の画面 |
|---|---|---|---|
| 鍵のタブの名前 | 「鍵」タブ | 「キー」タブ | 公式の文書（日本語）は「[キー] タブ」。画面の表記は要確認（同じタブ） |
| ロール | 「作成して続行」の後、ロールを付けずに「完了」 | 同じ（「続行」→「完了」、または最初から「完了」） | 公式の文書では、最初の画面の「完了」でもロール無しで作れる |
| 共有の権限 | 編集者 | **閲覧者** | 読むだけのため |
| 共有の通知 | 書いていない | 通知のチェックを外し「共有」 | 公式の文書どおり |
| プロジェクト | live-channel-write.md は「My First Project」、birthday-calendar.md は新しく作ったプロジェクト（例 `ryoei-pro`） | `live-channel-writer`・`mj-ask` と同じプロジェクト | 名前は Google Cloud Console で確かめる |

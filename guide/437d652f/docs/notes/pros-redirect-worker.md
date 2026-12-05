# 旧「連盟プロ」jpml_pros.html の 301 の Worker（mj-pros-redirect、#641）

`jpml_pros.html`（`?name=` を含む）を pro/ へ 301 する小さな Worker。2026-11-01 の決定④（`docs/decisions/pros.md`）と、
#641 の 2026-11-01 の調べ（サイトの Worker `mj` に `main` を足すと、静的アセットに当たらない要求すべてで Worker が動く）を受けて、
mj-ask（`docs/notes/ask-worker.md`）と同じ「ルートだけで動く別の Worker」にした。サイトの `mj` は静的アセットだけのまま。

## 構成

- コード: `workers/pros-redirect/`（`src/index.mjs`・`src/redirect.mjs`・`wrangler.jsonc`・`test/`）。npm の依存とビルドの工程は無い（mj-ask・mj-scheduler と同じ）
- ルート: `ryoei.pro/jpml_pros.html*`。ルートは同じホスト名の Custom Domain（サイトの `mj`）より優先され、クエリ付きの URL に当たるのは末尾の `*` があるときだけ。パスの大文字小文字は区別する（`/JPML_PROS.html` には当たらず、サイトの 404 のまま）。いずれも公式の Routes のページ（2026-11-01 に読んだ）
- 転送先（`targetPath()`）:
  - パスが `/jpml_pros.html` でないもの（ルートの `*` が拾う `/jpml_pros.htmlx` など）は転送せず、`fetch(request)` でサイトへ渡す
  - `?name=` の値（前後の空白だけ除く。`+` は空白）が表にあれば `/pro/<slug>/`、無ければ（在籍者でない名前・表に無い名前・空・`?name=` 無し・ほかのクエリだけ）`/pro/`
  - 照合は完全一致（前の `jpml_pros.html` の部分一致の絞り込みは引き継がない。表記の揺れはコードで吸収せず、元のシートを直す、2026-11-01 の決定）
- 表: `workers/pros-redirect/data.json`（`{"slugs": {名前: slug}}`）。`scripts/generate_pro_pages.py` の `redirect_table()` が pro/ と一緒に毎回書く（`regenerate.py` の `pro_pages` の出力）。
  在籍者の今の名前と、「別名」の変換前のうち変換後が在籍者のもの（2026-11-01 の生成で 1,098名＋27件）
- `_redirects`・`_headers` は Worker の応答には当たらない（Static Assets の文書）。この Worker は 301 だけを返すので、`_headers` のセキュリティのヘッダは要らない

## デプロイと表の更新

- Workers Builds のプロジェクト `mj-pros-redirect`（Root directory `/workers/pros-redirect`）が、`cloudflare` への push でデプロイする
- 毎朝の `update-live-channel.yml` の再生成（`pro_pages`）で表が変わると `workers/pros-redirect/data.json` のコミットが入り、Build watch paths（下の P1 の4）で Worker がデプロイし直される。
  サイトの `mj` の Exclude には `workers/**` があるので（`docs/notes/cloudflare.md`、2026-10-06 の申告値）、表だけの変化で `mj` はビルドしない
- 簡略化: 表は pro/ と同じ流れで作るので、名前の変更・新しい在籍者は次の pro/ の生成までは `/pro/` へ送られる（`redirect_table()` の `簡略化:`）
- 301 は `Location` を `https://ryoei.pro` の絶対 URL に固定し（ルートは http の要求にも当たる）、`Cache-Control: max-age=86400` を付ける。期限の無い 301 はブラウザが持ち続け、表を直した後も古い行き先へ行くため

## 平野さんの手作業（P1）

**作る時機: pro/ の公開のマージ（`work/1101-prp-pub` → `cloudflare`）の後。** プロジェクトは本番のブランチ `cloudflare` の Root directory を読むので、
`workers/pros-redirect/` が `cloudflare` に入る前に作るとビルドが失敗する見込み。

マージから P1 が済むまでの間、`/jpml_pros.html` はこの Worker が無いので、今までどおり静的なページ（`jpml_pros.html` はまだ消さない。片付けは #645）が 200 で返る。
navbar・サイトマップ・`llms.txt` からは外れているので、新しい流入はほとんど無い見込み。**`jpml_pros.html` を消す（#645）のは P1 の後にする**（先に消すと、その間は 404）。

### P1: Workers Builds のプロジェクト `mj-pros-redirect` を作る

1. Workers & Pages → **Create application** → **Import a repository** の **Get started** → Git のアカウントを選び、リポジトリ `retroeater/mj` を選ぶ
2. 設定（mj-ask の B1 と同じ形）:
   - Project name: **`mj-pros-redirect`**（`wrangler.jsonc` の `name` と同じ。違うとビルドが失敗する）
   - Build command: 空
   - Deploy command: `npx wrangler deploy`（既定のまま）
   - Root directory（「Advanced settings」の「Path」）: `/workers/pros-redirect`
   - API token: 既存の `mj build token` を選ぶ（D1 などは使わないので、mj-ask の権限で足りる見込み。ルートを付けるので Zone の **Workers Routes : Edit** が ryoei.pro に効いていること）
   - プレビュー（Enable Preview Builds）が出ていれば OFF（`wrangler.jsonc` の `preview_urls` も `false`）
3. **Save and Deploy**。最初のビルドが走る
4. 作った Worker → Settings → Build → **Build watch paths** の Include を `workers/pros-redirect/**` の1つだけにする（既定の `*` を消し、保存されたことを画面で確かめる）
5. ビルドの結果（Deployments → View build history）を見る。成功なら、ログに `ryoei.pro/jpml_pros.html*` のルートが出る
6. My Profile → **API Tokens** の一覧で、`mj build token` が1本のまま（P1 で新しいトークンが増えていない）ことを見る（2026-11-30 の決定 E12。平野さんの目視の申告値として記録する）

### P1 の結果（2026-12-05）

平野さんが 2026-12-05 12:44〜13:02 JST に作った（申告値。ここからは検証できない）:

- プロジェクト `mj-pros-redirect`: Git `retroeater/mj`・Production branch `cloudflare`・Build command なし・Deploy command `npx wrangler deploy`・Root directory `/workers/pros-redirect`・Build watch paths の Include `workers/pros-redirect/**`・API token `mj build token`・Preview builds OFF・Variables なし。workers.dev の URL（Production・Preview）は両方 OFF
- 作るときに「`mj build token` に artifacts_read・artifacts_write が足りない」という注意が出たが、トークンは触らずに Deploy した（`docs/notes/cloudflare.md`「APIトークンの棚卸し」の「権限は手で絞らず触らないこと」）。ビルドは通り、転送は効いている
- Workers Observability は有効にしていない（2026-12-01 からの使用量に応じた課金のため）
- API Tokens は2本（`mj-builds-read`・`mj build token (Workers Builds)`）で、`mj build token` は1本のまま（E12）
- プロジェクトの Domains タブの「Custom Domains and Routes」は「No custom domains」で、ルートが見えなかった。それでも下の確かめで `ryoei.pro/jpml_pros.html*` の要求はこの Worker が返している（ルートが画面のどこに出るか〈ゾーンの Workers Routes など〉は未確認。API の読み取りの鍵がセッションに無い）

本番の確かめ（2026-12-05、Claude Code。`Mozilla/5.0 (mj-internal check)`）: 下の項目はすべて期待どおり（表は CHAT-1205-PRP-78 のログ）。
301 は `Cache-Control: max-age=86400` で、`_headers` のヘッダ（Content-Security-Policy など）が付かない（Worker の応答には `_headers` が当たらない）。`?name=` の名前を slug に替える表は Worker にしか無く、`_redirects` に `jpml_pros` の行は無いので、転送は `mj-pros-redirect` が返している

### P1 の後の確かめ（Claude Code、本番へ数件）

- `curl -sI 'https://ryoei.pro/jpml_pros.html'` が 301 で `Location: https://ryoei.pro/pro/`
- `?name=<在籍者>` が `/pro/<slug>/`、`?name=<表に無い名前>` が `/pro/`
- `curl -sI 'https://ryoei.pro/pro/'` など、ほかのパスが今までどおり 200（Worker が動いていない）
- `docs/notes/redirects.md`「棚卸しの対象」の `/jpml_pros.html` の「入れた日」を、301 が効き始めた日（P1 の日）に直す（仮の 2026-11-01 のままだと、効く前の0件の期間が判定に入る）
- `curl -sI 'https://ryoei.pro/jpml_pros.htmlx'` が今までどおり 404（ルートの `*` が拾い、Worker がサイトへ素通しにする道。5xx にならないこと）

## Workers の Spend limits との関係

- 上限に達したときの動き（止まる側に入る）は `docs/notes/cloudflare.md`「Workers の Spend limits」（E11）

## 転送の月次の集計（#568）

- `docs/notes/redirects.md`「棚卸しの対象」に `/jpml_pros.html` の行がある（2026-11-01 の決定）。`scripts/fetch_redirect_counts.py` はこの転送元のパスを数える（GraphQL の `clientRequestPath` はクエリを含まないので、`?name=` の違いはまとめて1つ）
- `scripts/tests/test_redirects_inventory.py` は、「仕組み」が Worker の行だけ `_redirects` との照合を外し、`workers/*/wrangler.jsonc` のルートが転送元に当たるかを確かめる
- 「入れた日」は P1 の日の 2026-12-05（判定できる日は入れた日の90日後の 2027-03-05）
- Worker が返した 301 が GraphQL の `httpRequestsAdaptiveGroups`（`edgeResponseStatus`）に出るかは、公式の文書に書かれていない。P1 の翌月の月次（2027-01-01）で確かめる（#568）

# CHAT-1208-PCR-10

- 着手日時: 2026-12-08
- 対象issue: #619, #668
- ブランチ: work/1208-pcr
- 着手時HEAD: 7ee18d9796

## 指示

【Claude作成】Claude Code 向け指示：#619 の1（CI の Python の依存をハッシュ付きの requirements にし、Dependabot の対象に pip を足す）を直し、#619・#668 を閉じる
Chat-Ref: CHAT-1208-PCR-10
マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる
貼る時機: いつでも（CHAT-1207-PCR-09 は cloudflare にマージ済み〈66816859c〉。12-08 の run-daily で分けた job の本番の動きを確かめ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-pcr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1208-pcr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#619 の1（CI の Python の依存を版の指定なしで入れている）を直す。setup-python の後の `pip install` をすべてハッシュ付きの requirements から `--require-hashes` で入れる形にし、版上げは Dependabot の pip の PR で回す。これで #619 の1・2が済むので、#619 と #668 を閉じる。

### 決定（2026-12-06・12-08、平野さん）
- 2026-12-06: #619 は2を先に（PCR-07・08 で済み）、1は PCR の `upsert-issue`・知らせの段の指示（PCR-09）のマージの後に直す
- 2026-12-08: 版上げは `.github/dependabot.yml` に pip を足して回す（案A）。action と同じく月1回・マイナー版とパッチ版だけ・`cooldown` 7日。2026-11-04 の「`.github/dependabot.yml` に pip を足すことはこの指示ではしない」（Pillow の指示）はこれで置き換える
- 2026-12-08: requirements のファイルの分け方（目的ごとか、まとめるか）・作り方（`pip-compile --generate-hashes` など）・部品 `.github/actions/setup-python` の入力の形は、Code が案を出してそのまま進める。既存の `scripts/requirements-ogp.txt` の形（Pillow、`--require-hashes`）にそろえる
- 2026-12-08: #619 の3（`assets/houou_ask.js` の `image.src = thumb`、参考）は直さずに閉じる。#668 は PCR-01〜09 で直し終わったので閉じる（2027-01-01 の run-monthly の確かめ〈fetch-gsc・fetch-redirect-counts〉はチャット側が予約とカレンダーで追う。PCR-09 で見送ったレビューの提案4件は #668 のコメントに残っている）
- マージは条件付きで承認する。次をすべて満たせば Code がそのまま cloudflare へマージする
  1. テスト（CLAUDE.md の Python・Node すべて）が全部通る（例外なし）
  2. setup-python の後の `pip install`（部品と全ワークフロー）が、すべてハッシュ付きの requirements から `--require-hashes` で入れる形になる。部品と全ワークフローを走査するテストで確かめ、直す前のコード（origin/cloudflare）では落ちる
  3. 変えたワークフローすべてで、作業ブランチを ref にした手動実行（書き込まない形）が success
  4. 入る版が今（直す前の実行で入っている版）と同じかそれ以上で、pip-audit（`security-check.yml`）の指摘が0件
  5. zizmor（`security-check.yml`）の指摘の件数（抑止を除く）が origin/cloudflare より増えない
  6. 差分が、requirements のファイル・`.github/dependabot.yml`・部品 `.github/actions/setup-python`・それを使うワークフローと直に `pip install` するワークフロー・テスト・説明の docs（`docs/notes/github-actions.md`・`docs/decisions/security.md`・このログ）だけ
  7. サブエージェントのレビューの指摘が残っていない

### 前提（チャット側。平野さんの決定ではない）
- `pip install` する所は、#619 の 2026-12-06 のコメント（CHAT-1206-MCE-01）によると、部品 `.github/actions/setup-python/action.yml` と、直に使う8本（update-sns-book・sync-yotei・regenerate-saikyo・regenerate-page・sync-dojo-calendar・update-live-channel・fetch-gsc・security-check）と check-assets。その後の PCR-01〜09 で行の位置が変わっている（要確認。`git grep` で洗い出し、表にしてから直す）
- `security-check.yml` が入れる道具（zizmor・pip-audit など）もハッシュ付きにする。道具の版上げも Dependabot の pip の対象に入る
- Python の版は setup-python v7.1.0 で入る 3.14 系（#619 のコメント）。ハッシュはその版と ubuntu の runner で入る wheel に合わせる（手元と CI で入る wheel が違うと `--require-hashes` で落ちるので、作るときに気を付ける）
- `.github/dependabot.yml` の今の形（`directories: ["/", "/.github/actions/*"]`、`cooldown: default-days: 7`、メジャー版を対象外）は `docs/decisions/security.md` の SEC-04 の行と `docs/notes/github-actions.md`「Dependabot」。pip の requirements のある場所を `directories` に入れる
- `regenerate-page.yml` は PRP の系列も触る。チャット側から PRP のチャットへ、この指示を出すことを伝えてある。未マージの PRP の作業ブランチとの重なりを特に確かめる
- `update-live-channel.yml` の手動実行は `apply`・`yotei_apply`・`calendar_apply` をすべて外す（docs/notes/live-channel-write.md「チャット側の指示」）。ほかの本も書かない入力で動かす
- 変えたワークフローが本番で初めて動くのは、翌朝 04:00 の run-daily、次の月曜 03:00 の run-weekly、2027-01-01 の run-monthly。チャット側が確かめる

## 手順
1. 確かめ: setup-python の後の `pip install` の所と、今入っている版（直す前の実行のログから）を表にする。未マージの work/ ブランチとの重なりを確かめる
2. 直す: requirements（ハッシュ付き）を作り、部品とワークフローを直し、`.github/dependabot.yml` に pip を足す。走査のテストを足す。`docs/notes/github-actions.md`（「Dependabot」の節の pip の行・部品の入力など、実物に合わせて）と `docs/decisions/security.md` に 2026-12-06・12-08 の決定を足す
3. 確かめてマージ: テスト、手動実行、pip-audit と zizmor の比べ、サブエージェントのレビューを行い、マージの条件をすべて満たせばマージする
4. 閉じる: マージの後、#619 に直したこと・マージの SHA・3を直さずに閉じる旨をコメントして閉じる。#668 に、PCR-01〜09 で直し終わったこと・2027-01-01 の run-monthly の確かめはチャット側が追うことをコメントして閉じる（どちらも本文・ラベルは変えない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 手順1の前提が実物と大きく食い違う（所が増える・減るのは表に書いて進めてよい）
- 他のセッションの着手中コメントが #619・#668 にある
- 未マージの work/ ブランチが、変えるファイルの同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く。外したものは走査のテストの例外として名前を挙げ、条件2は「例外は外したものだけ」と読む。このときは #619 を閉じない〉、全部が重なるときだけ止まる）
- ハッシュ付きにすると入る版が今より下がる、または入らない依存がある（名前と理由を書いて止まる）
- 手動実行の失敗: 今回の変更による失敗は止まる。外のサイト・API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。今回の変更と無関係な失敗は、原因をログに書いたうえで、マージの条件3は満たさないものとして判断待ちで止まる
- 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手順1の表、作った requirements の一覧と版、手動実行の run の URL、pip-audit と zizmor の件数（両方）、走査のテストの結果、マージの条件1〜7の成否、#619・#668 を閉じたかを書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-PCR-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし（`git log --all --grep CHAT-1208-PCR-10`）。`PCR` は最初の指示でない
- 0. 指示欄の末尾は指示文の最後の行（「不明な点があれば…この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #619・#668 は open。他セッションの着手中コメントなし。着手中コメント: #619（7498274344）・#668（7498274670）
- 作業ブランチ: リモートに無かったので origin/cloudflare（7ee18d979）から `git checkout -b work/1208-pcr origin/cloudflare`
- 未マージの work/ ブランチとの重なり（`git branch -r --no-merged origin/cloudflare` のうちログと決定だけでないもの）:
  - `work/1103-ryo5`: `fetch-x-posts.yml` に新しい job `ryoei-survey`（`packages: anthropic==1.7.0 google-auth requests` と `pip install --quiet --require-hashes -r scripts/requirements-ogp.txt`）を足す。今回変える既存の行（`fetch` の `packages:`）とは別の箇所。このブランチを入れるときは、新しい job の `packages:` が走査のテストで落ち、部品の `--require-hashes` で入らないので、`-r scripts/requirements-anthropic.txt` に直す必要がある
  - `work/1115-rsc-autowrite`（research-candidates.yml）・`work/1205-top`（check-assets.yml のコメント1行）・`work/1208-map`（convert-x-posts.yml の入力。作業中に cloudflare へ入った）: どれも pip の行とは別の箇所
  - docs/notes/github-actions.md を変えるブランチ（1103-ryo5・1208-map）は一覧の表の行で、今回の節とは別の箇所
  - 止まる条件には当たらない。外したものなし

### 手順1: pip install の所と、今入っている版

直す前（origin/cloudflare 7ee18d979）の pip install の所。#619 の 2026-12-06 のコメントの一覧から増減なし（行の位置だけ変わった）。部品 `setup-python` を使い `packages:` を渡す所が15、setup-python を直に使い `pip install` する所が10（うち1つは既にハッシュ付きの `requirements-ogp.txt`）。

| 所 | 直す前 | 直した後 |
|---|---|---|
| `.github/actions/setup-python/action.yml:35` | `pip install $PACKAGES` | `pip install --require-hashes $PACKAGES` |
| `check-image-links.yml:90,246,354`・`check-meibo.yml:77,168`・`check-saikyo-unregistered.yml:74`・`check-sheets-reader.yml:39`・`check-wayhome.yml:107`・`fetch-x-posts.yml:92`・`fetch-youtube.yml:66`・`sync-birthday-calendar.yml:78`（`packages:`） | `google-auth requests` | `-r scripts/requirements-google.txt` |
| `convert-x-posts.yml:116`・`research-candidates.yml:173`（`packages:`） | `anthropic==1.7.0 google-auth requests` | `-r scripts/requirements-anthropic.txt` |
| `fetch-redirect-counts.yml:106`（`packages:`） | `requests` | `-r scripts/requirements-requests.txt` |
| `check-assets.yml:197`・`fetch-gsc.yml:124`・`regenerate-saikyo.yml:88`・`sync-yotei.yml:104`・`update-live-channel.yml:231`・`update-sns-book.yml:86`・`regenerate-page.yml:163`（`--quiet`） | `pip install google-auth requests` | `pip install --require-hashes -r scripts/requirements-google.txt` |
| `sync-dojo-calendar.yml:108` | `pip install 'anthropic==1.7.0' google-auth requests` | `pip install --require-hashes -r scripts/requirements-anthropic.txt` |
| `security-check.yml:32` | `pip install --quiet zizmor==1.31.1 pip-audit==2.10.1` | `pip install --quiet --require-hashes -r scripts/requirements-security.txt` |
| `regenerate-page.yml:200` | `pip install --quiet --require-hashes -r scripts/requirements-ogp.txt` | 変えない |

今入っている版: 直す前の run-daily（47897268749、2026-12-07、Python 3.14.10）の17の job の `Successfully installed` から集めた。google-auth・requests の組は certifi 2026.11.20・cffi 2.1.1・charset_normalizer 3.5.3・cryptography 51.0.1・google-auth 2.63.3・idna 3.21・pyasn1 0.6.5・pyasn1-modules 0.4.2・pycparser 3.12・requests 2.34.2・urllib3 2.8.0（11件）。anthropic の組はそれに annotated-types 0.8.0・anthropic 1.7.0・anyio 4.16.0・docstring-parser 0.18.0・h11 0.16.0・httpcore2 2.18.1・httpx2 2.18.1・jiter 0.19.0・pydantic 2.14.4・pydantic-core 2.50.5・sniffio 1.3.1・truststore 0.10.5・typing-extensions 4.16.0・typing-inspection 0.4.5（計25件）。security-check と regenerate-page は `--quiet` で版がログに出ない（security-check の直接の依存は zizmor 1.31.1・pip-audit 2.10.1 で固定済み、依存の依存は毎回の最新）。

### 手順2: 直したもの

- 作った requirements（`scripts/` の下。`.assetsignore` で公開対象外。頭の4行に用途・直接の依存・作り方）。`uv pip compile --generate-hashes --no-annotate --no-header --python-version 3.14 --python-platform x86_64-manylinux_2_28` で、依存の依存も版と各版の全ファイルのハッシュを並べる（Dependabot が書き直すときの形に合わせる。`requirements-ogp.txt` は今のまま）

  | ファイル | 直接の依存 | 件数 | 版 |
  |---|---|---|---|
  | `requirements-google.txt` | google-auth・requests | 11 | 上の google-auth・requests の組と同じ |
  | `requirements-requests.txt` | requests | 5 | certifi 2026.11.20・charset-normalizer 3.5.3・idna 3.21・requests 2.34.2・urllib3 2.8.0 |
  | `requirements-anthropic.txt` | anthropic==1.7.0・google-auth・requests | 25 | 上の anthropic の組と同じ |
  | `requirements-security.txt` | zizmor==1.31.1・pip-audit==2.10.1 | 28 | zizmor 1.31.1・pip-audit 2.10.1 のほか boolean-py 5.0・cachecontrol 0.15.0・cyclonedx-python-lib 11.14.0・defusedxml 0.7.1・filelock 4.3.3・license-expression 30.4.4・markdown-it-py 4.3.0・mdurl 0.1.2・msgpack 1.2.4・packageurl-python 0.17.6・packaging 26.4・pip 26.3・pip-api 0.0.35・pip-requirements-parser 32.0.1・platformdirs 4.14.9・py-serializable 2.2.0・pygments 2.21.0・pyparsing 3.3.3・rich 15.0.0・sortedcontainers 2.4.0・tomli 2.5.0・tomli-w 1.2.0（requests の組の5件も） |

  入る版は直す前と同じ（下の手動実行の `Successfully installed` が直す前と同じ25件）。security の組は作った時点の PyPI の最新で、直す前の実行（毎回の最新）と同じかそれ以上
- 部品 `setup-python` の入力 `packages` は `-r scripts/requirements-<組>.txt` を受け、部品が `--require-hashes` を付ける（入力の名前を変えないのは、`scripts/ci_requirements.py` がワークフローの `packages:` と `pip install` の行の `-r <ファイル>` を読んで pip-audit の組を作るため。変えずに済む）
- `.github/dependabot.yml` に `package-ecosystem: pip`（`directories: ["/scripts"]`、`target-branch: cloudflare`、月1回、`cooldown` 7日、メジャー版を対象外）
- `security-check.yml` の実行サマリの見出しの道具の版を `$(zizmor --version)`・`$(pip-audit --version)` にした（Dependabot が版を上げると固定の文字が古くなるため）
- 走査のテスト `scripts/tests/test_pip_require_hashes.py`（新規）: ワークフローと部品の全部の `pip install` の行と `packages:` を走査し、`--require-hashes` と `-r <要件のファイル>` だけであること、要件のファイルの依存がすべて `==` とハッシュを持つこと、要件のファイルのディレクトリが dependabot.yml の pip の `directories` にあることを見る。`scripts/tests/test_ci_requirements.py` は版の行（`Pillow==13.0.0`・`requests`）に依らない形に直した（Dependabot の上げでテストが落ちないように）
- docs: `docs/notes/github-actions.md`（一覧の security-check の行・共通の部品の `setup-python`・「Dependabot」）、`docs/decisions/security.md`
- コミット: 2595323c4（成果物）・420a31ec2（docs）・2f712488d（レビュー1回目の直し）・3b5e036a0（docs）・a216e53cf（origin/cloudflare の取り込み。衝突なし。cloudflare 側で convert-x-posts.yml の入力が変わったので、その本は取り込んだ版で手動実行をやり直した）

### 手順3: 確かめ

#### テスト（条件1）

- `python3 -m unittest discover -s scripts/tests`: Ran 2794 tests OK（a216e53cf）
- `node --test .github/actions/upsert-issue/test/*.test.js .github/actions/worker-tests/test/*.test.js scripts/tests/js/*.test.js`: pass 77・fail 0
- `node --test workers/*/test/*.test.mjs`: pass 346・fail 0
- 手元の Python 3.13.18 と 3.14.6（uv）の venv に、5つの要件のファイルとも `pip install --require-hashes -r` で入った

#### 走査のテスト（条件2）

- 作業ブランチ: OK（25か所。部品1・`packages:` 15・`pip install` 9）。例外なし
- origin/cloudflare（7ee18d979）に新しいテストを入れて回すと2件 FAIL: pip install の所25のうち24（ハッシュ付きの `requirements-ogp.txt` の1つを除く全部）で72件の指摘（`--require-hashes` が無い・要件のファイルの外の依存）と、dependabot.yml の pip の `directories` が空

#### 手動実行（条件3）

書き込まない入力で、作業ブランチを ref にした（3b5e036a0。convert-x-posts と research-candidates は取り込みの後の a216e53cf）。どれも作業ブランチへのコミットは無かった（`git log HEAD..origin/work/1208-pcr` が空）。

起動の前に実行中の run を見た。22:43〜22:58 UTC の間、ほかのセッションの「候補の調べもの」（research-candidates、cloudflare）が約9分ごとに続けて動いていた（19:13 から queued のまま job の無い 47899610594 もある）。待つ上限の15分を超えたので、書き込まないこちらの実行は起動した。research-candidates だけは同じ concurrency の組で相手の待ちを押し出さないよう、相手の実行が無いのを見てから起動した（直前に相手が起動した 47943041412 の後に pending で待ち、終わってから動いた）。

| ワークフロー | 入力 | run | 結果 | pip の段（入った件数） |
|---|---|---|---|---|
| check-assets | なし | https://github.com/retroeater/mj/actions/runs/47939653053 | success | google 11 |
| check-image-links | dry_run=true | https://github.com/retroeater/mj/actions/runs/47939656088 | success | saikyo・check・sns_book とも google 11（gone_list は skipped） |
| check-meibo | dry_run=true | https://github.com/retroeater/mj/actions/runs/47939660259 | success | meibo・ampai とも google 11 |
| check-saikyo-unregistered | dry_run=true | https://github.com/retroeater/mj/actions/runs/47939663938 | success | google 11 |
| check-sheets-reader | なし | https://github.com/retroeater/mj/actions/runs/47939667772 | success | google 11 |
| check-wayhome | dry_run=true | https://github.com/retroeater/mj/actions/runs/47939671367 | success | google 11 |
| convert-x-posts | dry_run=true | https://github.com/retroeater/mj/actions/runs/47941631760 （取り込みの前 47939676017 も success） | success | anthropic 25 |
| fetch-gsc | commit=false | https://github.com/retroeater/mj/actions/runs/47939680100 | success | google 11（robots は skipped） |
| fetch-redirect-counts | dry_run=true | https://github.com/retroeater/mj/actions/runs/47939683933 | success | requests 5 |
| fetch-x-posts | dry_run=true | https://github.com/retroeater/mj/actions/runs/47939687443 | success | google 11 |
| fetch-youtube | （実行しない） | なし | — | 書き込まない入力を持たない（毎回作業ブランチへ push し、regenerate-page を all・wayhome で呼んで帰り道の知らせも書く） |
| regenerate-page | target_page=all・dry_run=true | https://github.com/retroeater/mj/actions/runs/47939691729 | success | google（`--quiet` で件数は出ない。段は success）。OGP の段は dry_run では動かない（今までも） |
| regenerate-saikyo | abema=check・regenerate=false | https://github.com/retroeater/mj/actions/runs/47939695372 | success | google 11 |
| research-candidates | dry_run=true（kind A） | https://github.com/retroeater/mj/actions/runs/47943067158 | success | anthropic 25 |
| security-check | なし | https://github.com/retroeater/mj/actions/runs/47939698960 | success | security（`--quiet`。段は success） |
| sync-birthday-calendar | apply=false | https://github.com/retroeater/mj/actions/runs/47939702555 | success | google 11 |
| sync-dojo-calendar | apply=false | https://github.com/retroeater/mj/actions/runs/47939705826 | success | anthropic 25 |
| sync-yotei | apply・calendar_apply=false | https://github.com/retroeater/mj/actions/runs/47939708790 | success | google 11 |
| update-live-channel | apply・yotei_apply・calendar_apply=false | https://github.com/retroeater/mj/actions/runs/47939712118 | success | update・yotei / sync とも google 11 |
| update-sns-book | mode=check・dry_run=true | https://github.com/retroeater/mj/actions/runs/47939715923 | success | google 11 |

- 入った版の和集合（全部の job の `Successfully installed`）は直す前の run-daily と同じ25件・同じ版
- fetch-youtube の代わりの確かめ: 変えたのは `packages:` の1行だけで、同じ部品・同じ入力（`-r scripts/requirements-google.txt`）が上の13の job で success。手元の Python 3.14.6 の venv にも同じファイルが `--require-hashes` で入った。ただし条件3（変えたワークフローすべての手動実行）は満たさない

#### pip-audit と zizmor（条件4・5）

| ref | run | zizmor（plain の最後の行） | 抑止を除く | pip-audit |
|---|---|---|---|---|
| work/1208-pcr（3b5e036a0） | https://github.com/retroeater/mj/actions/runs/47939698960 | 196 findings（114 suppressed）: low 80・medium 2 | 82 | No known vulnerabilities found |
| cloudflare（46e734b79） | https://github.com/retroeater/mj/actions/runs/47939719324 | 196 findings（114 suppressed）: low 80・medium 2 | 82 | No known vulnerabilities found |

- 作業ブランチの pip-audit の対象は、`scripts/ci_requirements.py` が要件のファイルから集めた49件（版付き）。手元の pip-audit 2.10.1 でも「No known vulnerabilities found」
- 手元の zizmor 1.31.1（`--offline`、抑止を除く）も origin/cloudflare 82・作業ブランチ 82

#### レビュー（条件7）

1回目（2595323c4・420a31ec2 の差分）:

| 指摘 | 扱い |
|---|---|
| 要修正: 走査の正規表現が `if …; then pip install`・`sudo pip`・`python3.14 -m pip` などを拾わず、`簡略化:` も無い | 直した（2f712488d。行のどこでも拾い、`echo`・`description:` の行を除く。`簡略化:` を足した） |
| 提案: `anthropic==1.7.0` は意図して固定（docs/decisions/dojo-guest.md）。Dependabot が 1.x のマイナー版の PR を出す見込み | docs に「公式文書と照らしてからマージ」と書いた（3b5e036a0）。`ignore` に足すかは「判断が必要なこと」 |
| 提案: 依存の依存も1件ずつ PR になり、同時5件まで | docs に書いた（3b5e036a0）。`groups` は決定（action と同じ）の外なので足さない |
| 提案: `requirements-ogp.txt` のハッシュが Dependabot で全ファイルの分に変わる見込み | docs の「初回の PR で確かめる」に足した（3b5e036a0） |
| 提案: 行継続や閉じない引用符で `shlex` が例外になり、行番号が出ない | 直した（2f712488d。読めない行として行番号付きで落とす） |
| 提案: 作り方の行に入力が無く再現できない | 直した（2f712488d。入力付きのコマンドにし、手元で4本とも同じ出力を再現） |

2回目（420a31ec2..3b5e036a0）: 要修正なし。提案4件は直さず、#619 にコメントで移した（実装に影響しない書き方の提案。docs/notes/self-review.md「収束」）

| 提案 | 扱い |
|---|---|
| `cd x && pip install … && echo ok` のように後ろにコマンドが続く行は、正しく書いても落ちる（落ちる側で見逃しではない） | 見送り（#619 のコメント） |
| `簡略化:` の行に次の一手が同じ行に無い。単引用符で囲んだ pip・値を別に取るオプション・`$PIP install` は拾わない | 見送り（#619 のコメント） |
| 作り方の行の版（zizmor・pip-audit・anthropic）が Dependabot の上げで古くなる | 見送り（#619 のコメント）。anthropic は「判断が必要なこと」 |
| `scripts/ci_requirements.py` は行頭の pip install しか拾わず、テストより狭い（今は全部の要件のファイルが pip-audit の対象に入っている） | 見送り（#619 のコメント。差分の範囲〈条件6〉の外） |

#### 差分の範囲（条件6）

`git diff --name-only origin/cloudflare...HEAD`: `.github/actions/setup-python/action.yml`・`.github/dependabot.yml`・ワークフロー21本・`scripts/requirements-{google,requests,anthropic,security}.txt`・`scripts/tests/test_ci_requirements.py`・`scripts/tests/test_pip_require_hashes.py`・`docs/notes/github-actions.md`・`docs/decisions/security.md`・このログ。範囲の中

- 見つけた食い違い（範囲の外なので直していない）: `docs/notes/security.md` の道具の表の pip-audit の行が「`requirements*.txt` が無いので」と書いている（今回 `scripts/requirements-*.txt` ができた。`ci_requirements.py` で集める手順はそのまま使える）。同じ表の zizmor・pip-audit の版も Dependabot の上げで古くなる

### マージの条件

| 条件 | 成否 | 根拠 |
|---|---|---|
| 1 テストが全部通る | 満たす | Python 2794 OK、Node 77・346 pass |
| 2 pip install がすべてハッシュ付きの requirements から `--require-hashes`、走査のテストが origin/cloudflare で落ちる | 満たす | 25か所すべて。origin/cloudflare で2件 FAIL |
| 3 変えたワークフローすべての手動実行（書き込まない形）が success | **満たさない** | 21本のうち fetch-youtube は書き込まない入力が無く、手動実行していない。ほかの20本は success |
| 4 入る版が今と同じかそれ以上、pip-audit の指摘0件 | 満たす | 25件とも同じ版。pip-audit は両方とも No known vulnerabilities found |
| 5 zizmor の件数が増えない | 満たす | 82 → 82 |
| 6 差分が範囲の中 | 満たす | 上の一覧 |
| 7 レビューの指摘が残っていない | 満たす | 2回目は要修正なし。提案は #619 へ移した |

条件3を満たさないので、マージしない（判断待ち）。#619・#668 は閉じない。

### 前の指示（CHAT-1207-PCR-09）の最終報告について

PCR-09 の最終報告では、mj-logs の raw に今回の版が写ったのを15分の待ちの中で確かめられないまま、2行目に URL を書いた（`_template.md` の規則では「写し待ち: <Chat-Ref>（理由）」と書くべきだった）。この指示の作業中（2026-12-07 23:3x UTC）に raw を見て、PCR-09 の最終の版（「マージの条件: 1〜8」の行）が写っていることを確かめた。

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-PCR-11
- ブランチ: work/1208-pcr
- ログ: https://github.com/retroeater/mj/blob/work/1208-pcr/docs/logs/CHAT-1208-PCR-10.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-pcr
- 確認用URL: なし（ワークフローと scripts/ だけでページは変わらない）
- マージ: 未（平野さんの判断待ち。条件3を満たさない）
- issue: #619（判断待ちのコメント。閉じない）・#668（判断待ちのコメント。閉じない）
- 判断が必要なこと:
  - マージの条件3: `fetch-youtube.yml` は書き込まない入力を持たず（毎回作業ブランチへ push し、regenerate-page を all・wayhome で呼んで帰り道の知らせも書く）、手動実行していない。変えたのは `packages:` の1行で、同じ部品・同じ入力が13の job の手動実行で success、手元の Python 3.14 でも入った（`## 経過`「手動実行」）。この代わりの確かめで条件3を満たしたとしてマージしてよいか。よければ、続きの指示でマージし、#619・#668 を閉じる（本番で初めて動くのは次の月曜 03:00 の run-weekly）
  - anthropic: SDK の版は意図して固定している（docs/decisions/dojo-guest.md）が、Dependabot は 1.x のマイナー版の上げの PR を出す（今は 1.7.0、PyPI には 1.17.0 まである見込み）。dependabot.yml の pip の `ignore` に `anthropic` を足して上げの PR を止めるか、PR を受けて公式文書と照らしてからマージするか（今の docs は後者で書いた）
  - `docs/notes/security.md` の道具の表の pip-audit の行（「`requirements*.txt` が無いので」）が古くなった。差分の範囲（条件6）の外なので直していない。マージの続きの指示で一緒に直してよいか
- 未確認の項目:
  - fetch-youtube の新しい行が実際に動く回（マージの後の最初の run-weekly、月曜 03:00）
  - 変えたワークフローの予約実行の初回（マージの後の 04:00 の run-daily、月曜 03:00 の run-weekly、2027-01-01 の run-monthly）。チャット側が確かめる
  - Dependabot の pip の初回の PR（マージの後の最初の月次）で、依存ごとに PR が出るか、`scripts/` の全部のファイルをまとめて書き換えるか、`requirements-ogp.txt` のハッシュの数が変わるか
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7505e340）: https://github.com/retroeater/mj-logs/tree/main/guide/7505e340

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5f222e2d.md

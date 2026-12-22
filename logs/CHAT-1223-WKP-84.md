# CHAT-1223-WKP-84

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-wkp-checkout
- 着手時HEAD: e8a13770f7

## 指示

【Claude作成】Claude Code 向け指示：ページの再生成とサイトマップの同期で、チェックアウトを軽くする（古い版の中身を取らない）

Chat-Ref: CHAT-1223-WKP-84

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-wkp-checkout を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-wkp-checkout の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-wkp-checkout を使う（origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
ページの再生成は、毎回リポジトリの全履歴を中身ごと取っていて、チェックアウトだけで約35秒かかる。履歴の一覧だけを取る形（部分クローン）にして、課金の分とマージ後の待ちを減らす（#564）。

### 決定（平野さん）
- 2026-12-23: 再生成のチェックアウトを軽くする案を採り、WKP の系列で行う（docs/decisions/automation.md の CHAT-1223-WKP-81 の節の「検討: 8 再生成のチェックアウトを部分クローンに」を置き換える）
- 2026-12-22: サイトマップの同期の空振りを減らす案を採る（同じ節の改善案20個への回答の15）

### 前提（チャット側。平野さんの決定ではない）
- 実測（REST。2026-12-21 以降の `regenerate-page.yml` の成功54回）: 段「リポジトリをチェックアウト」は中央値 35秒・最大 52秒。同じ全履歴でも `filter: blob:none` を付けた `check-assets.yml` は中央値 10秒・最大 17秒（58回）。`regenerate-page.yml` の実行は 12/15〜21 に129回（ほかに毎朝の運行などからの呼び出し）、`regenerate-sitemap.yml` は24回
- 見込み: 1回 約25秒、月 約 $1〜2（チャット側の概算）
- 今の作り（2026-12-23 に cloudflare で読んだ）:
  - `regenerate-page.yml` のジョブ `regenerate`: `fetch-depth: 0`・`persist-credentials: false`。履歴を使うのは、push の範囲の `git diff --name-only "$BEFORE" "$AFTER"`、`scripts/update_sitemap_lastmod.py --from-git` の `git log --name-only --no-renames`、`compare_ref` の `git worktree add`、push が拒否されたときの `git pull --rebase --autostash`（この段だけ資格情報を渡す）
  - `regenerate-sitemap.yml` のジョブ `sync`（`ubuntu-slim`）: `fetch-depth: 0` で資格情報は残る。`regenerate-page.yml` も起動する push かの判定は、チェックアウトと Python の用意の後にある
- 気をつける所（チャット側の見立て。実物で確かめる）:
  - 資格情報を残さないジョブでは、足りない中身を後から取りに行けず失敗する。`git diff --name-only` は名前の変更の判定（rename の検出）で古い中身を読むことがあるので、`--no-renames` を付ける形が考えられる（消したファイルと足したファイルの両方が出るので、対象が減ることは無い見込み）
  - `git worktree add` で `compare_ref` を展開するには、そのコミットの中身が要る。資格情報を渡して先に取る・その段だけ渡す、などの形を選ぶ。`persist-credentials: false` の決まり（#668）は崩さない（pip で入れたもの・生成の処理からトークンに届かない）
  - `fetch-redirect-counts.yml` には「blob:none にしない（commit-push の rebase が資格情報の無いまま中身を取りに行くため）」のコメントがある。再生成の rebase は資格情報を `-c` で渡しているが、子の処理まで届くかを確かめる
  - lastmod の導出が古い中身を読まないこと（読むなら結果が変わるか、失敗しうる）
- サイトマップの同期の空振りは、チェックアウトが軽くなって1分以内に収まれば、それ以上の仕組みは足さない（1回 $0.002 で、件数も少ない）。収まらなければ、任せる判定を Python の用意の前に移すなど、小さい直しだけを足す
- check-assets を60秒以内にする案は CHAT-1223-GHF-01（work/1223-ghf-check）が作業中なので、この指示では触らない

## 手順
1. 上の「今の作り」を実物で確かめ、食い違えば止まる。2つのワークフローのチェックアウトに `filter: blob:none` を付け、古い中身が要る所を直す。上の「気をつける所」を1つずつ、部分クローンの手元（資格情報なし）で確かめ、結果をログに表で書く。rebase の経路は、手元の仮のリポジトリでほかの push と競合させて確かめる
2. 作業ブランチで `regenerate-page.yml` を手動実行する: (a) `dry_run`・`compare_ref` を origin/cloudflare にして全ページ（`all`）を1回。生成物の違いが0件で、sitemap の lastmod も変わらないこと (b) `dry_run` なしで、差分の出ない小さいページ1つ。`regenerate-sitemap.yml` も1回動かす（どちらもコミットが出たら中身をログに書く。作業ブランチに生成物のコミットが残ったら、マージの前に取り除く方法を報告して止まる）。直す前と後の、チェックアウトの段とジョブの所要を表にする
3. push で起動する経路（`BEFORE`..`AFTER`）は作業ブランチの手動実行では通らないので、直近の cloudflare の push 3つの範囲で、直す前の全履歴と部分クローンの両方から「変わったファイル → 対象ページ」を出し、対象が同じか多いことを確かめる。説明のコメントと docs/notes（`git grep` で出た所）を直し、決定を docs/decisions/automation.md に書いて置き換えた行に印を付ける

## 止まる条件
- #564 に他セッションの着手中コメントがある（check-assets の所要を扱う CHAT-1223-GHF-01 は除く）
- 未マージの work/ ブランチが、2つのワークフローの同じ段か `scripts/update_sitemap_lastmod.py` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 生成物か sitemap の lastmod に、このコードの変更による違いが出る
- トークンを、pip・生成の処理から届く所に残さないと動かない（`regenerate-page.yml` を外し、`regenerate-sitemap.yml` だけで進めてよい。外した理由を報告に書く）
- チェックアウトの段が10秒以上縮まない（入れずに、測った値を報告に書いて止まる）
- 差分が、`.github/workflows/regenerate-page.yml`・`.github/workflows/regenerate-sitemap.yml`・`scripts/update_sitemap_lastmod.py`・`scripts/tests/`・docs/notes・docs/decisions・docs/logs の外に出る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- 外のサイト・API への一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。直す前と後のチェックアウトの所要と、戻し方（どの行を消せば元に戻るか）を書く
- マージは冒頭の「マージ:」の行のとおり。マージの後に最初に cloudflare で動いた `regenerate-page.yml`（push の経路）の結果を見て書く（15分で動かなければ「未確認の項目」に回す）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-84.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット・同名のブランチ: 無し。`## 指示` 欄の末尾は指示文の最後の行と一致
- #564 は open。他セッションの着手中は CHAT-1223-GHF-01（除く対象）だけ。未マージの `work/*` で、2つのワークフローと `scripts/update_sitemap_lastmod.py` を変えているものは無し
- 「今の作り」: 2つとも `fetch-depth: 0` で `filter` 無し、`regenerate` だけ `persist-credentials: false`。指示文と合っていた

### 部分クローンの手元での確かめ（資格情報なし）

手元に「資格情報が無いと 401 を返す git サーバー」を立て、cloudflare の先頭だけを置いて `--filter=blob:none` で取った（pack 121 MiB。全ブランチの全履歴は 652 MiB）。

| 所 | 今のままだと | 直した後 |
|---|---|---|
| push の範囲の `git diff --name-only`（再生成・同期の両方） | 改名のある範囲（2c212c7a67）で `fatal: could not fetch … from promisor remote`（終了コード 128）。改名の検出が消した側の中身を読む | `--no-renames` で成功（サーバーへの要求 0回）。一覧は全履歴の `--no-renames` と同じ |
| `compare_ref` の `git worktree add` | 300コミット前で同じ失敗（128） | `git worktree add` はやめ、依存を入れる前に2回目の `actions/checkout`（SHA を指定、資格情報を残さない）で取り出して `/tmp/base` へ移す（`-c` で渡す形も動いたが、レビューの後にやめた。下） |
| lastmod の導出（`--from-git`） | 直さなくてよい。要求 0回、2.3秒 | 全 lastmod を 2000-01-01 にしてから導出し、全履歴のクローンと 9本のサイトマップ・出力（3,758行）が同じ |
| `regenerate.py` の途中の出力の戻し（`TreeSnapshot`） | 直さなくてよい。変更・削除・追加の3つを戻せて、要求 0回（比べる側の作業ツリーでも） | — |
| `git diff --numstat HEAD`・未追跡の一覧 | 直さなくてよい。要求 0回 | — |
| push の段の `pull --rebase --autostash` | 直さなくてよい（下の表） | — |

rebase は、push の段のループをそのまま使い、相手が150コミット（4,810ファイル）進んだ状態で確かめた。`-c` の資格情報は子の git にも届く。

| 場合 | 結果 |
|---|---|
| 相手は別のファイル | 1回目の push が拒否 → rebase → push 成功。401 は 0回 |
| 同じファイルの離れた行＋未コミットの差 | 成功。合わせた中身が正しく、未コミットの差も戻った。401 は 0回 |
| 同じ行で衝突 | 今までどおり push せずに失敗（終了コード 1）。401 は 0回 |

`fetch-redirect-counts.yml` の「blob:none にしない」の理由（commit-push の rebase が資格情報の無いまま中身を取りに行く）は、`-c` で渡す今の commit-push の形なら起きないとみられるが、範囲外なので変えていない。

### 直したもの

- `regenerate-page.yml`: `filter: blob:none`、push の範囲の差分に `--no-renames`、比べる側を取り出す3段（コミットを決める・2回目のチェックアウト・作業ツリーの外へ移す。`compare_ref` のある `dry_run` だけ。依存を入れる前）
- `regenerate-sitemap.yml`: `filter: blob:none`、`--no-renames`、再生成に任せるかの判定を Python の用意の前へ
- テスト: `test_check_assets_scope.py` に4件。直す前のワークフローでは落ちる
- docs/notes の github-actions.md・sitemap-lastmod.md

### 対象ページの判定の比べ（全履歴・今の形 と 部分クローン・`--no-renames`）

cloudflare の直近の push 6つ（e8a13770f7 の前〜5485b70ea7）で、変わったファイルの件数も対象ページも同じ。このうち e8a13770f7..bf38b6cee8（1,105件）は対象11ページ、残りは対象なし。
改名のあるコミット b545ff9b53（scripts/lib）は、ファイルが92件→93件（改名の旧の名前が増える）で、対象はどちらも全ページ。

同期の判定の段は、ワークフローから抜いた中身を部分クローン（資格情報なし）で流した: 生成スクリプトを含む範囲→任せる、docs だけ→任せない、before が全0→任せない、手動→任せない、改名→任せる。

### レビュー（新しい文脈のサブエージェント、往復2回）

| 指摘 | 扱い |
|---|---|
| 1回目・直すべき: 比べる側の作業ツリーのためにトークンを渡す段は、github-actions.md の #668 の「トークンを受け取るのは push・pull の段だけ。例外なし」と合わない | 規則の側は変えず（ガイド文の規則の変更は「止めるもの」に当たる）、2回目の `actions/checkout` で取り出す形に替えた（2d49e43328） |
| 1回目・軽い: `test_push_credentials.py` に足した例外が、文字列の有無だけで広い | 例外ごと外した。ファイルは cloudflare と同じ（2d49e43328） |
| 1回目・軽い: `table.js` などを下のディレクトリへ改名し HTML も変えた push では、lastmod が週次の all まで直らない（直近400コミットに該当0） | 今ある制限と同じ種類。sitemap-lastmod.md に「改名を含む」を足した（2d49e43328） |
| 2回目: コード・検査・docs に直すべき指摘なし。今の形の Actions での実行が要る | 下の「手動実行」 |
| 2回目・軽い: 経過が前の形のまま | この版で直した |

### 取り込み

origin/cloudflare（3e59f2843a）を取り込み、docs/decisions/automation.md の2か所で CHAT-1223-GHF-01 の追記と衝突した。両立するので両方を残した（GHF-01 が先）。

- 改善案の行: GHF-01 の「7 … 採用」と「検討（採否は未決定）: 8 …／20 …」を残し、後ろの行に「→ 置き換え（8 だけ）: 2026-12-23（CHAT-1223-WKP-84）」を付けた
- 末尾の節: 「CHAT-1223-GHF-01、#564」の節の後に「CHAT-1223-WKP-84、#564」の節

### 手動実行（作業ブランチ）

| 実行 | 結果 |
|---|---|
| `regenerate-page.yml` `all`・`dry_run`・`compare_ref=origin/cloudflare`（51136743886） | success、差分なし（0件）。ただし新しい側の `pro_pages` は Sheets API の 429（ほかの再生成と重なった）で飛んだ |
| 同 `pro_pages` だけ（51138641682。飛んだ分のやり直し） | success、差分なし（0件）、429 は 0回 |
| 同 `rh_results`・`dry_run` なし（51140279916） | success、「変更なし」。コミットは出ていない（lastmod の段も通り、差分なし） |
| `regenerate-sitemap.yml`（51133216910・51133729161・51135024351） | 3回とも success、「変更なし」。コミットは出ていない |

- 前の形で起動した `all`（51133210574）は、結果を見ずに取り消した。18:11〜18:22 UTC に、この `all` と cloudflare・ほかの系列の再生成が重なり、Sheets API の1分あたりの読み取りの上限（429）を取り合った。
  同じ時間の cloudflare の push の再生成（51132657339、別の系列のマージ）は `ask_data` を飛ばして失敗しており、この `all` も一因とみられる。以後は、ほかの再生成が動いていないのを見てから起動した
- 比べる側の生成は `pro_pages` で167秒と長いが、変更前の別ブランチの同じ実行（51132897596）も191秒で、この変更によるものではない

### 所要（直す前と後）

| | チェックアウトの段 | ジョブ全体 |
|---|---|---|
| `regenerate` 直す前（直近14回） | 27〜40秒 | — |
| `regenerate` 直した後（4回） | 10〜11秒 | `rh_results` 30秒（直す前の近い例: `title_pages` 61秒。対象が違うので目安） |
| `compare_ref` の比べる側の取り出し（直した後だけ） | 8〜10秒 | 比べる回は合計18〜21秒で、直す前より短い |
| `sync` 直す前（`ubuntu-slim` の8回） | 45〜112秒 | 69〜186秒 |
| `sync` 直した後（3回。どれも任せない回） | 11〜20秒 | 44〜74秒 |

push で起動した `sync` の直近25回のうち24回は「再生成に任せて何もしない」回だった。直した後のこの回は Python の用意（21〜58秒）も飛ぶので、チェックアウトと判定だけになる（作業ブランチでは push の経路を通せないため、段の中身を手元で流して確かめた）。

### 戻し方

- 2つのワークフローの `filter: blob:none` の行（とその上のコメント）を消せば、全履歴の中身を取る前の形に戻る。`--no-renames`・比べる側の2回目のチェックアウト・判定の並びは、そのままで動く（`test_check_assets_scope.py` の `test_checkout_is_blobless` も消す）

2回目の取り込みでも同じ文書の末尾で CHAT-1223-AUT-02・AUT-03 の節と衝突し、同じ形で両方を残した（AUT の2節が先、「CHAT-1223-WKP-84、#564」の節が後）。

### マージとその後

- テスト全件 OK（取り込み前後とも。3,968件）、check-assets は 2c12047030 で success。cloudflare へ push（`4c887ce55e..2c12047030`）。Workers Builds は `mj`・`mj-ask` とも success
- このマージ自体は再生成の対象の変更を含まず、起動しなかった。マージの後に最初に動いた push の再生成（51143896634、別の系列のマージ、範囲 3dfa696a5f..d4f3d3fedf）は success。チェックアウト10秒、範囲の差分から19ページを作り直して「変更なし」、ジョブ81秒
- 同じ push の `sync`（51143896582、再生成に任せる回）は success、チェックアウト22秒、ジョブ29秒（直す前の任せる回は69〜186秒）

## 報告

- 状態: 完了
- ブランチ: work/1223-wkp-checkout
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-WKP-84.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-wkp-checkout
- 確認用URL: なし（ページの見た目・生成物は変わらない）
- マージ: 済（2c12047030）
- issue: #564
- 判断が必要なこと: なし
- 未確認の項目:
  - 結果: 再生成のチェックアウトは 27〜40秒 → 10〜11秒。サイトマップの同期は 45〜112秒 → 11〜22秒で、再生成に任せる回のジョブ全体は 69〜186秒 → 29秒。生成物の差は全ページで 0件
  - 戻し方: `regenerate-page.yml`・`regenerate-sitemap.yml` の `filter: blob:none` の行を消す（検査 `test_checkout_is_blobless` も消す）。ほかの直しは残しても動く
  - 本番でまだ通っていない経路: 再生成の push が拒否されて rebase する回と、同期の push が拒否されて計算し直す回。rebase は手元の仮のリポジトリで競合させて確かめた。同期の計算し直しは、手元では資格情報付きの `git fetch` まで（`git reset --hard` は hook で止まる）
  - 任せない回の同期は 44〜74秒で、1分を超えることがある。push で起動した25回中1回なので、仕組みは足していない（仮置き: このまま／ほかの案: Python の用意をやめてランナーの python3 を使う／戻し方: 変更なし）
  - 18:11〜18:22 UTC に、この指示の `all` の手動実行がほかの再生成と重なり、Sheets API の読み取りの上限を取り合った。cloudflare の再生成（51132657339）が `ask_data` を飛ばして失敗した一因とみられる。その後の cloudflare の再生成（51143896634）で `ask_data` は作り直され、差分は無かった
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3dfa696a）: https://github.com/retroeater/mj-logs/tree/main/guide/3dfa696a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

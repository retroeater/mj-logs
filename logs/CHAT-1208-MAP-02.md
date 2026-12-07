# CHAT-1208-MAP-02

- 着手日時: 2026-12-08
- 対象issue: #723
- ブランチ: work/1208-map
- 着手時HEAD: 3c37dbe2ef

## 指示

【Claude作成】Claude Code 向け指示：#723 Resolution API を1件呼んで確かめ、【2】【3】の対象の行を数え、書き込まない試しで案1・案3 の効果を測る Chat-Ref: CHAT-1208-MAP-02 マージ: 判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-map を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-map の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-map を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#723（log/ で Google マップの URL・店名から place_id を引く）の実装の1本目。Maps Experience agent tools の Resolution API を呼ぶコードと、書き込まない手動実行の入口を作業ブランチに作り、(1) API が今の鍵で通ること (2) 案1 の対象の行の数 (3) 案1・案3 の効果、を実測して報告する。シートへの書き込みとマージは、この指示では行わない（数を見て平野さんが決める）。
決定（2026-12-08、平野さん）

* Resolution API を呼ぶ API キーは、今の Places の鍵を使い回す（鍵の API の制限に Maps Experience agent tools を足す。別の鍵・別の Secret は作らない）
* 平野さんは 2026-12-08 に、Google Cloud のプロジェクトで Maps Experience agent tools の API を有効にし、今の鍵の API の制限に足した、と答えた（チャット側は鍵の編集の画面の写真で、選択中の API が「Maps Experience agent tools」と「Places API (New)」の2個、アプリケーションの制限が「なし」であるのを見た。保存が効いたかは手順1の呼び出しで確かめる）

前提（チャット側。平野さんの決定ではない）

* 調べの結果は CHAT-1207-MAP-01 のログの `## 経過`「手順2」の各節と #723 の本文に従う（endpoint・認証のヘッダ・1リクエストの項目の上限・1分あたりの上限・受ける URL の形・応答の形）。値はここに写さない
* 今の Places の呼び出しは `scripts/convert_x_posts.py`（`Places.find()`・`places_call()`・`PLACES_KEY_ENV`）で、Secret は `convert-x-posts.yml`・`run-daily.yml`・`run-monthly.yml` が渡す（CHAT-1207-MAP-01 のログ「手順1 (b)」。行番号は実物で確かめる）
* 手動実行の入口は、既にある `convert-x-posts.yml` に、書き込まない mode を足す形を考えている（新しいワークフローのファイルは、cloudflare に入るまで手動実行できない見込みのため）。実物に合わせて変えてよい。`convert-x-posts.yml` を呼ぶ側（`uses:`・schedule・`workflow_dispatch`）は手順1の前に `git grep` で洗い、既定の mode と run-daily・run-monthly からの呼ばれ方の振る舞いを変えない
* 案2（チャット側が地図の URL から place_id を手で組み立てる手順の置き換え）のために、同じ入口で、入力に渡した Google マップの URL（複数可）の place_id を run のログに出せるようにする。docs/notes/log-page.md の手順の書き換えは、マージの指示で行う（この指示では変えない）
* 再試行（時間切れ・5xx）と、上限のエラー（429）で書かずに止まる形は、今の `places_call()` の作りにそろえる（要確認）
* 割り当て: Resolution の呼び出しが、Places の SearchTextRequest の1日の割り当て（docs/notes/google-cloud.md「割り当て（Places API (New)）」）に数えられるかは公式の文書に無い。Code からは割り当ての画面を見られないので、手順1の呼び出しの回数と時刻（UTC）をログに書き、平野さんが画面で増えた行を見る

手順

1. #723 に着手中のコメントを書く。Resolution API を呼ぶコードと、書き込まない手動実行の mode を作業ブランチに作り（テストを足す）、作業ブランチを ref にした手動実行で、resolveMapsUrls を1件・resolveNames を1件だけ呼ぶ。対象は本番の `log/search.json` にある店から選ぶ（place_id が分かっている店の Google マップの URL と、その店名＋駅）。HTTP の状態・返った place_id が今の place_id と同じか・`confidence` をログの `## 経過` に書く。あわせて、`goo.gl/maps/...` の形の URL が【2】にあれば1件当てて、解決するかを書く（無ければ「対象なし」）。通らなければ（403 など）、応答の本文の理由を書いて止まる
2. 同じ mode で【2】【3】を読み（`merged_rows()` と同じ重ね方）、次を数えて表にする。スプレッドシートには書かない
   * 「店URL」が旧共有リンク（`maps.app.goo.gl`・`goo.gl`）の行: place_id の有無 ×「表示」Y・N・空 × 判定ごとの数と、投稿 ID・日付・店名の一覧（全件）
   * place_id が空の行: 店名の有無 ×「表示」× 判定 × 要確認の理由ごとの数と、投稿 ID・日付・店名・理由の一覧（全件）
3. 効果を測る（書き込まない）。結果は行ごとの表（投稿 ID・店名・今の place_id・返った place_id・`confidence`・判定）で全件書く
   * 案1: 手順2 の旧共有リンクの行を resolveMapsUrls に当て、「解決した・しなかった」と、place_id のある行では「今の place_id と同じ・違う」を数える
   * 案3: place_id が空で店名のある行（常設 issue #679 に出ている投稿を含む）を、店名＋駅で resolveNames に当て、「Text Search では取れなかったが取れた」数を数える。取れた行は、返った place_id の店が投稿の店と合うかを判定できないので「候補」として書く（正しいかは平野さんが見る）
   * 比べるために、今の place_id のある行から 20件を選んで（選び方をログに書く。チェーン店を 5件以上含める、#678）resolveNames に当て、今の place_id と同じになる割合を出す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* #723 が open でない、他セッションの着手中コメントがある
* 手順1の呼び出しが通らない（応答の理由を書いて止まる。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
* 手順2で読んだ【2】の行数が、同じ実行をもう1回行って変わる（件数を書いて止まる）
* Resolution API の呼び出しが、この指示の合計で 200リクエストを超える見込みになった（1リクエストに複数の項目を入れてまとめる。超えるなら対象の数を書いて止まる）
* スプレッドシートへ書き込む処理を動かす必要が出た（この指示では書かない）
* 既定の mode・run-daily・run-monthly からの呼ばれ方の振る舞いが変わる差分になる
* 未マージの work/ ブランチが `scripts/convert_x_posts.py`・`.github/workflows/convert-x-posts.yml` の同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 手順3まで済んだら、マージせずに判断待ちで止まる。「判断が必要なこと」に、案1 の対象の数と解決した数、案3 で新しく取れた数、比べの一致の割合、手順1の呼び出しの回数と時刻（UTC）を書く

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-MAP-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-08 JST）

- 0.: 「指示」欄の末尾の行は指示文の最後の行と一致した
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4つとも有る（指示文では1行目の題と同じ行に続けて書かれている。貼られた形のまま「指示」欄に写した）
- Chat-Ref の重複: `git log --all --grep=CHAT-1208-MAP-02` と `docs/logs/CHAT-1208-MAP-*.md` の追加の履歴は0件（`MAP` は同じセッションの CHAT-1207-MAP-01 で使ったもので、最初の指示ではない）
- CLAUDE.md: `git log HEAD..origin/cloudflare -- CLAUDE.md` は0件
- #723: open。コメントは0件（他セッションの着手中は無い）。着手中のコメントを書いた（https://github.com/retroeater/mj/issues/723#issuecomment-7489237426 ）
- 作業ブランチ: `work/1208-map` はローカル・リモートとも無かったので `git checkout -b work/1208-map origin/cloudflare`（着手時の HEAD 3c37dbe2ef）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）と cloudflare の差に `scripts/convert_x_posts.py`・`.github/workflows/convert-x-posts.yml`・`scripts/tests/test_convert_x_posts.py` は無い（重なりなし）
- `convert-x-posts.yml` を呼ぶ側（`git grep`）: `run-daily.yml:186`（`uses:`、mode all）・`run-monthly.yml:80`（`uses:`、mode closed）だけ。schedule は持たない。`research-candidates.yml:162` はコメントの言及だけ
- docs/notes/github-actions.md「ワークフローを変更したとき」を読んだ。今回は既存のワークフローの変更なので、作業ブランチを ref にした手動実行ができる（新規のワークフローの 404 の制約は当たらない）

### 作ったもの（コミット e57f9c138a）

- `scripts/convert_x_posts.py` に mode `resolve`（書き込まない）を足した
  - `Resolver`: `POST https://mapstools.googleapis.com/v1:resolveMapsUrls`・`v1:resolveNames` を 20件ずつ呼ぶ。鍵は今の `GOOGLE_PLACES_API_KEY`（`X-Goog-Api-Key`）。resolveNames は `regionCode: JP`。要求の間を 0.2秒あける。1回の実行の上限 `RESOLVE_MAX_REQUESTS = 150`
  - 失敗の扱い: 接続の失敗は1回だけ繰り返し、HTTP の失敗（429・5xx を含む）は止める（`place_status()` と同じ）。出すのは HTTP の状態・`status`・`details` の `reason` だけ（`message` はプロジェクトの番号を含みうるので出さない）。1件でも形の悪い項目があると全体が 400 になる（文書）ので、2件以上の 400 は1件ずつ呼び直す。項目ごとの失敗（`failedRequests` の code）は数えるだけで繰り返さない（`簡略化:` のコメント）
  - `--resolve-scope`: `inputs`（入力の URL・名前と、【2】の goo.gl/maps の形の1件）・`count`（【2】【3】を数えるだけ、API を呼ばない）・`measure`（数えて当てる）。`--apply` が無ければ API を呼ばず予定の回数だけ出す
  - 【2】【3】の重ね方は `overlaid_rows()`（`lib/log_rows.py` の `merged_rows()` と同じ「【3】の空でないセルが上書き」で、判定・表示で絞らない）。共有の `lib/log_rows.py` は変えていない
- `.github/workflows/convert-x-posts.yml`: `workflow_dispatch` の mode の選択肢に `resolve` と、入力 `resolve_scope`・`resolve_urls`・`resolve_names` を足し、mode が resolve のときだけ引数に渡す。`workflow_call`（run-daily・run-monthly）の入力・既定の mode（all）・issue の出力のステップは変えていない
- テスト: `scripts/tests/test_convert_x_posts.py` の `ResolveTest`（14件）。`python3 -m unittest discover -s scripts/tests` は 2,759件 OK
- 前提との食い違い: 「再試行（時間切れ・5xx）…は今の `places_call()` の作りにそろえる」とあったが、実物の `places_call()` は繰り返さず、Place Details の `place_status()` が接続の失敗だけを1回繰り返し、HTTP の失敗（5xx を含む）は繰り返さない。実物（`place_status()`）にそろえた

### 手順1: 1件ずつ呼ぶ（run 47871800725、success）

- 起動前の確かめ: 実行中・待ちの run は「公開対象の検査」2本（work/1208-map・work/1207-prp）だけで、スプレッドシートを読み書きする run は無かった（2026-12-07 16:52 UTC）。この mode は【1】【2】【3】と SNS ブックを読むだけ（Sheets API は values.get 6回など、合計 7回）
- 入力（`dry_run` false・`resolve_scope` inputs）:
  - URL: 本番の `log/search.json` の店「喜山飯店」（駅 芦花公園、place_id `ChIJ4aWLlWiMGGARkfA23FBx8gk`、店名が1店だけの店）。docs/notes/log-page.md の16進の手順を逆にたどって place_id から `0x60188c68958ba5e1:0x9f27150dc36f091` を出し、`https://www.google.com/maps/place/%E5%96%9C%E5%B1%B1%E9%A3%AF%E5%BA%97/data=!4m2!3m1!1s0x60188c68958ba5e1:0x9f27150dc36f091`（文書の「Standard place URL」の形）にした
  - 名前: `喜山飯店 芦花公園駅`

| メソッド | HTTP | 返った place_id | 今の place_id と | confidence |
|---|---|---|---|---|
| resolveMapsUrls | 200（例外なく応答を読めた） | ChIJ4aWLlWiMGGARkfA23FBx8gk | 同じ | （応答に無い。resolveMapsUrls は confidence を返さない） |
| resolveNames | 200 | ChIJ4aWLlWiMGGARkfA23FBx8gk | 同じ | MEDIUM |

- 呼んだ回数と時刻: **2回**（resolveMapsUrls 1件・resolveNames 1件、どちらも **2026-12-07 16:52:57 UTC**＝2026-12-08 01:52:57 JST）。平野さんが Google Cloud の割り当ての画面で、増えたのが Maps Experience agent tools の行か Places の SearchTextRequest の行かを見る
- `goo.gl/maps/...` の形の URL: 【2】（【3】を重ねた後、2,964行）に**対象なし**
- 鍵の制限への追加が効いていること（403 にならないこと）を確かめた

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bb17cf32）: https://github.com/retroeater/mj-logs/tree/main/guide/bb17cf32

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb17cf32/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb17cf32/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb17cf32/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb17cf32/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb17cf32/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb17cf32/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3c37dbe2.md

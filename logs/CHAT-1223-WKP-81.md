# CHAT-1223-WKP-81

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-wkp-photo
- 着手時HEAD: 6074bfd207

## 指示

【Claude作成】Claude Code 向け指示：番組のページで、写真が読めない人がいても生成を止めず、頭の1字の丸で出して最後にジョブを失敗にする

Chat-Ref: CHAT-1223-WKP-81

マージ: 承認済み（チャットで。条件つき。条件は「止まる条件」の「マージの条件」）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-wkp-photo を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-wkp-photo の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-wkp-photo を使う（origin/cloudflare から新しく作る。取り下げた CHAT-1223-WKP-79 の work/1223-wkp は使わない）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手1人の X の写真が無い・読めないだけで、帰り道・Mつく・プロテスト・女流勉強会の一覧と各話の更新が全部止まるのをなくす（#564）。写真の欠けに気づけることは保つ。

### 決定（2026-12-23、平野さん）
- 写真が無い・読めない人は、名前の頭の1字の丸で出し、ページの生成と更新は進める。生成を止める今の決定（docs/decisions/wayhome.md の 2026-10-10・2026-10-15〈CHAT-1015-MTK-12〉、docs/decisions/mtsuku.md の同じ趣旨の行）を置き換える。ジョブは最後に失敗で終わらせ、今までどおり通知が届くようにする
- この指示は、マージの条件をすべて満たせば Code が cloudflare へマージしてよい
- `ubuntu-slim` への移行は CHAT-1222-SLM-01 に一本化し、CHAT-1223-WKP-79 は取り下げる
- GitHub の Actions の予算（「Stop usage」で止まる額）は、2027-01-01 に $50 にする。使用量の目標は月 $30 のまま。docs/decisions/automation.md の CHAT-1211-WKP-47・CHAT-1219-WKP-71 の節の「1/1 に $30 に戻す」「月 $50 に上げる案は採らない」を置き換える
- Actions のワークフローの改善案20個（2026-12-22 に提示）への回答:
  - 採用: 1 軽いジョブを `ubuntu-slim` へ（SLM-01 で行う）／2 朝の報告に請求の見込みと上限に届く日／3 この指示／4 `timeout-minutes` の無いジョブに付ける／5 research-candidates も `ubuntu-slim` へ／6 朝の報告の所要時間の誤報（CHAT-1223-AUT-01）／9 全ページの dry_run を関係するページに絞る入力／11 security-check を月1回（CHAT-1222-SIM-01）／12 docs/notes/github-actions.md の一覧表を短くする／14 同期の件数を status.md に出す（#742）／15 サイトマップの同期の空振りを減らす／16 道場部の同期の再試行の間隔（#503）
  - 検討（採否は未決定）: 7 check-assets を60秒以内に／8 再生成のチェックアウトを部分クローンに／20 静的な鍵を ID 連携に（#430）
  - 13 採否待ちの件数を朝の報告に（#700）: AUT の系列で作る
  - 保留: 17 マージ直後の再生成を減らす
  - 見送り: 18 再生成の差分をコード由来とデータ由来に分ける（#456）／19 `actionlint` での検査

### 前提（チャット側。平野さんの決定ではない）
- 改善案の10（名簿に無い在籍者を生成の前に知らせる）は、2026-12-22 に採用の回答をもらった後、チャット側が取り下げた（毎朝の確認を足しても生成と同じ 04:00 の運行の中で、先に知らせることにならないため。平野さんに伝えた）
- 今の作り（cloudflare 04cc187 で読んだ）:
  - `scripts/lib/wayhome.py` の `photo_problems()` が理由の一覧を返し、`check_player_photos()` が ValueError で止める（`generate_video_wayhome.py`・`generate_wayhome_episodes.py`）。`scripts/lib/mtsuku.py`・`exam.py`・`study.py` の `prepare()` は `photo_problems()` の結果をほかの止まる理由と同じ `problems` に足して止める
  - `player_photo_html()`・`card_photo_html()` は、写真の URL が空なら頭の1字を出す。SNS ブックがまだ取っていない人（`sns.x_pending()`）は、今も止めずにこの形で出る
  - `study.py` の生徒は、`student_photo_reasons()` で写真を外して止めない。同じ形を使えるか見る
  - 公開した後に写真が読めなくなったときは、ページの JS が `data-initial` から同じ丸にする（#783）
  - 本番の生成で写真が理由で止まったのは、2026-10-16 以降で4回（11/24 の 404 が1回、12/21 の「SNS ブックに URL が無い」が3回。12/21 は取り直しのために SNS ブックのセルを消していた間）
- チャット側の判断:
  - 対象は、同じ `photo_problems()` を使う4つの番組すべて（女流勉強会は講師・MC。生徒は今のまま）
  - 止めるのをやめるのは写真の理由だけ。登録が無い人・動画 ID の重複・サムネイルなど、ほかの止まる理由は今のまま止める
  - 写真を外して丸にするのは、URL が無い・既定のアイコン・HTTP 404・410 のとき。それ以外（429・5xx・時間切れなど一時的かもしれないもの）は、URL を残したまま出して知らせる（一時の失敗で生成物が揺れないように。読めなければページの JS が丸にする）。接続の失敗で例外になる道筋も同じ扱いにする
  - 知らせ方の案: 生成が「写真が読めない」を regenerate.py に伝え、`regenerate-page.yml` の最後に段を足して、コミット・push の後でジョブを失敗にする（段「選手別のOGP画像の字体とPillowの取得失敗を報告」〈CHAT-1222-WKP-77〉と同じ考え）。dry_run と check では失敗にせず警告の注釈にする（#635）。ページを飛ばした扱い（終了コード 3）にはしない（飛ばすと今と同じでコミットされない）。実物に合わなければ、同じ目的の別の形を選んでよい
  - `--check` では、写真の理由を「止まる」から「警告」に移す
- `regenerate-page.yml` を呼ぶのは fetch-youtube・import-houou-ampai・regenerate-saikyo・update-live-channel・update-sns-book・run-daily（logpage）の `workflow_call`、push、手動実行（`git grep` で確かめた）。足す段はどの呼ばれ方でも動く形にする
- `scripts/lib/` を変えるので、マージの後に全ページの再生成が走る。生成物に出る差は、マージまでのシートの変更によるもの（見込み）
- 女流勉強会は公開の作業（#576、JBK の系列）が 2026-12-23 ごろに動く。`scripts/lib/study.py` が重なりうる
- テストの置き場所: `scripts/tests/test_wayhome_player_links.py`・`test_wayhome_check.py`・`test_sns.py`・`test_mtsuku.py`・`test_exam.py`・`test_study.py`・`test_regenerate.py`・`test_workflow_failures.py`

## 手順
1. 上の前提を実物で確かめ、食い違えば止まる。写真の理由だけを「止める」から「丸で出して知らせる」に変え、最後にジョブを失敗にする段を足す。今の決定を説明しているコメント・docstring・docs/notes（番組の4文書・docs/notes/sns-book.md・docs/notes/github-actions.md など、`git grep` で出た所すべて）を直す
2. 検査を足す: URL が無い・既定のアイコン・404 は丸で出て生成が続く／429・5xx・接続の失敗は URL を残して知らせる／登録が無い人は今までどおり止まる／最後の段が失敗で終わり、dry_run と check では失敗にならない。足した検査が、直す前のコードで落ちることを確かめる。作業ブランチで `regenerate-page.yml` を、`target_page` に `video_wayhome wayhome_episodes mtsuku mtsuku_episodes exam exam_episodes study study_episodes`、`dry_run` を真、`compare_ref` を cloudflare にして手動実行し、生成物の違いを見る
3. 記録: 上の「決定」を docs/decisions の分野ごと（番組は wayhome.md・mtsuku.md・exam.md・study.md のうち置き換える行のあるもの、Actions は automation.md）に書き、置き換えた行に印を付ける。docs/notes/github-actions.md の予算の行に「2027-01-01 から $50（目標は月 $30）」を足す。docs/logs/CHAT-1223-WKP-79.md の状態を「完了」に、「判断が必要なこと」を「なし（回答: 2026-12-23、取り下げて SLM-01 に一本化。足りない分は SLM-01 の後の指示で行う）」に直す

## 止まる条件
- #564 に他セッションの着手中コメントがある（判断待ちの報告が済んだ CHAT-1222-SLM-01 は除く）
- 未マージの work/ ブランチが、`photo_problems()`・`check_player_photos()`・4つの `prepare()` の写真の行・`regenerate-page.yml` の最後の報告の段を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- マージの条件（1つでも満たさなければ、マージせずに判断待ちで止まる）:
  1. テストがすべて通る（Python・ページの JS）。check-assets の手動実行が success
  2. 手順2の手動実行が success で、compare_ref との生成物の違いが0件（今のデータに写真の欠けた人がいて違いが出るときは、違いがその人の写真だけであることを確かめたうえで、マージせずに止まる）
  3. レビューで直すべき指摘が残っていない
  4. 差分が、`scripts/lib/` の wayhome・mtsuku・exam・study、それを呼ぶ生成スクリプト、`scripts/regenerate.py`、`scripts/regen_annotations.py`、`.github/workflows/regenerate-page.yml`、`scripts/tests/`、docs/notes・docs/decisions・docs/logs だけ（生成物・CSS・ページの JS は変えない）
- 外のサイト・API への一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。写真が欠けた日に、ページ・ジョブ・通知がそれぞれどう見えるかを1行ずつ書く
- マージは冒頭の「マージ:」の行のとおり。本番の反映は15分で見えなければ「未確認の項目」に回す
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-81.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 「指示」欄は貼られた原文から写し、末尾が最後の行と一致した。雛形の行に欠けは無い。同じ Chat-Ref のコミットは0件
- #564 は open。CHAT-1223-SLM-02 の着手中には 16:24Z に完了のコメントがあり、ほかに着手中は無い（SLM-01 の `ubuntu-slim` への切り替えは cloudflare にマージ済み）
- 未マージの work/ ブランチで同じ箇所を変えるものは無い。同じファイルの別の箇所: work/1223-aiv（`lib/wayhome.py` の `card_photo_html()` の1行と test_mtsuku・test_exam・test_study）、work/1221-eks（`generate_wayhome_episodes.py` の見出しと docs/notes/video-wayhome.md の隣の行）
- 前提の「今の作り」は実物と一致した

### 変えたこと
- `lib/wayhome.py`: `check_player_photos()`（止める）を `settle_photos()`（写真を外すか URL を残して警告する）に替えた。`photo_problems()` は `{名前: PhotoProblem(理由, 外すか)}` を返す
  - 外して丸にする: URL が無い・既定のアイコン・404・410。URL を残す: ほかの状態コード・接続の失敗
  - 接続に失敗したら（`net_retry` が繰り返した後）、同じホストの残りの人には送らず「確かめていない」と知らせる。全員が時間切れになると、1人 約80秒 × 人数でジョブの上限 30分を超え、結局どのページもコミットされないため
- `lib/mtsuku.py`・`exam.py`・`study.py` の `prepare()` と帰り道の生成2本・`--check` が `settle_photos()` を使う。ほかの止まる理由は変えていない
- 生徒の規則（読めなければ名前だけ・知らせない）は同じ。確かめを1回の呼び出しにまとめた。違いは1つで、接続の失敗は今まで例外でページごと止まっていたが、止めずに写真を残す（レビューの指摘2）
- `regenerate.py`: 生成の出力から決まった書き出しの警告を拾い、ステップの出力 `photo_problems` に出す（同じ行は1つ。飛ばしたページの分は出さない）。終了コードは変えない。書き出しの定数は `lib/wayhome.py` と2か所にあり、同じことを検査で確かめる（読み込むと wayhome の誤りで全ページが止まるため）
- `regenerate-page.yml`: 段「写真が読めない人を報告」をコミット・push より後に足した。`dry_run` は警告の注釈だけ

### 検証
- 足した・直した検査: 直す前のコードでは 177件中 19件が落ち（失敗4・エラー15）、直した後は 177件すべて通る（関係する8ファイル）
- 作業ブランチの `regenerate-page.yml`（8ページ、`dry_run`、`compare_ref` は `origin/cloudflare`〈素の `cloudflare` はランナーに無く失敗するため〉）: success、「compare: 差分なし」、compare_ref の生成の終了コード 0 https://github.com/retroeater/mj/actions/runs/51111266639
  - 今のデータに写真の読めない人はいないので、段「写真が読めない人を報告」は skipped。段の動きは検査で `run:` を実際に動かして確かめた（`dry_run` は 0 と `::warning::`、ほかは 1 と `::error::`）

### レビュー（1回目、新しい文脈のサブエージェント。3件とも動かして再現された）

| 指摘 | 扱い |
|---|---|
| URL の形の誤り（`https://` が無い・日本語など）は例外が捕まらず、番組全体が止まる（`lib/wayhome.py` `photo_problems()`） | 直した（ceab0b15e3）。その人だけ写真を外して知らせる。一時的でなく直るまで読めないため「外す」側にした |
| 1人の接続の失敗で、後ろの全員が確かめられず、生徒の写真は全員消える（同・`lib/study.py`） | 直した（ceab0b15e3）。省くのは同じホストだけ。生徒は接続の失敗では外さない |
| `check` の手動実行で写真の欠けが注釈に出ない（`regen_annotations.py`） | 直した（ceab0b15e3）。警告の注釈「check: X の写真が読めない人 N 件」 |
| 提案: 生徒の結果の検査・URL の形の誤りの検査・一時的な失敗の文言 | 直した（ceab0b15e3） |
| 提案: 「確かめていない」を人数にまとめる | 見送り（接続の失敗が続く日だけで、動きに影響しない） |

2回目（直した差分だけ、ceab0b15e3）: 要修正なし。提案1件（接続の失敗で確かめられなかった生徒を件数の行に出す）は見送り（写真は残り、講師・MC の側で知らせが出るため）。

### 直した後の手動実行（ceab0b15e3、8ページ）
- `dry_run`・`compare_ref: origin/cloudflare`: success、「compare: 差分なし」 https://github.com/retroeater/mj/actions/runs/51112652764
- `check`: success、「check: 止まるページなし」、写真の警告なし https://github.com/retroeater/mj/actions/runs/51112656627

### マージ
- cloudflare を取り込み（衝突なし）、取り込み後のコミット 07e45496cf で Python 3,875件・ページの JS 388件がすべて通り、check-assets の手動実行も success https://github.com/retroeater/mj/actions/runs/51113857906
- 差分は指定の範囲だけ（生成物・CSS・ページの JS は無い）。#564 に新しい着手中は無い
- push の範囲: `f8dc10c20d..07e45496cf`
- push で走った全ページの再生成は success。生成物の差は無く、コミットは作られなかった https://github.com/retroeater/mj/actions/runs/51114316123
- Workers Builds のチェックは success。本番の /wayhome/・/mtsuku/・/exam/・/study/ は 200（出力は変わらない変更なので、見た目の違いは無い）

### 写真が欠けた日の見え方
- ページ: 更新は進む。写真が無い人（URL が無い・形の誤り・既定のアイコン・404・410）は名前の頭の1字の丸。429・5xx・接続の失敗の人は写真の URL を残し、開いたときに読めなければページの JS が同じ丸にする
- ジョブ: `regenerate-page.yml` は生成物をコミット・push した後、段「写真が読めない人を報告」で失敗になる。注釈に名前・動画ID・理由が出る。直るまで、番組のページを作り直すたびに失敗する
- 通知: 今までどおりジョブの失敗の通知メールが届く。`dry_run` と `check` の手動実行では失敗にせず、警告の注釈だけ

## 報告

- 状態: 完了
- ブランチ: work/1223-wkp-photo
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-WKP-81.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-wkp-photo
- 確認用URL: なし（生成物・見た目は変わらない）
- マージ: 済（07e45496cf）
- issue: #564（着手・完了のコメント。閉じていない）
- 判断が必要なこと: なし
- 未確認の項目:
  - 写真が実際に欠けた日の本番での動き（今は欠けた人がいない。段の動きは検査で `run:` を動かして確かめた）。次に `regenerate-page.yml` の失敗の通知が来たとき、チャット側がその実行の注釈と、ページのコミットが入っていることを見れば済む
  - カレンダー「ryoei.pro」の【R#298】の予定（1/1 に予算を $30 に戻す）が $50 に直っているか。チャット側が 2027-01-01 までに見る
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fc167c13）: https://github.com/retroeater/mj-logs/tree/main/guide/fc167c13

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc167c13/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc167c13/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc167c13/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc167c13/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc167c13/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc167c13/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md

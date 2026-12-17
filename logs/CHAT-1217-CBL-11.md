# CHAT-1217-CBL-11

- 着手日時: 2026-12-17
- 対象issue: #757
- ブランチ: work/1217-cbl
- 着手時HEAD: 6f51a5e959

## 指示

【Claude作成】Claude Code 向け指示：claude.dev のブログを run-daily で RSS から取り、morning.md に12節（初めて現れた記事に【新】）を足す
Chat-Ref: CHAT-1217-CBL-11
マージ: 承認済み（チャットで）
貼る時機: CHAT-1217-CBL-10 のマージの後（cloudflare に 4c04d71df2 が入っていること）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1217-cbl を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-cbl の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1217-cbl を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。cloudflare に CHAT-1217-CBL-10 のマージ（4c04d71df2）が入っていなければ、何もせず止まる。

## 目的
朝の報告の9節（Claude 公式ブログ）は、無人の実行がページを開けず「取得できず（PROVENANCE_REQUIRED）」になっている。changelog（11節）と同じく、毎朝の run-daily でブログの RSS を取り、mj-logs の `actions/morning.md` に12節として書く。初めて現れた記事には CBL-10 と同じ形で `【新】` を付ける。issue は #757。

### 決定（2026-12-17、平野さん）
- ブログ（claude.dev/blog）は、朝の報告がページを開く形をやめ、毎朝の run-daily で RSS（CHAT-1217-CBL-10 の調べの (a)）を取り、morning.md に節を足す形にする。ページの埋め込みデータ（同 (b)）を取る案、今のまま朝の報告が開く案は採らない（2026-12-10 の CHAT-1210-CBL-02 の「ブログの仕組みは『朝の報告の skill と予定実行の指示文だけを直す』にする」を置き換える）
- この実装は、下の「止まる条件」に当たらなければ cloudflare へマージしてよい（チャット側が、変わるもの〈ブログの取得・morning.md を書くスクリプト・テスト・`fetch-cyber-forecast.yml`・控えのファイル・docs〉、1〜11節の形は変わらないこと、サイトのページは変わらないことを示したうえでの承認）

### 前提（チャット側。平野さんの決定ではない）
- CHAT-1217-CBL-10 の手順4 の調べ（ログの `## 経過`「手順4」）: claude.dev/blog は claude.dev/ へ 301。独自の UA ならセッション・Actions とも 200、Python の既定の UA は 403。RSS（https://claude.dev/rss.xml）は 24件・最新 2026-12-16 で、ページの埋め込みデータと同じ件数・日付。要約あり・分類なし（チャット側はログを読んだだけで、実物は確かめていない）
- チャット側の判断（作りの条件。手段は Code が選び、報告に書く）:
  - 取得は `fetch-cyber-forecast.yml`（ジョブ xcyber）に、changelog の取得と同じ形のステップを足す（印の行と結果の行をログに出し、mj-logs の同期が morning.md に書く）。X・changelog の取得が失敗しても読み、ブログの失敗はほかの節に響かせない
  - 取りに行く先は claude.dev だけ。転送の扱い・応答の上限・待ち時間は、changelog の取得（docs/notes/github-actions.md の `fetch-cyber-forecast.yml` の行）にそろえる。独自の UA を送る
  - 節の番号は12、題は「Claude の公式ブログ」（文言は Code が選んでよい）。1行目に「フィードの最新の記事: 公開日（読めた総数 N件）」、続けて記事を古い順に `- 公開日 題 URL` と要約の行（11節と同じ形）。初めて現れた記事は行頭に `【新】`（CBL-10 と同じ字・同じ判定。控えは changelog と別のファイル）。最初の実行で全件に印を付けない・取れなかった朝の翌朝に取りこぼさない、も CBL-10 と同じ
  - 取れなかった日は「取得できず（理由）」、対象が無ければ「なし」（7・10・11節と同じ書き分け）
- skill（ohayo-morning-report。リポジトリの外）の9節を12節に読み替える直しと、スケジュール済みタスク「OHA 朝の報告」の指示文からブログの URL を外すのはチャット側（マージの後）。この指示では直さない
- docs/notes/cloud-sessions.md「環境に追加した許可ドメイン」に `claude.dev`（2026-12-17、claude.dev/blog の調べ）が無い（CHAT-1217-CBL-10 の報告）。この指示で足す
- 未マージの work/ との重なりはチャット側では確かめていない（手順1で確かめる）

## 手順
1. 洗い出し: CHAT-1217-CBL-10 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1217-CBL-11` を足す。#757 にほかのセッションの着手中のコメントが無いかを確かめ、着手中のコメントを書く。CBL-10 で入れた changelog の取得・`【新】` の処理・控えの読み書きの今の内容を読み、上の前提と食い違えば止まる。`git branch -r --no-merged origin/cloudflare` の各ブランチで、変えるファイルを変えているものを確かめる。
2. 実装: 上の作りの条件で、ブログの取得と12節を足す。テストを足す（RSS の読み取り・`【新】` の初回と2回目・控えの無い最初の実行・取れなかった朝の翌朝・取得の失敗がほかの節に響かない）。足したテストは、処理を外すと落ちることを確かめる。docs/notes/github-actions.md の該当の項と docs/notes/cloud-sessions.md の許可ドメインを直す。docs/decisions に上の「決定」を記録する（CHAT-1217-CBL-10 の節と同じファイル。CBL-02 の節に置き換えの印を付ける）。
3. 作業ブランチでの確かめ: テストをすべて通す。RSS を実際に1回取り、12節の見本（`【新】` の付いた行を含む）を作ってログに引用する。1〜11節の形が変わっていないことを、変更の前後の見本で確かめる。X API を呼ぶ手動実行が要るときは1回まで。
4. マージ: `origin/cloudflare` を取り込み、テストを通し直し、差分が下の範囲の内であることを確かめて cloudflare へマージする。#757 にコメントを書く（決定・12節の見本・控えの置き場所・12節が出始める朝）。#757 は閉じない。

## 止まる条件
- cloudflare に CHAT-1217-CBL-10 のマージが入っていない
- #757 にほかのセッションの着手中のコメントがある、#757 が閉じている
- 上の前提（CBL-10 の作り・RSS の形）が食い違い、作りの条件のどれかを満たせない
- テストが1つでも通らない、足したテストが処理を外しても落ちない
- 1〜11節の形（見出し・1行目・行の形）が変わっている
- RSS を実際に取れない（作業ブランチで403・形が違う等。理由を報告に書く）
- 差分が、ブログの取得のスクリプト・`scripts/morning_report.py`・それらのテスト・`.github/workflows/fetch-cyber-forecast.yml`・控えのファイル・docs/notes/github-actions.md・docs/notes/cloud-sessions.md・docs/decisions/・docs/logs/ の外に出る（範囲の外の食い違いを見つけたら、直さずに報告か issue に書く）
- 未マージの work/ ブランチが、変えるファイルの同じ関数・同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（12節の見本、控えの置き場所と最初の実行の扱い、12節が出始める朝と【新】が付き始める朝、足したテストの一覧、#757 のコメントの ID）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-CBL-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`CBL` は同じチャットの続き。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。手順0: 「指示」欄の末尾は指示文の最後の行と一致。cloudflare に CHAT-1217-CBL-10 のマージ 4c04d71df2 が入っている（`git merge-base --is-ancestor 4c04d71df2 origin/cloudflare` が真）。0章ゲートは「決定（平野さん）」に実装の承認がある。「マージ: 承認済み（チャットで）」で、条件つきの承認ではない
- 作業ブランチ: origin/work/1217-cbl はマージ済み（cloudflare の祖先）、ローカルの work/1217-cbl も origin/cloudflare の祖先なので、`git merge --ff-only origin/cloudflare` で 6f51a5e959 に進めた（CLAUDE.md の変更なし）
- 手順1: CHAT-1217-CBL-10 のログの状態を「判断待ち / 続き: CHAT-1217-CBL-11」に直した（「指示」欄は変えていないことを diff で確かめた）。#757 は open（状況: 待ち・分野: 自動化）、コメントはこのセッションの 7788121757・7788298092 だけで、ほかのセッションの着手中は無い。着手中のコメント 7789236315 を残した
- 手順1 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）: origin/work/1103-ryo5（github-actions.md の fetch-x-posts の行）・origin/work/1115-rsc-autowrite（decisions の別の節）・origin/work/1215-anl（github-actions.md の fetch-hit-counts・run-monthly の行）。同じ関数・節を変えるものは無い
- 前提との差（止まらない）: 指示文の前提「RSS は要約あり・分類なし」に対し、実物の RSS の各 item には `category`（Agents 4・Engineering 8・Playbooks 10・Skills 1・Tutorials 1、2026-12-17 00:0x UTC）・`guid`・`dc:creator`（著者）もある。CBL-10 のログの表が `category` を書き落としていた。作りの条件の行の形（公開日・題・URL と要約）には響かないので、分類は出さずに進めた（「判断が必要なこと」に書く）
- 手順2 実装（92b230a2b0）:
  - `scripts/fetch_claude_blog.py`（新規）: `https://claude.dev/rss.xml` を読み、全記事を印 `CLAUDE_BLOG_ENTRY`（公開日〈`pubDate` の GMT の日〉・題・URL・要約〈300字まで〉）と結果の行 `CLAUDE_BLOG_RESULT`（changelog と同じ項目、`count` は `total` と同じ）で出す。取りに行く先・転送に従わない・応答 4MiB・待ち時間 30秒・`Unreadable` は `fetch_claude_changelog.py` の定数とクラスを使い、独自の UA `mj-fetch-claude-blog` を送る。著者・分類は出さない
  - XML は標準の `xml.etree.ElementTree` で読む（新しい依存を足さない）。書き込み前のセキュリティの hook が defusedxml を勧めたが、足さずに、UTF-8 として読めないフィードと DOCTYPE のあるフィード（実体の宣言の入口）を読まない形にした。実物のフィードには DOCTYPE・実体の参照・CDATA が無い
  - 記事の URL が https の claude.dev でない・空白を含む、日付を読めない、題が空、rss/channel が無い、記事が0件のときは推測で拾わず失敗にする
  - `scripts/morning_report.py`: 12節「Claude の公式ブログ」を足した。`changelog_section` に印の組と1行目の名前の引数を足し、`blog_section` はそれを呼ぶだけ。控えの読み書き（`load_seen`・`save_seen`）にファイルの引数を足し、11節・12節とも `seen_section` で読む→組み立て→変わったら書く。12節は別の try で、例外は「取得できず（12節を組み立てられなかった: 例外の名前）」にしてほかの節を書く。控えは `actions/blog-seen.json`（11節と同じ形）
  - `.github/workflows/fetch-cyber-forecast.yml`: changelog の後に「Claude の公式ブログの取得」のステップ（`if: ${{ !cancelled() }}`、`APPLY` で `--apply`）。先頭の説明と dry_run の入力の説明に「ブログの RSS も読まない」を足した
  - 既存のテストのうち、11節を「最後の節」としていた2本（`test_heading_is_last_and_names_accounts`・`ChangelogTest.test_heading_is_last`）は、見出しの位置だけを直した（見出しの文は変えていない。後者は `test_heading_is_eleventh` に改名）
- 手順2 足したテスト:
  - `scripts/tests/test_fetch_claude_blog.py`（12本）: RSS の読み取り（実物と同じ形の2件・GMT の日・改行と要約の切り詰め・読めない13通り〈DOCTYPE 2・UTF-16・壊れた XML・rss でない根2・記事なし・URL 3・日付2・題が空〉）、取得（UA と待ち時間・claude.dev 以外を取りに行かない・転送に従わない・大きすぎる・HTTP 403・時間切れ・HTTP 203）、main（dry-run は取りに行かない・全記事と count・失敗は error と終了コード1・著者を出さない）、ワークフローのステップ（`!cancelled()`・`APPLY`・changelog の後）
  - `scripts/tests/test_morning_report.py` の `BlogTest`（14本）: 12節が12番目で最後・render に無いとき「取得できず」・古い順と1行目と要約（分類の行なし）・範囲に無ければ「なし」・取得の失敗・`【新】` の初回（印なしで控えを作る）と2回目（新しい記事と古い公開日の記事に印）・取れなかった朝の翌朝に印・write で控えが changelog と別のファイル・write の最初の実行（控えを作り印なし）・壊れた控えを上書きせず11節は書く・ブログの失敗で7・10・11節がそのまま・ほかの失敗で12節がそのまま・12節の組み立ての例外でほかの節を書き控えを作らない・11節の控えが壊れても12節を書く
- 手順2 処理を外すと落ちるか（変異の検査。`/tmp/claude-0/s/485701656020/scratchpad/mutate11.py`、全テストを回す）: 25通りすべて落ちた（12節を render に渡さない・控えを書かない・印の組を changelog のものにする・1行目の名前・控えのファイルを同じにする・控えを渡さない・12節を11節の try に入れる・12節の見出しを消す・DOCTYPE の検査を外す／大文字小文字・UTF-8 の検査・記事の URL の host／空白・取りに行く先の host・転送に従う・記事0件・rss の根・題が空・GMT にしない・要約を切らない・UA を送らない・count を0にする・dry-run で取りに行く・ワークフローの `!cancelled()`・`--apply` を渡さない）。初めは rss の根の検査を外しても通った（根が rss 以外でも channel が無ければ同じ失敗になるため）ので、根だけが違うフィードの検査を足した
- 手順2 変更前のコードで落ちるか: origin/cloudflare の scripts に新しいテストを置いて回すと、test_morning_report は failures=2・errors=13、test_fetch_claude_blog は import の error で落ちた
- 手順2 docs（48e41b3335）: docs/notes/github-actions.md の fetch-cyber-forecast.yml の行と morning.md の「12. Claude の公式ブログ」の項、docs/notes/cloud-sessions.md「環境に追加した許可ドメイン」に `claude.dev`
- 手順3 テスト: `python3 -m unittest discover -s scripts/tests` は 3424本 OK（skipped=1）、`node --test scripts/tests/js/*.test.js` は pass 268・fail 0
- 手順3 実物の RSS（2026-12-17 00:02:40 UTC、`python3 scripts/fetch_claude_blog.py --apply`）: 終了コード0、24件・最新 2026-12-16、`count` 24。出力に著者（dc:creator）は無い
- 手順3 12節の見本（上の実物の出力をジョブのログの形にして `blog_section`・`render` に通した。2つ目は控えから最新の記事と 2026-11-24 の記事を抜いたもの）:

```
== 控えの無い最初の朝
- フィードの最新の記事: 2026-12-16（読めた総数 24件）
- 2026-12-16 Rethinking Claude Code best practices https://claude.dev/blog/rethinking-claude-code-best-practices/
  > Our best practices moved from the prompt to your setup. Here’s how to set up long-running sessions that are more secure, stay on task, and end up with code that passes your checks.
控え: created 2026-12-17 / seen 24 件
== 最新の記事と 2026-11-24 の記事が控えに無い朝（render の12節）
## 12. Claude の公式ブログ（https://claude.dev/rss.xml の RSS。公開日が取得日〈JST〉の3日前以降の記事を古い順に。行頭の【新】は取得日に初めて現れた記事〈公開日が前でも出す〉。取得は run-daily.yml のジョブ xcyber。1行目はフィードの最新の記事の日付と読めた総数。「なし」は対象の記事なし、「取得できず」は取れなかった日）

- フィードの最新の記事: 2026-12-16（読めた総数 24件）
- 【新】2026-11-24 A practical guide to shipping with Claude Code https://claude.dev/blog/the-work-after-you-open-a-pr/
  > After you open a pull request, hand the follow up to Claude Code using /ship. Here's how to dial in your preferences to stay in flow.
- 【新】2026-12-16 Rethinking Claude Code best practices https://claude.dev/blog/rethinking-claude-code-best-practices/
  > Our best practices moved from the prompt to your setup. Here’s how to set up long-running sessions that are more secure, stay on task, and end up with code that passes your checks.
```

- 手順3 1〜11節の前後の比べ（`/tmp/claude-0/s/485701656020/scratchpad/cmp11.py`）: 同じ入力（7節に投稿1件・10節なし・11節にエントリ1件〈【新】付き〉・ブログ24件）で origin/cloudflare の `morning_report.write` と変更後のものを回し、morning.md の12節より前（1,803字）が一致。差は12節の追加と控え `actions/blog-seen.json` の書き込みだけ。見出しの数は 11 → 12
- 手順3 作業ブランチでの手動実行: fetch-cyber-forecast.yml の dry-run（run 49937586061、head 48e41b3335）は success。ステップ「実行」「Claude の changelog の取得」「Claude の公式ブログの取得」がすべて success で、ブログは「dry-run: フィードを読まない」と `CLAUDE_BLOG_RESULT` の dry_run の行を出した。X API を呼ぶ手動実行はしていない（Actions から RSS を独自の UA で読めることは CBL-10 の run 49922290778 で確かめ済み）
- 手順3 自己レビュー（docs/notes/self-review.md。新しい文脈のサブエージェントに、目的・決定と `git diff origin/cloudflare...HEAD -- scripts .github`、docs の差分、CLAUDE.md「コード規約」を渡した）
  - 1回目（対象 48e41b3335 まで）:

    | 指摘 | 扱い |
    |---|---|
    | 要修正: DOCTYPE を文字列で探す検査は、BOM の無い UTF-16（ASCII の字だけなら UTF-8 としても読める）で抜けられ、実体が展開される（fetch_claude_blog.py の `read`） | 直した（a9a864d883）。expat の DOCTYPE の通知で見つける `has_doctype` に替えた。修正前のコードでは同じ入力の題が `EVIL` に展開され、修正後は「フィードに DOCTYPE がある」で止まることを確かめた |
    | 提案: `.upper()` の文字列検索は、記事の本文（CDATA）の `<!DOCTYPE html>` でもフィード全体を落とす | 直した（a9a864d883。上と同じ直しで解消。CDATA の本文のテストを足した。小文字の `<!doctype` は XML の DOCTYPE でなく、読み取りの失敗になる） |
    | 提案: `get()` が `cc.get` のほぼ写し | 意図どおり（`cc.get` に引数を足すと changelog の側のコードとテストに手が入るため、ブログの側に写した。違いは取りに行く先と UA だけ） |
    | 提案: 時間帯の無い pubDate が、実行する機械の時間帯で解釈される | 直した（a9a864d883。時間帯なしと `-0000` は GMT とみなす。TZ を Asia/Tokyo にしたテストを足した） |
    | 提案: 12節の失敗のテストが、控えを書くのは組み立てに成功したときだけ、という順序を見ていない | 直した（a9a864d883。控えを書き換えてから例外を出す build を `seen_section` に渡すテストを足した。`try/finally` で必ず書く形に変えると落ちる） |
    | 提案: 要約に HTML が逃がした形で入っていれば、そのまま出る | 意図どおり（実物の24件の要約に `<`・`&lt;`・`&amp;` は無い。changelog も同じ扱い） |
    | 補足: ジョブの timeout 5分を3つのステップで分け合う | 意図どおり（ブログは待ち時間30秒・応答4MiBの上限で、run 49937586061 の3ステップは13秒で終わった） |

  - 2回目（a9a864d883 の差分だけ）: 1回目の直しは3つとも効いている（DOCTYPE は UTF-8・UTF-16 の BOM の有無・内部と外部のサブセット・前の空白やコメントで見つかり、実体を展開する前に止まる。TZ はテストの後に戻る）。

    | 指摘 | 扱い |
    |---|---|
    | 要修正: 符号化の宣言が未知（`encoding="foo"`）か複数バイト（`Shift_JIS` など）だと、expat は LookupError・ValueError を出し、`has_doctype` と `read` から漏れて結果の行が出ない（修正前の `ET.fromstring` も同じで、退行ではない） | 直した（cee881e244。どちらも「フィードを XML として読めない」にする。テストを2本足し、片方ずつ外すとどちらも落ちる）。**2回目の後の直しなので自己レビューを受けていない。マージしない** |
    | 提案: `has_doctype` の `found` のリストは無くせる | 直した（cee881e244。同じ関数を直すので合わせた） |
    | 提案: UTF-8 の確かめを残す理由が docstring に無い | 直した（cee881e244。1行足した） |

- 手順3 直しの後: `python3 -m unittest discover -s scripts/tests` は 3427本 OK（skipped=1）。実物の RSS は 24件・最新 2026-12-16 のまま読めた（00:15:35 UTC）
- 作業の途中（自己レビューの後）で、セッションの作業プロセスが再起動し、同じ指示文（CHAT-1217-CBL-11）がもう一度貼られた。内容は「指示」欄と同じなので、やり直さずに続けた
- 手順4 止めた: docs/notes/self-review.md「収束」の「2回目のレビューの後にコード・生成物を直したら、その直しはレビューを受けていないので、マージせずに『判断が必要なこと』に書く」に当たるので、origin/cloudflare の取り込み（新しいコミットは無く、作業ブランチは origin/cloudflare を祖先に持つ）の後、cloudflare へは push していない。check-assets.yml も回していない
- 手順4 #757 にコメント 7790212477（決定・12節の見本・控えの置き場所・マージ後の動きの見込み・止めた理由・前提との差）。#757 は閉じていない。差がログと決定だけではないので、このログと決定は cloudflare へ入れていない（作業ブランチにだけ push）

## 報告

- 状態: 判断待ち（自己レビュー2回目の後の直し cee881e244 が未レビューのため、マージしていない） / 続き: CHAT-1217-CBL-12
- ブランチ: work/1217-cbl
- ログ: https://github.com/retroeater/mj/blob/work/1217-cbl/docs/logs/CHAT-1217-CBL-11.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-cbl
- 確認用URL: なし
- マージ: 未（止めた理由は「判断が必要なこと」の1つ目）
- issue: #757（open のまま。コメント: 着手中 7789236315、判断待ち 7790212477）
- 判断が必要なこと:
  - マージ: 自己レビューの2回目の要修正（符号化の宣言が未知・複数バイトのフィードで例外が漏れる）を cee881e244 で直した（2ファイル・10行）。この直しは自己レビューを受けていないので、続きの指示で「cee881e244 の差分だけのレビュー → 要修正が無ければマージ」を出してほしい。それ以外の実装（92b230a2b0・a9a864d883）と docs（48e41b3335）は2回のレビューを経ている
  - 12節の見本（実物の RSS、2026-12-17 00:02 UTC。控えから最新の記事と 2026-11-24 の記事を抜いた場合）:
    ```
    - フィードの最新の記事: 2026-12-16（読めた総数 24件）
    - 【新】2026-11-24 A practical guide to shipping with Claude Code https://claude.dev/blog/the-work-after-you-open-a-pr/
      > After you open a pull request, hand the follow up to Claude Code using /ship. Here's how to dial in your preferences to stay in flow.
    - 【新】2026-12-16 Rethinking Claude Code best practices https://claude.dev/blog/rethinking-claude-code-best-practices/
      > Our best practices moved from the prompt to your setup. Here’s how to set up long-running sessions that are more secure, stay on task, and end up with code that passes your checks.
    ```
  - 控えの置き場所と最初の実行: mj-logs の `actions/blog-seen.json`（11節の `changelog-seen.json` と別のファイル、同じ形）。控えの無い最初の朝は控えを作るだけで印を付けない。取れなかった朝は控えを変えず、次に取れた朝に印が付く
  - 12節が出る朝と `【新】` が始まる朝: マージした翌朝の 04:00 JST の run-daily から12節が出て、その朝に控えを作る。`【新】` はその次の朝から（マージが 2026-12-17 中なら、12節は 12-18 の朝から、`【新】` は 12-19 の朝から）
  - 足したテスト: `scripts/tests/test_fetch_claude_blog.py` 13本（RSS の読み取り・読めないフィード16通り・GMT の日・本文の `<!DOCTYPE html>`・取得の上限と転送・main・ワークフローのステップ）と、`scripts/tests/test_morning_report.py` の `BlogTest` 15本（12節の見出し・形・`【新】` の初回と2回目・控えの無い最初の実行・取れなかった朝の翌朝・控えが別のファイル・壊れた控え・取得の失敗がほかの節に響かない／逆も・控えを書く時機）。処理を外す変異は30通りすべて落ちた
  - 朝の報告の skill（9節を12節を読む形にする）はチャット側の作業（指示文のとおり、ここでは触れていない）
  - 前提との差: 指示文の前提「RSS は分類なし」に対し、実物の RSS の item には `category`（Agents・Engineering・Playbooks・Skills・Tutorials）がある（CBL-10 のログの表の書き落とし）。12節には出していない。分類を出すかはチャット側の判断
- 未確認の項目: マージ後の本番の毎朝の実行での12節（マージしていないため）。Actions の実行環境の Python・expat の版での DOCTYPE の検出（テストは作業ブランチの手動実行ではなく、セッションの Python 3.13.18 で回した）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6f51a5e9）: https://github.com/retroeater/mj-logs/tree/main/guide/6f51a5e9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/73442110.md

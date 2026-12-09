# CHAT-1209-TOP-58

- 着手日時: 2026-12-09
- 対象issue: #101
- ブランチ: work/1209-top-3
- 着手時HEAD: 73a18223f7

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の入力欄の例文を、トップ・カレンダー・放送対局だけ予定の問いに替える
Chat-Ref: CHAT-1209-TOP-58
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-top-3 を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-top-3 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1209-top-3 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
AI 検索の入力欄の中の例文（placeholder）を、トップ・カレンダー・放送対局のページだけ、予定の問いに替える。AI 検索が予定にも答えられることを、予定に関わるページで伝えるため（AIC のチャットからの依頼）。

### 決定（2026-12-09、平野さん）
- 例文を直す（記録が貯まってから決める案は採らない）
- 予定の問いにするのは、トップ・カレンダー・放送対局の3つの系統だけ。ほかの大会と結び付かないページ（タイトル戦・連盟プロの一覧・番組・辞書など）は「例：現鳳凰位は？」のまま
- WRC（jwrc）と WRC-R（wrcr）の例文は、どちらも「例：現タイトルホルダーは？」のまま変えない。半期ごとのタイトル戦で、現タイトルホルダーが誰か分からなくなりがちなので、この問いが合う（AIC のチャットで決めた「jwrc と wrcr の例文をそれぞれ別の文にする」は、この決定で置き換える）
- 連盟プロの個別ページと、大会のページ（鳳凰戦・女流桜花・最強戦・ログ）の例文は変えない

### 前提（チャット側。平野さんの決定ではない）
- 予定の問いの文面は「例：次の決勝はいつ？」（チャット側の案。平野さんに示して異論は無かった）。docs/notes/ask-worker.md の予定の型の「答えられる問いの例」に載っている。AIC の伝言の例「次の放送対局はいつ？」は、答えられるかが確かめられていないので使わない
- origin/cloudflare 73a18223f7 の `assets/nav.js` で確かめたこと:
  - 例文は `ASK_PLACEHOLDERS`（houou・ouka・jwrc・wrcr・saikyo・log）と `ASK_PLACEHOLDER`（'例：現鳳凰位は？'）、連盟プロの個別ページは `PRO_PLAYER_PLACEHOLDER`。決めるのは `askPlaceholder(context, pathname)`
  - 系統は `askSection(pathname, bodyClasses)` が返す。トップは 'top'（`/`・`/index.html`）、カレンダーは 'calendar'、放送対局は 'live'
  - 例文を入れるのは `input.placeholder = askPlaceholder(context, location.pathname)` の1か所。`assets/top_ask.js`・`scripts/generate_top_page.py` に例文の文字は無い
- テストは `scripts/tests/test_top_page.py` の `test_placeholder_follows_the_contest`・`test_pro_player_page_sends_player_and_its_placeholder`（後者は `/` の例を「例：現鳳凰位は？」と確かめているので、直す）
- 文書で今の例に触れているのは docs/notes/top-page.md（「トップで開くと例は『例：現鳳凰位は？』」の行）
- 実装の案（実物に合わせて変えてよい）: 予定の例文の定数と、予定の例にする系統の一覧（top・calendar・live）の定数を足し、`askPlaceholder()` の順を「連盟プロの個別ページ ＞ 大会（context）＞ 予定の例にする系統 ＞ `ASK_PLACEHOLDER`」にする。系統は `askSection()` の決め方を使い、同じ判定を二重に書かない
- 本番の Worker（mj-ask）は AIC の受け持ち。この指示では `workers/` を変えない。プレビューからは Worker に届かないので、例文が答えられることの確かめは、マージの後に平野さんが本番で行う

## 手順
1. 着手前の確かめ（食い違えば止まる）: #101 が Open で他のセッションの着手中のコメントが無い（着手中のコメントを書く）。上の「前提」の事実（`assets/nav.js` の定数と関数・例文を入れる箇所・テスト2本・docs/notes/top-page.md の行・docs/notes/ask-worker.md の「答えられる問いの例」に「次の決勝はいつ？」があること）を実物で確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチが、`assets/nav.js` の例文の定数・`askPlaceholder()` を変えていないかを見る
2. 実装: `assets/nav.js` を直し、トップ・カレンダー・放送対局の例文を「例：次の決勝はいつ？」にする。ほかのページの例文は変えない。`assets/nav.js` を読み込む URL にキャッシュの版（クエリなど）が付いていれば、今の決まり（docs/notes/static-generation.md・cloudflare.md）のとおりに扱い、再生成が要るページは再生成する
3. テストと文書: `scripts/tests/test_top_page.py` を直す（先に、修正前のコードで新しい検査が通らないことを確かめる）。確かめる組は、`/`・`/index.html`・`/calendar/`・`/live/` とその下のページが予定の例、`/title/`・`/pro/`・`/wayhome/`・`/resource_dictionary.html` が「例：現鳳凰位は？」、`/houou/`・`/jwrc/`・`/wrcr/` が今の大会の例、連盟プロの個別ページが今の例。docs/notes/top-page.md の行を直し、例文の決め方を書いた文書がほかにあれば同じコミットで直す。`python3 -m unittest discover -s scripts/tests` を回す
4. 見た目の確かめ: `wrangler dev`（CLAUDE.md「禁止事項」の起動のしかた）で、トップ・`/calendar/`・`/live/`・`/title/`・`/jwrc/`・連盟プロの個別ページ1つの入力欄を 360px と 1280px で開き、例文が欠けずに入ることを画面写真で確かめる（写真は docs/logs/CHAT-1209-TOP-58/ に置く）
5. サブエージェントのレビュー（docs/notes/self-review.md）を受け、ログの「## 報告」を書いて push し、マージせずに止まる。報告の「平野さんの確認手順」に、マージの後に本番で確かめる問い（トップで「次の決勝はいつ？」）を書く

## 止まる条件
- 手順1の確かめが食い違う、#101 が Closed、他のセッションの着手中のコメントがある
- docs/notes/ask-worker.md に「次の決勝はいつ？」が答えられる問いとして載っていない、または答えられない条件（トップ・カレンダー・放送対局からの要求では予定の型が働かない、など）が書かれている
- 直しが `assets/nav.js`・`scripts/tests/test_top_page.py`・docs（docs/notes・docs/logs・docs/decisions）・再生成で変わる生成物のほかに及ぶ（`workers/`・`assets/top_ask.js` の動きを変える必要が出たら止まる）
- 未マージの work/ ブランチが `assets/nav.js` の例文の定数・`askPlaceholder()` を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 360px で例文が入力欄からはみ出す・切れる（文面を変えずに、状態を報告する）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる。マージの可否はチャットから平野さんに単独で伺う）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-TOP-58.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確かめ:
  - 指示欄の末尾は指示文の最後の行と一致した
  - 同じ Chat-Ref のコミット・`work/1209-top-3` は無かった
  - 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けは無かった
  - #101 は Open で、他のセッションの着手中のコメントは無かった（着手中のコメントを書いた）
- 前提の事実は実物と合っていた:
  - `ASK_PLACEHOLDERS`・`ASK_PLACEHOLDER`・`PRO_PLAYER_PLACEHOLDER`・`askPlaceholder(context, pathname)`・`input.placeholder = …` の1か所・テスト2本・top-page.md 55行
  - ask-worker.md「予定（横断の型 `schedule`）」の「答えられる問いの例」に「次の決勝はいつ？」があった。「答えられない問い」に、トップ・カレンダー・放送対局から送ると予定の型が働かない、という条件は無い（予定の型は問いの語〈次の・いつ〉で選ぶ）
  - `assets/nav.js` を読み込む URL に版のクエリは無く、再生成は要らない
- 未マージの work/ ブランチ:
  - `assets/nav.js` を変えているのは work/1209-srv（CHAT-1209-SRV-12）だけだった
  - 変えているのは `ASK_SECTION_DIRS` に `about` を足す1行で、例文の定数・`askPlaceholder()` とは別の箇所なので止まらなかった。マージの順によってはこの行の近くで取り込みが要る
  - その版では about/ は予定の系統ではないので、例は「例：現鳳凰位は？」のまま
- 実装（f2a1947c20）:
  - `SCHEDULE_SECTIONS`（top・calendar・live）と `SCHEDULE_PLACEHOLDER`（「例：次の決勝はいつ？」）を足した
  - `askPlaceholder(context, pathname, section)` の順は、連盟プロの個別ページ ＞ 大会（context）＞ 予定の系統 ＞ `ASK_PLACEHOLDER`
  - 系統は `buildAsk()` がすでに求めている `askSection()` の値を渡す。判定は二重に書いていない。404 は `askSection()` が '' なので既定の例になる
  - docs/notes/top-page.md 55行と design.md の共通ナビの行を直した
- テスト `test_schedule_placeholder_on_schedule_pages` を足した。確かめた組:
  - 予定の例: `/`・`/index.html`・`/calendar/`・`/live/` と下のページ
  - 「例：現鳳凰位は？」: `/title/`・`/pro/`・`/wayhome/`・`/resource_dictionary.html`・live/ の 404・`/top/`
  - 今の大会の例: `/houou/`・`/jwrc/`・`/wrcr/`
  - 今の例: 連盟プロの個別ページ
  - 修正前のコードで落ちることを先に確かめた（「例：現鳳凰位は？」 != 「例：次の決勝はいつ？」）
  - `test_pro_player_page_sends_player_and_its_placeholder` から、2引数で `/` を確かめる行を外した
- 自己レビュー:
  - 1回目: 要修正なし。任意3件を入れた（5b3f543683）
    - nav.js のコメントを直した
    - 呼び出しが `section` を渡していることの assertIn を足した。外した写しで落ちることを確かめた
    - ask-worker.md の答えられる問いの例に、入力欄の例にも使うことを書き添えた
  - 2回目: 問題なし
- テスト: `python3 -m unittest discover -s scripts/tests` はすべて OK
- 見た目（`npx wrangler dev --port 8789 --ip 127.0.0.1 --persist-to /tmp/wrangler-state`、Playwright）:
  - トップ・`/calendar/`・`/live/`・`/title/`・`/jwrc/`・`/pro/sho.shiratori.23/` の欄を 360px・1280px で開いた
  - 例文の幅と欄の内側の幅（文字幅/内側の幅）:

    | ページ | 360px | 1280px |
    |---|---|---|
    | 予定の例（3ページ） | 162/256 | 162/296 |
    | `/title/` | 129/256 | 129/296 |
    | `/jwrc/` | 211/256 | 211/296 |
    | `/pro/sho.shiratori.23/` | 179/256 | 179/296 |

  - どれも欠けずに入った。ページの JS のエラーは無かった
  - 写真は docs/logs/CHAT-1209-TOP-58/（`<ページ>-<幅>.png`、欄の部分）

## 報告

- 状態: 判断待ち（実装・テスト・見た目の確かめは済み。マージはしていない） / 続き: CHAT-1209-TOP-59
- ブランチ: work/1209-top-3
- ログ: https://github.com/retroeater/mj/blob/work/1209-top-3/docs/logs/CHAT-1209-TOP-58.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-top-3
- 確認用URL: プレビューあり（URL は最終報告）。見た目は wrangler dev で確かめた。印は、トップで AI 検索のアイコンを押すと入力欄の例が「例：次の決勝はいつ？」になること
- マージ: 未（判断待ち）
  - マージで動く自動処理の見込み: Workers Builds の本番反映。`assets/nav.js` は `*.js` の変更ではないので、push 検知の再生成は走らない見込み（`paths` は `scripts/generate_*.py`・`scripts/lib/**`・最上位の `*.js` など）
- 平野さんの確認手順（マージの後、本番）:
  1. https://ryoei.pro/ で AI 検索のアイコンを押し、入力欄の例が「例：次の決勝はいつ？」であることを見る
  2. そのまま「次の決勝はいつ？」を送り、この先の決勝の予定が答えに出ることを確かめる
  3. `/calendar/`・`/live/` も同じ例であること、`/title/` は「例：現鳳凰位は？」、`/jwrc/` は「例：現タイトルホルダーは？」のままであることを見る
- issue: #101（閉じていない）
- 判断が必要なこと:
  - 未マージの work/1209-srv（CHAT-1209-SRV-12、about/ の追加）も `assets/nav.js` の `ASK_SECTION_DIRS` を変えている。例文の箇所とは別だが、後からマージする側は取り込みが要る見込み
- 未確認の項目: 本番で「次の決勝はいつ？」が答えられること（マージの後に平野さんが確かめる。プレビューからは Worker に届かない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 29631557）: https://github.com/retroeater/mj-logs/tree/main/guide/29631557

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/29631557/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/29631557/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/29631557/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/29631557/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/29631557/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/29631557/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md

# CHAT-1218-GWS-02

- 着手日時: 2026-12-18
- 対象issue: #786
- ブランチ: work/1218-gws
- 着手時HEAD: e910c5adc1

## 指示

【Claude作成】Claude Code 向け指示：docs/notes/google-cloud.md「コードが呼ぶ API」の表の抜けを直し、Calendar・Drive の Standard の上限を記録する
Chat-Ref: CHAT-1218-GWS-02
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい
貼る時機: CHAT-1218-GWS-01 のマージの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-gws を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-gws の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-gws を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて、CHAT-1218-GWS-01 のログの `## 報告` の状態が「完了」で、そのログが origin/cloudflare に入っていること（`git merge-base --is-ancestor origin/work/1218-gws origin/cloudflare` が真か、origin/work/1218-gws が既に消えている）を確かめ、満たされなければ何もせず止まる。

## 目的
CHAT-1218-GWS-01 の洗い出しで、docs/notes/google-cloud.md「コードが呼ぶ API」の表が実物と食い違っていると分かった。#786（Google Workspace の追加条項・割り当ての階層）の 2027-01 の判断を正しい表で行えるよう、表を実物に合わせ、原文で確かめた Calendar・Drive の上限を同じ文書に記録する。変えるのは docs/notes/google-cloud.md と docs/decisions/・docs/logs/ だけ（コード・ワークフロー・ほかのガイド文書は変えない。規則は変えない・足さない）。

### 決定（2026-12-18、平野さん）
- docs/notes/google-cloud.md「コードが呼ぶ API」の表の直しは、2027-01-12 の再確認を待たずに今行う

### 前提（チャット側。平野さんの決定ではない）
- 食い違いの出どころは CHAT-1218-GWS-01 のログの `## 報告` の「(a) Google Workspace の API を呼ぶ箇所」の末尾「docs/notes/google-cloud.md『コードが呼ぶ API』の表との食い違い」。要点はチャット側がログで読んだ: Calendar の行に gcal の呼び手（fetch_yotei・sync_live_calendar・sync_dojo_calendar・sync_books_calendar・mark_issue_events・generate_pro_pages）が無い、Sheets の行に `scripts/check_sheets_reader.py` が無い、Search Console の行に `scripts/inspect_gsc_urls.py` が無い、Drive の行は一致
- 上限の値の出どころは同じログの「(e) 出典と『要約で読んだ内容』の照らし合わせ」の表の「Standard の REST の上限値は別ページ」の行（Calendar API・Drive API の quotas のページと quota-pricing を 2026-12-18 に原文で読んだ値）。値はこの指示文に写さない。ログから引く
- チャット側の判断: docs/notes/google-cloud.md の冒頭の決まり（載せるのは公開してよい設定だけ。サービスアカウント・API キーの名前・Secret 名、プロジェクトの ID・番号、スプレッドシートの ID は書かない）を守る。GWS-01 の報告の表にある「鍵」の列（Secret 名）は、この文書には写さない
- チャット側の判断: 表の形（API ごとに1行、「呼ぶ所」にファイル名）は今のまま保ち、行を足す・「呼ぶ所」を広げるだけにする。洗い出した日は 2026-12-18 に直す
- チャット側の判断: 同じ文書の「割り当て（Places API (New)）」の節の箇条書きにある「ほかの API（Sheets・Drive・Calendar・Search Console・YouTube Data）の割り当ての値は記録していない。…」の行を、Calendar・Drive の値を記録した形に置き換える（節を新しく立てるか、その行を広げるかは、文書の今の形に合わせて Code が選ぶ）

## 手順
1. docs/notes/google-cloud.md の今の内容（全文）と、CHAT-1218-GWS-01 のログの `## 報告` の (a)・(d)・(e) を読む。(a) の食い違いの各項目を、今の `origin/cloudflare` のコード（関数名・行）でもう1回確かめる（GWS-01 の後に変わっていないか）。食い違えば止まる。
2. docs/notes/google-cloud.md を直す。
   - 「コードが呼ぶ API」の表: Calendar の行に gcal の呼び手と、`scripts/generate_pro_pages.py` がシートの読み取り用の経路で道場部ゲストの公開カレンダーを読むこと（鍵・Secret の名前は書かない）を足す。Sheets の行に `scripts/check_sheets_reader.py`、Search Console の行に `scripts/inspect_gsc_urls.py` を足す。手順1 でほかの抜け・古い記述（もう呼んでいないファイル）が見つかれば同じく直す。洗い出した日を直す
   - Calendar API・Drive API の Standard の上限（GWS-01 のログの (e) の値）と、確かめた日（2026-12-18）・出典の URL（Calendar API・Drive API の quotas のページ、https://developers.google.com/workspace/guides/quota-usage-tiers?hl=ja ）、1日の呼び出しの見積もり（(d) の合計の見込み。実測でないことを明記）を記録する。2027-02-01・2027-04-01 の変更と判断の置き場として #786 を指す。Sheets API の REST は階層の対象に挙がっていないこと（2026-12-18 の時点）も1行で書く
   - 条文の解釈（どのジョブが義務に当たるか）は文書に書かない（未決。#786 にある）
3. docs/decisions/ の当たる分野のファイル（docs/decisions/README.md から選ぶ）に、上の「決定」を記録する。#786 に、表を直したこととコミットを1コメントで書く（本文・状態・ラベルは変えない）。

## 止まる条件
- CHAT-1218-GWS-01 が完了していない、またはそのログが origin/cloudflare に入っていない
- 手順1 で、GWS-01 の報告の食い違いが今のコードと合わない（どちらが正か判断が要る）
- 追記先（docs/notes/google-cloud.md）の今の記述と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- 差分が docs/notes/google-cloud.md・docs/decisions/・docs/logs/ の外に出る（範囲の外の食い違いは直さずに報告に書く）
- 未マージの work/ ブランチが docs/notes/google-cloud.md の「コードが呼ぶ API」の表か、割り当ての節の同じ行を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直した表の直す前・直した後を `## 報告` に引用する）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-GWS-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-18）

- 0. 指示欄の末尾は指示文の最後の行と一致。CHAT-1218-GWS-01 のログの `## 報告` の状態は「完了」（origin/cloudflare の版）で、`git merge-base --is-ancestor origin/work/1218-gws origin/cloudflare` は真
- 同じ Chat-Ref（CHAT-1218-GWS-02）のコミット・ログは無い。GWS の最初の指示ではないので識別子の重複の確認は対象外
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 作業ブランチ: `work/1218-gws` はリモートにあってマージ済み、ローカルは origin/cloudflare の祖先なので `git checkout work/1218-gws`（既に上にいた）と `git merge --ff-only origin/cloudflare`（Already up to date）。着手時 HEAD e910c5adc1
- 未マージの `work/` ブランチで docs/notes/google-cloud.md を変えているものは無い（`git diff --stat origin/cloudflare...<branch> -- docs/notes/google-cloud.md` が全ブランチで空）

### 手順1: 食い違いの確かめ直し

- GWS-01 の後に scripts・workers の変更は無い（`git diff e910c5adc1 origin/cloudflare -- scripts workers` が空）
- gcal を使うのは fetch_yotei・generate_pro_pages・mark_issue_events・sync_books_calendar・sync_dojo_calendar・sync_live_calendar の6本（`grep -l 'gcal\.' scripts/*.py`）。generate_pro_pages は `calendar_session`（533）・`load_dojo_items`（540、547 で `gcal.list_events(calendar_session(key), …)`）
- check_sheets_reader.py は `API_BASE`（62）で Sheets API を直接呼ぶ（ADC、354）
- inspect_gsc_urls.py は `INSPECT_URL`（43）で `searchconsole.googleapis.com/v1/urlInspection/index:inspect` を呼ぶ。表の「webmasters v3」とは版の違う同じ Search Console API なので、行の API 名に「URL 検査は searchconsole v1」を足した
- ほかの抜け: `scripts/research_candidates.py` が YouTube Data API を呼ぶ（`AccountCheck.youtube`、784〜。`youtube_get` は `fetch_youtube_channels`〈`fyc`、45 で import〉の channels.list の URL を使う）のに YouTube の行に無かったので足した
- もう呼んでいないファイル（古い記述）は無い。gviz の語が出る lib の部品はコメントだけで、Sheets の API を呼ぶ箇所は表の4つ（sheets.py・sheets_write.py・check_sheets_reader.py・weekly.mjs）
- Drive の行は一致

### 手順2: 直し方

- 表は形を保ち、行の「呼ぶ所」を広げた。鍵・Secret の名前は書いていない（generate_pro_pages は「シートの読み取りに使う鍵」とだけ書いた）
- Calendar・Drive の上限は、Places の割り当ての節と同じ形の表で新しい節「割り当て（Calendar API・Drive API）」に置いた（Places の節の後、「無料の枠と単価（Places）」の前）。Places の節の「ほかの API の割り当ての値は記録していない」の行は、Sheets・Search Console・YouTube Data に絞り、新しい節を指す形に置き換えた（矛盾ではなく同じ趣旨の記述の拡張）
- 値は GWS-01 のログの (e) の Standard の行から引いた。Scaled の1日の無料枠は指示の対象（Standard）の外なので写していない
- 条文の解釈は書いていない
- 文書のコミット: 1fe219abea。#786 にコメントした（本文・状態・ラベルは変えていない）

### マージ

- 再 fetch で origin/cloudflare が e408cd562d に進んでいた（work/1218-eks のマージ）ので `git merge origin/cloudflare` で取り込んだ（衝突なし、マージコミット 51469ccb3a）
- cloudflare への push は mj-git-guard に止められた（docs/notes の変更に検査の success が要る）。`check-assets.yml` を作業ブランチで手動実行し（run 50223424527、51469ccb3a）、success を確かめてから push した
- `git push origin work/1218-gws:cloudflare` の範囲: `e408cd562d..51469ccb3a`（送った分は docs/notes/google-cloud.md・docs/decisions/automation.md・docs/logs/CHAT-1218-GWS-02.md だけ）
- この節を足した最終ログを追いの push で cloudflare へ入れる

## 報告

- 状態: 完了
- ブランチ: work/1218-gws
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1218-GWS-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-gws
- 確認用URL: なし
- マージ: 済（ドキュメントのみ。マージの範囲は `## 経過`）
- issue: #786（コメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

### 直した表（直す前、e910c5adc1）

> | API | 呼ぶ所 |
> |---|---|
> | Google Sheets API (v4) | `scripts/lib/sheets.py`（読み取り）・`scripts/lib/sheets_write.py`（書き込み）・質問欄の Worker の週次の書き出し（`workers/ask/src/weekly.mjs`） |
> | Google Drive API (v3) | `scripts/fetch_x_posts.py`（編集できるかの確かめ）・`scripts/lib/ryoei_book.py` |
> | Google Calendar API (v3) | `scripts/lib/gcal.py`・`scripts/sync_birthday_calendar.py` |
> | Search Console API (webmasters v3) | `scripts/fetch_gsc.py` |
> | YouTube Data API (v3) | `scripts/fetch_youtube_channels.py`・`scripts/fetch_youtube_meta.py`・`scripts/fetch_live_channel_raw.py` |
> | Places API (New) | `scripts/convert_x_posts.py`（Text Search の place_id だけ〈項目 `places.id`〉、Place Details の `businessStatus` だけ〈mode closed、#664〉） |

Places の割り当ての節の最後の行（直す前）:

> - ほかの API（Sheets・Drive・Calendar・Search Console・YouTube Data）の割り当ての値は記録していない。Sheets API の1分あたりの読み取りの上限の 429 は #662 で対策して閉じた（docs/notes/sheets-reader.md「段取りと今の状態」5.。再発したら新しい issue）

### 直した表（直した後）

> | API | 呼ぶ所 |
> |---|---|
> | Google Sheets API (v4) | `scripts/lib/sheets.py`（読み取り）・`scripts/lib/sheets_write.py`（書き込み）・`scripts/check_sheets_reader.py`（読み取りの確かめ。lib/sheets.py を通さず直接呼ぶ）・質問欄の Worker の週次の書き出し（`workers/ask/src/weekly.mjs`） |
> | Google Drive API (v3) | `scripts/fetch_x_posts.py`（編集できるかの確かめ）・`scripts/lib/ryoei_book.py` |
> | Google Calendar API (v3) | `scripts/lib/gcal.py`（呼ぶのは `scripts/fetch_yotei.py`・`scripts/sync_live_calendar.py`・`scripts/sync_dojo_calendar.py`・`scripts/sync_books_calendar.py`・`scripts/mark_issue_events.py`・`scripts/generate_pro_pages.py`）・`scripts/sync_birthday_calendar.py`（gcal を使わない）。`generate_pro_pages.py` は、シートの読み取りに使う鍵で道場部ゲストの公開カレンダーを読む（`calendar_session`、calendar.readonly） |
> | Search Console API (webmasters v3・URL 検査は searchconsole v1) | `scripts/fetch_gsc.py`・`scripts/inspect_gsc_urls.py`（URL 検査、`urlInspection.index.inspect`） |
> | YouTube Data API (v3) | `scripts/fetch_youtube_channels.py`・`scripts/fetch_youtube_meta.py`・`scripts/fetch_live_channel_raw.py`・`scripts/research_candidates.py`（kind G のチャンネルの確かめ。URL は fetch_youtube_channels.py のもの） |
> | Places API (New) | `scripts/convert_x_posts.py`（Text Search の place_id だけ〈項目 `places.id`〉、Place Details の `businessStatus` だけ〈mode closed、#664〉） |

### 足した節と置き換えた行（直した後）

> - ほかの API（Sheets・Search Console・YouTube Data）の割り当ての値は記録していない（Calendar・Drive は下の「割り当て（Calendar API・Drive API）」）。Sheets API の1分あたりの読み取りの上限の 429 は #662 で対策して閉じた（docs/notes/sheets-reader.md「段取りと今の状態」5.。再発したら新しい issue）

> ## 割り当て（Calendar API・Drive API）

> Standard（無料の既定の階層）の REST の上限。2026-12-18 に Google の原文で確かめた（CHAT-1218-GWS-01）。出典: https://developers.google.com/workspace/calendar/api/guides/quotas ・ https://developers.google.com/workspace/drive/api/guides/quotas （どちらも最終更新 2026-12-12 UTC）・ https://developers.google.com/workspace/guides/quota-usage-tiers?hl=ja （2026-12-09 UTC）。

> | API | 1分・1プロジェクト | 1分・1ユーザー・1プロジェクト | 1日 |
> |---|---|---|---|
> | Calendar API | 10,000 要求 | 600 要求 | 記載なし |
> | Drive API | 1,000,000 クォータ単位 | 325,000 クォータ単位 | 1プロジェクトの下り 1 TiB（まだ適用されていない） |

> - 1日の呼び出しの見込み（コードとワークフローから数えたもの。実測ではない、CHAT-1218-GWS-01）: Calendar はふだんの日で読み 15〜20回前後・書き 0〜数十回、Drive は 2〜数回
> - Sheets API の REST は、階層（Standard・Scaled）の対象に挙がっていない（2026-12-18 の時点。REST の階層の対象は Gmail・Calendar・Drive だけ）
> - 2027-02-01（Workspace AI ツール追加条項の発効）・2027-04-01（Standard の上限の適用と Scaled の課金）の変更と、その判断は #786

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8416fd20）: https://github.com/retroeater/mj-logs/tree/main/guide/8416fd20

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8416fd20/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8416fd20/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8416fd20/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8416fd20/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8416fd20/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8416fd20/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bf85b0a2.md

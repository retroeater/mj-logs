# CHAT-1215-QIZ-01

- 着手日時: 2026-12-15
- 対象issue: #279、#220
- ブランチ: work/1215-qiz
- 着手時HEAD: 0dc2026

## 指示

【Claude作成】Claude Code 向け指示：「今日の一問」/quiz/ を未公開で作り、決定を記録する（#279）
Chat-Ref: CHAT-1215-QIZ-01
マージ: 承認済み（チャットで。2026-12-15、下の「止まる条件」に当たらなければマージしてよい。変わるのが未公開のページ〈noindex・メニュー未掲載〉なので、プレビューの確認の前の承認。docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の未公開のページの例外）。範囲は quiz/ の生成物・生成スクリプト・OGP 画像・テスト（scripts/tests/）・docs（docs/decisions・docs/notes・docs/new-page-checklist.md）と、下の決定6の共通の一覧への quiz の追加だけ
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-qiz の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-qiz を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
「毎日来訪する理由」を作る最初の一手として、#279（プロ雀士クイズ）を「1日1問・30秒」の「今日の一問」に縮めて始める。今回は未公開（段1）で本番に入れ、公開は別の issue にする（docs/new-page-checklist.md）。

### 決定（2026-12-15、平野さん）
1. #279 を「1日1問」の形で始める。2026-12-09 の「#279 は保留のまま独立の issue に戻す」（docs/decisions/site-review.md、CHAT-1209-SRV-06）を置き換える。#279 本文の大きい形（10問・難易度3段階・得点帯ごとの結果ページ・自己最高得点）は今回は作らない
2. 問題の型はタイトル戦の優勝者の4択（「第N期○○戦の優勝者は？」、誤答は同じ期の2〜4位）だけで始める。「今日は何の日？」との連動・ヒントから選手を当てる型は入れない
3. 出題は、再生成のときに先の日付（1年分を目安）の並びを日付から決まる形（毎回同じ結果）で JSON に焼き込み、ページの JS が JST の今日の日付で1問を引く。JST の0時に切り替わる。答えが JSON から見えることは許す。新しいデータの入力・新しいジョブは作らない
4. 置き場所は専用のページ `/quiz/`。未公開で入れ、公開するときにトップへ小さな入口（今日の問題文1行と「答える」）を足す（入口とトップの面の並びは公開の issue で決める）
5. 共有は「日ごとのページ＋問題のカード」: 日ごとのページ `/quiz/<YYYY-MM-DD>/` を作り、その og:image にその日の問題を答えなしで出す。日ごとのページと画像は全日分ではなく、前後の数日分だけを毎回の再生成で作る。共有の投稿文は答えを出さず、日付・正解か不正解・かかった秒数とする
6. 記録は端末（localStorage）に、日ごとの「答えた」「正解」の印を持ち、月ごとにその月の答えた日数を見せる。通算の正解数・正解率・連続記録は出さない。サーバーへは何も送らない
7. #279 の前提の #220（共通データ JSON 層）は待たない。生成スクリプトはタイトル戦の元データ（title/ の生成と同じタブ）を直接読む。#279 から #220 への依存を外し、#220 は保留のまま残す
8. 最上位のフォルダ quiz/ を足すことでテスト（scripts/tests/test_top_page.py の test_ask_section_from_the_page）が求める共通の一覧（navbar.js の分岐、assets/nav.js の ASK_SECTION_DIRS、workers/ask/src/ask.mjs の SECTIONS、docs/notes/ask-worker.md の表、テストの dirs）に `quiz` を足すことは、マージの条件の例外として認める（未公開の r/ と同じ扱い）。ほかの行は変えない

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-15 に REST で見た状態: #279 は Open・「状況: 保留」・「分野: UI/UX」。本文の前提は #220、最後のコメントは CHAT-1209-SRV-06。#220 は Open・「状況: 保留」。着手時に読み直し、食い違えば止まる
- 未マージの work/ のうち、チャット側が見た時点で変えるファイルと重なりうるのは work/1215-top（scripts/tests/test_top_page.py・_headers・check-assets.yml）だけ。着手時に `git branch -r --no-merged origin/cloudflare` で見直す
- localStorage の規約（docs/new-page-checklist.md「localStorage の規約」）の「クイズの自己最高点 #279」の行は、決定6に合わせて置き換える。キーは `mj:` で始め、値は JSON（キー名は実物に合わせて決めてよい）。「保存データを消す」は既存の規約に合わせる（要確認）
- 共有の操作は quiz/ の中だけに置き、外部のスクリプトを足さない（X の投稿画面へのリンクか Web Share API。CSP を変えない形）。共有ボタンを外した決定（#82・#530・#409 の部品の削除、docs/handover.md 4章）と食い違う読み方になるなら止まる
- 「30秒」は目安で、制限時間は設けない（チャット側の仮置き）。答えるまでの秒数は測って結果と共有文に出す
- OGP 画像は既存の `build_ogp_image.py` で作る（docs/notes/ogp.md）。og:title は短く、`<title>` は正式名（例「今日の一問｜プロ雀士クイズ」〈チャット側の案〉）
- 日ごとのページを何日分作るかは、quiz/ が再生成される間隔（どのジョブで作り直されるか、要確認）を下回らないように決め、決めた日数と理由をログに書く。間隔が長すぎて日数が大きくなる（目安 30日を超える）なら、作る前に止まる
- 生成スクリプト・JS の形・ファイル名は実物に合わせて決めてよい（docs/notes/static-generation.md・docs/new-page-checklist.md「作る段の確かめ」に従う）。仮置きした点（文言・見た目・日数・キー名など）は報告の「判断が必要なこと」に並べる（平野さんの「自律開発」の手続き）

## 手順
1. 確かめ: 上の前提（#279・#220 の状態、未マージの work/ との重なり）を見直す。タイトル戦の元データから、出題できる期（優勝者と2〜4位がそろう期）の数を大会ごとに数え、そろわない期の数とあわせて表でログに書く（名前の一覧は大会名と期の番号だけでよい）。1年分（365問）に足りなければ、一巡した後に並びを変えて繰り返す形にする
2. 作る: 決定2〜6のとおり /quiz/ と日ごとのページ・出題の JSON・OGP 画像を作り、docs/new-page-checklist.md の段1（noindex・navbar・サイトマップ・llms.txt に載せない・既存のページからリンクしない・static-generation.md の「ページの一覧」に書く）を満たす。決定8の一覧に quiz を足す。並びが日付から毎回同じに決まること・JST の0時の切り替え・端の日（月末・年末・うるう日）・localStorage の印・月の日数をテストに入れる。スマホの幅と PC の幅（1920×1080 を含む）で見え方を確かめ、画面写真の要点をログに書く
3. 記録とマージ: 決定1〜8を docs/decisions の分野のファイルに記録する（置き換えるもの〈CHAT-1209-SRV-06 の #279 の行、localStorage の規約の行〉はその旨を書く）。#279 に、決定の要約・#220 への依存を外したこと・作ったページの説明をコメントし、「状況: 保留」のラベルを外す。#220 に、#279 が依存しなくなったことをコメントする（#220 の状態・ラベルは変えない）。公開の issue を起票する（本文は docs/new-page-checklist.md の段2を写し、公開の条件「平野さんの実機での確かめ」・トップの入口〈決定4〉・「#279 を待つ」を書く）。#279 に公開の issue の番号をコメントする。self-review（docs/notes/self-review.md）の後、止まる条件に当たらなければマージする

## 止まる条件
- #279・#220 の状態が前提と食い違う、同じ論点の open issue がある、他セッションの着手中コメントがある
- テストのどれかが落ちる
- quiz/ 以外の生成物に差分が出る（再生成の日付など、変更前の origin/cloudflare と比べて決定とシートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
- 決定8の一覧への quiz の追加のほかに、既存のページ・共通の部品・ワークフローを変える必要が出る
- 出題できる期の数が足りず、繰り返しでも1年分の並びが組めない、または誤答の2〜4位が欠けている期が多く、大会の偏りがひどい（目安: 出題できる期が 100 を下回る）
- 未公開の印（noindex・サイトマップ・llms.txt・navbar に載らない・既存のページからのリンクが無い）のどれかが欠ける
- 日ごとのページの日数が前提の目安（30日）を超える
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。work/1215-top の scripts/tests/test_top_page.py が test_ask_section_from_the_page の dirs を変えていたら止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、仮置きした点の一覧と、平野さんに見てもらう本番の未公開の URL（/quiz/ と今日の日ごとのページ）と、操作ごとの「正しいときに見える形」（答える前・正解・不正解・答え済みで開き直したとき・共有の投稿文・月の日数）を書く
- マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映（Workers Builds の mj-ask を含む）を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-QIZ-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-15）

- 0: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば…この行が指示文の最後の行です。」）と一致した
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- CLAUDE.md: `git log HEAD..origin/cloudflare -- CLAUDE.md` は0件（起動時の版で読んだ）
- 識別子 QIZ: 全ブランチのコミット・`docs/logs/` の履歴とも0件。同じ Chat-Ref のコミットも0件
- 作業ブランチ: origin/work/1215-qiz はリモート・ローカルとも無し → `git checkout -b work/1215-qiz origin/cloudflare`（着手時 HEAD 0dc2026）
- #279: open・「状況: 保留」「分野: UI/UX」・本文の前提は #220・最後のコメントは CHAT-1209-SRV-06。前提どおり。他セッションの着手中コメントなし
- #220: open・「状況: 保留」（ほかに「分野: パフォーマンス」「分野: 整理・保守」。2026-12-09 に親 #734 の子に登録済み）。前提どおり
- 同じ論点の open issue: `search/issues` で「クイズ」「今日の一問」「quiz」を検索。open は #279 のほか #220・#282（UTM）で、同じ論点のものは無し
- 未マージの work/（`git branch -r --no-merged origin/cloudflare`）: 1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1209-aic-fail・1215-fcs-close・1215-prp・1215-srv・1215-top。
  変える予定のファイルと重なるのは work/1215-top の scripts/tests/test_top_page.py だけで、変更は RenderTest のフィード（#275）の3行。test_ask_section_from_the_page の dirs は変えていない（止まる条件に当たらない）
- CLAUDE.md 21,803 バイト・handover.md 22,211 バイト（今回は触らない予定）

### quiz/ の再生成の間隔（日ごとのページの日数の根拠）

- `regenerate.py all` を呼ぶのは fetch-youtube.yml（run-weekly、毎週月曜 03:00 JST。取得の成否に関係なく動く）と update-sns-book.yml（SNS ブックでページが変わった日だけ）。ほかに cloudflare への `scripts/generate_*.py`・`scripts/lib/**`・`*.js` の push で `--changed` が動く
- 毎朝の update-live-channel.yml の再生成は `live_pages title_pages pro_pages ryoei_pages top_page ask_data_schedule` の固定の並びで、新しいページは入らない（足すとワークフローの変更）
- よって、ワークフローを変えなければ確かな間隔は1週間。日ごとのページは「過去7日＋今日＋先14日＝22日分」を案にした（週次が1回失敗しても先の分が切れない。30日以内）
- 選手別の OGP 画像の字体（OGP_FONT）は regenerate-page.yml が target_page に all か pro_pages を含むときと push のときだけ取る。週次の all では取れるので、quiz の画像もそこで描ける

### 出題できる期の数（手順1）

このセッションにはシートの鍵が無いので、title/ の生成物 `title/search.json`（「タイトル」タブの表示 Y の行から作る。`m` が期、`p` が選手ごとの [期, 順位]）から数えた。
出題できる期 = 1位がちょうど1人、2・3・4位がそれぞれ1人以上いて、2〜4位の人が3人以上。

| 大会 | 出題できる期 | そろわない期 |
|---|---|---|
| 鳳凰戦 | 42 | 0 |
| 十段戦 | 43 | 0 |
| 王位戦 | 40 | 11 |
| 麻雀マスターズ | 25 | 9 |
| 麻雀グランプリMAX | 16 | 0 |
| 女流桜花 | 20 | 0 |
| プロクイーン | 24 | 0 |
| 昇龍戦 | 2 | 0 |
| 小島武夫杯帝王戦 | 5 | 0 |
| WRCリーグ | 19 | 0 |
| WRC-Rリーグ | 7 | 0 |
| 新人王戦 | 38 | 1 |
| 若獅子戦 | 12 | 0 |
| 桜蕾戦 | 12 | 0 |
| 鸞和戦 | 6 | 0 |
| 鳳匠戦 | 1 | 0 |
| 達人戦 | 3 | 0 |
| 紅龍戦 | 4 | 0 |
| 麻雀日本シリーズ | 11 | 0 |
| 女流プロ麻雀日本シリーズ | 11 | 0 |
| リーチ麻雀世界選手権 | 4 | 0 |
| 計 | 345 | 21 |

- そろわない期: 王位戦 第1〜8・19・25・26期（第26期は1位が2行で2位なし）、麻雀マスターズ 第1〜9期（1位だけ）、新人王戦 第10期（1位と3位だけ）
- 345 は止まる条件の目安 100 を超え、365 に足りない → 実装では一巡した後に並びを変えて繰り返す形にする（指示の手順1のとおり）。大会の偏りは大きくない（最多は十段戦の43）
- 実装の段ではシートの「タイトル」タブを直接読むので、数は再生成の時点のシートで変わりうる

### 止まる条件に当たった: check-assets.yml の許可リスト

- docs/new-page-checklist.md「作る段の確かめ」に「最上位に新しい項目を配信するときは `check-assets.yml` の許可リストも直す（#331）」とある。
  `.github/workflows/check-assets.yml` の「公開対象の最上位を確認」の `allowed()` は最上位の項目を列挙しており（r・about・calendar などを1行ずつ）、`quiz` が無いと検査が失敗する
- この検査はマージ前の作業ブランチでの手動実行が必須（docs/notes/branch-operations.md「マージするとき」。success の無いコミットの cloudflare への push は hook が止める）。よって quiz/ を足すには check-assets.yml の変更が要る
- 決定8の例外は navbar.js・assets/nav.js・workers/ask/src/ask.mjs・docs/notes/ask-worker.md・テストの dirs の5つで、check-assets.yml は入っていない。「マージ:」の範囲にもワークフローは無い
- 止まる条件「決定8の一覧への quiz の追加のほかに、既存のページ・共通の部品・ワークフローを変える必要が出る」に当たる。docs/notes/branch-operations.md「0章ゲート」の「作業の終わりに分かると、実装が判断待ちで残る」に従い、実装（コード・生成物）の前に止まった
- 置き場所を quiz/ の外へ逃がす（_redirects の書き換えなど）のは共通の配信設定を変えることになり、決定4（`/quiz/`）とも合わないので採らない

### 指示文の記述の食い違い

- 「マージ:」の行の「下の決定6の共通の一覧への quiz の追加」は、決定の中身から決定8の誤記と読んだ（決定6は localStorage の記録）

### 決定の記録

- 決定1〜8を docs/decisions/quiz.md（新しい分野。README の表に1行足した）に書いた。実装が未マージであることを冒頭に書いた
- docs/decisions/site-review.md の CHAT-1209-SRV-06 の #279 を含む行の末尾に「→ 置き換え」を付けた
- docs/new-page-checklist.md「localStorage の規約」の行の置き換えは実装の一部なので今回は直していない（quiz.md に「規約の文の直しは実装のマージで行う」と書いた）

## 報告

- 状態: 判断待ち / 続き: CHAT-1215-QIZ-02
- ブランチ: work/1215-qiz
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1215-QIZ-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-qiz
- 確認用URL: なし
- マージ: ログと決定のみ
- issue: #279（止まった旨をコメント）、#220（コメントせず。依存を外したことの記録は実装の指示で行う）
- 判断が必要なこと:
  - 止まった理由: 最上位に quiz/ を足すと `.github/workflows/check-assets.yml` の `allowed()` に `quiz` の1行（とコメント1行）を足す必要があり、決定8の例外にも「マージ:」の範囲にも入っていない（止まる条件「ほかにワークフローを変える必要が出る」）。実装の前に止まったので、コード・生成物の変更は無い
  - 続けるなら、続きの指示で次を例外に足してほしい: check-assets.yml の `allowed()` への `quiz) return 0 ;;` とコメント（「今日の一問（#279、未公開。公開は #NNN）」）の追加。マージ前に作業ブランチで check-assets.yml を手動実行して success を確かめる（ワークフローを変える作業の規則）
  - 日ごとのページの日数の案: 過去7日＋今日＋先14日＝22日分。quiz/ を必ず作り直すのは週次の `all`（月曜 03:00 JST）だけのため（毎朝の再生成の並びに足すのはワークフローの変更になるので案にしない）。範囲から外れた過去の日のページは消え、共有されたその日の URL は 404 になる
  - 出題できる期は 345（title/search.json から。そろわない期 21）。365 に足りないので一巡の後に並びを変えて繰り返す
  - 指示文の「マージ:」の行の「決定6の共通の一覧」は決定8の誤記と読んだ
- 未確認の項目: 出題できる期の数はシートを直接読んでいない（このセッションに鍵が無いので生成物 title/search.json から数えた）。実装の指示の段で、生成スクリプトがシートを読んだ数で確かめる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1c1e936f）: https://github.com/retroeater/mj-logs/tree/main/guide/1c1e936f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c1e936f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/526bfa6e.md

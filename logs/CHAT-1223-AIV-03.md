# CHAT-1223-AIV-03

- 着手日時: 2026-12-23
- 対象issue: #227（クローズ）、#226・#230・#734（本文の直し）
- ブランチ: work/1223-aiv
- 着手時HEAD: a7cec7c6dc

## 指示

【Claude作成】Claude Code 向け指示：選手の構造化データに職業と獲得タイトルを足し、AIO の改善案の残りの回答を記録して #227 を閉じる

Chat-Ref: CHAT-1223-AIV-03

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aiv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aiv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aiv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
AIO の改善案20個（docs/decisions/aio.md「2026-12-23（CHAT-1223-AIV-01、AIO の改善案20個への回答）」）の19を入れ、その後に出た回答を記録する。

### 決定（2026-12-23、平野さん）
- 案19: 選手の構造化データに職業や受賞歴を足す（採用）
- 案14（昇降級予測の最新値を HTML に入れる）は検討のまま。案16（note や X からのリンク）は却下。案18（選手ページの英語版、#226）は保留
- 案20（`llms.txt` の自動生成）は却下し、#227 を閉じる。docs/decisions/site-review.md の D10（CHAT-1209-SRV-02 の節）のうち「`llms.txt` を生成に替える」を取り消す（CLAUDE.md「構成」を書き直す部分は変えない）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断:
  - 直すのは `scripts/generate_pro_pages.py` の `person_json_ld()` だけ（在籍者の個別ページ。2026-12-23 の生成物では 1,097ページ）。未公開の `r/`（`generate_ryoei_pages.py`）は変えない
  - 職業は `"jobTitle": "プロ雀士"` を全員に入れる
  - 受賞歴は `"award"` に、優勝した期を文字の配列で入れる（例「第42期鳳凰戦 優勝」）。値と並びは画面の「獲得タイトル」の面と同じ `title_wins()` から取り、件数を切らずに全部入れる。優勝の無い人には `award` を付けない（該当は、AIV-02 の確かめで優勝のある人が 119人）
  - ページに見えていない事実（年・生年月日・性別・出身地など）は足さない
- 案1（「このサイトについて」の公開）は、番号の書き方から保留と読んだもの。案6（AI クローラーへの 403、#554）は別の系列で扱っている。どちらもこの指示では決定として記録しない
- #227 を参照している所: #226 の本文の「`llms-en.txt`（#227）」、#230 の本文の手順5「#227・#239 の前後で比較」、#734 の本文の一覧「`llms.txt` を生成に替える（#227）」、docs/decisions/site-review.md の D10 と同じ節のチャット側の仮置きの順（`llms.txt` の生成）、docs/decisions/houou.md、docs/notes/search-for-agents.md
- 「止めるもの」には当たらない見込み（画面の見た目・公開・費用・データの削除・ガイド文の規則は変えない）

## 手順
1. 検査を先に書き、直す前のコードで落ちることを示す: 優勝のある人・決勝だけの人・決勝に出ていない人の3通りで、`jobTitle` と `award` の有無と値、画面の「獲得タイトル」の行との一致、JSON として読めることを確かめる。続けて `person_json_ld()` を直し、pro/ を作り直して作業ブランチに入れる。docs/notes/pro-pages.md の構造化データの行を直す
2. 決定を docs/decisions/aio.md に記録し（案19 は pros.md にも）、site-review.md の D10 に一部置き換えの印を付ける。AIV-01 の節の「検討」などの行は書き換えず、新しい節に書く
3. マージの後、本番の個別ページを優勝のある人・無い人で1件ずつ、未使用のクエリを付けて読み、構造化データを確かめる。その後 #227 に着手中のコメント → 決定と理由（手書きのままにする。正確な件数を載せない 2026-12-08 の決定で、ずれの大半は無くなった）のコメントを書いて閉じる。#226 の要件8から `llms-en.txt` を外し、#230 の手順5と #734 の一覧の行を今の決定に合わせて直す

## 止まる条件
- 前提の関数・要素が実物に無い
- #227 に他セッションの着手中コメントがある、または閉じると残る作業がほかに見つかった（起票が要るか報告する）
- `jobTitle` の入ったページの数が在籍者の数と違う、または `award` の人数が画面の「獲得タイトル」の面のある人のうち優勝のある人の数と違う
- 差分が次のほかに出る: 構造化データの行、テスト、docs、sitemap の lastmod、日付の変化とシートの変化で説明できる生成物の行
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `person_json_ld()`・`title_wins()` の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（氏名と優勝の有無を結びつけた一覧は書かず、人数だけにする）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AIV-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。雛形の行の欠けなし。同じ Chat-Ref のコミット・ログは無し。続きの指示としては3本目（AIV-01 → 02 → 03）
- work/1223-aiv はマージ済みだったので、`origin/cloudflare`（a7cec7c6dc）へ fast-forward で進めた
- 「マージ: 条件つき承認」: 変えるのは画面に出ない構造化データと文書の記録だけで、「止めるもの」に当たらない
- #227・#226・#230・#734 はすべて open。#227 に着手中のコメントは無い
- #227 を閉じて残る作業: 無い。`llms.txt` に残る件数は概数（約1,100名・約3,700本・約960対局）だけで、2026-12-08 の決定どおり。本文・コメントにあるほかの点（sitemap のコメントの件数・旧ページの行）は済み
- 前提の `person_json_ld()`・`title_wins()` は実物にある。未マージの work/ で同じ行を変えているものは無い（1204-prp-nenpyo は `generate_pro_pages.py` の別の箇所）

### 直したこと

- 検査を先に足した（`test_text_only_reading.py` の `PersonJsonLdTest` 3件）。直す前のコードでは、職業の検査が3人とも、受賞歴の検査が落ちる。「優勝の無い人に付けない」は今も付いていないので通る。直した後は全部通る
- `person_json_ld()` に `jobTitle` と `award` を足した。`title_wins()` に選手のデータが要るので、引数に `site` を足した（呼び出しは `render_player()` の1か所）
- `regenerate-page.yml` を `pro_pages` で作業ブランチに実行（run 51131118884、success）
- docs/notes/pro-pages.md の構造化データの記述、docs/decisions の aio.md・pros.md・site-review.md（D10 に一部置き換えの印）・docs/notes/search-for-agents.md の #227 の記述を直した

### 確かめ

- 生成物の差分は 1,097行・1,097ファイルで、すべて構造化データの行。`jobTitle` と `award` を外すと直す前と同じになる。範囲の外の行は 0
- `jobTitle` のあるページ 1,097（pro/ のトップが出す在籍者の数 1,097名と同じ）。`award` のある人 119人（「獲得タイトル」の面に優勝の行がある人 119人と同じ）。全員で、`award` の中身と並びが画面の行と一致（不一致 0）。全ページで JSON として読めた
- cloudflare を取り込んだ（docs だけ。衝突なし）後の全件: Python 3947件 OK、JS 416件・workers（ask 417・hit 17・pros-redirect 7・scheduler 47）pass、失敗 0
- check-assets（run 51131541617、4706c282b8）は success

### 自己レビュー（サブエージェント、往復1回）

要修正は無し。提案3件（どれも文書）:

| 指摘 | 扱い |
|---|---|
| D10 の印が「一部取り下げ」で、指示文と既存の書き方は「一部置き換え」 | 直した |
| houou.md（決定の記録）の「件数の食い違いは #227 に任せて、今は直さない」が、#227 を閉じると行き先を失う | 意図どおり。過去の決定の記録なので書き換えない。食い違っていた件数は `llms.txt` からもう無くなっていて（残りは概数だけ）、残る作業は無い |
| search-for-agents.md の「#227 の生成対象化の判断には影響しない」が古くなる。site-review.md のチャット側の仮置きの順にも `llms.txt` の生成が残る | search-for-agents.md は直した。仮置きの順はその時点の記録なので変えない（#734 の一覧を直す） |

- レビューは schema.org の使い方（`jobTitle`・`award` とも文字列、`award` は配列でよい）を知識で正しいと判断した。schema.org や Google のテストツールでは確かめていない
- 直した後（bf38b6cee8）にもう一度: Python 3947件 OK、check-assets（run 51132201894）success

### マージと本番

- push の範囲: `e8a13770f7..bf38b6cee8`（work/1223-aiv → cloudflare）
- Workers Builds とサイトマップの lastmod の同期は success
- 本番の個別ページを未使用のクエリ付きで2件読んだ（どちらも 200、マージした版と中身が一致）。優勝のある人は `jobTitle`「プロ雀士」と `award` 5件、優勝の無い人は `jobTitle` だけで `award` なし
- マージで起動した `regenerate-page.yml`（run 51132657339）は failure。原因は `ask_data`（AI 検索のデータ）だけで、シートの読み取りの1分あたりの上限（HTTP 429）に当たって飛ばした。`pro_pages` を含むほかのページは生成され「変更なし」。この指示の変更とは関係ない
  - 一時的なものかを、作業ブランチの dry_run（`ask_data` だけ、run 51134993065）で確かめた。429 を4回待って success。`workers/ask/data.json` に差が出る状態だったが、dry_run なので反映していない（AI 検索のデータは飛ばされる前の版のまま動く）

### issue

- #227: 着手中 → 決定と理由のコメントを書いて閉じた（理由は not planned。「状況:」のラベルは元から無い）
- #226 の要件8から `llms-en.txt` を外し、#230 の手順5から #227 を外し、#734 の段の順の10を「取りやめ」に直した

## 報告

- 状態: 完了
- ブランチ: work/1223-aiv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-AIV-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-aiv
- 確認用URL: 本番に反映済み（画面の見た目は変わらない。`/pro/<選手>/` の HTML の構造化データで確かめた）
- マージ: 済（bf38b6cee8）
- issue: #227（クローズ）、#226・#230・#734（本文を直した）
- 判断が必要なこと: なし
- 未確認の項目:
  - `workers/ask/data.json`（AI 検索のデータ）の更新が、シートの読み取りの上限で1回飛んだ。次の週次の全ページの再生成（月曜 03:00 JST）で作り直される見込み。急ぐなら `regenerate-page.yml` を `ask_data` で手動実行すれば済む
  - 構造化データは JSON として読めることまで確かめた。Google のリッチリザルト テストなど外の検査には掛けていない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a72c328b）: https://github.com/retroeater/mj-logs/tree/main/guide/a72c328b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/347278a9.md

# CHAT-1201-PRP-32

- 着手日時: 2026-12-01
- 対象issue: #641・#644・#654
- ブランチ: work/1130-prp-pre
- 着手時HEAD: 095c7f824

## 指示

【Claude作成】Claude Code 向け指示：公開の前に入れる変更（work/1130-prp-pre の PRP-23・25・26・29・31）を cloudflare へマージし、本番の AI 検索を9問で確かめる（外れたら戻して止まる）
Chat-Ref: CHAT-1201-PRP-32
マージ: 承認済み（チャットで。2026-12-01 に平野さんが、プレビューを見たうえで、下の「止まる条件」〈マージの前: noindex が全ページに残る・pro/ を外に見せる変更が混ざっていない・取り込みの衝突が無いか生成物だけ・テスト・差分がこれまでの報告の範囲。マージの後: mj-ask のビルドの成功・本番の AI 検索の9問〉でマージしてよいと単独の問いで答えた。マージの後の確かめで外れたら、戻す指示を待たずに revert して止まる）
貼る時機: いつでも（新しいセッションを推奨。毎朝の作り直し〈日本時間の朝6時〜8時ごろ〉と重なる時間は避ける。本番の AI 検索の確かめは同じ接続元から1日10問までなので、同じ日に AI 検索へ質問する別の指示と重ねない）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1130-prp-pre を続けて使う（このブランチをマージする指示のため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込む（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページ・データだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1130-PRP-23・25・26・29・31 のログの `## 報告` を読み、5つとも状態が判断待ちで、変更が origin/work/1130-prp-pre にあることを確かめる（欠けがあれば何もせず止まる）。5つのログの状態の末尾に ` / 続き: CHAT-1201-PRP-32` を足して push する。

## 目的
pro/ の公開（#641）の前に入れる変更を、pro/ を未公開（noindex）にしたまま本番に入れる。AI 検索の変更（PRP-29）は Worker がプレビューを持たないので、マージの後に本番で確かめ、外れたらすぐ戻す。

### 決定（2026-11-30〜12-01、平野さん）
- 2026-12-01: プレビューを見て OK。work/1130-prp-pre の PRP-23・25・26・29・31 をまとめて cloudflare へマージしてよい（条件は冒頭の「マージ:」の行と下の止まる条件）
- 本番の AI 検索は、PRP-29 が用意した9問で確かめる。1問でも「外れと判定する条件」に当たったら、戻す指示を待たずに Code がマージを戻して止まる（AIC のチャットの助言の形）
- 2026-11-30: PRP-25 で4大会の `load_profiles()` に書いた note・YouTube の ID を引く処理（最強戦の `load_sns_ids()` と同じ形の約10行）を共通の部品にまとめるのは、公開の後に回す（#641 の「公開の後」の一覧に足す）

### 前提（チャット側。平野さんの決定ではない）
- 9問の表は CHAT-1130-PRP-29 のログの `## 報告`「マージの後に本番で聞く質問（9問）」が正（質問・開くページ・期待する答えの形・外れと判定する条件）。5番・6番（houou/ の今までどおりの質問）は「答えが変わる」が外れの条件だが、1日10問の枠のため、マージの前に本番へ同じ質問は送らない。代わりに、データ（`workers/ask/data-houou.json` など）と既存のテストの期待値に照らして、答えの事実（名前・期）が正しいかで判定する
- 質問の送り方（どのページから開いた要求として送るか・選手名の項目）は、PRP-29 で作った画面の送る本文と同じ形にする。UA に `mj-internal` を含める（CLAUDE.md）
- 戻すときは docs/notes/branch-operations.md「マージを戻すとき」に従う（push の出力の範囲 `<前>..<後>` をログに書いておく。force push はしない）。戻した後、`mj-ask` と Workers Builds のビルドが success になり、houou/ で質問が今までどおり答えられることを1問で確かめる（10問の枠の残りで。枠が無ければ「未確認の項目」へ）
- マージで公開中のページが変わるのは、4大会の個人成績の名前の面（PRP-25）と、AI 検索のローマ字の名前（PRP-29）。pro/ は未公開のまま
- 本番（ryoei.pro）へのリクエストは、AI 検索の質問（10問まで）を含めて、この指示の全体で30件まで、1分に10件以下（確かめるページが多いため、既定の20件から増やす。チャット側の判断）

## 手順
1. `origin/cloudflare` を取り込み（解いたファイルがあれば表にする）、生成物に衝突・ずれがあれば `regenerate-page.yml` で作業ブランチに作り直す。マージの前の止まる条件を全部ここで機械的に確かめ、結果を `## 経過` に書く
2. 止まる条件に当たらなければ cloudflare へマージする（CLAUDE.md「ブランチ運用」。push の出力の範囲をログに書く）。Workers Builds と `mj-ask` のビルドが success になるのを待つ（15分で終わらなければ、状態を書いて「未確認の項目」へ。AI 検索の確かめはビルドが済むまで始めない）。本番で、pro/ のトップ・個別ページ2つ（白鳥翔・節の無い選手）・4大会の個人成績1つが 200 で新しい形（pro/ は noindex あり）になったことを確かめる
3. 本番の AI 検索で9問を聞き、質問・答えの全文・カード・判定を表にして `## 経過` に書く。1問でも外れたら、上の前提のとおり戻して止まる（外れた問いと答えを `## 報告` に書く）。全部通ったら、5つのログと #641・#644・#654 に結果をコメントし、#641 の本文の該当の行にチェックを付け、「公開の後」の一覧に PRP-25 の共通の部品の件を足す。上の「決定」を docs/decisions/pros.md に足す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
マージの前（1つでも当たればマージしない）:
- 0章の確かめで、5つの指示の変更のどれかが作業ブランチに無い
- 生成した pro/ の全ページに `<meta name="robots" content="noindex">` が残っていない（1件でも無い）
- `navbar.js` の「連盟プロ」の行き先・`index.html` のサイドメニュー・`llms.txt`・`sitemap*.xml`・`_redirects`・`wrangler.jsonc`・`.github/workflows/` が origin/cloudflare から変わっている（pro/ を外に見せる変更・ワークフローの変更が混ざっている）
- 取り込みで、生成物・追記どうしのほかの衝突が出た
- テストが1つでも落ちる（`python3 -m unittest discover -s scripts/tests` と `node --test 'workers/ask/test/*.test.mjs'`）、または `regenerate-page.yml` の `check` で止まる理由が出た（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 取り込んだ後の cloudflare との差分に、5つの指示の報告の範囲（pro/ の生成物と生成・`assets/pro.js`・`style.css`・4大会の個人成績の生成物と生成・`assets/league.js`・`workers/ask/`・`assets/nav.js`・`assets/top_ask.js`・`scripts/generate_ask_data*.py`・テスト・docs）のほかのファイルがある
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

マージの後（当たれば戻して止まる）:
- `mj-ask` または Workers Builds のビルドが失敗した
- 本番の pro/ に noindex の無いページがある
- 9問のうち1問でも、PRP-29 の表の「外れと判定する条件」に当たった

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（9問の表は `## 経過`、報告には通った数と外れの有無）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-32.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認（2026-12-01 00:26 JST、毎朝の作り直しの時間の外）

- 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・片付け）はそろっている。同じ Chat-Ref のコミットは無い。#641・#644・#654 は open
- 5つのログの状態はどれも判断待ち（PRP-23・25・26・29 は「続き」付き、PRP-31 は判断待ちだけ）。変更は origin/work/1130-prp-pre にある（cloudflare に無い各 Chat-Ref のコミット: PRP-23 8件〈docs 以外3件〉・25 6件〈2件〉・26 8件〈4件〉・29 8件〈3件〉・31 5件〈1件〉）。ローカルの work/1130-prp-pre はリモートと同じ（095c7f824）
- 5つのログの状態に「 / 続き: CHAT-1201-PRP-32」を足し、このログと同じコミット（f4c2a5d2a）で push

### 1. 取り込みとマージの前の確かめ

- `git merge origin/cloudflare`（f7c300a87）: 衝突なし（cloudflare 側の変更は docs の8ファイル）
- 取り込んだ後に `regenerate-page.yml` で作り直した（対象 `pro_pages houou_pages ouka_pages jwrc_pages wrcr_pages ask_data ask_data_ouka ask_data_jwrc ask_data_wrcr ask_data_saikyo`）。起動の前に動いている実行は無かった。生成はスプレッドシートを読むだけ
  - `check: true`（run 46450734600）success、「止まるページなし」。警告は「別名」の行を使わない（変換後が名簿に無い）の前からのもの（houou 6・ouka/jwrc/wrcr 各3・ask_data 各5・ask_data_saikyo 3）
  - 本生成（run 46451033075）success、コミット d831ac9be。差分は pro/ の14ファイルだけ（日付が 12-01 に変わり、11-30 の予定の行が落ちた分。4大会・AI 検索のデータは0）

| 止まる条件（マージの前） | 結果 |
|---|---|
| 5つの指示の変更が作業ブランチにある | ある（上） |
| pro/ の noindex | 1,099ページすべてにある（欠け0） |
| `navbar.js`・`index.html`・`llms.txt`・`_redirects`・`wrangler.jsonc`・`.github/workflows/` の変更 | 無い |
| `sitemap*.xml` の変更 | `sitemap-pages.xml` だけ。4大会の個人成績の一覧（houou/players/・ouka/players/・jwrc/players/・wrcr/players/）の lastmod が 2026-11-30 になった4行で、PRP-25 の生成（06e90857c）で `update_sitemap_lastmod.py --from-git` が git から導いた値。PRP-25 の報告の表に書いた差分。どのサイトマップにも pro/ の URL は無い（0件）。pro/ を外に見せる変更ではないので、止まる条件の趣旨（括弧の中）に当たらないと判断した |
| 取り込みの衝突 | 無い |
| テスト | `python3 -m unittest discover -s scripts/tests` 全件 OK・`node --test 'workers/ask/test/*.test.mjs'` 239件 OK |
| `check` | 止まる理由なし |
| 報告の範囲の外のファイル | 無い。cloudflare との差分（docs を除く）: pro/ 1,100・houou/ 716・jwrc/ 325・wrcr/ 192・ouka/ 179、`assets/` の pro.js・league.js・nav.js・top_ask.js、`style.css`、`scripts/` の generate_pro_pages.py・generate_houou_pages.py・lib/results.py（PRP-25）・generate_ask_data.py・generate_ask_data_saikyo.py、テスト7ファイル、`workers/ask/` の data*.json 5つ・src 2つ・test 1つ、`sitemap-pages.xml`（上） |

## 報告

- 状態: 作業中
- ブランチ: work/1130-prp-pre
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-pre/docs/logs/CHAT-1201-PRP-32.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-pre
- 確認用URL: なし
- マージ: 未
- issue: #641・#644・#654
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 57db2bb2）: https://github.com/retroeater/mj-logs/tree/main/guide/57db2bb2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/57db2bb2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/57db2bb2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/57db2bb2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/57db2bb2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/57db2bb2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/57db2bb2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/47f7c6f5.md

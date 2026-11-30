# CHAT-1201-PRP-33

- 着手日時: 2026-12-01
- 対象issue: #641・#644
- ブランチ: work/1201-prp-pg
- 着手時HEAD: a414e7191

## 指示

【Claude作成】Claude Code 向け指示：PRP-32 で戻した変更のうち、画面の変更（PRP-23・25・26・31）だけを AI 検索の変更（PRP-29）を除いて cloudflare へマージし直す
Chat-Ref: CHAT-1201-PRP-33
マージ: 承認済み（チャットで。2026-12-01 に平野さんが、下の「止まる条件」〈マージの前: PRP-32 でマージした版から AI 検索の分を除いたものと一致する・AI 検索のファイルが cloudflare と同じ・noindex が全ページに残る・pro/ を外に見せる変更とワークフローの変更が無い・テスト・個別ページの AI 検索の欄が今の本番と同じ形。マージの後: ビルドの成功・本番のページの確かめ〉でマージしてよいと単独の問いで答えた。マージの後の確かめで外れたら、戻す指示を待たずに revert して止まる）
貼る時機: いつでも（新しいセッションを推奨。毎朝の作り直し〈日本時間の朝6時〜8時ごろ〉と重なる時間は避ける）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-prp-pg を使う（戻しのある cloudflare から作り直すため、work/1130-prp-pre は続けて使わない。work/1130-prp-pre と work/1101-prp-pub はこの指示では変えない）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-prp-pg origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページ・データだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-32 のログの `## 報告` を読み、状態が中断で、マージ（47f7c6f56..57db2bb21）と戻し（0fface350..b5f7d6572）が書かれていることを確かめる。PRP-32 のログの状態の末尾に ` / 続き: CHAT-1201-PRP-33` を足して push する。

## 目的
CHAT-1201-PRP-32 は、公開の前の変更をマージした後、本番の AI 検索の9問のうち1問（ローマ字の同名の選手）が外れたため、全部を戻した。外れたのは AI 検索（PRP-29）だけで、画面の変更は条件を全部通っていた。画面の変更だけを先に本番へ入れ直す。pro/ は未公開（noindex）のまま。

### 決定（2026-12-01、平野さん）
- 画面の変更と AI 検索の変更を分ける。画面の変更（PRP-23・25・26・31）だけを先にもう一度マージし、AI 検索（PRP-29）は、ローマ字と例文を直してから別にマージする
- マージは冒頭の「マージ:」の行のとおり。本番の AI 検索には質問しない
- 個別ページの例文「例：決勝に出たのは何回？」は、本番の答えで、決勝の回数に答えられていないと分かった（鳳凰戦の決定戦の回数を数えない・「この検索結果には決勝への進出回数は含まれておらず」）。AI 検索を直すときに選び直す（この指示ではしない）

### 前提（チャット側。平野さんの決定ではない）
- 入れる中身は「PRP-32 でマージした版（57db2bb21）から、PRP-29 の変更を除いたもの」。PRP-29 の変更は、CHAT-1130-PRP-29 のコミットが変えたファイル・行の全部（`workers/ask/`・`assets/nav.js`・`assets/top_ask.js`・`scripts/generate_ask_data*.py`・AI 検索のデータ・そのテスト・`docs/notes/ask-worker.md` の見込み。要確認）。pro/ の生成や `assets/pro.js` に PRP-29 の変更（選手名を画面へ渡す属性など）があれば、それも除く（今の本番の Worker が知らない項目を送らないため）
- 作り方は Code が決める（例: origin/cloudflare から作ったブランチに、今の cloudflare と 57db2bb21 の差分のうち PRP-29 の分を除いたものを当て、生成物は作り直す）。戻しを打ち消す形になるので、docs/notes/branch-operations.md「マージを戻すとき」を読み、履歴を書き換えない形で行う。`docs/decisions/`・`docs/logs/` は今の cloudflare の側を保つ（PRP-32 の戻しが残したもの）。`sitemap*.xml` の lastmod は手で書き換えない
- PRP-32 の後に cloudflare へ入ったほかの作業（毎朝の作り直し・ほかのセッションのマージ）は、今の cloudflare の側を保つ
- 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）。AI 検索（`/api/ask`）には送らない

## 手順
1. PRP-29 のコミットが変えたファイルと行を表にする。上の作り方で、画面の変更だけを作業ブランチに入れる。pro/ と4大会の個人成績を `regenerate-page.yml` で作業ブランチに作り直す
2. マージの前の止まる条件を全部ここで機械的に確かめ、結果を `## 経過` に書く: 57db2bb21 と作業ブランチの差分を種類ごとに数えた表（残ってよいのは、PRP-29 の分・`docs/logs/`・`docs/decisions/`・`sitemap*.xml`・PRP-32 の後に cloudflare へ入った変更・日付で動く生成物だけ。1件ずつ理由を書く）／origin/cloudflare と作業ブランチで、AI 検索のファイルに差分が無い／noindex の数／テスト（`python3 -m unittest discover -s scripts/tests` と `node --test 'workers/ask/test/*.test.mjs'`）／プレビュー（付かなければローカル）で、個別ページの AI 検索の欄が今の本番と同じ形（例文・送る本文）で開く。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）
3. 止まる条件に当たらなければ cloudflare へマージする（CLAUDE.md「ブランチ運用」。push の出力の範囲をログに書く）。Workers Builds が success になり、`mj-ask` のビルドが動かない（動いたら理由を書く）ことを確かめる。本番で、pro/ のトップ・個別ページ2つ（白鳥翔・節の無い選手）・4大会の個人成績1つが 200 で新しい形（pro/ は noindex あり）になったことを確かめる。#641・#644 に結果をコメントし、上の「決定」を docs/decisions/pros.md に足す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
マージの前（1つでも当たればマージしない）:
- 57db2bb21 との差分に、上の「残ってよいもの」で説明できない差がある
- origin/cloudflare と作業ブランチで、AI 検索のファイル（上の PRP-29 の分）に差分がある
- PRP-29 の変更が、画面の変更（PRP-23・25・26・31）と同じ行・関数に入り組んでいて、機械的に分けられない（分けずに、入り組んだ箇所を書いて止まる）
- 生成した pro/ の全ページに `<meta name="robots" content="noindex">` が残っていない（1件でも無い）
- `navbar.js` の「連盟プロ」の行き先・`index.html` のサイドメニュー・`llms.txt`・`_redirects`・`wrangler.jsonc`・`.github/workflows/` が origin/cloudflare から変わっている
- テストが1つでも落ちる、または `regenerate-page.yml` の `check` で止まる理由が出た（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 個別ページの AI 検索の欄が、今の本番と違う形になる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

マージの後（当たれば戻して止まる。戻し方は docs/notes/branch-operations.md「マージを戻すとき」）:
- Workers Builds のビルドが失敗した
- 本番の pro/ に noindex の無いページがある、または確かめたページが新しい形になっていない（15分で古いままなら、戻さずに「未確認の項目」へ書く。反映の遅れと区別するため）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-33.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1201-prp-pg
- ログ: https://github.com/retroeater/mj/blob/work/1201-prp-pg/docs/logs/CHAT-1201-PRP-33.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-prp-pg
- 確認用URL: なし
- マージ: 未
- issue: #641・#644
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b5f7d657）: https://github.com/retroeater/mj-logs/tree/main/guide/b5f7d657

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b5f7d657/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b5f7d657/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b5f7d657/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b5f7d657/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b5f7d657/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b5f7d657/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/47f7c6f5.md

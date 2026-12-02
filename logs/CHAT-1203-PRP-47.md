# CHAT-1203-PRP-47

- 着手日時: 2026-12-03
- 対象issue: #641
- ブランチ: work/1203-prp
- 着手時HEAD: 66e78772e

## 指示

【Claude作成】Claude Code 向け指示：「連盟プロ」（pro/）の公開・告知の前に、残っている項目（未着手・保留・公開の後に回したもの）をすべて棚卸しし、1件ずつ今回の公開に乗せられるかの材料を表にする（調査だけ）
Chat-Ref: CHAT-1203-PRP-47
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい〈調査だけの指示〉
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
pro/ の公開のマージ（公開のブランチ work/1101-prp-pub のマージ）と告知の前に、「連盟プロ」に関わる残りの項目をもれなく洗い出し、今回の公開に乗せるかを平野さんが1件ずつ決め直せる材料を作る。コード・issue・docs は変えない（変えるのはログだけ）。

### 決定（2026-12-03、平野さん）
- 告知動画は公開の後に作る（2026-11-15 の「公開のマージは告知動画の後」を置き換える）
- 「連盟プロ」について、告知の前に対応できるもの・未着手のもの・過去に保留したもの・公開の後に回したものを、すべて棚卸しして、今回の公開に乗せられるかを1件ずつ決め直す
- AI 検索（AI コンシェルジュ、mj-ask、#654）の問題は、この棚卸しの対象から外す

### 前提（チャット側。平野さんの決定ではない）
- 出どころの候補（ほかにもあれば足す。見た場所はすべてログに書く）:
  - `docs/decisions/pros.md`（公開のブランチと cloudflare の両方）の「公開の後に回す」「別の課題」「新サイト送り」「保留」「後で」「未決」に当たる行。PRP 系列（CHAT-1101-PRP-01 の棚卸し、CHAT-1130-PRP-21 の包括レビュー）と PRO 系列の決定
  - #641 の本文（「公開の後に回す」の一覧、公開の日の手順）と #219・#159・#405 など pro/ に関わる issue（閉じたものを含め、`gh issue list --state all --search` で pro・連盟プロ・jpml_pros・個別ページ）。#296 の sub-issue（新サイト送り）のうち連盟プロ・選手ページに関わるもの
  - `docs/notes/pro-pages.md`（公開の日の手順を含む）、docs/handover.md の連盟プロの行
  - コードの `簡略化:` のコメントのうち pro/ の生成（`scripts/generate_pro_pages.py` など）と pro/ の JS・CSS に関わるもの
  - チャット側の控え（チャット側が会話から書いた。docs に無いもの。要確認）: S16・K21（説明文・獲得タイトルの年、B13 と一緒）／L17・E7（URL 検査の枠）／L19（#693）／S10（#696、選手のカード・行の形の統一）／K14（検索欄の候補、#697）／K17（log/ から個別ページへ）／K23（N期出場）／SNS ID の重複したコードのまとめ（PRP-25）／段位・性別をトップの表の列・絞り込みのタブに足すか／L16（末尾「/」の無い URL は 404 のまま）／r/ から pro/ へのリンク（RYO-14）／#646（書籍の面に楽天の書籍データを使うか。データの保存期限 2026-12-22）／#238（#696 への参照）／#139（写真のリンク切れの点検の対象）／鳳凰 第38期後期の3名のリンクの確かめ／`regenerate-page.yml` の見出しのコメントの直し／2026-10-30 の価値提案の10案のうち第一弾に入れなかったもの（②⑥⑦⑩ など。番号と中身は CHAT-1030-PRO-01 のログ・docs で確かめる）
- 外すもの: AI 検索（`workers/ask/`・`assets/top_ask.js`・#654・mj-ask のビルド）だけに関わる項目。AI 検索と pro/ の両方に関わる項目は外さず、AI 検索に関わる旨を書く
- 公開の日の手順として既に決まっているもの（#13・#24・#82 を閉じる、#238・#139 の題を直す、P1 の後の #159 など5件を閉じる、Search Console の基準を取る 等）は、表の別の節に「公開の日に行う（決定済み）」としてまとめ、決め直しの対象にしない

## 手順
1. 上の出どころを順に読み、候補を集める。同じ項目は1行にまとめ、出どころ（決定の日付・Chat-Ref・issue 番号・ファイルと行）を全部書く。チャット側の控えの項目で、docs・issue に出どころが見つからないものは「出どころなし（チャット側の控えだけ）」と書く
2. 1件ずつ、次の列の表にする: 番号／項目（何をするか1行）／出どころ／今の状態（未着手・保留・公開の後に回した・新サイト送り 等と、いつ誰が決めたか）／今回の公開に乗せる場合の作業の見込み（触るファイル・生成物の作り直しの要否・指示の本数のめやす）／乗せる場合の気になる点（公開のブランチとの衝突、ほかの系列の持ち物、データの準備が要る 等）／Code の推奨（今回乗せる・公開の後・やめる のどれかと理由1行）
3. 表の後に、推奨ごとの件数と、平野さんに聞く順番の案（今回乗せる見込みが高く、ほかの項目の前提になるものから）を書く

## 止まる条件
- 棚卸しのために、コード・issue・docs を変える必要がある（変えずに止まって報告する）
- 同じ目的の棚卸しを進めている未マージの work/ ブランチ・着手中の issue がある
- 項目が 80 件を超える（集めた件数と出どころ別の内訳を書いて止まる。まとめ方を平野さんに聞く）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。表は `## 経過` に置き、`## 報告` の「判断が必要なこと」には推奨ごとの件数・聞く順番の案・出どころの見つからなかった項目を書く。表に選手の名前と属性を結び付けた行を書かない（例を挙げるときは名前だけ、または名前を伏せる）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-47.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1203-prp
- ログ: https://github.com/retroeater/mj/blob/work/1203-prp/docs/logs/CHAT-1203-PRP-47.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6a331465）: https://github.com/retroeater/mj-logs/tree/main/guide/6a331465

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a331465/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a331465/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a331465/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a331465/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a331465/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a331465/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/70d9d213.md

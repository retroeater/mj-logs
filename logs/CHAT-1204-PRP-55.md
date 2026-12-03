# CHAT-1204-PRP-55

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1203-prp-s1
- 着手時HEAD: 62b1bcbfc（origin/cloudflare 27f094895）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の公開の第1弾（work/1203-prp-s1）を cloudflare にマージし、本番で確かめる（AI 検索のデータの不具合の直しを含む）
Chat-Ref: CHAT-1204-PRP-55
マージ: 承認済み（条件: 下の「確かめ」で外れたら、戻す指示を待たずに下の「戻し方」で revert して止まる）
貼る時機: いつでも（CHAT-1203-PRP-54 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、作業ブランチ work/1203-prp-s1 への push と cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1203-prp-s1 を続けて使う（CHAT-1203-PRP-54 の続き。リモートにあり未マージのはず）。リモートに無い、またはマージ済み（`git merge-base --is-ancestor origin/work/1203-prp-s1 origin/cloudflare` が真）なら止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。公開のブランチ work/1101-prp-pub には push しない（公開の日まで残す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
pro/ を未公開（noindex）のまま、第1弾を cloudflare に入れる。12/7（月）の週次の運行で、楽天の書籍データの取り直しと AI 検索のデータの作り直しが動くようにする。

### 決定（2026-12-03〜04、平野さん）
- サイトマップの lastmod が、中身の変わらない約420ページで今日の日付になるのを受け入れる（CHAT-1203-PRP-54 の止まる条件。案1 の merge で履歴に公開のブランチの生成物のコミットが入るため。lastmod は手で書き換えない、#265）
- AI 検索のデータが作れない cloudflare 側の不具合（TRP-01〈33307e393〉で `title/search.json` の `p` の行が4つの値になり、`scripts/generate_ask_data.py:156` の `for name, _, entries in search["p"]` が落ちる。ask_data・ask_data_jwrc・ask_data_ouka・ask_data_wrcr）は、PRP がこのマージの指示で直し、TRP・AIC には伝言で知らせる
- プレビューの確かめ（2026-12-04、平野さん）: 鳳凰戦の個人成績（最近見た選手）・旧 `jpml_pros.html` は OK。AI 検索のカードは、プレビューからは `/api/ask` に届かない（`ALLOWED_ORIGIN` が本番、docs/notes/ask-worker.md）ので、マージの後に本番で確かめる
- 第1弾を cloudflare にマージしてよい（上の条件つき）

### 前提（チャット側。平野さんの決定ではない）
- 書籍の面: 平野さんが 2026-12-03 に「書籍」シートの列「著者等」を「登録名」に変えた（その登録名の選手の個別ページにだけ出す）。今の `scripts/generate_pro_pages.py` の `BOOK_AUTHOR = "著者等"` では読めず、書籍の面は全員分出ない（警告だけ）。pro/ は未公開なので、このマージでは直さない（次の指示で直す）。生成が止まるなら止まる条件
- `generate_ask_data.py` の直しは、`p` の行の4つ目の値（TRP-01 が足したもの。中身は `generate_title_pages.py` で確かめる）を受けて捨てる形でよい。`title/search.json` の `p` の行を読むほかの所（`git grep` で `search["p"]`・`["p"]` を洗う）も、同じ前提で落ちないかを見る
- 未マージの work/ ブランチとの重なり・cloudflare の進みは、マージの前に `docs/notes/branch-operations.md` の手順で確かめる（生成物の衝突は作り直しで解く。`docs/decisions/*.md`・`docs/logs/` の追記どうしは両方を残す）

## 手順
1. 直しとマージ: work/1203-prp-s1 に origin/cloudflare を取り込み（PRP-54 の後に cloudflare に入ったものがあれば）、`generate_ask_data.py` の直しとテスト1本（4つの値の行で落ちない）を足す。`docs/notes/pro-pages.md` の検査の説明（test_pro_pages.py の「公開の段〈noindex なし…〉」）を、戻した後の検査に合わせて直す。前のログ `docs/logs/CHAT-1203-PRP-54.md` の `## 報告` の状態の末尾に ` / 続き: CHAT-1204-PRP-55` を足す。テスト（CLAUDE.md の Python・Node すべて）が通ったら cloudflare へマージする（マージの SHA を控える）
2. マージで動く作り直しを待つ: マージの push で動く `regenerate-page.yml`（all）と、`workers/ask/**` が変われば `Workers Builds: mj-ask`、`Workers Builds: mj` の結論を見る。ask_data 系4つが生成されたか（飛ばしていないか）を確かめる。all が動かない場合は、作業ブランチではなく cloudflare を ref にして `regenerate-page.yml` を `target_page: all` で手動実行する（スプレッドシートを読み書きする実行〈ほかのセッションの分を含む〉が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる）
3. 本番の確かめ（https://ryoei.pro、UA に mj-internal を付ける）:
   (a) pro/ のトップ・個別ページ1件・比較ページに noindex がちょうど1つ・canonical なし、`/sitemap.xml` に `sitemap-pro.xml` が無い、ナビ・`/`・`llms.txt` に `/pro/` への行き先が無い
   (b) `/pro/<slug>/plans.ics` の応答に `X-Robots-Tag: noindex` が付く（PRP-54 の未確認の項目）
   (c) houou/players/ に `mj:recent-players:houou` の印があり、headless Chrome で古いキー `mj:recent-players` に入れた値が新しいキーに引っ越す
   (d) AI 検索のカード: headless Chrome で本番のナビの AI 検索に「白鳥翔の鳳凰戦の成績は？」を1問だけ送り、答えとカードが出ること、カードの丸が写真（`pro/search.json` から引いたもの）であること、2枚以上なら「ほか N件」の表記であることを見る（1日の上限を使うので1問だけ。答えが「答えられません」なら原因を Workers Logs ではなく応答の status で切り分ける）
   (e) 2 の ask_data 系4つの生成と mj-ask のビルド（動いた場合）が success

## 戻し方（「確かめ」で外れたとき。戻す指示を待たずに行い、止まる）
- (a) が外れた（pro/ が見つかる状態になった）: マージのコミットを `git revert -m 1 <マージの SHA>` で戻して cloudflare へ push し、止まる
- (d) が外れた（カードが出ない・壊れる・JS のエラー）: `assets/top_ask.js` だけを、マージ前の cloudflare の形に戻すコミットを cloudflare へ push し、止まる
- (b)(c)(e) が外れた: 戻さずに止まって報告する（未公開の中の差、または作り直しの失敗で、利用者に見える害が無いため）

## 止まる条件
- マージの前の取り込みでコードの衝突が出て、上の前提で解き方が決まらない
- テストが落ちる（自分の変更で落ちると分かっているテストは直してよい）
- 書籍のシートの列名の変更で pro/ の生成が止まる（警告で済めば止まらない）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、全ページの作り直しを待つため、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（3 の (a)〜(e) を1行ずつ、見たものと結果で）
- マージは冒頭の「マージ:」の行のとおり。#641 に第1弾のマージの SHA と、公開の日に revert する戻しのコミットの SHA をコメントする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-55.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。origin/work/1203-prp-s1 は 62b1bcbfc で未マージ、origin/cloudflare は 27f094895 のまま（取り込むものなし）
- 直し（309a219a7）: `generate_ask_data.py` の `finals_data` で `p` の行を3つの値で受けていたのを、`player[0]`（名前）・`player[2]`（期と順位）の添字で読む形に。4つ目は `generate_title_pages.py` の `build_search_data` が足した「東京・30期」の文字列。テスト `test_row_with_extra`（4つの値の行）を足し、修正前のコードでは `ValueError: too many values to unpack (expected 3)` で落ちることを確かめた。実データの `title/search.json`（行は4つの値）で `finals_data` が42期分を返すことも確かめた
- ほかの読み手: `git grep '["p"]'` で洗った。title/search.json の `p` を読むのは `generate_pro_pages.py`（767・776・787行、添字で読む）と `assets/title.js`（194行、添字）で、4つの値でも落ちない。`generate_pro_pages.py` の 417・816行と `generate_saikyo_pages.py` は最強戦のデータで別物。top_ask.js・pro.js・workers/ は pro/search.json を読む
- docs（da2b8e4fb）: `docs/notes/pro-pages.md` の test_pro_pages.py の説明を、戻した後の検査（noindex がちょうど1つ・canonical なし、`sitemap-pro.xml` の検査なし）に直した。`docs/logs/CHAT-1203-PRP-54.md` の状態に「 / 続き: CHAT-1204-PRP-55」を足した
- テスト: Python 2,595 件 OK、Node は ask 243・pros-redirect 8・scheduler 47 がすべて pass
- レビュー（新しい文脈のサブエージェント、差分 de6908d7d..da2b8e4fb）: 問題なし。直さなくてよい点として `generate_pro_pages.load_titles()` の docstring が `p` を3つの値で書いている（差分の外）

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1203-prp-s1
- ログ: https://github.com/retroeater/mj/blob/work/1203-prp-s1/docs/logs/CHAT-1204-PRP-55.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-prp-s1
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a8f31210）: https://github.com/retroeater/mj-logs/tree/main/guide/a8f31210

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a8f31210/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/27f09489.md

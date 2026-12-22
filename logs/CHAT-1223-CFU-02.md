# CHAT-1223-CFU-02

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-cfu-redir
- 着手時HEAD: 29105457865e257ba7cffbc9cb68d8a2127d8b51

## 指示

【Claude作成】Claude Code 向け指示：/pro/ 直下の JSON を1段下へ移し、選手ごとの末尾「/」の 301（約1,100行）を1行にまとめる

Chat-Ref: CHAT-1223-CFU-02

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-cfu-redir を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-cfu-redir の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-cfu-redir を使う（CHAT-1223-CFU-01 の work/1223-cfu とは分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
`_redirects` の静的な行（2026-12-23 に約1,365行、上限 2,000）の大半を占める `/pro/<slug>` → `/pro/<slug>/` の 301 を、動的な1行 `/pro/:slug  /pro/:slug/  301` にまとめ、選手が増えても行が増えないようにする。ページの見た目と動きは変えない。

### 決定（2026-12-23、平野さん）
- 末尾「/」の転送の行をまとめて減らす作業を、前倒しで行う
- 方式は `_redirects` の1行（`/pro/` 直下の JSON を1段下へ移し、`/pro/:slug` の1行で受ける）。Cloudflare の Redirect Rule は使わない
- この2つで、2026-12-03 の決定（在籍者の slug を1行ずつ書く・`_redirects` が 1,800行を超えたら Worker へ移す）を置き換える

### 前提（チャット側。平野さんの決定ではない）
- 前例: `/quiz/`。JSON を `quiz/json/` に置き、`/quiz/index.html  /quiz/  301` の静的な行と `/quiz/:slug  /quiz/:slug/  301` の動的な行で受けている（`_redirects` のコメント、`scripts/generate_quiz_pages.py` の `DATA_SUBDIR`、docs/decisions の決定34）。`data` という名前のディレクトリは `.assetsignore` で深さを問わず外れるので使わない。置き場所の案は `pro/json/`
- `/pro/` 直下のファイルは5つ: `index.html`・`search.json`・`plans.json`・`marks.json`・`compare.json`（2026-12-23 の `git ls-tree`）
- 読む側として見つけたもの（grep。漏れがありうるので手順1で洗い直す）:
  - JS: `assets/marks.js` の `DATA_URL`、`assets/top_ask.js` の `PRO_SEARCH_URL`、`404.js`（`/pro/search.json`）
  - HTML に焼く属性: `generate_pro_pages.py`（`data-search-url`・`data-compare-url`）、`generate_live_pages.py`（`data-index`）、`generate_calendar_page.py` の `PLAYER_INDEX`、`generate_top_page.py` の `PLANS_URL`
  - 生成のときに読む側: `lib/pro_search.py` の `PRO_SEARCH`（houou・pro_sns・ask の生成が使う）、`generate_ask_data_schedule.py` の `PLANS_PATH`、`generate_top_page.py` の `PRO_SEARCH`・`PRO_PLANS`、`generate_ryoei_pages.py` の `PRO_SEARCH`、`generate_quiz_pages.py` の `PRO_COMPARE`・`PRO_INDEX`、`feed_updates.py`、`check_meibo.py`
  - テスト: `test_pro_compare.py`・`test_top_page.py`・`test_pro_pages.py` の `RedirectsTest`・`test_pro_sns.py`（`# pro: generated` の区画を読む）・`test_trailing_slash_redirects.py` ほか
- pro/ より先に動く生成（houou など）は前の生成の `pro/search.json` を読む。同じコミットで JSON を移しておかないと、最初の生成で旧名などが落ちる
- 旧い URL: デプロイの前に開いたタブの JS が旧い場所を読むので、4つの JSON に静的な 301（`/pro/search.json  /pro/json/search.json  301` など）を置く。外すトリガは「入れてから30日が過ぎたら」とし、docs/notes/redirects.md に入れた日と外す日を書く
- `/pro/compare`・`/pro/sns` も動的な1行で受けられる見込み（（要確認）。`/pro/sns` には今、静的な行がある）
- 在籍しない名前の `/pro/<何か>` は、今は直接 404、変更の後は `/pro/<何か>/` へ 301 してから 404 になる。受け入れる
- 動的な行は、静的な行より後ろに置く（docs/notes/redirects.md「常設」の表の理由）。`/pro/:slug/2026`・`/pro/sns/:slug/` など既にある動的な行との順も確かめる
- 毎朝 04:00 JST の運行が pro/ などを作り直す。作業がこれをまたいだら、マージの前に origin/cloudflare を取り込んで作り直す
- 変わる見込みの生成物: pro/・live/・calendar/・トップの HTML（焼いた JSON の場所）と sitemap の lastmod。再生成でシート側の変更が混ざるのは許す

## 手順
1. 4つの JSON を読む・書く・検査する所をリポジトリ全体（`docs/logs/` などの記録を除く。ワークフローと `workers/` を含む）で洗い出し、一覧をログに書く。上の「前提」に無いものがあれば範囲に加える
2. JSON を移し、読む側・書く側・テストを新しい場所に替える。`_redirects` は `# pro: generated` の区画の slug の行をやめ、動的な1行、`/pro/index.html` の行、旧い JSON の 301 にする。次を確かめる検査を残す
   - pro/ 直下に、動的な1行に当たってしまうファイルが無い（静的な行で受ける `index.html` を除く）
   - `/pro/<slug>`・`/pro/compare`・`/pro/sns` が末尾「/」付きへ1回の 301 で着く
   - 旧い JSON の URL が新しい場所へ着く
3. 影響するページを再生成し、プレビューで次を確かめてからマージする。変更の後、docs/notes/redirects.md・docs/notes/pro-pages.md ほか、旧い場所と「1,800行」を書いた文書を今に合わせる
   - `/pro/` の検索と比較ページ、`/live/` の人名の候補、`/calendar/` の選手の検索、トップのお気に入りの予定、AI 検索の選手のカードの写真、ケーキと輪の印、404 の「もしかして」が、変更の前と同じに動く
   - `/pro/<slug>`（slug に `.` を含む）が 301 → 200、`/pro/<slug>/plans.ics`・`/pro/<slug>/2026/` が今までどおり
   - マージの後、同じ URL を本番でも確かめる（15分で本番が古いままなら「未確認の項目」に回して完了にする）

## 止まる条件
- `/pro/:slug` の1行が、プレビューで `/pro/<slug>/`・`plans.ics`・`2026/`・JSON など、当たってはいけない URL に当たる
- 同じ目的の open issue か未マージの work/ ブランチがある
- 未マージの work/ ブランチが `redirects_content()`・JSON の場所を決める定数の行・`_redirects` の `# pro: generated` の区画を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分に、JSON の場所・`_redirects`・再生成で混ざるシート側の変更・sitemap の lastmod で説明できないものがある
- `check_asset_limits.py` で静的・動的のどちらかが上限を超える、または静的な行が 400 を超えて残る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- 変更の前と後の `_redirects` の静的・動的の行数をログに書く
- 決定を docs/decisions/cloudflare.md に足し、2026-12-03 の決定に置き換えの注記を付ける
- 旧い JSON の 301 を外す日を「## 報告」に書く（カレンダーの予定はチャット側が作る）
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-CFU-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し（`CFU` はこのセッションの識別子）。リモートに `work/1223-cfu-redir` は無し。雛形の行の欠けは無し
- 止まる条件: 同じ目的の open issue は無し（#568 は四半期の棚卸しの常設）。未マージの work/ のうち `scripts/generate_pro_pages.py`・`assets/top_ask.js` を変えているもの（1204-prp-nenpyo・1223-pfm・1223-uix-pro）は、`redirects_content()`・JSON の場所の定数の行・`_redirects` を変えていない
- 手順1 の洗い出し（`docs/logs/`・決定・archive を除く全体。ワークフロー・`workers/` を含む）
  - ブラウザが読む: `assets/marks.js`・`assets/top_ask.js`・`404.js`（JS の中の URL）、`pro/index.html`・`pro/compare/index.html`・`live/index.html`・`calendar/index.html`・`index.html`（焼いた属性）、**`start/index.html`（手書きの `data-index`。前提に無かったので範囲に加えた）**
  - 生成・検査が読む: `lib/pro_search.py`（houou・title・live・saikyo・番組・pro_sns・ask・`check_meibo.py`・`pro_year_card.py` がこれを通す）、`generate_top_page.py`（`feed_updates.py` も）、`generate_ryoei_pages.py`、`generate_quiz_pages.py`、`generate_ask_data_schedule.py`（`generate_pro_pages.py` の定数を通す）
  - 書く: `generate_pro_pages.py` だけ
  - テスト（前提に無かったもの）: `test_search_match.py`・`test_search_variants.py`（索引のディレクトリの一覧）、`test_regenerate.py`（`_redirects` を pro_pages の出力に数える検査）、JS の見本のデータの URL
  - ワークフロー: `regenerate-saikyo.yml` のコメントに `pro/plans.json` があるだけ（読まない）。ワークフローの変更には手動実行の確かめが要るため、触らず旧い記述のまま残した。`workers/` は `schedule.mjs` のコメントだけ
- 手順2: JSON は `pro/json/` へ `git mv`。`_redirects` の `# pro: generated` の区画は、残る行がどれも生成で変わらないため区画ごとやめて手書きの行にし、`redirects_content()` と、`regenerate.py` の pro_pages の出力の `_redirects` を外した。`/pro/sns` の静的な行も外した（動的な行が受ける）
- `_redirects` の行数: 前 静的 1,346・動的 19 → 後 静的 252・動的 20
- 検査は新しい `scripts/tests/test_pro_redirects.py`（直下のファイルは index.html だけ・1回の 301・旧い JSON・1段下のファイルに当たらない・公開のファイルが旧い場所を読まない・静的な行の並びと 400 行）。`test_pro_pages.py` の `RedirectsTest` を置き換えた
- テスト: Python 3947件 OK、JS 416件・Worker mj-ask 417件 pass
- 手順3 の再生成: 作業ブランチで `regenerate-page.yml` を手動実行（pro_pages・live_pages・calendar_page・top_page、実行 51133980845）→ success・「変更なし」。コミットした生成物が生成の出力と一致した（差分に説明できないものは無し。sitemap の lastmod も動いていない）
- プレビューの転送（転送を追わずに状態と Location を見た）: `/pro/<slug>` は 1,097 件の全部が 301 → `/pro/<slug>/`（`.` を含む slug・`/pro/compare`〈クエリは引き継ぐ〉・`/pro/sns` も1回の 301 → 200）。`/pro/<slug>/`・`/pro/<slug>/plans.ics`・`/pro/<slug>/index.html`・`/pro/<slug>/2026/`・`/pro/sns/likes/`・`/pro/json/*.json` は 200 のまま、旧い JSON の4つは 301 → `/pro/json/…`。無い名前は 301 → 404。食い違い 0 件
- プレビューの動き: 本番（変更前）とプレビューで同じ操作を Playwright で行い、出た文字・リンク・写真を比べた。`/pro/` の検索、比較ページ、`/live/` の人名候補、`/calendar/` の選手検索、`/start/` の検索、AI 検索の候補と選手カードの写真（応答は見本に差し替え）、ケーキ・輪の印、404 の「もしかして」（「/」の有無の両方）、トップのお気に入りの予定（下記）が一致。JS の例外は前後とも 0 件。読んだ JSON はすべて `/pro/json/` の 200
- 自己レビュー（新しい文脈のサブエージェント、1往復）: 要修正 0 件

| 指摘 | 扱い |
|---|---|
| `test_pro_redirects.py` のコメントの「約270行」が実測 252 と違う | 直した |
| `redirects.md` の旧い JSON の4行が同じ説明を繰り返す | 見送り（1行ずつ読め、まとめて消すため） |
| 焼いた属性の相対パスの行き先を見る検査を足す | 見送り（比較ページの属性は `test_pro_compare.py`、動きはプレビューで見た） |
- 全ページの再生成（`all` の dry_run、実行 51134862214）: 生成は成功し「変わったファイル 0 件」。実行そのものは、続く新旧の比べのステップに渡した `compare_ref` の書き方の誤り（`cloudflare`。`origin/` が要る）で failure。変わったファイルが 0 件なので、比べは回し直していない
- check-assets: 作業ブランチで手動実行 → success（実行 51135386695、993ba2a425）
- マージ前の取り込みで `scripts/tests/test_top_page.py` の1か所が衝突した。CHAT-1223-PFM-05 が読む先を `log/search.json` から `log/shops.json` に替え、こちらは同じ段落のコメントの JSON の場所を替えていた。両立するので両方を残した（解いた後）:

  ```python
        # 実物の log/shops.json と pro/json/search.json: 投稿者のうちプロの人数だけ候補になる(件数は人の数より多くならない)
        people = json.loads((g.REPO_ROOT / "log" / "shops.json").read_text(encoding="utf-8"))["people"]
  ```

  取り込んだ後のテスト: Python 3958件 OK、JS 426件・Worker mj-ask 417件 pass。取り込んだ分に旧い JSON の場所を読む所は無し
- マージ: `git push origin work/1223-cfu-redir:cloudflare`（b3ad48844f）。直前の取り込み（3023755a0b）で check-assets success（実行 51136389575）、pro_pages・log_pages・saikyo_pages・top_page の dry_run「変わったファイル 0 件」（実行 51136393338）。その後に入ったのは別の指示のログと bot の lastmod だけ
- 本番の確かめ: Workers Builds success。反映の途中（03:32 JST ごろの数十秒）は新旧の版が混ざり、`/pro/` の検索・`/live/` の人名候補・比較ページがデータを読めなかった（比較ページは「選手のデータを読み込めませんでした」）。03:33 JST に取り直すと、プレビューと同じ URL・同じ操作の結果がすべて一致し、転送の食い違いも 0 件（在籍者 1,097 件を含む）

## 報告

- 状態: 完了
- ブランチ: work/1223-cfu-redir
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-CFU-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-cfu-redir
- 確認用URL: https://ryoei.pro/pro/ryoei.hirano.30 （「/」付きへ移る）、https://ryoei.pro/pro/compare/
- マージ: 済（b3ad48844f）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目:
  - 旧い JSON の 301（4行）を外す日: 2027-01-22 を過ぎたら（入れた日 2026-12-23）。外すものは docs/notes/redirects.md「別名」の表にある。カレンダーの予定はチャット側で作る
  - `_redirects` の行数は、静的 1,346 → 252、動的 19 → 20
  - 反映の途中の数十秒だけ、本番で選手の検索・人名候補・比較ページのデータが読めなかった。いまは直っている
  - `.github/workflows/regenerate-saikyo.yml` のコメントに旧い場所 `pro/plans.json` が1か所残る（動きには影響しない。次にこのワークフローを変える指示で直す）
- エラー: 全ページの dry_run の新旧の比べだけ、比較先の指定の誤りで失敗した。生成は成功し、変わったファイルは 0 件（経過）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a72c328b）: https://github.com/retroeater/mj-logs/tree/main/guide/a72c328b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f6aa1a3b.md

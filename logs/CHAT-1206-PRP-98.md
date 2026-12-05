# CHAT-1206-PRP-98

- 着手日時: 2026-12-06
- 対象issue: 未定（起票の要否を確かめる）
- ブランチ: work/1206-prp-mens
- 着手時HEAD: 045d9e58c

## 指示

【Claude作成】Claude Code 向け指示：saikyo_mens.html（麻雀最強戦の読者アンケート）を退役させる（転送しない・404）
Chat-Ref: CHAT-1206-PRP-98
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1206-PRP-97 と並行してよい。作業ブランチを分けてあるので、別のセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-prp-mens の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-prp-mens を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-prp-mens origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
`saikyo_mens.html`（「読者アンケート | 麻雀最強戦」。麻雀最強戦の読者アンケートのエントリー選手を並べた年1回の単発企画のページ）を退役させる。ページ・生成スクリプト・それだけが使う lib の関数・CSS・テスト・文書を片付け、旧 URL は転送しない（404）。この指示ではマージせず、差分を作って判断待ちで止まる。

### 決定（2026-12-06、平野さん）
- `saikyo_mens.html` をページごと退役する（08:25。CHAT-1205-PRP-94 の表 #7〈ブック「mj_saikyo_mens」の読まないタブ・列〉への回答）
- 旧 URL は転送しない（404）（08:26）。後を継ぐページが無い単発企画のため、`video_en.html`（#617）・`rh_paifu.html`（#673）の退役と同じ扱い
- ブック「mj_saikyo_mens」は、マージの後に平野さんが手で消す（または保管する）。この指示ではスプレッドシートを変えない

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-06 の origin/cloudflare で見た事実（要確認）:
  - `saikyo_mens.html` の title は「読者アンケート | 麻雀最強戦 | ryoei.pro」、description は「麻雀最強戦の読者アンケートのエントリー選手90名をまとめています。」
  - ナビ・ほかのページの HTML・JS からのリンクは無い。サイトマップには載っていない（`sitemap-pages.xml` の5行目のコメントに「年1回の単発企画用。常設ページではない」として除外の記述だけがある）
  - `git grep -l saikyo_mens`（docs/logs・docs/decisions・docs/gsc を除く）に出るのは: `saikyo_mens.html`・`scripts/generate_saikyo_mens.py`・`scripts/lib/page.py`・`scripts/check_sheets_reader.py`・`scripts/update_sitemap_lastmod.py`・`scripts/tests/test_simple_pages_check.py`・`style.css`・`sitemap-pages.xml`・docs（`static-generation.md`「ページの一覧」の型A の行ほか、`search-for-agents.md`・`site-findings.md`・`lighthouse-baseline.md`・`review-followup-instructions.md`・handover-archive）
  - `table.js` は `rh_results.html`・`rh_results_detail.html` も読む（消さない。`saikyo_mens` を名指しするコメントだけの扱い）
- 消すか残すかの基準は CHAT-1205-PRP-84 と同じ（saikyo_mens だけのためにあるものは消す。ほかの使い手があるものは残し、名指しの記述だけ直す。部品の一部だけを使うなら、その分だけ消す）。`scripts/lib/page.py` の型A の部品に、使い手が `saikyo_mens` だけになる分岐（例: X アカウントの無い行のフォールバック）があれば、その分岐も消す
- `regenerate.py` からページを外すと、`regenerate-page.yml` の入力・all の段・`docs/notes/static-generation.md`「ページの一覧」の件数が変わる見込み（要確認）。ワークフローを変えるときは CLAUDE.md「ブランチ運用」のとおり手動実行で確かめる
- 退役の記録: 同じ主題の issue を `gh issue list --state all --search "saikyo_mens"` で探す。無ければ「saikyo_mens.html（読者アンケート）を退役する」の issue を起票し、着手中のコメントを書く（閉じるのはマージの指示）。転送の一覧（docs/notes/redirects.md）には「転送しない退役」の記録の形があれば、それにならって書く

## 手順
1. 洗い出し: `git grep -n -e saikyo_mens -e generate_saikyo_mens`（リポジトリ全体。docs/decisions・docs/logs・docs/gsc・handover-archive の過去の行は除く）と、`generate_saikyo_mens.py` が使う lib の関数・定数の呼び出し元を調べ、ログの `## 経過` に表（場所 → 処理〈消す・記述だけ直す・残す〉→ 理由）を全件で書く。`git branch -r --no-merged origin/cloudflare` の各ブランチが同じファイルの同じ関数・節を変えていないかも見る
2. 片付け: 表のとおりに消す・直す。`python3 -m unittest discover -s scripts/tests`・`python3 scripts/regenerate.py --list` が通ること、全ページの dry run の比べ（`regenerate-page.yml` を作業ブランチの ref・target_page all・dry run・比べの相手は `origin/cloudflare`）で、消したページのほかに配信するページの差が無いことを確かめる。ワークフローを変えたら、その手動実行も行う。成果物とログは別のコミット。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. 文書: 今あるもののように書いた記述を直す（`static-generation.md`「ページの一覧」の件数と型A の行、`sitemap-pages.xml` のコメント、handover.md の該当行があればそれも）。過去の計測・経緯の記録（`lighthouse-baseline.md` の計測値など）は残す。`## 報告` の「判断が必要なこと」に、マージの後に平野さんがブック「mj_saikyo_mens」を消してよくなること、閉じる issue とコメントの案を書く

## 止まる条件
- 前提の事実が実物と食い違い、消すか残すかが変わる（ナビやほかのページからのリンクがある、など）。その項目は消さずに進め、報告に書く
- saikyo_mens 以外のページの生成物が変わる（差分の一覧を報告に書いて止まる）
- テスト・ワークフローの手動実行が、この変更で落ちる（直せるものは直してよい。直せなければ止まる）。変更と無関係な失敗は、原因を報告に書いて止まらない
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じ行・関数・節を変えている（work/1205-top は `docs/notes/static-generation.md` を変えている）。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる
- 同じ主題の issue に他セッションの着手中コメントがある

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PRP-98.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き（貼る時機は「別のセッションに貼る」だが、PRP-97 は完了済みのため同じセッションで続けた）。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1206-prp-mens は無い → `git checkout -b work/1206-prp-mens origin/cloudflare`（045d9e58c）

## 報告
- 状態: 作業中
- ブランチ: work/1206-prp-mens
- ログ: https://github.com/retroeater/mj/blob/work/1206-prp-mens/docs/logs/CHAT-1206-PRP-98.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9f56d33c）: https://github.com/retroeater/mj-logs/tree/main/guide/9f56d33c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9f56d33c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md

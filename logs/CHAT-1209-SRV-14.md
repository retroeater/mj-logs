# CHAT-1209-SRV-14

- 着手日時: 2026-12-09
- 対象issue: なし（ドキュメントのみ）
- ブランチ: work/1209-srv
- 着手時HEAD: e08b399fc1（origin/cloudflare へ早送りした後）

## 指示

【Claude作成】Claude Code 向け指示：SRV のチャットの申送り（振り返りの知見4件を手順に書き残し、未記録の決定2件と振り返りを記録する。ドキュメントのみ）
Chat-Ref: CHAT-1209-SRV-14
マージ: 判断待ちで止まる（規則を足す指示のため。平野さんが差分の要点を見てから、マージの指示を別に出す）
作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: CHAT-1209-SRV-13 のマージの後（cloudflare に cdcc4cc8e6 が入っていること）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。`git merge-base --is-ancestor cdcc4cc8e6 origin/cloudflare` が偽なら、何もせず止まる。

## 目的

SRV のチャット（CHAT-1209-SRV-01〜13。サイトの包括レビュー・issue の棚卸し・全体の直しの段1〜2）の振り返りで出た知見のうち、手順に落とせる4件を文書に書き残す。あわせて、まだ docs に無い平野さんの決定2件と、振り返りの記録を docs/decisions に入れる。コード・生成物・テストは変えない。

### 決定（2026-12-09、平野さん）

- SRV のチャットの振り返り（同じチャットの Fable 5.2 による読み直しを含む）を受けて、申送りを指示した（足す規則の中身と層はチャット側の案。平野さんは、差分を見てからマージを決める）
- 退役した docs/new-site-design.md から移す決まりは、今も有効な4件だけにする（URL の構造を保つ／ページごとに内容が分かるタイトル／スパークラインは使わない／画面設計の原則／`sheets.py` の汎用性を保つ、のうち CHAT-1209-SRV-04 の報告の一覧で「今も有効で移す先がはっきりしている」とした4件。今日の決定で書き換えが決まっているもの〈トーン・選手一覧は表・theme-color・自動再生なし・色の変数の名前〉は、design.md の書き直しで今日の決定の文面として書く。「一度に描画する行数を抑える」は全件を HTML に入れる決定と食い違うので移さない。レーダーチャートは #702 に出どころをコメントする）。移す作業は、ガイド文書の2本目の指示で行う
- docs/handover.md 6章の「`docs/new-site-design.md`・`docs/astro-migration-study.md` | 退役…」の行は、上の4件を移す指示と同時に消す
- 包括レビューの指摘 A1（楽天のクレジットの「新しいタブで開く」の読み上げを `<a>` の中へ入れる）は、2026-09-21 の決定（配られた HTML を変えない）により直さない（CHAT-1209-SRV-12 の節に記録済みなら、重ねて書かない）

### 知見 → 選んだ層 → 理由

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 最上位に新しいフォルダ（`<名前>/index.html`）を足すと、`navbar.js` の分岐（新しい形のナビ・帯の幅）と、AI 検索の系統の一覧（`assets/nav.js` の `ASK_SECTION_DIRS`・`workers/ask/src/ask.mjs` の `SECTIONS`・`docs/notes/ask-worker.md` の表・`scripts/tests/test_top_page.py` の `dirs`）への追加が同じマージで要る。SRV-12 は指示の範囲に入れておらず、判断待ち → 伝言2枚 → SRV-13 になった | 推論的センサー（Code と指示を作る側が読む手順）: docs/new-page-checklist.md「作る段の確かめ」に1行 | 計算的センサーは既にある（`test_top_page.py` が、フォルダと一覧の過不足のない一致を確かめる）。足りなかったのは、指示を作る段で範囲に入れること。新しいページを作る指示は、このチェックリストを必ず読む |
| `docs/notes/` に文書を足す指示は、docs/handover.md 6章の表の1行を同じ指示の範囲に入れる。SRV-10 は範囲に入れておらず、判断待ち → SRV-11 になった | ガイド文: docs/notes/chat-routines.md「指示の種類ごとの確かめ」に1行 | 計算的センサーは既にある（`test_handover_notes_table.py`）。Code は正しく止まった。足りなかったのは、チャット側が指示の範囲に入れること |
| 平野さんに選択肢を出す前に、同じ主題の既決を docs/decisions で検索する（主題の語で `grep`）。既決があれば、それを示したうえで「置き換えるか」を伺う。SRV は `security.txt`（見送りの既決）と `llms.txt` の件数（載せない既決）を示さずに伺った | ガイド文: 同じ節に1行 | チャット側の会話の中の手順で、テスト・hook では確かめられない。Code の着手前の確認（指示文と既決の食い違い）は既にあり、SRV-02 で実際に見つかったが、問いを出した後になる |
| issue を「閉じる候補」「不要」と平野さんに出す前に、その番号を指している文書・ほかの issue を検索する（`grep -rn '#番号' docs/ scripts/ .claude/` と REST の `search/issues`）。受け皿として指されていれば、候補から外すか、指し先の付け替えを案に含める。SRV は #430・#654 を本文と最新コメントだけで見立て、Code の調べで受け皿と分かった | ガイド文: 同じ節に1行 | チャット側の調べの手順。issue の参照を機械で常時確かめる仕組みは、この2件のために作るほどではない |

### 前提（チャット側。平野さんの決定ではない）

- 足す行は、規則と理由の一句だけにする（事例・番号の羅列は書かない。要るなら docs/notes/handover-archive-2026.md へ）。文面の案:
  - docs/new-page-checklist.md「作る段の確かめ」: 「最上位に新しいフォルダを足すときは、`navbar.js` の分岐（新しい形のナビ・帯の幅）と、AI 検索の系統の一覧（`assets/nav.js` の `ASK_SECTION_DIRS`・`workers/ask/src/ask.mjs` の `SECTIONS`・`docs/notes/ask-worker.md` の表）を同じマージで足す（`test_top_page.py` がフォルダと一覧の一致を確かめる。受け持ちは TOP・AIC なので、指示を作る前に差分の形を伝える）」
  - docs/notes/chat-routines.md「指示の種類ごとの確かめ」: 「`docs/notes/` に文書を足す指示: docs/handover.md 6章の表の1行を範囲に入れる（`test_handover_notes_table.py` が確かめる）」
  - 同じ節: 「平野さんに選択肢を出す前: 主題の語で docs/decisions を検索し、既決があれば示したうえで置き換えるかを伺う」
  - 同じ節: 「issue を閉じる候補・不要と出す前: その番号を指す文書とほかの issue を検索し、受け皿として指されていれば候補から外すか、指し先の付け替えを案に含める」
- 既に同じ趣旨の行があれば、足さずにその行を直す（重ねて書かない）。食い違う行があれば、足さずに報告する
- 追記先の残り容量を測る: docs/notes/chat-routines.md と docs/new-page-checklist.md のバイト数（足す前と後）。上限のある4文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）は、この指示では変えない
- docs/decisions への記録
  - docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-14）` の節で「決定」を書く
  - docs/decisions/operations.md に、ほかのチャットの申送りの節（例: CHAT-1209-RYO-18 の節）と同じ形で、足した規則と「振り返りの記録」を書く。振り返りの記録の中身（チャット側の振り返りで、平野さんが1件ずつ承認したものではない、と明記する）:
    - うまくいかなかったこと: 「フッター」を `<footer>` と取り違えて報告を作り直した／既決を示さずに伺った（`security.txt`・`llms.txt` の件数）／既決と食い違う指摘（A1）／閉じる候補の見立ての外れ（#430・#654）／issue 番号の書き誤り（基準の計測を #262 と書いた。#737 を起票して直した）／指示の範囲の見積もり（SRV-10・SRV-12）／成り立たない選択肢を出した（SRV-12 のマージの問いの案 C は、テストの仕組み上できない順だった）／AI 検索の文脈の見立てが、実際の質問の集計で裏づけられなかった
    - 事実: SRV-01〜13 は完了。全体の直し（#734）は段1（基準の計測、#737）が済み、段2は `/about/` が未公開で本番に入った所まで（公開は #740、平野さんの文面の確かめ待ち）。SRV では今回が最初の振り返り（前回の約束は無い）
    - 次に SRV を継ぐチャットの振り返りで確かめる約束: (a) 問いを出す前に docs/decisions を検索したか (b) 新しいフォルダ・新しい docs/notes の文書を足す指示で、波及する箇所を範囲に入れたか (c) issue を閉じる候補に挙げる前に、参照元を検索したか (d) 選択肢を出す前に、その案が実物の仕組み（テスト・決まり）で成り立つかを確かめたか

## 手順

1. 追記先の2文書と docs/decisions の該当の節を読み、同じ趣旨・食い違う行が無いかを確かめる。バイト数を測る。
2. 規則を4行足し（文書ごとにコミットを分けなくてよい。ログとは分ける）、docs/decisions に記録する。`python3 -m unittest discover -s scripts/tests` を回す。
3. `## 報告` に、足した行の全文（文書と節の名前つき）と、バイト数の前後を書く。マージせずに止まる。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に cdcc4cc8e6 が入っていない
- 足す行と食い違う既存の行がある（足さずに報告する）
- 変更が docs/new-page-checklist.md・docs/notes/chat-routines.md・docs/decisions/・docs/logs/ の外に及ぶ必要が出た
- 未マージの work/ ブランチが、同じ2文書の同じ節を変えている、または取り込みで衝突する（追記どうしで両立する衝突は、両方を残して解いてよい。解いた後の該当箇所をログに引用する）
- テストが落ちる

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（状態は「判断待ち」）
- マージは冒頭の「マージ:」の行のとおり（マージしない。ログと決定の扱いは docs/notes/branch-operations.md「マージするとき」に従う）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。cdcc4cc8e6 は origin/cloudflare の祖先。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。origin/work/1209-srv（296315575a）はマージ済みで、ローカルは origin/cloudflare の祖先なので `git merge --ff-only origin/cloudflare` で進めた
- 1章: 追記先の2文書を読んだ。知見2（docs/notes/ の文書と handover.md 6章の表）は chat-routines.md「指示の種類ごとの確かめ」の「マージ:」の行の範囲の項に同じ趣旨の行があったので、足さずにその行を直した。知見3は、上限のある docs/notes/chat-side-operations.md の「平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み…」の行と一部重なる（分野のファイルを読む／主題の語で全体を検索する）。食い違いではないので、chat-routines.md に「加えて」と書いて足した（上限のある文書は変えていない）。知見1・4と同じ趣旨・食い違う行はなし。未マージの work/ ブランチで同じ2文書を変えているものはなし
- 足す前のバイト数: docs/notes/chat-routines.md 40815、docs/new-page-checklist.md 17942
- 2章: ea96760fbb で規則（1行直し・3行足し）と docs/decisions（site-review.md・operations.md の SRV-14 の節）を入れて push。A1 は SRV-12 の節に記録済みのため重ねて書かず、記録済みである旨だけ書いた。`python3 -m unittest discover -s scripts/tests` は 2953 件 OK
- 足した後のバイト数: docs/notes/chat-routines.md 41370（+555）、docs/new-page-checklist.md 18401（+459）
- 3章: マージしない。差にログと決定のほかの文書（規則）が入るので、docs/notes/branch-operations.md「マージするとき」により cloudflare へのログの追いの push もしない

## 報告

- 状態: 判断待ち / 続き: CHAT-1209-SRV-15
- ブランチ: work/1209-srv
- ログ: docs/logs/CHAT-1209-SRV-14.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-srv
- 確認用URL: なし（ドキュメントのみ）
- マージ: していない（指示の「マージ:」の行のとおり判断待ち）。規則の差分は ea96760fbb
- issue: なし
- 判断が必要なこと:
  - 足した・直した行の全文（4件）:
    - docs/new-page-checklist.md「作る段の確かめ」（足した）: 「最上位に新しいフォルダを足すときは、`navbar.js` の分岐（新しい形のナビ・帯の幅）と、AI 検索の系統の一覧（`assets/nav.js` の `ASK_SECTION_DIRS`・`workers/ask/src/ask.mjs` の `SECTIONS`・`docs/notes/ask-worker.md` の表）を同じマージで足す（`test_top_page.py` がフォルダと一覧の一致を確かめる。受け持ちは TOP・AIC なので、指示を作る前に差分の形を伝える）」
    - docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「「マージ:」の行に、変わるファイルの範囲を書くとき:」の下（既存の行を直した。足していない）: 「docs/notes/ に新しい文書を作る指示は、範囲に `docs/handover.md` を入れる（6章の関連文書の表に1行足す決まりがあり、`test_handover_notes_table.py` が確かめる）」（直す前は「関連文書の表に1行足す決まりがあり、テストが確かめる」）
    - 同じ節（足した）: 「平野さんに選択肢を出す前: 主題の語で docs/decisions を検索し、既決があれば示したうえで置き換えるかを伺う（`docs/notes/chat-side-operations.md` の「分野のファイルを読む」に加えて。分野の違うファイルの既決を見落とさないため）」
    - 同じ節（足した）: 「issue を閉じる候補・不要と出す前: その番号を指す文書とほかの issue を検索し、受け皿として指されていれば候補から外すか、指し先の付け替えを案に含める」
  - バイト数: docs/notes/chat-routines.md 40815 → 41370（+555）、docs/new-page-checklist.md 17942 → 18401（+459）
  - 知見3は docs/notes/chat-side-operations.md「平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み…」の行と一部重なる。上限のある文書なので変えず、chat-routines.md の行に「加えて」と関係を書いた。将来 chat-side-operations.md の行に寄せるかは判断が要る
  - 文面の案から変えた所: 知見2は既存の行を直す形にした。知見3には chat-side-operations.md との関係の一句を足した
  - マージの可否（差分を見てから別の指示で）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ee03f378）: https://github.com/retroeater/mj-logs/tree/main/guide/ee03f378

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ee03f378/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ee03f378/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ee03f378/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ee03f378/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ee03f378/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ee03f378/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md

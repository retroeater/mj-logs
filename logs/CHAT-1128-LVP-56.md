# CHAT-1128-LVP-56

- 着手日時: 2026-11-29
- 対象issue: #362・#589
- ブランチ: work/1128-lvp-fix
- 着手時HEAD: b9efa7ac6

## 指示

【Claude作成】Claude Code 向け指示：LVP-55 の続き（llms.txt のサイトマップの行は案2。live/ の直し A〜G・H・I・J を入れてプレビューで止まる）
Chat-Ref: CHAT-1128-LVP-56
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1128-lvp-fix への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。CHAT-1128-LVP-55 の続きなので、リモートの work/1128-lvp-fix を使う（LVP-55 のログがある。マージ済みでないことを `git merge-base --is-ancestor origin/work/1128-lvp-fix origin/cloudflare` が偽であることで確かめる。真なら止まる）。origin/cloudflare を取り込んでから始める（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1128-LVP-55 は、未マージの work/1101-prp-pub（pro/ の公開、CHAT-1104-PRP-20）が llms.txt のサイトマップの行と scripts/generate_live_pages.py の build_individual の近くを変えているため、直しに入る前に止まった。平野さんが案2を選んだので、LVP-55 の指示（docs/logs/CHAT-1128-LVP-55.md の「指示」欄、作業ブランチにある）の「決定」「前提」「手順」1〜3 をそのまま行う。この指示に書いたことが LVP-55 の指示と食い違えば、この指示を正とする。

### 決定（2026-11-29、平野さん）
- LVP-55 のログの案2: この指示で llms.txt のサイトマップの行に sitemap-live.xml を足す（決定 A の 4-2 の前半を含め、A をすべて入れる）。work/1101-prp-pub を後でマージするときに、その行の衝突を「両方の追記を残す」形で解く
- LVP-55 の指示の決定（2026-11-28、A〜G・H・I・J、#589 を閉じる、AI コンシェルジュのデータの範囲を起票、5-7 は扱わない、「告知の後でよい」は直さない）はそのまま

### 前提（チャット側。平野さんの決定ではない）
- work/1101-prp-pub はこの指示で変えない（取り込まない・リベースしない・コメントしない）。衝突を解くのは、pro/ の公開の指示（PRP 系列）のマージのときにその指示の側で行う
- build_individual は、H の直しに要る範囲だけ変え、work/1101-prp-pub が変えた行（写真カードの行き先）に触れないようにする。衝突しうる行を、ログの `## 経過` に書く（後で pro/ の公開の指示を作るときの材料にする）
- LVP-55 の止まる条件の「未マージの work/ ブランチが…同じ箇所を変えている」は、work/1101-prp-pub の llms.txt のサイトマップの行と build_individual の近くに限り、この指示では止まる理由にしない。ほかのブランチ・ほかの箇所は LVP-55 の止まる条件のまま

## 手順
1. LVP-55 の指示の手順1（A〜G・H・I・J を直し、再生成・テスト・docs）を行う
2. LVP-55 の指示の手順2（プレビューでの確かめ、確認用URL）を行う。あわせて、work/1101-prp-pub と衝突しうる行（llms.txt・build_individual）を `## 経過` に書く
3. LVP-55 の指示の手順3（#589 を閉じる、AI コンシェルジュのデータの範囲の起票、#362 へのコメント）を行う

## 止まる条件
- LVP-55 の指示の止まる条件（上の前提の例外を除く）

## 完了条件
- プレビューの確かめが済んだら、判断待ちで止まる（マージしない）。マージは平野さんがプレビューを見た後に、別の指示で出す
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1128-LVP-56.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット無し・0章（指示欄の末尾が指示文の最後の行と一致）。雛形の行の欠け無し。work/1128-lvp-fix はマージ済みでない（偽）。origin/cloudflare を取り込んだ（b9efa7ac6）。LVP-55 の状態の末尾に「 / 続き: CHAT-1128-LVP-56」を足した
- #362 の最後のコメントはこのセッションの LVP-54（判断待ち）、#589 にコメントは無かった。どちらにも着手中コメントを書いた
- 未マージの work/ ブランチで対象のファイルを変えるのは work/1101-prp-pub だけ（llms.txt のサイトマップの行と build_individual の近くは、この指示の前提で止まる理由にしない。ほかの箇所は LVP-55 の経過のとおり別の箇所）

### LVP-54 の表の証跡と今の実物
- 4-1（llms.txt:57「2,989本」）・4-2（サイトマップの行に sitemap-live.xml が無い）・1-1／2-5（live.js に replaceState が無い）・1-9／2-2（「/」のガード無し）・2-1（bindSheet に Tab・inert 無し、saikyo.js の bindYearSheet・title.js の setSheet も同じ）・2-3（`.mj-live-n .mj-log-card` に :focus-visible 無し）・1-11（行の対局者は全員）・2-11（`.mj-members` の margin-left:4px）・1-4（「すべて見る」は `?q=<名前>`）・1-2／1-3／2-12（「N件中 M件を表示」「該当する対局がありません」）・1-10（検索欄「大会・選手・実況・解説等で検索」）・2-19（#589）は、どれも表のとおりで、直し方は変わらない
- 生成物の今の数は「3682本（964対局）」（表の 3,680本から毎日増える）

### 直したこと（コード 692cac4bb、llms.txt・docs は別のコミット）
- A: llms.txt の放送対局の行を「約3,700本（約960対局）」（毎日変わるので丸めた）にし、タイトル戦・期・対局のページの URL の形と `?q=` で開けることを書いた。サイトマップの行の末尾（「を束ねている」の前）に「、放送対局のトップ・タイトル戦・期・対局のページ（sitemap-live.xml）」を足した
- B: live.js が検索語を `history.replaceState` で `?q=` に書く（検索していないときは ? を消す）
- C: 題名のシート（#liveSheet）を開いている間は「/」で検索欄へ移らない（title.js と同じ早期 return）
- D: assets/nav.js の setBackInert と Tab の回し方を `trapSheet(sheet, scrim)` として live.js・saikyo.js・title.js に入れ、各シートの setSheet で背面の inert を切り替える（ほかの挙動は変えていない）
- E: `.mj-live-n .mj-log-card:focus-visible` を紺 2px・offset 2px（log/ と同じ値、`--mj-n-navy`）
- F: `players_text()`（4人まで＋「ほか」）を、段のカード（page_tile）と行（build_page_row）で共有した
- G: `.mj-live-n .mj-log-card-sub:has(.mj-members)` を flex・折り返し・column-gap 4px にし、その中の札の margin-left を 0 にした
- H: 作り方は「別の引数」にした（`?player=<名前>&from=<そのページ>`）。トップの行に対局者の名前（`data-players`、区切り「、」。`page.people("players")` の今の名前で、見出しの件数を数える `pages_by_player` と同じ）を持たせ、live.js が `?player=` のときはその人が対局者に入る行だけを、`from` のページを除いて出す。理由: `?q=` の全文検索のままでは実況・解説の行も当たり、見出しの件数（対局者として出る他のページ）と合わない。`?q=` と別の引数なので B と食い違わず、検索欄を書き換えると全文検索に戻る。live.js の絞り込みの作りは変えていない（1つの分岐を足しただけ）
- I: 件数の文は0件のときだけ「該当する対局はありません」（title/・saikyo/ の「該当する選手はいません」の形）
- J: 検索欄を「タイトル戦・選手・実況・解説等で検索」にした（シートの見出し「タイトル戦を選ぶ」・説明文の「タイトル戦・選手…」とそろう）
- テスト: `test_row_players_and_data`（行の4人＋「ほか」と data-players）・`test_more_link_filters_players`（「すべて見る」の URL）を足した。2,329件 OK、`node --check` OK
- docs: docs/notes/live-page-design.md（2-6 の「すべて見る」、2-8 の検索欄・件数・URL のパラメータ、検索欄の文言）、docs/decisions/live.md（LVP-55・56 の決定。LV-28 の件数を置き換えた）

### 生成物の差分
- 全ページの dry run（target all、run 46211237165、compare_ref origin/cloudflare）: 差分あり1,037件、すべて live/ の中（個別ページの「すべて見る」の行き先、期のページの行の対局者、トップ）。live/ のほかのファイルは変わらない
- 作業ブランチの生成（run 46211670014、254b393f5）: live/ 全体 25,855,062 → 26,107,728 バイト（+0.98%）。live/index.html 1,003,266 → 1,075,057 バイト（+7.2%。data-players の分）。どちらも +10% の内

### プレビューでの確かめ（headless Chromium、375×812 と 1280×900、UA に mj-internal。両方の幅で同じ結果）
| 直し | 確かめたこと | 結果 |
|---|---|---|
| J | トップの検索欄の placeholder | 「タイトル戦・選手・実況・解説等で検索」 |
| B・I | 「佐々木寿人」で検索 | URL が `?q=佐々木寿人`、174行、件数の文は空、段は隠れる |
| I | 「zzzzqqq」で検索 | 「該当する対局はありません」 |
| B | 検索 → 結果の行で個別ページへ → 戻る | URL `?q=佐々木寿人`・検索欄に「佐々木寿人」・174行が残る |
| C | 題名のシートを開いて「/」 | フォーカスはシート（liveSheet）のまま、シートは開いたまま |
| D | シートを開いて Tab を40回（live/ のトップ・期のページ、saikyo/2025/、title/） | 4ページともシートの外へ0回。開いている間は背面の要素が inert（10・12・25・9個）、Esc で閉じるとフォーカスは題名のボタンに戻り inert は0 |
| E | 段のカードにキーボードでフォーカス | `solid 2px rgb(20, 69, 155)` |
| G | 段のカードのメンバー限定の札 | 日付の行は flex、札の margin-left 0、札の左端はカードの左端と同じ（ずれ 0px） |
| F | live/nihon-series/2024.html の行の対局者 | 「白鳥翔、鈴木優、三浦智博、HIRO柴田ほか」など4人＋「ほか」 |
| H | live/judan/43/f.html の最初の「〇〇の他の対局」→「すべて見る」 | 見出し「浜野太陽の他の対局（36件）」→ トップで36行（`?player=浜野太陽&from=judan/43/f.html`、検索欄に「浜野太陽」） |
| ― | ページの横のはみ出し（トップ・期・個別） | 無し |
- A（llms.txt）は配信の差分で確かめた（上の「直したこと」）

### work/1101-prp-pub と衝突しうる行（pro/ の公開の指示の材料）
- 試しのマージ（`git merge-tree`、ファイルは変えていない）で、この作業ブランチと work/1101-prp-pub を合わせると、**この指示で新しく増える衝突は llms.txt のサイトマップの行の1か所**（両方が同じ位置に追記している。「両方の追記を残す」形で解ける。work/1101-prp-pub の追記は「、放送対局のトップ・大会・期・対局のページ（sitemap-live.xml）、連盟プロのトップ・個別ページ（sitemap-pro.xml）」で、sitemap-live.xml が重なるので、解くときは sitemap-pro.xml の分だけを足す）
- scripts/generate_live_pages.py の build_individual の衝突（対局者の節の `sections` と `staff_cards(..., slugs)`）は、cloudflare と work/1101-prp-pub のあいだに元からあるもの（#682 の対局者の無いページの直し）で、この指示では増えていない。この指示は build_individual を変えていない（「すべて見る」は player_search_href を直しただけで、呼び出しの行は同じ）
- assets/saikyo.js（2か所）・scripts/tests/test_live_pages.py（1か所）の衝突も、cloudflare とのあいだに元からある。saikyo.js の bindYearSheet に足した2行（setBackInert）と trapSheet は、work/1101-prp-pub が変えた選手の一覧の配列（:655-665・:884-）とは別の箇所

### issue
- #589: 閉じる理由（前提のバーが 2026-11-04 に無くなった、LVP-54 の 2-19）を書いて閉じた。同じ形のバーが動画の一覧（wayhome/・mtsuku/・study/・exam/ の入口）に今も残ることも書いた（崩れが出るかは起票の時点と同じく確かめていない）
- #693 を起票した（「AI コンシェルジュで放送対局（live/）の全タイトルに答えられるようにするか検討する（告知の後）」、本文に LVP-54 の 5-4・5-9 の要点と 2026-11-28 の決定、関連 #362・#654）

### セルフレビュー（新しい文脈のサブエージェント、コードの差分）
| 指摘 | 対応 |
|---|---|
| style.css の E のコメント「log/ と同じ紺 2px」は事実と違う（log/ の色はほぼ黒の --mj-race-ink） | コメントを「太さは log/ と同じ 2px、色は live/ のほかの部品と同じ紺」に直した |
| data-players の区切り「、」が名前の中の「、」と重なりうる | `簡略化:` のコメントを残した（今のデータでは衝突しないことをレビューが確かめた） |
| writeUrl が ?q=・?player=・?from= 以外のパラメータを落とす | 直さない（log.js・saikyo.js と同じ形で、検索していないとき ? を消す目的に合う） |
- 往復1回。証跡: 個別ページ5,062件の「すべて見る」で、見出しの件数とトップの絞り込みの行数の食い違いは0件。trapSheet は3ページとも scrim を除いて背面を inert にし、閉じると戻る。CSS は `.mj-live-n` で絞っていて log/ に効かない。generate_live_pages の変えた関数を呼ぶのは自身とテストだけ。テスト 2,329件 OK、新しいテスト2件は変更前のコードで落ちる
- 直しはコメントだけなので、生成物とプレビューの確かめの結果は変わらない

## 報告

- 状態: 判断待ち / 続き: CHAT-1129-LVP-57
- ブランチ: work/1128-lvp-fix
- ログ: https://github.com/retroeater/mj/blob/work/1128-lvp-fix/docs/logs/CHAT-1128-LVP-56.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1128-lvp-fix
- 確認用URL: プレビューあり（URL は最終報告）。見てもらうページ: live/ のトップ・期のページ（live/judan/43.html）・個別のページ（live/judan/43/f.html）、saikyo/2025/（年度のシート）、title/（年のシート）。この版の印: live/ のトップの検索欄の文言が「タイトル戦・選手・実況・解説等で検索」
- マージ: 未（指示どおりプレビューで止まる。マージは平野さんがプレビューを見た後の別の指示で）
- issue: #362（着手中と判断待ちのコメント）、#589（閉じた）、#693（起票。AI コンシェルジュの範囲、告知の後）
- 判断が必要なこと:
  - プレビューを見て、A〜G・H・I・J の直しでマージしてよいか（確かめた結果は `## 経過`「プレビューでの確かめ」の表）
  - 作業ブランチには、確かめのための live/ の生成物（254b393f5）が入っている。マージのときは、そのまま入れるか、戻して cloudflare で作り直すかを指示に書く（前の指示では、戻して cloudflare で作り直した）
  - #589 の前提のバーは live/ から無くなったが、同じ形の絞り込みのバーが動画の一覧（wayhome/・mtsuku/・study/・exam/ の入口）に残る。そこで文字を大きくしたときの崩れが出るかは確かめていない。別に確かめるか
- 未確認の項目: 実機（iPhone の Safari など）での B（戻ったときの検索の状態。bfcache が効く場合を含む）と D（シートの中の Tab・VoiceOver）の動き
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4f43e7bd）: https://github.com/retroeater/mj-logs/tree/main/guide/4f43e7bd

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6591c16c.md

# CHAT-1205-PRP-76

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp
- 着手時HEAD: 51e822a43

## 指示

【Claude作成】Claude Code 向け指示：pro/ の検索欄の見出し・「順位を見る」・個別ページの説明文のリーグの書き方を直してマージする
Chat-Ref: CHAT-1205-PRP-76
マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、生成物の差が pro/ の中だけ〈pro/ のサイトマップの lastmod を含む〉で、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること）
貼る時機: いつでも（CHAT-1205-PRP-75 は完了・マージ済み。P1 を待たない）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
2026-12-05 に公開した pro/ を平野さんが見て出た直し3点を入れる。

### 決定（平野さん、2026-12-05）
- 検索欄の見出し・説明の「選手を探す（名前・読み・ローマ字）」は「選手を探す」にする
- 個別ページの成績の行の「順位を見る」は出さない（2026-12-03 の「ランキングの表に載っている選手にだけ出す」を置き換え）
- 個別ページの説明文（画面の最初の一文 `mj-lead` と、meta description・og:description）の「鳳凰戦 A1。」の部分を、リーグの正式な書き方にして「所属」を付ける。頭の「日本プロ麻雀連盟の<名前>（<所属>・<入会期>期）。」は常に残す。後ろ（獲得タイトル・「大会ごとの成績…」）は今のまま
  - 例: 「日本プロ麻雀連盟の阿久津翔太（東京・34期）。第43期鳳凰戦A1リーグ所属。獲得タイトルは…」
  - 女流桜花にも居る人は「、」でつなぐ。例: 「第43期後期鳳凰戦XXリーグ、第21期女流桜花XXリーグ所属。」
  - 画面の一文と meta description・og:description は同じ文にそろえる
- このマージは承認済み（上の条件つき）

### 前提（チャット側。平野さんの決定ではない）
- 「選手を探す（名前・読み・ローマ字）」が出る所（見える文字・placeholder・aria-label など）を `git grep` で探して全部直す。pro/ の外のページ（houou/ などの検索欄）に同じ文字があれば、直さずにログに書く
- 「順位を見る」を出さなくなって使われなくなるコード・CSS・テスト（ランキングに載っているかの判定など）は外す
- リーグの書き方: 期の番号と前期・後期は、今の「鳳凰戦 A1」を出しているのと同じデータ（いまのリーグを決める関数）から作る。鳳凰戦の A1 のように1年を通して戦うリーグは前期・後期を付けず「第43期鳳凰戦A1リーグ」、前期・後期に分かれているリーグは「第43期後期鳳凰戦B1リーグ」の形（データで分かれ方を見る。決め打ちしない）。女流桜花も同じ考えで、データに前期・後期が無ければ付けない。リーグ名と「リーグ」の間に空白を入れない。どちらのリーグにも居ない人は、この一文を出さない
- 書き方の例を、鳳凰戦の A1・A2 以下・女流桜花だけ・両方・どちらも無しで各1人ずつ、slug と出来上がりの文でログに表にする（選手の属性の一覧にはしない）
- 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-76）の節を足し、`docs/notes/pro-pages.md` を直す。#641 にコメントする

## 手順
1. 3点を直し、テストを直す・足す（説明文の5つの場合、「順位を見る」が無いこと、検索欄の文字）
2. テストを全部回す（AI 検索の player・redo などのテストが落ちた場合は、落ちたテストの名前をログに書いて止まる）。作業ブランチの ref で pro/ を作り直し（`regenerate-page.yml`、target_page `pro_pages`）、生成物の差が pro/ の中だけであることを確かめる
3. 条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の個別ページ（阿久津翔太 `shota.akutsu.34` ほか1人）で説明文が新しい形であることを確かめる

## 止まる条件
- 上の手順2 のテストの止まる条件
- いまのリーグのデータから期・前期後期が決められない（書き方の案をログに書いて止まる）
- pro/ の外の生成物に差が出た
- 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-76.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。#641 は open
- 作業ブランチ: origin/work/1205-prp・ローカルとも origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた
- #641 に着手のコメント（7427908416）
- 「選手を探す（名前・読み・ローマ字）」の出どころ: pro/ の検索欄の placeholder は `generate_pro_pages.py` の引数、読み上げの名前（aria-label）は `generate_houou_pages.py` の `SEARCH_TEMPLATE` に固定。
  aria-label は houou/・ouka/・jwrc/・wrcr/・saikyo/ の players/ の検索欄にも同じ文字がある（placeholder はどれも「選手を探す」）。これらは直さず、`search_box()` に読み上げの名前の引数（既定は今の文字）を足して pro/ だけ「選手を探す」にした（ほかのページの出力は同じ文字列のまま）
- 「順位を見る」: `result_row()`・`ranking_url()`・`load_ranked()`・`rank_of()`・定数（RANKING_LINK・SAIKYO_RANKING・RANK_DIVISION・SAIKYO_RANK_DIVISION・SAIKYO_DIVISIONS）・`Site.ranked`・CSS（`.mj-pro-result`・`.mj-pro-rank`）・テスト4本を外した
- 説明文のリーグ: いまのリーグ（`ask-players.json` の3つ目）は `generate_houou_pages.current_league()` が `<大会>/players/` に埋め込む `houou_current`・`houou_upcoming` と成績 JSON から決めている。同じ分かれ方で期を引く `league_term()` を足した
  （進行中の期の行がある → その期、進行中の期があって行が無い〈前期の B1 で昇級〉・最新の期の行がある → 成績 JSON の最後の行の期、ほか〈前期の span の A1・A2・鳳凰位〉→ 最新の期）。
  前期・後期は `Contest.halves` で通期でない（`span_leagues` の外の）リーグのときだけ。実データの期は鳳凰戦 (43,後期)、前期 B1 で昇級の2名だけ (43,前期)、女流桜花は全員 21期（前後なし）
- 書き方の例（実データ、作業ブランチの生成物とプレビューで確かめた）:

| 場合 | slug | 説明文のリーグの一文 |
|---|---|---|
| 鳳凰戦の A1 | shota.akutsu.34 | 第43期鳳凰戦A1リーグ所属。 |
| 鳳凰戦の A2 以下（後期） | byonsan.an.23 | 第43期後期鳳凰戦B1リーグ所属。 |
| 女流桜花だけ | mai.kamo.38 | 第21期女流桜花Aリーグ所属。 |
| 両方 | yuumi.uotani.25 | 第43期後期鳳凰戦C1リーグ、第21期女流桜花Aリーグ所属。 |
| どちらも無し | arisa.ai.42 | （出さない） |
| 前期の B1 で昇級（後期に出ない） | tsuyoshi.nakamura.19 | 第43期前期鳳凰戦B1リーグ所属。 |
| タイトル保持者 | sho.shiratori.23 | 鳳凰戦 鳳凰位。（今までの形のまま。仮置き） |

- テスト: 説明文の7つの場合・画面の一文と meta description・og:description が同じ文・`league_term()` の4つの分岐（`current_league()` と並べて確かめる）・players/ からの読み込み・「順位を見る」が無いこと・検索欄の文字（pro/ は「選手を探す」、ほかのページの読み上げは今のまま）。
  `python3 -m unittest discover -s scripts/tests` 2674 件 OK。Node: workers/ask 257・pros-redirect 7・scheduler 47 pass（AI 検索の player・redo を含めて失敗なし）
- 作業ブランチで `regenerate-page.yml`（pro_pages）を実行（47452679560、success、d18e4940a）。差は pro/ の 637 ファイルだけ（説明文・meta・成績の行・トップの検索欄）。生成物の「順位を見る」は 0 件。`style.css` は CSS を外した手書きの変更
- プレビュー: 阿久津翔太・魚谷侑未の説明文が新しい形、「順位を見る」0 件、トップの検索欄は placeholder・aria-label とも「選手を探す」
- レビュー（新しい文脈のサブエージェント、1往復）: 直すべき なし。軽微のうち、players/ のページが無いときの例外を GenerationError にそろえた・`league_term()` を `current_league()` と並べる検査とほかのページの読み上げの検査を足した・pro-pages.md の句点の重なりを直した（972af91ca・835b51308。push の時に作り直しのコミットを取り込んだ 4c250bcee）。
  前期 B1 で昇級の人の「所属」の書き方とタイトル保持者の並びは「判断が必要なこと」へ。マージ前に作業ブランチで作り直したので、本番で CSS と HTML がずれる時間は無い
- 4c250bcee の `Workers Builds: mj`・check success
- cloudflare が進んでいた（CHAT-1205-WKP-29・31 の `scripts/morning_report.py` などで、pro/ と重ならない）ため取り込み（11d254a04、衝突なし）。テスト OK、11d254a04 の `Workers Builds: mj`・check success
- マージ: push 直前に HEAD = origin/work/1205-prp と `merge-base --is-ancestor origin/cloudflare HEAD` を確かめ `git push origin HEAD:cloudflare`（e9cbc1022..11d254a04）
- マージの後: 「ページの再生成」success（差が無くコミットなし。`generate_houou_pages.py` の変更で houou/ なども作り直されたが出力は同じ）、「サイトマップの lastmod の同期」success、「公開対象の検査」success、本番の `Workers Builds: mj` success
- 本番: 阿久津翔太（shota.akutsu.34）の説明文と meta description は「第43期鳳凰戦A1リーグ所属。」、魚谷侑未（yuumi.uotani.25）は「第43期後期鳳凰戦C1リーグ、第21期女流桜花Aリーグ所属。」。どちらも「順位を見る」は 0 件。トップの検索欄は placeholder・aria-label とも「選手を探す」
- #641 に判断待ちのコメント（7428201111）

## 報告
- 状態: 判断待ち / 続き: CHAT-1205-PRP-77
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-76.md
- 比較URL: https://github.com/retroeater/mj/compare/e9cbc1022...11d254a04
- 確認用URL: プレビューあり（URL は最終報告）。阿久津翔太・魚谷侑未の説明文が「第43期…リーグ所属。」、トップの検索欄が「選手を探す」
- マージ: 済（11d254a04）
- issue: #641（着手と判断待ちのコメント）
- 判断が必要なこと:
  1. 前期の B1 で昇級した人（後期に出ない。いま2名）の説明文は、名前の面のチップと同じ値から作るので「第43期前期鳳凰戦B1リーグ所属。」になる（終わった期に「所属」）。このままでよいか
  2. タイトル保持者（鳳凰位・桜花。リーグではない）の説明文は今までの「鳳凰戦 鳳凰位。」の形のまま（`簡略化:` の仮置き）。書き方を決めるか
- 未確認の項目: ブラウザでの本番の見え方（本番の HTML までは確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3b0702de）: https://github.com/retroeater/mj-logs/tree/main/guide/3b0702de

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b0702de/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b0702de/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b0702de/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b0702de/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b0702de/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b0702de/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6c393be0.md

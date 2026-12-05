# CHAT-1205-PRP-77

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp
- 着手時HEAD: 5770db691

## 指示

【Claude作成】Claude Code 向け指示：pro/ の個別ページの説明文で、タイトル保持者を「現鳳凰位」「現女流桜花」と書いてマージする
Chat-Ref: CHAT-1205-PRP-77
マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、生成物の差が pro/ の中だけ〈pro/ のサイトマップの lastmod を含む〉で、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること）
貼る時機: いつでも（CHAT-1205-PRP-76 は判断待ち・マージ済み。その続き）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1205-PRP-76 の「判断が必要なこと」2件に平野さんが答えたので、それを入れる。

### 決定（平野さん、2026-12-05）
- PRP-76 の1: 前期の B1 で昇級した人（後期に出ない）の説明文の「第43期前期鳳凰戦B1リーグ所属。」は、このままにする（次の期のデータが入れば替わる。名前の面のチップの値とそろえる）
- PRP-76 の2: タイトル保持者（リーグではない）の説明文は、今の「鳳凰戦 鳳凰位。」の形をやめ、「現鳳凰位。」「現女流桜花。」と書く。例: 「日本プロ麻雀連盟の〇〇（本部・NN期）。現女流桜花。獲得タイトルは…」
- このマージは承認済み（上の条件つき）

### 前提（チャット側。平野さんの決定ではない）
- PRP-76 で `簡略化:` を付けた仮置きの所を直し、`簡略化:` を外す。「現鳳凰位」「現女流桜花」の判定は、今の「鳳凰位」「桜花」の値を出しているのと同じデータから作る（新しく読み込むデータを増やさない）
- 鳳凰位と女流桜花の両方を持つ人、片方のタイトルともう片方のリーグを持つ人が居れば、PRP-76 と同じく「、」でつなぐ（例「現鳳凰位、第21期女流桜花Aリーグ所属。」は語の並びが変になるので、そうなる人が居れば並びの案をログに書いて止まらずに仮置きし、「判断が必要なこと」に書く）
- 当てはまる人の slug と出来上がりの文をログに表で書く
- 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-77）の節を足し、`docs/notes/pro-pages.md` を直す。前のログ `docs/logs/CHAT-1205-PRP-76.md` の `## 報告` の状態の末尾に ` / 続き: CHAT-1205-PRP-77` を足す。#641 にコメントする

## 手順
1. 説明文を直し、テストを直す・足す（現鳳凰位・現女流桜花・タイトルとリーグの組み合わせ）
2. テストを全部回す（AI 検索の player・redo などのテストが落ちた場合は、落ちたテストの名前をログに書いて止まる）。作業ブランチの ref で pro/ を作り直し（`regenerate-page.yml`、target_page `pro_pages`）、生成物の差が pro/ の中だけであることを確かめる
3. 条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の当てはまる個別ページで説明文が新しい形であることを確かめる

## 止まる条件
- 上の手順2 のテストの止まる条件
- pro/ の外の生成物に差が出た
- 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-77.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。#641 は open
- 作業ブランチ: origin/work/1205-prp・ローカルとも origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた
- #641 に着手のコメント（7430522035）
- 実装（d7a489f4b。並びの仮置きの明記は 3f5cea24f・7e8f5e0ee）: `league_sentence()` で、いまのリーグの値が `Contest.top`（鳳凰位・桜花。PRP-76 と同じ `ask-players.json` の値で、新しく読むデータは無い）の人を `CURRENT_TITLES`（「現鳳凰位」「現女流桜花」）にした。`簡略化:` を外した
- 両方を持つ人の並び（仮置き、いま当てはまる人はいない）: タイトル2つは「現鳳凰位、現女流桜花。」。タイトルとリーグは「現鳳凰位、第21期女流桜花Aリーグ所属。」が変なので、タイトルの文を先に分けて「現鳳凰位。第21期女流桜花Aリーグ所属。」にした。
  ほかの案は「第21期女流桜花Aリーグ所属、現鳳凰位。」（リーグを先に）。当てはまる人が出たときに決めればよいので「判断が必要なこと」には挙げない
- 当てはまる人（実データ、作業ブランチの生成物で確かめた）:

| slug | 説明文の頭 |
|---|---|
| sho.shiratori.23 | 日本プロ麻雀連盟の白鳥翔（東京・23期）。現鳳凰位。獲得タイトルは… |
| kaori.shimizu.13 | 日本プロ麻雀連盟の清水香織（北関東・13期）。現女流桜花。獲得タイトルは… |

- テスト: 現鳳凰位・現女流桜花・タイトル2つ・タイトルとリーグ（2通り）を `test_league_sentence` に足した（修正前のコードは「鳳凰戦 鳳凰位。」なので落ちる）。`python3 -m unittest discover -s scripts/tests` OK。Node: workers/ask 257・pros-redirect 7・scheduler 47 pass（AI 検索の player・redo を含めて失敗なし）
- 作業ブランチで `regenerate-page.yml`（pro_pages）を実行（47469508818、success、b7cce8651）。差は pro/ の2ファイル（白鳥翔・清水香織の説明文・meta description・og:description）だけ
- レビュー（新しい文脈のサブエージェント、1往復）: 直すべき なし。軽微のうち、両方を持つ人の並びが仮置きであることを docstring と pro-pages.md に書いた。前期 B1 の記述の出典はこの指示の決定（PRP-76 の1）。テストの書き方の好みの1件は直さない
- 最新のコミットの `Workers Builds: mj`・check success
- 前のログ CHAT-1205-PRP-76 の状態に「 / 続き: CHAT-1205-PRP-77」を足した
- マージ: push 直前に HEAD = origin/work/1205-prp と `merge-base --is-ancestor origin/cloudflare HEAD` を確かめ `git push origin HEAD:cloudflare`（5770db691..3b0702dea）
- マージの後: 「ページの再生成」success（差が無くコミットなし）、「サイトマップの lastmod の同期」success、本番の `Workers Builds: mj` success（3b0702dea）
- 本番: sho.shiratori.23 は「…（東京・23期）。現鳳凰位。獲得タイトルは…」、kaori.shimizu.13 は「…（北関東・13期）。現女流桜花。獲得タイトルは…」。meta description・og:description も同じ文
- #641 に完了のコメント

## 報告
- 状態: 完了
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-77.md
- 比較URL: https://github.com/retroeater/mj/compare/5770db691...3b0702dea
- 確認用URL: プレビューあり（URL は最終報告）。白鳥翔・清水香織の説明文が「現鳳凰位。」「現女流桜花。」
- マージ: 済（3b0702dea）
- issue: #641（着手と完了のコメント）
- 判断が必要なこと: なし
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

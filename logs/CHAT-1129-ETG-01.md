# CHAT-1129-ETG-01

- 着手日時: 2026-11-29
- 対象issue: #156
- ブランチ: work/1129-etg
- 着手時HEAD: 11554cda8

## 指示

【Claude作成】Claude Code 向け指示：#156 の確かめを前倒しする（対象ファイルの今の形を確かめ、本番の json の ETag・キャッシュの今の状態を記録する） Chat-Ref: CHAT-1129-ETG-01 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1129-etg の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1129-etg を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1129-etg origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#156「次回データ更新後、エッジキャッシュのETagを比較して置き換わりを確認する」（期日 2026-11-30）を、女流桜花の更新を待たずに進める。#156 が対象にしたファイルは今のリポジトリに無いので、この指示では (1) 今の対象を確かめ、(2) 本番の公開 json の今の状態（ETag・cf-cache-status・age・本文が git のどの版と一致するか）を記録する。デプロイの直後の比べは、この結果を見て次の指示（CHAT-1129-ETG-02）で行う。変わるのはログだけ（docs/logs、要れば docs/decisions）。
決定（2026-11-29、平野さん）

* #156 は担当の系列が無いので、新しいチャット（この ETG）で扱い、カレンダーの予定（11/30）から前倒しして進める

前提（チャット側。平野さんの決定ではない）

* #156 の本文（2026-11-29 にチャット側が REST で読んだ）: 対象は `*_leagues_data.json` の再生成・push。手順・2026-09-12 のベースライン・判定基準・「その場で対処せず報告するだけ」は #154 のコメントにある。#156 は Open
* #154 のコメント（同じく読んだ。2026-09-11T18:18Z「エッジキャッシュの実測ベースライン記録」）: `curl -sI` で `houou_leagues_data.json`（HIT、etag "0e3790548971b2728b8d050002a314bf"）・`ouka_leagues_data.json`（MISS、etag "6d98fd5a23a9072a8e7979f8d90d05bf"）を記録。判定は「デプロイ直後に ETag が変わっていれば置き換えている／古いまま最大1日残るならエッジ側の TTL が独立して効いている（対処せず報告）」
* `houou_leagues_data.json`・`ouka_leagues_data.json` と、`_headers` のそれらの `max-age=86400` の規則は、コミット b545ff9b（#582、2026-10-19「remove old houou/ouka/wrc pages and their generation」）で消えた（チャット側が REST でコミットの差分を読んだ）。今の `_headers` には json の Cache-Control の規則が無い。ベースラインの2ファイルは比べる相手として使えない
* 似たファイル `houou/players/leagues.json`・`ouka/players/leagues.json` は、REST のコミット履歴では最後の変更が 2026-10-12・10-17 で、以後の再生成では変わっていない（要確認）。後継かどうかは未確認で、毎日は変わらないので「デプロイで置き換わるか」の確かめには向かない見込み
* 毎朝の再生成（04:10 JST ごろのコミット）で、`houou/search.json`・`pro/search.json`・`top/birthdays.json`・`houou/ask-players.json` などがほぼ毎日変わっている（REST の 2026-11-15 以降のコミット履歴。日ごとの正確な表は手順1で作る）。2026-11-29 のコミット 6591c16c（2026-11-28T19:11:58Z）では公開の json として `houou/ask-players.json`・`houou/race/42-1.json`・`houou/race/42-2.json`・`houou/race/43-1.json`・`houou/results/伊藤康介.json`・`houou/search.json`・`pro/search.json`・`top/birthdays.json` が変わった。6591c16c の check-run「Workers Builds: mj」は 2026-11-28T19:12:53Z に success
* `docs/notes/cloudflare.md` のキャッシュの表（今の版で確かめる）: HTML・ルート直下の .css/.js は既定のまま（`public, max-age=0, must-revalidate`）。json の行は無い（要確認）
* 判定の考え方（チャット側の案）: 「本番の本文が、最後にそのファイルを変えたコミットの版と一致するか、その一つ前の版と一致するか」で置き換わりを見る。ETag と git の blob の値の関係は推測しない（一致・不一致を書くだけ）

手順

1. 前提の確かめ: #156 の本文と状態、#154 の上記コメント、b545ff9b の `_headers` の差分、今の `_headers` と `docs/notes/cloudflare.md` のキャッシュの表を読み、上の前提と食い違えば止まる。origin/cloudflare の直近14日の再生成のコミットについて、変わった公開の json（`workers/` の下を除く）を、日付（JST）× ファイルの表で全件書く（名前を略さない）。`houou/players/leagues.json`・`ouka/players/leagues.json` の最後の変更のコミットも書く。#156・#154 の issue と `docs/` を `leagues_data` で検索し、後継のファイルに触れた記述があれば引用する。
2. 本番の今の状態の記録: 対象は、6591c16c 以後に最後に変わった公開の json のうち手順1の表で毎日変わるもの（少なくとも `houou/search.json`・`pro/search.json`・`top/birthdays.json`・`houou/ask-players.json`）と、比べ用の `houou/players/leagues.json`・`ouka/players/leagues.json`。各ファイルで、クエリ無しと `?v=<未使用の値>` の2通りに `curl -sI`（User-Agent は CLAUDE.md の決まり〈`mj-internal`〉）を送り、`date`・`cf-cache-status`・`cache-control`・`etag`・`age`・`last-modified`（あれば）を全件の表に書く。続けて同じ2通りで GET し、本文の sha256 を、origin/cloudflare の同じファイル（そのファイルを最後に変えたコミットの版）と、その一つ前の版の sha256 と比べ、どちらと一致するか（どちらでもないか）を表に書く。間を数分おいて同じ計測をもう1回行い、2回の表を並べる。
3. 読み取れることを書く: 各ファイルについて、最後に変えたコミットの Workers Builds（check-run「Workers Builds: mj」）の完了時刻と、計測の時刻・`age` の値を並べ、「本番の本文が新しい版か古い版か」「`age` からエッジのエントリがデプロイの後に作られたと言えるか（言えなければそう書く）」を事実として書く。#154 の判定基準のどちらに当たりそうか、まだ決められないなら何が要るかを書き、次の指示で「デプロイの直後」に測るための手順の案（Workers Builds の完了を待ってから何分おきに何回、どのファイルを測るか）と、そのとき要る所要時間の見込みを「判断が必要なこと」に書く。直し（`_headers` の変更・キャッシュのパージ）はしない。

止まる条件

* #156 が Closed、または #156・#154 に他のセッションの着手中のコメントがある
* 前提（#154 のコメントの中身、b545ff9b で2ファイルと `_headers` の規則が消えたこと、今の `_headers` に json の規則が無いこと）が実物と食い違う
* 本番に届かない（一時的な接続の失敗は、その計測を1回やり直して届けば止まらない）
* 対象のファイルが本番で 200 を返さない（返したコードと URL を表に書いて止まる）
* issue は着手中のコメントだけを書き、本文・状態・ラベルは変えない。計測の結果を issue に書かない（次の指示で書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1129-ETG-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-11-29）

- 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は4行ともある
- `CHAT-1129-ETG` のコミットは全リモートブランチに無い（`ETG` の初出）。0章ゲートは実装を含まない指示（ログのみ）なので対象外。#156 は Open
- 作業ブランチ: `origin/work/1129-etg` もローカルも無いので `git checkout -b work/1129-etg origin/cloudflare`（起点 11554cda8）。
  最初の `git fetch` が `origin/cloudflare` を「forced update」（d005b2a → 11554cd）と表示したが、d005b2a は 11554cd の祖先（浅いクローンの表示）
- #156・#154 に他セッションの着手中のコメントは無い。#156 に着手中を書いた: https://github.com/retroeater/mj/issues/156#issuecomment-7253822322

### 手順1: 前提の確かめ

- #156: Open。本文は前提のとおり（対象 `*_leagues_data.json`、手順・ベースライン・判定基準は #154 のコメント）。コメント2件（#126 の依存の追記と、#126 のクローズで単独で続けるとの記録）
- #154 の 2026-09-11T18:18Z のコメント: 前提のとおり（`houou_leagues_data.json` HIT・etag "0e3790548971b2728b8d050002a314bf"、`ouka_leagues_data.json` MISS・etag "6d98fd5a23a9072a8e7979f8d90d05bf"、判定の2分岐）
- b545ff9b（2026-10-19、#582）: `houou_leagues_data.json`・`ouka_leagues_data.json` を消し、`_headers` から両ファイルの `Cache-Control: public, max-age=86400` の規則（とその説明のコメント）を消している。前提のとおり
- 今の `_headers`: 規則は `/img/*`・`/favicon.ico`・`/apple-touch-icon.png`・`/assets/vendor/*`・workers.dev の noindex・`/llms.txt`・`/*`（セキュリティのヘッダ）・`/log/*`。json の Cache-Control の規則は無い。前提のとおり
- `docs/notes/cloudflare.md` のキャッシュの表: `/img/*`・favicon 類・`/assets/vendor/*`・「HTML・ルート直下の `.css` / `.js`」の4行で、json の行は無い。前提のとおり
- 以上、止まる条件に当たる食い違いは無い

#### 直近14日（2026-11-16〜11-29 JST）の再生成のコミットで変わった公開の json

`origin/cloudflare` の件名が `chore: regenerate` のコミットのうち、`workers/`・`data/`（`.assetsignore` で非公開）を除いた json。数字はその日（コミットの JST の日付）に変わったコミットの数。

| ファイル | 11-16 | 11-17 | 11-18 | 11-19 | 11-20 | 11-21 | 11-22 | 11-23 | 11-24 | 11-25 | 11-26 | 11-27 | 11-28 | 11-29 | 日数 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pro/plans.json` | 1 | 1 | 1 | 1 | 2 | 1 | 1 |  | 1 | 2 | 1 | 2 | 1 | 1 | 13 |
| `pro/search.json` | 1 | 1 |  | 1 |  | 1 |  |  |  | 1 | 1 | 1 |  | 1 | 8 |
| `title/search.json` | 1 | 1 |  |  | 2 |  |  |  | 1 | 1 | 1 | 1 | 1 |  | 8 |
| `top/birthdays.json` | 1 | 1 |  | 1 |  | 1 |  |  |  | 1 | 1 | 1 |  | 1 | 8 |
| `log/search.json` |  | 1 | 1 |  |  |  | 1 | 1 | 1 | 1 |  | 1 |  |  | 7 |
| `saikyo/ask-players.json` | 1 |  | 1 |  | 1 |  |  |  | 1 | 1 |  | 1 | 1 |  | 7 |
| `title/years.json` | 1 |  |  |  | 1 |  |  |  | 1 | 1 | 1 | 1 | 1 |  | 7 |
| `houou/ask-players.json` | 1 | 1 |  |  |  |  |  |  |  | 1 | 1 | 1 |  | 1 | 6 |
| `houou/search.json` | 1 | 1 |  |  |  |  |  |  |  | 1 | 1 | 1 |  | 1 | 6 |
| `houou/race/43-1.json` | 1 | 1 |  |  |  |  |  |  |  | 1 | 1 |  |  | 1 | 5 |
| `houou/race/42-1.json` | 1 |  |  |  |  |  |  |  |  | 1 | 1 |  |  | 1 | 4 |
| `houou/race/42-2.json` | 1 |  |  |  |  |  |  |  |  | 1 | 1 |  |  | 1 | 4 |
| `houou/race/32-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/33-1.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/33-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/34-1.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/34-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/35-1.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/35-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/36-1.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/36-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/37-1.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/37-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/38-1.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `houou/race/38-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |  |  | 3 |
| `ouka/ask-players.json` |  | 1 |  |  |  |  |  |  |  |  | 1 | 1 |  |  | 3 |
| `ouka/search.json` |  | 1 |  |  |  |  |  |  |  |  | 1 | 1 |  |  | 3 |
| `houou/race/39-1.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `houou/race/39-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `houou/race/40-1.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `houou/race/40-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `houou/race/41-1.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `houou/race/41-2.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `houou/results/小林正和.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/ask-players.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/11-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/12-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/13-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/14-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/15-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/16-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/17-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/18-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/19-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/2-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/3-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/6-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/7-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/8-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/race/9-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/results/小林正和.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `jwrc/search.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/ask-players.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/race/1-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/race/2-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/race/3-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/race/4-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/race/5-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/race/6-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/race/7-0.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/results/小林正和.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `wrcr/search.json` |  |  |  |  |  |  |  |  |  | 1 | 1 |  |  |  | 2 |
| `houou/race/23-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/24-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/25-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/26-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/27-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/28-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/29-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/29-1.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `houou/race/29-2.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `houou/race/30-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/30-1.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `houou/race/30-2.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `houou/race/31-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/31-1.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `houou/race/31-2.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `houou/race/32-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/32-1.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `houou/race/33-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/34-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/35-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/36-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/37-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/38-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/39-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/41-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/race/42-0.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/results/HIRO柴田.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `houou/results/伊藤康介.json` |  |  |  |  |  |  |  |  |  |  |  |  |  | 1 | 1 |
| `houou/results/天野美星.json` |  | 1 |  |  |  |  |  |  |  |  |  |  |  |  | 1 |
| `houou/results/福田大志.json` | 1 |  |  |  |  |  |  |  |  |  |  |  |  |  | 1 |
| `houou/results/高田麻衣子.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `jwrc/results/HIRO柴田.json` |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |
| `ouka/race/10-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/11-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/12-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/13-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/14-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/15-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/16-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/5-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/6-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/7-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/8-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/race/9-0.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/results/四ノ宮彩夏.json` |  |  |  |  |  |  |  |  |  |  | 1 |  |  |  | 1 |
| `ouka/results/天野美星.json` |  | 1 |  |  |  |  |  |  |  |  |  |  |  |  | 1 |
| `ouka/results/安城るい.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `ouka/results/高田麻衣子.json` |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 |
| `wrcr/results/四ノ宮彩夏.json` |  |  |  |  |  |  |  |  |  |  | 1 |  |  |  | 1 |

- 毎日に近いのは `pro/plans.json`（13日）、`pro/search.json`・`title/search.json`・`top/birthdays.json`（8日）、`log/search.json`・`saikyo/ask-players.json`・`title/years.json`（7日）、`houou/ask-players.json`・`houou/search.json`（6日）
- `pro/plans.json` の最後の変更は 9961c3db3（11-29 04:07 JST）で、6591c16c の一つ前のコミット。計測の対象に足した

#### `houou/players/leagues.json`・`ouka/players/leagues.json` の最後の変更

| ファイル | コミット | 日時（JST） | 件名 |
|---|---|---|---|
| `houou/players/leagues.json` | 4a91e2bd5 | 2026-10-12 21:40 | feat: merge houou league chart into players tabs with recent players (#518) |
| `ouka/players/leagues.json` | d8443ed3e | 2026-10-17 12:18 | feat: 女流桜花の新ページ ouka/ を未公開で生成する |

どちらもこのコミットで作られ、以後変わっていない（一つ前の版が無い）。前提の「最後の変更が 10-12・10-17」のとおり。

#### `leagues_data` の検索

- #156・#154 の本文・コメントに後継のファイルに触れた記述は無い（`houou_leagues_data.json`・`ouka_leagues_data.json` の名前だけ）
- `docs/`（`docs/logs/` を除く）で `leagues_data` に当たるのは、旧ページの記述の `docs/notes/static-generation.md`（旧 `leagues.js` が「`houou_leagues_data.json` / `ouka_leagues_data.json`（選手ごとの折れ線データ…）をfetchし」）・`docs/lighthouse-baseline.md`（「折れ線データ(`houou_leagues_data.json`、gzip後36KB程度)は `?name=`未指定時はfetchされない」）と、関数名の `leagues_data()` の `docs/notes/houou-top.md`。後継と書いた記述は無い
- 近い記述として `docs/notes/houou-top.md` に「リーグのタブの期ごとの人数は `houou/players/leagues.json`（約3KB）に分け、リーグのタブを開いたとき・選手を選んでいない画面で積み上げ棒を出すときだけ読む（2026-10-12。…）」がある（期ごとの人数で、選手ごとの折れ線データではない）

### 手順2: 本番の今の状態

- 対象: 6591c16c で変わった公開の json 8件（`houou/search.json`・`pro/search.json`・`top/birthdays.json`・`houou/ask-players.json`・`houou/race/42-1.json`・`houou/race/42-2.json`・`houou/race/43-1.json`・`houou/results/伊藤康介.json`）、`pro/plans.json`（9961c3db3）、比べ用の `houou/players/leagues.json`・`ouka/players/leagues.json`
- 送り方: `curl -sSI` と `curl -sS`（GET）、User-Agent `mj-internal (CHAT-1129-ETG-01 cache check)`、`Accept-Encoding` は付けない。クエリは無しと `?v=etg01-<乱数8桁>`（毎回別の値）。HEAD→GET の順で、クエリ無し→クエリ付きの順に送った
- `age`・`last-modified` は全件で返らなかった（表の「—」）。全件 200。一時的な接続の失敗は無かった
- 本文の sha256 を、`origin/cloudflare` の「最後の変更」の版と「一つ前の変更」の版と比べた（下の「版（git）」の表）

#### 1回目（2026-11-29 09:32:58〜09:33:06 GMT）

| ファイル | 種別 | クエリ | code | date | cf-cache-status | cache-control | etag | age | last-modified | 本文 sha256 先頭12 | 一致 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `houou/search.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:32:58 GMT | HIT | public, max-age=0, must-revalidate | "094fdbe7ebc6203f88511123791deb38" | — | — |  |  |
| `houou/search.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:32:59 GMT | HIT | public, max-age=0, must-revalidate | "094fdbe7ebc6203f88511123791deb38" | — | — | 7bb3789263bf | 新（最後の変更の版） |
| `houou/search.json` | HEAD | ?v=etg01-50901580 | 200 | Sun, 29 Nov 2026 09:32:59 GMT | HIT | public, max-age=0, must-revalidate | "094fdbe7ebc6203f88511123791deb38" | — | — |  |  |
| `houou/search.json` | GET | ?v=etg01-50901580 | 200 | Sun, 29 Nov 2026 09:32:59 GMT | HIT | public, max-age=0, must-revalidate | "094fdbe7ebc6203f88511123791deb38" | — | — | 7bb3789263bf | 新（最後の変更の版） |
| `pro/search.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:00 GMT | MISS | public, max-age=0, must-revalidate | "03fbd4910ae9c774a1b1105ebed5cb8e" | — | — |  |  |
| `pro/search.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:00 GMT | HIT | public, max-age=0, must-revalidate | "03fbd4910ae9c774a1b1105ebed5cb8e" | — | — | 76c56121b9d4 | 新（最後の変更の版） |
| `pro/search.json` | HEAD | ?v=etg01-047a71dd | 200 | Sun, 29 Nov 2026 09:33:00 GMT | HIT | public, max-age=0, must-revalidate | "03fbd4910ae9c774a1b1105ebed5cb8e" | — | — |  |  |
| `pro/search.json` | GET | ?v=etg01-047a71dd | 200 | Sun, 29 Nov 2026 09:33:00 GMT | HIT | public, max-age=0, must-revalidate | "03fbd4910ae9c774a1b1105ebed5cb8e" | — | — | 76c56121b9d4 | 新（最後の変更の版） |
| `top/birthdays.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:00 GMT | MISS | public, max-age=0, must-revalidate | "10fb1528a58a0babf6a37c97b7901cba" | — | — |  |  |
| `top/birthdays.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:01 GMT | HIT | public, max-age=0, must-revalidate | "10fb1528a58a0babf6a37c97b7901cba" | — | — | 04c10d708ed3 | 新（最後の変更の版） |
| `top/birthdays.json` | HEAD | ?v=etg01-11a23b13 | 200 | Sun, 29 Nov 2026 09:33:01 GMT | HIT | public, max-age=0, must-revalidate | "10fb1528a58a0babf6a37c97b7901cba" | — | — |  |  |
| `top/birthdays.json` | GET | ?v=etg01-11a23b13 | 200 | Sun, 29 Nov 2026 09:33:01 GMT | HIT | public, max-age=0, must-revalidate | "10fb1528a58a0babf6a37c97b7901cba" | — | — | 04c10d708ed3 | 新（最後の変更の版） |
| `houou/ask-players.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:01 GMT | HIT | public, max-age=0, must-revalidate | "6673396980cf1a26154132cca8c21682" | — | — |  |  |
| `houou/ask-players.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:01 GMT | HIT | public, max-age=0, must-revalidate | "6673396980cf1a26154132cca8c21682" | — | — | db45a7a58ab7 | 新（最後の変更の版） |
| `houou/ask-players.json` | HEAD | ?v=etg01-2446fea9 | 200 | Sun, 29 Nov 2026 09:33:01 GMT | HIT | public, max-age=0, must-revalidate | "6673396980cf1a26154132cca8c21682" | — | — |  |  |
| `houou/ask-players.json` | GET | ?v=etg01-2446fea9 | 200 | Sun, 29 Nov 2026 09:33:02 GMT | HIT | public, max-age=0, must-revalidate | "6673396980cf1a26154132cca8c21682" | — | — | db45a7a58ab7 | 新（最後の変更の版） |
| `houou/race/42-1.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:02 GMT | MISS | public, max-age=0, must-revalidate | "babdcc885ff3dc384a6fc59a7578d0e7" | — | — |  |  |
| `houou/race/42-1.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:02 GMT | HIT | public, max-age=0, must-revalidate | "babdcc885ff3dc384a6fc59a7578d0e7" | — | — | 5c1303269e39 | 新（最後の変更の版） |
| `houou/race/42-1.json` | HEAD | ?v=etg01-52e9407e | 200 | Sun, 29 Nov 2026 09:33:02 GMT | HIT | public, max-age=0, must-revalidate | "babdcc885ff3dc384a6fc59a7578d0e7" | — | — |  |  |
| `houou/race/42-1.json` | GET | ?v=etg01-52e9407e | 200 | Sun, 29 Nov 2026 09:33:02 GMT | HIT | public, max-age=0, must-revalidate | "babdcc885ff3dc384a6fc59a7578d0e7" | — | — | 5c1303269e39 | 新（最後の変更の版） |
| `houou/race/42-2.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:03 GMT | HIT | public, max-age=0, must-revalidate | "62a024ece897385cbbcde653779e747c" | — | — |  |  |
| `houou/race/42-2.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:03 GMT | HIT | public, max-age=0, must-revalidate | "62a024ece897385cbbcde653779e747c" | — | — | 320539015453 | 新（最後の変更の版） |
| `houou/race/42-2.json` | HEAD | ?v=etg01-6a5ce2ba | 200 | Sun, 29 Nov 2026 09:33:03 GMT | HIT | public, max-age=0, must-revalidate | "62a024ece897385cbbcde653779e747c" | — | — |  |  |
| `houou/race/42-2.json` | GET | ?v=etg01-6a5ce2ba | 200 | Sun, 29 Nov 2026 09:33:03 GMT | HIT | public, max-age=0, must-revalidate | "62a024ece897385cbbcde653779e747c" | — | — | 320539015453 | 新（最後の変更の版） |
| `houou/race/43-1.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:03 GMT | HIT | public, max-age=0, must-revalidate | "d4d2d0a01acb0dd45a9e74c48ea1aa4d" | — | — |  |  |
| `houou/race/43-1.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:03 GMT | HIT | public, max-age=0, must-revalidate | "d4d2d0a01acb0dd45a9e74c48ea1aa4d" | — | — | b0e684debd13 | 新（最後の変更の版） |
| `houou/race/43-1.json` | HEAD | ?v=etg01-f80d3fd4 | 200 | Sun, 29 Nov 2026 09:33:03 GMT | HIT | public, max-age=0, must-revalidate | "d4d2d0a01acb0dd45a9e74c48ea1aa4d" | — | — |  |  |
| `houou/race/43-1.json` | GET | ?v=etg01-f80d3fd4 | 200 | Sun, 29 Nov 2026 09:33:04 GMT | HIT | public, max-age=0, must-revalidate | "d4d2d0a01acb0dd45a9e74c48ea1aa4d" | — | — | b0e684debd13 | 新（最後の変更の版） |
| `houou/results/伊藤康介.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:04 GMT | HIT | public, max-age=0, must-revalidate | "a19b7c42a0ba249183ee843e8b56dddf" | — | — |  |  |
| `houou/results/伊藤康介.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:04 GMT | HIT | public, max-age=0, must-revalidate | "a19b7c42a0ba249183ee843e8b56dddf" | — | — | 71d511f168c3 | 新（最後の変更の版） |
| `houou/results/伊藤康介.json` | HEAD | ?v=etg01-cd73ffa9 | 200 | Sun, 29 Nov 2026 09:33:04 GMT | HIT | public, max-age=0, must-revalidate | "a19b7c42a0ba249183ee843e8b56dddf" | — | — |  |  |
| `houou/results/伊藤康介.json` | GET | ?v=etg01-cd73ffa9 | 200 | Sun, 29 Nov 2026 09:33:04 GMT | HIT | public, max-age=0, must-revalidate | "a19b7c42a0ba249183ee843e8b56dddf" | — | — | 71d511f168c3 | 新（最後の変更の版） |
| `pro/plans.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:05 GMT | MISS | public, max-age=0, must-revalidate | "eaf8f1b9c3ed0a187b74cbabd54258b1" | — | — |  |  |
| `pro/plans.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:05 GMT | HIT | public, max-age=0, must-revalidate | "eaf8f1b9c3ed0a187b74cbabd54258b1" | — | — | fd5b88b5f254 | 新（最後の変更の版） |
| `pro/plans.json` | HEAD | ?v=etg01-90e3a677 | 200 | Sun, 29 Nov 2026 09:33:05 GMT | HIT | public, max-age=0, must-revalidate | "eaf8f1b9c3ed0a187b74cbabd54258b1" | — | — |  |  |
| `pro/plans.json` | GET | ?v=etg01-90e3a677 | 200 | Sun, 29 Nov 2026 09:33:05 GMT | HIT | public, max-age=0, must-revalidate | "eaf8f1b9c3ed0a187b74cbabd54258b1" | — | — | fd5b88b5f254 | 新（最後の変更の版） |
| `houou/players/leagues.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:05 GMT | HIT | public, max-age=0, must-revalidate | "31023edd5b8f0a6d441664e9e1b140fc" | — | — |  |  |
| `houou/players/leagues.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:06 GMT | HIT | public, max-age=0, must-revalidate | "31023edd5b8f0a6d441664e9e1b140fc" | — | — | 98cd7d6907b2 | 新（最後の変更の版） |
| `houou/players/leagues.json` | HEAD | ?v=etg01-af0ce923 | 200 | Sun, 29 Nov 2026 09:33:06 GMT | HIT | public, max-age=0, must-revalidate | "31023edd5b8f0a6d441664e9e1b140fc" | — | — |  |  |
| `houou/players/leagues.json` | GET | ?v=etg01-af0ce923 | 200 | Sun, 29 Nov 2026 09:33:06 GMT | HIT | public, max-age=0, must-revalidate | "31023edd5b8f0a6d441664e9e1b140fc" | — | — | 98cd7d6907b2 | 新（最後の変更の版） |
| `ouka/players/leagues.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:33:06 GMT | HIT | public, max-age=0, must-revalidate | "c68d26a44f4969bd139748045fddec9e" | — | — |  |  |
| `ouka/players/leagues.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:33:06 GMT | HIT | public, max-age=0, must-revalidate | "c68d26a44f4969bd139748045fddec9e" | — | — | f9bc2d93ecd8 | 新（最後の変更の版） |
| `ouka/players/leagues.json` | HEAD | ?v=etg01-05235f19 | 200 | Sun, 29 Nov 2026 09:33:06 GMT | HIT | public, max-age=0, must-revalidate | "c68d26a44f4969bd139748045fddec9e" | — | — |  |  |
| `ouka/players/leagues.json` | GET | ?v=etg01-05235f19 | 200 | Sun, 29 Nov 2026 09:33:06 GMT | HIT | public, max-age=0, must-revalidate | "c68d26a44f4969bd139748045fddec9e" | — | — | f9bc2d93ecd8 | 新（最後の変更の版） |

#### 2回目（2026-11-29 09:38:30〜09:38:37 GMT）

| ファイル | 種別 | クエリ | code | date | cf-cache-status | cache-control | etag | age | last-modified | 本文 sha256 先頭12 | 一致 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `houou/search.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:30 GMT | HIT | public, max-age=0, must-revalidate | "094fdbe7ebc6203f88511123791deb38" | — | — |  |  |
| `houou/search.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:31 GMT | HIT | public, max-age=0, must-revalidate | "094fdbe7ebc6203f88511123791deb38" | — | — | 7bb3789263bf | 新（最後の変更の版） |
| `houou/search.json` | HEAD | ?v=etg01-5a26fc2a | 200 | Sun, 29 Nov 2026 09:38:31 GMT | HIT | public, max-age=0, must-revalidate | "094fdbe7ebc6203f88511123791deb38" | — | — |  |  |
| `houou/search.json` | GET | ?v=etg01-5a26fc2a | 200 | Sun, 29 Nov 2026 09:38:31 GMT | HIT | public, max-age=0, must-revalidate | "094fdbe7ebc6203f88511123791deb38" | — | — | 7bb3789263bf | 新（最後の変更の版） |
| `pro/search.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:32 GMT | HIT | public, max-age=0, must-revalidate | "03fbd4910ae9c774a1b1105ebed5cb8e" | — | — |  |  |
| `pro/search.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:32 GMT | HIT | public, max-age=0, must-revalidate | "03fbd4910ae9c774a1b1105ebed5cb8e" | — | — | 76c56121b9d4 | 新（最後の変更の版） |
| `pro/search.json` | HEAD | ?v=etg01-88fd4f40 | 200 | Sun, 29 Nov 2026 09:38:32 GMT | HIT | public, max-age=0, must-revalidate | "03fbd4910ae9c774a1b1105ebed5cb8e" | — | — |  |  |
| `pro/search.json` | GET | ?v=etg01-88fd4f40 | 200 | Sun, 29 Nov 2026 09:38:32 GMT | HIT | public, max-age=0, must-revalidate | "03fbd4910ae9c774a1b1105ebed5cb8e" | — | — | 76c56121b9d4 | 新（最後の変更の版） |
| `top/birthdays.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:32 GMT | HIT | public, max-age=0, must-revalidate | "10fb1528a58a0babf6a37c97b7901cba" | — | — |  |  |
| `top/birthdays.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:32 GMT | HIT | public, max-age=0, must-revalidate | "10fb1528a58a0babf6a37c97b7901cba" | — | — | 04c10d708ed3 | 新（最後の変更の版） |
| `top/birthdays.json` | HEAD | ?v=etg01-db850832 | 200 | Sun, 29 Nov 2026 09:38:32 GMT | HIT | public, max-age=0, must-revalidate | "10fb1528a58a0babf6a37c97b7901cba" | — | — |  |  |
| `top/birthdays.json` | GET | ?v=etg01-db850832 | 200 | Sun, 29 Nov 2026 09:38:33 GMT | HIT | public, max-age=0, must-revalidate | "10fb1528a58a0babf6a37c97b7901cba" | — | — | 04c10d708ed3 | 新（最後の変更の版） |
| `houou/ask-players.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:33 GMT | HIT | public, max-age=0, must-revalidate | "6673396980cf1a26154132cca8c21682" | — | — |  |  |
| `houou/ask-players.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:33 GMT | HIT | public, max-age=0, must-revalidate | "6673396980cf1a26154132cca8c21682" | — | — | db45a7a58ab7 | 新（最後の変更の版） |
| `houou/ask-players.json` | HEAD | ?v=etg01-ed66b55f | 200 | Sun, 29 Nov 2026 09:38:33 GMT | HIT | public, max-age=0, must-revalidate | "6673396980cf1a26154132cca8c21682" | — | — |  |  |
| `houou/ask-players.json` | GET | ?v=etg01-ed66b55f | 200 | Sun, 29 Nov 2026 09:38:33 GMT | HIT | public, max-age=0, must-revalidate | "6673396980cf1a26154132cca8c21682" | — | — | db45a7a58ab7 | 新（最後の変更の版） |
| `houou/race/42-1.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:33 GMT | HIT | public, max-age=0, must-revalidate | "babdcc885ff3dc384a6fc59a7578d0e7" | — | — |  |  |
| `houou/race/42-1.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:33 GMT | HIT | public, max-age=0, must-revalidate | "babdcc885ff3dc384a6fc59a7578d0e7" | — | — | 5c1303269e39 | 新（最後の変更の版） |
| `houou/race/42-1.json` | HEAD | ?v=etg01-97b7cc3c | 200 | Sun, 29 Nov 2026 09:38:34 GMT | HIT | public, max-age=0, must-revalidate | "babdcc885ff3dc384a6fc59a7578d0e7" | — | — |  |  |
| `houou/race/42-1.json` | GET | ?v=etg01-97b7cc3c | 200 | Sun, 29 Nov 2026 09:38:34 GMT | HIT | public, max-age=0, must-revalidate | "babdcc885ff3dc384a6fc59a7578d0e7" | — | — | 5c1303269e39 | 新（最後の変更の版） |
| `houou/race/42-2.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:34 GMT | HIT | public, max-age=0, must-revalidate | "62a024ece897385cbbcde653779e747c" | — | — |  |  |
| `houou/race/42-2.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:34 GMT | HIT | public, max-age=0, must-revalidate | "62a024ece897385cbbcde653779e747c" | — | — | 320539015453 | 新（最後の変更の版） |
| `houou/race/42-2.json` | HEAD | ?v=etg01-81b550af | 200 | Sun, 29 Nov 2026 09:38:34 GMT | HIT | public, max-age=0, must-revalidate | "62a024ece897385cbbcde653779e747c" | — | — |  |  |
| `houou/race/42-2.json` | GET | ?v=etg01-81b550af | 200 | Sun, 29 Nov 2026 09:38:34 GMT | HIT | public, max-age=0, must-revalidate | "62a024ece897385cbbcde653779e747c" | — | — | 320539015453 | 新（最後の変更の版） |
| `houou/race/43-1.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:34 GMT | HIT | public, max-age=0, must-revalidate | "d4d2d0a01acb0dd45a9e74c48ea1aa4d" | — | — |  |  |
| `houou/race/43-1.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:34 GMT | HIT | public, max-age=0, must-revalidate | "d4d2d0a01acb0dd45a9e74c48ea1aa4d" | — | — | b0e684debd13 | 新（最後の変更の版） |
| `houou/race/43-1.json` | HEAD | ?v=etg01-36ad7bda | 200 | Sun, 29 Nov 2026 09:38:34 GMT | HIT | public, max-age=0, must-revalidate | "d4d2d0a01acb0dd45a9e74c48ea1aa4d" | — | — |  |  |
| `houou/race/43-1.json` | GET | ?v=etg01-36ad7bda | 200 | Sun, 29 Nov 2026 09:38:35 GMT | HIT | public, max-age=0, must-revalidate | "d4d2d0a01acb0dd45a9e74c48ea1aa4d" | — | — | b0e684debd13 | 新（最後の変更の版） |
| `houou/results/伊藤康介.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:35 GMT | HIT | public, max-age=0, must-revalidate | "a19b7c42a0ba249183ee843e8b56dddf" | — | — |  |  |
| `houou/results/伊藤康介.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:35 GMT | HIT | public, max-age=0, must-revalidate | "a19b7c42a0ba249183ee843e8b56dddf" | — | — | 71d511f168c3 | 新（最後の変更の版） |
| `houou/results/伊藤康介.json` | HEAD | ?v=etg01-8698a35f | 200 | Sun, 29 Nov 2026 09:38:35 GMT | HIT | public, max-age=0, must-revalidate | "a19b7c42a0ba249183ee843e8b56dddf" | — | — |  |  |
| `houou/results/伊藤康介.json` | GET | ?v=etg01-8698a35f | 200 | Sun, 29 Nov 2026 09:38:35 GMT | HIT | public, max-age=0, must-revalidate | "a19b7c42a0ba249183ee843e8b56dddf" | — | — | 71d511f168c3 | 新（最後の変更の版） |
| `pro/plans.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:35 GMT | HIT | public, max-age=0, must-revalidate | "eaf8f1b9c3ed0a187b74cbabd54258b1" | — | — |  |  |
| `pro/plans.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:35 GMT | HIT | public, max-age=0, must-revalidate | "eaf8f1b9c3ed0a187b74cbabd54258b1" | — | — | fd5b88b5f254 | 新（最後の変更の版） |
| `pro/plans.json` | HEAD | ?v=etg01-67cd9eaf | 200 | Sun, 29 Nov 2026 09:38:36 GMT | HIT | public, max-age=0, must-revalidate | "eaf8f1b9c3ed0a187b74cbabd54258b1" | — | — |  |  |
| `pro/plans.json` | GET | ?v=etg01-67cd9eaf | 200 | Sun, 29 Nov 2026 09:38:36 GMT | HIT | public, max-age=0, must-revalidate | "eaf8f1b9c3ed0a187b74cbabd54258b1" | — | — | fd5b88b5f254 | 新（最後の変更の版） |
| `houou/players/leagues.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:36 GMT | HIT | public, max-age=0, must-revalidate | "31023edd5b8f0a6d441664e9e1b140fc" | — | — |  |  |
| `houou/players/leagues.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:36 GMT | HIT | public, max-age=0, must-revalidate | "31023edd5b8f0a6d441664e9e1b140fc" | — | — | 98cd7d6907b2 | 新（最後の変更の版） |
| `houou/players/leagues.json` | HEAD | ?v=etg01-e4bd7676 | 200 | Sun, 29 Nov 2026 09:38:36 GMT | HIT | public, max-age=0, must-revalidate | "31023edd5b8f0a6d441664e9e1b140fc" | — | — |  |  |
| `houou/players/leagues.json` | GET | ?v=etg01-e4bd7676 | 200 | Sun, 29 Nov 2026 09:38:36 GMT | HIT | public, max-age=0, must-revalidate | "31023edd5b8f0a6d441664e9e1b140fc" | — | — | 98cd7d6907b2 | 新（最後の変更の版） |
| `ouka/players/leagues.json` | HEAD | なし | 200 | Sun, 29 Nov 2026 09:38:36 GMT | HIT | public, max-age=0, must-revalidate | "c68d26a44f4969bd139748045fddec9e" | — | — |  |  |
| `ouka/players/leagues.json` | GET | なし | 200 | Sun, 29 Nov 2026 09:38:37 GMT | HIT | public, max-age=0, must-revalidate | "c68d26a44f4969bd139748045fddec9e" | — | — | f9bc2d93ecd8 | 新（最後の変更の版） |
| `ouka/players/leagues.json` | HEAD | ?v=etg01-22b0c6fb | 200 | Sun, 29 Nov 2026 09:38:37 GMT | HIT | public, max-age=0, must-revalidate | "c68d26a44f4969bd139748045fddec9e" | — | — |  |  |
| `ouka/players/leagues.json` | GET | ?v=etg01-22b0c6fb | 200 | Sun, 29 Nov 2026 09:38:37 GMT | HIT | public, max-age=0, must-revalidate | "c68d26a44f4969bd139748045fddec9e" | — | — | f9bc2d93ecd8 | 新（最後の変更の版） |

#### 版（git）

| ファイル | 最後の変更 | その sha256 先頭12 | 一つ前の変更 | その sha256 先頭12 |
|---|---|---|---|---|
| `houou/search.json` | 6591c16c1 | 7bb3789263bf | 888add4c6 | 381a066a08c1 |
| `pro/search.json` | 6591c16c1 | 76c56121b9d4 | 888add4c6 | f6e67e430ee0 |
| `top/birthdays.json` | 6591c16c1 | 04c10d708ed3 | 888add4c6 | e0d37c710641 |
| `houou/ask-players.json` | 6591c16c1 | db45a7a58ab7 | 888add4c6 | c7bc7f49c19f |
| `houou/race/42-1.json` | 6591c16c1 | 5c1303269e39 | c19c2147d | 1c43db1f82a2 |
| `houou/race/42-2.json` | 6591c16c1 | 320539015453 | c19c2147d | b3489125c118 |
| `houou/race/43-1.json` | 6591c16c1 | b0e684debd13 | c19c2147d | e614d53e3201 |
| `houou/results/伊藤康介.json` | 6591c16c1 | 71d511f168c3 | 1540e5728 | ceb8e72b50a6 |
| `pro/plans.json` | 9961c3db3 | fd5b88b5f254 | 167a85147 | f205c9626fb6 |
| `houou/players/leagues.json` | 4a91e2bd5 | 98cd7d6907b2 |  | — |
| `ouka/players/leagues.json` | d8443ed3e | f9bc2d93ecd8 |  | — |

`houou/players/leagues.json`・`ouka/players/leagues.json` は作られたコミットのまま変わっていないので「一つ前の変更」が無い。

### 手順3: 読み取れること（事実）

#### ビルドと計測の時刻

check-run は `GITHUB_TOKEN` で `commits/<SHA>/check-runs?filter=all` を引いた。本番かプレビューかは、完了した check-run の `output.summary` に `Preview` が無いことで見分けた（docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」）。

| ファイル | 最後に変えたコミット | そのコミットの本番の「Workers Builds: mj」完了 | 1回目の計測まで | 2回目の計測まで | `age` |
|---|---|---|---|---|---|
| 6591c16c で変わった8件 | 6591c16c1 | 2026-11-28T19:12:53Z（success） | 約14時間20分 | 約14時間26分 | 返らない |
| `pro/plans.json` | 9961c3db3 | 2026-11-28T19:08:41Z（success） | 約14時間24分 | 約14時間30分 | 返らない |
| `houou/players/leagues.json` | 4a91e2bd5 | このコミットに付くのはプレビューの check-run だけ（2026-10-12T12:41Z）。本番の check-run は同じ push の先頭の別コミットに付いたと見られ、引いていない | 約48日 | 約48日 | 返らない |
| `ouka/players/leagues.json` | d8443ed3e | 同上（プレビュー 2026-10-17T03:26Z だけ） | 約43日 | 約43日 | 返らない |

6591c16c の後にも本番のビルドが3回あった（4a7da1771 02:28:35Z・4d7832846 02:30:12Z・4148a56db 02:34:04Z、いずれも success）。この3つでは対象の json は変わっていない。最後の本番のビルドから1回目の計測までは約7時間。

#### 事実

- 11件とも、2回の計測の全8通り（HEAD/GET × クエリ無し/`?v=`）で、本文は**最後に変えたコミットの版**と一致した（古い版・どちらでもない版は無かった）。ETag も1回目と2回目、クエリ無しと `?v=` で同じ
- `cache-control` は全件 `public, max-age=0, must-revalidate`（`_headers` に json の規則が無いので既定の値。#154 の時の `max-age=86400` は今は無い）
- `cf-cache-status`: 1回目のクエリ無しの HEAD で4件（`pro/search.json`・`top/birthdays.json`・`houou/race/42-1.json`・`pro/plans.json`）が MISS、ほかはすべて HIT。2回目は全件 HIT。毎回別の値の `?v=` でも、初めての値で HIT が返った
- `age`・`last-modified` は返らない。**`age` からエッジのエントリがデプロイの後に作られたとは言えない**（判断の材料にならない）
- ETag は、本文の md5・git の blob の SHA のどちらとも一致しない（4件で確かめた。値の関係は推測しない）

#### #154 の判定基準に照らして

- 今の材料では**どちらに当たるか決められない**。本文はデプロイの約14時間後（別のデプロイの約7時間後）に新しい版だったが、デプロイの前に古い版がエッジにあったかが分からず、`age` も返らないため、「デプロイの直後に置き換わった」とも「TTL が切れて置き換わった」とも言えない
- 決めるのに要るもの: (1) デプロイの直前に古い版をエッジに載せた（GET して HIT を確かめた）記録、(2) 本番のビルドの完了の直後から数分おきの計測で、本文が古い版から新しい版に変わる時刻（または15分たっても古い版のまま、という記録）
- 補足: `?v=<初めての値>` でも HIT が返るので、クエリでキャッシュを避けた比べ（エッジを通らない版の取得）には使えない見込み。次の指示でもクエリ無しと `?v=` を並べるなら、同じ値になることを前提に読む

### マージ

- 2026-11-29、`git push origin work/1129-etg:cloudflare` の範囲: `11554cda8..e725d7fca`（push 直前に再 fetch して `origin/cloudflare` が HEAD の祖先であることを確かめた）。docs のみなので Workers Builds は走らない見込み

## 報告

- 状態: 判断待ち / 続き: CHAT-1129-ETG-02
- ブランチ: work/1129-etg
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1129-ETG-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1129-etg
- 確認用URL: なし
- マージ: 済（e725d7fca）
- issue: #156（着手中と、判断待ちのコメントだけ。本文・状態・ラベルは変えていない）、#154（読んだだけ）
- 判断が必要なこと:
  - 結果の要点: 本番の json 11件は、2回の計測（09:33Z・09:38Z）とも本文が最後に変えたコミットの版と一致。`age` は返らず、`?v=` の初めての値でも HIT。デプロイの前に古い版がエッジにあったか分からないため、#154 の判定基準のどちらに当たるかは決められない（`## 経過`「手順3」）
  - 次の指示（CHAT-1129-ETG-02）の手順の案: 毎朝の再生成（04:10 JST ごろ）を使う。対象は毎日に近く変わる `pro/plans.json`（14日中13日）・`pro/search.json`・`top/birthdays.json`・`houou/search.json`・`houou/ask-players.json`。(1) 03:55 JST ごろに各ファイルを GET し、HIT と古い版の sha256 を記録する（古い版をエッジに載せる）。(2) 再生成のコミットの本番の「Workers Builds: mj」が completed（summary に Preview が無い）になった時刻を起点に、+0・+1・+2・+3・+5・+10・+15分の7回、HEAD と GET を測り、本文が古い版か新しい版かを記録する。そのコミットで変わったファイルだけを判定に使う。(3) 15分たっても古い版なら、CLAUDE.md の待機の上限（15分）に当たるので、そこで記録して止め、1日まで追うかは平野さんの判断にする
  - 所要時間の見込み: 準備 15分＋再生成とビルドの待ち 5〜10分（04:10 ごろのコミット、ビルドは1〜2分で completed になった実績）＋計測 15分＝約35〜40分。セッションを 03:50 JST ごろに動かす手段（予約のメッセージなど）が要る
  - 代わりの案: 再生成のワークフローを手動で実行して時刻を選ぶ（本番への push を伴うので平野さんの判断。docs/notes/github-actions.md「ワークフローを手動実行するとき」）
  - #154 の前提は変わっている: json は今 `public, max-age=0, must-revalidate`（既定）で、ブラウザ側の1日の陳腐化は無くなった。#156 で確かめる意味（エッジの置き換わり）が今も要るかも判断の対象
- 未確認の項目:
  - `houou/players/leagues.json`・`ouka/players/leagues.json` の本番のビルドの check-run（変えたコミットにはプレビューの check-run だけが付き、同じ push の先頭のコミットを引いていない。今回の判定には使わないので追っていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2c1fb493）: https://github.com/retroeater/mj-logs/tree/main/guide/2c1fb493

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2c1fb493/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2c1fb493/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2c1fb493/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2c1fb493/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2c1fb493/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2c1fb493/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/11554cda.md

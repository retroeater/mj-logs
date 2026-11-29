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

## 報告

- 状態: 対応中
- ブランチ: work/1129-etg
- ログ: https://github.com/retroeater/mj/blob/work/1129-etg/docs/logs/CHAT-1129-ETG-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1129-etg
- 確認用URL: なし
- マージ: 未
- issue: #156
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 11554cda）: https://github.com/retroeater/mj-logs/tree/main/guide/11554cda

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/11554cda.md

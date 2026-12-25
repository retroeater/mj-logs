# CHAT-1223-CFU-05

- 着手日時: 2026-12-25
- 対象issue: なし
- ブランチ: work/1223-cfu-md
- 着手時HEAD: 1ac74552bc6c7180d499b3f2013b5ad3c8a5aa74

## 指示

【Claude作成】Claude Code 向け指示：`/title/` の Markdown for Agents の効果と影響を本番で確かめ、Cloudflare の設定2件を記録する
Chat-Ref: CHAT-1223-CFU-05
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-cfu-md の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-cfu-md を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが 2026-12-25 にダッシュボードで行った設定2件（案1・案8）を文書に残す。案8（`/title/` だけの Markdown for Agents）は、AI に Markdown が返ること・普通の閲覧に影響が無いことを本番で確かめ、続けるか・広げるか・やめるかの材料をそろえる。
決定（2026-12-23、平野さん。docs/decisions/cloudflare.md「2026-12-23（CHAT-1223-CFU-01、Cloudflare 活用の改善案20個の採否）」）

* 案1: Synthetic monitoring の対象のうち、廃止済みの2ページを `/pro/`・`/log/` に替える
* 案8: Markdown for Agents を `/title/` だけで試す

前提（チャット側。平野さんの決定ではない）

* 平野さんが 2026-12-25 に画面を見せた（申告値。セッションからは設定そのものを検証できない）
   * 案1: Synthetic monitoring の Browser tests は `ryoei.pro/title/`（100）・`ryoei.pro/live/`（99）・`ryoei.pro/`（99）・`ryoei.pro/log/`（100）・`ryoei.pro/pro/`（95）の5本。どれも Tokyo・Daily。括弧の中は 2026-12-25 の画面のスコア。定期実行の残りの枠は 0
   * 案8: Rules → Overview の Configuration Rules に「Markdown for Agents (/title/)」が1本、Active。式は `starts_with(http.request.uri.path, "/title/")`。On にしたのは Markdown for Agents（画面の表示は BETA）だけ
* 案8 の設定前は、`Accept: text/markdown` で `/title/` を取っても `text/html` だった（2026-11-27 の取得、docs/notes/search-for-agents.md）
* 公式の文書（検索の結果で読んだ抜粋。原文は手順1で確かめる）: 変換した応答は `Vary` に `Accept` を含む。2026-10-09 の変更で、上限は展開後の HTML 6 MiB、`x-markdown-tokens`・`x-original-tokens` のヘッダと `Content-Length` は付かなくなった。以前のブログの例にあるこれらのヘッダが無いことは、失敗ではない
   * https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/
   * https://developers.cloudflare.com/changelog/post/2026-10-09-markdown-for-agents-in-process-conversion/
* #304 の本文の (11) に書かれた5本の URL の直しは、担当の MCK へチャット側がコメントで伝えた。この指示では #304 を変えない
* HTML の回数制限（IP ごとに1分30回、docs/notes/cloudflare.md「Rate limiting rules」）に当たらないよう、本番への取得は逐次で、1分に20回以下にする

手順

1. 公式の文書で、変換の対象・上限・応答ヘッダ・キャッシュの扱い・変換できないときの返り方を確かめ、上の前提と違う所をログに書く
2. 本番で確かめ、結果を表にしてログに書く
   * 対象のページ: `/title/` の入口と、`title/` の下から型の違うページを3〜5つ（一番大きい HTML を1つ含める）。範囲の外として `/`・`/live/`・`/pro/` も見る
   * `Accept: text/markdown` では、`/title/` の下が `text/markdown` で返り、範囲の外は `text/html` のまま
   * ブラウザの普通の `Accept`・`*/*`・`Accept` なしでは、`/title/` の下も HTML が返る。取り違えが無いかを、同じ URL を Markdown → HTML → Markdown → HTML の順に取って見る（キャッシュが混ざらないか）
   * HTML の応答が設定の影響を受けていないか: 範囲の外のページと比べて、CSP などのセキュリティのヘッダ・`Cache-Control`・圧縮・状態コードが今までどおりか。`/title/` の画像・JSON など HTML でないファイルが変わらず返るか
   * Markdown の質: 期・優勝者・日付などの表が HTML の値と合うか（1ページにつき数か所を突き合わせる）、選手名・見出し・リンクが残るか、要らない部品（ボタンの文字・スクリプト）がどれだけ混じるか。HTML と Markdown の大きさ（バイト）を並べる
   * 存在しない URL と 301 で転送される URL を1つずつ、`Accept: text/markdown` でも状態コードが変わらないか
   * Chromium で `/title/` の入口と下のページを1つずつ開き、表示・検索・コンソールに問題が無いか
3. 文書を直す
   * docs/notes/cloudflare.md「Synthetic monitoring の定期実行」の表と説明を、今の5本に直す（外した2本は、外した日と最後の意味が分かる1行にまとめる。URL の例も今あるページにする）
   * docs/notes/cloudflare.md に、案8 の設定（ルール名・式・何を On にしたか・入れた日・確かめた結果・戻し方〈Rules → Overview の一覧で、このルールを無効にする〉）を書く。サイト全体の同名のスイッチは使っていないことも書く
   * docs/notes/search-for-agents.md の「Markdown for Agents は無効」の記述に、`/title/` だけ有効にしたことが分かるようにする
   * docs/decisions/cloudflare.md の案1・案8 に、実施した日を足す
   * どのくらい使われているかを後で数える方法があるか（今ある読み取りのトークンと GraphQL の集計で、`/title/` の `text/markdown` の応答を数えられるか）を文書とスキーマの説明で調べ、結果をログに書く。数える仕組みはこの指示では作らない

報告に入れること

* 続ける・広げる・やめるのどれを勧めるかと、その根拠（表の値の一致・大きさの差・影響の有無）。決めるのは平野さんなので、文書には「試し中」と書く

止まる条件

* 普通の閲覧で Markdown が返る・HTML の応答が崩れる・セキュリティのヘッダが消えるなど、利用者に影響が見つかった: 文書の直しへ進まず、すぐに報告する。報告の一番上に、平野さんがルールを無効にする手順（https://dash.cloudflare.com/ → ryoei.pro → Rules → Overview → 「Markdown for Agents (/title/)」を無効にする）を書く
* `Accept: text/markdown` でも `/title/` が Markdown にならない: 少し時間を置いて1回だけ取り直し、それでもならなければ、文書には「設定したが効いていない」と事実を書いて手順3まで進め、原因の候補を報告する
* 差分が、docs/notes/cloudflare.md・docs/notes/search-for-agents.md・docs/decisions/・docs/logs/ から出る
* 同じ目的の issue・未マージの work/ ブランチがある
* 未マージの work/ ブランチが上の文書の同じ節を変えていて、試しに合わせると（`git merge-tree`）衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-CFU-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5b193500）: https://github.com/retroeater/mj-logs/tree/main/guide/5b193500

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5b193500.md

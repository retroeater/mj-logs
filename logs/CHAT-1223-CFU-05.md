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

## 経過

- 着手前の確認: 指示欄の末尾は一致。雛形の行の欠けは無し。同じ Chat-Ref のコミット・`work/1223-cfu-md` は無し。同じ目的の issue は無し（Markdown for Agents・text/markdown は 0 件。Synthetic monitoring は #304・#125・#550 で別の目的）。未マージの work/（18本）に、cloudflare.md・search-for-agents.md・decisions/cloudflare.md を変えるものは無し

### 手順1: 公式の文書（2026-12-25 に読んだ）

出典: https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/ ・ https://developers.cloudflare.com/changelog/post/2026-10-09-markdown-for-agents-in-process-conversion/

| 項目 | 公式の記述 |
|---|---|
| 対象 | HTML だけ。`Accept` に `text/markdown` を含む要求を、オリジンの HTML から変換する |
| 上限 | 展開後の HTML 6 MiB。超えた分は切り詰め（`partial`）として集計に出る |
| 応答ヘッダ | `Content-Type: text/markdown; charset=utf-8`、`Vary` に `Accept`。`Content-Length`・`Content-Encoding`・`Content-Range`・`Transfer-Encoding`・`ETag`・`Last-Modified` は消える。CSP・HSTS・`Cache-Control` などは残る |
| Content-Signal | オリジンが付けなければ `ai-train=yes, search=yes, ai-input=yes` を足す |
| 中身 | meta からの YAML、本文、末尾に JSON-LD。ヘッダ・フッタ・ナビ・スクリプトは除く |
| キャッシュ | `Vary: Accept` により、Markdown と HTML を分けて持たせる |
| 変換できないとき | 返り方（HTML に戻るか）の記述は見つからない。集計の区分に `error`・`unfinished` がある |
| 料金 | Pro・Business・Enterprise で追加の料金なし |

- 前提と違う所は無し。前提に無かったのは Content-Signal の付加（今の `robots.txt` の宣言と同じ値なので、方針とは食い違わない）と、専用の集計があること

### 手順2: 本番の確かめ（2026-12-25、UA に `mj-internal`、46回を逐次・3.3秒間隔）

全ページで、CSP・HSTS・X-Frame-Options・X-Content-Type-Options・Referrer-Policy・Permissions-Policy は同じ値。`Cache-Control` はどの 200・404 も `public, max-age=0, must-revalidate`、圧縮は br。

| URL | `text/markdown` の応答 | ほかの `Accept` の応答 | HTML（バイト） | Markdown（バイト） | 比 | 転送量（br） |
|---|---|---|---|---|---|---|
| `/title/`（一番大きい） | 200 Markdown | 200 HTML | 30,324 | 5,904 | 19% | 4,865 → 2,058 |
| `/title/houou/` | 200 Markdown | 200 HTML | 22,966 | 6,166 | 27% | 2,785 → 1,502 |
| `/title/houou/1.html` | 200 Markdown | 200 HTML | 4,746 | 1,087 | 23% | 1,496 → 573 |
| `/title/wrc/` | 200 Markdown | 200 HTML | 5,363 | 1,430 | 27% | 1,610 → 682 |
| `/title/m-tournament/2026.html` | 200 Markdown | 200 HTML | 5,219 | 1,480 | 28% | 1,603 → 696 |
| `/`・`/live/`・`/pro/`（範囲の外） | 200 HTML | 200 HTML（中身も同じ） | - | - | - | - |
| `/title/search.json`・`/title/years.json` | 200 JSON | 200 JSON（中身も同じ） | - | - | - | - |
| `/title/nonexistent-cfu05/`（無い URL） | 404 HTML | 404 HTML | - | - | - | - |
| `/title/houou`（転送） | 301 → `/title/houou/` | 301 → 同じ | - | - | - | - |

- 「ほかの `Accept`」は、ブラウザの値・`*/*`・`Accept` なしの3通り（`title/` の5ページ）。Markdown → HTML → Markdown → HTML の順でも混ざらず、同じ種類の2回は中身が一致した
- `text/markdown, text/html;q=0.9` は Markdown、`text/html, text/markdown;q=0.5` は HTML（優先の順に従う）
- HTML の本文は、`title/` の5ページ・`/live/`・JSON 2つがリポジトリのファイルとバイト単位で同じ。`/` は最新の cloudflare（451c3f8bd0）のものと同じ
- HTML の応答には `Vary: accept` が付かない（Markdown の応答と、両方を並べた要求の応答には付く）。Cloudflare の中では混ざらなかった。間に入る別の共有キャッシュは試していないが、`max-age=0, must-revalidate` なので毎回確かめ直す
- `title/` の下に画像のファイルは無い（写真は外部の配信元）。HTML でないものは JSON 2つで確かめた

Markdown の質:

- 5ページの全 77 行（期・大会・氏名・年・順位）を機械で突き合わせ、欠け・順番の違いは 0。見出し（h1・h2）は全部、リンクは全 74 本が残る（絶対 URL になる）
- 弱い点: 期・氏名・年・順位が区切りなしでつながる（「第1期島田昭1984年」「伊藤優孝4位」）。ページは表ではなくリストなので、Markdown も表にならない
- 混じる部品: 5ページとも「本文へスキップ」。入口の `/title/` は「×」「✕ 解除」「お気に入りの選手はまだいません…」「‹ 戻る」と、絞り込みの選択肢（年 54件・大会名）が文字の塊で入る。スクリプトは JSON-LD だけ
- 写真の URL が Markdown の 8〜44% を占める（`/title/` 2,598 バイト、`/title/houou/` 2,343 バイト）

Chromium（`/title/`・`/title/houou/1.html`、幅 1280）: どちらも 200・`text/html` で表示は正常。「鳳凰戦」の検索で候補と結果が出る。コンソールのエラーは、この環境から計測のビーコン（static.cloudflareinsights.com）へ届かないことによるものだけ。

### 手順3: 使われた件数の数え方（調べただけ。作っていない）

- ダッシュボード: Agent Readiness → Markdown for Agents の Analytics（変換の件数・ページ・UA・失敗の理由）と Logs
- GraphQL の専用の集計 `markdownForAgentsAdaptiveGroups`: `count` と、`pageUrl`・`userAgent`・`outcome` ごとの件数。必要な権限は Analytics Read で、全プランで使える。問い合わせは7日前まで（毎月ではなく毎週取る必要がある）。標本からの推定値
- 今の `CF_ANALYTICS_TOKEN`（ゾーンの Analytics Read）で読める見込み。実際には問い合わせていない
- もう1つは `httpRequestsAdaptiveGroups` で、`edgeResponseContentTypeName` と `clientRequestPath` で絞る形。この2つの項目は、同じトークンで取ったスキーマの一覧にある（CHAT-1221-BTS-01 のログ）。Markdown の値の名前は未確認

### 文書

- docs/notes/cloudflare.md（Synthetic monitoring の5本、Markdown for Agents の節）・docs/notes/search-for-agents.md・docs/decisions/cloudflare.md（案1・案8 に実施した日）を直した。決定は CFU-01 の節に既にあるので、新しい節は作らない。作業中の回答は無し
- 「止めるもの」に当たるか: 事実の記録だけのドキュメントで、規則・権限・費用を変えない。当たらない
- check-assets: success（実行 51770015719）。マージ: `9dd65d0ce9..dc408d1ef4`

## 報告

- 状態: 判断待ち
- ブランチ: work/1223-cfu-md
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-CFU-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-cfu-md
- 確認用URL: なし
- マージ: 済（dc408d1ef4。文書だけ）
- issue: なし
- 判断が必要なこと:
  - `/title/` の Markdown for Agents を続けるか・広げるか・やめるか。**勧めるのは「`/title/` だけで続け、まだ広げない」**（文書には「試し中」と書いた）
    - 続ける根拠: 効いている（`title/` の5ページとも Markdown が返る）。期・氏名・年・順位の 77 行とリンク 74 本に欠けが無い。大きさは HTML の 19〜28%。普通の閲覧・ヘッダ・404・転送・範囲の外への影響は見つからず、追加の料金も無い
    - まだ広げない根拠: AI が実際に使っているかが未確認。期・氏名・年が区切りなしでつながる（「第1期島田昭1984年」）ので、`/pro/`・`/live/` では値の読み違いが無いかを先に見たい
    - 次の一手の案: 2027-01 の間に1回、平野さんがダッシュボードの Agent Readiness → Markdown for Agents → Analytics で、変換の件数と Top user agents を見る（7日前までの分が出る見込み。2026-12-25 の分には Code の確かめの約20件が混じる）。AI の要求があれば広げる範囲を決め、無ければそのまま置く
    - やめるとき: https://dash.cloudflare.com/ → ryoei.pro → Rules → Overview で「Markdown for Agents (/title/)」を無効にする
- 未確認の項目:
  - 設定そのもの（ルールの式・Synthetic monitoring の5本とスコア）は平野さんの申告値で、セッションからは検証できない。Markdown が `/title/` の下だけで返ることは本番で確かめた
  - 変換に失敗したときの返り方は、公式の文書に見つからず、確かめていない
  - GraphQL の専用の集計（`markdownForAgentsAdaptiveGroups`）を今のトークンで読めるかは、問い合わせて確かめていない（必要な権限の名前は合う）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5b193500）: https://github.com/retroeater/mj-logs/tree/main/guide/5b193500

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5b193500.md

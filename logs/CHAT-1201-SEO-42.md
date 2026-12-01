# CHAT-1201-SEO-42

- 着手日時: 2026-12-01
- 対象issue: #458, #680
- ブランチ: work/1201-seo-cmp
- 着手時HEAD: 6e9df128f

## 指示

【Claude作成】Claude Code 向け指示：12/1 の月次の URL 検査の結果を 11/12〜13 の全件と比べてまとめ、#680 の決定を記録して閉じる（#458・#680） Chat-Ref: CHAT-1201-SEO-42 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい〈調査と記録だけの指示。変えるのは docs/gsc/inspect/2026-12-01-summary.md・docs/decisions/seo-bing.md・docs/logs だけ〉 貼る時機: いつでも（CHAT-1201-SEO-26 と同じセッションでよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/1201-seo-cmp〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-seo-cmp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-seo-cmp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-seo-cmp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで docs/decisions/*.md・docs/logs/ の末尾の追記どうし、または両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1201-SEO-26 で起動した月次の URL 検査（fetch-gsc #27）の結果を、11/12〜13 の全件の結果と比べ、案A（11/13 の子サイトマップ4件の個別送信）の後に登録がどう変わったかをまとめる。あわせて #680 の決定を記録して閉じる。
決定（2026-12-01、平野さん）

* #680 の男女の入口（`title/nihon-series/`・`title/joryu-nihon-series/`）に相互リンクは足さない。名前の似たタイトル戦（WRC と WRC-R など）の着地の取り違えを、個別のリンクで救うことはしない（方針）
* #680 は閉じる（この指示で）

前提（チャット側。平野さんの決定ではない）

* fetch-gsc #27（ID 46559361625、ref cloudflare・`task=inspect-monthly`・`commit=true`）は 2026-12-01 11:12 JST に始まり、198分18秒で success（mj-logs の actions/status.md、14:32 JST の書き出しでチャット側が読んだ）。結果は `docs/gsc/inspect/2026-12-01.csv` に入っている見込み（要確認）。無い・件数が 1,900 から大きく外れるなら、手順1で書いて止まる
* SEO-26 の (a) の内訳: 1,900件（順位1 新しい URL 239・順位2 前回が登録済みでない 1,361・順位3 0・順位4 登録済みの見直し 300）。サイトマップ別 live 989・saikyo 498・title 337・wayhome 45・pages 24・mtsuku 7・exam 0（SEO-26 のログ）
* 比べの軸（SEO-26 の前提と同じ）: 同じ URL の 11/12〜13 の行と 12/1 の行を並べ、サイトマップ別・ページの種類別（SEO-22 のまとめと同じ単位）に「未登録 → 登録済み」「登録済み → 未登録」「変わらず」の件数を数える。案A の4つ（title・live・mtsuku・exam）と、送信を変えていない saikyo・pages・wayhome を分けて並べる。exam は 12/1 の行が無いので「比べられない」と書く。順位1（新しい URL）は前回の行が無いので、比べと分けて「12/1 に登録済みだった割合」だけを出す。相関しか言えないこと（live は公開からの日数も効く。順位2 の 149件は今回取っていない）を書く
* 参考（チャット側が 2026-11-16 に URL 検査の画面で見た2件）: `/live/houou/41/f.html`・`/live/jwrc/15/b16.html` は「検出 - インデックス未登録」で、参照元ページが「検出されませんでした」。12/1 の CSV にこの2件があれば、その結果を1行添える
* #690（LVP 系列。title/ と live/ の期ページを両方向にリンクする）は、12/1 の取得の後にマージする段取り。12/1 の結果は #690 の前の状態で、1/1 の取得が内部リンクの効き目を見る回になる、とまとめに1行書く
* #680 の材料は SEO-26 のログの `## 経過`（「麻雀日本シリーズ」の着地: 11/1 export 男子 0・女流 48 → 12/1 export 男子 28・女流 12 など）。閉じるときのコメントにこの要点と決定を書く
* まとめは `docs/gsc/inspect/2026-12-01-summary.md` に、件数の表と判断に要る URL だけ（全件は CSV）。書き方は `docs/gsc/inspect/2026-11-12-summary.md` に合わせる
* 決定の記録先は docs/decisions/seo-bing.md（docs/decisions/README.md の書き方で節を足す）

手順

1. `docs/gsc/inspect/2026-12-01.csv` が origin/cloudflare にあり、行数・`inspected_at`・列が SEO-25 で決めた形どおりかを確かめ、件数とエラーの行の件数をログに書く。上の比べの軸でまとめを作り、md を置く
2. 上の決定を seo-bing.md に足す。#458 に、まとめの要点（件数）と md の場所をコメントする（本文・状態・ラベルは変えない）。#680 に、決定と SEO-26 の着地の要点をコメントして閉じる（「状況:」のラベルがあれば外す。CLAUDE.md の issue のクローズの規則）
3. ログの `## 報告` の「判断が必要なこと」に、次の2点の材料を書く（判断はチャット側が平野さんに一問一答で伺う）: (i) 案B のうち #690 で足りない部分（前後の期・決勝メンバーへのリンクなど）を進めるか（比べの結果から言えること・言えないこと）(ii) run-monthly.yml への月次の URL 検査の組み込み（#27 の所要 198分の実測と、Actions の分数〈#298〉の見込み。上限を下げる案〈例 1,000件〉の所要も）。CHAT-1201-SEO-26 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1201-SEO-42` を足す。ログを仕上げ、`git push origin work/1201-seo-cmp:cloudflare` で入れる（push 直前の確かめは CLAUDE.md「ブランチ運用」）

止まる条件

* 手順1で CSV が無い、または件数が 1,800 未満（まとめを作らずに止まる）
* #680 に、閉じるのと食い違う新しいコメント（12/1 以降の、作業の着手・別の決定）がある（閉じずに止まる）
* 作業ブランチの差分（cloudflare との）に、docs/gsc/inspect/2026-12-01-summary.md・docs/decisions/seo-bing.md・docs/logs/ 以外のファイルがある
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-SEO-42.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは全ブランチに無し。`SEO` は最初の指示ではないため識別子の重複確認は対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し
- 作業ブランチ: `work/1201-seo-cmp` はローカル・リモートとも無く、`git checkout -b work/1201-seo-cmp origin/cloudflare` で作成
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- 1. `docs/gsc/inspect/2026-12-01.csv` は origin/cloudflare にあり（b1334f2e0「chore: fetch Search Console URL inspection」）。1,900行（見出しを除く）・重複 URL 0。列は 11/12 の CSV と同じ15列（url … referringUrls・inspected_at）。`inspected_at` は 2026-12-01T02:13:39Z〜05:30:50Z。`verdict` PASS 678・NEUTRAL 1,222、エラーの行 0
- fetch-gsc #27（46559361625）: completed / success。run_started_at 02:12:59Z・updated_at 05:31:17Z（run_duration 11,898秒 ≒ 198.3分）。ジョブのログ: 「検査: 1900件 / 11837秒(1件あたり 6.23秒)」「再試行: 0回 / 飛ばした URL: 0件」「残り: 739件」。ログ冒頭の「飛ばした(400 bad)」などはテストの段の出力
- まとめ `docs/gsc/inspect/2026-12-01-summary.md` を置いた（集計は scratchpad の Python で、11/12 の CSV は URL ごとの最後の行を前回とした）。要点: 前回の行がある 1,661件で 未→登録済み 242件（title 102・saikyo 129・wayhome 10・pages 1・live 0）、登録済み→未 0件。title・saikyo の新しい登録はどちらも lastCrawlTime が 11/15〜16 に集中。live の旧 766件は lastCrawlTime が全件空。live の新しい URL 223件は 124件登録済み。`sitemap` 列に子サイトマップが出る件数は title 0→273・live 165→676
- 順位2 であふれて取らなかった前回未登録: live 107・mtsuku 50（今のサイトマップに無い URL を含む数。差し引き 149 と一致はさせていない）
- 2. seo-bing.md に「2026-12-01（CHAT-1201-SEO-42）」の節を足した。#458 にコメント（https://github.com/retroeater/mj/issues/458#issuecomment-7304448796 ）。#680 は 12/1 以降のコメントが無いことを確かめ（最後は 2026-11-13）、決定と着地の要点をコメント（https://github.com/retroeater/mj/issues/680#issuecomment-7304449125 ）して閉じた（completed）。「状況:」のラベルは元から無し
- 3. CHAT-1201-SEO-26 のログの状態の末尾に「/ 続き: CHAT-1201-SEO-42」を足した
- 状態を「判断待ち」とした: 手順3の材料を「判断が必要なこと」に書くため（_template.md の規則。SEO-26 と同じ扱い）

## 報告

- 状態: 判断待ち / 続き: CHAT-1201-SEO-43
- ブランチ: work/1201-seo-cmp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-SEO-42.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-seo-cmp
- 確認用URL: なし
- マージ: 済（work/1201-seo-cmp を fast-forward で cloudflare へ push。SHA はこのログを含むコミット）
- issue: #458（コメント）, #680（コメントして閉じた）
- 判断が必要なこと:
  - (i) 案B のうち #690 で足りない部分（前後の期・決勝メンバーへのリンク）を進めるか。言えること: title の未登録は 274 → 172件に減ったが、送信を変えていない saikyo も同じ割合で減っており（37% と 42%）、案A の効き目とも、ページの中身・リンクの不足が原因かとも切り分けられない。title の期で未登録のまま 166件、どの大会にも残る（oui 26・shinjinou 22・judan 20 など）。言えないこと: 内部リンクの効き目（#690 は今回の取得の後のマージで、1/1 の取得が最初の比べ）。1/1 の結果を待ってから決める材料のほうが多い
  - (ii) run-monthly.yml への月次の URL 検査の組み込み。#27 の実測: 1,900件で 198.3分（1件 6.23秒、再試行0）。リポジトリは private のため Actions の分数として月約200分（#298 の枠に足すと見込み。billing の実数は timing API で 0 と返り、未確認）。上限を 1,000件にすると約104分（1,000 × 6.23秒）。今回は 1,900件でも上限からあふれが 149件・残り 739件あり、1,000件にすると順位2 の未登録の全件を毎月は回せない
- 未確認の項目:
  - Actions の分数の実際の計上（`timing` の billable が 0 と返る。請求の画面は平野さん）
  - mtsuku の未登録 50件（今回取っていない）の状態
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a96c35ea）: https://github.com/retroeater/mj-logs/tree/main/guide/a96c35ea

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

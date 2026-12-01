# CHAT-1201-MCK-44

- 着手日時: 2026-12-01
- 対象issue: #304・#159・#653
- ブランチ: work/1201-mck-rec
- 着手時HEAD: 630fb278f

## 指示

【Claude作成】Claude Code 向け指示：#304 に「2026-12 実施」のコメントを書き、(5)・(6)・#653 の判断を記録する（CHAT-1201-MCK-43 の続き）
Chat-Ref: CHAT-1201-MCK-44
マージ: ドキュメントのみ（ログ・docs/decisions）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-mck-rec の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-mck-rec を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-mck-rec origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1201-MCK-43 の判断待ちに答え、2026-12 の回を #304 に記録する。Code の結果（MCK-43 のログ）と、チャット側が平野さんの Chrome で読んだ画面の値（下の表）を「2026-12 実施」のコメント1本にまとめる。#653 を作る実装は別の指示で行う（この指示では判断の記録だけ）。

### 決定（2026-12-01、平野さん）
- (5) pro/ に関わる 10件（#159・#13・#24・#82・#238・#405・#23・#22・#139・#416）の見直しは、#641（pro/ の公開）の指示で扱う。#159 のラベルは「状況: 保留」から「状況: 待ち」に変える
- (6) 判断待ちの3件（CHAT-1116-LVP-27・CHAT-1117-AIC-53・CHAT-1123-AIC-54）は、12/7 の週次の後に残っているかを見る（今は何もしない）
- #653（Web Analytics の計測の停止を週次で検知する）は作る。閾値は「1週間の訪問が0件」で通知する
- (14) Bing の Recommendations の「短い description」が 54 → 185 ページに増えた件は、SEO 系列のチャットへ伝言する（#304 には件数だけ書く）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-01 に平野さんの Chrome（Claude in Chrome）で読んだ値。Code からは検証できないので、コメントには「チャット側が画面で読んだ値」と明記する。11月の値は MCK-43 のログの `## 経過`「1. 項目」の表にある

| 項目 | 2026-12-01 に読んだ値 |
|---|---|
| (1) 生成 AI 機能（Search Console） | 28日（11-01〜11-28）表示回数 2,513・617ページ。3か月（09-06〜11-28）2,850・668ページ。上位は `/houou/ranking/total/` 158・houou の選手個別ページ・ouka の選手個別ページ・`/saikyo/2026/` 78 |
| (1) Web Analytics のリファラ（30日） | 上位15件に AI の参照元（chatgpt・perplexity・gemini・claude・copilot）は無い。上位は ryoei.pro 21,130・直接 3,550・[www.google.com](https://www.google.com) 2,310・search.yahoo.co.jp 1,120・t.co 490・[www.bing.com](https://www.bing.com) 180 |
| (1) AI Crawl Control（直近7日） | 要求 12k・許可 12k・失敗 67（403 が6・404 が61）。AI からの紹介 Google 1.46k・Microsoft 32・Baidu 4・DuckDuckGo 1。2xx の区分 AI Search 6.83k・Search Engine Crawler 2.88k・AI Assistant 112（Agent の区分は無い） |
| (2) Core Web Vitals（30日） | LCP 良好 100%・p50 268ms・p75 484ms・p90 797ms。INP 良好 100%。CLS 良好 97%・改善が必要 3%。訪問 8.2k・ページビュー 2.9万（計測は戻っている。範囲は欠けの後の 11-01 以降がほぼ全部） |
| (3) デバイス | Cloudflare の HTTP Traffic（30日、53.06万リクエスト）Desktop 406.35k（76.6%）・Mobile 121.84k（23.0%）・Tablet 2.44k（0.5%）。上位の UA に MJ12bot 3.8万などのボットが多く、11月（desktop 57.6% / mobile 41.8%）から逆転して見える。Web Analytics（人）は Mobile 20,500・Desktop 8,070・Tablet 470 |
| (7) ページ | 登録済み 4,080 / 未登録 4,190（重複 1,044・代替〈適切な canonical〉704・リダイレクト 318・noindex 171・soft 404 24・404 6・検出未登録 1,280・クロール済み未登録 645・5xx 0） |
| (8) クロールの統計情報 | 1.5万リクエスト・2.72億バイト・平均 107ms。200 92%・301 6%・404 2%・304 1%未満・ページアクセス エラー 1%未満・移動（その他）1%未満・その他のクライアントエラー（4XX）1%未満。403 の行は無い。4XX の例の5件は 09-14〜09-21 の旧 URL（`houou_ranking.html?sheet=…`・`jpml_pros.html?name=…`・`houou_leagues.html?name=…` 2件・`jpml_test.html`）で、新しいものではない |
| (9) 設定の照合 | ダッシュボードの API（GET）で、Speed・AI bot policies（ai_training=disallow 等）・Rate limiting 2本・カスタムルール1本・Domain Registration（自動更新・期限 2028-03-20・lock）・Workers Builds の除外は11月の値と食い違い無し。Zero Trust の Access のアプリケーション 0件。bot_management に `ai_agents`（全部 disabled）の項目が新しく出ている |
| (9) Security Insights（初回） | 全10件、ryoei.pro は3件: AI Labyrinth（Low）・security.txt（Low）・Super Bot Fight Mode（Moderate）。どれも見送り済みの提案。TLS・HSTS・MFA・WAF・SPF/DMARC の指摘は無い（ryoei.net・selflessness.net の指摘はこのリポジトリでは扱わない） |
| (9) 監査ログ | 2026-11-02 の Minimum TLS 1.2 の変更（06:29 UTC、`set_min_tls_version`、今の値も 1.2）と、Registrant の連絡先の変更の申請3件（01:58 UTC、`change_of_registrant_request_created`）を確かめた。ログインメールの変更の記録は監査ログ（アカウント・ユーザー）に無いが、今のログインメールのドメインが ryoei.net 以外であることを API で確かめた。→ 3つとも申告値から検証済みにできる |
| (10) | ホストの状態 ryoei.pro・www とも問題なし。手動による対策・セキュリティの問題とも「問題は検出されませんでした」 |
| (11) Synthetic monitoring | / 98・jpml_pros 99・houou_results 100・live/ 99・title/ 98（最終実行 11-30） |
| (12) 分析情報 | クリック 1,850（+324%）・表示 5.49万（+315%）。伸びたページ: `/houou/ranking/total/` 168（+243%）・houou の選手個別ページ・WRC-R の選手個別ページ。伸びたクエリ: 鳳凰戦の選手名のクエリ群・「鳳凰位 歴代」・「プロクイーン 2026」 |
| (13) 使用量（11-09〜12-08、途中） | Builds 395 / 6,000 分・リクエスト 31.03k・CPU 57.76k ms・D1 読み 1.3k・書き 925・$0。8割超え無し |
| (13) ビルド1回 | ダッシュボードの API（builds）で本番 18回: 最短 23秒・中央値 36秒・最長 71秒・失敗 0（11月の基準 約30秒） |
| (13) Subscriptions・Spend limits | Subscriptions に Observability の有料契約は無い（Workers Paid・Teams Free Base・Pro Plan・Free Plan）。Spend limits の Workers は $0.00 / $20.00（11-19 に設定） |
| (13) Observability の取り込み | 今の請求期間 取り込み 0.00 GB（画面の Included 50.0 GB）・保存 0.00 GB-月（Included 10.0 GB-月）・$0。#304 の本文の「Free の枠は1日 0.5GB」と画面の表示が違う（OBS 系列のチャットへ伝える。この指示では本文を直さない） |
| (14) Bing Search Performance（3M、〜11-28） | クリック 261・表示 6.8K・CTR 3.85%。ページの上位は `/saikyo/2026/` 1.6K・`/title/joryu-nihon-series/2026.html` 648・`/saikyo/2026.html` 485（301 済み）・`/title/joryu-nihon-series/2022.html` 224・`/saikyo/` 216・`/houou/` 170・`/jpml_pros.html` 164 |
| (14) Bing AI Performance（3M、09-16〜11-28） | 引用 2,048（日ごとの値の合計。画面の表示は 2K）・引用ページ 41。上位 `/saikyo/2026/` 1.3K・`/saikyo/2025/` 205・`/jpml_pros.html` 106・`/saikyo/2025.html` 87（301 済み）・`/saikyo/` 64・`/saikyo/2026.html` 60（301 済み）。grounding query 上位「麻雀最強戦2026」486・「麻雀最強戦 2025 プロ対局」339・「麻雀最強戦2026 結果」272・「最強戦2026」250 |
| (14) Bing Recommendations | High 1（IndexNow の案内）・Moderate 186（短い description 185 ページ・被リンク）・Low 5（alt 無し 5 ページ）。11-12 は Moderate 55（短い description 54）・Low 1。種類は増えていない |

- 気づいたこと（判断はまだ。コメントの「気づいたこと」に書くだけ）: Billing の Billing email が ryoei.net のアドレスのまま（docs/decisions/cloudflare.md の「連絡用のアドレスは ryoei.net 以外にそろえる」の列挙〈ログインメール・Contact の4種・Default contact〉には入っていない）。チャット側が平野さんに聞く

## 手順
1. #304 の state と、MCK-43 のログ（origin/cloudflare の docs/logs/CHAT-1201-MCK-43.md）の `## 報告` を読む。MCK-43 の状態の末尾に ` / 続き: CHAT-1201-MCK-44` を足す。#304 に着手中のコメントを残す
2. #304 に「2026-12 実施」のコメントを1本書く。(1)〜(14) の項目ごとに、MCK-43 のログの `## 経過`「1. 項目」の表と「(5)・(6)・(9)・(13) の結果」（Code の値）と、上の表（チャット側が画面で読んだ値）を引用し、11月の値と並べる。項目の値は略さない。決定の4つと「気づいたこと」も書く。末尾に MCK-43・MCK-44 のログへの permalink と Chat-Ref の行
3. #159 のラベルを「状況: 保留」から「状況: 待ち」に変え、「#641（pro/ の公開）の指示で見直す（2026-12-01 の平野さんの決定、#304 の 2026-12 の回）」とコメントする。#653 に「作る。閾値は1週間の訪問0件（2026-12-01 の平野さんの決定）。実装は別の指示」とコメントする（本文・状態は変えない）。決定節を docs/decisions/operations.md に足す（CLAUDE.md「作業ログ」節）

## 止まる条件
- #304・#159・#653 のどれかが Open でない、または他セッションの着手中コメントがあり、その作業がこの回の記録・ラベルを変えている
- MCK-43 のログが origin/cloudflare に無い、または状態が「判断待ち」でない（状態を書いて止まる）
- ラベル「状況: 待ち」が無い（付けずに報告に書く）
- 取り込みで docs/decisions/operations.md・docs/logs/ の末尾への追記どうしが衝突したら両方を残して解き、解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-MCK-44.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致することを確かめた
- 同じ Chat-Ref のコミット: `git log origin/cloudflare --grep=CHAT-1201-MCK-44` は0件。`XXX` の重複は対象外（MCK 系列の続き）。0章ゲートは実装を含まないため対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- #304・#159・#653 はどれも Open（2026-12-01、GitHub の API）。12-01 以降のコメントは #304 の MCK-43 の着手中・判断待ちの2件だけで、#159・#653 には無い（止まる条件に当たらない）
- ラベル「状況: 待ち」はある
- MCK-43 のログは origin/cloudflare にあり、状態は「判断待ち」（止まる条件に当たらない）
- 作業ブランチ: work/1201-mck-rec はローカル・リモートとも無く、`git checkout -b work/1201-mck-rec origin/cloudflare`（630fb278f）で作った
- コードを変えない指示なので、サブエージェントのレビューは対象外

### 1. MCK-43 の状態と着手中のコメント

- MCK-43 のログの状態を「判断待ち / 続き: CHAT-1201-MCK-44」に直した（`## 報告` の行だけ）
- #304 の着手中のコメント: https://github.com/retroeater/mj/issues/304#issuecomment-7297434495

### 2. 「2026-12 実施」のコメント

- https://github.com/retroeater/mj/issues/304#issuecomment-7297455540
- (1)〜(14) を項目ごとに、MCK-43 の Code の値（`## 経過`「1. 項目」の表と (5)・(6)・(9)・(13) の結果）と、指示文の表（チャット側が画面で読んだ値。コメントに「チャット側が平野さんの Chrome で読んだ値」と明記）を並べ、11月の値を添えた。決定の4つ・気づいたこと（Billing email、デバイス比率のボット、Observability の枠の表記、毎朝の運行の `live / update` の失敗）・ログの permalink（MCK-43 は 7927a5ae2、MCK-44 は 2bcfc2f6e）・Chat-Ref の行を書いた
- (9) Search for Agents のきっかけは「どちらにも当たらない」と書いた（(a) は画面の 2xx の区分に Agent が無いこと、(b) は MCK-43 で Code が公式2ページを語で探した結果）

### 3. #159・#653 と決定の記録

- #159: ラベル「状況: 保留」を外し「状況: 待ち」を付けた（今のラベル: 状況: 待ち・分野: SEO/AIO・対象: 全ページ）。コメント https://github.com/retroeater/mj/issues/159#issuecomment-7297456458
- #653: コメント https://github.com/retroeater/mj/issues/653#issuecomment-7297456721 （本文・状態は変えていない）
- docs/decisions/operations.md に「2026-12-01（CHAT-1201-MCK-44）」を足した（指示文の「決定」節の4つ）
- SEO 系列への伝言（短い description）と OBS 系列への伝言（Observability の枠の表記）、Billing email の問いはチャット側が行う（この指示では何もしていない）

## 報告

- 状態: 完了
- ブランチ: work/1201-mck-rec
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-MCK-44.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-mck-rec
- 確認用URL: なし
- マージ: 済（57f218140。cloudflare へ fast-forward）
- issue: #304（着手中と「2026-12 実施」のコメント。本文・状態・ラベルは変えていない）・#159（ラベルを「状況: 待ち」に、コメント）・#653（コメント）
- 判断が必要なこと: なし
- 未確認の項目: #357 の判断待ち3件（CHAT-1116-LVP-27・CHAT-1117-AIC-53・CHAT-1123-AIC-54）が 12/7 の週次の後に残っているか
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2902387f）: https://github.com/retroeater/mj-logs/tree/main/guide/2902387f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2902387f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2902387f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2902387f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2902387f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2902387f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2902387f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8ee10b05.md

# CHAT-1223-GDI-01

- 着手日時: 2026-12-23
- 対象issue: #492
- ブランチ: work/1223-gdi
- 着手時HEAD: 43ce22eb

## 指示

【Claude作成】Claude Code 向け指示：振り返りの記録に上限を設け、「約束」を1つの一覧にまとめる（ガイド文書の棚卸しの案1・案2）

Chat-Ref: CHAT-1223-GDI-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-gdi を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

docs/decisions/operations.md が振り返りの記録で膨らみ、決定を探して読めなくなっている。これから書く振り返りの量を抑え、散らばった「約束」を1つの一覧で追えるようにする。過去の節の移動は別の指示で行う。

### 決定（2026-12-22、平野さん）

（23:45 JST にチャットで。docs/decisions には未記録なので、この指示で記録する）

- ガイド文書の棚卸しでチャット側が出した改善案20件を、すべて採用する。20件は下の「採用した20件」
- 案1〜4を指示文2本で始める。1本目は案1と案2（この指示）、2本目は案3と案4（CHAT-1223-GDI-02）。1本目は規則の変更なので、差分を見てからマージする

採用した20件（docs/decisions/operations.md に、番号と1行ずつで写す）:

1. 振り返りの記録に上限を設ける
2. 「約束」を1つの一覧にまとめ、件数の上限と外す条件を決める
3. 文書の参照切れを検出するテストを足す（#565）
4. 古い記述をまとめて直す（skills.md の rule の表・cloud-sessions.md の写す対象・handover.md の #550 の行）
5. 会話の始めに読む文書の指定を1か所にする
6. プロジェクトの申送りを系列ごとに最新1件にする（チャット側の作業。消す前に未了の項目を確かめる）
7. メモリーの空の控えを消す（チャット側の作業）
8. operations.md から過去の振り返りを別ファイルへ移す
9. chat-routines.md「指示の種類ごとの確かめ」を場面別に分ける
10. chat-side-operations.md のマージ可否の例外を判定表にする（規則は変えない）
11. マージ前の確認（再 fetch・祖先・送る範囲）をスクリプトにする
12. 上限の無い文書の増え方を月次で報告する
13. 朝の報告の skill を分割する（チャット側の作業）
14. 分野ごとに「今有効な決定」の一覧を先頭に置く（鳳凰戦とプロから試す）
15. github-actions.md の一覧の表から変更履歴を外す
16. cloud-sessions.md の許可ドメインを表にする
17. 文書に埋め込んだスクリプトを scripts/ へ移す（perf-baseline.md・wk390.py）
18. 退役した new-site-design.md への参照を片付ける
19. 完了済みの記録を archive へ寄せる
20. 用語集の「使わない語」を github-actions.md と scheduler-worker.md だけ一括で直す（docs/notes/glossary.md の「一括では置き換えない」を、この2文書に限って置き換える）

### 前提（チャット側。平野さんの決定ではない）

- 実物で確かめた事実（cloudflare 183fb842、2026-12-23）:
  - docs/decisions/operations.md は 809,502 バイト。日付の見出しの節は 572、うち「振り返り」「申送り」「約束」のどれかの語を含む節が 179（計 522,277 バイト）。12月の節だけで 459,181 バイト（概算。語で拾ったので、振り返りでない節も混ざる）
  - docs/decisions/README.md の冒頭は「ここには**決まったことだけ**を書く」
  - docs/notes/chat-routines.md「振り返り」の観点に「約束は `docs/decisions/operations.md` の直近の振り返り・申送りの節で確かめる」とある
  - 約束の記号は (a) から (cp) まで進み、「外す」と書かれたものもある（例: (p)・(u)・(ag)・(aa)・(ap)）
  - 「記録は残すが新しい約束は足さない」とした系列がある（LVP の CHAT-1206-LVP-81 の決定など）。この決定は変えない
  - #492 は open
- 量と条件の数字は、チャット側の案。平野さんは「上限を設ける」「外す条件を決める」ことを採用しただけで、数字はまだ見ていない。実物に合わなければ変えてよい（変えた理由を報告に書く）:
  - 振り返りの記録は1回 2,000 バイトまで。書くのは「往復が増えた原因と本数」「約束の結果」だけ。指示ごとの細かい経過はログに書く（消えたログは git の履歴で読める）。平野さんの決定はこの上限に入れず、今までどおり書く
  - 約束の一覧は、全系列の合計で20件まで。いっぱいのときは、1件外してから足す
  - 外す条件: (ア) 2回続けて守れた (イ) 2回続けて守れなかった → テスト・hook・着手前の確認に落とすか、やめる (ウ) 30日間、当たる場面が無かった (エ) 同じ趣旨がガイド文の規則にある
- 約束の一覧の置き場所の案: docs/notes/chat-promises.md（新しい文書）。列は「約束／足した日と系列／直近の結果（守れた・守れなかった・当たらず と日付）」。記号は使わず、題で呼ぶ
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 約束が増え続け、守れたかを追えない | 計算的センサー: 一覧の行数が20件を超えたら落ちるテスト（`scripts/tests/`） ＋ ガイド文: chat-routines.md「振り返り」の約束の行を、一覧を見て更新する形に置き換える | 件数は機械で数えられる。どれを外すかは人とチャット側が決めるので、条件だけを文に書く |
| 振り返りの記録が決定のファイルを膨らませる | ガイド文: chat-routines.md「申送り」の観点の既存の「規則と理由の一句だけか」の行を、量の上限を含む形に置き換える ＋ docs/decisions/README.md の書き方に1行 | 決定と記録が1つの節に混ざって書かれ、記録の分だけを機械で切り出せない。過去の節を別ファイルへ移した後（案8）に、テストにできるか改めて見る |

## 手順

1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、この指示と決定が食い違うものがあれば止まって報告する。#492 は同じ論点の親なので、止まる理由にしない（着手中のコメントを書く）。
2. docs/decisions/operations.md の約束を全部拾い、記号・中身・足した節・その後の結果（守れた・守れなかった・外した）の表をログの `## 経過` に全件で書く。上の外す条件に当てはめ、一覧に残す候補を20件以内で選ぶ。operations.md の過去の節は変えない（当時の記録）。
3. 約束の一覧の文書とテストを作り、docs/notes/chat-routines.md「振り返り」「申送り」と docs/decisions/README.md を上の表のとおり直す。既存の行を置き換え、同じ趣旨の行を2か所に残さない。docs/handover.md 6章の表に新しい文書の行を足す（「最終更新」の欄は変えない。CHAT-1223-GDI-02 が直すため）。採用した20件は docs/decisions/operations.md に記録する。
4. 残した約束の一覧の全文、外した約束の件数と理由ごとの内訳、直した行の前後の全文をログの `## 経過` に書く。テストは、20件を超える作り物で落ちることを確かめる。#492 に結果をコメントし、判断待ちで止まる。

## 止まる条件

- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止まらず、置き換えて報告に書く）
- 差分が次の範囲を出る: docs/notes/（新しい一覧の文書・chat-routines.md）、docs/handover.md（6章の表の1行）、docs/decisions/、scripts/tests/、docs/logs/。範囲の外（スクリプト・hook・ワークフロー・CLAUDE.md・chat-side-operations.md・docs/instruction-template.md・docs/logs/_template.md）の食い違いは、直さずに報告か issue に書く
- docs/handover.md が警告域（`check-assets.yml` の値）に入る
- 未マージの work/ ブランチが docs/notes/chat-routines.md「振り返り」「申送り」か docs/decisions/README.md「書き方」の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- 「判断が必要なこと」に、(1) 量と条件の数字（2,000バイト・20件・外す条件）をこのまま使ってよいか (2) マージしてよいか、を分けて書く
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 43ce22eb）: https://github.com/retroeater/mj-logs/tree/main/guide/43ce22eb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/43ce22eb.md

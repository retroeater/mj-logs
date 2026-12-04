# CHAT-1204-PRP-61

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: aaf2a0ddc（origin/cloudflare は 15件先）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の個別ページのカレンダー・VS・☆のアイコンを、名前の右から X・YouTube の行の右端へ移す（プレビューで止まる） Chat-Ref: CHAT-1204-PRP-61 マージ: 判断待ちで止まる 貼る時機: いつでも（CHAT-1204-PRP-60 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、作業ブランチ work/1204-prp への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を続けて使う（CHAT-1204-PRP-60 の続き。リモートにあり未マージのはず）。リモートに無い、またはマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら止まる。origin/cloudflare が先に進んでいれば取り込んでから始める。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1204-PRP-60 で名前の面の右上にカレンダー・VS・☆を並べた結果、名前の右を 120px 空けたため、5字以上の名前が途中で折り返す（例「二階堂亜 / 樹」）。名前をどの長さでも1行に収める。pro/ は未公開のまま。
決定（2026-12-04、平野さん）

* カレンダー・VS・☆の3つのアイコンは、名前の右上ではなく、X・YouTube などの SNS のアイコンの行の右端に置く。名前の行には何も置かず、名前の右の余白（120px）は外す（2026-12-03 の「名前の面の右上〈☆の隣〉」を置き換え）
* SNS のアイコンの無い選手も、同じ行の右端に3つを置く（行は3つのアイコンだけになる）

前提（チャット側。平野さんの決定ではない）

* 並びはカレンダー・VS・☆（PRP-60 の仮置きのまま）。押せる大きさは 44px 以上。SNS のアイコンと3つのアイコンの間は、左右に分かれて見える形（左詰めと右詰め）
* 名前の文字の大きさは変えない。7字の名前でも 390px で1行に収まるかを確かめ、収まらない選手がいれば数と最長の字数をログに書く（名前を小さくはしない。報告だけ）
* 決定の記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-61）の節を足し、置き換えの印を付ける。`docs/notes/pro-pages.md` も直す。前のログ `docs/logs/CHAT-1204-PRP-60.md` の `## 報告` の状態の末尾に `/ 続き: CHAT-1204-PRP-61` を足す

手順

1. 個別ページの名前の面で、3つのアイコンを SNS のアイコンの行の右端へ移し、名前の右の余白を外す。SNS のアイコンの無い選手の行も作る。テストを直す・足す
2. 確かめ: テストを全部回す。作業ブランチの ref で pro/ を作り直し、pro/ 以外の生成物が変わらないことを確かめる。プレビューを headless Chrome で、390px と PC の幅・明るい配色と暗い配色で、個別ページ（名前が5字以上の選手・3字の選手・SNS のアイコンの無い選手）をスクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-61/` に置く（選手の名前と属性を結び付けた一覧はログに書かない）

止まる条件

* 既存のテストが落ちる（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）
* pro/ 以外の公開中のページの生成物に差が出た
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（cloudflare へは入れない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-61.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。同じ Chat-Ref のコミットなし。origin/work/1204-prp（aaf2a0ddc）は未マージ。#641 は open で、着手中のコメントを書いた
- 取り込み: origin/cloudflare が15件進んでいた（TRP の title/ の直しとログ）。merge で衝突なし（6ad68f387。style.css は自動で合わさった）
- 実装（4601bd969）: 名前の面のアイコン3つ（`face_actions()`）を名前の右上から外し、`.mj-pro-who` の中の新しい行 `.mj-pro-tools` に、SNS のアイコン（`.mj-pro-icons`、左詰め）の後ろに置いた（`margin-left: auto` で右詰め）。SNS の無い選手も3つだけの行を出す。名前の右の 120px の空き（`.mj-pro-name::before`）、`.mj-pro-face` の `position: relative`、`.mj-pro-actions` の絶対配置は消した。SNS が3つの選手（37名）でも 390px で1行に入るよう、行の中では SNS のアイコンの間を空けない（4px → 0）。360px では右の3つが次の行の右端へ回る（`flex-wrap`）。テスト `test_icons_at_end_of_sns_row`（SNS あり・なしの両方で、3つが名前の後ろの行の SNS の後ろにあること）を足し、修正前（6ad68f387）のコードでは落ちることを確かめた（`git worktree` で HEAD を出して新しいテストだけ写して実行: errors=1）。`docs/notes/pro-pages.md` を直した
- テスト（4601bd969）: Python 2,600 件 OK。Node は ask 243・pros-redirect 8・scheduler 47 すべて pass（AI 検索の player・redo などの落ちは無し）
- 作り直し: 作業ブランチの ref で `regenerate-page.yml`（`target_page: pro_pages`、run 47268598047。起動前に実行中・待ちの run は「公開対象の検査」1件だけで、シートを読み書きするものなし）→ success。生成のコミット 3c3863d40 は 1,102 ファイル: pro/ の `index.html` 1,098（個別ページすべて）と、`sitemap-live.xml`・`sitemap-pages.xml`・`sitemap-title.xml`・`sitemap-wayhome.xml`。サイトマップの差は `<lastmod>` の行 405件だけで（ほかの行の差 0）、すべて 2026-12-03 になった。ページの生成物（HTML・JSON）の差は pro/ の外に無い。この 405件は PRP-59 の生成（fa882bacb）で cloudflare に入った値と同じで、その後の cloudflare の title/ の生成（b7aee6b57）で前の日付（2026-10-29 など）に戻っていた。`update_sitemap_lastmod.py --from-git` が git の履歴の形（merge のたどり方）から各ページの最終コミットを導くため、ブランチによって値が揺れていると見ている。止まる条件の「pro/ 以外の公開中のページの生成物に差」は HTML の中身の差と読み、止めなかった（判断が必要なことに書いた）
- 自己レビュー（新しい文脈のサブエージェント。1回目は 4601bd969、2回目は 872098ada）:

  | 指摘 | 扱い |
  |---|---|
  | `.mj-pro-icons` の gap・margin の変更は、鳳凰戦・女流桜花・WRC・WRC-R・最強戦の個人成績の名前の面（`assets/league.js`・`assets/saikyo.js` の `snsIcons()`）と共有のクラスにも効き、公開中のページのアイコンがずれる | 直した（872098ada。`.mj-pro-icons` は元の値に戻し、`.mj-pro-tools .mj-pro-icons` でだけ上書き） |
  | 任意: 「名前の面の右上」と書いたままのコメント（generate_pro_pages.py・pro.js・style.css・テスト2本） | 直した（872098ada） |
  | 任意: コミットの時点で pro/ を作り直していない | 意図どおり（作業ブランチの ref で作り直した〈3c3863d40〉） |
  | 2回目: 要修正・任意なし（元の値が 6ad68f387 と同じ、上書きの詳細度 0,2,0 で足りる、コメントの直しで動きは変わらない） | — |
- プレビュー（872098ada の Workers Builds: mj、success。Playwright・UA に mj-internal）:
  - 名前が5字（SNS 2つ・予定あり）・3字（SNS 1つ）・SNS の無い選手を1人ずつ、390px と PC・明るい／暗い配色で 12枚撮り、`docs/logs/CHAT-1204-PRP-61/`（`player-five-`・`player-three-`・`player-nosns-` × `390`/`pc` × `light`/`dark`）に置いた
  - 3人とも名前は1行。アイコン3つはどれも 44×44 で、SNS の行の右端（390px で x=238〜370）。SNS のある選手は SNS が左詰め（右端 x=149・193）で、間が空いて左右に分かれる。SNS の無い選手は3つだけの行。横のはみ出しなし（scrollWidth 390）
  - SNS が3つの選手 37名: 390px では全員、右の3つが SNS と同じ行。360px では全員、次の行の右端へ回る（SNS 3つと右の3つが接して見える 390px の見え方は、ローカルのテストの部品で確かめた）
  - 名前の長さ（390px、6字以上の 13名を全員開いた）: 6字 10名・7字 1名・8字 1名は1行。11字の1名だけ2行に折り返す（収まらない選手は1名、最長は11字）。360px では 8字の1名も2行になる。5字以下は 5字の選手で1行を確かめた
- 鳳凰戦の個人成績（`houou/players/?name=`、SNS のある選手1人）の名前の面の `.mj-pro-icons` の計算値は、プレビュー（872098ada）と本番で同じ（margin-left -11px・margin-top 2px・gap 4px）
- docs/decisions/pros.md に「2026-12-04（CHAT-1204-PRP-61）」の節（置き換えの印つき）を足し、`docs/logs/CHAT-1204-PRP-60.md` の状態に「 / 続き: CHAT-1204-PRP-61」を足した

## 報告

- 状態: 判断待ち / 続き: CHAT-1204-PRP-62
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-61.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: プレビューあり（URL は最終報告。pro/ の個別ページ）
- マージ: 未（指示の「マージ: 判断待ちで止まる」のとおり。PRP-60 の分も未マージ）
- issue: #641
- 判断が必要なこと:
  - 名前の長さ: 390px で1行に収まらない選手は1名（最長の11字）。7字・8字は1行に収まる（360px では 8字の1名も2行）。指示のとおり名前は小さくしていない
  - SNS が3つの選手（37名）は、390px で SNS と右の3つが間を空けずに並び、左右の区切りが見えにくい（SNS の間を 4px から 0 にして1行に収めた。間を空けると 390px でも右の3つが次の行へ回る）。この見え方でよいか、区切りを付けるか（iPhone で見てほしい）
  - 作業ブランチの生成で、サイトマップ4つの `<lastmod>` 405件が 2026-12-03 になった（ページの中身の差は無し）。PRP-59 で cloudflare に入った値と同じだが、その後の cloudflare の title/ の生成で前の日付に戻っており、`--from-git` の導き方がブランチの履歴の形で揺れているように見える。マージのときの作り直しで値が決まるので止めなかったが、揺れを直すかは別の issue で判断がいる
  - PRP-60 の判断待ちの項目（シートの文言と動き・「Google カレンダーに追加」の行・仮置き）は残ったまま
  - 指示文の雛形の行の欠け: なし
- 未確認の項目:
  - iPhone の実機での見え方（Chromium だけで確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj da73cb4c）: https://github.com/retroeater/mj-logs/tree/main/guide/da73cb4c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/da73cb4c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/da73cb4c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/da73cb4c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/da73cb4c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/da73cb4c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/da73cb4c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md

# CHAT-1209-SRV-04

- 着手日時: 2026-12-09
- 対象issue: なし（関係: #296・#21・#656）
- ブランチ: work/1209-srv
- 着手時HEAD: 074d1c6762

## 指示

【Claude作成】Claude Code 向け指示：ガイド文書から「新サイトを別に作る」前提の方針（作り込みすぎない・新サイト送り）を外し、実態に書き直す（方針の節だけ）
Chat-Ref: CHAT-1209-SRV-04
マージ: 判断待ちで止まる
作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

2026-12-09 に平野さんが「現行の Python 生成を続け、現行サイトを新サイトにする」と決め、「現行サイトに作り込みすぎない」の前提と「新サイト送り」の手続きを外した。ガイド文書にはまだ古い方針が残っていて、別のセッションの判断を誤らせうる。影響の大きい方針の節だけを先に直す。design.md の書き直し（トーン・動き・押した手応え・コントラストの表）と、#296 の本文・sub-issue の振り直しは、この指示では行わない（別の指示）。

### 決定（2026-12-09、平野さん）

記録済み（docs/decisions/site-review.md の CHAT-1209-SRV-01・CHAT-1209-SRV-02 の節）。この指示が文書に反映するのは次のもの。

- 現行の Python 生成を続け、現行サイトを新サイトにする。#21 は閉じた（SRV-01 の決定1）
- 「現行サイトに作り込みすぎない」の前提を外す（SRV-02 の D1）
- docs/new-site-design.md は退役させる（冒頭に注記を置き、参照を外し、有効な決まりだけをほかの文書へ移す）（D2）
- 「新サイト送り」の手続きを廃止する（CLAUDE.md の節を消し、#296 は書き直すか閉じ、sub-issue を1件ずつ振り直す）（D3）
- CLAUDE.md「構成」を実態に書き直す（D10。`llms.txt` を生成に替えるのは別の指示で、この指示では `llms.txt` を変えない）
- 新しいページを未公開で入れる規則は残し、「公開の期日か条件をカレンダー『ryoei.pro』に必ず入れる」を足す（D11）
- docs/decisions/features.md の「現行サイトで作るのは、小さく作れるものに限る」は取り消し、条件の3つは残す（新しいデータの入力が要る機能は、作る前に平野さんに伺う）（D16）
- この指示は2本に分けたうちの1本目で、方針の節だけを先に直す。マージは差分の要点を平野さんが見てから（2026-12-09）

### 知見 → 選んだ層 → 理由

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 現行サイトを新サイトにする。「作り込みすぎない」は外れた | docs/handover.md「4. 押さえておくべき方針」の節を書き換える | サイト全体の方針は handover の4章が正。CLAUDE.md には方針の本文を置いていない |
| 「新サイト送り」の手続きは廃止 | CLAUDE.md「新サイト送りの issue（親 #296）」の節を消す。handover.md「タスク管理」の #296 の行を直す | 規則を消す変更。置き換える新しい規則は無い（機能を作るかは issue ごとに決める） |
| 新しいデータの入力が要る機能は、作る前に平野さんに伺う | docs/handover.md 4章（書き換える節の中に1〜2行） | 機能を作るかの判断の前提で、方針の層。場面限定の手順ではない |
| 未公開のページには、公開の期日か条件をカレンダーに必ず入れる（平野さんが保留と決めて決定に記録したページは除く） | docs/new-page-checklist.md「段1」のチェック項目に1行 | 新しいページを作る場面に限る手順。CLAUDE.md は今も checklist を参照しているので、CLAUDE.md には足さない |
| docs/new-site-design.md は現行の方針ではない | 文書の冒頭の注記と、handover.md「6. 関連文書」の行 | 読む人が最初に見る場所。本文は経緯として残す |

### 前提（チャット側。平野さんの決定ではない）

- 直す箇所（cloudflare ce6aa662de で確かめた。実物と食い違えば止まる）:
  - CLAUDE.md「新サイト送りの issue（親 #296）」の節（3行）
  - docs/handover.md「タスク管理」の「新サイト全体の親 issue は #296…新サイト送りの手順は CLAUDE.md…」の行
  - docs/handover.md「現行サイトに作り込みすぎない」の節の全体（「新サイトを別途新規構築する方針」「現行サイトはいずれ役目を終える」「Astroへの移行（#20/#21）は新サイト構築時に判断」「Astro での最初の対象は #21 の判断で決める」「ボトルネックは #21」）
  - docs/handover.md「5. 次にやること」の表の「現行サイトで小さく作れるもの」の行
  - docs/handover.md「6. 関連文書」の `docs/new-site-design.md` の行（「中断中で再開手順まである」）と、`docs/astro-migration-study.md` の行があればその行（要確認）
  - docs/new-site-design.md の冒頭（「現在の状況: 検討を一旦中断している」「その先に新規構築があることを踏まえて判断すること」）
- handover.md の書き換える節の案（実物に合わせて変えてよい。日付は「最終更新」のほかには書かない）: 節の名前は「現行サイトを育てて新サイトにする」の趣旨。中身は、(1) Python の生成を続ける (2) 機能を作るかは issue ごとに、寄与と手間で決める (3) 新しいデータの入力が要る機能は作る前に平野さんに伺う (4) 外部ドメインと依存を増やさない規則は CLAUDE.md が正、の4点。今の節にある個別の判断（構造化データ・選手個別ページ・共有ボタン）は、今も有効なものだけ残す
- 「r/ の公開は無期保留」（2026-12-09、docs/decisions/ryoei.md の CHAT-1209-RYO-17 の節。要確認）に合わせ、handover.md の「`r/` は未公開のまま（#656）」は「保留」と分かる書き方にする
- 2026-12-09 にチャット側が確かめた範囲では、books/ の廃止はマージ済み（`books/` が無い）。未マージで差のある work/ は work/1209-prp-thumb で、CLAUDE.md・docs/handover.md・docs/new-site-design.md・docs/astro-migration-study.md・docs/new-page-checklist.md は変えていない（その後に増えた分は手順で確かめる）
- ガイド4文書を直すときの規則（「最終更新」・上限・Chat-Ref を書かない）は `.claude/rules/guide-docs.md`

## 手順

1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。`git branch -r --no-merged origin/cloudflare` で未マージの work/ を確かめる。
2. 「新サイト送り」「新サイト（#296）」「作り込みすぎない」「new-site-design.md」「現行サイト」（新サイトと対にした使い方）を、CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/new-page-checklist.md・docs/logs/_template.md・`.claude/rules/` で洗い出し、ファイル・節・行の趣旨の一覧をログに書く。CLAUDE.md「構成」の各行を実物（リポジトリの今の構成）と照らし、食い違う行の一覧もログに書く。
3. 「知見 → 選んだ層 → 理由」と「前提」のとおり直す。
   - CLAUDE.md・docs/handover.md・docs/new-page-checklist.md・docs/new-site-design.md（冒頭の注記だけ。本文は変えない）・docs/astro-migration-study.md（冒頭の注記だけ）を直す。CLAUDE.md「構成」は、手順2で食い違った行だけを実態に合わせる
   - docs/notes/ の中の記述は、古い方針を規則として書いている行（「新サイト送りにする」「現行サイトには作らない」の類）だけを直す。経緯・記録として書いてある行（「〜は新サイト送りを取り消した」など）は変えず、一覧に「変えない」と理由を書く
   - docs/new-site-design.md から「今も有効と見える決まり」を移す作業はしない。候補の一覧（節の見出しと1行の趣旨）を報告の「判断が必要なこと」に書く
   - #296 の本文・sub-issue・ラベルは変えない。open の sub-issue の一覧（番号・題・今の状態）を、振り直しの判断の材料として `## 経過` に表で書く

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない
- 同じ論点の open issue がある、他セッションの着手中コメントがある
- 「前提」の直す箇所が実物と食い違う（節が無い、既に書き換わっている、など）
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- 範囲の外（スクリプト・hook・ワークフロー・テスト・公開対象のファイル・issue）の食い違いは直さずに報告に書く。範囲の内（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/new-page-checklist.md・docs/new-site-design.md・docs/astro-migration-study.md・docs/logs/_template.md・`.claude/rules/`・docs/decisions/・docs/logs/）だけを変える
- ガイド4文書の上限・警告域（`check-assets.yml`）を超える。超えそうなら足さずに止まる（上限は上げない）
- `python3 -m unittest discover -s scripts/tests` が通らない（docs/handover.md の表を確かめるテストがある）
- 未マージの work/ ブランチが、変えるファイルの同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる節だけ外して進め、外したものと理由を報告に書く。CLAUDE.md・docs/handover.md の直す節が重なるときは止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。チャット側が差分の要点を平野さんに示せるよう、直した節ごとに「直す前の趣旨 → 直した後の文面（全文）」を `## 経過` に書く
- マージは冒頭の「マージ:」の行のとおり（マージしない。ログと決定だけは CLAUDE.md「作業ログ」節の手順で入れてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 手順0: 「指示」欄の末尾は指示文の最後の行と一致した
- 同じ Chat-Ref のコミット: 0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- ガイド文書に規則を足す指示で、「知見 → 選んだ層 → 理由」の表がある（#492 の止まる条件に当たらない）
- 作業ブランチ: work/1209-srv はマージ済みで、ローカルも origin/cloudflare の祖先だったので `git merge --ff-only origin/cloudflare`（着手時 HEAD 074d1c6762）
- 続きの指示の本数: SRV-04 は前の指示の判断待ちへの続きではなく、決定（SRV-01・02）を文書に反映する別の指示（数えていない）

### 手順1（issue と未マージのブランチ）

- REST の search/issues（「新サイト送り」「作り込み」「new-site-design」「ガイド文書 新サイト」、クローズ済みを含む）: ガイド文書から新サイトの前提を外す同じ論点の issue は無い。出たのは #296（親）とその子、#565（文書参照のテスト）・#718（セレクタ名のテスト）など別の論点
- 着手中のコメント: issue を対象にしない指示なので、issue には書いていない
- 未マージの work/（10本）で範囲の内のファイルを変えるもの:
  - work/1205-top: docs/handover.md（「最終更新」・2章「ページ構成」・4章のトップの段落・6章の top-page.md の行）、docs/new-site-design.md（「着手順序」と「11. 再開の手引き」）ほか docs/notes/ の数本。**このブランチは CHAT-1209-TOP-53 で「cloudflare を取り込んで衝突を解くのではなく、今の cloudflare から新しいブランチで作り直す」と決まり、TOP-53・54 で作り直して cloudflare に入った（手本として残ったもの）。** cloudflare の handover.md 4章には同じ段落の新しい版（「2026-12-09 に公開した」）が既にあり、new-site-design.md の「着手順序」も cloudflare で書き換え済み。中身は取り込み済みで、未マージの作業としての重なりではないと判断して止まらなかった（このブランチはもとから cloudflare と handover.md などで衝突する）
  - work/1103-ryo5・1209-rsc（docs/notes/github-actions.md）、1204-prp-nenpyo・1209-lvp・1209-prp-bug・1209-prp-thumb（docs/notes/pro-pages.md・static-generation.md・cloudflare.md）、ほか docs/decisions/ の分野のファイル: この指示で変えるファイル（CLAUDE.md・docs/handover.md・docs/new-page-checklist.md・docs/new-site-design.md・docs/astro-migration-study.md・docs/notes/design.md・docs/decisions/site-review.md）とは別。外した節: なし

### 手順2（洗い出し）

対象: CLAUDE.md・docs/handover.md・docs/notes/（handover-archive-2026.md は経緯の保管なので除く）・docs/instruction-template.md・docs/new-page-checklist.md・docs/logs/_template.md・`.claude/rules/`。語: 「新サイト送り」「新サイト（#296）」「作り込み」「new-site-design」「現行サイト」「Astro」「astro-migration」。

| ファイル | 節 | 行の趣旨 | 扱い |
|---|---|---|---|
| CLAUDE.md | 新サイト送りの issue（親 #296） | 新サイト送りにする・取り消す前に #296 を読む | 節ごと消した |
| docs/handover.md | タスク管理 | 新サイト全体の親は #296、新サイト送りの手順は CLAUDE.md | 直した |
| docs/handover.md | 現行サイトに作り込みすぎない | 新サイトを別途新規構築、いずれ役目を終える、Astro は新サイト構築時に判断、ボトルネックは #21 など | 節を書き換えた |
| docs/handover.md | 5. 次にやること | 表の「現行サイトで小さく作れるもの」 | 直した |
| docs/handover.md | 6. 関連文書 | new-site-design.md「中断中で再開手順まである」、astro-migration-study.md「新サイトのスタック（#21）の判断」 | 1行にまとめて「退役」にした |
| docs/handover.md | 6. 関連文書 | site-findings.md「現行サイトの実測値」 | 変えない（実測の記録の説明で、新サイトと対にした方針ではない） |
| docs/notes/design.md | 1. トーンと方針 | 「作り込み: 現行サイトに作り込みすぎない（新サイト #296 で作り直す）」 | 直した（古い方針を規則として書いた行で、参照先の節の名前も変わるため） |
| docs/notes/design.md | 冒頭・1. トーンと方針・濃色固定の例外・2. 色 | 出典としての `docs/new-site-design.md` §2・§12（トーン・theme-color・濃色・トークン命名）、「現行サイトの見た目」 | 変えない（design.md の書き直しは別の指示。トーン・theme-color の行は D4・D9 で書き換える対象） |
| docs/notes/cloudflare.md | ビルド時間の見積もり | 配信のファイル数「新サイト（#296）で増える見込み」 | 変えない（見積もりの記録で、規則ではない） |
| docs/notes/mj-lead.md | 表・SVGの幅に揃える | 「新サイト（#296）。CSSを引き継ぐなら同じ罠がある（#219 は新サイト送りを取り消し…）」 | 変えない（同じ罠が出る場所の注記と経緯） |
| docs/notes/pro-pages.md | 比較ページ | 「新サイト送りを取り消した」 | 変えない（経緯） |
| docs/notes/saikyo-page-design.md | 冒頭・4. 年度ページの表示 | 「現行サイトに実装する。新サイト（#296）送りにはしない」、canonical の「現行サイトは…」 | 変えない（当時の決定の記録で、今の方針とも食い違わない） |
| docs/notes/video-wayhome.md | video_wayhome の全面リデザイン・#162 | 新サイトのパイロット、「作り込みすぎない」を今回だけ踏み越えた、「新サイト（Astro等を想定）」 | 変えない（2026-09-12 の経緯の記録） |
| docs/instruction-template.md・docs/new-page-checklist.md・docs/logs/_template.md・`.claude/rules/` | — | 当たりなし | — |

範囲の外で見つけたもの（直していない）: docs/review-followup-instructions.md 211 行目に「『現行サイトに作り込みすぎない』方針との整合を再確認したい」という引用（過去の指示文の写しと読める）。

CLAUDE.md「構成」と実物の照合:

| 行 | 実物 | 扱い |
|---|---|---|
| 静的HTML。ビルド工程なし | 配信時のビルドは無い（生成はコミットしたファイル） | 変えない |
| `llms.txt` は手書き（#161） | 今も手書き（生成に替えるのは別の指示、D10） | 変えない |
| Workers の静的アセット、`assets.directory` は `./` | `wrangler.jsonc` の `"directory": "./"` | 変えない |
| 本番反映は Workers Builds | 変わらない | 変えない |
| Bootstrap 5.3.8 をローカル配信 | `assets/vendor/bootstrap`（v5.3.8）。HTML 3,802 のうち 3,791 が bootstrap の CSS を読む | 変えない（外すのは別の段、決定3） |
| ページ本体とロジック（同名の `.js`）を分け、ページ末尾で navbar.js | 同名の `.js` は手書きの5本（`resource_dictionary.js`・`video_wayhome.js` など）だけ。生成のページは `assets/<名前>.js`（`assets/pro.js`・`assets/log.js` など12本）。navbar.js は 3,791 ページが読む（新しい形の帯の動きは navbar.js が読む `assets/nav.js`） | **食い違い。直した** |
| 手書きHTMLの前に static-generation.md | 変わらない | 変えない |
| skill・hook は skills.md | 変わらない | 変えない |

### 手順3（直した節ごとの「直す前の趣旨 → 直した後の文面」）

**CLAUDE.md「構成」の5行目**（ページ本体とロジック）

- 直す前: ページ本体（例: `resource_dictionary.html`）とロジック（同名の `.js`）は分ける
- 直した後:

> - ページ本体（HTML）とロジック（JS）は分ける（手書きのページは同名の `.js`〈例: `resource_dictionary.js`〉、生成のページは `assets/<名前>.js`）。ページ末尾で navbar.js を読み込んで共通ナビを描画する

**CLAUDE.md「新サイト送りの issue（親 #296）」**

- 直す前: issue を新サイト送りにする・取り消す前に #296 の本文を読む。コメント「親: #296」と sub-issue の登録は片方だけにしない
- 直した後: 節ごと削除（置き換える規則なし）

**docs/handover.md「最終更新」**（3行のうち最も古い1行を外した）

> - **4章の「現行サイトに作り込みすぎない」を「現行サイトを育てて新サイトにする」に書き換え、「新サイト送り」の手続きを外した（3章・5章・6章も）**
> - **サイトのトップを新トップ（生成物の `index.html`）に切り替えた（#101）。ページ構成・新サイトの第一弾の行を直した**
> - **2章・4章・6章の books/ の記述を廃止（2026-12-09）に合わせた**

**docs/handover.md「タスク管理」の #296 の行**

- 直す前: 新サイト全体の親 issue は #296（sub-issue の一覧も #296）。#101 はトップページの作り直しに限る。新サイト送りの手順は CLAUDE.md
- 直した後:

> - **「新サイト送り」（#296 の子にして保留する手続き）はやめた。** 新しい issue を #296 の子にしない。#296 の本文と今の子は1件ずつ振り直す（4章）

**docs/handover.md 4章「現行サイトに作り込みすぎない」→「現行サイトを育てて新サイトにする」**

- 直す前: 新サイトを別途新規構築する方針（new-site-design.md）。現行サイトはいずれ役目を終えるので大きな投資は避ける。個別の判断（構造化データ・選手個別ページ #219・共有ボタン・Astro は新サイト構築時に判断）。トップは公開済み、r/ は未公開、Astro での最初の対象は #21 で決める。ボトルネックは #21
- 直した後:

> ### 現行サイトを育てて新サイトにする
>
> 別のスタックで新サイトを作り直す方針はやめ、現行サイトを作り直しながら新サイトにする（Astro への移行の #21 は閉じた。`docs/new-site-design.md` は退役）。
>
> - ページは今の Python の生成（`scripts/generate_<ページ名>.py`・`scripts/lib/`）で作り続ける
> - 機能を作るかは issue ごとに、サイトへの寄与と手間で決める。既にあるデータだけで作れること、外部ドメインと Google Charts を増やさないことが条件
> - **新しいデータの入力が要る機能は、作る前に平野さんに伺う**
> - 外部ドメイン・依存を増やさない規則は CLAUDE.md（「判断・作業の原則」「コード規約」）が正
> - 構造化データ（#13）: パンくずと同じ並びの `BreadcrumbList`（`lib/page.py` の `PageMeta.breadcrumb`）とトップの `WebSite`、pro/ の個別ページの選手の `Person`。トップに `ItemList` は足さない
> - 共有ボタン: pro/ の個別ページには置かず、title/・wayhome/・saikyo/・live/ からも外し、共通の部品（#409）も消した（#82・#530）
>
> **サイトのトップ `index.html` は現行サイトの生成で作り直して公開した（#101）。** 平野良栄の紹介の移り先 `r/` は公開を無期保留にしている（#656）。

- 個別の判断のうち、選手個別ページ（#219、新サイト送りを取り消して pro/ で公開）は経緯なので外した。構造化データ・共有ボタンは今も有効なので残した。トップの公開の日付は「最終更新」のほかに日付を書かない規則に合わせて外した。r/ は docs/decisions/ryoei.md の CHAT-1209-RYO-17（無期保留）に合わせた

**docs/handover.md 5章の表の行**

- 直す前: | — | 現行サイトで小さく作れるもの | 次は #388・#389…
- 直した後: | — | データがそろえば作れる機能 | 次は #388・#389（上の「待ち」）。#365 の入力の分担は `docs/decisions/operations.md` |

**docs/handover.md 6章の2行**

- 直す前: new-site-design.md「新サイト（#296）の設計。中断中で再開手順まである」、astro-migration-study.md「新サイトのスタック（#21）の判断」
- 直した後（1行にまとめた）:

> | `docs/new-site-design.md`・`docs/astro-migration-study.md` | 退役（別のスタックで作り直す前提の設計・調査）。経緯としてだけ読む。今も有効な決まりはほかの文書へ移す |

- 行を消さずに「退役」と書いて残した（知見の表で、退役を伝える層にこの行を選んでいるため。消すと D2 の「参照を外す」に近いが、移す作業が済むまで見つけられる方がよいと判断した）

**docs/new-page-checklist.md「段1」**（「公開の issue を起票する」の前に1行）

> - [ ] 公開の期日か条件を、カレンダー「ryoei.pro」に入れる（作るのはチャット側。平野さんが公開を保留と決めて docs/decisions に記録したページは除く）

**docs/new-site-design.md 冒頭**（「現在の状況: 検討を一旦中断している…」と「ただし…その先に新規構築があることを踏まえて判断すること」を置き換え。本文は変えていない）

> > **退役した文書（2026-12-09）。** 別に新規構築する方針はやめ、現行の Python 生成を続けて現行サイトを新サイトにすることになった
> > （Astro への移行の #21 は閉じた。決定は `docs/decisions/site-review.md`、今の方針は `docs/handover.md`「現行サイトを育てて新サイトにする」）。
> > 本文は経緯として残す。ここに書いた決まりは現行の方針として扱わない（今も有効な決まりはほかの文書へ移す）。

**docs/astro-migration-study.md 冒頭**（題の下に注記を足した。本文と既存の「前提が変わっている」の注記は変えていない）

> > **退役した文書（2026-12-09）。** Astro へは移行しない（#21 は閉じた。現行の Python 生成を続けて現行サイトを新サイトにする。
> > 決定は `docs/decisions/site-review.md`）。本文は経緯として残す。下の「前提が変わっている」の注記も当時のもの。

**docs/notes/design.md「1. トーンと方針」の「作り込み」の行**

- 直す前: | 作り込み | 現行サイトに作り込みすぎない（新サイト #296 で作り直す） | 同「現行サイトに作り込みすぎない」 |
- 直した後: | 作り込み | 現行サイトを作り直しながら新サイトにする（「作り込みすぎない」はやめた） | 同「現行サイトを育てて新サイトにする」 |

**docs/decisions/site-review.md**: `## 2026-12-09（CHAT-1209-SRV-04）` を足した（2本に分けて方針の節を先に直す、マージは差分の要点を平野さんが見てから）。D16 の features.md の注記は CHAT-1209-SRV-02 で付け済み。

### 確かめ

- 参照切れ: `CLAUDE.md「新サイト送りの issue」`・`「現行サイトに作り込みすぎない」` を参照する箇所を grep（docs/logs・docs/decisions・handover-archive を除く）。残りは handover.md の「最終更新」の行（新しい名前への書き換えの説明）と、範囲の外の docs/review-followup-instructions.md の引用だけ
- 大きさ（`wc -c`、作業ブランチ）: CLAUDE.md 21,804 → 21,615 bytes、docs/handover.md 22,617 → 22,691 bytes（どちらも警告域 25,600 の内）
- `python3 -m unittest discover -s scripts/tests`: Ran 2870 tests、OK
- 自己レビュー: docs のみの変更なので対象外（docs/notes/self-review.md「対象」）

### #296 の open の sub-issue（振り直しの材料）

2026-12-09 に REST の `issues/296/sub_issues` で取得。open は18件（ほかに closed 8件: #13・#15・#21・#24・#82・#107・#238・#566）。

| # | 題 | ラベル |
|---|---|---|
| #4 | Sentryを導入してJSエラーを検知する | 状況: 保留・分野: 自動化・対象: pro |
| #25 | プロフィール画像をR2へ移行する | 状況: 保留・分野: インフラ・対象: pro |
| #28 | Cloudflare D1の採用を検討する | 状況: 保留・分野: インフラ |
| #29 | 認証方式を検討する | 状況: 保留・分野: インフラ |
| #30 | メール送信の手段を検討する | 状況: 保留・分野: インフラ |
| #220 | 共通データ JSON 層（data/players.json 等）を設計する | 状況: 保留・分野: パフォーマンス・整理・保守 |
| #224 | 「最近の変更（過去30日）」ページを追加する | 状況: 保留・分野: 自動化・UI/UX |
| #226 | jpml_pros と大会別ページの英語版 /en/ を作る | 状況: 保留・分野: SEO/AIO・対象: pro |
| #233 | 選手同士の対戦成績（Head to Head）を閲覧できるようにする | 状況: 保留・分野: UI/UX |
| #278 | 埋め込み用の選手カード embed/<選手名>.html（写真なし）を生成する | 状況: 保留・分野: セキュリティ・UI/UX・対象: pro |
| #279 | プロ雀士クイズページを作る | 状況: 保留・分野: UI/UX |
| #369 | 鳳凰戦・女流桜花の昇降級の推移をヒートマップで一覧にするページ「昇降級」を作る | 状況: 保留・分野: UI/UX・対象: houou_leagues・ouka_leagues |
| #373 | 運用ゲーム: 鳳凰戦の出場選手でポートフォリオを作り、期末にランキングを出す | 状況: 保留・分野: UI/UX・対象: houou_results |
| #376 | 鳳凰戦・女流桜花の昇降級ボーダーを節ごとに予想する | 状況: 保留・分野: データ・対象: houou_leagues・ouka_leagues |
| #394 | ユーザ登録機能（サーバ側のアカウント）を設ける | 状況: 保留・分野: インフラ・対象: index |
| #417 | 共通ナビの position（fixed・sticky・固定なし）をサイト全体でそろえる方針を決める | 状況: 保留・分野: UI/UX・対象: 全ページ |
| #529 | 新サイトの要件: 表のリンクの大きさ・画像失敗・並べ替えの表示・読み込み中・ページ送り（横断レビューの材料） | 状況: 保留・分野: UI/UX・対象: 全ページ |
| #642 | 濃色固定のページ（動画の系統）を明暗の両方に対応するかを決める（新サイト） | 分野: UI/UX |

#296 の本文・sub-issue・ラベルは変えていない。

## 報告

- 状態: 判断待ち / 続き: CHAT-1209-SRV-05
- ブランチ: work/1209-srv
- ログ: https://github.com/retroeater/mj/blob/work/1209-srv/docs/logs/CHAT-1209-SRV-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-srv
- 確認用URL: なし
- マージ: 未（平野さんの判断待ち。文書の直しが未マージで残るので、ログと決定も cloudflare へは入れず、続きの指示のマージで一緒に入れる〈docs/notes/branch-operations.md「マージしない指示のログ」〉）
- issue: なし
- 判断が必要なこと:
  - マージ: 文書の直し（CLAUDE.md・docs/handover.md・docs/new-page-checklist.md・docs/new-site-design.md・docs/astro-migration-study.md・docs/notes/design.md）を cloudflare へ入れてよいか（直した後の文面は `## 経過`「手順3」に全文）
  - handover.md 6章の new-site-design.md・astro-migration-study.md の行を、消さずに「退役」と書いた1行で残した。D2 の「参照を外す」に合わせて行ごと消すか
  - docs/new-site-design.md から移す候補（今も有効と見える決まり。移す作業はしていない）:
    - 「2. デザイン方針 > トーン」: 静か・白基調・装飾を削ぐ（D4 で実態に書き換える。design.md の出典）
    - 「選手一覧は表形式を維持する」: 一覧は表が基本（D7 で書き換える）
    - 「スパークラインは使わない」: 小さな折れ線は使わない
    - 「画面設計の原則（ヒューマンインターフェース ガイドラインから採用）」: シンプル・単純なものは単純に など
    - 「3. 画面構成 > 一度に描画する行数を抑える」: 全件描画を避ける（D15 の「仮想スクロールは採らない・全件を HTML に入れて軽くする」と食い違う部分あり）
    - 「タイトルの重要性」: ページごとに内容が分かるタイトル
    - 「4. レーダーチャート」（使う指標・尺度を揃える・表示上の注意・牌譜データは使わない）: #702 の材料
    - 「7. 既存資産の扱い > URL構造」: 検索エンジンにインデックスされた URL を保つ
    - 「9. サーバー移行・現行改善を進める際に留意すること」: `scripts/lib/sheets.py` の汎用性を保つ、URL 構造を変える改善は慎重に
    - 「12. パイロット」の「カラートークン」（機能名で付ける）・「Bootstrap 5.3のカラーモード（data-bs-theme）は採用しなかった」・「`<meta name="theme-color">` は入れない」（D9 で置き換え）・「構造化データ（#13先行実装）」・「第3段（背景動画の自動再生）は見送った」（D5 の自動再生なし）: design.md が出典として参照している
  - 範囲の外: docs/review-followup-instructions.md 211 行目の「『現行サイトに作り込みすぎない』方針との整合を再確認したい」（過去の指示文の写しと読める。直すか、そのまま残すか）
  - #296 の振り直し（open の子18件、`## 経過` の表）は別の指示
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 90068558）: https://github.com/retroeater/mj-logs/tree/main/guide/90068558

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/90068558/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/90068558/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/90068558/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/90068558/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/90068558/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/90068558/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0272c5f1.md

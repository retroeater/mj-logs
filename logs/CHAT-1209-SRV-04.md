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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 074d1c67）: https://github.com/retroeater/mj-logs/tree/main/guide/074d1c67

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/074d1c67/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ce6aa662.md

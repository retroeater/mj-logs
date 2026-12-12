# CHAT-1213-FCS-16

- 着手日時: 2026-12-13
- 対象issue: #376
- ブランチ: work/1213-fcs

## 指示

【Claude作成】Claude Code 向け指示：Ampai から第43期後期の第1〜3節の時点の表を後から取れるかを調べる（#376）
Chat-Ref: CHAT-1213-FCS-16
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-fcs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
昇降級予測で第43期後期は、取り込んだ第4節の時点しか選べない（CHAT-1211-FCS-09 のログ。計算した節は第4節だけ）。第1〜3節の時点の表を後から取り込めるかを判断するため、Ampai から第1〜3節の時点の表（その時点の累計・順位・昇級と降級の枠）を後から取れるかを調べる。調べるだけで、取り込み・コードの変更はしない。

### 決定（2026-12-13、平野さん）
- 期が終わって順位変動に第43期後期のデータが入れば、昇降級予測の第1〜3節の時点も埋まる（平野さんの認識）。そのため、Ampai から取れない場合は第1〜3節の取り込みはしない
- Ampai から第1〜3節の時点の表は取れないと平野さんは認識している。その確認をこの指示で行う

### 前提（チャット側。平野さんの決定ではない）
- 取り込みの仕組みは `scripts/import_houou_ampai.py`・`import-houou-ampai.yml`（docs/notes/github-actions.md の表の行）。Ampai の URL は Ampai のブックにあり、ログ・issue に URL を書かない（要確認）
- Ampai へ取りに行くのは平野さんの指示のときだけで1回ずつ（docs/decisions/houou.md の FCS の節）。この指示が平野さんの指示に当たる。取りに行くのは、調べに要る分だけ（期・前後・対象ごとに1回まで）にし、シートには書かない（`import-houou-ampai.yml` なら mode を dry にする）
- 見る点の案: (1) Ampai のページに節ごとの点（第1節・第2節…の列）があり、そこから第k節の時点の累計と順位を計算で出せるか (2) 枠（昇級・降級の人数）が節の時点で変わっていたかを Ampai から知れるか (3) 途中で抜けた選手の抜けた節が分かるか (4) Ampai に過去の節の時点の表を出す URL・切り替えがあるか。出せるとしても順位の同点の扱いなどで今の取り込みと合わない点があれば書く
- 平野さんの認識（順位変動に入れば埋まる）が、今のコード（`generate_houou_pages.py` の昇降級予測の生成で、進行中の期の取り込みと順位変動のデータのどちらを使うか）と合うかも、コードを読んで確かめる（関数名と行を添える）。合わなければ止まらずに報告に書く

## 手順
1. #376 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`scripts/import_houou_ampai.py` が Ampai のどの部分を読んでいるか（読む表・列）と、昇降級予測の生成が期の終わった後に順位変動のデータへ切り替わるかを、コードで確かめてログに書く
2. 前提の上限の範囲で Ampai を1回取りに行き（シートには書かない）、前提の (1)〜(4) を確かめる。取りに行った回数・方法（ワークフローの run など）・読めた列の見出しを `## 経過` に書く（選手名と点の値は書かない）
3. 結論を「取れる／取れない／一部取れる（何が足りないか）」で `## 報告` の「判断が必要なこと」に書き、#376 に結論を引用したコメントを書く

## 止まる条件
- #376 が Open でない、または他のセッションの着手中のコメントがある
- Ampai の URL が Ampai のブックに無い、または取りに行けない（取りに行けない理由をログに書いて止まる。別の手段で何度も取りに行かない）
- シートへ書き込む操作が要る形になった（書かずに止まる）
- 変わるのがログ（docs/logs/）のほかに及ぶ

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ログだけを cloudflare へ入れる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-FCS-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 335a729d）: https://github.com/retroeater/mj-logs/tree/main/guide/335a729d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/335a729d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/335a729d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/335a729d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/335a729d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/335a729d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/335a729d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/335a729d.md

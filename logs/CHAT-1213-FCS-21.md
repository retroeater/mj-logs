# CHAT-1213-FCS-21

- 着手日時: 2026-12-13
- 対象issue: #376
- ブランチ: work/1213-fcs-drop（CHAT-1213-FCS-20 の続き）

## 指示

【Claude作成】Claude Code 向け指示：work/1213-fcs-drop（後の節にいない選手を前の節からも外す直し）を cloudflare にマージする（#376）
Chat-Ref: CHAT-1213-FCS-21
マージ: 承認済み（チャットで。この指示文を貼ることが承認）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1213-fcs-drop を続けて使う（CHAT-1213-FCS-20 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1213-FCS-20 の判断待ちへの答え。プレビューの確かめが済んだので、work/1213-fcs-drop を cloudflare にマージする。昇降級予測は未公開（noindex・どこからもリンクなし）のまま。新しい変更は含めない。

### 決定（2026-12-13、平野さん）
- work/1213-fcs-drop を cloudflare にマージしてよい（プレビューの第43期後期 E3 2組の第1・2節、第42期 A1 の第10節を見たうえで）

### 前提（チャット側。平野さんの決定ではない）
- マージで本番に出る変更は FCS-20 の報告のとおり: `scripts/lib/houou_live.py` の直し・コメント・テスト・`houou/forecast/43-2.json`・`players.json`・`prob/43-2.json`・docs。ほかのページの見た目は変わらない見込み
- 未マージの work/1213-sug も `houou/forecast/players.json` を変えている（別のキー、FCS-20 の報告）。取り込みで生成物が衝突したら、生成物は再生成で解く（docs/notes/branch-operations.md に従う）

## 手順
1. CHAT-1213-FCS-20 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1213-FCS-21` を足す。#376 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. origin/cloudflare を取り込み、テストと公開対象の検査（check）を回し、`houou_pages` を対象に再生成の差分を見る。docs/decisions/houou.md にこの指示の決定を足し（FCS-20 の節に追記でよい）、止まる条件に当たらなければ cloudflare にマージする
3. 本番で、第43期後期 E3 2組の第1節が 50名・第2節に「残留（途中棄権）」の段が無いこと、第42期 A1 第10節が変わらないこと、昇降級予測が noindex のままで houou/ のトップのカードが3枚のままであることを確かめ、#376 にマージの SHA と結果をコメントする

## 止まる条件
- 取り込みの後に、テストか公開対象の検査（check）が失敗した
- 再生成の差分に、FCS-20 の報告で説明できない行（昇降級予測の3つの json のほか）が出た（想定外の行は全部ログに書く）
- 本番で昇降級予測に noindex が無い、または houou/ のトップのカードが4枚になっている（cloudflare を戻す変更はせず、直ちに報告する）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA・本番で確かめたことを書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-FCS-21.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a19256c4）: https://github.com/retroeater/mj-logs/tree/main/guide/a19256c4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a19256c4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

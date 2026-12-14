# CHAT-1215-FCS-24

- 着手日時: 2026-12-15（JST）
- 対象issue: #758
- ブランチ: work/1215-fcs-desc

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測の description と llms.txt の行を「昇降級確率の予測」の言い方にそろえる（#758）
Chat-Ref: CHAT-1215-FCS-24
マージ: 承認済み（チャットで。この指示文を貼ることが承認。2026-12-15、平野さん。文言の直し）
貼る時機: いつでも（告知の投稿 2026-12-15 18:00 より前に）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-fcs-desc を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1215-FCS-23 の判断待ちへの答え。昇降級予測のページの description（`FORECAST_DESCRIPTION`）と `llms.txt` の昇降級予測の行を、houou/ のトップのカードの「リーグごとの昇降級確率の予測」と同じ言い方にそろえる。

### 決定（2026-12-15、平野さん）
- 昇降級予測のページの description と `llms.txt` の行を、「昇降級確率の予測」の言い方にそろえる（CHAT-1215-FCS-23 の判断待ちへの答え）

### 前提（チャット側。平野さんの決定ではない）
- 文の案（実物に合わせて Code が整えてよい。変えたら報告に書く）:
  - description: 「日本プロ麻雀連盟の鳳凰戦のリーグごとに、各節の終了時点からの昇降級確率を予測した目安です。」
  - `llms.txt`: 今の行の「各選手の昇級・降級の確率と、昇級・降級のボーダーの予測」を「各選手の昇降級確率と昇降級ボーダーの予測」にし、ほかの部分（URL・期の範囲・シミュレーションの説明）は変えない
- description は og:description・twitter:description にも使われていれば一緒に変わる（それでよい）。ページの本文の説明文（「…昇降級確率をまとめています。」）は変えない
- 「目安」の語は残す（確率を断定に見せないため）

## 手順
1. CHAT-1215-FCS-23 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1215-FCS-24` を足す。#758 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. `FORECAST_DESCRIPTION` と `llms.txt` の行を直し（テストに文言があれば直す）、作業ブランチで昇降級予測を作り直す。docs/decisions/houou.md の CHAT-1215-FCS-23 の節に追記する。テストと公開対象の検査（check）を回し、止まる条件に当たらなければ cloudflare にマージする
3. 本番の HTML（description・og:description）と `llms.txt` の行を確かめ、#758 に結果をコメントする（#758 は閉じない）

## 止まる条件
- #758 が Open でない、または他のセッションの着手中のコメントがある
- 生成物の差分が昇降級予測のページ（と `llms.txt`）のほかに及ぶ（想定外の行は全部ログに書く）
- テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA、直した後の2つの文を書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-24.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 231efbbe）: https://github.com/retroeater/mj-logs/tree/main/guide/231efbbe

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/231efbbe/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/231efbbe/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/231efbbe/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/231efbbe/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/231efbbe/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/231efbbe/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/784153b4.md

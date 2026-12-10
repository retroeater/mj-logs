# CHAT-1210-SRV-19

- 着手日時: 2026-12-10
- 対象issue: なし
- ブランチ: work/1210-srv
- 着手時HEAD: origin/cloudflare から作成

## 指示

【Claude作成】Claude Code 向け指示：git の hook（mj-git-guard）から gh-pages への push の判定を外す（hook・テスト・skills.md の表の行）
Chat-Ref: CHAT-1210-SRV-19
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1210-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1210-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。REST（`gh api repos/retroeater/mj/branches/gh-pages`）で gh-pages ブランチが無い（404）ことを確かめ、あれば何もせず止まる。

## 目的

gh-pages ブランチは 2026-12-10 に平野さんが削除した。git の hook に残る、gh-pages への push を止める判定と、その説明を外す（理由として指していた docs/handover.md の節は CHAT-1209-SRV-16 で消してある）。

### 決定（2026-12-10、平野さん）

- hook の gh-pages の判定は、gh-pages ブランチの削除の後に判定ごと外す（2026-12-09 に案Aとして決め、docs/decisions/site-review.md の CHAT-1209-SRV-17 の節に記録済み。重ねて記録しない）。ブランチは 2026-12-10 に削除した（平野さんのブランチ一覧の画面で「Deleted now」を確認）
- この指示のマージは、下の「止まる条件」に当たらなければ承認済みとする（チャット側が変わる3か所を示し、ほかの問いと分けて伺った）

### 前提（チャット側。平野さんの決定ではない）

- チャット側の判断: 変えるのは `.claude/hooks/mj-git-guard.py` の gh-pages の判定、`scripts/tests/test_git_guard.py` のその判定のテスト、docs/notes/skills.md「git の hook（mj-git-guard）」の表の gh-pages の行（「`gh-pages` への push（refspec が無ければ現在ブランチ） | gh-pages に触らない（handover.md）」）の3か所だけ。ほかの判定（cloudflare への直接の push・ブランチの削除など）は変えない
- 判定の実装は1か所とは限らない（refspec の解釈と、refspec が無いときの現在ブランチの解釈が分かれている見込み。要確認）。外した後に、gh-pages を名指しする行が hook とテストに残っていないことを `grep -n "gh-pages"` で確かめる。判定と関係しないコメントの言及があれば、併せて消してよい
- 変わるのは hook とテストと文書だけなので、マージで Workers Builds のビルドは動いても、公開対象とページの再生成は変わらない見込み（動いたら結果をログに書く）

## 手順

1. 3つのファイルの今の内容を読み、gh-pages の判定・テスト・表の行の場所をログに書く。`git branch -r --no-merged origin/cloudflare` の未マージの work/ ブランチで、同じ3つのファイルを変えているものが無いかを見る。
2. 判定・テスト・表の行を外し、`python3 -m unittest discover -s scripts/tests` を回す。docs/notes/self-review.md のとおり、差分をサブエージェントに1回レビューさせる（観点: ほかの判定を壊していないか・gh-pages を消し残していないか）。要修正が出たら直さずに止まる。docs/decisions/site-review.md に `## 2026-12-10（CHAT-1210-SRV-19）` の節で「決定」を書く。
3. 確かめる: (a) テストがすべて通る (b) `git diff origin/cloudflare...HEAD --stat` の変更が、上の3つのファイルと docs/decisions/site-review.md と docs/logs/ だけ (c) `grep -rn "gh-pages" .claude/hooks/ scripts/tests/test_git_guard.py` が0件。すべて満たしたら、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。gh-pages ブランチがまだある
- 手順2のレビューで要修正が出た。3つのファイルのほかを変える必要が出た（直さずに止まる）
- 手順3の (a)〜(c) のどれかを満たさない
- 未マージの work/ ブランチが、同じ3つのファイルの同じ判定・テスト・行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-SRV-19.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。`gh api repos/retroeater/mj/branches/gh-pages` は 404（Branch not found）。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1210-srv はローカル・リモートとも無かったので `git checkout -b work/1210-srv origin/cloudflare` で作った

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0d674e5b）: https://github.com/retroeater/mj-logs/tree/main/guide/0d674e5b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0d674e5b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0d674e5b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0d674e5b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0d674e5b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0d674e5b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0d674e5b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bb70698f.md

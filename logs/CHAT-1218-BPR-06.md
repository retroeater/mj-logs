# CHAT-1218-BPR-06

- 着手日時: 2026-12-18
- 対象issue: なし
- ブランチ: work/1218-bpr-fix
- 着手時HEAD: 7e27517c92

## 指示

【Claude作成】Claude Code 向け指示：verifier-mj の skill の記述の誤りと、skills.md の数字・hook のコメントを直す（CHAT-1218-BPR-05 のレビューの提案6件）
Chat-Ref: CHAT-1218-BPR-06
マージ: 承認済み（チャットで。条件つき。条件は「止まる条件」のとおり）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-bpr-fix を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-bpr-fix の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-bpr-fix を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1218-BPR-05 の自己レビューの提案7件のうち6件を直す。変えるのは skill の文・文書・hook のコメントだけで、hook とテストの動きは変えない。

### 決定（2026-12-18、平野さん）

* CHAT-1218-BPR-05 のレビューの提案7件の扱い（案A）: 5（hook の `changed_paths` の追跡側も `-z` に揃える）は直さない。ほかの6件（1・2・3・4・6・7）をこの指示で直す（1・2・6 だけ直す案B・直さない案C は採らない）
* この指示のマージは条件つきで承認する（案A。判断待ちで止める案B は採らない）
* skill の名前は `verifier-mj` のままでよい（CHAT-1218-BPR-05 の報告を受け取った。`verify` は組み込みの `/verify` を隠すため）

### 前提（チャット側。平野さんの決定ではない）

* 提案の中身は CHAT-1218-BPR-05 のログの `## 報告` の「自己レビューの提案」の番号と文に従う:
   * 1: SKILL.md「生成物」の行の「dry_run の差分を読み」は言い過ぎ（返るのは変わったファイルの名前と行数だけ。シートが進んだ分も混ざる）。報告の案（dry_run と `compare_ref: origin/cloudflare` で、変わったファイルの名前と行数を見る）を、docs/notes/github-actions.md「regenerate-page.yml」の実物の入力名で確かめてから書く
   * 2: SKILL.md の `git diff --name-only origin/cloudflare...HEAD` が未コミット・未追跡の変更を拾わない。拾う形に直す
   * 3: SKILL.md の重複と効かない文を削る（入力の部品の行は docs/instruction-template.md の項を指すだけにする。「組み込みの `/verify` からもこの skill が読まれる」の文と、description の先頭「ryoei.pro（mj）で」）。description を変えたら、変える前後で skill が呼べることを確かめる
   * 4: docs/notes/skills.md「コンテキストの負荷」の増えの数字（約290・約30）に、`/context` の概算であることを書く
   * 6: SKILL.md「ページの見た目」の「生成物をコミットしてから開く」は、生成物が変わる変更（生成スクリプト・その部品）のときだけ、と書き分ける
   * 7: `.claude/hooks/mj-stop-tests.py` の `簡略化:` のコメント（root がリポジトリの最上位でないとき）に、未追跡のパスが root からの相対になり `docs/` の判定もずれる、を足す（コメントの行だけ。語 `簡略化:` は変えない）
* チャット側が実物（origin/cloudflare の c30ee263）で見たこと: `.claude/skills/verifier-mj/SKILL.md` がある。`.claude/hooks/mj-stop-tests.py` に `簡略化:` のコメントが2か所ある（7 は「root がリポジトリの最上位でないと」で始まる方）。未マージの work/ ブランチに `.claude/` の下・docs/notes/skills.md を変えているものは無い（REST の compare。着手時に確かめ直す）
* skill の書き方は `/writing-for-agents` に従う。手順の本文は写さず文書の節を指す形（CHAT-1218-BPR-05 の前提）は変えない
* 自己レビュー（サブエージェント）は要らない（docs/notes/self-review.md「対象」: skill の文・文書・コメントだけで、コード・生成物・ワークフロー・配信設定を変えない）。規則は足さないので「知見 → 選んだ層 → 理由」の表は付けていない

## 手順

1. 着手前の確かめ: `git branch -r --no-merged origin/cloudflare` の各ブランチが `.claude/skills/verifier-mj/`・`.claude/hooks/mj-stop-tests.py`・docs/notes/skills.md を変えていないかを確かめる。CHAT-1218-BPR-05 のログの `## 報告` の提案と、SKILL.md・docs/notes/skills.md「入れている skill」「コンテキストの負荷」・docs/notes/github-actions.md「regenerate-page.yml」の今の内容を読む。
2. 6件を直す（ログとは別のコミット）。決定を docs/decisions/operations.md に足す。
3. 確かめ（結果を `## 経過` に書く）:
   * `git diff origin/cloudflare...HEAD -- .claude/hooks/mj-stop-tests.py` の変わった行が、すべて `#` で始まるコメントの行であること（出力を引用する）
   * `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js`、`check-assets.yml` の手動実行
   * 直した skill をこの指示の差分に対して1回使い、表の当たる行と結果を書く

## 止まる条件

* 未マージの work/ ブランチが、変えるファイルの同じ箇所・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 前提が実物と食い違う（提案の番号と文が報告と合わない、`regenerate-page.yml` に `compare_ref` に当たる入力が無い など。1 が書けないときは 1 だけ外して進め、報告に書く）
* マージの条件（1つでも満たさなければ、マージせずに判断待ちで止まる）:
   * 差分が `.claude/skills/verifier-mj/SKILL.md`・`.claude/hooks/mj-stop-tests.py` のコメントの行・docs の下（docs/logs・docs/decisions を含む）だけ。hook のコードの行・`.claude/settings.json`・`scripts/` を変える必要が出たら止まる
   * テスト（Python・JS）がすべて通り、`check-assets.yml` の手動実行が success
   * 直した後に skill が呼べる
   * CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md は変えない
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には、直した後の SKILL.md の全文を引用する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7d71ef4d）: https://github.com/retroeater/mj-logs/tree/main/guide/7d71ef4d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7d71ef4d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c30ee263.md

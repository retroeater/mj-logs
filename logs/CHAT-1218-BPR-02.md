# CHAT-1218-BPR-02

- 着手日時: 2026-12-18
- 対象issue: なし
- ブランチ: work/1218-bpr
- 着手時HEAD: a99fc4d915

## 指示

【Claude作成】Claude Code 向け指示：Stop hook でテストを回す仕組みと permissions.deny 4本を入れる（記事「Rethinking Claude Code best practices」の策 (1)・(3)）
Chat-Ref: CHAT-1218-BPR-02
マージ: 承認済み（チャットで。条件つき。条件は「止まる条件」のとおり）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-bpr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-bpr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-bpr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1217-BPR-01 の診断の結果を受けて、(1) セッションが止まるたびにテストを回す Stop hook と、(3) mj-git-guard の2枚目の壁としての `permissions.deny` を `.claude/` に入れる。CHAT-1217-BPR-01 は判断待ちで、この指示がその続き。

### 決定（2026-12-18、平野さん）
- 診断（CHAT-1217-BPR-01）の候補の採否は、チャット側の推奨どおり一括で決める:
  - 採る: (1) Stop hook でテストを回す（コードを変えたときだけ）／(2) prompt-audit の指摘を1件ずつ見て直す／(3) `permissions.deny` は一部だけ／(4) verify の skill／(5) 差分テストを先に書かせる／(6) 自己レビューに nit の上限（1行）／(7) 繰り返す指摘をテストにする（月次の MCK に足す）／(8) 許可ホストは3件を外し、他団体の公式サイト4件は残す
  - 見送り: `.claude/hooks/**`・`.claude/settings*.json` への Edit の deny（hook の直しが平野さんの手作業になり、docs/decisions/operations.md の 2026-11-01 の「hook・settings の変更はほかのコードと同じ運用」と食い違うため）
  - 保留: `cloudflare` ブランチの ruleset（bot の push とログだけの push の除外が要り、作れるかも未確認のため）
- (3) で入れる deny は `Bash(git stash drop *)`・`Bash(git clean *)`・`Bash(gh pr merge *)`・`Read(/.youtube_api_key)` の4本。`Bash(git restore *)`・`Bash(git checkout -- *)`・`Bash(gh api *merge*)`・`Bash(git * --hard*)`・`Read(/.env)`・`Read(/.env.local)` は入れない
- この指示（(1) と (3)）のマージは条件つきで承認する。条件が1つでも外れたら Code はマージせずに止まる（判断待ちで止める案は採らない）
- (2)・(5)・(6)・(7) と (4)・(8) は別の指示（この指示の後）で行う

### 前提（チャット側。平野さんの決定ではない）
- 実測の値と事象は CHAT-1217-BPR-01 のログの `## 経過` の 2(a)〜2(d) と「2(b) の続き」に従う（Stop hook は exit 2 で続行・0 で停止、1 と 127 は `onFailure: block` でも続行しない、環境側の Stop hook〈未コミットの変更があれば commit と push を求める〉が並んで動く、Python 約49秒・JS 約1.8秒）
- チャット側が実物（origin/cloudflare の f6ef715e）で見たこと: `.claude/settings.json` に `permissions.deny` と `hooks.Stop` は無い。未マージの work/ ブランチ91本に、`.claude/` の下・docs/notes/skills.md・docs/notes/cloud-sessions.md・`scripts/tests/test_git_guard.py` を変えているものは無い（REST の compare。着手時に確かめ直す）
- チャット側の案（実物に合わせて変えてよい。変えたら報告に書く）:
  - hook の本体は `.claude/hooks/` に置き、`.claude/settings.json` の `hooks.Stop` から `$CLAUDE_PROJECT_DIR` の作業ツリーのファイルを呼ぶ（mj-git-guard と同じ置き方。言語は既存の形に合わせる）
  - 回すのは `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js`（CLAUDE.md「判断・作業の原則」のテストの行と同じ。`workers/` のテストは check-assets に任せ、ここでは回さない）
  - 回さない場合（出力なしで exit 0）: `CLAUDE_CODE_REMOTE` が `true` でない／origin/cloudflare との差（コミット済みと未コミットの両方）が `docs/` の下だけ、または差が無い／同じ中身（HEAD と未コミットの差分から作る印）で前に通っている
  - テストが落ちたら、落ちたテストの名前と要の行を stderr に書いて exit 2。同じセッションで続けて3回落ちたら、4回目は止めずに「3回続けて落ちた」と知らせて exit 0（回数と印の置き場はセッションごとに分かれる一時ファイル）
  - hook 自身の故障（origin/cloudflare が無い・git が失敗など）は、止めずに知らせて exit 0 にする（Stop では `onFailure: block` が効かず、故障で止め続けると全系列のセッションが終われなくなるため）。mj-git-guard の「落ちたときは通さない」とは逆の倒し方なので、理由を文書に書く
  - 記事の `Edit(/tests/acceptance/**)` などテスト・hook の Edit の deny は入れない（上の「見送り」と同じ理由）
- 知見 → 選んだ層 → 理由（docs/notes/skills.md に書き足すため）:

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | テストを回すのは CLAUDE.md の文の頼みだけで、回さずに終わっても止まらない | リポジトリの hook（Stop）とそのテスト | 「止める規則はリポジトリの hook かテスト・CI に置く」（docs/notes/skills.md「hook の層の分け方」）。クラウドセッションで Stop hook が効くことは CHAT-1217-BPR-01 で実測済み |
  | mj-git-guard は文字列の解析で、素通りする形がある | `.claude/settings.json` の `permissions.deny` | deny は分類器より先に止まる（CHAT-1217-BPR-01 の 2(c)）。hook と重なる `stash drop`・`clean` は2枚目の壁、`gh pr merge`・`.youtube_api_key` の Read は hook に無いもの |
  | 仕組みと限界の説明 | docs/notes/skills.md（新しい節と mj-git-guard の節への1行） | CLAUDE.md は上限があり、毎回要る規則ではないので足さない |

## 手順
1. 着手前の確かめ: (a) 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。(b) `git branch -r --no-merged origin/cloudflare` の各ブランチが `.claude/` の下・docs/notes/skills.md を変えていないかを確かめる。(c) CHAT-1217-BPR-01 のログの `## 報告` を読み、状態の末尾に ` / 続き: CHAT-1218-BPR-02` を足す（そのログの `## 指示` 欄は変えない）。(d) docs/notes/skills.md「git の hook（mj-git-guard）」「hook の層の分け方」「置き場所と永続性」の今の内容を読む。
2. 実装（成果物・テスト・文書を別のコミットに分けなくてよいが、ログとは別のコミットにする）:
   - Stop hook の本体と `.claude/settings.json` の `hooks.Stop`、`permissions.deny` の4本を入れる（`permissions.allow`・`hooks.PreToolUse`・`language` は変えない）
   - 判定のテストを `scripts/tests/` に足す（回さない3つの場合・落ちたら exit 2・3回で打ち切り・hook 自身の故障で exit 0・`.claude/settings.json` に deny の4本と `hooks.Stop` があること。テストの中では本物のテスト一式を回さず、回すコマンドを差し替えて確かめる）。足したテストは、確かめる対象を外すと落ちることを確かめる（CLAUDE.md「判断・作業の原則」の #310 の行）
   - docs/notes/skills.md に Stop hook の節（仕組み・回さない場合・終了コードの扱い・限界〈10分で打ち切られる、環境側の Stop hook と並ぶ、hook を読まない実行環境では効かない〉）と、deny の4本の表（入れなかった6本と理由も）を足す。同じ趣旨の既存の記述は置き換え・拡張してよい（処理を報告に書く）。CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md は変えない
3. 実物での確かめ（結果は `## 経過` に表で書く。打ったコマンドと出力の要の行も）:
   - このセッションで: テストがすべて通る状態でターンを終え、Stop hook が動いて止まること（かかった秒数も）。わざと落ちるテストを未コミットで置いてターンを終え、exit 2 で続行すること（確かめたら消す）。`docs/` だけの差分のときに回らないこと（`claude -p` か一時リポジトリでよい）
   - deny: 4本がそれぞれ効くこと（害の無い形で。`.youtube_api_key` は空の試し用ファイル）。docs/notes/branch-operations.md「未コミットの変更を戻すとき」の `git checkout -- <パス>`・`git restore -- <パス>`、「生成物を含む作業ブランチを取り込む・マージするとき」の `git checkout --theirs -- <ファイル>`、`git stash list` 以外の読むだけの `gh api` が止まらないこと（一時リポジトリで）
   - 自己レビュー（docs/notes/self-review.md。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは止まる）、`check-assets.yml` の手動実行（`.claude/` を変えたブランチはマージの前に要る）

## 止まる条件
- 手順1 (a)(b) に当たる（同じ論点の issue がある／未マージの work/ ブランチが `.claude/settings.json`・`.claude/hooks/` の同じ箇所、または docs/notes/skills.md の同じ節を変えている。同じファイルの別の箇所の変更では止まらず、ログに書く）
- 前提が実物と食い違う（`.claude/settings.json` に既に deny・Stop がある、CHAT-1217-BPR-01 のログの実測と違う動きをした など）
- マージの条件（1つでも満たさなければ、マージせずに判断待ちで止まる）:
  - `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` がすべて通り、`check-assets.yml` の手動実行が success
  - Stop hook が、このセッションで「通れば止まる」「落ちれば exit 2 で続行」、テストで「3回で打ち切り」「`docs/` だけの差分では回らない」「hook 自身の故障で止め続けない」を満たす
  - Stop hook が動いたときにターンの終わりに足される時間が90秒以内（超えたら止まる。実測の値を報告に書く）
  - deny の4本が効き、上の手順3の「止まらないこと」に挙げたコマンドが1つも止まらない
  - 自己レビューの要修正が0件（直して上限内で0件になった場合を含む）
  - 差分が `.claude/settings.json`・`.claude/hooks/` の下・`scripts/tests/` の下・docs/notes/skills.md・docs/logs・docs/decisions だけ（範囲の外を変える必要が出たら、マージせずに止まる）
- Stop hook の不具合でこのセッションが終われなくなった・通常の作業（ログの push など）が止まった（`.claude/settings.json` の `hooks.Stop` を Edit で外して元に戻し、止まって報告する）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には、マージ後にほかの系列のセッションへ効き始める時機（cloudflare を取り込んだとき）と、不具合のときに外す手順（`hooks.Stop` を外す1か所）を1行ずつ書く
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cbe241b1）: https://github.com/retroeater/mj-logs/tree/main/guide/cbe241b1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/cbe241b1.md

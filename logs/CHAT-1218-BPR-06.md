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

## 経過

### 着手前の確認

- 0.: このログの「指示」欄の末尾は指示文の最後の行と一致
- 同じ Chat-Ref のコミット: `git log --all --grep='CHAT-1218-BPR-06'` は0件。`BPR` は CHAT-1217-BPR-01 からの系列
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 4行ともある。指示文の issue: なし
- 「マージ:」の行: BPR-02〜05 と同じく、決定欄に平野さんの承認があるため #372 の例外と読んだ（変更はドキュメント・skill の文・コメントだけでもある）
- 作業ブランチ: `git fetch --prune origin` の後、ローカル・リモートとも `work/1218-bpr-fix` は無い → `git checkout -b work/1218-bpr-fix origin/cloudflare`（7e27517c92）

### 手順1

- `git branch -r --no-merged origin/cloudflare`（10本）の各ブランチの `git diff --no-renames --name-only origin/cloudflare...<branch> -- .claude/skills/verifier-mj .claude/hooks/mj-stop-tests.py docs/notes/skills.md docs/notes/github-actions.md docs/decisions/operations.md`: `origin/work/1103-ryo5`・`origin/work/1215-anl` が docs/notes/github-actions.md を変えている（この指示は読むだけで変えない）。ほかは空 → 止まらない
- 前提の照合: CHAT-1218-BPR-05 のログの `## 報告` の提案 1〜7 の番号と文は指示文の前提と合う。`.claude/hooks/mj-stop-tests.py` の `簡略化:` は23行目と176行目の2か所で、7 は176行目（「root がリポジトリの最上位でないと」）
- 1 の入力名: `.github/workflows/regenerate-page.yml` の `workflow_dispatch` の入力に `dry_run`（「変わったファイルの名前と行数だけを実行サマリに出す」）と `compare_ref`（「dry_run のとき、このブランチ・コミットのコードでも同じ対象を続けて生成し、生成物の違うファイルの名前と行数を出す(新旧の比べ、#557。値は出さない)」）がある。docs/notes/github-actions.md「regenerate-page.yml」は結果を注釈で返すと書き、値の例に `compare_ref: origin/cloudflare` を挙げる → 案のまま書ける
- `/writing-for-agents` を読んだ（pointer の先頭の語、no-op の削除、正は1か所）

### 手順2（コミット 4451b7cac4）

| 提案 | 直したところ |
|---|---|
| 1 | SKILL.md「生成物」: 「`dry_run` と `compare_ref: origin/cloudflare` で手動実行し、新旧で中身の違うファイルの名前と行数を注釈で見る（中身は出ない）。変えるつもりの無いファイルが出ていないことを確かめる」 |
| 2 | SKILL.md の1の冒頭: `git diff --name-only $(git merge-base origin/cloudflare HEAD)`（コミット済みと未コミット）と `git ls-files --others --exclude-standard`（未追跡）。未コミットの3ファイルと未追跡の `docs/zz_probe.tmp` を置いて回し、前者が4件（コミット済み1・未コミット3）、後者が `docs/zz_probe.tmp` を返した。古い `git diff --name-only origin/cloudflare...HEAD` はコミット済みの1件だけ |
| 3 | SKILL.md: 入力の部品の行を「手順の正の項に挙げた操作をプレビューで行い、iPhone の実機の分は報告に書く」に（操作の列挙は docs/instruction-template.md だけに）。「組み込みの `/verify` からもこの skill が読まれる。」を削った（その事実は docs/notes/skills.md「入れている skill」にある）。description の先頭「ryoei.pro（mj）で」を削った |
| 4 | docs/notes/skills.md「コンテキストの負荷」: 「どれも `/context` の表示の概算で、日本語の description は実際にはこれより多いことがある〈verifier-mj の description は71文字〉」を足した |
| 6 | SKILL.md「ページの見た目」: 「生成物が変わる変更（生成スクリプト・その部品）は、先に生成物を作業ブランチにコミットしてから開く」 |
| 7 | hook の176行目の `簡略化:` のコメントに「未追跡のパスが root からの相対になって docs/ の判定もずれ」を足した |

### 手順3（確かめ）

- hook の差分（`git diff origin/cloudflare...HEAD -- .claude/hooks/mj-stop-tests.py` の変わった行）:

```
-        # 簡略化: root がリポジトリの最上位でないと、テストを root から回して落ちたと誤って止め（exit 2）、root の外の未追跡の入れ子でも add -A が故障になる。要れば rev-parse --show-toplevel を root にする
+        # 簡略化: root がリポジトリの最上位でないと、テストを root から回して落ちたと誤って止め（exit 2）、未追跡のパスが root からの相対になって docs/ の判定もずれ、root の外の未追跡の入れ子でも add -A が故障になる。要れば rev-parse --show-toplevel を root にする
```

  変わった行は2行とも `#` で始まるコメントの行
- `python3 -m unittest discover -s scripts/tests` → `Ran 3481 tests in 43.893s` / `OK (skipped=1)`。`node --test scripts/tests/js/*.test.js` → tests 276・pass 276・fail 0
- check-assets を 4451b7cac4 で手動実行（run 50203072051）→ success
- skill の呼び出し: 変える前（Skill ツールで `verifier-mj`）→ 読み込まれた。変えた後（同じ）→ 新しい本文で読み込まれ、Skill ツールの一覧の description も新しい文になった。`claude -p "/context" --permission-mode plan` の Skills の内訳は前後とも `verifier-mj | Project | ~30`（Skills の合計 7.4k も同じ）
- 直した skill をこの指示の差分に使った: 1の2つのコマンドは `.claude/hooks/mj-stop-tests.py`・`.claude/skills/verifier-mj/SKILL.md`・`docs/logs/CHAT-1218-BPR-06.md`・`docs/notes/skills.md`、未追跡0件。`.assetsignore` に `docs`・`.claude` があり配信されないので「ページの見た目」「入力の部品」「生成物」「Worker」の行には当たらない。当たるのは「本番（マージの後）」の行だけで、check-runs を見る（マージの節に書く）

### マージ

- 再 fetch の後 `git merge-base --is-ancestor origin/cloudflare HEAD` → 真（取り込み不要、衝突なし）
- 差分の範囲（`git diff --name-only origin/cloudflare...HEAD`）: `.claude/hooks/mj-stop-tests.py`（コメントの行だけ）・`.claude/skills/verifier-mj/SKILL.md`・`docs/decisions/operations.md`・`docs/logs/CHAT-1218-BPR-06.md`・`docs/notes/skills.md`。`.claude/settings.json`・`scripts/`・CLAUDE.md・docs/handover.md・docs/instruction-template.md・docs/notes/chat-side-operations.md は変えていない（`git diff --quiet` で確かめた）
- `git push origin work/1218-bpr-fix:cloudflare` → `7e27517c92..455d15f211`
- マージ後の check-runs（455d15f211、verifier-mj の「本番」の行）: `Workers Builds: mj` success（01:43:27Z）。ほかは skipped。変えたファイルはどれも配信されないため、本番の中身との比べは対象なし

## 報告

- 状態: 完了
- ブランチ: work/1218-bpr-fix
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1218-BPR-06.md
- 比較URL: https://github.com/retroeater/mj/compare/7e27517c92...455d15f211
- 確認用URL: なし
- マージ: 済み（`7e27517c92..455d15f211`）
- issue: なし
- 判断が必要なこと:
  - 「マージ:」の行の読み: BPR-02〜05 と同じく、決定欄に平野さんの承認があるので #372 の例外と読んだ
  - 提案 4 の数字: description を71文字に縮めた後も `/context` の表示は `verifier-mj ~30` のままで、表示が実際のトークン数を表していないことの裏付けになった。実際の数は数えていない（数える手段がこのセッションに無い）
  - 直した後の SKILL.md の全文（4つの逆引用符で囲んだ中がファイルのまま）:

````
---
name: verifier-mj
description: 変えたページの見た目・動き・生成物・Worker を実物で確かめる入口。テストの後、報告の前に、変えたものの種類から確かめ方の文書の節を選ぶ。
---

変えたものを、テストとは別に実物で確かめる。手順の正は下に挙げる文書の節で、ここは入口だけを持つ。

## 1. 変えたものから確かめ方を選ぶ

`git diff --name-only $(git merge-base origin/cloudflare HEAD)`（コミット済みと未コミット）と `git ls-files --others --exclude-standard`（未追跡）を合わせて見て、当たる行をすべて行う。

| 変えたもの | 確かめ方 | 手順の正 |
|---|---|---|
| ページの見た目（手書きの HTML・CSS・ページの JS、生成のページ） | 作業ブランチを push し、プレビューを headless Chrome（Playwright）で開いて、変えた箇所を PC と狭い幅で撮る。生成物が変わる変更（生成スクリプト・その部品）は、先に生成物を作業ブランチにコミットしてから開く（しないとプレビューは本番と同じ中身）。共通のクラスを変えたら、それを使う全ページを撮る | docs/notes/cloudflare.md「work/ ブランチのプレビュー」、docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」、docs/notes/cloud-sessions.md「ローカル確認の代わりにプレビュー」、docs/notes/design.md、docs/notes/self-review.md「渡すもの」 |
| 入力の部品（検索欄・候補・絞り込み） | 手順の正の項に挙げた操作をプレビューで行い、iPhone の実機の分は報告に書く | docs/instruction-template.md の入力の部品の項 |
| 生成物（`scripts/generate_*.py` とその部品・共有の定数） | 対象ページを指定した `regenerate-page.yml` を `dry_run` と `compare_ref: origin/cloudflare` で手動実行し、新旧で中身の違うファイルの名前と行数を注釈で見る（中身は出ない）。変えるつもりの無いファイルが出ていないことを確かめる。共有の部品なら、マージ前に all を1回 | docs/notes/github-actions.md「regenerate-page.yml」「ワークフローを手動実行するとき」、docs/notes/static-generation.md「生成スクリプトの構成」 |
| Worker（`workers/<名前>/`） | `workers/<名前>/test/` を回し、マージ前に作業ブランチで `check-assets.yml` を手動実行する | CLAUDE.md「判断・作業の原則」のテストの行 |
| 本番（マージの後） | check-runs の成否と、本番が新しい版を返すか（生成物・`assets/` を取得して手元と比べる）。まとめて要求するときは UA に `mj-internal` を含める | docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」 |

## 2. 証跡を残す

実行したコマンドと出力の要点（件数・成否・HTTP の状態・撮った画像の場所）をログの `## 経過` に書く（docs/notes/self-review.md「検証の証跡」）。
撮った画像は作業ブランチの `docs/logs/<Chat-Ref>/` に置いてよい。

プレビューの URL は非公開として扱い、ターミナルへの最終報告の「確認用:」の行にだけ書く（CLAUDE.md「作業ログ」）。
プレビューに届かず確かめられなかったものは、「未確認の項目」に書く。

完了: 1 の表で当たった行の確かめがすべて、成否つきで `## 経過` にある。
````

- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a5ecf70f）: https://github.com/retroeater/mj-logs/tree/main/guide/a5ecf70f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a5ecf70f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c30ee263.md

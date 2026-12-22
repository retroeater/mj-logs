# CHAT-1222-OPS-02

- 着手日時: 2026-12-22
- 対象issue: なし
- ブランチ: work/1222-ops-model
- 着手時HEAD: 201a56acc8

## 指示

【Claude作成】Claude Code 向け指示：チャット側の文書の既定モデルを Opus 5.5 から Opus 5.6 に書き換える（1行）

Chat-Ref: CHAT-1222-OPS-02

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-ops-model を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-ops-model の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-ops-model を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1222-OPS-01 の洗い出しで「Opus 5.6 を既定にする前に直す必要があるもの」とされた、docs/notes/chat-side-operations.md「指示文の書き方・渡し方」の既定モデルの1行を書き換える。変えるのはこの1行と docs/logs・docs/decisions だけ（コード・ワークフロー・skill・ほかの文書・issue は変えない）。

### 決定（2026-12-22、平野さん）
- 今後の既定モデルは Opus 5.6 とする（CHAT-1222-OPS-01 の決定と同じ。docs/decisions への記録が済んでいれば重ねて書かない）
- この書き換えの指示は、差分を見ずにマージしてよい（案 A）。条件: 変えるのは「今の規則として読まれるモデル名の行」のうち OPS-01 が「直す」とした行だけで、行数が OPS-01 の洗い出しと一致しなければ止まる。判断待ちで止めて差分を見る案 B は採らない

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 書き換えは、その行の「Opus 5.5」を「Opus 5.6」に替えるだけにする（「effort は既定のまま」「別のモデル・effort は指示文の手前のチャット本文で伝える」は変えない）。Opus 5.6 の effort の既定が `medium` であること・保存した effort が引き継がれないことは、この行には足さない（規則を増やさないため）
- チャット側の判断: 同じ節の次の行（`/effort high`・Fable 5.2）と、その次の行（Sonnet 5.5・advisor tool・`opusplan` の保留、#677）は変えない。Sonnet 5.6 の扱いは #677 の見直しで別に伺う
- OPS-01 の洗い出し（mj-logs の logs/CHAT-1222-OPS-01.md の手順3(a) の表で確かめた）: (1) 今の規則・設定として読まれる行は21行で、「直す」は docs/notes/chat-side-operations.md:128 の1行だけ。CLAUDE.md・docs/handover.md・docs/instruction-template.md・`.claude/rules/`・`.claude/settings.json` にモデル名の行は無い
- この指示は規則を足さず、既にある規則の値を置き換える。CLAUDE.md「Chat-Ref」の表の確かめのために書くと:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 既定モデルを Opus 5.6 にする（2026-12-22 の平野さんの決定） | docs/notes/chat-side-operations.md「指示文の書き方・渡し方」の既定モデルの行（置き換え） | 既定モデルの規則が今そこにあり、同じ内容を2か所に書かないため |

## 手順
1. その時点の origin/cloudflare で `git grep -n '既定モデルは Opus 5.5'` を実行し、当たるのが docs/notes/chat-side-operations.md の1行だけ（docs/decisions・docs/logs・docs/notes/handover-archive-2026.md の記録の行は数えない）であることを確かめる。食い違えば止まる。
2. その行の「Opus 5.5」を「Opus 5.6」に替える（ほかの語は変えない）。`.claude/rules/guide-docs.md` の規則に従い、この文書に Chat-Ref は書かない。`check-assets.yml` の4文書の上限の検査が作業ブランチで通ることを確かめる（文字数は変わらない見込み）。
3. docs/logs/CHAT-1222-OPS-01.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1222-OPS-02` を足す（OPS-01 の「判断が必要なこと」のほかの項目は、平野さんにチャットで順に伺うので変えない）。

## 止まる条件
- 手順1で当たる行が1行でない、または行の文面が「既定モデルは Opus 5.5、effort は既定のまま。」で始まっていない（マージせずに止まる）
- 差分が docs/notes/chat-side-operations.md の1行・docs/logs・docs/decisions のほかに及ぶ（マージせずに止まる）
- 4文書の上限の検査が通らない（上限を上げずに止まる）
- 未マージの work/ ブランチが docs/notes/chat-side-operations.md の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（書き換えの前後の行を `## 経過` に引用する）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-OPS-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致
- 同じ Chat-Ref のコミットは0件。冒頭の雛形の行の欠けは無し
- `work/1222-ops-model` は手元にもリモートにも無かったので、origin/cloudflare（201a56acc8）から作った

### 手順1: 対象の行

- `git grep -n '既定モデルは Opus 5.5' origin/cloudflare` で当たったのは、記録（docs/decisions・docs/logs・docs/notes/handover-archive-2026.md）を除くと docs/notes/chat-side-operations.md:128 の1行だけ。CHAT-1222-OPS-01 の表で「直す」とした行も1行で一致
- 文面は「既定モデルは Opus 5.5、effort は既定のまま。」で始まる
- docs/notes/chat-side-operations.md を変えている未マージの work/ ブランチは無し

### 手順2: 書き換え

前:

> - **既定モデルは Opus 5.5、effort は既定のまま。別のモデル・effort は指示文の手前のチャット本文で伝える**（指示文に欄は入れない）。

後:

> - **既定モデルは Opus 5.6、effort は既定のまま。別のモデル・effort は指示文の手前のチャット本文で伝える**（指示文に欄は入れない）。

- `check-assets.yml` の「ガイド文書のサイズを確認」の段の中身を取り出し、作業ブランチの上で手元で実行した（ワークフローは起動していない）。終了コード0、警告なし。chat-side-operations.md は前後とも 22480 bytes（警告域 25600）

### 手順3: 前のログと決定

- docs/logs/CHAT-1222-OPS-01.md の `## 報告` の状態の末尾に続きを足した
- docs/decisions/operations.md には、マージの進め方（案 A）だけを足した。既定モデルの決定は CHAT-1222-OPS-01 の節にあるので重ねていない

### マージ

- 1回目の `git push origin work/1222-ops-model:cloudflare` は mj-git-guard が止めた（b86c884327 に check-assets.yml の success が無いため）。案内のとおり作業ブランチで手動実行し（run 50962198176、success。「Worker のテスト」の段だけ skipped）、push し直して通った
- 取り込みの衝突は無し

## 報告

- 状態: 完了
- ブランチ: work/1222-ops-model
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1222-OPS-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-ops-model
- 確認用URL: なし
- マージ: 済（b86c884327。`201a56acc8..b86c884327` の fast-forward）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b30219c9）: https://github.com/retroeater/mj-logs/tree/main/guide/b30219c9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

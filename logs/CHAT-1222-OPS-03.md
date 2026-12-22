# CHAT-1222-OPS-03

- 着手日時: 2026-12-22
- 対象issue: なし
- ブランチ: work/1222-ops-audit
- 着手時HEAD: b30219c908

## 指示

【Claude作成】Claude Code 向け指示：prompt-audit の指摘 #1・#3・#4・#5 を直す（skill 2つと CLAUDE.md の2か所）

Chat-Ref: CHAT-1222-OPS-03

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-ops-audit を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-ops-audit の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-ops-audit を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1222-OPS-01 の `/doctor prompt-audit`（Opus 5.6）の指摘のうち、mj のファイルへの #1・#3・#4・#5 を直す。変えるのは `.claude/skills/domain-modeling/SKILL.md`・`.claude/skills/grilling/SKILL.md`・CLAUDE.md・docs/notes/skills.md と docs/logs・docs/decisions だけ（コード・生成物・ワークフロー・`.claude/rules/`・hook・settings・issue は変えない）。マージはせず、判断待ちで止まる（平野さんが差分を見てから決める）。

### 決定（2026-12-22、平野さん）
- prompt-audit（CHAT-1222-OPS-01）の mj のファイルへの指摘は、#1・#3・#4・#5 を直す（案 B）。#2（CLAUDE.md「コード規約」の「最小限の語数で書く」を外す）は直さず今のままにする。#1 と #4 だけ直す案 A・直さない案 C は採らない
- #4（新しく足すワークフローがマージ前に作業ブランチで手動実行できないときの扱い）は、`.claude/rules/workflows.md` の手順（副作用の無い状態でマージし、cloudflare で手動実行して確かめてから有効化する）に揃え、CLAUDE.md「ブランチ運用」に例外を書く（案 A）。`.claude/rules/workflows.md` を「報告して判断を仰ぐ」に替えて毎回止める案 B は採らない
- この指示は判断待ちで止め、差分を見てからマージを決める（差分を見ずに承認する案は採らない）
- 朝の報告のスケジュール済みタスク「OHA 朝の報告（毎朝06:00）」のモデルを Opus 5.6 にする（Opus 5.5 のままにする案は採らない。タスクのモデルはチャット側が 2026-12-22 に `claude-opus-5-6` へ替え、朝の報告の skill の「Opus 5.5」は平野さんが 5.6 に直して保存した。mj のファイルは変わらない。docs/decisions/automation.md の「モデルは Opus 5.5」〈朝の報告を 06:00 に自動実行する決定の節〉を置き換える決定として記録する）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: #2 を直さない理由は、平野さんが 2026-12-22 に「文章が簡潔になるならその方がよい」と答えたため（朝の報告のモデルの問いへの答えの中で）
- チャット側の判断: #1 と #3 の文面は、OPS-01 のログ（docs/logs/CHAT-1222-OPS-01.md の「編集案（#1〜#3）」）の diff の案のとおりにする。#4・#5 の文面は下の案で、追記先の今の文に合わせて語を変えてよい（意味は変えない）
  - #4 の案: CLAUDE.md「ブランチ運用」の「実行できなければ報告して判断を仰ぐ」の後に、「新規追加で作業ブランチから起動できないときは `.claude/rules/workflows.md` の手順でマージして確かめる」の趣旨を足す
  - #5 の案: CLAUDE.md「Chat-Ref」の「着手前の確認」の行に、「同じ Chat-Ref のコミットと `XXX` の重複の2点は最初のログの push の前、残りは push の直後に行う」の趣旨を足す
- 実物で確かめたこと（origin/cloudflare の 201a56acc8）: `.claude/rules/workflows.md` の17〜18行目に新規追加のワークフローの手順があり、16行目は `workflow_dispatch` を持たないワークフローについて「報告し判断を仰ぐ」としている（この行は変えない）。docs/notes/skills.md の「変更点」の行は「各 skill の `agents/openai.yaml` …を除いた。ほかは取得時のまま」、同じ文書に「`domain-modeling`・`grill-with-docs` は `CONTEXT.md` と `docs/adr/` を作る前提で書かれている。mj ではまだ作っていない」の行がある。CLAUDE.md は 22,040 バイト（check-assets.yml の警告域は 25,600）
- docs/notes/branch-operations.md「Chat-Ref の着手前の確認」の今の順番の記述は（要確認）
- CLAUDE.md に足す2点の「知見 → 選んだ層 → 理由」:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 新規追加のワークフローはマージ前に作業ブランチで実行できず、CLAUDE.md「ブランチ運用」（報告して判断を仰ぐ）と `.claude/rules/workflows.md`（副作用の無い状態でマージして確かめる）の両方に毎回当たる（prompt-audit #4） | CLAUDE.md「ブランチ運用」の `.github/workflows/` の行（例外の一句を足す。手順は `.claude/rules/workflows.md` を指すだけ） | 食い違いの片方が CLAUDE.md にあり、マージの可否を決める行なので、ワークフローのファイルを開く前から読める場所に要る。手順は rule に既にあるので重ねて書かない |
| 着手前の確認6点のうち issue の state などは読み込みが要るが、「最初のログの push が済むまで読み込みを始めない」との前後が書かれていない（prompt-audit #5） | CLAUDE.md「Chat-Ref」の「着手前の確認」の行（順番の一句を足す） | 6点を挙げている行がそこで、細目の docs/notes/branch-operations.md は着手の後に読む文書だから |

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。追記先の今の内容（CLAUDE.md「ブランチ運用」「Chat-Ref」「作業ログ」、`.claude/rules/workflows.md`、docs/notes/branch-operations.md「Chat-Ref の着手前の確認」、docs/notes/skills.md の skill の一覧と「変更点」、2つの SKILL.md）を読み、前提と食い違えば止まる。
2. #1 と #3: `.claude/skills/domain-modeling/SKILL.md` と `.claude/skills/grilling/SKILL.md` を OPS-01 のログの編集案のとおりに直す。docs/notes/skills.md の「変更点」の「ほかは取得時のまま」を、この2つの変更（何を・なぜ）を含む記述に置き換え、「`CONTEXT.md` と `docs/adr/` を作る前提で書かれている。mj ではまだ作っていない」の行も今の状態に合わせて置き換える（入れ直しの手順に、この2つの変更を残す一句が要れば足す）。
3. #4 と #5: CLAUDE.md の2か所に、前提の案の趣旨を足す。`.claude/rules/guide-docs.md` の規則に従い、Chat-Ref は書かない。docs/notes/branch-operations.md「Chat-Ref の着手前の確認」が #5 の順番と食い違うときは、CLAUDE.md には足さずに止まる。足した後、check-assets.yml の4文書の上限の検査を作業ブランチで確かめ、CLAUDE.md の増えたバイト数をログに書く。
4. docs/logs/CHAT-1222-OPS-01.md の `## 報告` の「判断が必要なこと」のうち、答えの出た項目に回答を書き足す（prompt-audit の #1〜#5 の採否: 上の決定／朝の報告: Opus 5.6 にした）。ほかの項目（#6、活用案 (ア)(イ)(ウ)、(イ) の内訳、Console の確認）は未回答のままにし、状態は変えない。

## 止まる条件
- 同じ論点の open issue がある・他セッションの着手中コメントがある
- 追記先が前提と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張し、処理を報告に書く）
- OPS-01 のログの編集案の diff が、2つの SKILL.md の今の行に当たらない（skill が入れ直されている。直さずに止まる）
- 4文書の上限の検査が警告・失敗になる（上限を上げずに止まる）
- 差分が、目的に挙げたファイルのほかに及ぶ
- 未マージの work/ ブランチが CLAUDE.md・docs/notes/skills.md・2つの SKILL.md の同じ行・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（4ファイルの変更の前後の行を `## 経過` に引用し、`## 報告` の「判断が必要なこと」にマージの可否を書く）
- マージは冒頭の「マージ:」の行のとおり（マージしない。ログと決定だけは CLAUDE.md「作業ログ」節の手順で cloudflare へ入れてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-OPS-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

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

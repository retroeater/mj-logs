# CHAT-1218-BPR-04

- 着手日時: 2026-12-18
- 対象issue: #304
- ブランチ: work/1218-bpr-docs
- 着手時HEAD: c35b840888

## 指示

【Claude作成】Claude Code 向け指示：prompt-audit の指摘3件と記事の策 (5)(6)(7) をガイド文書に入れる（docs と rules だけ）
Chat-Ref: CHAT-1218-BPR-04
マージ: 承認済み（チャットで。条件つき。条件は「止まる条件」のとおり）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-bpr-docs を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-bpr-docs の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-bpr-docs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
記事「Rethinking Claude Code best practices」の策のうち、文書で入れるものをまとめて入れる: prompt-audit（CHAT-1217-BPR-01 のログの `## 経過` 3(f)）の指摘 #2・#3・#6、(5) 差分テストを先に書かせる、(6) 自己レビューの nit の上限、(7) 繰り返す指摘をテストにする。あわせて CHAT-1217-BPR-01 が見つけた docs/notes/cloud-sessions.md の食い違い2点を直す。コード・hook・settings・ワークフローは変えない。

### 決定（2026-12-18、平野さん）
- prompt-audit の指摘9件の扱い（案A）:
  - 採る: #2（CLAUDE.md の太字を減らし、残すのは4か所）・#3（`.claude/rules/workflows.md` の消えたログの出典を消す）・#6（「賞賛・相槌は不要」の行を「読み手に要る事実と判断だけを最小限の語数で書く」に直す）
  - 今のまま: #7（「公開してよいか確認し」）・#8（サブエージェントの自己レビュー）・#9（rules の「元は CLAUDE.md…」）
  - 対象外: #1・#4・#5（`~/.claude/skills/session-start-hook`。クラウド環境が配る skill で mj のファイルではない）
  - #3・#6 だけ採る案B・9件とも見送る案C は採らない
- #2 は、太字と「必ず」の見直しを見送った決定（docs/decisions/operations.md の CHAT-1209-UHB-02 の節の B1）を置き換える。「必ず」の語は今回変えない
- #2 の外すトリガ: マージ後2週間、#176 のコメントと各ログの「判断が必要なこと」を数え、太字を外した規則の違反が増えていたら、その行だけ太字を戻す（確かめはチャット側がカレンダーに置く）
- この指示のマージは条件つきで承認する（案A。判断待ちで止める案B は採らない）
- CHAT-1218-BPR-03 のレビューの提案4件（案A）: (1) 30件で切るテストの境界・(2) `ls-files -z`・(3) skills.md の所要時間の値は、次のコードを変える指示（verify の skill の指示）に入れて直す。(4) `CLAUDE_PROJECT_DIR` が最上位でないときは直さず `簡略化:` のコメント1行を残す（4件とも issue に起票する案B・直さない案C は採らない）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が実物（origin/cloudflare の b078a3b0）で見たこと: CLAUDE.md は 21,803 バイト、docs/instruction-template.md は 12,032 バイト。未マージの work/ ブランチに、CLAUDE.md・`.claude/rules/`・docs/instruction-template.md・docs/notes/self-review.md・docs/notes/cloud-sessions.md を変えているものは無い（REST の compare。着手時に確かめ直す）。#304（月次運用チェックリスト）は open
- prompt-audit の報告の行番号（40・69・73・111 など）は 2026-12-17 の版のもの。行番号では探さず、下の中身で探す
- #2 で太字を残す4か所（チャット側の読み。実物の文と合わなければ止まる）:
  1. 「判断・作業の原則」の、セッションから到達できない領域の状態を「無い」と結論づけない、の行
  2. 「ブランチ運用」の、`cloudflare` は統合・デプロイ専用でセッションは直接 push しない、の行
  3. 「ブランチ運用」の、成果物の `cloudflare` へのマージは「マージ: 承認済み（チャットで）」があるときだけ、の行
  4. 「作業ログ」の、ログに個人情報・鍵やトークンの値・非公開の URL を書かない、の行
- #2 の直し方: 上の4か所のほかの `**` を外すだけで、文言・語順・句読点は変えない（1行の中に太字が複数あれば全部外す。4か所は今の太字の範囲のまま）。`.claude/rules/`・docs/handover.md・docs/notes/ の太字は今回変えない
- チャット側の案（文面は追記先の今の書き方に合わせて変えてよい。変えたら報告に書く）:
  - (5) docs/instruction-template.md の箇条書きに1項目: 生成物の形・判定・解析など挙動を変える指示では、手順の最初に「受け入れ条件を検査にして、直す前のコードで落ちることを見せる」を置き、変えてはいけない部分は「直す前後の出力を比べる（再生成の差分・保存した出力）」で確かめさせる。検査は少なく、外から見える結果で書かせる
  - (6) docs/notes/self-review.md「渡すもの」か「結果の扱い」に1行: レビューには、挙動についての指摘にファイルと行を添えさせ、書き方・好みの提案は最大5件にさせる
  - (7) #304 の本文に1項目: 月初に MCK のチャットから「前月のログの自己レビューの要修正と #176 のコメントを種類ごとに数え、2回以上出た種類をテスト・hook の候補として報告する」調べの指示を出す。docs/notes/self-review.md「収束」の最後の項（同じ種類の指摘が別の指示でも出たら層の候補を書く）に、月次で洗い出すことへの参照を1句足す
  - docs/notes/cloud-sessions.md「始め方」: 「アカウントにある環境はこれ1つ」を get_environment の実物（「Default」もある）に合わせる。「許可ルールは…読み込まれないのか適用されないのかは未確定」に、`claude -p` では「workspace has not been trusted」で `permissions.allow` が読み捨てられ、deny と hook は読まれた、という実測（CHAT-1217-BPR-01 のログの 2(c)）を足す（本体のセッションでは未確認のまま、と書く）
- 知見 → 選んだ層 → 理由:

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | CLAUDE.md は太字が44か所あり、強調が区別になっていない（prompt-audit #2） | CLAUDE.md（太字を外すだけ） | 規則は変えず、取り返しのつかない操作・外に出る操作の4か所だけ目立たせる。止めたい規則は hook・テストへ移している（Stop hook・deny は CHAT-1218-BPR-03 でマージ済み） |
  | rules が、消えたログを出典に挙げている（#3） | `.claude/rules/workflows.md` | `.claude/rules/guide-docs.md` の「出典としての Chat-Ref を書かない」と同じ理由（ログは定期削除で消える） |
  | 文体の禁止は、望む形を肯定文で書く方が今のモデルに合う（#6） | CLAUDE.md「コード規約」の1行 | 毎回要る規則なので CLAUDE.md に置いたまま、書き方だけ変える |
  | 実装の前に落ちる検査を書かせると、チャット側は検査だけを見ればよい（記事 6章） | docs/instruction-template.md（指示文の書き方） | 指示ごとにチャット側が書く事柄で、受け手側の規則（CLAUDE.md「判断・作業の原則」の #310 の行）は既にある |
  | 提案の数に上限が無いと、直しと再レビューが終わらない（記事 9章） | docs/notes/self-review.md | 自己レビューの手順の正はこの文書。往復2回の上限は既にあり、1回あたりの提案の数だけ足す |
  | 繰り返す指摘は、数週間ごとに洗い出してテスト・lint にする（記事 9章） | #304 の本文と self-review.md の参照 | 月次の確認の項目の正は #304。mj は PR を使わないので、材料はログと #176 |
  | クラウドの環境と allow の扱いの記述が実物と違う | docs/notes/cloud-sessions.md | 既存の記述の置き換え（規則は足さない） |

## 手順
1. 着手前の確かめ: (a) 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。(b) `git branch -r --no-merged origin/cloudflare` の各ブランチが、変えるファイルを変えていないかを確かめる。(c) #304 の state と本文、他セッションの着手中コメントを確かめ、着手中のコメントを書く（#304 の状態・ラベルは変えない。変えるのは本文の1項目だけ）。(d) 追記先（docs/instruction-template.md・docs/notes/self-review.md・docs/notes/cloud-sessions.md「始め方」・`.claude/rules/workflows.md`）の今の内容を読む。CHAT-1217-BPR-01 のログの `## 経過` 3(f) の prompt-audit の報告（#2・#3・#6 の編集案）を読む。
2. 文書を直す（ログとは別のコミット。決定は docs/decisions/operations.md に足し、CHAT-1209-UHB-02 の節の B1 には「置き換え: 2026-12-18（CHAT-1218-BPR-04）」を添える）:
   - CLAUDE.md: #2（太字）と #6（1行）
   - `.claude/rules/workflows.md`: #3（括弧の Chat-Ref 2か所を消す。文は変えない）
   - docs/instruction-template.md: (5)／docs/notes/self-review.md: (6) と (7) の参照／docs/notes/cloud-sessions.md: 食い違い2点
   - #304 の本文: (7) の1項目（本文の残りは変えない。コメントに Chat-Ref の行を書く）
3. 確かめ（結果を `## 経過` に書く）:
   - CLAUDE.md: 直す前後から `**` を全部消した文を比べ、違いが #6 の1行だけであること（`diff` の出力を書く）。太字の残りが4か所であること（残った行を引用する）。直す前後のバイト数
   - 4文書と rules のサイズ: `check-assets.yml` を作業ブランチで手動実行し、success と、警告が出ていないことを確かめる
   - CLAUDE.md・docs/handover.md を名指しする見出しの参照（ほかの文書・スクリプト・テスト）が切れていないこと（見出しは変えないので、変わっていないことを `git diff` で確かめる）

## 止まる条件
- 手順1 (a)(b) に当たる（未マージの work/ ブランチが、変えるファイルの同じ行・節を変えている。同じファイルの別の箇所の変更では止まらず、ログに書く）／#304 が closed・他セッションの着手中コメントがある（#304 の項目だけ外して進め、報告に書く）
- 太字を残す4か所が実物の文と合わない・該当の行が見つからない（太字は直さずに止まる）
- 追記先の今の記述と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張して報告に書く）
- マージの条件（1つでも満たさなければ、マージせずに判断待ちで止まる）:
  - 差分が CLAUDE.md・`.claude/rules/`・docs の下（docs/logs・docs/decisions を含む）だけ。範囲の外（スクリプト・hook・settings・ワークフロー）の食い違いは直さずに報告に書く
  - CLAUDE.md の変更が、`**` を外すことと #6 の1行だけ（`**` を消した文の比べで確かめる）
  - `check-assets.yml` の手動実行が success で、4文書・rules のサイズの警告が出ていない（警告が出たら、上限を上げず、足した分を docs/notes/ へ移す案を報告に書いて止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には、足した3つの規則（(5)(6)(7)）の文面をそのまま引用する（平野さんがマージの後に読むため）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-18）

- 0.: このログの「指示」欄の末尾は指示文の最後の行と一致
- 同じ Chat-Ref のコミット: `git log --all --grep='CHAT-1218-BPR-04'` は0件。`BPR` は CHAT-1217-BPR-01 からの系列（BPR-01〜03 の後。この指示は BPR-03 の続きではなく、BPR-01 の候補 (2)(5)(6)(7) を入れる新しい指示）ので識別子の重複の確認は当たらない
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 4行ともある
- 「マージ:」の行は「承認済み（チャットで。条件つき…）」。BPR-02・03 と同じく、決定欄に平野さんの承認（「この指示のマージは条件つきで承認する（案A）」）があるため #372 の例外と読んだ。変更はドキュメントのみなので、承認の行が無くてもマージしてよい範囲でもある
- ガイド文書に規則を足す指示の「知見 → 選んだ層 → 理由」の表: ある
- 指示文の issue: #304 は open（ラベル「分野: 整理・保守」）。最後のコメントは CHAT-1218-RDR-15 の完了の報告（17:36 UTC）で、ほかのセッションの着手中は無い
- 作業ブランチ: `git fetch --prune origin` の後、ローカル・リモートとも `work/1218-bpr-docs` は無い → `git checkout -b work/1218-bpr-docs origin/cloudflare`（c35b840888）
- 前提の数値: CLAUDE.md 21,803 バイト・docs/instruction-template.md 12,032 バイト（c35b840888 で同じ）

### 手順1

- (a) issue の検索（REST `search/issues`、`is:issue`。クローズ済みも含む）: 「prompt-audit」0件、「太字」8件（#628・#775・#426・#451・#475・#565・#514・#767。どれも別の主題）、「差分テスト」8件（#734・#564・#772 など。別の主題）、「nit」0件、「自己レビュー 上限」8件（#726・#734・#769 など。別の主題）、「繰り返す指摘」2件（#764・#13。別の主題）→ 止まらない
- (b) `git branch -r --no-merged origin/cloudflare` の各ブランチの `git diff --no-renames --name-only origin/cloudflare...<branch> -- CLAUDE.md .claude/rules docs/instruction-template.md docs/notes/self-review.md docs/notes/cloud-sessions.md docs/decisions/operations.md` はどれも空 → 止まらない
- (c) #304 に着手中のコメントを書いた（issuecomment-7825219804）
- (d) 追記先を読んだ: docs/instruction-template.md（箇条書きの全部。#310 にあたる項目は無い）、docs/notes/self-review.md（「渡すもの」「結果の扱い」「収束」）、docs/notes/cloud-sessions.md「始め方」、`.claude/rules/workflows.md`（`CHAT-0918-HT-06` が2か所）、CHAT-1217-BPR-01 のログ 3(f) の prompt-audit の編集案（#2: 40・69・73・111行の太字を残す、#3: 括弧の Chat-Ref 2か所、#6: 151行）。太字を残す4か所は、今の版でも 40・69・73・111 行で、指示文の4か所の文と合った

### 手順2（コミット f2cecb1571）

- CLAUDE.md: 40・69・73・111 行のほかの行の `**` をすべて外した（スクリプトで行ごとに `**` を消し、4行は触らない。4行の頭の文字列を確かめてから実行）。151 行を #6 の文に置き換えた
- `.claude/rules/workflows.md`: 「（CHAT-0918-HT-06）」「（CHAT-0918-HT-06/08）」を消した（文は変えていない）。`grep -n 'CHAT-' .claude/rules/*.md` は0件
- docs/instruction-template.md: (5) の1項目を「issue を変えない読むだけの指示でも…」の前に足した。チャット側の案の文面（足すと 12,513 バイトで警告域 12,288 を超える）を、警告域の内に収まるよう縮めた（下の「文面を変えたところ」）
- docs/notes/self-review.md: 「渡すもの」の観点の後に (6) の1文、「収束」の最後の項に「指示をまたいだ洗い出しは月次でも行う（#304 の (16)）」
- docs/notes/cloud-sessions.md「始め方」: 環境の行を list_environments・get_environment の実物（Default〈2026-11-04 作成〉と Claude-iPhone の2つ。このセッションは Claude-iPhone）に合わせた。allow の行の「読み込まれないのか適用されないのかは未確定」を、`claude -p` の実測（allow は「workspace has not been trusted」で読み捨て、deny と hook は効く）と「本体のセッションでは未確認」に置き換えた
- docs/decisions/operations.md: CHAT-1209-UHB-02 の節の B1 の行に「（B1 の太字は置き換え: 2026-12-18（CHAT-1218-BPR-04）。「必ず」は見送りのまま）」を添え、「## 2026-12-18（CHAT-1218-BPR-04）」を足した
- #304 の本文: (15) の後に (16) を足した（`gh api -X PATCH … -F body=@<ファイル>`。前後の本文の diff は (16) の4行の追加だけ、PATCH の後に読み直して一致）。完了のコメント（issuecomment-7825285097）に `Chat-Ref:` の行を書いた
- `python3 -m unittest discover -s scripts/tests` → `OK (skipped=1)`（ガイド文書を読むテストを含む）。`賞賛`・`相槌`・`アカウントにある環境`・`CHAT-0918-HT-06` を `scripts`・`.claude`・`.github` で grep して0件

文面を変えたところ（チャット側の案から）:

| 項目 | チャット側の案 | 入れた文 | 理由 |
|---|---|---|---|
| (5) | 生成物の形・判定・解析など挙動を変える指示では、手順の最初に「受け入れ条件を検査にして、直す前のコードで落ちることを見せる」を置き、変えてはいけない部分は「直す前後の出力を比べる（再生成の差分・保存した出力）」で確かめさせる。検査は少なく、外から見える結果で書かせる | 下の「## 報告」に引用 | そのままでは docs/instruction-template.md が 12,513 バイトになり警告域（12,288）を超えるため、意味を残して 12,284 バイトに縮めた（「再生成の差分・保存した出力」の例示を落とした） |
| (6) | レビューには、挙動についての指摘にファイルと行を添えさせ、書き方・好みの提案は最大5件にさせる | 「返させる形:」で始め、理由（提案の数に上限が無いと…）を添えた | 「渡すもの」の観点の続きとして読めるようにした |
| (7) | 月初に MCK のチャットから…調べの指示を出す | (16) として本文の書き方（見出し行＋字下げの項目）に合わせ、層を決めるのは平野さん・決めた日を添えた | #304 の他の項目と同じ形 |

### 手順3（確かめ）

CLAUDE.md の比べ（`diff <(sed 's/\*\*//g' <直す前>) <(sed 's/\*\*//g' CLAUDE.md)`）:

```
151c151
< - 人が読む文章（コメント、コミットメッセージ、応答）は最小限の語数で。賞賛・相槌は不要
---
> - 人が読む文章（コメント、コミットメッセージ、応答）は、読み手に要る事実と判断だけを最小限の語数で書く
```

残った太字（`grep -n '\*\*' CLAUDE.md`、4行）:

```
40:- **セッションから到達できない領域（Cloudflareダッシュボード、ブラウザでの本番の見え方など）の状態を、到達できないことを根拠に「無い」と結論づけない。**
69:- **`cloudflare`: 統合・デプロイ専用。セッションはここへ直接pushしない**（マージ＝本番反映）
73:- **成果物の`cloudflare`へのマージは、指示文に「マージ: 承認済み（チャットで）」があるときだけ行う。** 無ければ完了を報告し、判断待ちで止まる。
111:**ログに人の個人情報（氏名と結びついた属性など）・鍵やトークンの値・非公開の URL（Claude Code のセッション URL は可）を書かない。**
```

- 直す前後のバイト数: CLAUDE.md 21,803 → 21,667。docs/instruction-template.md 12,032 → 12,284。`.claude/rules/*.md` の合計 3,364。docs/handover.md 22,211・docs/notes/chat-side-operations.md 23,422（変えていない）
- 見出し: `git diff -U0` の CLAUDE.md・instruction-template・self-review・cloud-sessions・rules で `#` で始まる行の増減は0（見出しを名指しする参照は切れない）
- `check-assets.yml` の手動実行: run 50189067215（f2cecb1571。後はログだけ）→ success。「ガイド文書のサイズを確認」の出力: `CLAUDE.md: 21667 bytes (警告域 25600 / 上限 27648)`・`docs/handover.md: 22211 bytes`・`docs/notes/chat-side-operations.md: 23422 bytes`・`docs/instruction-template.md: 12284 bytes (警告域 12288 / 上限 14336)`・`.claude/rules/*.md の合計: 3364 bytes (警告域 8192 / 上限 10240)`。`::warning::` の行は無い。注記に「鍵の形（AKIA）を含むため mj-logs へ写さない: docs/notes/leak.md」の error が1件あるが、`docs/notes/leak.md` はリポジトリに無く、mj-logs への写し（`scripts/sync_guides.py`）の試験が作る擬似ファイルの出力（この変更と関係なく、run は success）
- 自己レビュー: 変更は docs と rules だけなので docs/notes/self-review.md「対象」の外（行っていない）

### マージ

- マージ前の再 fetch で origin/cloudflare が 4a91781423 に進んでいた → `git merge --no-edit origin/cloudflare`（衝突なし。取り込んだのは docs/logs の2ファイル）。merge のコミットにトレーラを付けて 8280e8a4a5
- 差分の範囲: `git diff --no-renames --name-only origin/cloudflare...HEAD` は `.claude/rules/workflows.md`・`CLAUDE.md`・`docs/decisions/operations.md`・`docs/instruction-template.md`・`docs/logs/CHAT-1218-BPR-04.md`・`docs/notes/cloud-sessions.md`・`docs/notes/self-review.md` だけ
- 再 fetch → `git merge-base --is-ancestor origin/cloudflare HEAD` 真 → `git push origin work/1218-bpr-docs:cloudflare` → `4a91781423..8280e8a4a5  work/1218-bpr-docs -> cloudflare`

## 報告

- 状態: 完了
- ブランチ: work/1218-bpr-docs
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1218-BPR-04.md
- 比較URL: https://github.com/retroeater/mj/compare/4a91781423...8280e8a4a5
- 確認用URL: なし
- マージ: 済み（`4a91781423..8280e8a4a5`）
- issue: #304（本文に (16) を足した。状態・ラベルは変えていない）
- 判断が必要なこと:
  - 足した規則の文面（そのまま引用）:
    - (5) docs/instruction-template.md: 「- 挙動（生成物・判定・解析）を変える指示は、最初に受け入れ条件を検査にし、直す前のコードで落ちると示させ、変えない所は前後の出力で比べる。検査は少なく外から見える結果で」
    - (6) docs/notes/self-review.md「渡すもの」: 「返させる形: 挙動についての指摘にはファイルと行を添えさせ、書き方・好みの提案は最大5件にさせる（提案の数に上限が無いと、直しと再レビューが終わらない）。」
    - (7) #304 の本文: 「- [ ] (16) 自己レビューの要修正と #176 のコメントから、繰り返す指摘を洗い出す」「  - 月初に MCK のチャットから Claude Code へ調べの指示を出す: 前月のログ（`## 経過` の自己レビューの表）の要修正と #176 のコメントを種類ごとに数え、2回以上出た種類をテスト・hook の候補として報告させる」「  - 候補をどの層（テスト・hook・文書）に入れるかは平野さんが決める（層を決める指示は知見→層→理由の表で作る。docs/notes/self-review.md「収束」）」「  - 2026-12-18 に月次の項目にした（記事「Rethinking Claude Code best practices」の策 (7)）」。docs/notes/self-review.md「収束」の最後の項の末尾: 「指示をまたいだ洗い出しは月次でも行う（#304 の (16)）」
  - (5) はチャット側の案のままでは docs/instruction-template.md が警告域（12,288 バイト）を超えるため、例示（「再生成の差分・保存した出力」）を落として縮めた（12,284 バイト）。今は警告域まで4バイトで、次に足す指示は先に docs/notes/ への移しが要る
  - (7) の材料の前月のログは、マージ後に寿命の片付け（docs/notes/branch-operations.md「作業ログの寿命」）で消えていることがある。月初の調べでは消えたログの読み方（git の履歴・mj-logs）を指示文に書く必要がありそう（未確認）
  - 「マージ:」の行の読み: BPR-02・03 と同じく #372 の例外と読んだ（変更はドキュメントのみでもある）
- 未確認の項目:
  - #2 の外すトリガ（マージ後2週間の違反の数え）はチャット側がカレンダーに置く（この指示では置いていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8400ea4d）: https://github.com/retroeater/mj-logs/tree/main/guide/8400ea4d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8400ea4d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8400ea4d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8400ea4d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8400ea4d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8400ea4d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8400ea4d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/702e871a.md

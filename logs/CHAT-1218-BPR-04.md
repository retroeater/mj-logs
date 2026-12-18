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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7137126c）: https://github.com/retroeater/mj-logs/tree/main/guide/7137126c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7137126c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7137126c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7137126c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7137126c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7137126c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7137126c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/702e871a.md

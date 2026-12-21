# CHAT-1221-BTS-02

- 着手日時: 2026-12-21
- 対象issue: #91
- ブランチ: work/1221-bts-rec
- 着手時HEAD: f8b5755998

## 指示

【Claude作成】Claude Code 向け指示：12/17 のボット急増の調べ（CHAT-1221-BTS-01）の結論を記録し、redirects.md の bot score の記述を実測に合わせて直す

Chat-Ref: CHAT-1221-BTS-02

マージ: 承認済み（チャットで。条件つき。下の「止まる条件」をすべて満たせばマージしてよい）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-bts-rec の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-bts-rec を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1221-BTS-01 の「判断が必要なこと」2件への平野さんの回答を記録する。あわせて、docs/notes/redirects.md の bot score の記述を実測に合わせて直し、#91 に結論をコメントする。試しのコードの入った work/1221-bts は使わず、cloudflare にも入れない。

### 決定（2026-12-21、平野さん）
- 2026-10-12（CHAT-1012-BOT-01）の「設定は変えない（Super Bot Fight Mode は #91 で却下したまま）」を続ける
- docs/notes/redirects.md「流入の測り方」の「Pro では bot score を使えない（「likely automated」は Pro では不可…）」を、実測（Pro でも GraphQL の `botManagementDecision` が `verified_bot`・`likely_human`・`likely_automated`・`automated`・`other` を返した）に合わせて、この指示で直す
- 12/17 に人の通信が減った理由の手がかり: 2026-12-15 12:00 JST の X の投稿（昇降級予測の公開の告知）の反響と思われる（平野さんの申告）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断（記録の文面の案。実物に合わせて言い回しは変えてよい）: 投稿で説明できるのは 12/15 の山（全体 91,800件、ふだんの日〈12/10〜14〉の約2倍）で、比べる日の平均とメールの「直近30日」を押し上げた。12/17 そのものはふだんの日の約半分（22,491件）で、時間ごとに見て途切れは無く、サイトが落ちた形ではない。割合の上昇は主に人の通信の差によるもので、実害が無いため、これ以上は追わない（数字は CHAT-1221-BTS-01 のログの「日ごとの件数」「時間ごとの件数」の表から。確かめて食い違えばログの値に合わせる）
- チャット側の判断: redirects.md の直しは、その記述（bot score が使えないという主張）だけにする。ボットの除外の仕方（`userAgent_notlike`）を `botManagementDecision` に切り替えるかはこの指示では決めず、変えない。切り替えの検討は RDR の系列（#568）の判断に任せる旨を記述の中か直後に1文添える
- docs/decisions/cloudflare.md には「## 2026-12-21（CHAT-1221-BTS-01、#91）」の節があり、「未決定: 2026-10-12（CHAT-1012-BOT-01）の『設定は変えない』を続けるか」の行がある（2026-12-21 にチャット側が mj-logs のガイドの写し b179dd8e で読んだ）

## 手順
1. 着手前の確かめ: CHAT-1221-BTS-01 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1221-BTS-02` を足す。docs/decisions/cloudflare.md の上の節と、docs/notes/redirects.md「流入の測り方」の「ボット:」の行の今の内容を読む（食い違えば止まる）。#91 の直近のコメントを読む
2. docs/decisions/cloudflare.md の CHAT-1221-BTS-01 の節の「未決定」の行を、上の決定（続ける）と結論（前提の文面の案）に置き換える。docs/notes/redirects.md の「ボット:」の行の bot score の主張だけを、実測の事実（日付と CHAT-1221-BTS-01 を出典に）に直す。#91 に、ログの `## 報告` の要約の段落と今日の決定を引用してコメントする（本文・状態・ラベルは変えない。クローズのまま）
3. 差分を確かめてマージする。マージした後、CHAT-1221-BTS-01 のログの状態を「完了」にし、「判断が必要なこと」を「なし（回答: CHAT-1221-BTS-02 で記録）」に直す

## 止まる条件
- 差分が docs/decisions/cloudflare.md・docs/notes/redirects.md・docs/logs の外に出る
- docs/notes/redirects.md の差分が「流入の測り方」の「ボット:」の行（と、その直後に添える1文）の外に出る、またはボットの除外の条件（除く UA の一覧）を変える
- 上の前提（decisions の「未決定」の行、redirects.md の記述）が今の内容と食い違う
- check-assets.yml の純増の検知が警告した（警告の内容をログに書いて止まる）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが docs/notes/redirects.md の同じ行、または docs/decisions/cloudflare.md の同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）。work/1221-bts（CHAT-1221-BTS-01 の試しのコード）は重なりの対象ではない
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-BTS-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1221-bts-rec
- ログ: https://github.com/retroeater/mj/blob/work/1221-bts-rec/docs/logs/CHAT-1221-BTS-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-bts-rec
- 確認用URL: なし
- マージ: 未
- issue: #91
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b179dd8e）: https://github.com/retroeater/mj-logs/tree/main/guide/b179dd8e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/559e40eb.md

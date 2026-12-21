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

### 着手前の確認

- 0. 「指示」欄の末尾の行は、指示文の最後の行と一致
- 同じ Chat-Ref のコミット: なし。`BTS` は CHAT-1221-BTS-01 の続き（最初の指示ではないので重複の確認の対象外）
- 指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: `work/1221-bts-rec` はローカル・リモートとも無く、`git checkout -b work/1221-bts-rec origin/cloudflare` で作った（着手時の HEAD f8b5755998）。ログを先に push した（63af49b52d）
- 指示文の issue の state: #91 は closed。記録だけの指示（docs と issue へのコメント。コード・生成物・ワークフロー・配信設定を変えない）なので、docs/notes/branch-operations.md「指示文の issue の state」の例外で進めた
- 「マージ: 承認済み（条件つき）」の範囲: docs/notes/branch-operations.md の2つの例外（pro/ の中だけの文言・見た目、`scripts/tests/` とコメントだけ）のどちらにも当たらない。ただし差分は docs だけで、CLAUDE.md「ブランチ運用」の「ドキュメントのみの変更は承認の行が無くてもマージしてよい」に当たるため、承認の行によらずマージできるとして止まらずに進めた（「未確認の項目」に書いた）
- 0章ゲート: 実装を含まないので対象外と読んだ
- 前提との照合（食い違いなし）:
  - docs/decisions/cloudflare.md の「## 2026-12-21（CHAT-1221-BTS-01、#91）」の節に「未決定: 2026-10-12（CHAT-1012-BOT-01）の「設定は変えない」を続けるか（この指示の報告で平野さんに伺う）」の行があった
  - docs/notes/redirects.md「流入の測り方」（130行〜）の「ボット:」の行（138行）は「Pro では bot score を使えない（「likely automated」は Pro では不可、Bot Analytics は Business 以上。公式「Bots — Pro」「Bot Analytics」）。代わりに …」だった（同じファイルの 165行の「ボット:」は「ics・RSS の取得回数」の節で、対象外）
  - 前提の数字を CHAT-1221-BTS-01 の「日ごとの件数」の表で確かめた: 12/10〜14 の全体は 45,402・39,663・49,798・45,335・39,270（平均 43,894）。12/15 は 91,800（約2.09倍）、12/17 は 22,491（約0.51倍）。「時間ごとの件数」の 12/17 の24時間はどれも0でない（最少 487）。前提の文面のとおり
- #91 の直近のコメントは CHAT-1221-BTS-01 の結果のコメント（2026-12-21T08:47:43Z）
- 未マージの work/ ブランチで docs/notes/redirects.md・docs/decisions/cloudflare.md を変えているもの: `origin/work/1221-bts`（docs/decisions/cloudflare.md に CHAT-1221-BTS-01 の節を足したもの。指示文で対象外。同じ内容は cloudflare に入っている）だけ

### 変えたこと（fdeb39f25d までの2コミット）

- docs/decisions/cloudflare.md の CHAT-1221-BTS-01 の節: 「未決定」の行を、決定（続ける）・結論（前提の文面の案のとおり）・redirects.md を直す決定の3行に置き換えた（3行足して1行消した）
- docs/notes/redirects.md の 138行: 「Pro では bot score を使えない（「likely automated」は Pro では不可、Bot Analytics は Business 以上。公式「Bots — Pro」「Bot Analytics」）。代わりに」を「Pro でも GraphQL の `botManagementDecision` は値を返す（2026-12-21 の実測で `verified_bot`・`likely_human`・`likely_automated`・`automated`・`other`。CHAT-1221-BTS-01。ダッシュボードの Bot Analytics は Business 以上〈公式「Bot Analytics」〉）。転送の集計では使っておらず、`botManagementDecision` に切り替えるかは RDR の系列（#568）で判断する。今は」に置き換えた。行のそれより後ろ（除く UA の一覧を含む）は変えていない（置き換えの前後で「代わりに」「今は」より後ろが一字一句同じことを `diff` で確かめた）。Bot Analytics が Business 以上という記述は bot score の主張と別なので残した
- docs/logs/CHAT-1221-BTS-01.md の `## 報告` の状態に「 / 続き: CHAT-1221-BTS-02」を足した（別のコミット）
- #91 に、CHAT-1221-BTS-01 のログの `## 報告` の要約の段落と今日の決定を引用してコメントした: https://github.com/retroeater/mj/issues/91#issuecomment-7909487333 （本文・状態〈closed〉・ラベル〈分野: セキュリティ〉は変えていない）

### マージ前の確かめ

- `git diff --numstat origin/cloudflare...HEAD`: docs/decisions/cloudflare.md 3/1・docs/notes/redirects.md 1/1・docs/logs/CHAT-1221-BTS-01.md 1/1・docs/logs/CHAT-1221-BTS-02.md（ログ）だけ
- 公開対象の検査（check-assets.yml）の手動実行: run 50783138914、success（docs/notes/ を変えたので省けない）。ログに `##[warning]` は0件。chat-side-operations.md は「比較元 f8b575599 から変わっていない」で、純増の警告は出ていない
- 自己レビュー（サブエージェント）は、docs だけの指示なので行わない（docs/notes/self-review.md「対象」）

### マージ

- push の直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真、`git diff --no-renames --name-only origin/cloudflare...HEAD` が docs/decisions/cloudflare.md・docs/logs/CHAT-1221-BTS-01.md・docs/logs/CHAT-1221-BTS-02.md・docs/notes/redirects.md だけであることを確かめた
- push の範囲: `f8b5755998..718d0e9e0a  work/1221-bts-rec -> cloudflare`
- マージの後、CHAT-1221-BTS-01 のログの状態を「完了」に、「判断が必要なこと」を「なし（回答: CHAT-1221-BTS-02 で記録）」にした（子の行は消した。内容は CHAT-1221-BTS-01 の経過と docs/decisions に残る）

## 報告

- 状態: 完了
- ブランチ: work/1221-bts-rec
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-BTS-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-bts-rec
- 確認用URL: なし
- マージ: 済（718d0e9e0a。fast-forward）
- issue: #91（結論のコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと: なし
- 未確認の項目:
  - 「マージ: 承認済み（条件つき）」は docs/notes/branch-operations.md の条件つきの例外（pro/ の文言・見た目、`scripts/tests/` とコメント）のどちらにも当たらなかった。差分が docs だけで、承認の行が無くてもマージしてよい変更だったため止まらずに進めた。ドキュメントだけの指示の「マージ:」の行は「ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい」（docs/notes/chat-side-operations.md の 2026-12-08 の例外）が合う
  - work/1221-bts（CHAT-1221-BTS-01 の試しのコード）は cloudflare にマージされないため、`git branch -r --no-merged origin/cloudflare` に残り、cleanup-branches.yml は消さない。消すかは平野さんの判断（Code は消さない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 09638234）: https://github.com/retroeater/mj-logs/tree/main/guide/09638234

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/09638234/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/09638234/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/09638234/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/09638234/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/09638234/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/09638234/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/559e40eb.md

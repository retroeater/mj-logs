# CHAT-1224-PCR-16

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1224-pcr
- 着手時HEAD: 9bfab67976

## 指示

【Claude作成】Claude Code 向け指示：docs/notes/security.md に脅威モデルの節を1つ足す

Chat-Ref: CHAT-1224-PCR-16

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-pcr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
何を守り、何を許容し、何を対象外にするかを `docs/notes/security.md` の1節にまとめ、レビューや実装のときに、このサイトに見合わない重い対策や指摘が出るのを減らす。

### 決定（2026-12-24、平野さん）
- 脅威モデルを短く書く。新しい文書は作らず、`docs/notes/security.md` に1節だけ足す
- サービスの提供元（Cloudflare・GitHub・Google・Anthropic）そのものが破られる場合は対象外にする。平野さんのアカウントの乗っ取り・鍵の漏えい・外部の部品（action・パッケージ）への混入・障害や事故からの復旧は、対象に残す
- 攻撃や大量のアクセスで、サイトや質問欄が一時的に使えなくなることは許容する（止まらないようにする対策をこれ以上足さず、止まったら気づいて戻す）。費用が上限を超えて増えること・ページの中身が書き換えられること・データが消えて戻せなくなることは許容しない。今ある Rate limiting などの設定は残す
- この変更は、次をすべて満たせば Code が cloudflare へマージしてよい: 変わるのが `docs/notes/security.md`・`docs/notes/self-review.md`・`docs/decisions/security.md` と作業ログだけ／「許容するもの」の全項目に元の決定の節が添えてある／今ある決定と食い違わない

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 節は20行ほど。置き場所は「点検の観点」の前を案とする。書くことは次の5つ
  - 守るもの: 鍵と費用、本番のページの中身、非公開の情報、データを戻せること
  - 想定する相手と入口: 不特定の第三者とボット（質問欄・計測の受け口）、外部の文章に混ぜた指示、外部の部品への混入、アカウントの乗っ取り、エージェントの誤操作。点検の細目は「点検の観点」を指し、書き写さない
  - 許容するもの: 上の決定の一時的な停止と、docs/decisions に既にある「直さない」「見送り」「受容」の決定。1件1行で、元の決定のファイルと節を添える
  - 対象外: 上の決定の、提供元そのものの侵害
  - 使い方: 許容・対象外に当たる指摘は「意図どおり」とし、該当する決定を示す。その決定の前提が変わっていれば、当てはめずに指摘として残す
- チャット側の判断: `docs/notes/self-review.md` の「点検の観点」を指す行に、この節も見るよう足す
- この指示文とログは public の mj-logs に写る。`docs/notes/security.md` と `docs/decisions/` は写らない。許容するものの具体的な中身は文書にだけ書き、ログには件数と節の名前だけを書く
- 過剰な指摘が実際に何件あったかは確かめていない

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 何を守り何を許容するかが、決定の記録に散らばっていて、1か所で読めない | ガイド文（`docs/notes/security.md` の1節） | 指摘がサイトに見合うかは読み手の判断で、テストや hook では確かめられない |
| 自己レビューが見る先に、許容するものが入っていない | ガイド文（`docs/notes/self-review.md` の今ある行への追記） | レビューする側が読む場所に無いと使われない。新しい行は足さずに済む |

## 手順
1. 同じ論点の issue を、閉じたものも含めて探し、open があれば止まって報告する。`docs/notes/security.md`・`docs/notes/self-review.md` の今の内容と、docs/decisions 全体の「直さない」「見送り」「受容」のうちセキュリティに関わる決定を読む。後の決定で置き換わったものは除く。
2. `docs/notes/security.md` に節を足し、`docs/notes/self-review.md` の行を直す。`docs/decisions/security.md` に今日の決定を記録する。
3. 文脈を持たないサブエージェントに差分を1回読ませる。見るのは、許容するものの各行が元の決定と合っているか、許容の範囲が決定より広がっていないか、今ある記述と食い違わないか。結果の扱いは `docs/notes/self-review.md` のとおり。

## 止まる条件
- 同じ論点の open の issue がある、または `docs/notes/security.md` に同じ趣旨の節が既にある
- 今ある決定同士、または今日の決定と今ある決定が食い違い、どちらが正か平野さんの判断が要る
- 許容するものに入れたいが、元の決定が見つからない項目がある（その項目は書かずに進め、`## 報告` の「未確認の項目」に件数だけを書く。これだけでは止まらない）
- 差分が、上の3つの文書と作業ログの外に出る。範囲の外（スクリプト・hook・ワークフロー・ほかの文書）の食い違いは直さずに報告に書き、範囲の内の直しは「マージ:」の行のとおり進める
- 未マージの work/ ブランチが、`docs/notes/security.md` の足す場所か `docs/notes/self-review.md` の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所の節の名前をログに書く。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- レビューの要修正が残っている
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-PCR-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1224-pcr
- ログ: https://github.com/retroeater/mj/blob/work/1224-pcr/docs/logs/CHAT-1224-PCR-16.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1224-pcr
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8b65b25d）: https://github.com/retroeater/mj-logs/tree/main/guide/8b65b25d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/989bb792.md

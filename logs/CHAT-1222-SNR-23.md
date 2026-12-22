# CHAT-1222-SNR-23

- 着手日時: 2026-12-22
- 対象issue: #792・#797
- ブランチ: work/1222-snr-page（CHAT-1222-SNR-22 の続き）
- 着手時HEAD: da43c43c5a

## 指示

【Claude作成】Claude Code 向け指示：/pro/sns/ のページを実際のデータで作り、残りの条件を確かめて未公開のままマージする（CHAT-1222-SNR-22 の続き、#792）

Chat-Ref: CHAT-1222-SNR-23

マージ: 承認済み（チャットで）。下の「決定」のマージの条件 (1)〜(6) をすべて満たしたときだけ。1つでも満たさなければマージせずに判断待ちで止まる

貼る時機: いつでも（CHAT-1222-SNR-22 の判断待ちの後。同じセッションの続きでよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-snr-page の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1222-snr-page を続けて使う（CHAT-1222-SNR-22 で作ったページを入れるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SNR-22 で作ったページを実際のデータで生成し、残っていた条件 (4)(6) を確かめ、未公開（noindex・リンクなし）のまま本番に入れる。

### 決定（2026-12-22、平野さん。CHAT-1222-SNR-22 の判断待ちへの回答）
- 【5】X数値のフィルタは、平野さんが削除した（申告）
- 在籍者でいちばん長い 11 字の名前（1人）が、360px の幅で2行になるのは認める
- マージの条件（CHAT-1222-SNR-22 の決定に、上の例外を足したもの）: (1) テストがすべて通る (2) 新しいページのほかに、既存のページの表示が変わらない (3) 全ページに noindex が付き、メニュー・サイトマップ・`llms.txt`・既存のページのどこにも載っていない (4) ページに出る数値が、決めた上位の人の分だけ（全員分の値がファイルに入っていない） (5) 360px の幅で、はみ出しや折り返しがない（11 字の名前の1人を除く） (6) 「ランキングに載せない」の印の人と、非公開などで値の無い人が出ない

### 前提（チャット側。平野さんの決定ではない）
- X のロゴは、未公開のあいだは「出さない」のままにする。要否は公開（#797）の前に平野さんに伺う。#797 の公開の条件に「X のロゴの要否の決定」と「ページの名前などの仮置きの確定」を足す
- 続きの指示の本数への回答: SNR-08 から数えて9本目だが、この指示は SNR-22 の残りの確かめとマージだけなので、進め方は変えない
- コードの直しは、実際のデータで見つかった不具合と、条件を満たすための最小の直しだけにする。直したら、その差分を自己レビューさせてからマージする（docs/notes/self-review.md の上限の内）

## 手順
1. SNR-22 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1222-SNR-23` を足す。#792 の state と着手中のコメントを確かめ、着手のコメントを書く
2. `regenerate-page.yml` を作業ブランチの ref・`target_page: pro_sns` で手動実行し、10ページを実際のデータで作る。スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。次を確かめて、件数だけをログに書く
   - 【5】の値の行の数、部門ごと・区分ごとに載った人数、同率で上限を超えた部門とその人数
   - 条件 (4): 上位に入らない人の値が、生成したファイルのどれにも無い
   - 条件 (6): 印の人・値の無い人・X が【2】と違う人が出ていない
   - 開設30日未満の人が「1日あたりのポスト数」の上位20位に入る人数
   - 継続期間のページと入口の欄が、仮の文になっている（「最新のポストの日時」は 1/1 の月次まで無い）
3. 実際のデータのページを、360px と PC（1920×1080 を含む）の明・暗で見る（条件 (5)。写真の無い人・いちばん長い @ID・桁の大きい値の行を含む）
4. `target_page: all`・dry_run・`compare_ref origin/cloudflare` で既存のページの差を確かめる（条件 (2)）。マージの条件を1つずつ確かめてログに書き、すべて満たせばマージする
5. マージの後、本番の10ページが 200・noindex で開くこと、`/pro/sns` の末尾スラッシュなしの転送、既存の `/pro/` と個別ページ1つが今までどおり開くことを `curl` で確かめる（UA に `mj-internal` を含める）。#797 の公開の条件を足し、#792 にコメントする（どちらも閉じない）。docs/decisions/sns.md に決定を記録する

## 止まる条件
- 【5】にまだ隠れた行があり、生成が止まる（行数を書いて止まる。読み方を変えて避けない）
- 【5】の値の行が 800〜900人の外
- #792 か #797 が閉じている、または他のセッションの着手中のコメントがある
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- マージの条件 (1)〜(6) のどれかを満たさない（マージせずに止まる）。(2) は、シートの変化・日付の変化で説明できる既存のページの差分なら止まらず、理由をログに書く。それ以外の既存のページの差分が1件でもあれば止まる
- ワークフロー・`_headers`・新しい依存の変更や、X API の呼び出しが要ると分かった
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。X の数値と、順位に並んだ名前・@ID は、ログ・issue・コミットメッセージに書かない（件数だけにする。画面の写真もログに載せない）
- 報告の「確認用URL」には、本番の10ページをパスだけで書く
- マージは冒頭の「マージ:」の行のとおり
- 待機の上限は、全ページの再生成と比べを待つ分に限り、合計45分まで延ばしてよい
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-23.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 93ca0579）: https://github.com/retroeater/mj-logs/tree/main/guide/93ca0579

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

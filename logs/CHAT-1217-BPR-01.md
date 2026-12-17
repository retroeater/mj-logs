# CHAT-1217-BPR-01

- 着手日時: 2026-12-17
- 対象issue: なし
- ブランチ: work/1217-bpr
- 着手時HEAD: cd3c23a

## 指示

【Claude作成】Claude Code 向け指示：記事「Rethinking Claude Code best practices」の策を入れる前の診断（実測と読み取りだけ。設定・コードは変えない）
Chat-Ref: CHAT-1217-BPR-01
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1217-bpr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-bpr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1217-bpr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
記事 https://claude.dev/blog/rethinking-claude-code-best-practices/ の策（Stop hook・permissions.deny・prompt-audit・ruleset など）を mj に入れるかを決めるため、クラウドセッションで効くか・どれだけ時間がかかるかを先に実測する。この指示では何も入れない（変わるのは docs/logs と docs/decisions だけ）。

### 決定（2026-12-17、平野さん）
- 記事のベストプラクティスは可能な限り採り入れる方向で進める
- 進め方は案A（新しい系列で「診断だけ」の指示を1本出し、実測の結果を見てから実装の指示を作る）。先に順に実装する案B は採らない

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 候補は次の8件と、調べてから決める3件（採否は未決定。この指示の結果を見て平野さんに伺う）
  - 採る候補: (1) Stop hook でテストを回す (2) `/doctor prompt-audit` (3) `permissions.deny` を mj-git-guard の2枚目の壁にする (4) verify の skill (5) 差分テストを先に書かせる (6) 自己レビューに nit の上限 (7) 繰り返す指摘をテストにする (8) 環境の許可ホストの棚卸し
  - 調べてから: `cloudflare` ブランチの ruleset（check-assets を必須に）／`.claude/hooks/**`・`.claude/settings*.json` への Edit の deny／クラウドセッションで deny が読まれるか
- チャット側が実物（origin/cloudflare の cd3c23a）で見たこと:
  - `.claude/settings.json` は `permissions.allow` 2行・`hooks.PreToolUse`（mj-git-guard、`onFailure: block`）・`language` だけで、`permissions.deny` と `hooks.Stop` は無い
  - `.claude/hooks/mj-git-guard.py` の checkout の判定は末尾の引数が `.` のときだけで、`git restore` と `git checkout -- <パス>` の判定は無い
  - `python3 -m unittest discover -s scripts/tests` はチャット側のコンテナで約60秒（鍵なし。クラウドセッションでの値は要確認）
  - docs/decisions・docs/notes に「Stop hook」「REVIEW.md」「CODEOWNERS」「prompt-audit」の語は無い（既決との重なりは、太字と「必ず」の見直しを見送った CHAT-1209-UHB-02 の B1 だけ）
- 記事の記述（WebFetch の要約。原文は手順1で確かめる）: Stop hook は終了コード 0 で停止・2 で続行・そのほかは hook の故障扱い／deny rule に一致すると分類器は呼ばれない／クラウドの thread は deny rule と hook を読まない／`~/.claude/settings.json` はクラウドに届かない
- 変えるファイルは docs/logs と docs/decisions だけなので、未マージの work/ ブランチとの重なりは見ていない
- 試しのための `.claude/settings.json`・hook・スクリプトの変更は、作業ツリーか一時ディレクトリ（`claude -p` を使うならその中）だけで行い、コミットしない。試しが済んだら元に戻し、`git status` が docs/logs と docs/decisions だけであることを確かめる

## 手順
1. 記事の原文を読み（`claude.dev` は環境の許可ホストにある〈要確認〉。読めなければその旨を書いて進む）、上の「記事の記述」4点が原文と合うかをログに書く。食い違いは報告の「判断が必要なこと」に書く（止まらない）。
2. 実測（結果はすべて `## 経過` に表で書く。数だけでなく、打ったコマンドと出力の要の行も）:
   - (a) テストの所要時間: `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` をそれぞれ3回。鍵が無くて skip・失敗になる本数も書く
   - (b) Stop hook: クラウドセッションで `hooks.Stop` が動くか。終了コード 2 で続行するか・0 で止まるか・1 のときの動き・`onFailure` の効き方・3回で打ち切るスクリプトが打ち切れるか。試しの hook は害の無いもの（ファイルの有無を見るだけ等）にし、テストは回さない
   - (c) `permissions.deny`: クラウドセッションで効くか。試しのルールは害の無い目印（例: `Bash(echo mj-deny-probe*)`、試し用の空ファイルへの `Read`・`Edit`）にする。効いたときは、分類器より先に止まったと言える根拠（出た文言）も書く。docs/notes/cloud-sessions.md「始め方」の「許可ルールは auto モードの分類器の拒否を防がない」と比べて書く
   - (d) 記事の deny の9本（`Read(/.env)`・`Read(/.env.local)`・`Bash(git * --hard*)`・`Bash(git checkout -- *)`・`Bash(git stash drop *)`・`Bash(git clean *)`・`Bash(git restore *)`・`Bash(gh pr merge *)`・`Bash(gh api *merge*)`）と mj-git-guard の表を突き合わせ、mj-git-guard に無いものを挙げる。それぞれ、docs/notes/branch-operations.md「未コミットの変更を戻すとき」などの今の手順が使っているか（入れると手順が止まるか）を、文書の節の名前を添えて書く
3. 読み取りだけの確かめ（同じく `## 経過` に書く）:
   - (e) `cloudflare` ブランチの保護: REST の GET（`repos/retroeater/mj/rulesets`・`repos/retroeater/mj/branches/cloudflare/protection`）の応答（状態コードと要の文言）。プランの制約で使えないなら、その文言。`cloudflare` へ push する主体（セッション・Actions の bot の `chore: regenerate`・mj-logs の同期など）を、ワークフローの実物から一覧にする。作成・変更はしない
   - (f) `/doctor prompt-audit`・`/context` がこのセッションから実行できるか。できれば出力の全文（個人情報・鍵・非公開の URL を除く）を書く。できなければ、平野さんがセッションの画面で打つ手順を報告に書く。あわせて CLAUDE.md・docs/handover.md の太字（`**`）の行の数と「必ず」の数を書く
   - (g) 環境「Claude-iPhone」の許可するホスト（get_environment。使えなければ docs/notes/cloud-sessions.md「ネットワーク」の一覧）を全件の表にし、ホストごとに、今のスクリプト・ワークフロー・文書の手順が使っているか（参照するファイル名）を書く。変更はしない
4. 報告の「判断が必要なこと」に、候補 (1)〜(8) と調べてからの3件のそれぞれについて「実測の結果／入れられるか／入れるときの注意」を1行ずつ書く（採否は書かない。決めるのは平野さん）。指示の「決定」節を docs/decisions/operations.md に足す。

## 止まる条件
- 試しの変更（`.claude/` の下・スクリプト）をコミットしないと確かめられない項目がある（その項目は確かめずに「未確認の項目」へ回し、理由を書いて次へ進む。全項目がそうなら止まる）
- 試しの hook・deny がこのセッションの通常の作業（ログの push など）を止めた（すぐ元に戻し、戻せなければ止まって報告する）
- 分類器に拒否された項目は、別の手段を試さずに拒否の文言をログに書いて次の項目へ進む（docs/notes/cloud-sessions.md「作業ブランチの用意」。作業ブランチの用意・ログの push が拒否されたときは止まる）
- 最後の `git status`・`git diff --stat origin/cloudflare` が docs/logs と docs/decisions 以外を含む（マージせずに止まる）
- issue は起票・変更しない。起票が要ると考えたら「判断が必要なこと」に書く

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-BPR-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cd3c23a2）: https://github.com/retroeater/mj-logs/tree/main/guide/cd3c23a2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/cd3c23a2.md

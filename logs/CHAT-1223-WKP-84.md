# CHAT-1223-WKP-84

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-wkp-checkout
- 着手時HEAD: e8a13770f7

## 指示

【Claude作成】Claude Code 向け指示：ページの再生成とサイトマップの同期で、チェックアウトを軽くする（古い版の中身を取らない）

Chat-Ref: CHAT-1223-WKP-84

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-wkp-checkout を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-wkp-checkout の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-wkp-checkout を使う（origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
ページの再生成は、毎回リポジトリの全履歴を中身ごと取っていて、チェックアウトだけで約35秒かかる。履歴の一覧だけを取る形（部分クローン）にして、課金の分とマージ後の待ちを減らす（#564）。

### 決定（平野さん）
- 2026-12-23: 再生成のチェックアウトを軽くする案を採り、WKP の系列で行う（docs/decisions/automation.md の CHAT-1223-WKP-81 の節の「検討: 8 再生成のチェックアウトを部分クローンに」を置き換える）
- 2026-12-22: サイトマップの同期の空振りを減らす案を採る（同じ節の改善案20個への回答の15）

### 前提（チャット側。平野さんの決定ではない）
- 実測（REST。2026-12-21 以降の `regenerate-page.yml` の成功54回）: 段「リポジトリをチェックアウト」は中央値 35秒・最大 52秒。同じ全履歴でも `filter: blob:none` を付けた `check-assets.yml` は中央値 10秒・最大 17秒（58回）。`regenerate-page.yml` の実行は 12/15〜21 に129回（ほかに毎朝の運行などからの呼び出し）、`regenerate-sitemap.yml` は24回
- 見込み: 1回 約25秒、月 約 $1〜2（チャット側の概算）
- 今の作り（2026-12-23 に cloudflare で読んだ）:
  - `regenerate-page.yml` のジョブ `regenerate`: `fetch-depth: 0`・`persist-credentials: false`。履歴を使うのは、push の範囲の `git diff --name-only "$BEFORE" "$AFTER"`、`scripts/update_sitemap_lastmod.py --from-git` の `git log --name-only --no-renames`、`compare_ref` の `git worktree add`、push が拒否されたときの `git pull --rebase --autostash`（この段だけ資格情報を渡す）
  - `regenerate-sitemap.yml` のジョブ `sync`（`ubuntu-slim`）: `fetch-depth: 0` で資格情報は残る。`regenerate-page.yml` も起動する push かの判定は、チェックアウトと Python の用意の後にある
- 気をつける所（チャット側の見立て。実物で確かめる）:
  - 資格情報を残さないジョブでは、足りない中身を後から取りに行けず失敗する。`git diff --name-only` は名前の変更の判定（rename の検出）で古い中身を読むことがあるので、`--no-renames` を付ける形が考えられる（消したファイルと足したファイルの両方が出るので、対象が減ることは無い見込み）
  - `git worktree add` で `compare_ref` を展開するには、そのコミットの中身が要る。資格情報を渡して先に取る・その段だけ渡す、などの形を選ぶ。`persist-credentials: false` の決まり（#668）は崩さない（pip で入れたもの・生成の処理からトークンに届かない）
  - `fetch-redirect-counts.yml` には「blob:none にしない（commit-push の rebase が資格情報の無いまま中身を取りに行くため）」のコメントがある。再生成の rebase は資格情報を `-c` で渡しているが、子の処理まで届くかを確かめる
  - lastmod の導出が古い中身を読まないこと（読むなら結果が変わるか、失敗しうる）
- サイトマップの同期の空振りは、チェックアウトが軽くなって1分以内に収まれば、それ以上の仕組みは足さない（1回 $0.002 で、件数も少ない）。収まらなければ、任せる判定を Python の用意の前に移すなど、小さい直しだけを足す
- check-assets を60秒以内にする案は CHAT-1223-GHF-01（work/1223-ghf-check）が作業中なので、この指示では触らない

## 手順
1. 上の「今の作り」を実物で確かめ、食い違えば止まる。2つのワークフローのチェックアウトに `filter: blob:none` を付け、古い中身が要る所を直す。上の「気をつける所」を1つずつ、部分クローンの手元（資格情報なし）で確かめ、結果をログに表で書く。rebase の経路は、手元の仮のリポジトリでほかの push と競合させて確かめる
2. 作業ブランチで `regenerate-page.yml` を手動実行する: (a) `dry_run`・`compare_ref` を origin/cloudflare にして全ページ（`all`）を1回。生成物の違いが0件で、sitemap の lastmod も変わらないこと (b) `dry_run` なしで、差分の出ない小さいページ1つ。`regenerate-sitemap.yml` も1回動かす（どちらもコミットが出たら中身をログに書く。作業ブランチに生成物のコミットが残ったら、マージの前に取り除く方法を報告して止まる）。直す前と後の、チェックアウトの段とジョブの所要を表にする
3. push で起動する経路（`BEFORE`..`AFTER`）は作業ブランチの手動実行では通らないので、直近の cloudflare の push 3つの範囲で、直す前の全履歴と部分クローンの両方から「変わったファイル → 対象ページ」を出し、対象が同じか多いことを確かめる。説明のコメントと docs/notes（`git grep` で出た所）を直し、決定を docs/decisions/automation.md に書いて置き換えた行に印を付ける

## 止まる条件
- #564 に他セッションの着手中コメントがある（check-assets の所要を扱う CHAT-1223-GHF-01 は除く）
- 未マージの work/ ブランチが、2つのワークフローの同じ段か `scripts/update_sitemap_lastmod.py` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 生成物か sitemap の lastmod に、このコードの変更による違いが出る
- トークンを、pip・生成の処理から届く所に残さないと動かない（`regenerate-page.yml` を外し、`regenerate-sitemap.yml` だけで進めてよい。外した理由を報告に書く）
- チェックアウトの段が10秒以上縮まない（入れずに、測った値を報告に書いて止まる）
- 差分が、`.github/workflows/regenerate-page.yml`・`.github/workflows/regenerate-sitemap.yml`・`scripts/update_sitemap_lastmod.py`・`scripts/tests/`・docs/notes・docs/decisions・docs/logs の外に出る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- 外のサイト・API への一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。直す前と後のチェックアウトの所要と、戻し方（どの行を消せば元に戻るか）を書く
- マージは冒頭の「マージ:」の行のとおり。マージの後に最初に cloudflare で動いた `regenerate-page.yml`（push の経路）の結果を見て書く（15分で動かなければ「未確認の項目」に回す）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-84.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e8a13770）: https://github.com/retroeater/mj-logs/tree/main/guide/e8a13770

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/31e1216a.md

# Claude Code の skill と git の hook

mj で使う skill と hook の置き場所・入れ方・更新方法。実測は 2026-09-29（Claude Code 2.1.284、クラウドセッション）。
環境は変わるため、記述と食い違ったら実測を優先する（CLAUDE.md「判断・作業の原則」）。

## 入れている skill

すべてリポジトリの `.claude/skills/<skill名>/` に置く（取得したものは複写。mj の skill は plugin で入れない。下の「plugin の扱い」）。

| skill | 呼び出し | モデルが自動で使うか | 出典 |
|---|---|---|---|
| grill-me | `/grill-me` | 使わない（`disable-model-invocation: true`） | mattpocock/skills |
| grill-with-docs | `/grill-with-docs` | 使わない（同上） | mattpocock/skills |
| grilling | `/grilling` | 使う | mattpocock/skills |
| domain-modeling | `/domain-modeling` | 使う | mattpocock/skills |
| writing-for-agents | `/writing-for-agents` | 使う（CLAUDE.md・skill の編集で発火し得る） | mattpocock/skills |
| cloudflare | `/cloudflare` | 使う | cloudflare/skills |
| verifier-mj | `/verifier-mj`、組み込みの `/verify` からも読まれる | 使う（見た目・動き・生成物・Worker を変えた指示の確かめ） | mj で作成 |

- `grill-me` は「Skill ツールで `grilling` を呼ぶ」、`grill-with-docs` は「`grilling` と `domain-modeling` を呼ぶ」だけの skill。
  接頭辞なしの名前で呼ぶので、複写した名前のまま通る
- `domain-modeling`（`grill-with-docs` からも呼ばれる）は `CONTEXT.md` と `docs/adr/` を作る前提で書かれているが、mj では作らない。用語は `docs/notes/glossary.md`、決定は `docs/decisions/<分野>.md` に書くよう、SKILL.md に一段落を足した（下の「変更点」）
- `cloudflare` は同じリポジトリの別の skill（`wrangler`・`workers-best-practices`・`nextjs-on-cloudflare` など）を名前やリンクで挙げるが、
  複写していない。SKILL.md 自身が「別の skill が無ければ公式ドキュメントを使う」としている（`../nextjs-on-cloudflare/SKILL.md` へのリンクは切れる）
- `verifier-mj` は確かめ方の文書の節への入口だけを持つ（手順の正は各文書）。名前を `verify` にしないのは、組み込みの `/verify`（Claude Code 2.1.352。変更を実物で動かして確かめる skill で、`verifier-*`・`run-*` の skill を探して使う）を上書きするため。
  2026-12-18 に一時リポジトリで確かめた: `.claude/skills/verify/` を置くと `/verify` はその skill だけを動かし、`.claude/skills/verifier-mj/` なら組み込みの `/verify` がそれを読んで使った（CHAT-1218-BPR-05）

## 出典・ライセンス・取得時の版

| 取得元 | ライセンス | 取得時の sha |
|---|---|---|
| https://github.com/mattpocock/skills （公式マーケットプレイスの `mattpocock-skills` 1.2.3） | MIT | c55ee46073ed923f86ce59a5eb3b6d895095d1b7 |
| https://github.com/cloudflare/skills （公式マーケットプレイスの `cloudflare` 1.0.0） | Apache-2.0 | b052c32bab7dd493513260228a36c88294f343f1 |
| mj で作成（`verifier-mj`） | このリポジトリと同じ | — |

- どちらも複写・改変・再配布を許す。条件（MIT は著作権表示と許諾文、Apache-2.0 はライセンス文の同梱と変更の明示）を満たすため、
  各 skill のディレクトリに取得元の `LICENSE` を置いた。cloudflare/skills に `NOTICE` は無い
- 変更点: 各 skill の `agents/openai.yaml`（Claude Code では使わない別ツール向けの設定）を除いた。SKILL.md は次の2つだけを直し、ほかは取得時のまま
  - `domain-modeling`: 用語と決定の書く先を mj の文書にし、`CONTEXT.md`・`docs/adr/` を作らないとする一段落を足した（リポジトリの最上位は公開されるので、`CONTEXT.md` を作ると公開されるため）
  - `grilling`: 事実の確かめは自分で行い、サブエージェントは多くのファイルにわたる広い検索だけに使うとした（元の文は、1ファイルで分かる事実にもサブエージェントを使わせるため）

## 更新するとき

自動では更新しない。必要になったら手で入れ直し、上の表の sha を書き換える（mj で作成した skill は、リポジトリで直接直す）。

1. 一時的に plugin として取得する（`~/.claude` はセッションごとに消えるので user スコープでよい）:
   `claude plugin marketplace add anthropics/claude-plugins-official` のうえ `claude plugin install mattpocock-skills@claude-plugins-official`（cloudflare も同様）
2. 取得物 `~/.claude/plugins/cache/claude-plugins-official/<plugin>/<版>/skills/...` から `.claude/skills/<skill名>/` へ複写し、
   `agents/` を除き、`LICENSE` を置く。sha は `~/.claude/plugins/installed_plugins.json` の `gitCommitSha`
3. `claude plugin uninstall ...` と `claude plugin marketplace remove claude-plugins-official` で外す
4. 差分を確かめ、上の「変更点」の2つの直しを入れ直してからコミットする。skill 同士の呼び出し（`grill-me` → `grilling` など）が変わっていないかを見る

skill を追加するときも同じ手順。追加すると description が毎セッション読み込まれる（下の「コンテキストの負荷」）。

## plugin の扱い

claude.ai のアカウントで追加した plugin は、クラウドセッションに `~/.claude/plugins/synced/` として同期されて使える
（`claude plugin list` の「Synced from claude.ai」に `Status: √ loaded` で出る。2026-10-20、Claude Code 2.1.304）。
アカウントから外した plugin は、同じセッションの途中でも同期先から消え、`claude plugin list` に出なくなった（同日）。
セッションの画面の `/plugin` は「この環境ではプラグインをご利用いただけません」と出る（平野さんの申告）が、同期された plugin は動く。
どの plugin が入るかはアカウント側で決まり、リポジトリからは決められないため、mj の規則・手順は plugin が無くても回るように書く。
アカウントに残している plugin は security-guidance（編集ごとのパターン照合）と claude-security（深い診断、回し方は docs/notes/security.md）の2件（2026-11-03）。採否の経緯は docs/decisions/operations.md（2026-10-20・2026-11-03）。
外した plugin のうち、claude-md-management は年数回の CLAUDE.md の監査のとき、frontend-design はトップの作り直し（#101）のように方向性を決めるときの比較ページの案出しにだけ、入れ直して使う。
code-review・code-simplifier・claude-code-setup は入れ直す予定が無い

- マーケットプレイスから project スコープで入れる方法（2026-09-29 に試した）は、本体が `~/.claude/plugins/cache/` に置かれ、
  `~/.claude` が起動のたびに作り直されるため毎セッション入れ直しが要る（`.claude/settings.json` の `enabledPlugins` を宣言しても、
  空の HOME の `claude -p` では入らなかった）。mj の skill はリポジトリへの複写で持つ（アカウントに依らず残る）
- plugin は要らない skill もまとめて入る（`mattpocock-skills` は25本、`code-review`・`triage` など組み込みや mj の運用と重なるものを含む。`cloudflare` は14本）
- `cloudflare` plugin は MCP サーバ `https://mcp.cloudflare.com/mcp` を持つ。認証すればデプロイ系の操作に届き得るため、
  「`wrangler deploy` しない」（CLAUDE.md「禁止事項」）の趣旨から持ち込まない。複写した `cloudflare` skill に MCP の設定は含まれない
- `/setup-matt-pocock-skills` は実行しない。CLAUDE.md への `## Agent skills` 節の追記と `docs/agents/` の作成を前提にしており、
  トリアージの5役（`needs-triage` 等）に当たるラベルが mj に無い

## git の hook（mj-git-guard）

`.claude/settings.json` の `hooks.PreToolUse`（matcher `Bash`）が `.claude/hooks/mj-git-guard.py` を呼ぶ（`$CLAUDE_PROJECT_DIR` の作業ツリーのファイル）。
Bash のコマンド文字列を `&&`・`||`・`;`・`|`・改行で区切り、`git` で始まる部分を判定する。
コミットメッセージの判定だけは、区切る前のコマンド全体から取り出す（ヒアドキュメントの本文を集め、残りを引用符の中の改行を保って区切る）。

判定は deny（実行させない）だけで、確認（ask）は出さない（2026-09-30。マージの承認は指示文の「マージ:」の行で事前に行う、CLAUDE.md「ブランチ運用」）。

| deny の対象 | 理由文 |
|---|---|
| `reset --hard` | git reset --hard は使わない（CLAUDE.md 禁止事項） |
| `clean` | git clean は使わない（CLAUDE.md 禁止事項） |
| `stash` | git stash は使わない（CLAUDE.md 禁止事項） |
| `branch -D`（`--delete --force` を含む） | git branch -D は使わない（branch-operations.md「ブランチを削除するとき」） |
| `checkout .` | 作業ツリーをまとめて戻さない（branch-operations.md「未コミットの変更を戻すとき」） |
| cloudflare への force push（`--force`・`-f`〈`-fu` 等のまとめ書きを含む〉・`--force-with-lease`・`--force-if-includes`・`+refspec`。refspec が無ければ現在ブランチ） | cloudflare へ force push しない（本番の履歴を書き換える） |
| リモートのブランチを消す push（`--delete`・`-d`〈まとめ書きを含む〉・`:` で始まる refspec。どのブランチでも、2026-11-01） | リモートのブランチは消さない。マージ済みの work/* は cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） |
| `push --mirror`・`push --prune` | push --mirror・--prune は使わない（リモートのブランチを消しうる） |
| `commit`・`merge`・`commit-tree` のメッセージ（`-m`・`--message`〈`-am` 等のまとめ書きを含む。複数の `-m` は空行で結んで見る。値に `$(`・バッククォートがあれば同じコマンドのヒアドキュメントの本文も見る〉、`--trailer`、`-F -`〈ヒアドキュメント〉・`-F <ファイル>`・`--file`）に、閉じるキーワード（close・closes・closed・fix・fixes・fixed・resolve・resolves・resolved。大文字小文字を問わず、英数字に接しないとき）＋任意のコロン＋空白（無し・改行を含む）＋`#番号`・`owner/repo#番号`・`GH-番号`・github.com の issue／PR の URL（2026-11-09、#556） | コミットメッセージに閉じるキーワードの直後の #番号を書かない（cloudflare に入ると issue が閉じる。CLAUDE.md「コミットのルール」、#556） |
| `commit` のメッセージ（上と同じ `-m`・`--message`・`--trailer`・`-F -`・`-F <ファイル>`・`--file`）に `Co-Authored-By:`・`Claude-Session:` の行（行の頭。大文字小文字を問わず、`=` も可）が無い（2026-12-11、#717。事例は件名「end」だけの ca7ba625e）。`Chat-Ref` は見ない（指示の有無が hook から分からない） | コミットメッセージの末尾にトレーラ（無い方の名前）の行が無い。次の行を足す（モデル名は実際に動いているもの）: `Co-Authored-By: <モデル名> <noreply@anthropic.com>`・`Claude-Session: https://claude.ai/code/session_<ID>`（無い方だけ）（CLAUDE.md「Chat-Ref」、#717） |
| cloudflare への push（`--dry-run` を含む。refspec の行き先が cloudflare、行き先が `HEAD`・`@`・refspec 無しなら現在ブランチ）で、送るコミットに検査（`check-assets.yml`）の success が無い（2026-12-12、CHAT-1211-WKP-54・CHAT-1212-WKP-60、#564・#170）。通すのは、(c) origin/cloudflare との差がすべて検査の要らないパス（API を引かない）、(a) 送るコミットに success の実行がある、(b) 作業ブランチの success の実行のコミット S が祖先で、S から変わったパスのうち cloudflare と違うものと S で変えていたものがすべて検査の要らないパス（検査の後にログ・決定を足した、cloudflare を取り込んだだけ）。検査の要らないパスは `docs/` の下のうち `docs/handover.md`・`docs/instruction-template.md`・`docs/notes/`・`.html` を除いたもの。API は `gh api`（REST）で2回まで。API を引けない・送るコミットが分からない・S と cloudflare の merge-base が取れない（浅いクローン）ときも通さない | `cloudflare へ送るコミット <SHA> に検査（check-assets.yml）の success の実行が無い（そのコミットの実行: <実行が無い・failure・in_progress など>）。…直し方: gh workflow run check-assets.yml --ref <作業ブランチ> を1回実行し、success を待ってから push し直す（docs/notes/branch-operations.md「マージするとき」）`。API を引けないときは「GitHub の API で引けなかったため止めた（<エラー>）」。祖先の success が merge-base を取れずに使えなかったときは、直し方の前に `git fetch --unshallow origin` の後に push し直す案内を足す |

それ以外（検査の success のある cloudflare への push、`claude/*`・`work/*` への push〈force を含む〉、`branch -d`、`checkout -b` など）は出力なしで通す。
メッセージでは `(#556)`・`refs #556`・`issue #556`・`for #556`・`fix:` の接頭辞（後に `#番号` が無いもの）・`fixture #5`・`prefix #5`・Chat-Ref のトレーラを通す。

hook 自身が落ちたときは通さない（2026-11-30 の決定。記事「The enterprise guide to securing coding agents」の推奨）。Claude Code は既定では、終了コード 0・2 以外・タイムアウト・起動できない・出力が不正のとき
コマンドを通す（code.claude.com/docs/en/hooks。2.1.332 のこのセッションで、hook の中の例外でコマンドが通ることを実測した）。

- 入口（`main()`）で例外・壊れた入力（JSON でない、`tool_input.command` が文字列でない）を受け、理由文に「hook の不具合」を含む deny を返す
- `.claude/settings.json` の `"onFailure": "block"`（v2.1.295 以降）で、hook の中で受けられない失敗（タイムアウト〈既定 600 秒〉・`python3` が起動しない・ファイルが無い）も止める。
  このセッションで、例外とタイムアウト（`timeout` を 2 秒にして試した）の両方が「blocking because onFailure is "block"」で止まることを実測した
- hook が壊れると Bash がすべて止まる。直すときは Edit で `.claude/hooks/mj-git-guard.py` を書き換える（作業ツリーのファイルを毎回読むので、直せばすぐ通る）

判定の試験は `scripts/tests/test_git_guard.py`（unittest。2026-09-30 の手の試験の39件を写し、削除の push と、閉じるキーワードの止める形・通す形〈#298・#538・#666 を閉じた実際の文を含む〉、トレーラの止める形・通す形〈#717〉、落ちたときの deny と `onFailure`、検査の success の判定〈一時リポジトリと偽の実行の一覧、CHAT-1211-WKP-54〉を足した）。

- **hook・`.claude/` の settings の変更は、ほかのコードと同じ運用**（作業ブランチで書き換え、テストで確かめ、指示文の「マージ:」の行に従ってマージする。2026-11-01）。
  2026-09-30 時点では分類器が書き換えを拒否し、平野さんの手作業と PR でマージしていたが、2026-11-01 にセッションから書き換え・push できたため改めた。
  分類器に拒否されたときは、その旨を報告して止まる

限界（文字列の解析であり、事故の防止であって強制ではない）:

- `sh -c "..."`・`eval`・変数展開・git のエイリアス・スクリプトの中の git は素通りする。長いオプションの省略形（`--dele` など）と、`-C`・`-c` 以外の git 全体のオプション（`--no-pager` など）の後のサブコマンドも素通りする
- 逆に、ヒアドキュメントや引数の文字列の中に上の git コマンドが1行で書かれていても判定される（改行で区切るため）。
  試験の入力を渡すときは、コマンド文字列に書かずファイル経由で渡す
- 閉じるキーワードの判定の限界: 見るのは Bash の git だけで、GitHub MCP のコミット（`push_files`・`create_or_update_file` の message）・PR の本文・issue のコメントは見ない。
  GitHub の文書（docs.github.com「Linking a pull request to an issue」）に記述のある形は `KEYWORD #番号`・`KEYWORD owner/repo#番号`（コロン付き・大文字を含む）。記述の無い形（空白なし〈`closes:#10`〉・`GH-番号`・URL）と、改行をまたぐ形・日本語に接する形も止める側に倒している（止めすぎは書き直しで済む）。
  `-F -` は同じコマンドのヒアドキュメントの本文をすべて見るので、無関係なヒアドキュメント（`cat > a.md <<'EOF'` 等）の文でも止まる。複数の `-m`・`--trailer` を結んで見るので、`-m 'Close' -m '#5 notes'` のように段落をまたいでも止まる。
  `-F <ファイル>` は hook の作業ディレクトリから、hook が動く時点の中身を読めるときだけ見る（同じコマンドで `cd` した先の相対パス・まだ無いファイルは通す。同じコマンドのヒアドキュメントでそのファイルを書くときも、その本文では判定せず、前の中身で判定する）。
  パイプ・`<<<` で渡す `-F -`、`$'...'` の引用、ヒアドキュメントでない `<<`（`python3 -c "print(1<<x)"` 等）の次の行、エディタで書くメッセージ、`--amend --no-edit`・`cherry-pick`・`rebase`・`-c`／`-C`／`-t` で引き継ぐメッセージ、`git merge` の既定のメッセージ、`-m "$(cat ファイル)"` のファイルの中身、`tag -m` は見ない
- トレーラの判定の限界: 見るのは Bash の `git commit` だけで、GitHub MCP のコミット（`push_files`・`create_or_update_file` の message）は見ない。
  `commit` のうち `-m`・`-F` でメッセージを書くものだけを見る。`--amend --no-edit`・`-C`・`-c`・エディタで書くメッセージ（前のメッセージを引き継ぐ・hook から読めない）、
  サブコマンドの `git merge`（`-m` 付きと既定のメッセージ）・`commit-tree`・`cherry-pick`・`rebase`、中身の読めないメッセージ（まだ無いファイル・同じコマンドで `cd` した先の相対パス・ヒアドキュメントの無い `-m "$(cat ファイル)"`・パイプで渡す `-F -`）は見ずに通す。
  取り込みの衝突を解いた後の `git commit` は `commit` なので見る（`--no-edit` なら git の既定のメッセージで通り、`-m 'Merge …'` で書けばトレーラが要る）。
  `-m` の値にバッククォートがあると（単引用符の中でも）コマンド置換とみなし、ヒアドキュメントが無ければ中身を読めないとして見ずに通す。
  `-F -` は同じコマンドのヒアドキュメントの本文をすべて見るので、別のヒアドキュメント（ログの追記など）に2行があれば、メッセージに無くても通る。行の頭にあれば、末尾のトレーラの塊の外でも通す。
  値を取る短いオプション（`-C`・`-c`・`-t`・`-u`・`-S`・`-X`）をまとめ書きしたときは、その後ろを値とみなし `-m`・`-F` と読まない
- 検査の success の判定の限界: 見るのは Bash の git の push だけで、git を使わない更新（GitHub MCP の `push_files`・REST の refs の更新・GitHub の画面）と Actions の bot の push は止めない。
  `git push --all origin` と、ワイルドカードの refspec（`refs/heads/*:refs/heads/*`）は判定に入らない。
  ヒアドキュメントの本文の行頭に `git push origin X:cloudflare` があると（改行で区切るため）判定され、検査の success の無いうちは止まる（行ごとに API を引く）。
  判定は hook の作業ディレクトリのリポジトリで行い、`git -C <別の場所>`・`cd <別のクローン> &&` の先は見ない。origin/cloudflare は手元の追跡ブランチで、同じコマンドの前の `git fetch` は hook の後に動く（古ければ検査の要る側に倒れる）。
  ほかのセッションの作業ブランチは、cloudflare を取り込むまで前の版の hook のまま
- 判定の試験は `{"tool_input":{"command":"..."}}` を標準入力に渡して出力の `permissionDecision` を見る（出力が無ければ通過）
- 落ちたときに止める仕組みの限界: `onFailure` は v2.1.295 より前の Claude Code・hook を読まない実行環境では効かない（そのときも入口の例外の受けは効くが、タイムアウトと起動の失敗は通る）。
  `.claude/settings.json` 自体が壊れる・`disableAllHooks` のときは hook が動かない。判定の誤り（落ちずに通す）は止められない

同梱の git-guardrails-claude-code（mattpocock/skills の `skills/misc/`）は `git push` をすべて止め、ログ先行 push もできなくなるため使わない。

2枚目の壁として `.claude/settings.json` の `permissions.deny` を置く（下の「permissions.deny」）。
`cloudflare` の force push と削除は、GitHub 側の ruleset も止める（下の「cloudflare の ruleset（GitHub 側）」）。

## cloudflare の ruleset（GitHub 側）

ruleset `protect-cloudflare` が、経路を問わず（Bash の git のほか、GitHub MCP・REST・画面、mj-git-guard が素通りさせる `sh -c` などの形も）`cloudflare` の force push と削除を止める。

- 対象は `refs/heads/cloudflare` だけ（exclude なし）。規則は `non_fast_forward`（force push の禁止）と `deletion`（ブランチの削除の禁止）の2つ。例外（Bypass list）は置かない。enforcement は active
- 2026-12-18 に平野さんが GitHub の画面で作った（決定は docs/decisions/operations.md の「2026-12-18（CHAT-1218-BPR-07）」）。変えるときは平野さんが画面（Settings → Rules → Rulesets）で行う。
  Code は REST の GET（`repos/retroeater/mj/rulesets`、`repos/retroeater/mj/rulesets/<id>`、`repos/retroeater/mj/rules/branches/cloudflare`）で読むだけ
- 限界: 通常の push（マージ・bot の `chore: regenerate`・ログの追いの push）は止めない。検査の成功は必須にしていない（マージ前の check-assets の success は mj-git-guard が見る。見るのは Bash の git の push だけ）

## permissions.deny

`.claude/settings.json` の `permissions.deny`（2026-12-18、CHAT-1218-BPR-02。記事「Rethinking Claude Code best practices」〈claude.dev/blog、2026-12-16〉の9本から選んだ）。
deny に当たる呼び出しは auto モードの分類器より先に止まり、分類器は呼ばれない（CHAT-1217-BPR-01 の実測。拒否の文言は「Permission to use Bash with command … has been denied.」）。
クラウドセッションでも読まれ、作業ツリーの settings.json を書き換えると再起動なしで効く。`permissions.allow` と違い、ワークスペースが未信頼でも読まれる。

| deny | 役割 |
|---|---|
| `Bash(git stash drop *)` | mj-git-guard（`stash` すべて）の2枚目の壁 |
| `Bash(git clean *)` | mj-git-guard（`clean`）の2枚目の壁。引数なしの `git clean` にも当たる |
| `Bash(gh pr merge *)` | mj-git-guard に無いもの。mj は PR を使わない（`git push origin <作業ブランチ>:cloudflare` でマージする） |
| `Read(/.youtube_api_key)` | mj-git-guard に無いもの（hook は Bash だけ）。鍵の入る無視ファイル（`.gitignore`、#192）。Read の規則は `cat` などがファイルを名指ししたときにも当たる |

入れなかったもの:

| 記事の deny | 理由 |
|---|---|
| `Bash(git restore *)`・`Bash(git checkout -- *)` | docs/notes/branch-operations.md「未コミットの変更を戻すとき」の例（`git restore -- <パス>`・`git checkout -- saikyo/ title/`）を止める |
| `Bash(gh api *merge*)` | 文字列に merge があれば読むだけの要求（`--jq .merged` など）も止める |
| `Bash(git * --hard*)` | reset 以外のサブコマンドにも当たる。`reset --hard` は mj-git-guard が止める |
| `Read(/.env)`・`Read(/.env.local)` | mj に `.env` は無い |
| テスト・hook・settings への Edit の deny | hook・settings の変更はほかのコードと同じ運用で、セッションが書き換える（2026-11-01。下の「置き場所と永続性」）。入れると直しが平野さんの手作業になる |

限界: Bash の規則はコマンドの文字列だけを見る（`sh -c '…'`・変数展開・スクリプトの中は当たらない）。`&&`・`;` でつないだコマンドは、一部が当たると全体が止まる。
判定の試験は `scripts/tests/test_stop_tests.py`（4本が settings.json にあること）。

同じ `permissions` に `"disableBypassPermissionsMode": "disable"`（2026-12-21、CHAT-1221-DSG-02。出典: デジタル庁「AI 駆動開発実践ガイドブック」〈DS-930〉2.3.1・2.3.2）。確認をすべて省くモード（bypassPermissions）に入らせない。
公式の記述は code.claude.com/docs の settings-reference「Settings index」（`permissions.disableBypassPermissionsMode`、置ける場所は Any file）と permissions「Permission modes」（値は `"disable"`）。
実測（2026-12-21、Claude Code 2.1.353、クラウドセッションのクローンで `claude -p … --output-format stream-json --verbose` の init の `permissionMode`）: 足す前は `--dangerously-skip-permissions`・`--permission-mode bypassPermissions` とも `bypassPermissions`、足した後はどちらも `default`。
ワークスペースが未信頼（`permissions.allow` を読まない状態）でも効いた。`--permission-mode auto` は足した後も `auto`、mj-git-guard と deny も変わらず止めた。
限界: 作業ツリーの settings.json を消す・書き換えれば外れる（managed settings ではないため）。試験は `scripts/tests/test_stop_tests.py`（キーがあること）。

## Stop hook（mj-stop-tests）

`.claude/settings.json` の `hooks.Stop` が `.claude/hooks/mj-stop-tests.py` を呼ぶ（2026-12-18、CHAT-1218-BPR-02。`$CLAUDE_PROJECT_DIR` の作業ツリーのファイル。`timeout` 330 秒）。
クラウドセッションがターンを終えようとするたびに、`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す（CLAUDE.md「判断・作業の原則」のテストの行と同じ。`workers/` のテストは check-assets が回す）。

回さずに終える（出力なし、終了コード 0）:

- `CLAUDE_CODE_REMOTE` が `true` でない（ローカルの実行。hook はサンドボックスの外で動くため）
- origin/cloudflare から分かれた後の変更（コミット済み・未コミット・未追跡。改名は両側）が `docs/` の下だけか、無い（ログと決定だけの作業）。
  mj-git-guard の `check_triggering` が真になる docs（docs/notes/・docs/handover.md・docs/instruction-template.md・docs/ の .html。テストが読むもの）だけの直しでも回さない（マージ前の check-assets が回す。コードの `簡略化:` の印）
- 同じ中身（作業ツリーの中身の tree の SHA。本物の index を更新時刻ごと写した一時の index に `add -A` して作る。本物の index は変えない。コミットしただけでは変わらない）で、同じセッションの前の回に通った、または打ち切った。
  未追跡の入れ子の git リポジトリ（`ls-files --others` に `<dir>/` と出るもの）は印から外す（コミットの無い入れ子は `add -A` が 128 で落ちるため。入れ子の中の変更では印が変わらない。CHAT-1218-BPR-03）

終了コード:

| 場合 | 終了コード | Claude Code の動き |
|---|---|---|
| 通った | 0 | 止まる |
| 落ちた | 2 | 止まらず、stderr（落ちたテストの名前〈30件まで〉と出力の末尾〈60行・3000字まで〉、回せなかったコマンド）を受けて続ける |
| 同じセッションで続けて3回落ちた後（通るまで） | 0 と `systemMessage` | 止まる（「3 回続けて落ちた」と知らせる。中身を変えて落ちても送り返さない。落ちたまま報告・マージしない） |
| hook 自身の故障（origin/cloudflare が無い・git が失敗〈1回10秒まで〉・落ちたテストが無く、回せなかったコマンドがある〈1コマンド120秒で終わらない・起動できない〉） | 0 と `systemMessage` | 止まる（「hook の不具合」と知らせる。テストは手で回す） |

- 故障で止めない理由: Stop では `onFailure: block` が効かず（終了コード 1・127 は続行しない。CHAT-1217-BPR-01）、故障で止め続けると全系列のセッションが終われなくなる。
  mj-git-guard（落ちたときは通さない）とは逆の倒し方
- 回数と印は一時ディレクトリの `mj-stop-tests/<セッションID>.json`（セッションごと。コンテナが変われば消える）。入力（stdin）を JSON として読めなければセッション ID を unknown として続ける
- 所要時間: テストを回すと、ターンの終わりに約50秒が足される（2026-12-17 のクラウドセッションで、ターンを終えてから hook が終わるまで 44〜51秒〈通った2回・落ちた1回〉。CHAT-1218-BPR-02）
- 判定の試験は `scripts/tests/test_stop_tests.py`（本物のテスト一式は回さず、回すコマンドを差し替える）

限界:

- hook は既定で10分、ここでは `timeout` 330 秒で打ち切られ、打ち切られると Claude は止まる（git 6回×10秒とテスト2コマンド×120秒の合計より長く取る。`scripts/tests/test_stop_tests.py` が見る）
- 環境側の Stop hook（未コミットの変更があれば commit と push を求める）と並んで動く
- hook を読まない実行環境（Projects のクラウドの thread、複数リポジトリのセッション〈記事の表〉）では効かない。読むかどうかの確かめは CHAT-1217-BPR-01
- 3回で打ち切るので、落ちたテストが残ったまま終わりうる。マージの前のテストと check-assets は省かない
- 不具合で終われなくなったら、`.claude/settings.json` の `hooks.Stop` を外す（作業ツリーを Edit すれば次の手番から効く）

## hook の層の分け方

- **止める**規則はリポジトリの hook（mj-git-guard と同じ Python・テスト付き）かテスト・CI に置く。**注意を出す**規則は hookify に置く
  （hookify はアカウント側の plugin で、外すと規則ファイルが残っていても効かなくなるため、止める規則を任せない。2026-10-20）
- hookify は 2026-11-03 にやめた（唯一の規則〈sitemap に lastmod を手で書くと warn〉が2週間働いた記録が無く、守る対象の lastmod は `regenerate-sitemap.yml` と週次の再生成で自動で直るため。CHAT-1103-PLG-01）。
  注意を出す規則が要るときは、plugin を入れ直して規則を足す
- 足す目安: CLAUDE.md の規則のうち、ツールの入力（ファイル名・書く内容・コマンド）の文字列で当たりが取れ、正しい作業で出ないもの。正しい作業でも出るなら条件を絞るか足さない
- 止める規則へ格上げする目安: 振り返りで、warn が出ても守られなかった・誤検知が無かった、のとき。格上げ先はリポジトリの hook かテスト・CI で、
  格上げしたら hookify の規則を消し、CLAUDE.md の該当の行は参照だけにする（CLAUDE.md「CLAUDE.md / handover.md の更新ルール」）

## 置き場所と永続性

| 何 | どこ | 次のセッションに |
|---|---|---|
| skill | リポジトリの `.claude/skills/` | 残る（git） |
| hook の設定と本体 | リポジトリの `.claude/settings.json`・`.claude/hooks/` | 残る（git） |
| user スコープの設定・plugin | `~/.claude/`（起動時に作り直される） | 残らない |
| claude.ai のアカウントの skill | `~/.claude/skills/synced/`（起動時に同期される） | 残る（アカウント側） |
| claude.ai のアカウントの plugin | `~/.claude/plugins/synced/`（起動時に同期され、外すと途中でも消える） | 残る（アカウント側） |

- 空の HOME で `claude -p` を起動すると、plugin・マーケットプレイスは0件、skill 一覧に `grilling`・`domain-modeling`・`writing-for-agents`・`cloudflare` が出て、
  hook は `git stash list` を deny した（ワークスペース未信頼の状態。`permissions.allow` は無視されたが hook は効いた）
- **実機で確認済み（2026-09-29、平野さんのスマホの Code タブ、環境 Claude-iPhone）:** 新しいクラウドセッションで `/grill-me` を打つと起動し、
  内部で `grilling` が実行された。skill はリポジトリ内の複写なので、再導入なしに効く
- 同じセッションの途中で `.claude/skills/` や `.claude/settings.json` を変えると、次の手番から反映された（skill 一覧・hook とも）
- 返答の言語: `.claude/settings.json` の `"language": "japanese"`（2026-12-08 に追加）。返答が英語になるのを減らす狙い。強制ではなく、値をモデルへの指示として渡すだけ。平野さんが「効いていない」「困る動きがある」と言ったら外す
- `.claude/` は `.assetsignore` にあり配信されない。`.claude/` を変えたブランチも、マージの前に `check-assets.yml` の手動実行が要る（hook の「検査の要らないパス」に入らない）

## rules（.claude/rules/）

パスで絞る rule（#301）。frontmatter の `paths:` に当たるファイルを Claude が Read・Write・Edit したときに、本文がコンテキストに入る（公式の code.claude.com/docs/en/memory。公式の記述では Bash の `cat`・`head` で1ファイルを読んだときも）。
`paths:` の無い rule は起動時に読み込まれる（mj では置かない）。mj-logs には `guide/<SHA>/.claude/rules/` へ写る（`scripts/sync_guides.py`）。

- 確かめたこと（Claude Code 2.1.339、クラウドセッション、2026-12-08）: 起動時から置いてある rule は、当たるファイルに初めて触れたときに読み込まれる（Read でも Bash の `head` でも）。一度読み込まれた rule は、同じセッションで別の当たるファイルに触れても再び現れない
- サブエージェントは自分の文脈で、当たるファイルに触れたときに受け取る（親で読み込み済みでも届く）。起動時の CLAUDE.md の自動読み込みでは `guide-docs.md` は届かない。セッションの途中で置いた2本目が当たるファイルを Read しても現れなかったのは、途中で置いたときの動き
- 未確認: 圧縮の後に読み込み直されるか。Edit・Write・Grep・Glob で触れたときに読み込まれるか。Bash で読み込まれたきっかけ（コマンドの文字列のパスか）
- コード規約・サイトのファイルの規則は rule に移さない（毎回要る規則は CLAUDE.md に置く。決定は docs/decisions/operations.md）

rule を足すときの決まり:

- ファイルを開いてから直す場面の規則だけを移す（コマンドを打つ場面・新しいファイルを作る場面・issue やコメントを書く場面の規則は、rule が遅れて現れるか現れないので移さない）
- 移した元の文書には見出しと rule への参照を残す（ほかの文書・スクリプトが見出しを名指ししている）
- `.claude/rules/` の直下に置く（下位のディレクトリの rule は `check-assets.yml` の合計にも mj-logs への写しにも入らない）
- 合計の上限は `check-assets.yml`「ガイド文書のサイズを確認」が検査する（値の正はそこ）

| rule | paths | 移した元 |
| --- | --- | --- |
| `workflows.md` | `.github/workflows/**` | docs/notes/github-actions.md「ワークフローを変更したとき」（CLAUDE.md「ブランチ運用」の `.github/workflows/` の項は要を残し、細目を rule へ） |
| `guide-docs.md` | `CLAUDE.md`・`docs/handover.md`・`docs/notes/chat-side-operations.md`・`docs/instruction-template.md` | CLAUDE.md「CLAUDE.md / handover.md の更新ルール」（ページの移行の項・置き換えの項・センサー化した規則の項・issue やコメントからの参照の項は CLAUDE.md に残す） |
| `webkit.md` | `style.css`・`assets/**/*.css`・`assets/marks.js` | なし（新しく作った。撮り方は docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」） |

## Modern Web Guidance（必要なときだけ引く資料）

Chrome の Modern Web Guidance（https://developer.chrome.com/docs/modern-web-guidance 、npm の `modern-web-guidance`。発行 GoogleChrome、Apache-2.0、Node 22 以上）は、plugin・skill として入れず、必要なときだけ `npx` でガイドを引く（2026-12-08 の決定。docs/decisions/operations.md）。

- 使う場面: 新しい操作部品（検索欄・ダイアログ・並べ替えなど）・フォーム・アニメーションを作る・直す指示で、チャット側が指示文の手順に書いたときだけ。デザインの基準は docs/notes/design.md が正
- 引き方（版は 1.0.4 に固定。上げるときは指示で明示する）:
  - `DISABLE_TELEMETRY=1 npx --yes modern-web-guidance@1.0.4 search "<英語のクエリ>" --telemetry=false` — 候補の JSON（`id` と `description` だけ。似ている順）
  - `DISABLE_TELEMETRY=1 npx --yes modern-web-guidance@1.0.4 retrieve "<id>" --telemetry=false` — ガイドの Markdown（1本でおよそ 5〜10KB。大きい `js` は約 30KB）
  - どちらも取得済みなら1秒前後、初回は npm からの取得を含めて数秒。`search` はパッケージ内の索引で引き、ネットワークを待たない
- 決め:
  - `DISABLE_TELEMETRY=1` と `--telemetry=false` を必ず付ける（既定でテレメトリが有効で、利用記録を play.googleapis.com へ送る。`.mwgrc` の `"telemetry": false` でも止まる）
  - `@latest` は使わない（実行のたびに npm の最新のコードを動かすため）
  - `install`（skill の導入）はしない。入れるとほかの指示の振る舞いが変わる
  - `legacy-scan`（古い書き方の洗い出し）は定期実行しない。使うときも、Python の生成スクリプトの中の HTML は見られず、決まった形しか拾わない（検索欄の変換中の Enter の判定漏れは4箇所のうち1箇所しか拾わなかった）ので、grep での洗い出しと併せる
- 注意:
  - ガイドの本文を公開のログ・docs に全文で写さない（mj-logs は public。要点を自分の言葉でまとめる）
  - npm に届かないときは、別の入手手段（git clone・ミラー）を試さずに止まって報告する

## コンテキストの負荷

モデルが自動で使う skill の description は毎セッション読み込まれる（`disable-model-invocation: true` のものは除く）。
今の5本（grilling・domain-modeling・writing-for-agents・cloudflare・verifier-mj）で合わせて約290トークン（どれも `/context` の表示の概算で、日本語の description は実際にはこれより多いことがある〈verifier-mj の description は71文字〉。2026-12-18 の `claude -p "/context"` の Skills の内訳: cloudflare ~100・domain-modeling ~60・grilling ~60・writing-for-agents ~40・verifier-mj ~30。verifier-mj を足して約30増えた。Skills の合計 7.4k は組み込みとアカウントの skill を含み、表示の丸めで足す前と同じ）。
本文は呼ばれたときだけ読まれる（`cloudflare` は約8,700トークン、`writing-for-agents` は約3,700トークン）。
アカウントの plugin の skill・slash command・agent の description も毎セッション読み込まれる（2026-11-03 は plugin 2件で skill 1本〈`disable-model-invocation: true`〉・agent 8本、どちらも claude-security。security-guidance は hook だけ）。

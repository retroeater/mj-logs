# CHAT-1208-GDV-05

- 着手日時: 2026-12-08
- 対象issue: #301
- ブランチ: work/1208-gdv-rules
- 着手時HEAD: 15451b7fdd

## 指示

【Claude作成】Claude Code 向け指示：パスで絞る rule（.claude/rules/）がクラウドセッションで読み込まれるかを、rule 1本で確かめる（マージしない）
Chat-Ref: CHAT-1208-GDV-05
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-gdv-rules の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-gdv-rules を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#301（CLAUDE.md の一部を、要る場面でだけ読み込まれる形に切り出せるか）の手段として、Claude Code の `.claude/rules/` のパスで絞る rule（frontmatter の `paths:` に当たるファイルに触れたときだけ読み込まれる）を試す。クラウドセッションで読み込まれるかが未確認なので、rule を1本だけ作業ブランチに置いて確かめ、結果を報告して止まる。CLAUDE.md・docs/notes は変えず、cloudflare へは入れない（ログと決定だけは CLAUDE.md「作業ログ」節のとおり入れてよい）。

### 決定（2026-12-08、平野さん）
- 文書の体系の見直しは、まず rule を1本だけ入れてクラウドセッションで読み込まれるかを確かめる（案A）。読み込まれたら、移す範囲を表にして改めて決める（このままにする案B、候補を一度に全部移す案C は採らない）

### 前提（チャット側。平野さんの決定ではない）
- 公式の文書（code.claude.com/docs/en/memory、2026-12-08 にチャット側が読んだ）の要点（要確認。セッションから公式の文書に届けば実物を読み、食い違えば実物に従ってその旨を経過に書く）:
  - `.claude/rules/` の `.md` は、frontmatter に `paths:` が無ければ起動時に読み込まれ、`paths:` があれば当たるファイルを Claude が読んだ・書いたときに読み込まれる
  - frontmatter の形は、先頭に `---`、`paths:` の下に `  - ".github/workflows/**"` のような glob の行、`---`
- 試す rule は `.claude/rules/workflows.md`、`paths:` は `.github/workflows/**`。本文は CLAUDE.md「ブランチ運用」の `.github/workflows/` の項（着手時に docs/notes/github-actions.md「ワークフローを変更したとき」を読み、マージ前に作業ブランチで手動実行して確かめる。実行できなければ報告して判断を仰ぐ）と同じ趣旨の1〜2行に、確かめの語の行を足したもの（文面はチャット側の案。CLAUDE.md の今の文に合わせる）
- 読み込まれたかを見分ける方法（チャット側の案）: 確かめの語は、セッションが中身を見ない形で作る（例: `python3 -c` で `secrets.token_hex(8)` を作って rule のファイルに書き込み、標準出力には出さない。Write・Edit で書くと語がコンテキストに入るので使わない）。その後 `.github/workflows/` のファイルを1つ Read し、コンテキストに rule 由来の指示が現れたら、そこに見えた語を経過に書く。最後に rule のファイルを `grep` して、書いた語と一致するかを確かめる。rule のファイル自体は、語を確かめる最後の `grep` まで開かない
- docs/notes/skills.md「置き場所と永続性」には「同じセッションの途中で `.claude/skills/` や `.claude/settings.json` を変えると、次の手番から反映された」とある。rule も同じセッションで反映される見込みだが未確認。現れなかったときは「同じセッションでは読み込まれない」までが分かったことで、「起動時から置いてあれば読み込まれるか」は別の確かめ（cloudflare に入れて新しいセッションで見る）が要る
- `.claude` は `.assetsignore` にあり配信の対象外（10行目、チャット側が確かめた）
- 規則を足す指示ではない（CLAUDE.md にある規則と同じ趣旨の rule を試しに置くだけで、マージしない）が、表を付ける:

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | 特定のファイルを触るときにしか要らない規則が CLAUDE.md に常時読み込まれ、docs/notes を読むかどうかはセッション任せ（#301） | パスで絞る rule（`.claude/rules/`）の試行 | 計算的センサー: 「ワークフローを変える前に文書を読んだか」は hook・テストで見分けにくい。推論的センサー: 自己レビューは差分を見るが、着手時に読むべきものは拾えない。パスで機械的に読み込まれる rule なら読み忘れが無くなる見込みだが、クラウドセッションで効くかが未確認なので、まず1本で確かめる |

- 変える範囲は `.claude/rules/`・docs/logs/・docs/decisions/ だけ

## 手順
1. #301 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`.claude/rules/` に当たる同じ論点の open issue を検索し（クローズ済みも含めて確認）、#301 のほかに進行中のものがあれば止まって報告する。`claude --version`（取れれば）と、セッションの種類（クラウドセッション）を経過に書く。
2. 前提の方法で rule を1本作ってコミット・push し、`.github/workflows/` のファイルを1つ Read して、rule 由来の指示がコンテキストに現れたかを確かめる。現れなければ、ほかの触れ方（別のワークフローのファイルの Read、Edit を伴わない範囲で）をもう1回だけ試す。結果を表（したこと → 現れたか → 見えた語 → `grep` の語との一致）で経過に書く。
3. 確かめが済んだら、rule のファイルから確かめの語の行を消してコミット・push する（rule は作業ブランチに残す）。#301 に結果をコメントし、判断待ちで止まる。

## 止まる条件
- 0章の確認が一致しない、#301 にほかのセッションの着手中のコメントがある、同じ論点の進行中の issue がある
- `.claude/rules/` を置くと、hook（mj-git-guard）・テスト・check-assets が失敗する（rule を外さずに、失敗の内容を報告して止まる）
- 確かめに、CLAUDE.md・docs/notes・`.claude/settings.json`・ワークフローを変える必要が出た（変えずに止まる）
- 範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告に書く
- 未マージの work/ ブランチが `.claude/rules/` を変えている

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（「判断が必要なこと」に、読み込まれたか・読み込まれなかったときに次に要る確かめを書く）
- マージは冒頭の「マージ:」の行のとおり（rule は cloudflare へ入れない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-GDV-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-08）

- 0章: ログの「指示」欄の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）は指示文の最後の行と一致
- 同じ Chat-Ref のコミット: なし。`GDV` は GDV-01 からの続き。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。#301 は open
- 未マージの work/ ブランチで `.claude/rules/` を変えているもの: なし（`git branch -r --no-merged origin/cloudflare` の各 work/ の三点の差分）
- 作業ブランチ: work/1208-gdv-rules はローカル・リモートとも無かったので `git checkout -b work/1208-gdv-rules origin/cloudflare`（15451b7fdd）

### 手順1（2026-12-08）

- #301 のコメントは0件（ほかのセッションの着手中は無い）。着手中のコメントを書いた
- 同じ論点の issue の検索（REST の search/issues、`is:issue` で「rules」「paths frontmatter」「CLAUDE.md 切り出し」「skill CLAUDE.md」、クローズ済みも含む）: `.claude/rules/` を論点にするものは #301 のほかに無い（当たったのは #105・#554・#124 などの Cloudflare のルール、#361・#565・#433・#564・#493 など別の論点）→ 止まらない
- `claude --version`: 2.1.339 (Claude Code)。セッションの種類: クラウドセッション（claude.ai/code）
- 公式の文書（code.claude.com/docs/en/memory）をサブエージェント（web-fetch）で読んだ。前提と食い違いなし。前提に無かった点:
  - `paths:` 付きの rule は Read・Write・Edit のほか、Bash の `cat`・`head` で1ファイルを読んだときも読み込まれる
  - Claude Code が読む frontmatter は `paths` だけ。YAML が読めないと `paths` が無いものとして起動時に読み込まれる
  - glob は rule の基準のディレクトリ（`.claude` を含むディレクトリ）からの相対
  - 圧縮（compaction）の後は要るときに読み込み直される（ページの要約の部分による、確度は低い）
  - セッションの途中で足した rule の扱いは書かれていない

### 手順2（2026-12-08）

- rule `.claude/rules/workflows.md` を `python3`（`secrets.token_hex(8)`）で書いた。標準出力には `wc -c` の 444 バイトだけを出し、Write・Edit・Read・cat は使っていない。本文は CLAUDE.md「ブランチ運用」の `.github/workflows/` の項の文（太字を外す）と、確かめの語の行。コミット 0cb404cae4 を push（mj-git-guard は通った）
- 結果:

  | したこと | 現れたか | 見えた語 | `grep` の語との一致 |
  | --- | --- | --- | --- |
  | `.github/workflows/cleanup-logs.yml` を Read（先頭15行、rule を置いた次の手番） | 現れた（Read の結果の直後に「Contents of /home/user/mj/.claude/rules/workflows.md:」として rule の本文。frontmatter は外れていた） | 2ea1cdb82f819291 | 一致（`grep -c` が 1） |

  1回目で現れたので、ほかの触れ方は試していない
- 分かったこと: クラウドセッションで、セッションの途中（起動の後）に置いた `paths:` 付きの rule が、当たるファイルを Read したときに読み込まれた
- 分かっていないこと: 起動時から置いてある rule の動き（公式の文書では同じく当たるファイルに触れたときの見込み）、Bash の `cat` での読み込み、同じ rule が2回目以降の Read でも出るか、圧縮の後に出直すか

### 手順3（2026-12-08）

- 確かめの語の行を `python3` で消した（c0db9b3ce6）。残りは frontmatter と規則の1行
- `python3 -m unittest discover -s scripts/tests`: OK
- check-run: 0cb404cae4・c0db9b3ce6 とも check・Workers Builds: mj は success。check の注記は両方とも1件で、`test_sync_all_logs.py` の入力による「鍵の形（AKIA）…docs/notes/leak.md」（毎回出るもの、今回の差分と無関係）→ `.claude/rules/` を置いても hook・テスト・check-assets は失敗しない
- 範囲の外の食い違い: なし
- #301 に結果をコメントした

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-GDV-07
- ブランチ: work/1208-gdv-rules
- ログ: https://github.com/retroeater/mj/blob/work/1208-gdv-rules/docs/logs/CHAT-1208-GDV-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-gdv-rules
- 確認用URL: なし
- マージ: 未（指示どおり。rule は作業ブランチだけ。未マージのコードが残る判断待ちなので、docs/notes/branch-operations.md「マージするとき」の「マージしない指示のログ」によりログと決定も cloudflare へ入れていない。続きの指示のマージで一緒に入る）
- issue: #301
- 判断が必要なこと:
  - 読み込まれた。クラウドセッションで、セッションの途中に置いた `.claude/rules/workflows.md`（`paths: .github/workflows/**`）が、`.github/workflows/cleanup-logs.yml` の Read の直後に読み込まれ、確かめの語が一致した
  - 決定（案A）のとおり、次は CLAUDE.md・docs/notes から rule へ移す範囲を表にして決める
  - 起動時から置いてある場合は確かめていない。cloudflare に入れたあと、新しいセッションで確かめるかどうかも決める
- 未確認の項目:
  - 起動時から置いてある rule が読み込まれるか
  - Bash の `cat`・`head` で読み込まれるか
  - 同じ rule が2回目以降も出るか、圧縮の後に出直すか
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3a50530f）: https://github.com/retroeater/mj-logs/tree/main/guide/3a50530f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fc74a414.md

# CHAT-1217-CBL-11

- 着手日時: 2026-12-17
- 対象issue: #757
- ブランチ: work/1217-cbl
- 着手時HEAD: 6f51a5e959

## 指示

【Claude作成】Claude Code 向け指示：claude.dev のブログを run-daily で RSS から取り、morning.md に12節（初めて現れた記事に【新】）を足す
Chat-Ref: CHAT-1217-CBL-11
マージ: 承認済み（チャットで）
貼る時機: CHAT-1217-CBL-10 のマージの後（cloudflare に 4c04d71df2 が入っていること）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1217-cbl を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-cbl の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1217-cbl を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。cloudflare に CHAT-1217-CBL-10 のマージ（4c04d71df2）が入っていなければ、何もせず止まる。

## 目的
朝の報告の9節（Claude 公式ブログ）は、無人の実行がページを開けず「取得できず（PROVENANCE_REQUIRED）」になっている。changelog（11節）と同じく、毎朝の run-daily でブログの RSS を取り、mj-logs の `actions/morning.md` に12節として書く。初めて現れた記事には CBL-10 と同じ形で `【新】` を付ける。issue は #757。

### 決定（2026-12-17、平野さん）
- ブログ（claude.dev/blog）は、朝の報告がページを開く形をやめ、毎朝の run-daily で RSS（CHAT-1217-CBL-10 の調べの (a)）を取り、morning.md に節を足す形にする。ページの埋め込みデータ（同 (b)）を取る案、今のまま朝の報告が開く案は採らない（2026-12-10 の CHAT-1210-CBL-02 の「ブログの仕組みは『朝の報告の skill と予定実行の指示文だけを直す』にする」を置き換える）
- この実装は、下の「止まる条件」に当たらなければ cloudflare へマージしてよい（チャット側が、変わるもの〈ブログの取得・morning.md を書くスクリプト・テスト・`fetch-cyber-forecast.yml`・控えのファイル・docs〉、1〜11節の形は変わらないこと、サイトのページは変わらないことを示したうえでの承認）

### 前提（チャット側。平野さんの決定ではない）
- CHAT-1217-CBL-10 の手順4 の調べ（ログの `## 経過`「手順4」）: claude.dev/blog は claude.dev/ へ 301。独自の UA ならセッション・Actions とも 200、Python の既定の UA は 403。RSS（https://claude.dev/rss.xml）は 24件・最新 2026-12-16 で、ページの埋め込みデータと同じ件数・日付。要約あり・分類なし（チャット側はログを読んだだけで、実物は確かめていない）
- チャット側の判断（作りの条件。手段は Code が選び、報告に書く）:
  - 取得は `fetch-cyber-forecast.yml`（ジョブ xcyber）に、changelog の取得と同じ形のステップを足す（印の行と結果の行をログに出し、mj-logs の同期が morning.md に書く）。X・changelog の取得が失敗しても読み、ブログの失敗はほかの節に響かせない
  - 取りに行く先は claude.dev だけ。転送の扱い・応答の上限・待ち時間は、changelog の取得（docs/notes/github-actions.md の `fetch-cyber-forecast.yml` の行）にそろえる。独自の UA を送る
  - 節の番号は12、題は「Claude の公式ブログ」（文言は Code が選んでよい）。1行目に「フィードの最新の記事: 公開日（読めた総数 N件）」、続けて記事を古い順に `- 公開日 題 URL` と要約の行（11節と同じ形）。初めて現れた記事は行頭に `【新】`（CBL-10 と同じ字・同じ判定。控えは changelog と別のファイル）。最初の実行で全件に印を付けない・取れなかった朝の翌朝に取りこぼさない、も CBL-10 と同じ
  - 取れなかった日は「取得できず（理由）」、対象が無ければ「なし」（7・10・11節と同じ書き分け）
- skill（ohayo-morning-report。リポジトリの外）の9節を12節に読み替える直しと、スケジュール済みタスク「OHA 朝の報告」の指示文からブログの URL を外すのはチャット側（マージの後）。この指示では直さない
- docs/notes/cloud-sessions.md「環境に追加した許可ドメイン」に `claude.dev`（2026-12-17、claude.dev/blog の調べ）が無い（CHAT-1217-CBL-10 の報告）。この指示で足す
- 未マージの work/ との重なりはチャット側では確かめていない（手順1で確かめる）

## 手順
1. 洗い出し: CHAT-1217-CBL-10 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1217-CBL-11` を足す。#757 にほかのセッションの着手中のコメントが無いかを確かめ、着手中のコメントを書く。CBL-10 で入れた changelog の取得・`【新】` の処理・控えの読み書きの今の内容を読み、上の前提と食い違えば止まる。`git branch -r --no-merged origin/cloudflare` の各ブランチで、変えるファイルを変えているものを確かめる。
2. 実装: 上の作りの条件で、ブログの取得と12節を足す。テストを足す（RSS の読み取り・`【新】` の初回と2回目・控えの無い最初の実行・取れなかった朝の翌朝・取得の失敗がほかの節に響かない）。足したテストは、処理を外すと落ちることを確かめる。docs/notes/github-actions.md の該当の項と docs/notes/cloud-sessions.md の許可ドメインを直す。docs/decisions に上の「決定」を記録する（CHAT-1217-CBL-10 の節と同じファイル。CBL-02 の節に置き換えの印を付ける）。
3. 作業ブランチでの確かめ: テストをすべて通す。RSS を実際に1回取り、12節の見本（`【新】` の付いた行を含む）を作ってログに引用する。1〜11節の形が変わっていないことを、変更の前後の見本で確かめる。X API を呼ぶ手動実行が要るときは1回まで。
4. マージ: `origin/cloudflare` を取り込み、テストを通し直し、差分が下の範囲の内であることを確かめて cloudflare へマージする。#757 にコメントを書く（決定・12節の見本・控えの置き場所・12節が出始める朝）。#757 は閉じない。

## 止まる条件
- cloudflare に CHAT-1217-CBL-10 のマージが入っていない
- #757 にほかのセッションの着手中のコメントがある、#757 が閉じている
- 上の前提（CBL-10 の作り・RSS の形）が食い違い、作りの条件のどれかを満たせない
- テストが1つでも通らない、足したテストが処理を外しても落ちない
- 1〜11節の形（見出し・1行目・行の形）が変わっている
- RSS を実際に取れない（作業ブランチで403・形が違う等。理由を報告に書く）
- 差分が、ブログの取得のスクリプト・`scripts/morning_report.py`・それらのテスト・`.github/workflows/fetch-cyber-forecast.yml`・控えのファイル・docs/notes/github-actions.md・docs/notes/cloud-sessions.md・docs/decisions/・docs/logs/ の外に出る（範囲の外の食い違いを見つけたら、直さずに報告か issue に書く）
- 未マージの work/ ブランチが、変えるファイルの同じ関数・同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（12節の見本、控えの置き場所と最初の実行の扱い、12節が出始める朝と【新】が付き始める朝、足したテストの一覧、#757 のコメントの ID）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-CBL-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`CBL` は同じチャットの続き。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。手順0: 「指示」欄の末尾は指示文の最後の行と一致。cloudflare に CHAT-1217-CBL-10 のマージ 4c04d71df2 が入っている（`git merge-base --is-ancestor 4c04d71df2 origin/cloudflare` が真）。0章ゲートは「決定（平野さん）」に実装の承認がある。「マージ: 承認済み（チャットで）」で、条件つきの承認ではない
- 作業ブランチ: origin/work/1217-cbl はマージ済み（cloudflare の祖先）、ローカルの work/1217-cbl も origin/cloudflare の祖先なので、`git merge --ff-only origin/cloudflare` で 6f51a5e959 に進めた（CLAUDE.md の変更なし）

## 報告

- 状態: 対応中
- ブランチ: work/1217-cbl
- ログ: https://github.com/retroeater/mj/blob/work/1217-cbl/docs/logs/CHAT-1217-CBL-11.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-cbl
- 確認用URL: なし
- マージ: 未
- issue: #757
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6f51a5e9）: https://github.com/retroeater/mj-logs/tree/main/guide/6f51a5e9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/73442110.md

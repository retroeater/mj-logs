# CHAT-1208-MWG-06

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-mwg
- 着手時HEAD: e33ba9a53a

## 指示

【Claude作成】Claude Code 向け指示：MWG のチャットの振り返りの申送り（テスト・コメントだけの指示のマージの例外、指示の種類ごとの確かめ2行、振り返りと約束の記録。ドキュメントだけ）
Chat-Ref: CHAT-1208-MWG-06
マージ: 承認済み（チャットで。下の「止まる条件」の条件つき。1つでも満たさなければマージせずに止まる）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-mwg を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-mwg の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-mwg を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
MWG のチャット（2026-12-08、CHAT-1208-MWG-01〜05。Modern Web Guidance の試行と、検索欄の変換中の Enter の直し）の振り返りの申送り。知見のうち手順に落とせるものをガイド文へ足し、振り返りと次の約束を docs/decisions/operations.md に残す。コード・ページは変えない。

### 決定（2026-12-08、平野さん）
- 振り返りを受けて「申送り」を指示した（中身と層はチャット側の案）
- テストだけ・コメントだけを変える指示は、マージの可否を毎回聞かずに「承認済み（条件つき）」としてよい（案1。今までどおり毎回聞く案2は採らない）。条件はチャット側が示した次の形のとおり
  - 対象は、差分が `scripts/tests/` の下とコメントの行だけの指示に限る。本体のコード・生成物・ワークフローを変えるものは今までどおり聞く
  - 止まる条件に「テストがすべて通る」「範囲の外を変える必要が出たら、マージせずに止まる」を必ず入れる
  - 足したテストは、確かめる対象を外すと落ちることを Code に確かめさせる
- この指示のマージは、次の条件をすべて満たすことを条件に承認した（上の問いと分けて単独で聞いた）
  - 変わるのはドキュメントだけ。対象は `docs/notes/chat-side-operations.md`「平野さんの判断とマージの許可」（上の例外を1つ足す）、`docs/notes/chat-routines.md`（2行足す）、`docs/decisions/operations.md`（振り返りと約束）、docs/logs
  - chat-side-operations.md は、足した後も `check-assets.yml` の警告域に入らない（入るなら、同じ量を docs/notes/ へ移してから足す。移せなければ止まる）
  - 文書を確かめるテストがすべて通る
  - 同じ論点の open issue がある、または追記先の記述と矛盾して判断が要るときは、マージせずに止まる

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | (1) テストだけ（MWG-03）・コメントだけ（MWG-04）の指示でも、内容の判断とは別にマージの可否を1回ずつ聞き、往復が増えた | ガイド文（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の例外の並び） | 平野さんの決定で、マージの可否を聞く規則そのものの例外。規則のある場所に置かないと守れない。テスト・hook では確かめられない（チャット側の振る舞い） |
  | (2) MWG-02 で差分の範囲を「判定の行だけ」と決め、CLAUDE.md「コード規約」の「分岐を足したら検査を1本残す」と食い違って、テストの指示（MWG-03）が1本増えた | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」に1行） | 受け手側（Code）は食い違いを報告に書いて知らせており、推論的センサーは既に働いた。足りなかったのは指示を書く側の確かめで、場面限定の手順の置き場所は chat-routines.md |
  | (3) 外部の道具（npm のパッケージ）を初めて実行させた MWG-01 で、既定で有効なテレメトリを前提に入れておらず、最初の2回は利用記録が送られた可能性がある。版も `@latest` で動かした | ガイド文（docs/notes/chat-routines.md「外部サービスの設定を頼むとき」に1行） | 外部の道具を試す指示は頻度が低く、hook で止める仕組みは見合わない。書く側が最初の指示に手順を入れれば足りる |

- 足す文面の案（実物の書き方・語に合わせて直してよい。規則と理由の一句だけにし、事例は書かない。出典としての Chat-Ref は chat-side-operations.md に書かない）
  - (1) chat-side-operations.md: 「例外（2026-12-08、平野さんの決定）: 差分が `scripts/tests/` の下とコメントの行だけの指示は、マージの可否を毎回聞かずに「承認済み（条件つき）」としてよい。止まる条件に「テストがすべて通る」「範囲の外を変える必要が出たら、マージせずに止まる」を必ず入れ、足したテストは確かめる対象を外すと落ちることを確かめさせる。本体のコード・生成物・ワークフローを変える指示は聞く。」
  - (2) chat-routines.md「指示の種類ごとの確かめ」: 「コードに分岐・ループ・解析を足す・変える直しの指示: 差分の範囲にテスト（`scripts/tests/`）を入れる（範囲を直す行だけに絞ると、CLAUDE.md「コード規約」の検査を1本残す決まりと食い違い、テストの指示が1本増える）」
  - (3) chat-routines.md「外部サービスの設定を頼むとき」: 「外部の道具（npm・pip のパッケージ、CLI）を初めて実行させる指示: 実行の前に、テレメトリ・利用記録の送信の有無と止め方をパッケージの説明（README・`--help`）で確かめさせ、止めてから実行させる。版は固定する（`@latest` は実行のたびに最新のコードを動かす）」
- 容量の見積もり（チャット側が mj-logs の写しと、REST で読んだ cloudflare の `check-assets.yml` で確かめた値。作業ブランチの上で測り直す）: chat-side-operations.md は 21,568 bytes、警告域 25,600・上限 27,648。純増の警告の境は警告域より 2KB 下。(1) の文面は約 0.5KB の見込みで、足しても境に届かない見込み。chat-routines.md に上限は無い
- 範囲について: docs/instruction-template.md の決まりにより、ガイド文の規則を足す指示の範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md のすべて。ただし、平野さんが認めた直しは上の3文書なので、ほかの文書を変えるのは「足した規則と同じ趣旨・矛盾する記述があり、そろえないと食い違いが残るとき」だけにし、変えたらその箇所を報告に書く
- docs/decisions/operations.md に残す振り返り（チャット側の振り返り。平野さんが1件ずつ承認したものではない）。節の形は同じファイルの直近の振り返りの節（「うまくいかなかったこと」「前回の約束」「次の…振り返りで確かめる約束」「事実として残る点」）に合わせる
  - うまくいかなかったこと:
    - (i) MWG-02 の差分の範囲にテストを入れず、指示が1本増えた（上の (2)）
    - (ii) MWG-02 のマージの可否を聞いたとき、「headless Chrome で再現」が変換中の Enter を模したイベントでの確かめだと伝えていなかった（実際の IME の変換は headless では起こせないことは MWG-01 のログにあった。伝えたのは承認の後）
    - (iii) MWG-01 で外部のコードを実行させる前に、テレメトリを確かめなかった（上の (3)）
    - (iv) 公式ページの記述（`search` が tokenCount などを返す）を、「要確認」を付けずに前提に書いた。実物（1.0.4）では返らなかった
    - (v) mj の issue を読む手段を1つ（`gh api`）しか試さず、「読めない」として #705 の状態と未マージの work/ ブランチとの重なりを Code 任せにした。振り返りの後、リポジトリを読み取りでつないで REST で読めた（#705 は closed）
    - (vi) 最初の提案の前に、docs/handover.md を通して読まなかった（語の検索で当たった行だけ）
    - (vii) コメント3行の直しに指示1本（MWG-04）と問い2回がかかった（Code は docs/notes/self-review.md「収束」のとおりに動いた。上の (1) で問いは1回減る）
  - 前回の約束: MWG は 2026-12-08 に始めた新しい系列で、引き継いだ約束は無い
  - 次の MWG（またはこのチャットを継ぐ系列）の振り返りで確かめる約束: (a) コードに分岐を足す直しの指示で、差分の範囲にテストを入れたか (b) 外部の道具を初めて実行させる指示で、テレメトリの確かめと版の固定を手順に入れたか (c) 最初の返信の前に docs/handover.md を通して読み、mj を読み取りでつないで issue と未マージの work/ ブランチを REST で見たか (d) マージの可否を聞くとき、確かめ方の限界（模したイベントなど）を問いの中に書いたか
  - 事実として残る点: MWG-01〜05 は完了。検索欄の変換中の Enter の判定を4箇所に足し、テストを入れた（平野さんの iPhone の Safari の確認は「すべて OK」）。Modern Web Guidance は必要なときだけ引く資料として採った（docs/notes/skills.md）。issue は起票していない。未確認は、版を固定した形の `retrieve` を実行していないこと。`legacy-scan` のほかの指摘（`toSorted`・`toReversed`・`sibling-index()`・Scroll-driven animations）を直すかは、平野さんの判断をもらっていない（MWG-01 の Code の所見は「見送りでよい」）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認。語は「マージの可否」「テストだけ」「テレメトリ」「外部の道具」と #372・#492）、あれば止まって報告する
2. 追記先の今の内容を読む（chat-side-operations.md「平野さんの判断とマージの許可」の例外の並び、chat-routines.md「指示の種類ごとの確かめ」「外部サービスの設定を頼むとき」、operations.md の直近の振り返りの節）。そのうえで (1)(2)(3) を足し、operations.md に決定と振り返りの節を足す。足した文面の全文と、足す前後の chat-side-operations.md の bytes（作業ブランチの上で測る）を `## 経過` に書く
3. `python3 -m unittest discover -s scripts/tests` を回し、止まる条件に当たらなければ、CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする。マージ後、このマージで動いた check-run（`check-assets.yml` の文書の大きさの検査）に警告・失敗が無いことを確かめる。15分たっても結果が出なければ、判断待ちにせず「未確認の項目」に書いて完了にする

## 止まる条件
- 0章の確認が一致しない
- 同じ論点の open issue がある
- 追記先の今の記述と決定が矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- chat-side-operations.md が、足した後に `check-assets.yml` の警告域か純増の警告の境に入る（同じ量を docs/notes/ へ移してから足す。移すものが決められなければ、足さずにマージせずに止まる）
- 差分が次の範囲を超える: CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/decisions・docs/logs。範囲の外（スクリプト・hook・ワークフロー・`.claude/`）の食い違いは直さずに報告か issue に書き、範囲の内の直しはマージしてよい。上の3文書（chat-side-operations.md・chat-routines.md・operations.md）のほかを変えたときは、その箇所と理由を報告に書く
- テストが失敗した（この変更と無関係な失敗に見えても、マージせずに止まって失敗の内容を報告する）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が、chat-side-operations.md・chat-routines.md の同じ節、または operations.md の末尾を変えている、または取り込みで衝突する（別の節の変更では止まらず、ログに書く）
- origin/cloudflare の取り込みで衝突したとき: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-MWG-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0章: ログの「指示」欄の末尾が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致した
- 同じ Chat-Ref のコミット: なし。`MWG` は CHAT-1208-MWG-01〜05 と同じチャットの続きの連番
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: work/1208-mwg を origin/cloudflare（e33ba9a53a）へ早送りしてログを push（0051977ff5）
- 指示の issue: なし

### 手順1: issue の検索
- `is:issue` でクローズ済みを含めて検索した。「マージの可否」「テストだけ」「外部の道具」は語の分かち書きで多数当たったが、題で同じ論点（テスト・コメントだけの指示のマージの扱い、外部の道具のテレメトリ）のものは無い。「テレメトリ」は0件
- #372: closed（最強戦の出場者同士の対戦成績）。chat-side-operations.md の「例外（#372）」（機械的に確かめられる直しのマージ）の出典で、同じ論点の open issue ではない
- #492: open（ガイド文書の事後処理の検討順とセンサー化したルールの削除）。残りはワークフローのコメントの古い参照の直しで、この指示の論点と別。止まる条件に当たらない

### 未マージの work/ ブランチ
- 最初の確認で origin/work/1208-gdv-comment（CHAT-1208-GDV-15）が docs/decisions/operations.md の末尾に追記していた（止まる条件に当たる）。そのログの報告はマージ直前（マージの欄が未記入）だったので、外部の状態の待機（上限15分）として待ち、約1分半後に cloudflare へ入ったことを確かめた（origin/cloudflare 8da7c415ab）
- その後の origin/cloudflare を作業ブランチへ取り込んだ（衝突なし）。取り込んだ後、3文書を変えている未マージの work/ ブランチは無い（マージ前に再確認する）

### 手順2: 追記
- 読んだ箇所: chat-side-operations.md「平野さんの判断とマージの許可」の例外の並び（#372・2026-12-05・2026-12-08 の3つ）、chat-routines.md「指示の種類ごとの確かめ」「外部サービスの設定を頼むとき」、operations.md の直近の振り返りの節（CHAT-1208-GDV-11）。決定と矛盾する記述は無い
- 処理: (2) は案の「指示の種類ごとの確かめ」の独立の1行ではなく、同じ節の「「マージ:」の行に、変わるファイルの範囲を書くとき」の下の箇条に入れた（範囲に入れるものを並べた既存の箇条と同じ趣旨のため）。理由の一句は既存の箇条の形に合わせて短くした
- chat-side-operations.md の bytes（作業ブランチの上で測った）: 21,568 → 22,105（+537）。警告域 25,600、純増の警告の境（FLOOR）23,552 のどちらにも届かない
- 足した文面の全文:
  - (1) chat-side-operations.md「平野さんの判断とマージの許可」（2026-12-08 のドキュメントのみの例外の次）:
    > 例外（2026-12-08、平野さんの決定）: 差分が `scripts/tests/` の下とコメントの行だけの指示は、マージの可否を毎回聞かずに「承認済み（条件つき）」としてよい。止まる条件に「テストがすべて通る」「範囲の外を変える必要が出たら、マージせずに止まる」を必ず入れ、足したテストは確かめる対象を外すと落ちることを確かめさせる。本体のコード・生成物・ワークフローを変える指示は聞く。
  - (2) chat-routines.md「指示の種類ごとの確かめ」の「「マージ:」の行に、変わるファイルの範囲を書くとき」の下:
    > コードに分岐・ループ・解析を足す・変える直しの指示は、範囲にテスト（`scripts/tests/`）を入れる（入れないと、CLAUDE.md「コード規約」の検査を1本残す決まりと食い違い、テストの指示が1本増える）
  - (3) chat-routines.md「外部サービスの設定を頼むとき」（外部の API の1件の確かめの項の次）:
    > **外部の道具（npm・pip のパッケージ、CLI）を初めて実行させる指示では、実行の前に、テレメトリ・利用記録の送信の有無と止め方をパッケージの説明（README・`--help`）で確かめさせ、止めてから実行させる。版は固定する**（`@latest` は実行のたびに最新のコードを動かす）
- docs/decisions/operations.md に「2026-12-08（CHAT-1208-MWG-06）」を、CHAT-1208-GDV-11 の振り返りの節の形（決定・直したもの・うまくいかなかったこと・前回の約束・次の約束・事実として残る点）で足した
- 3文書のほか（CLAUDE.md・handover.md・instruction-template.md・_template.md）は変えていない。同じ趣旨・矛盾する記述は無かった

### 手順3: テスト・マージ
- `python3 -m unittest discover -s scripts/tests`: 2836件すべて通過
- 作業ブランチの push（71188e912e）の check-run: `check`（check-assets.yml）success、Workers Builds success。文書の大きさの検査は警告なし（chat-side-operations.md 22,105 bytes〈警告域 25,600〉、純増の検査は比較元 21,568 → 22,105 で FLOOR 23,552 以下）。注記の `failure 鍵の形（AKIA）を含むため mj-logs へ写さない: docs/notes/leak.md` は1件出るが、MWG-05 のコミット（e5a08fe33c）の check-run にも同じものがあり、この変更と無関係（リポジトリに docs/notes/leak.md は無く、ジョブの中の写しの検査が作る例の出力と見える。job の結論は success）
- マージ前に origin/cloudflare を再 fetch し、増えていた b8d1f3c87a（CHAT-1208-GDV-15 のログだけ）を取り込んだ（衝突なし）。テスト再実行: 通過。3文書を変えている未マージの work/ ブランチ: なし。`git merge-base --is-ancestor origin/cloudflare HEAD` を確かめ、`git push origin work/1208-mwg:cloudflare` でマージした（b8d1f3c87a..f8d82c5fbf）
- マージで動いた check-run（f8d82c5fbf）: Workers Builds success、notify・patrol は skipped。check-assets.yml は `work/**` への push だけが契機で、cloudflare への push では動かない。文書の大きさの検査は、同じ内容（3文書は同一）の作業ブランチの push の結果（上の行）で確かめた

## 報告

- 状態: 完了
- ブランチ: work/1208-mwg
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-MWG-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-mwg
- 確認用URL: なし（ドキュメントだけで、ページは変わらない）
- マージ: 済（b8d1f3c87a..f8d82c5fbf）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f8d82c5f）: https://github.com/retroeater/mj-logs/tree/main/guide/f8d82c5f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f8d82c5f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f8d82c5f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f8d82c5f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f8d82c5f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f8d82c5f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f8d82c5f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

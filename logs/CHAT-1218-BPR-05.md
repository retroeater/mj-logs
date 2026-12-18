# CHAT-1218-BPR-05

- 着手日時: 2026-12-18
- 対象issue: なし
- ブランチ: work/1218-bpr-verify
- 着手時HEAD: bd8028fc85

## 指示

【Claude作成】Claude Code 向け指示：verify の skill を足し、Stop hook のレビューの提案3件を直し、使っていない許可ホスト3件を外す（記事の策 (4)・(8)）
Chat-Ref: CHAT-1218-BPR-05
マージ: 承認済み（チャットで。条件つき。条件は「止まる条件」のとおり）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-bpr-verify を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-bpr-verify の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-bpr-verify を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
記事「Rethinking Claude Code best practices」の策の残りを入れる: (4) 見た目・動きを実際に開いて確かめる手順をまとめた verify の skill、(8) 使っていない許可ホストを外す。あわせて CHAT-1218-BPR-03 のレビューの提案 (1)〜(3) を直し、(4) に `簡略化:` を残す。

### 決定（2026-12-18、平野さん）
- この指示のマージは条件つきで承認する（案A。判断待ちで止める案B は採らない）
- 採否と範囲は既決のとおり: (4) verify の skill を採る・(8) 許可ホストは3件を外し、他団体の公式サイト4件は残す（docs/decisions/operations.md の CHAT-1218-BPR-02 の節）。CHAT-1218-BPR-03 のレビューの提案 (1)〜(3) はこの指示で直し、(4) は直さず `簡略化:` のコメント1行を残す（同 CHAT-1218-BPR-04 の節）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が実物（origin/cloudflare の bd8028fc）で見たこと: 未マージの work/ ブランチに、`.claude/` の下・docs/notes/skills.md・docs/notes/cloud-sessions.md・`scripts/tests/test_stop_tests.py` を変えているものは無い（REST の compare。着手時に確かめ直す）。docs/notes/skills.md に「入れている skill」「Stop hook（mj-stop-tests）」「コンテキストの負荷」の節、docs/notes/cloudflare.md に「work/ ブランチのプレビュー」の項がある
- 外す3件は `ekidata.jp`・`*.googleusercontent.com`・`www.gstatic.com`（CHAT-1217-BPR-01 のログの `## 経過` 3(g) の表で、スクリプト・ワークフローの参照が無いもののうち、他団体の公式サイト4件〈`mu-mahjong.jp`・`npm2001.com`・`rmu.jp`・`saikouisen.com`〉を除いた残り。表と食い違えば止まる）
- 提案の中身は CHAT-1218-BPR-03 のログの `## 報告` の「レビューの提案4件」に従う: (1) 30件で切るテストの境界（29件目の確かめを並べた名前の部分だけにかける・ちょうど30件で「ほか」が出ないことを足す）、(2) `"`・タブ・改行を含む名前の入れ子が `ls-files` の引用で外れない（`ls-files -z` で直す）、(3) docs/notes/skills.md の所要時間の値を BPR-02 の実測に合わせる、(4) `CLAUDE_PROJECT_DIR` がリポジトリの最上位でないとき（直さず `簡略化:`）
- チャット側の案（verify の skill。実物に合わせて変えてよい。変えたら報告に書く）:
  - 置き場は `.claude/skills/verify/SKILL.md`（mj で書く skill。出典・ライセンスの表には「mj で作成」と書く）。書き方は `/writing-for-agents` の skill に従う
  - 中身は新しい手順を作らず、今ある手順への入口にする: 何を変えたら何で確かめるか（手書き・生成のページの見た目 → 作業ブランチのプレビューを headless Chrome で開く〈docs/notes/cloudflare.md「work/ ブランチのプレビュー」、docs/notes/cloud-sessions.md「ローカル確認の代わりにプレビュー」〉、入力の部品 → 操作して確かめる、生成物 → `regenerate-page.yml` の dry_run の差分、Worker → `workers/<名前>/test/`）と、ログに残す証跡の形（docs/notes/self-review.md「検証の証跡」）。手順の本文は写さず、文書の節を指す
  - プレビューの URL はログ・skill に書かない（CLAUDE.md「作業ログ」）
  - 組み込みの `/verify`（記事では設定なしで動く。CHAT-1217-BPR-01 では打っていない）と名前が重なるので、置く前に組み込みの動きを確かめ、置いた後にどちらが使われるかを実測する。重なって困るなら名前を変えてよい（例: `mj-verify`）
  - モデルが自動で使うかは「使う」（見た目・動きを変えた指示の確かめで発火させたい）。description が毎セッション読み込まれる分の増えを測って、docs/notes/skills.md「コンテキストの負荷」に書く
- 許可ホストは update_environment で外す（平野さんの承認の画面が出る）。過去に、足したときに既存の一覧が置き換わったことがある（docs/notes/cloud-sessions.md「ネットワーク」の `www.gstatic.com` の項）ので、前後の get_environment を全件で比べる
- 知見 → 選んだ層 → 理由:

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | 見た目・動きの確かめ方が docs/notes/cloudflare.md・cloud-sessions.md・design.md・self-review.md に散っている | リポジトリの skill（`.claude/skills/verify/`）と docs/notes/skills.md の表 | 記事 6章の verify の skill。確かめの場面で読み込まれ、CLAUDE.md を増やさない。手順の正は今の文書のまま（skill は節を指すだけ） |
  | 使っていない許可ホストが残っている | クラウドの環境の設定と docs/notes/cloud-sessions.md「ネットワーク」 | 記事 5章の「外へ出るものを絞る」。一覧の正は get_environment、記録はこの文書 |

## 手順
1. 着手前の確かめ: (a) 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。(b) `git branch -r --no-merged origin/cloudflare` の各ブランチが、変えるファイルを変えていないかを確かめる。(c) CHAT-1218-BPR-03 のマージ（30bf396fd8）の check-runs のうち、記録の時点で実行中だった `mj-pros-redirect`・`mj-ask` の結果を確かめてログに書く（失敗していれば止まって報告する）。(d) docs/notes/skills.md の「入れている skill」「更新するとき」「Stop hook（mj-stop-tests）」「コンテキストの負荷」、docs/notes/cloud-sessions.md「ネットワーク」の今の内容を読む。
2. Stop hook の直しと verify の skill（ログとは別のコミット）:
   - 提案 (1)(2) は、先に検査を足して直す前のコードで落ちることを確かめてから直す（(2) は `"`・タブ・改行を含む名前の入れ子でテストが回ること）。(3) は docs/notes/skills.md の値、(4) は `簡略化:` のコメント1行（上限と次の一手）
   - verify の skill を書き、docs/notes/skills.md の「入れている skill」の表・「出典・ライセンス・取得時の版」・「コンテキストの負荷」を直す。同じ趣旨の既存の記述は置き換え・拡張する（処理を報告に書く）
   - 確かめ: テスト（Python・JS）、このセッションで Stop hook が動いて止まること（秒数も）、verify の skill が呼べること（`/verify` か付けた名前）と、この指示の差分に対して実際に1回使った結果、新しい文脈のサブエージェントの自己レビュー（docs/notes/self-review.md。往復は2回まで）、`check-assets.yml` の手動実行
3. 許可ホスト: get_environment で環境「Claude-iPhone」の許可するホストを全件ログに書き、3件を update_environment で外し、もう一度 get_environment で「3件だけが減り、残りは同じ」を確かめる。docs/notes/cloud-sessions.md「ネットワーク」の3件の記述を、外した日と理由つきに直す。update_environment が使えない・平野さんの承認が15分以内に得られないときは、ホストは変えずに「判断が必要なこと」に平野さんの手作業（設定の画面で外す3件の名前）を書き、文書も直さずに、手順2 の分だけで条件を見てマージへ進む

## 止まる条件
- 手順1 (a)(b)(c) に当たる（未マージの work/ ブランチが、変えるファイルの同じ箇所・節を変えている。同じファイルの別の箇所の変更では止まらず、ログに書く）
- 前提が実物と食い違う（外す3件が CHAT-1217-BPR-01 の表と合わない、hook・テストのファイル名が違う など）
- update_environment の後、3件のほかのホストが変わっていた（すぐ元の一覧に戻し、戻せなければ止まって、元の全件を報告に書く）
- マージの条件（1つでも満たさなければ、マージせずに判断待ちで止まる）:
  - テスト（Python・JS）がすべて通り、`check-assets.yml` の手動実行が success
  - Stop hook がこのセッションで「通れば止まる」を満たし、ターンの終わりに足される時間が90秒以内。BPR-03 までのテスト（3回で打ち切り・docs だけの差分では回らない・故障で止め続けない・入れ子があっても回る・本物の index を変えない）が通ったまま
  - 自己レビューの要修正が0件（生成物・画面・データを変えない要修正は直して上限内で再レビューし、0件になった場合を含む。上限超え・2回目の後の直しは止まる）。提案は直さず「判断が必要なこと」に書く
  - 差分が `.claude/hooks/` の下・`.claude/skills/verify/`（または付けた名前）の下・`scripts/tests/` の下・docs の下（docs/logs・docs/decisions を含む）だけ。`.claude/settings.json` と範囲の外を変える必要が出たら、マージせずに止まる
  - docs/instruction-template.md・CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md は変えない（docs/instruction-template.md は警告域まで4バイトで、足せない）
- Stop hook の不具合でこのセッションが終われなくなった・通常の作業が止まった（`.claude/settings.json` の `hooks.Stop` を Edit で外して元に戻し、止まって報告する）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には、verify の skill の全文と、外した後の許可するホストの全件を引用する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-BPR-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bd8028fc）: https://github.com/retroeater/mj-logs/tree/main/guide/bd8028fc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bd8028fc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bd8028fc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bd8028fc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bd8028fc/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bd8028fc/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bd8028fc/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8400ea4d.md

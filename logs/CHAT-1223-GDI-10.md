# CHAT-1223-GDI-10

- 着手日時: 2026-12-23
- 対象issue: #492
- ブランチ: work/1223-gdi-premerge
- 着手時HEAD: 681af9f2

## 指示

【Claude作成】Claude Code 向け指示：マージ前の確認（再 fetch・祖先・送る範囲）をスクリプトにする（#492 の案11）

Chat-Ref: CHAT-1223-GDI-10

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi-premerge を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi-premerge の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-gdi-premerge を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

ガイド文書の棚卸しの改善案（#492）の案11。cloudflare へ push する直前の確認が、docs/notes/branch-operations.md の数か所と CLAUDE.md にコマンドで書かれている。1つのコマンドにまとめ、文書の側は短くする。

### 決定（2026-12-23、平野さん）

- 案11を作る（見送る案は採らない）
- 次の3つをすべて満たせば、そのまま cloudflare へマージしてよい（ほかの問いと分けて単独で伺った。差分の要点を見てから決める案は採らない）
  - スクリプトは読むだけで、push やファイルの変更をしない
  - 確かめる中身は今の手順と同じで、減らさない
  - テストと検査が通り、レビューで直すべき点が残っていない

### 前提（チャット側。平野さんの決定ではない）

- 実物は 2026-12-23 16:25 ごろの origin/cloudflare で読んだ。案ごとに分けた作業で、CHAT-1223-GDI-09（案20、完了）の続きではない。同じ論点の往復は起きていない
- 「読むだけ」は、作業ツリー・コミット・リモートを変えないこと。再 fetch による手元の追跡ブランチ（origin/cloudflare）の更新は、今の手順にある確認の一部なので含めてよい
- チャット側の案（実物に合わなければ、同じ目的の別の形を選んでよい）:
  - 確かめるのは、再 fetch・origin/cloudflare が HEAD の祖先か・送るファイルの一覧。送ってよい範囲を選べるようにする（成果物のマージは制限なし、最終ログの追いの push は docs/logs だけ、マージしない指示のログは docs/logs と docs/decisions だけ）
  - 通らなければ 0 以外で終わり、次にすること（マージする・止まる）を1行で出す。fetch が失敗したときも通さない
  - 通ったら、次に打つ push のコマンドを表示する（実行はしない）
- check-assets の success の確認は mj-git-guard が push のときに見ているので、スクリプトに写さない。hook は変えない
- CHAT-1223-GDI-09 の報告のうち事実の古い所を、この指示で一緒に直す（下の手順3）。「フォールバック実行」と書いた仮置きはそのままでよい
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| push 直前の確認が数か所にコマンドで書かれ、毎回手で打っている | 計算的センサー（スクリプト）。ガイド文は指すだけに短くする | 祖先の判定とファイルの範囲は機械で決まる。規則は増えず、確かめる中身も変わらない |

## 手順

1. 確認のスクリプトを scripts/ に置く（標準ライブラリだけ）。検査を scripts/tests/ に足す。一時のリポジトリで、祖先のとき・祖先でないとき・範囲の外のファイルが混ざったとき（改名の元の側を含む）・fetch が失敗したとき・送るものが無いときを確かめ、実行の前後で作業ツリーとコミットが変わらないことも見る。
2. 文書の同じ確認の記述を、スクリプトを動かす文に置き換える。CLAUDE.md「ブランチ運用」のマージの行と、docs/notes/branch-operations.md「マージするとき」「ログと決定だけが未マージのブランチ」が対象で、ほかに同じ確認を push の前の手順として書いている所があれば直す（作業ブランチの用意のための祖先の判定など、別の目的のものは変えない）。理由の文・やり直しの回数・止まる条件は残す。前にあった確かめが1つも減っていないことを、前後の対応の表にしてログに書く。scripts/ の説明の一覧に載せる決まりに従う。
3. 事実の古い所を直す: docs/notes/github-actions.md「run-daily.yml」の「今 cron が残るのは月次の2つのワークフローだけ」（実物の `.github/workflows/` で `schedule` の有無を確かめて書く）と、docs/handover.md の関連文書の表の scheduler-worker.md の行の古い語・節の名前。
   その後、この指示自身のマージで新しいスクリプトを使って確かめ、出力をログに書く（使う前に、今までのコマンドの結果と同じになることも1回確かめる）。決定を docs/decisions/operations.md に記録し、CHAT-1223-GDI-01 の節の案11に「→ 済」（この指示）の注記を付ける。マージの後、#492 に結果をコメントする（閉じない）。

## 止まる条件

- 前提が食い違う、#492 に作業中の着手中コメントがある（CHAT-1223-GDI-01〜09 のものを除く）
- 今の手順と同じ確かめにできない所がある、または確かめを減らす・規則を変える必要が出た
- `.claude/` の hook・settings を変える必要が出た、新しい依存が要る
- origin/cloudflare との差分が次の範囲を出る: scripts/（新しいスクリプト）、scripts/tests/、CLAUDE.md（マージの行）、docs/notes/branch-operations.md、手順2で見つけた同じ確認の行、docs/notes/static-generation.md（スクリプトの説明）、docs/notes/github-actions.md と docs/handover.md（手順3の所）、docs/decisions/operations.md、docs/logs/。範囲の外の食い違いは直さずに報告か issue に書き、範囲の内の直しは「マージ:」の行のとおり進める
- 自己レビューの要修正は、直して docs/notes/self-review.md「収束」の上限の内で再レビューする。上限を超えたら止まる
- テストが1件でも落ちる、または check-assets が success にならない（この変更と無関係な失敗なら、原因を報告に書いて止まる）
- 未マージの work/ ブランチが、変える文書の同じ行・節を変えている（重なる所だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。#492 は open で、着手中コメントは CHAT-1223-GDI-01〜09 のものだけ。着手中コメント: https://github.com/retroeater/mj/issues/492#issuecomment-7987006831
- 未マージの work/ ブランチの重なり: work/1223-srv-bundle（CLAUDE.md の Bootstrap の行、branch-operations.md「生成物を含む作業ブランチを…」、static-generation.md）、work/1221-top・work/1223-abt（static-generation.md「ページの一覧」）、work/1103-ryo5・work/1223-aut-threat（github-actions.md）は、どれも変えた行と別の所。外したものは無い

### スクリプト（`scripts/check_before_merge.py`）

- 範囲は `merge`（制限なし）・`logs`（docs/logs だけ）・`logs-decisions`（docs/logs と docs/decisions だけ）。既定は持たず、必ず選んで渡す（追いの push で範囲の確かめを忘れないため）
- 再 fetch は `+refs/heads/cloudflare:refs/remotes/origin/cloudflare` を明示する（クローンの追跡の設定によらず origin/cloudflare を進める）
- 前の手順に無かった「通らない」が2つある: 送るコミットが無いとき、作業ブランチの上にいないとき（detached HEAD・cloudflare）。どちらも正しい push のコマンドを出せないため
- 検査は `scripts/tests/test_check_before_merge.py` の11件。一時のリポジトリで動かし、実行のたびに前後で作業ツリー・手元のブランチ・リモートが変わらないことも見る

### 前にあった確かめと、後の対応

| 前（場所） | 後 |
|---|---|
| CLAUDE.md「ブランチ運用」: push 直前に再 fetch して祖先を確かめる | `check_before_merge.py merge` |
| branch-operations.md「マージするとき」マージの手順: 必ず再 fetch・祖先 | 同上。巻き戻しの理由の文は残した |
| 同、最終ログの追いの push: 再 fetch・祖先 | `logs` |
| 同: `git diff --no-renames --name-only origin/cloudflare...HEAD` がすべて docs/logs/ の下 | `logs`（同じ比べ方で、移動元も見る） |
| 同: ほかのファイルが混ざっていたら push せずに止まる | 文を残した。スクリプトも 1 で終わる |
| 同: 祖先が偽なら取り込み・push・確かめ直し、やり直しは1回、だめなら「エラー」に書く | 文を残した（変更なし） |
| 同「マージしない指示のログ」: docs/logs/ と docs/decisions/ の下だけ | `logs-decisions` |
| 同「ログと決定だけが未マージのブランチ」の手順3: 再 fetch・祖先・範囲 | `logs-decisions` |
| check-assets の success | 変更なし（mj-git-guard が見る） |

- 変えていない祖先の判定: 「ログと決定だけが未マージのブランチ」の手順1（ほかのブランチを取り込む前の用意）、docs/notes/cloud-sessions.md「作業ブランチの用意」、docs/instruction-template.md の続きの作業の行（どれも push の直前の確認ではない）

### 事実の直し

- `.github/workflows/` に `schedule:` は0件。github-actions.md「run-daily.yml」を「`schedule` は 2026-12-01 に月次の2つから外し、今はどのワークフローにも無い」に直した
- docs/handover.md の関連文書の表の scheduler-worker.md の行を「定期実行を起動する Worker」「スケジュールの直し方」に直した

### 自己レビュー（サブエージェント、2回）

1回目（26f814a672）:

| 指摘 | 扱い |
|---|---|
| 要修正: `test_narrow_refspec` は refspec を外しても通る（fetch の失敗でも 1 になる） | 直した（1c744a7911。理由の文まで見る。外すと落ちることを写しで確かめた） |
| `diff.relative` の設定で下のディレクトリから動かすと、外のファイルを見落とす（前の手順のコマンドも同じ） | 直した（`--no-relative` と検査） |
| detached HEAD・`logs` の範囲の末尾の `/` の検査が無い | 足した |
| fetch の時間切れ・祖先の判定が 0・1 以外の検査が無い | 見送り（どちらも止まる側に倒れる） |
| UTF-8 でないファイル名は traceback で 1 になる | 見送り（通さない。リポジトリにそうした名前は無い） |
| 範囲の外が101件以上のときの案内のコマンドが全件を出す | 見送り（表示だけ） |

2回目（26f814a672..1c744a7911）: 要修正・任意とも無し

### マージ

- 1回目の検査（check-assets、run 51297478433、1c744a7911）: success。その後 cloudflare が進んだので、スクリプトは「祖先でない」で 1 を返した（今までの `git merge-base --is-ancestor` も 1）。cloudflare を取り込んだ（衝突なし。docs/notes/github-actions.md は自動で合わさった）
- 取り込んだ後のテストの全件: 4321 件 OK。今までのコマンド（祖先は真、`git diff --no-renames --name-only origin/cloudflare...HEAD` は9ファイル）とスクリプトの終了コード・ファイルの一覧が一致した。スクリプトの出力:

```
origin/cloudflare は HEAD の祖先。送るコミット 5 件・ファイル 9 件:
  CLAUDE.md
  docs/decisions/operations.md
  docs/handover.md
  docs/logs/CHAT-1223-GDI-10.md
  docs/notes/branch-operations.md
  docs/notes/github-actions.md
  docs/notes/static-generation.md
  scripts/check_before_merge.py
  scripts/tests/test_check_before_merge.py
通った（merge）
次にすること: git push origin work/1223-gdi-premerge:cloudflare
```

- 1回目の push は mj-git-guard が止めた（取り込みで github-actions.md が両側の変更の合わさった中身になり、検査のやり直しが要る形）。hook の直し方のとおり検査を回し（run 51297866267、0510ea9773、success）、スクリプトを通し直してから push した
- マージの push の範囲: `ed7bd91e4c..0510ea9773`
- #492 に結果をコメントした: https://github.com/retroeater/mj/issues/492#issuecomment-7987262378

## 報告

- 状態: 完了
- ブランチ: work/1223-gdi-premerge
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-GDI-10.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-gdi-premerge
- 確認用URL: なし
- マージ: 済（0510ea9773）
- issue: #492（コメントのみ。open のまま）
- 判断が必要なこと: なし
- 未確認の項目:
  - 使い方: `python3 scripts/check_before_merge.py merge`（成果物）・`logs`（最終ログの追いの push）・`logs-decisions`（マージしない指示のログ）。通れば push のコマンドが出る。push は今までどおり自分で打つ
  - 仮置き: 送るコミットが無いときと、作業ブランチの上にいないときも「通らない」にした（前の手順には無い。正しい push のコマンドを出せないため）／ほかの案: 送るコミットが無いときは通す／戻し方: スクリプトの該当の判定を消す
  - 検査（check-assets）の success はスクリプトでは見ない（指示のとおり）。通った後でも、検査が足りなければ push のときに mj-git-guard が止める（今回のマージで1回起きた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7710c010）: https://github.com/retroeater/mj-logs/tree/main/guide/7710c010

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md

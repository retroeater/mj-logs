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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md

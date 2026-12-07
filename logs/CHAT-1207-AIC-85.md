# CHAT-1207-AIC-85

- 着手日時: 2026-12-07
- 対象issue: なし
- ブランチ: work/1207-aic
- 着手時HEAD: abd7047bdc

## 指示

【Claude作成】Claude Code 向け指示：docs/notes/glossary.md の古い参照1行を直す Chat-Ref: CHAT-1207-AIC-85 マージ: ドキュメントのみなので完了報告のうえ cloudflare へ入れてよい（変わるのは docs/notes/glossary.md・docs/logs だけ） 貼る時機: いつでも（CHAT-1207-AIC-84 の変更は cloudflare に入っている〈074bfdbfb3・79ce2e17e0〉） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-aic の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-aic を続けて使う（CHAT-1207-AIC-84 と同じ）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ origin/cloudflare から作り直してよい。手順は docs/notes/cloud-sessions.md「作業ブランチの用意」 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1207-AIC-84 の報告の「判断が必要なこと」で見つかった、docs/notes/glossary.md の古い参照を直す。
決定（2026-12-07、平野さん）

* glossary.md 55行目あたりの「docs/instruction-template.md の「シート・SNS ブックなどデータが変わった後」など」の参照を、今の場所に直す（AIC-84 への答え）

前提（チャット側。平野さんの決定ではない）

* 今の場所は `docs/notes/sheet-instructions.md`（AIC-84 で chat-routines.md から移した。チャット側が mj-logs の guide/8514ca78 で読んだ）。見出しの言い回しが移した先で変わっていれば、実物に合わせる
* 直すのは参照の場所だけで、glossary.md のその行のほかの文（「スプレッドシート」と「シート」の書き分け）は変えない
* glossary.md のほかの行にも、AIC-84 で移した7行の元の場所を指す参照があれば、同じように直してよい（無ければ何もしない）

手順

1. glossary.md と、docs/ 全体で、AIC-84 で移した7行の元の場所（instruction-template.md・chat-side-operations.md・chat-routines.md の該当の節）を指す参照を grep し、表（ファイル・行・今の参照・直すか）を `## 経過` に書く。docs/notes/glossary.md の外にあれば、直さずに表に書くだけにする（範囲の外）
2. glossary.md の該当の行を直し、検査のテスト全体（check-assets と同じもの）を流して通ることを確かめてから cloudflare に入れる

止まる条件

* 該当の行が無い・参照先が sheet-instructions.md に無く、どこを指すべきか判断が要る
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が glossary.md の同じ行を変えている。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* cloudflare への push が権限判定で3回とも実行されない（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直した行の前後と、glossary.md の外で見つかった参照があればその表を書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-AIC-85.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は、指示文の最後の行と一致した。
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無い。指示文の冒頭の行は、改行が抜けて1段落で貼られていた。中身は欠けていないので、そのまま写した。
- 同じ Chat-Ref のコミットとログは無い。対象の issue は無い。
- 作業ブランチ: work/1207-aic はリモートにあり、マージ済み（8514ca78c4）。origin/cloudflare（abd7047bdc、FLT-12 のマージで進んでいた）へ早送りして使った。
- 未マージの work/ ブランチ（1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1205-top）は、どれも glossary.md を変えていない。
- この指示は CHAT-1207-AIC-84 の判断待ちへの答え。AIC-84 のログの状態の末尾に ` / 続き: CHAT-1207-AIC-85` を足した（docs/notes/branch-operations.md「作業ログの寿命」）。

### 1. 参照の洗い出し

AIC-84 で移した7行の元の場所を指す参照を、docs/ と CLAUDE.md で grep した（docs/logs は除く）:

- 古い場所の名前（instruction-template.md・chat-side-operations.md・chat-routines.md）と、7行の語（スプレッドシート・シート・データが変わった・行数・マスタのタブ・貼ってもらう・動画ID）の組み合わせ
- 節の名前（instruction-template.md「書き方の注意」・chat-side-operations.md「止まる条件と検証の指定」・chat-routines.md「指示の種類ごとの確かめ」）
- 7行の事例の番号・語（#523・#367・1列1行・行数の止まる・`regenerate-page.yml の作業ブランチの ref`）を handover-archive-2026.md の中で

| ファイル | 行 | 今の参照 | 直すか |
|---|---|---|---|
| docs/notes/glossary.md | 55 | 「docs/instruction-template.md の「シート・SNS ブックなどデータが変わった後」など」 | 直した（下） |
| docs/notes/handover-archive-2026.md | 1051 | 見出し「docs/instruction-template.md の「スプレッドシートを読み書きする実行」の行の事例（2026-11-16 の申送り、CHAT-1116-ACF-49）」 | 直さない（範囲の外。2026-11-16 時点の場所を書いた過去の記録） |
| docs/decisions/operations.md | 2429・2434 | (p) を docs/instruction-template.md の行に移した記録（2026-11-16） | 直さない（範囲の外。決定の記録） |
| docs/decisions/operations.md | 3464・3481・3483 | AIC-84 の節の、移す前の場所の記録 | 直さない（範囲の外。移したことの記録そのもの） |

- 節の名前で当たったものは、どれも移していない規則を指していた（chat-routines.md 130行目〈生成物を含む変更の止まる条件〉、handover-archive-2026.md 1043・1073・1081・1090・1103・1111行目）。表には入れていない。
- glossary.md の中で、ほかに7行の元の場所を指す行は無い。

### 2. 直したもの（8227fe6830）

- docs/notes/glossary.md 55行目（変えたのは参照の場所だけ。「スプレッドシート」と「シート」の書き分けの文は変えていない）:
  - 前: 「（docs/instruction-template.md の「シート・SNS ブックなどデータが変わった後」など）」
  - 後: 「（docs/notes/sheet-instructions.md の「シート・SNS ブックなどデータが変わった後」など）」
- 移した先の言い回し: sheet-instructions.md に「シート・SNS ブックなどデータが変わった後」の語は、そのまま1か所ある。
- テスト全体（`python3 -m unittest discover -s scripts/tests`。check-assets と同じもの）: OK。`workers/` は変えていないので、workers のテストは対象外。

### 3. 決定の記録

- docs/decisions/operations.md の末尾に「## 2026-12-07（CHAT-1207-AIC-85）」を足した。
- 「マージ:」の行は、変わるファイルを glossary.md と docs/logs だけとしている。ただし CLAUDE.md「作業ログ」は、指示の完了時に「決定」節を docs/decisions に足すことを求めている。個別の指定より規則の側を優先した（CLAUDE.md「Chat-Ref」）。

## 報告

- 状態: 完了
- ブランチ: work/1207-aic
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1207-AIC-85.md
- 比較URL: https://github.com/retroeater/mj/compare/abd7047bdc...work/1207-aic
- 確認用URL: なし（ドキュメントとログだけ）
- マージ: 済み（ドキュメントのみ）。cloudflare bfa46e1df0（`abd7047bdc..bfa46e1df0`、push は1回で通った）。マージの前にテスト全体が OK。最終ログは docs/logs だけの追いの push で入れた
- issue: なし（対象の issue は無い）
- 判断が必要なこと: なし（glossary.md の外で見つかった参照は、どれも過去の記録で直さない。表は「## 経過」の「1. 参照の洗い出し」）
- 未確認の項目: なし
- エラー: なし（「マージ:」の行の範囲の外の docs/decisions/operations.md に決定を足した。CLAUDE.md の規則による。「## 経過」の「3. 決定の記録」）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c1128f4b）: https://github.com/retroeater/mj-logs/tree/main/guide/c1128f4b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

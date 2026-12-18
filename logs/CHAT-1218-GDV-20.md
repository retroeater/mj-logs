# CHAT-1218-GDV-20

- 着手日時: 2026-12-18
- 対象issue: #492
- ブランチ: work/1218-gdv-lines
- 着手時HEAD: 4201d655c9

## 指示

【Claude作成】Claude Code 向け指示：雛形の冒頭の行を空行で区切る（整形された表示からコピーしても行が分かれて届くようにする）

Chat-Ref: CHAT-1218-GDV-20

マージ: 承認済み（チャットで。条件つき。2026-12-18、平野さん。条件は「止まる条件」の「マージの条件」の4つで、1つでも満たさなければマージせずに止まる）

貼る時機: CHAT-1218-GDV-19 の完了または判断待ちの後（0章で、origin/cloudflare の docs/logs/CHAT-1218-GDV-19.md の `## 報告` に「状態: 完了」があることを確かめ、無ければ何もせず止まる）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-gdv-lines の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1218-gdv-lines を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
チャット側が渡す指示文の冒頭の行（題・Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・作業ブランチの片付け）が、Code に1段落につながって届くことが続いている（CHAT-1208-GDV-06・13・14・16、CHAT-1218-GDV-18・19 などのログの経過）。docs/instruction-template.md のコードブロックの冒頭の行を空行で区切り、行が分かれて届くようにする。行の文面と、受け手が確かめる4行（Chat-Ref・マージ・貼る時機・共通手順）の中身は変えない。

### 決定（2026-12-18、平野さん）
- 雛形の冒頭の行の間に空行を入れる（案 A。このままにする案 B は採らない）。ログの冒頭の行を機械で読む箇所への影響を確かめてから直す
- この指示のマージは、「マージの条件」の4つを満たすことを条件に承認した（上の問いと分けて単独で聞いた）
- 平野さんは、指示文を添付のカードを開いた画面からコピーして貼っている（平野さんの申告）

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由（チャット側の案）:

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | 指示文の冒頭の行が、空行なしで並んでいるため、整形された表示（Markdown の表示）からコピーすると1段落につながって届く。ログの「指示」欄も1段落のまま公開の mj-logs に写り、受け手が行の欠けを見落とすおそれがある | ガイド文（docs/instruction-template.md のコードブロックの冒頭に空行を入れ、前書きに1項を足す） | 計算的センサー: 指示文はチャットで書くので、書く時点では検査できない。推論的センサー: 受け手の「雛形の行の欠け」の確かめ（CLAUDE.md「Chat-Ref」）はもうあり、行が詰まっても中身がそろっていれば止まらない。詰まること自体を防ぐには、雛形の形を変えるのが元から直す方法 |

- 原因の見立て（チャット側。表示の仕組みを確かめたわけではない）: Markdown では、空行をはさまない連続した行は1つの段落として表示される。カードを開いた画面は .md を整形して表示するので、そこからコピーすると冒頭の行の改行が落ちる。ログの経過の「見出しから作業ブランチの片付けの行までが1行につながった」と範囲が合う
- この指示文そのものを、冒頭の行を空行で区切った新しい形で書いた（試しを兼ねる）。着手時に、この指示文が行の分かれた形で届いたか、1段落につながって届いたかを経過に書く（届いた形はログの「指示」欄で分かる）
- 機械の側への影響（チャット側が origin/cloudflare を `git grep` で見た。着手時に確かめ直す）: `共通手順`・`貼る時機`・行頭の `マージ:` を読む箇所は scripts・.claude・.github・workers に0件。`Chat-Ref:` を読む `scripts/chat_ids.py` の `TRAILER_RE` はコミットメッセージのトレーラが対象で、ログの「指示」欄は読まない見込み（要確認）
- 直す形の案（文面は実物に合わせてよい。行の文面は変えない）:
  - コードブロックの冒頭の5行（題・Chat-Ref・マージ・貼る時機・共通手順）の間に、空行を1行ずつ入れる
  - 前書きに1項を足す: 「冒頭の行（題・Chat-Ref・マージ・貼る時機・共通手順）と作業ブランチ・作業ブランチの片付けの行は、1行ずつ空行で区切って書く（整形された表示からコピーしても行が分かれて届くように）」。既存の項（「作業ブランチ」の行の文面・片付けの行の文面・貼る時機の項）に同じ趣旨を足す形でもよい
- 今のサイズ（mj-logs の最新のガイドでチャット側が測った）: docs/instruction-template.md 10,327 バイト、警告域 12,288（値の正は `.github/workflows/check-assets.yml`）。増えるのは150バイト前後の見込み
- 変える範囲: CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/decisions/・docs/logs/（実際に変える見込みは docs/instruction-template.md・docs/decisions/・docs/logs/ だけ。指示文の冒頭の形を例として写している文書がほかにあれば、同じ形に直す）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#492 にほかのセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。この指示文が届いた形（冒頭の行が分かれているか）を経過に書く。
2. 指示文の冒頭の行・ログの「指示」欄を機械で読む箇所を、scripts・.claude・.github・workers とそのテストで洗い出し（検索語と結果を経過に書く）、空行で壊れないことを確かめる。docs/instruction-template.md を前提の案のとおり直し、範囲の中で指示文の冒頭の形を例として写している箇所があれば同じ形に直す。前後の `wc -c` と `git diff` を経過に書く。
3. 作業ブランチへ push し、check-assets とテストの結果を経過に書く。マージの条件を確かめてマージする。#492 に結果をコメントする（#492 は閉じない）。

## 止まる条件
- 0章の確認が一致しない、「貼る時機」の前提が満たされていない
- 同じ論点の open issue がある、#492 にほかのセッションの着手中のコメントがある
- 雛形の今の内容が前提と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい）
- マージの条件（1つでも満たさなければ、マージせずに判断待ちで止まる）:
  - 差分が docs/instruction-template.md・docs/decisions/・docs/logs/ だけである（範囲の中のほかの文書の例を直したときは、その文書と直した箇所を報告に書き、マージせずに止まる）
  - 変えたのがコードブロックの冒頭の空行と前書きの1項だけで、行の文面・ほかの規則を変えていない
  - 指示文の冒頭の行・ログの「指示」欄を機械で読む箇所が無い、または空行で壊れないことを確かめた（壊れる箇所があれば、直さずに報告して止まる）
  - docs/instruction-template.md が警告域を下回り、作業ブランチの check-assets とテストが成功している
- 範囲の外（スクリプト・hook・ワークフロー・skill）の食い違いは直さずに報告か issue に書く
- 未マージの work/ ブランチが docs/instruction-template.md のコードブロックの冒頭・前書きの同じ項を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-GDV-20.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾の行は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 貼る時機: origin/cloudflare の docs/logs/CHAT-1218-GDV-19.md の `## 報告` に「状態: 完了」あり
- 同じ Chat-Ref のコミット: `git log --all --grep="CHAT-1218-GDV-20"` で0件
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行あり（欠けなし）
- **届いた形: 冒頭の行（題・Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・作業ブランチの片付け）は、1行ずつ空行で区切られた形で届いた（1段落につながっていない）。** GDV-18・19 は同じ7行が1段落につながって届いた
- 起動時の CLAUDE.md: `git log HEAD..origin/cloudflare -- CLAUDE.md` は0件
- 作業ブランチ: work/1218-gdv-lines はローカル・リモートとも無し。`git checkout -b work/1218-gdv-lines origin/cloudflare`

### 手順1: issue・着手中

- 同じ論点の issue: `search/issues` で「空行」「1段落」「冒頭の行」「指示文 改行」「コピー 改行」を検索（クローズ済みを含む）。指示文の冒頭の行が詰まって届く件の issue は無し（#492 はこの指示の対象）
- #492: 直前のコメントは GDV-18 のマージの結果・GDV-19 の記録（どちらもこのセッション）。ほかのセッションの着手中は無し。着手中のコメントを書いた（https://github.com/retroeater/mj/issues/492#issuecomment-7835548924 。本文・状態・ラベルは変えていない）
- 届いた形: 冒頭の7行は1行ずつ空行で区切られて届いた（上の「経過」の最初の箇条と「指示」欄のとおり）

### 手順2: 機械で読む箇所の洗い出しと直し

`git grep -n -F <語> -- scripts .claude .github workers`（テストを含む）の結果:

| 検索語 | 当たり | 空行で壊れるか |
| --- | --- | --- |
| `共通手順` | 0件 | — |
| `貼る時機` | 0件 | — |
| `マージ:` | `.claude/hooks/mj-git-guard.py` 10行目のコメント（「指示文の「マージ:」の行で決める」）だけ。読む処理は無い | 壊れない |
| `Chat-Ref:` | `scripts/chat_ids.py` の `TRAILER_RE`（20行目）と、そのテスト・`test_git_guard.py` のコミットメッセージの例。`TRAILER_RE` を当てるのは `ids_in_message()` で、入力は `git log --format=...%B`（コミットメッセージ。51行目）。ログのファイルは名前だけ読む（55行目、`--name-only -- docs/logs`）。ログの「指示」欄は読まない | 壊れない |
| `## 指示` | `scripts/cleanup_logs.py` 76行目（`outside_fences()` の docstring）と、そのテスト・`test_morning_report.py` の例 | 壊れない（下） |
| `【Claude作成】` | hook 2本の先頭のコメントだけ | — |
| `作業ブランチ:` | `scripts/morning_report.py` の「前日の作業ブランチ:」（Actions の使用量の行。ログとは無関係）とそのテスト | — |
| `作業ブランチの片付け` | 0件 | — |

ログ（`docs/logs/`）を読む・写すスクリプト（`git grep -l -e docs/logs -e logs/CHAT -- scripts .claude .github workers` のうちテスト以外）: `cleanup_logs.py`・`morning_report.py`・`sync_logs.py`・`sync_all_logs.py`・`sync_guides.py`・`chat_ids.py`（ほかの当たりは過去のログへのリンクのコメント・verifier-mj の skill）。

- `cleanup_logs.py` の `parse_report()`: コードブロックの外の行のうち、行の全体が `## 報告` の最後の一致から後ろの `- 項目: 値` を読む。冒頭の行の並び・空行は読まない
- `morning_report.py` の `unreported_logs()`: `## ` で始まる見出しの最後が `## 報告` かと、`- 着手日時:` の行だけを読む。冒頭の行は `## ` でも `- 着手日時:` でも始まらない
- `sync_logs.py`・`sync_all_logs.py`・`sync_guides.py`: ファイルを丸ごと写す（パスの `docs/logs/CHAT-*.md` で選ぶ）。中身の行は読まない

指示文の冒頭の行・ログの「指示」欄を行で読む箇所は無く、空行で壊れるものは無い。

範囲の中で冒頭の形を例として写している箇所: `git grep -n -e "【Claude作成】Claude Code 向け指示" -e "^Chat-Ref: CHAT-MMDD" -e "^貼る時機:" -e "^共通手順:" -- CLAUDE.md docs/handover.md docs/notes docs/instruction-template.md docs/logs/_template.md` の当たりは docs/instruction-template.md の25〜29行目（コードブロック）だけ。ほかの文書は直していない。未マージの work/ ブランチで docs/instruction-template.md を変えているものは無し。

直し（コミット dd364f1b11）。`wc -c docs/instruction-template.md`: 10,327 → 10,595（+268。前書きの1項が 264 バイト、空行が4バイト）。`git diff`:

```diff
@@ -6,6 +6,7 @@
 - 「作業ブランチの片付け」の行の文面（マージを含む指示で「作業ブランチ」の行の次に置く。削除の手順は書かない）: 「作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）」
+- 冒頭の行（題・Chat-Ref・マージ・貼る時機・共通手順）と作業ブランチ・作業ブランチの片付けの行は、1行ずつ空行で区切って書く（整形された表示からコピーしても行が分かれて届くように）
 - 未マージの作業ブランチを続ける指示とマージの指示で、…（変えていない）
@@ -23,9 +24,13 @@
 【Claude作成】Claude Code 向け指示：（題。何をするかを1行で）
+
 Chat-Ref: CHAT-MMDD-XXX-nn
+
 マージ: 承認済み（チャットで）／…（変えていない）
+
 貼る時機: いつでも／…（変えていない）
+
 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり…（変えていない）
```

（diff の文脈行のうち長い行は「…（変えていない）」と略した。行の文面は変えていない。共通手順の行と 0章の間には前から空行がある。作業ブランチ・片付けの行はコードブロックに無く、前書きの項で区切り方を書いた）

### 手順3: push・check-assets・テスト・マージの条件

- 作業ブランチへ push（e4430bc034..dd364f1b11）
- check-assets.yml を work/1218-gdv-lines（dd364f1b11）で手動実行: run 50261311321 は success。出力の行:

  ```
  CLAUDE.md: 21667 bytes (警告域 25600 / 上限 27648)
  docs/handover.md: 22066 bytes (警告域 25600 / 上限 27648)
  docs/notes/chat-side-operations.md: 22177 bytes (警告域 25600 / 上限 27648)
  docs/instruction-template.md: 10595 bytes (警告域 12288 / 上限 14336)
  .claude/rules/*.md の合計: 3364 bytes (警告域 8192 / 上限 10240)
  docs/notes/chat-side-operations.md: 比較元 4201d655c から変わっていない
  ℹ tests 311
  ℹ fail 0
  Ran 3489 tests(discover は 3489 件)
  OK
  ```

  `::warning::` は出ていない（ログの当たり2件はどちらも検査の段の `echo` の文）
- 手元: `python3 -m unittest discover -s scripts/tests` は OK（skipped=1）、`node --test scripts/tests/js/*.test.js` は 286件 fail 0
- 自己レビューのサブエージェント: 変えたのは docs だけ（CLAUDE.md「判断・作業の原則」・docs/notes/self-review.md「対象」の外）なので行っていない

| マージの条件 | 結果 |
| --- | --- |
| 差分が docs/instruction-template.md・docs/decisions/・docs/logs/ だけ | 満たす（`git diff --name-only origin/cloudflare...HEAD` は docs/instruction-template.md・docs/decisions/operations.md・docs/logs/CHAT-1218-GDV-20.md）。範囲の中のほかの文書は直していない |
| 変えたのがコードブロックの冒頭の空行と前書きの1項だけ | 満たす（上の diff。行の文面・ほかの規則は変えていない） |
| 冒頭の行・ログの「指示」欄を機械で読む箇所が無い、または空行で壊れない | 満たす（上の表。行で読む箇所は無い） |
| 雛形が警告域を下回り、check-assets とテストが成功 | 満たす（10,595 < 12,288。run 50261311321 success） |

- 決定（docs/decisions/operations.md の CHAT-1218-GDV-20 の節）はマージより前のコミットに入れた。指示文の「決定」欄の3行目（コピーして貼っているという平野さんの申告）は平野さんの判断と読めない事実なので、決定とは分けて「平野さんの申告」として書いた

### マージ

- push の直前に `git fetch origin` し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真を確かめて `git push origin work/1218-gdv-lines:cloudflare`。出力の範囲: `4201d655c9..5986c736dd`（権限判定での拒否なし）。変わったのは docs/ だけで、本番のビルドは走らない
- #492 に結果をコメントした（https://github.com/retroeater/mj/issues/492#issuecomment-7835616994 。閉じていない）
- この最終ログは作業ブランチへ push した後、同じ版を cloudflare へ追いの push で入れる（docs/logs のみ）

## 報告

- 状態: 判断待ち
- ブランチ: work/1218-gdv-lines
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1218-GDV-20.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-gdv-lines
- 確認用URL: なし
- マージ: 済（5986c736dd。`4201d655c9..5986c736dd`。fast-forward）
- issue: #492（結果をコメントした。閉じていない）
- 判断が必要なこと:
  - 指示文の「決定（2026-12-18、平野さん）」の3行目「平野さんは、指示文を添付のカードを開いた画面からコピーして貼っている（平野さんの申告）」は、平野さんの判断ではなく事実の申告と読める（docs/notes/branch-operations.md「指示文の「決定」の欄」）。docs/decisions/operations.md には決定と分けて「平野さんの申告（決定ではない事実として分けた）」と書いた。この書き方でよいか（直しが要らなければ、次にこの系列へ送る指示で、このログの状態を「完了」に、この項を「なし（回答: …）」に直す）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 85062c45）: https://github.com/retroeater/mj-logs/tree/main/guide/85062c45

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/85062c45/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/85062c45/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/85062c45/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/85062c45/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/85062c45/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/85062c45/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/19abde6d.md

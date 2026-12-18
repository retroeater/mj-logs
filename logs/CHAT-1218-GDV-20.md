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

## 報告

- 状態: 対応中
- ブランチ: work/1218-gdv-lines
- ログ: https://github.com/retroeater/mj/blob/work/1218-gdv-lines/docs/logs/CHAT-1218-GDV-20.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-gdv-lines
- 確認用URL: なし
- マージ: 未
- issue: #492
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4201d655）: https://github.com/retroeater/mj-logs/tree/main/guide/4201d655

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/19abde6d.md

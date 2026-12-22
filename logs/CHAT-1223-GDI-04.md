# CHAT-1223-GDI-04

- 着手日時: 2026-12-23
- 対象issue: #565・#492
- ブランチ: work/1223-gdi-start
- 着手時HEAD: e8a13770

## 指示

【Claude作成】Claude Code 向け指示：会話の始めに読む文書の指定を1か所にし、参照切れのテストの残り2件を直して #565 を閉じる

Chat-Ref: CHAT-1223-GDI-04

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi-start を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi-start の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-gdi-start を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

ガイド文書の棚卸しの改善案（#492）の案5として、チャット側が会話の始めに読む文書の指定を docs/notes/chat-side-operations.md の1か所にする。あわせて、文書の参照のテスト（#565）の残り2件を直して #565 を閉じる。

### 決定（2026-12-23、平野さん）

- この指示の変更は、テストと検査がすべて通り、差分が「会話の始めに読む文書の指定」「参照のテストの残り2件」「決定の記録」の3つの範囲に収まっていれば、そのまま cloudflare へマージしてよい（ほかの問いと分けて単独で伺った。差分を見てから決める案は採らない）
- #565 は、残りの2件を直してから閉じる（今すぐ閉じる案は採らない）
- 振り返りの約束から拾った「検査や仕組みにできる候補」6件（#492 の 2026-12-23 のコメント）は、今は作らない。同じ失敗がもう一度起きたものから作る
- プロジェクトの申送りの旧版28件と、中身が空のメモリー6件を消してよい（改善案の案6・案7。チャット側が 2026-12-23 に実施済み）

### 前提（チャット側。平野さんの決定ではない）

- 実物は 2026-12-23 02:55 ごろの origin/cloudflare で読んだ
- 今の食い違い: docs/handover.md「0. 新しい会話の始め方」は「会話開始時に読むのは `docs/handover.md` のみ」と書いている。一方、docs/notes/chat-side-operations.md「読み方」は、始めに mj をつなぎ、プロジェクトのメモリーの preferences も読むとしている。プロジェクトの指示（claude.ai 側。リポジトリの外）は、mj をつなぐ → handover.md と chat-side-operations.md → 話題に関係する最新のログ → preferences.md の順
- チャット側の判断: 正は chat-side-operations.md「読み方」に置く。プロジェクトの指示にも同じ順番が残るが、mj をつなぐ前に読まれる入口なので消せない（チャット側はこの指示では変えない）
- 文面の案（実物に合わせて変えてよい）:
  - chat-side-operations.md「読み方」の「会話の始めに、プロジェクトのメモリーの preferences も読む（…）。」の1行を、次の趣旨に置き換える: 「**会話の始めに読むもの（ここが正）**: (1) mj をつなぐ (2) `docs/handover.md` とこの文書 (3) 話題に関係する最新のログ（下の「作業ログの読み方」） (4) プロジェクトのメモリーの preferences（文書に無い個人の指定はそこにある）」
  - handover.md 0章の「会話開始時に読むのは…のみ」の行と「チャット側（claude.ai）は…を読む」の行を1つにまとめる: 「チャット側（claude.ai）が会話の始めに読むものと順番は `docs/notes/chat-side-operations.md`「読み方」が正（平野さんが毎回定型文を貼る前提にしない、#294）。Claude Code は CLAUDE.md「引き継ぎ」のとおり」。0章のほかの2文（読み直し・大きな作業の区切り）は変えない
  - handover.md の「最終更新」に1行足す（3行以内）
- 参照のテストの残り2件（`scripts/tests/test_doc_references.py`）:
  - (a) `heading_key()` が見出しの末尾の括弧を落とすので、「2026-12-15（CHAT-…）」のような参照は、同じ日付の節があれば Chat-Ref が違っても通る。括弧を落とした残りが日付（`YYYY-MM-DD`）だけになるときは、括弧を落とさない形に直す。手元の写しで試したところ、当たる参照は16件、直した後に新しく落ちるものは0件だった（全参照は532件）
  - (b) docs/notes/live-page-design.md の「採らなかった案」の行が、今の CLAUDE.md に無い「依存は標準ライブラリのみ」を今の規則のように指している。当時の規則だと分かる書き方に直す（決定の中身は変えない）
- 改善案の案10（マージ可否の例外を判定表にする）は、docs/notes/branch-operations.md「条件つき承認の条件と止めるもの」（CHAT-1223-YKW-01）が同じ役目を持ったので、対象が無くなったとみている。平野さんにはそう伝えた
- 未マージの work/ ブランチで、変えるファイルに触れているものは 2026-12-23 02:55 ごろの時点で無かった（着手時に Code が確かめ直す）
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 会話の始めに読む文書が2つの文書で食い違っていた | ガイド文（既存の行の置き換えと統合） | 何を読むかはチャット側の動きで、リポジトリの仕組みでは確かめられない。規則は増えず、書く場所が1つになる |
| 日付の見出しへの参照は、別の指示の節でも通ってしまう | テスト（計算的センサー） | 機械で確かめられる |

## 手順

1. chat-side-operations.md「読み方」と handover.md 0章を、上の案の趣旨で直す。直した後、CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・`.claude/rules/` を「会話の始め」「会話開始」「最初に読む」などの語で検索し（docs/notes/handover-archive-2026.md は除く）、チャット側が始めに読む文書を別に並べている箇所が残っていれば、参照に替える。検索した語と見つけた箇所をログに書く。
2. 参照のテストの (a)(b) を直す。(a) には「同じ日付で Chat-Ref が違えば落ちる」「同じ Chat-Ref なら通る」の検査を足し、足した検査が直す前のコードでは落ちることを確かめる。直した後、日付の見出しへの参照の件数と、新しく落ちた参照の件数をログに書く。
3. docs/decisions/operations.md に、上の「決定」を記録する。CHAT-1223-GDI-01 の節の20件の一覧で、案5・案6・案7に「→ 済」、案10に「→ 対象なし」（理由は上の前提）の注記を付ける。テストの全件と作業ブランチの check-assets を通し、差分が範囲の内であることを確かめてマージする。マージの後、#565 に結果（直した2件と、見出しの改名の約3割を見逃す制限は `簡略化:` のコメントで残していること）をコメントして閉じ、#492 に案5〜7・10の結果をコメントする（#492 は閉じない）。

## 止まる条件

- 前提が食い違う、#565 か #492 に、CHAT-1223-GDI-01〜03 以外の、作業中の着手中コメントがある
- origin/cloudflare との差分が次の範囲を出る: docs/handover.md（0章と「最終更新」）、docs/notes/chat-side-operations.md（「読み方」）、手順1の検索で見つけた箇所（参照に替えるだけ）、docs/notes/live-page-design.md（1行）、scripts/tests/test_doc_references.py、docs/decisions/operations.md、docs/logs/。範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しは「マージ:」の行のとおり進める
- 読む文書の指定のほかに、規則を足す・変える必要が出た
- (a) を直した後に新しく落ちる参照が6件以上ある（5件までは、参照先を実物で確かめて直してよい。直した参照の文書も範囲に含める）
- テストが1件でも落ちる、または check-assets が success にならない（この変更と無関係な失敗なら、原因を報告に書いて止まる）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾が指示文の最後の行と一致。同じ Chat-Ref のコミットなし。#565・#492 は open。着手中コメントは CHAT-1223-GDI-01〜03 のものだけ
- 着手中のコメント: https://github.com/retroeater/mj/issues/565#issuecomment-7962181890 、https://github.com/retroeater/mj/issues/492#issuecomment-7962182291 。コードを直した後・push の前に書いた（順番は規則より遅れた）
- 未マージの work/ との重なり: work/1223-ghf-check が `scripts/tests/test_doc_references.py` の `has_name()` を変えている。この指示は `heading_key()` で別の関数。合わせても（`git merge-tree`）このファイルは衝突しない。ほかに変えるファイルに触れるブランチは無い

### 会話の始めに読む文書（前後）

- docs/notes/chat-side-operations.md「読み方」
  - 前: 「会話の始めに、プロジェクトのメモリーの preferences も読む（文書に無い個人の指定はそこにある）。」
  - 後: 「**会話の始めに読むもの（ここが正）**: (1) mj をつなぐ (2) `docs/handover.md` とこの文書 (3) 話題に関係する最新のログ（下の「作業ログの読み方」） (4) プロジェクトのメモリーの preferences（文書に無い個人の指定はそこにある）。」
- docs/handover.md 0章
  - 前: 「会話開始時に読むのは `docs/handover.md` のみ（平野さんが毎回定型文を貼る前提にしない）。」と「**チャット側（claude.ai）は `docs/notes/chat-side-operations.md` を読む**（#294）。」
  - 後: 「チャット側（claude.ai）が会話の始めに読むものと順番は `docs/notes/chat-side-operations.md`「読み方」が正（平野さんが毎回定型文を貼る前提にしない、#294）。Claude Code は CLAUDE.md「引き継ぎ」のとおり。」
- docs/handover.md「最終更新」: 1行足し、3行に収めるため #490 の行を消した
- 検索した語: 「会話の始め」「会話の開始」「会話開始」「最初に読む」「まず読む」「新しい会話」「始めに読」「はじめに読」「再開するとき」「開始時に読」「会話を始め」「チャットの始め」「チャットを始め」「読む順」「読む文書」「始めに」「冒頭で読」「毎回読」「preferences」
- 見つけた箇所: 始めに読む文書を別に並べている所は上の2文書のほかに無い。変えなかったもの: chat-routines.md「期日とカレンダー」（予約が届いたときの読み直しで場面が違う）、CLAUDE.md「引き継ぎ」（Claude Code 向け）、handover.md の冒頭「最初に読む文書」（「読み方」の (2) と合う）

### 参照のテスト

- (a) `heading_key()`: 括弧を除いた残りが `YYYY-MM-DD` だけなら、括弧を除かない。足した検査 `test_date_heading_keeps_its_chat_ref` は、直す前のコードでは落ち、直した後は通る
- 日付の見出しへの参照 16 件（全参照 543 件）、直した後に新しく落ちた参照 0 件
- (b) docs/notes/live-page-design.md 471行目: 「CLAUDE.md の「依存は標準ライブラリのみ」」→「当時の CLAUDE.md にあった記述「依存は標準ライブラリのみ」（今は docs/notes/static-generation.md「メンテナンス用スクリプトの詳細」）」

### 自己レビュー（general-purpose のサブエージェント、2往復）

| 回 | 指摘 | 扱い |
|---|---|---|
| 1 | 要修正なし。任意: 範囲や複数の日付の見出しは、今も Chat-Ref が違っても通る | `簡略化:` のコメントに上限を書いた |
| 1 | 任意: 「規則」は強い。同じ趣旨は今も static-generation.md にある | 「記述」にし、今の置き場所を添えた |
| 1 | 好み: 参照に括弧の中を一部だけ書くと落ちることを docstring に書く | 書いた |
| 2 | 要修正なし | — |

### 検証

- cloudflare を取り込んだ後（85523ab395。衝突なし）の全件: `python3 scripts/run_tests_parallel.py` → 3948 件 OK
- check-assets（同じコミット、作業ブランチの手動実行）: https://github.com/retroeater/mj/actions/runs/51132682873 （success）
- cloudflare との差は、docs/decisions/operations.md・docs/handover.md・docs/logs/CHAT-1223-GDI-04.md・docs/notes/chat-side-operations.md・docs/notes/live-page-design.md・scripts/tests/test_doc_references.py の6つ（範囲の内）

### マージ

- check-assets の後に cloudflare が進んだ（CHAT-1223-YTA-01。docs/decisions/features.md とログだけ）ので、もう一度取り込んだ（衝突なし）。全件 3948 件 OK
- 祖先を確かめてから push した。範囲: `31e1216ad4..2910545786`
- #565: 結果をコメントして閉じた（https://github.com/retroeater/mj/issues/565#issuecomment-7962310886）。「状況:」のラベルは付いていなかった
- #492: 案5〜7・10の結果をコメント（https://github.com/retroeater/mj/issues/492#issuecomment-7962311236）

## 報告

- 状態: 完了
- ブランチ: work/1223-gdi-start
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-GDI-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-gdi-start
- 確認用URL: なし
- マージ: 済（2910545786。範囲 `31e1216ad4..2910545786`）
- issue: #565（閉じた）、#492（open のまま。案5〜7・10の結果をコメント）
- 判断が必要なこと: なし
- 未確認の項目:
  - 案6・案7（申送りの旧版28件と空のメモリー6件の削除）: チャット側の報告のまま記録した。リポジトリの外なので Code からは確かめられない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 347278a9）: https://github.com/retroeater/mj-logs/tree/main/guide/347278a9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/347278a9.md

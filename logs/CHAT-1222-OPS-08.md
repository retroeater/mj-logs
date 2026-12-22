# CHAT-1222-OPS-08

- 着手日時: 2026-12-22
- 対象issue: #677・#426（コメントだけ）
- ブランチ: work/1222-ops-routines
- 着手時HEAD: 0b120bbec3

## 指示

【Claude作成】Claude Code 向け指示：Claude API のモデルを替える指示の確かめを chat-routines.md に足し、#677・#426 にコメントする

Chat-Ref: CHAT-1222-OPS-08

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-ops-routines を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-ops-routines の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-ops-routines を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
記事「Getting the most out of Opus 5.6」と今日の切り替え（CHAT-1222-OPS-06・07）で得たことを、このチャットに限らず全体に効かせる。(1) チャット側の文書に確かめの項目を1つ足す。(2) モデルと effort の使い分けの材料を #677 に残す。(3) 道場部ゲストの 12/28 の扱いを確かめて #426 に書く。変わるファイルは docs/notes/chat-routines.md と docs/logs・docs/decisions だけ（コード・生成物・ワークフロー・カレンダーは変えない。#677・#426 の本文・状態・ラベルは変えず、コメントだけ足す）。

### 決定（2026-12-22、平野さん）
- 記事の内容は、このチャットに限らず全体への適用を検討する。その結果、Claude API のモデルを替える指示の確かめを docs/notes/chat-routines.md に足し、モデルと effort の使い分けは #677 にコメントで残して Sonnet の採否と一緒に決める。見た目の直しでスクリーンショットをそのまま Code に渡す案は見送る（案 A。スクリーンショットの案も足す案 B・#677 のコメントだけの案 C は採らない）
- 記事のテストの回数の規則（CLAUDE.md に足す案）と、ほかのエージェントの指摘を鵜呑みにしない一文は足さない。理由: CHAT-1222-OPS-07 の実測で、全件のテストは1回・通った後の回し直しは0回、自己レビューは2往復・指摘2件（任意）で、困る事実が出なかった（テストの規則だけ足す案は採らない。今後テストの回しすぎが見えたら改めて決める）
- 道場部ゲストの 2026-12-28 は、カレンダーの「桜川姫子」が正しい（連盟サイトの画像は「白鳥翔」のまま）。#426 の通知にある「apply を付けた手動実行」は行わない
- この指示は、差分が docs/notes/chat-routines.md の1項目とログ・決定だけで、文書の検査とテストが通れば、差分を見ずにマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 足す文面の案（平野さんにチャットで示した。追記先の書き方に合わせた語の調整はしてよいが、意味は変えない）: 「Claude API のモデルを替える指示: 書く前に、応答が使えなかったとき・API がエラーを返したときに行やデータがどう残るかと、書き込まずに実際に呼べる試しがあるかを、実物（スクリプトとワークフロー）で確かめる。止まる条件に、実際の呼び出しの stop_reason（`max_tokens`・`schema_enforcement_failed` が出ない）と `max_tokens` の余裕を入れる（確かめずに書くと、前提の食い違いで実装の前に止まる）」。事例を書くなら docs/notes/handover-archive-2026.md へ（chat-routines.md には規則と理由の一句だけ）
- 「知見 → 選んだ層 → 理由」:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| Claude API のモデルを替える指示を、失敗した行の扱いと書き込まない試しの有無を確かめずに書いたら、Code が実装の前に判断待ちで止まり、指示が1本増えた（CHAT-1222-OPS-06。X の投稿の変換は、応答が使えなかった投稿を「不明」の行として書き、次の実行で変換し直さない。dry-run は API を呼ばない） | docs/notes/chat-routines.md「指示の種類ごとの確かめ」（1項目を足す） | チャット側が指示を書く前に読む、指示の種類ごとの確かめの置き場所で、毎回の指示に効く規則ではないので chat-side-operations.md（上限あり）には置かない。Code 側の決まりではないので CLAUDE.md にも置かない |

- #677（open、「使用量の節約案（保留）: Sonnet 5.5 の採用・advisor tool・opusplan」）と #426（open、「道場部ゲストの取り込み」）は、チャット側が 2026-12-22 に REST で state を確かめた
- #677 に残す材料（記事 https://claude.dev/blog/getting-the-most-out-of-opus-5-6/ を、取得の道具の要約で読んだもの。原文の引用ではない）: 通常の機能と不具合の直しは Opus 5.6 の effort medium／読みながらの速い往復は Opus 5.6 か Sonnet 5.6 の low／大人数のエージェントの指揮や数日の無人作業は Fable 5.2／Opus 5.5 で動いているプロンプトは両方で動かして時間と費用を比べる／effort の段はモデルをまたいで対応しないので、5.5 で使っていた設定は測り直す。あわせて今日の事実: 既定モデルを Opus 5.6 にした（CHAT-1222-OPS-02）、朝の報告のタスクを `claude-opus-5-6` にした、X の投稿の変換の既定を `claude-sonnet-5-6` にした（CHAT-1222-OPS-07。料金は Sonnet 5.5 と同額）。#677 の題と本文の「Sonnet 5.5」を 5.6 に読み替えるかは、平野さんにまだ伺っていない
- 道場部ゲストの 12/28 の事実は CHAT-1222-OPS-07 の `## 報告`（mj-logs の logs/CHAT-1222-OPS-07.md で読んだ）: カレンダーは「桜川姫子」、連盟サイトの画像は「白鳥翔」。11/29 に白鳥翔で書き込んだ後にカレンダーの側が変えられている。毎朝の定期実行は、画像が変わらないかぎり書かない。画像が別の理由で更新されたときに 12/28 が画像の内容へ書き戻されるかは（要確認）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#677・#426 に着手中のコメントを残す（他セッションの着手中コメントがあれば止まる）。docs/notes/chat-routines.md「指示の種類ごとの確かめ」の今の内容を読み、同じ趣旨の項目があれば置き換え・拡張し（処理を報告に書く）、無ければ前提の文面の案を1項目として足す。
2. #677 に、前提の「#677 に残す材料」をコメントで足す（要約であって原文の引用でないことと、Sonnet の採否は未決定であることを書く）。
3. 道場部ゲストの同期（scripts/lib/dojo_guest.py と、それを呼ぶスクリプト・sync-dojo-calendar.yml）を読み、連盟サイトの画像が更新されたとき（別の日の変更を含む）に、カレンダーで手で直した 12/28 がどうなるか（書き戻されるか・差分と通知だけか・手で直した予定を守る仕組みがあるか）を、開いた関数名と行番号つきでログに書く。#426 に、12/28 は「桜川姫子」が正しいこと（2026-12-22、平野さん）・通知の「apply を付けた手動実行」は行わないこと・上で確かめた動きをコメントで足す。書き戻されるおそれがあるなら、直さずに `## 報告` の「判断が必要なこと」に、防ぐ案を添えて書く（この指示ではコード・カレンダーを変えない）。

## 止まる条件
- 同じ論点の open issue がある・他セッションの着手中コメントがある
- 追記先が前提と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張する）
- 差分が docs/notes/chat-routines.md の1項目（置き換えのときはその項目）と docs/notes/handover-archive-2026.md の事例・docs/logs・docs/decisions のほかに及ぶ（マージせずに止まる）
- 文書の検査（check-assets.yml の文書に関わる手順）か `python3 -m unittest discover -s scripts/tests` が通らない（マージせずに止まる）
- 未マージの work/ ブランチが docs/notes/chat-routines.md の同じ節の同じ項目を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足した項目の文面を `## 経過` に引用し、手順3で確かめた動きは `## 報告` にも書く）
- マージは冒頭の「マージ:」の行のとおり（手順3で「判断が必要なこと」が出ても、手順1の差分のマージは条件を満たせば行ってよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-OPS-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 85414887）: https://github.com/retroeater/mj-logs/tree/main/guide/85414887

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/85414887/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

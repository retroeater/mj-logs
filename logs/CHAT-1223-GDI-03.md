# CHAT-1223-GDI-03

- 着手日時: 2026-12-23
- 対象issue: #492
- ブランチ: work/1223-gdi（CHAT-1223-GDI-01 の続き）
- 着手時HEAD: 64aab6d5

## 指示

【Claude作成】Claude Code 向け指示：work/1223-gdi から「約束」の一覧を外し、振り返りの時機と量の規則だけにして cloudflare へマージする（CHAT-1223-GDI-01 の続き、#492）

Chat-Ref: CHAT-1223-GDI-03

マージ: 承認済み（チャットで）

貼る時機: いつでも（CHAT-1223-GDI-01 は判断待ちで止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1223-gdi を続けて使う（CHAT-1223-GDI-01 の差分を直してマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1223-GDI-01 の後に平野さんが決定を変えたので、それに合わせて差分を小さくし、マージする。

### 決定（2026-12-23、平野さん）

（チャットで。docs/decisions には未記録なので、この指示で記録する）

- 振り返りの「約束」の記録をやめる。検査や仕組みにできるものだけ残す。採用済みの案2（「約束」を1つの一覧にまとめる。2026-12-22、CHAT-1223-GDI-01 の節）を置き換える
- 振り返りは、月1回か事故のときだけにする。2026-12-22 に採用した YKW の案13（振り返りと申送りは系列の終了時か月1回）と違う点は、こちらを正とする
- 伝言のとおりに直したものを、条件つきでそのままマージしてよい。条件は、差分が「残る2つの規則の変更（振り返りの時機・記録は1回 2,000 バイトまで）と決定の記録」だけで、検査が通ること（ほかの問いと分けて伺った。差分を見てからにする案は採らない）

### 前提（チャット側。平野さんの決定ではない）

- CHAT-1223-GDI-01 の「判断が必要なこと」への回答: (1) 1回 2,000 バイトは使う（マージの可否を伺うときに、この数字を示した）。約束の20件と外す条件は、約束の記録をやめたので要らない (2) マージは上の決定のとおり (3) 約束を1件残すかは、約束の記録をやめたので残さない
- これまでの約束は、次の振り返りで照合しない。各系列の引継ぎ文に「次の振り返りで確かめる約束」とあっても同じ。docs/decisions/operations.md の過去の節は変えない（当時の記録）
- 平野さんが「振り返り」「申送り」と言ったときに行うことは変えない。時機の規則は、チャット側から振り返りを勧める・始めるのを月1回か事故のときに限る、という意味で書く
- YKW の案13のうち「規則を足すのは同じ失敗が2回起きてから」は、この指示では触れない（YKW の系列が扱う）
- 直しの中身の案:
  - 消す: docs/notes/chat-promises.md、scripts/tests/test_chat_promises.py、docs/handover.md 6章のその行、docs/decisions/README.md の足した行の「約束は docs/notes/chat-promises.md の表へ」
  - docs/notes/chat-routines.md「振り返り」: 約束の観点の行を、一覧を見る形に置き換えず消す。「何をするか」に時機を1行で書く
  - 同「申送り」: 2,000 バイトの行から「約束の結果」を外し、約束の表を直す行を消す
- 並行している work/1223-ykw（CHAT-1223-YKW-01）は、2026-12-23 01:25 ごろの時点で判断待ち・未マージ。docs/notes/chat-routines.md の別の行と docs/decisions/operations.md を変えている（末尾の追記どうしは衝突しうる）。先にマージされていれば、その版の規則に従う
- 採用した20件の案10（マージ可否の例外の判定表）は、YKW-01 が例外をまとめ直すので不要になる見込み。YKW-01 のマージ後にチャット側が確かめるので、この指示では変えない
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 振り返りの記録と約束の照合に手間がかかり、守れない約束が続いた | ガイド文（既存の行の削除と置き換え） | いつ振り返りを行い、何を書くかはチャット側の動きで、リポジトリの仕組みでは確かめられない。規則は減る |

## 手順

1. 上の案のとおりに直す。直した後、docs/decisions/・docs/logs/・docs/notes/handover-archive-2026.md を除く文書を「約束」「chat-promises」で検索し、振り返りの約束を前提にした記述が残っていれば直す。CHAT-1223-GDI-01 のログの約束の表から、検査や仕組みにできる候補だけを取り出して、#492 のコメントに一覧で書く（この指示では実装しない。無ければ「無し」と書く）。
2. 決定を docs/decisions/operations.md に記録する。CHAT-1223-GDI-01 の節の案2に「→ 置き換え」の注記を付け、「未マージ」「確認待ち」の行を今の状態に直す。YKW の案13の記録が cloudflare に入っていれば、同じ注記を付ける（入っていなければ付けず、報告の「未確認の項目」に書く）。
3. CHAT-1223-GDI-01 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1223-GDI-03` を足す。origin/cloudflare を取り込んだ後の版で、テストの全件と作業ブランチの check-assets を通し、差分が決定の範囲だけであることを確かめてマージする。直した行の前後と `git diff --stat origin/cloudflare...HEAD` をログの `## 経過` に書き、#492 に結果をコメントする（閉じない）。

## 止まる条件

- 前提が食い違う、#492 に CHAT-1223-GDI-01 以外の着手中コメントがある
- origin/cloudflare との差分が次の範囲を出る: docs/notes/chat-routines.md（「振り返り」「申送り」と、手順1の検索で見つけた約束の記述）、docs/decisions/README.md（1行）、docs/decisions/operations.md、docs/logs/。手順1の検索で、ほかの文書に約束の記述が見つかったときは、その行を消すか直すだけなら範囲に含めてよい（報告に書く）
- 振り返りの時機・記録の量のほかに、規則を足す・変える必要が出た
- テストが1件でも落ちる、または check-assets が success にならない（この変更と無関係な失敗なら、原因を報告に書いて止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4c924aef）: https://github.com/retroeater/mj-logs/tree/main/guide/4c924aef

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md

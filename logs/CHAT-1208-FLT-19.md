# CHAT-1208-FLT-19

- 着手日時: 2026-12-08
- 対象issue: #722（閉じたまま）
- ブランチ: work/1208-flt
- 着手時HEAD: 3c37dbe2e

## 指示

【Claude作成】Claude Code 向け指示：閉じた issue の規則に記録だけの指示の例外を作り、FLT の申送り（CHAT-1208-FLT-18）の残りを進める
Chat-Ref: CHAT-1208-FLT-19
マージ: ドキュメントのみの変更（docs/notes・docs/decisions・docs/logs。CLAUDE.md・docs/handover.md に触れる必要が出たときはそれも）なので、完了したら cloudflare へ入れてよい（CLAUDE.md「ブランチ運用」。平野さんはマージの可否を単独では答えていない）
貼る時機: いつでも（CHAT-1208-FLT-18 は判断待ちで止まっている。同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-flt の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1208-flt を続けて使う（CHAT-1208-FLT-18 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-FLT-18 の判断待ちへの回答。docs/notes/branch-operations.md「指示文の issue の state」に記録だけの指示の例外を作ってから、FLT-18 の指示の残り（着手前の確かめ1・2の追加、決定と振り返り・申送りの記録、#722 のコメントと題の直し）を進める。コード・生成物は変えない。

### 決定（2026-12-08、平野さん）
- FLT-18 の判断待ち1は案 A: 「指示文の issue の state」の規則に、記録だけの指示の例外を作る（01:46）。コード・生成物・ワークフロー・配信設定を変える指示は、指示文に「閉じたまま」「再び開かない」と書いてあっても、対象の issue が閉じていれば着手せず止まる。記録だけの指示（docs/logs・docs/decisions・issue へのコメントと題の直し）は、閉じた issue でも進めてよい
- CHAT-1208-FLT-18 の「決定」の3行（申送りの指示・案 A の3つの確かめと記録・2026-12-08 01:24 の `簡略化:` を書き足さない決定）はそのまま

### 前提（チャット側。平野さんの決定ではない）
- この指示は記録だけの指示で、閉じた #722 へのコメントと題の直しを含む。上の例外を先に文書へ入れてから（手順2）、#722 に触れる（手順5）
- 知見 → 選んだ層 → 理由（チャット側の案。FLT-18 の表の3を、Code の報告〈FLT-18 の判断が必要なこと2〉に合わせて直した）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 1: #722 で続きの指示が6本続いた（FLT-12〜17）。docs/notes/chat-routines.md に「同じ論点で続きの指示が3本を超えたとき…進め方を見直す」があるのに、チャット側は見直さなかった | 推論的センサー（Code の着手前の確かめ。docs/notes/branch-operations.md「Chat-Ref の着手前の確認」） | 計算的センサー: 指示文はチャットで書くので、テスト・hook では数えられない。ガイド文: チャット側の規則はもうあり、同じ趣旨を足しても同じ理由で守られない。Code が本数を報告に書けば、チャット側は必ず目にする |
| 2: 「決定（平野さん）」の欄に、平野さんの判断でない行を書いた（FLT-02・05・06・07）。docs/notes/chat-side-operations.md に規則があり、AIC の約束 (az)・(bd) でも続けて守れていない | 推論的センサー（同上） | 計算的センサー: 平野さんの判断かどうかは語で機械的に決めきれない。ガイド文: 規則はもうある。Code は完了時にこの欄を docs/decisions へ写すので、写す前に疑わしい行を報告に書けば、誤った「決定」が docs に残る前に気づける |
| 3: 閉じた #722 の上で、コードを変える指示が5本進んだ（FLT-13〜17）。今の規則は閉じていれば止まると決めており、抜けは無かった。チャット側が指示文に「閉じたまま」「再び開かない」と書き、受け手が規則を当てなかった。一方、記録だけの指示（FLT-18）は今の規則で止まり、往復が1つ増えた | ガイド文（branch-operations.md「指示文の issue の state」の今の文を直す） | 計算的センサー: issue の state と指示の中身の組み合わせは hook で見られない。推論的センサーはもうある（今の規則）。当てられなかった原因は、指示文の書き方で読みが揺れることなので、「『閉じたまま』と書いてあっても止まる」の一句と、記録だけの指示の例外を明示する |

- 確かめ1・2の案、追記先、CLAUDE.md「Chat-Ref」の「5点」との関係、#722 の題とコメントの案、docs/decisions/operations.md の節に書く約束 (bg)〜(bj)・前回の約束の結果・事実として残る点は、CHAT-1208-FLT-18 の指示文の「前提」のとおり（docs/logs/CHAT-1208-FLT-18.md の `## 指示`）。ただし次を直す
  - operations.md の節の「事実として残る点」に足す: FLT-13〜17 が閉じた #722 の上で進んだのは規則の抜けではなく、受け手が規則を当てなかったため（FLT-18 の報告）。FLT-18 は今の規則どおりに止まった
  - 約束に足す: (bk) コード・生成物を変える続きの指示で、対象の issue が閉じていないかを、指示を書く前に確かめたか（閉じていれば、起票するか開き直すかを平野さんに聞いたか。指示文に「閉じたまま」と書いて進めさせなかったか）

## 手順
1. CHAT-1208-FLT-18 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1208-FLT-19` を足す。同じ論点（着手前の確認に本数・「決定」の欄の確かめを足す、閉じた issue の規則の例外）の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する
2. docs/notes/branch-operations.md「指示文の issue の state」の今の文を読み、決定の形に直す（置き換え・拡張。規則と理由の一句だけ）。ここまでを先にコミットする
3. FLT-18 の指示の手順2〜3（追記先を読み、大きさを測り、確かめ1・2を足す。事例は docs/notes/handover-archive-2026.md へ）を行う
4. FLT-18 の指示の手順4（docs/decisions/automation.md に 01:24 の決定、docs/decisions/operations.md に振り返り・申送りの節。上の直しを入れる。入れた規則は実際の文面を引く）を行う
5. #722 に、FLT-18 の前提の形でまとめのコメント（末尾に `Chat-Ref: CHAT-1208-FLT-19`）を書き、題を直す（閉じたまま。state・ラベルは変えない）
6. テスト（`python3 -m unittest discover -s scripts/tests`）と「公開対象の検査」の結果を見てから、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする

## 止まる条件
- 手順1で同じ論点の open issue が見つかった
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい）
- CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md に足す必要が出て、足すと上限・警告域に当たる（上限を上げずに止まる）
- 差分に、CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/decisions/・docs/logs/ 以外が入る。範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しはマージしてよい
- テストまたは「公開対象の検査」が通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-FLT-19.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3c37dbe2）: https://github.com/retroeater/mj-logs/tree/main/guide/3c37dbe2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3c37dbe2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3c37dbe2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3c37dbe2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3c37dbe2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3c37dbe2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3c37dbe2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3c37dbe2.md

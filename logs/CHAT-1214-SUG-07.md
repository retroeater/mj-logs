# CHAT-1214-SUG-07

- 着手日時: 2026-12-14
- 対象issue: #752・#734
- ブランチ: work/1213-sug
- 着手時HEAD: 9119f99531

## 指示

【Claude作成】Claude Code 向け指示：SUG-06（段3：live/・title/ の部品への移行と title/ の大会の行）を、全ページを再生成して確かめてから cloudflare へマージする（#752） Chat-Ref: CHAT-1214-SUG-07 マージ: 承認済み（チャットで） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1213-sug を続けて使う（CHAT-1213-SUG-06 の成果物をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-SUG-06（live/ の検索と title/ の最近見た選手の部品への移行、title/ の入口の大会の行）の判断待ちに答え、cloudflare へマージする。この指示ではコードを変えない（取り込みの衝突を解くとき、再生成の差分、ログと docs/decisions を除く）。
決定（2026-12-14、平野さん）

* SUG-06 のプレビューを iPhone の Safari で、SUG-06 の `## 報告` の操作①〜⑧（live/・title/）と、大会の行の枠と下の選手の一覧のすき間を確かめ、「全部よい」（08:33）。すき間はこのままでよい
* この指示のマージは承認済み。条件は下の「止まる条件」のとおり（テストがすべて通る・全ページの再生成の差分が見込みの範囲・取り込みの衝突が解き方の決まった範囲）。1つでも外れたらマージせずに止まる

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: SUG-06 のレビュー1回目の要修正（最近見た選手を出す時機）を「移す前の動きに戻す直し」として直したことは、止まる条件の「画面を変える直し」に当たらないと見る（SUG-06 の報告の読みのとおり）
* 全ページの再生成の差分の見込み: live/・title/ のページで `<script>` の行と title/ の大会の行のクラスが変わるだけ（SUG-06 の dry_run の差分と同じ形）。それ以外のページ・行に差が出たら見込みの外（再生成の時点のシートの変更による差は、ページ名と行数を書いて見込みの内とする）
* 未マージの作業ブランチ（2026-12-14 朝、チャット側が mj-logs から見たもの。要確認）: work/1213-top（CHAT-1213-TOP-86〜88・CHAT-1214-TOP-90、style.css。live.js は読むだけの見込み）、work/1213-srv（SRV-53〜54、style.css）、work/1213-cav-video（CAV-02〜03、style.css）。style.css で衝突したときは、止まる条件の解き方に従う

手順

1. 着手前の確かめ:
   * CHAT-1213-SUG-06 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1214-SUG-07` を足す
   * #752 の状態とコメントを確かめ、着手中のコメントを書く
   * `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、assets/suggest.js・live.js・title.js・style.css が入っているかを表にする（前提の3本の扱いを含む）
2. 確かめてマージする:
   * origin/cloudflare を取り込む（衝突は止まる条件のとおり）
   * テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る
   * 作業ブランチで regenerate-page.yml を all で1回手動実行し（docs/notes/github-actions.md「ワークフローを手動実行するとき」）、差分が前提の見込みの範囲か確かめる
   * docs/decisions に、この指示の「決定」と前提のチャット側の判断を足す
   * 止まる条件に当たらなければ、docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする。マージ後に本番で、live/ と title/ の候補の行の id が `mj_suggest_` の形になっていること、title/ で「鳳凰」と打つと大会の行（左に「タイトル戦」、右に「N期」）が出ることを確かめる

止まる条件

* #752 が閉じている、または他のセッションの着手中のコメントがある
* 未マージの work/ ブランチが assets/suggest.js・live.js の `bindSuggest()`・title.js の最近見た選手と大会の行の部分を変えている（style.css だけなら止まらずログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* テストが1つでも落ちる
* 全ページの再生成の差分が前提の見込みの外に出た
* 変える範囲が、取り込みの衝突を解いた箇所・再生成されたページ・docs/decisions・docs/logs の外に出た
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* #752 に状態のコメントを書く（段3を終えたこと・残りの段4。本文・状態・ラベルは変えない。#752 は閉じない）。#734 に、title/ の大会の行が本番に入ったことのコメントを書く（本文・状態・ラベルは変えない）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SUG-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7c5e565b）: https://github.com/retroeater/mj-logs/tree/main/guide/7c5e565b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7c5e565b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7c5e565b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7c5e565b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7c5e565b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7c5e565b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7c5e565b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2a7e7ac3.md

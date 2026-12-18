# CHAT-1218-GDV-18

- 着手日時: 2026-12-18
- 対象issue: #492
- ブランチ: work/1218-gdv
- 着手時HEAD: 6ef9d090c6

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1218-GDV-17 の文書の整理をマージする（verifier-mj の skill の参照先を1行直してから） Chat-Ref: CHAT-1218-GDV-18 マージ: 承認済み（チャットで。条件つき。2026-12-18、平野さん。条件は「止まる条件」の「マージの条件」の5つで、1つでも満たさなければマージせずに止まる） 貼る時機: CHAT-1218-GDV-17 の完了または判断待ちの後（0章で、origin/work/1218-gdv の docs/logs/CHAT-1218-GDV-17.md の `## 報告` に「状態: 判断待ち」があることを確かめ、無ければ何もせず止まる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-gdv の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1218-gdv を続けて使う（CHAT-1218-GDV-17 の整理をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1218-GDV-17（文書レビュー。雛形と chat-side-operations.md の場面限定の項を chat-routines.md へ移し、handover.md の古い事実を直した。判断待ち）をマージする。その前に、GDV-17 が報告した範囲の外の食い違い（`.claude/skills/verifier-mj/SKILL.md` が、移した「入力の部品」の項を雛形の項として指している）を1行直す。
決定（2026-12-18、平野さん）

* `.claude/skills/verifier-mj/SKILL.md` の参照は案 A: マージの指示で参照先を1行直す（「入力の部品」の項だけ雛形に戻す案 B・マージの後に別の指示で直す案 C は採らない）
* CHAT-1218-GDV-17 の変更（SKILL.md の1行を含む）のマージは、「マージの条件」の5つを満たすことを条件に承認した（上の問いと分けて単独で聞いた）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: GDV-17 の整理後の文書は、チャット側が作業ブランチと origin/cloudflare の差分を読み、雛形と chat-side-operations.md から消えた行が docs/notes/chat-routines.md に同じ文で入っていること（一致しないのは意図して直した4行だけ）と、handover.md の直しを確かめた。新しい直しは SKILL.md の1行だけにする
* 直す行（origin/cloudflare でチャット側が読んだ。着手時に確かめ直す）: `.claude/skills/verifier-mj/SKILL.md` の表の「入力の部品（検索欄・候補・絞り込み）」の行の、手順の正の欄「docs/instruction-template.md の入力の部品の項」。直す先の案: 「docs/notes/chat-routines.md「指示の種類ごとの確かめ」の入力の部品の項」（文面は表のほかの行の書き方に合わせてよい。指す先は GDV-17 が項を移した場所にする）
* `.claude/skills/` を変えるので、着手時に docs/notes/skills.md の skill の追加・更新の節を読む（配り直し・同期などの手順が要るなら、それに従い、平野さんの手作業が要る点は「判断が必要なこと」に書く。要確認）
* origin/cloudflare は work/1218-gdv より進んでいる（チャット側が見た時点で6コミット。変わったのは docs/decisions/operations.md・ほかの系列のログ・jwrc/ と saikyo/ の生成物で、GDV-17 が変えた4文書・chat-routines.md は含まれていなかった。着手時に確かめ直す）。docs/decisions/operations.md は末尾の追記どうしの衝突になりうる
* 未マージの origin/work/1215-anl が docs/handover.md の6章の表の隣の行を変えている（GDV-17 の報告）。この指示では触らない（後でマージする側が解く）
* SKILL.md の直しは参照先の文書名だけで、skill の手順・ほかの行は変えない。CLAUDE.md「判断・作業の原則」のサブエージェントのレビューは、SKILL.md の差分と「移した先に項があるか」を対象に受ける
* 変える範囲: `.claude/skills/verifier-mj/SKILL.md` の該当の1行・docs/decisions/・docs/logs/（GDV-17 のコミットに含まれる変更はそのままマージする。新しく文書を直さない）

手順

1. docs/logs/CHAT-1218-GDV-17.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1218-GDV-18` を足す（`## 指示` 欄は変えない）。#492 にほかのセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。origin/cloudflare を取り込み、取り込んだもののうち GDV-17 が変えたファイルと重なるものを経過に書く。
2. SKILL.md の該当の行と、移した先（docs/notes/chat-routines.md の入力の部品の項）があることを確かめ、参照先の1行を直す。`git diff` を経過に引用する。`git grep -n 'instruction-template.md の' -- .claude scripts .github` で、ほかに雛形の項を指す参照が無いかを確かめて経過に書く（移した5項を指すものがあれば、直さずに報告に書いて止まる）。サブエージェントのレビューを受け、結果を docs/notes/self-review.md の書き方で経過に書く。
3. 作業ブランチへ push し、check-assets（サイズと純増の検知の出力の行）とテストの結果を経過に書く。マージの条件を確かめてマージする。#492 に結果（4文書の前後のサイズと、移した先）をコメントする（#492 は閉じない）。

止まる条件

* 0章の確認が一致しない、「貼る時機」の前提が満たされていない
* #492 にほかのセッションの着手中のコメントがある
* SKILL.md の該当の行が前提と食い違う（すでに直っている・行が無い・ほかの行も雛形の移した項を指している）
* マージの条件（1つでも満たさなければ、マージせずに判断待ちで止まる）:
   * 新しく変えるのが SKILL.md の参照先の1行だけで、skill の手順の中身・ほかのファイル（docs/decisions/・docs/logs/ を除く）を変えていない
   * origin/cloudflare を取り込んだ後も、docs/instruction-template.md と docs/notes/chat-side-operations.md が警告域を下回り、純増の検知に当たらない
   * 取り込んだ後の check-assets とテスト（Python・JS）が成功している
   * 取り込みの衝突が、両方の変更が両立するもの（追記どうし・隣り合う行）だけである。その衝突は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
   * SKILL.md の直しについて、サブエージェントのレビューで直すべき指摘が残っていない（要修正が出たら、直さずに止まる）
* 範囲の外（スクリプト・hook・ワークフロー・ほかの skill）の食い違いは直さずに報告か issue に書く
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-GDV-18.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾の行は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 貼る時機: origin/work/1218-gdv の docs/logs/CHAT-1218-GDV-17.md の `## 報告` に「状態: 判断待ち」あり
- 同じ Chat-Ref のコミット: `git log --all --grep="CHAT-1218-GDV-18"` で0件
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行あり（欠けなし。指示文の改行が詰まって1段落で届いたが、行の中身はそろっている）
- 起動時の CLAUDE.md: `git log HEAD..origin/cloudflare -- CLAUDE.md` は0件
- 作業ブランチ: ローカルの work/1218-gdv は origin/work/1218-gdv と同じ 6ef9d090c6。リモートにあり未マージで、未マージの作業を続ける指示なのでそのまま使う

## 報告

- 状態: 対応中
- ブランチ: work/1218-gdv
- ログ: https://github.com/retroeater/mj/blob/work/1218-gdv/docs/logs/CHAT-1218-GDV-18.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-gdv
- 確認用URL: なし
- マージ: 未
- issue: #492
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 19abde6d）: https://github.com/retroeater/mj-logs/tree/main/guide/19abde6d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/19abde6d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/19abde6d.md

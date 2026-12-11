# CHAT-1211-SRV-30

- 着手日時: 2026-12-11
- 対象issue: #734（段3④）、#271
- ブランチ: work/1211-srv
- 着手時HEAD: b7902e82a7（origin/work/1211-srv）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1211-SRV-29（段3④ `theme-color`）を cloudflare へマージする Chat-Ref: CHAT-1211-SRV-30 マージ: 承認済み（チャットで） 作業ブランチ: クラウドセッションで実行する。未マージの work/1211-srv を続けて使う（CHAT-1211-SRV-29 のプレビューを平野さんが見た後にマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。work/1211-srv に CHAT-1211-SRV-29 の変更（`theme-color` の meta と一致のテスト）が入っていなければ止まる。

目的
平野さんが CHAT-1211-SRV-29 のプレビューを iPhone で見て、崩れていないことを確かめたので、cloudflare へマージする。これで #734 の段3（Bootstrap を外す・`style.min.css`・`theme-color`）が終わる。
決定（2026-12-11、平野さん）

* CHAT-1211-SRV-29 をマージしてよい（「よい」。iPhone のプレビューで、帰り道の一覧・各話と放送対局のページを見た）
* プレビューで気づいた次の2つは、SRV-29 の変更によるものではない（今の本番から続いているもの）ので、このマージを止めない。扱いは下の「前提」のとおり
   * 帰り道の一覧のカードで、各話のサムネイルが粗く見える
   * 放送対局（live/）の検索欄で、候補が押せず、候補が出ていることも分かりにくい（タイトル戦の絞り込みがかかった状態で「おうらい」と打つと0件になり、桜蕾戦のページへ行けない）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 帰り道のサムネイルは、段4の画像の測定（YouTube のサムネイルの大きさと形式）に入れる。この指示では、#734 にコメントで「段4で扱う」と残すだけにする（直さない）
* チャット側の判断: 放送対局の検索欄は、live/ の受け持ちの LVP にチャット側から伝言する。この指示では触らない
* SRV-29 の後に入った cloudflare の変更を取り込むと、生成されたページが衝突しうる。解き方は docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」に従う

手順

1. 未マージの work/1211-srv を用意し、origin/cloudflare を取り込む（「作業ブランチ」の行のとおり）。docs/logs/CHAT-1211-SRV-29.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1211-SRV-30` を足す（`## 指示` の欄は変えない）。取り込んだ後に、`python3 -m unittest discover -s scripts/tests` を回す。取り込みで生成スクリプトか `lib/page.py` が変わり、生成されたページに meta の抜けが出るときは、branch-operations.md のとおり再生成する。
2. 確かめる: (a) テストがすべて通る (b) SRV-29 の手順3 (a) と同じ代表のページで、meta の数・media・値が SRV-29 の表と同じ (c) 差分が SRV-29 の範囲と、docs/logs・docs/decisions だけ。すべて満たしたら、docs/decisions/site-review.md に `## 2026-12-11（CHAT-1211-SRV-30）` の節で「決定」を書き、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。
3. マージの後に、本番の `/`・`/wayhome/`・存在しないパス（404）の HTML に、SRV-29 の表どおりの meta が入っていることを確かめ、マージした日時（JST）をログに書く。#734 に、段3の完了と、帰り道のサムネイルを段4の画像の測定で扱うことをコメントする。#271 は、本文が `theme-color` だけを扱っていれば完了をコメントして閉じ、ほかにも残っていれば完了をコメントするだけにする（どちらにしたかをログに書く）。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1211-srv がリモートに無い、または SRV-29 の変更を含まない
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 手順2の (a)〜(c) のどれかを満たさない
* 再生成で、Sheets API の 429 などによりページが欠けた
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（本番の meta の確かめの結果と、マージした日時を含める）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-30.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 89b6d9c2）: https://github.com/retroeater/mj-logs/tree/main/guide/89b6d9c2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/89b6d9c2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/89b6d9c2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/89b6d9c2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/89b6d9c2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/89b6d9c2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/89b6d9c2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/92d81afb.md

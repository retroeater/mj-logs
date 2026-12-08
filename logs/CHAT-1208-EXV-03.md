# CHAT-1208-EXV-03

- 着手日時: 2026-12-08
- 対象issue: #227（決定のコメントだけ。開いていれば）
- ブランチ: work/1208-exv
- 着手時HEAD: 51978b9fa6

## 指示

【Claude作成】Claude Code 向け指示：llms.txt の Mつく・ログの行から正確な件数を外し、llms.txt の件数の方針を記録する Chat-Ref: CHAT-1208-EXV-03 マージ: 承認済み（チャットで。2026-12-08 17:23、平野さん。条件つき: サイトのファイルの差分が llms.txt の Mつく・ログの2行だけであること。外れたらマージせずに止まる） 作業ブランチ: クラウドセッションで実行する。work/1208-exv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-exv の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-EXV-02 の報告で、llms.txt に件数を書いた行が5つ残っていると分かった。データを足すたびにずれる正確な件数（Mつく・ログ）を外し、今後の方針を記録する。
決定（2026-12-08、平野さん）

* llms.txt には、データの追加でずれる正確な件数を載せない。朝の運行で件数を更新する仕組みは作らない（17:22。チャット側の提案〈llms.txt は検索・AI の回答にほぼ使われず、件数はページ本体と構造化データで出す方が届く〉を採った）
* 今回外すのは Mつく（「動画61本」）とログ（「飲食店1,740店（2,436件）」）の2行。概数の行（連盟所属プロ・連盟プロの「約1,100名」、放送対局の「約3,700本（約960対局）」）は残す（17:22）
* サイトのファイルの差分が llms.txt のその2行だけなら、確認なしで cloudflare へマージしてよい（17:23）

前提（チャット側。平野さんの決定ではない）

* 行の位置と文面は CHAT-1208-EXV-02 の報告の表（60行目 Mつく、64行目 ログ）から。要確認
* 外した後の文面は、プロテスト・帰り道の行（「…の一覧。」）と同じく件数なしにそろえる案。行のほかの説明は変えない
* 決定の記録先は docs/decisions/ の分野のファイルのうち llms.txt の扱いに合うもの（aio.md が候補。要確認）。llms.txt を生成の対象にする論点（#227）があれば、その issue に今回の決定をコメントで書く（本文・状態・ラベルは変えない。閉じていれば書かずにログに状態だけ書く）

手順

1. llms.txt の Mつく・ログの行から件数を外す
2. 上の「決定」を docs/decisions/ の合うファイルに足す（どこに足したかをログに書く）。#227 の状態を確かめ、開いていれば決定をコメントする
3. 差分を確かめて、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする

止まる条件

* Mつく・ログの行が見つからない、または件数の書き方が報告と違う（今の行を引用して止まる）
* サイトのファイル（docs/ の外）の差分が llms.txt の2行以外にもある（マージせずに止まる）
* docs/decisions/ に llms.txt の件数について、この決定と矛盾する記述がある（引用して止まる。同じ趣旨なら置き換え・拡張してよく、処理をログに書く）
* origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが llms.txt の同じ行を変えている（確かめは `git branch -r --no-merged origin/cloudflare`。同じファイルの別の行なら止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-EXV-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: CHAT-1208-EXV-03 のコミットなし（EXV-02 の続き）。issue #227 は open。実装を含まない（llms.txt の2行・決定・ログ）。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。手順0: ログの「指示」欄の末尾は指示文の最後の行と一致
- 作業ブランチ: origin/work/1208-exv・ローカルとも origin/cloudflare の祖先（EXV-02 でマージ済み）→ `git merge --ff-only origin/cloudflare`（e33ba9a53a..51978b9fa6）
- 前提の確かめ: 60行目「…「Mリーグチームを作ろう！」の動画61本の一覧。…」、64行目「…麻雀プロが訪れた飲食店1,740店（2,436件）をXポストに基づいて…」。報告のとおり
- 未マージの work/ ブランチとの重なり: llms.txt を変えているのは origin/work/1205-top だけで、3行目と12行目（`@@ -3 +3 @@`・`@@ -12 +12 @@`）。60・64行目とは別の行なので止まらない
- docs/decisions/ の llms.txt の件数の記述（`grep -rn llms docs/decisions/`）: houou.md（2026-10-07、リーグ推移の2行から人数を外した／ほかの件数のずれは #227 に任せて今は直さない）、pros.md（人数の2か所を「約1,100名」にそろえる）、live.md（放送対局の本数を直す）、exam.md（EXV-02）。どれも「正確な件数を外す」「概数は残す」と矛盾しない。置き換えはしていない
- 手順1: 60行目を「…の動画の一覧。…」、64行目を「麻雀プロが訪れた飲食店をXポストに基づいて…」に直した（ほかの説明は変えていない）。コミット 9f5b0356a4
- 手順2: 決定を docs/decisions/aio.md に足した（AI 検索・AIO の分野。seo-bing.md の観点でも llms.txt は「AIO」に入る）。#227 は open なので決定をコメントした（本文・状態・ラベルは変えていない）: https://github.com/retroeater/mj/issues/227#issuecomment-7510930738
- テスト: `python3 -m unittest discover -s scripts/tests` → Ran 2842 tests、OK
- check-assets（`check`）: 64a851727f で completed・success
- マージ: 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真、docs/ の外の差分は llms.txt の60・64行目の2ハンクだけを確かめ、`git push origin work/1208-exv:cloudflare` → `51978b9fa6..64a851727f`
- 差分の自己レビュー: llms.txt は手書きの文書で docs/notes/self-review.md の対象に当たらないため行っていない

## 報告

- 状態: 完了
- ブランチ: work/1208-exv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-EXV-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-exv
- 確認用URL: なし（llms.txt の2行の文言だけ）
- マージ: 済（64a851727f）
- issue: #227（決定をコメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 43e68f96）: https://github.com/retroeater/mj-logs/tree/main/guide/43e68f96

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/43e68f96/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/43e68f96/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/43e68f96/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/43e68f96/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/43e68f96/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/43e68f96/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

# CHAT-1208-SNB-02

- 着手日時: 2026-12-08
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: 9630e7c0d1

## 指示

【Claude作成】Claude Code 向け指示：種別 G の直しの残りを直してマージし、連盟プロ以外（区分2）の663人を Haiku 5.5 で回す Chat-Ref: CHAT-1208-SNB-02 マージ: 承認済み（チャットで。条件つき: 下の「止まる条件」の4条件をすべて満たすときだけ。1つでも外れたらマージせずに止まる） 貼る時機: いつでも（CHAT-1208-SNB-01 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1208-snb を続けて使う（CHAT-1208-SNB-01 の実装の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-SNB-01（#724）の判断待ちへの回答。2回目のレビューの残りを直してマージし、区分2（ページに出る連盟プロ以外）の663人を Haiku 5.5 で回して、候補を R_候補 の「候補」タブに書く。
決定（2026-12-08、平野さん）

* 続け方は案A: Haiku 5.5 で区分2（663人、見込み約 $25）を先に回し、当たりの割合を見てから区分1（1,060人）を決める。区分1はこの指示では回さない
* 照合の規則は、試しの後に直した今の形（78af9e6fd7）で確定する: 名前は X の表示名・YouTube のチャンネルの題に必須、麻雀の語は X の表示名か自己紹介のどちらかにあればよい、「連盟」だけは麻雀の語に入れない、note はプロフィールのページだけで照らす
* マージは条件つきで承認する（下の「止まる条件」の4条件をすべて満たすとき）。マージの後、同じ指示で区分2の実行まで進めてよい

前提（チャット側。平野さんの決定ではない）

* 直すのは CHAT-1208-SNB-01 の `## 報告`「判断が必要なこと」の2回目のレビューの残りの (1)〜(5): (1) YouTube の止める状態を HTTP 400 にも広げる (2) note のファンのプロフィールを区別する（ページの題だけで名前を見る案） (3) キーの確かめを候補タブの見出しの書き込みより前へ (4) `MAHJONG_RE` の `簡略化:` に次の一手を足す (5) `X_RESERVED` に compose・login などを足す。(6)（targets の名前が全 SNS 済みで外れたときの表示）は直してもよい。直し方は Code が決める
* 区分2だけを回す手段が今のワークフローの入力に無い（`research-candidates.yml` の入力は kind・targets・limit・model・max_cost など。work/1208-snb の版で確かめた）。区分で絞る入力を足すか、ほかの形にするかは Code が決める（663人の名前を targets に並べる形は避ける）
* 1回の実行の上限は `MAX_COST_LIMIT`（$5）で、Haiku 5.5 の試しの単価（1人 $0.038）なら1回約130人。専用のワークスペースの月の支出上限は $30（docs/notes/research-candidates.md「費用」）。試しで今月すでに使った分を含めて上限に当たりうる
* CHAT-1208-SNB-01 の報告では、未マージの `work/1115-rsc-autowrite`（CHAT-1115-RSC-31）が同じ2ファイルの別の箇所を変えている。こちらを先にマージすれば、衝突は後からマージする側で起きる（この指示では `work/1115-rsc-autowrite` に触らない）
* 試しで照合済みになった5件は、前の規則（53afcbce1c）で判定したもの。採否は平野さんが候補タブで決める（この指示では調べ直さない）

手順

1. CHAT-1208-SNB-01 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1208-SNB-02` を足す。(1)〜(5)（と、直すなら (6)）を直し、区分2だけを回せるようにし、検査を `scripts/tests/` に足す。docs（docs/notes/research-candidates.md・github-actions.md の該当の項）を合わせ、新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は2回まで）
2. 作業ブランチで区分2の dry-run を手動実行し（対象が663人前後か、見込みの費用を見る）、止まる条件の4条件がそろえばマージする
3. マージの後、`cloudflare` で区分2を Haiku 5.5・1回の上限 $5 で、終わるまで続けて実行する（実行済みの人は飛ばす形にする）。1つの run の待機は15分まで。超えたら、その run の番号と、終わっていない人数を記録して止める（チャット側が続きを予約する）。月の支出上限や `MAX_COST_LIMIT` で止まったときも、そこまでで止める

止まる条件

* マージの4条件（1つでも外れたらマージせずに止まり、外れた条件を報告に書く）:
   1. `python3 -m unittest discover -s scripts/tests` がすべて通る
   2. 2回目までのレビューで、直していない指摘が残らない（直さない判断をした指摘は理由を書く。直さずに残すものがあれば止まる）
   3. 作業ブランチでの dry-run の手動実行が success で、対象の人数が 663人 ±10人
   4. `origin/cloudflare` の取り込みで衝突が出ない（docs/decisions・docs/logs の末尾の追記どうしは既定どおり解いてよい）
* SNS ブック、または R_候補 の「候補」以外のタブへの書き込みが差分・実行に出た
* X API・YouTube Data API が認証の失敗・クレジット切れ・レート制限を返した（その後は呼ばず、ここまでの結果で報告する）
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が、変えるファイルの同じ関数・節を変えている（`work/1115-rsc-autowrite` の別の箇所の変更では止まらず、ログに書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には次を表で書く（名前・アカウントはログに書かず数だけ）:
   * 区分2で回した人数・残りの人数、run の番号
   * SNS ごと（X・note・YouTube）の確度（照合済み・未照合・見つからない）の数と、未照合の理由ごとの数
   * 実額と1人あたり、X API・YouTube Data API の呼び出しの数、今月のワークスペースでの実額の合計（分かる範囲で）
   * 区分1（1,060人）を回したときの見込み（区分2の実測の単価から）
* 決定を docs/decisions/ の分野のファイルに足す
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/work/1208-snb/docs/logs/CHAT-1208-SNB-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし
- マージ: 未
- issue: #724
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e33465ba）: https://github.com/retroeater/mj-logs/tree/main/guide/e33465ba

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e33465ba/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00e55663.md

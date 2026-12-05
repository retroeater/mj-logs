# CHAT-1205-PRP-81

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp
- 着手時HEAD: f6748a9bc

## 指示

【Claude作成】Claude Code 向け指示：PRP-79 の判断待ち3件を入れる（個別ページの「すべての実況・解説（N件）」を実況・解説の面がある人だけにし、N を実況・解説の件数にする）してマージする Chat-Ref: CHAT-1205-PRP-81 マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、生成物の差が pro/ の中だけ〈pro/ のサイトマップの lastmod を含む〉で、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること） 貼る時機: CHAT-1205-PRP-80 が完了してから（同じ作業ブランチを使うため） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる（PRP-80 がまだ終わっていない見込み）。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1205-PRP-79 の「判断が必要なこと」3件に平野さんが答えたので、それを入れて記録する。
決定（平野さん、2026-12-05）

* PRP-79 の1: 書籍の面の「もっと見る」は今のまま（紺の文字）。サイトの中の「もっと見る」はすでに同じ見た目でそろっている（同日の「青字にしない」を置き換え）
* PRP-79 の2: 「すべての実況・解説（N件）」は、実況・解説の面がある人にだけ出す。N はその人の実況・解説の件数にする。行き先は今の放送対局の名前の検索のまま（行き先では対局者として出た回も混ざるのを受け入れる）。放送対局（live/）に実況・解説だけの絞り込みを足すかは LVP に伝言で任せた
* PRP-79 の3: 比較ページで選手を選ぶ候補の一覧の「（東京・34期）」は短い書き方のまま（正式な書き方は、選んだ後の表の所属の欄だけ）
* このマージは承認済み（上の条件つき）

前提（チャット側。平野さんの決定ではない）

* 「実況・解説の件数」は、個別ページの実況・解説の面に出している行と同じデータから数える（面の行数と「もっと見る」でたたんだ分を合わせた全件）。面が無い人（0件）にはリンクを出さない
* 当てはまる人数（リンクが出る人・出なくなる人）と、例を2人（slug・N）ログに書く
* 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-81）の節を足し、`docs/notes/pro-pages.md` を直す。前のログ `docs/logs/CHAT-1205-PRP-79.md` の `## 報告` の状態の末尾に `/ 続き: CHAT-1205-PRP-81` を足す。#641 にコメントする

手順

1. 「すべての実況・解説（N件）」を直し、テストを直す・足す（面がある人・無い人・N の数え方）
2. テストを全部回す（AI 検索の player・redo などのテストが落ちた場合は、落ちたテストの名前をログに書いて止まる）。作業ブランチの ref で pro/ を作り直し、生成物の差が pro/ の中だけであることを確かめる
3. 条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の個別ページ（面がある人・無い人を1人ずつ）で新しい形であることを確かめる

止まる条件

* 上の手順2 のテストの止まる条件
* pro/ の外の生成物に差が出た
* 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-81.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はあるが、貼られた指示文では見出しから「作業ブランチの片付け」までが改行なしの1行につながっていた（中身の欠けは無い）。PRP-80 はマージ済み（判断待ち）。#641 は open
- 作業ブランチ: origin/work/1205-prp・ローカルとも origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp/docs/logs/CHAT-1205-PRP-81.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-prp
- 確認用URL: 作業中
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f6748a9b）: https://github.com/retroeater/mj-logs/tree/main/guide/f6748a9b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f6748a9b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f6748a9b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f6748a9b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f6748a9b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f6748a9b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f6748a9b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md

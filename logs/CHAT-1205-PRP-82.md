# CHAT-1205-PRP-82

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp
- 着手時HEAD: 3dd8b799c

## 指示

【Claude作成】Claude Code 向け指示：pro/ の個別ページの「すべての実況・解説（N件）」の行き先を live/ の `?staff=` に替え、PRP-80 の判断を記録してマージする
Chat-Ref: CHAT-1205-PRP-82
マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、生成物の差が pro/ の中だけ〈pro/ のサイトマップの lastmod を含む〉で、リンクのある全員で N と行き先の行の数が一致し、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること）
貼る時機: CHAT-1205-PRP-81 が完了してから（同じ作業ブランチを使うため）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる（PRP-81 がまだ終わっていない見込み）。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
放送対局（LVP）が live/ に実況・解説だけの絞り込み `?staff=<名前>` を足した（CHAT-1205-LVP-79、マージ済み）ので、pro/ の「すべての実況・解説（N件）」の行き先をそれに替え、表示の件数と行き先の件数を一致させる。あわせて PRP-80 の判断2件を記録する。

### 決定（平野さん、2026-12-05）
- 「すべての実況・解説（N件）」の行き先は live/ の `?staff=<名前>` にする（PRP-81 で入れた「行き先は今の名前の検索のまま」を置き換え）。N は実況・解説の件数（PRP-81 のまま）
- PRP-80 の1: 個別ページの誕生日のチップ（`?birthday=MM-DD`、同じ誕生日の人に絞る）は今のまま。絞り込みの「誕生月」と使い分ける
- PRP-80 の2: 絞り込みの1行（例「★お気に入り・所属: 東京」）の並びも、シートのカテゴリの並びにそろえたまま
- このマージは承認済み（上の条件つき）

### LVP からの伝言（2026-12-05、要点）
- 行き先: `/live/?staff=<名前>`（相対なら `../../live/?staff=<名前>`、`from` なし）。名前は pro/ の放送対局の役と同じ現在名（`Page.people("casters")`・`Page.people("commentators")`、卓ごとの実況・解説を含む）
- LVP の確かめ: 実況・解説として出る145人の全員で、`?staff=` の行の数と個別ページの実況・解説の件数が一致。例 `/live/?staff=HIRO柴田` は82行
- LVP-79 の突き合わせ（PRP-81 の前の時点）: N は `?q=` の全文検索の件数（`live_cards()` の `count`）のままで、リンクのある109人のうち98人で実況・解説の件数と違った。ずれた人の表は LVP-79 のログ（`docs/logs/CHAT-1205-LVP-79.md`）

### 前提（チャット側。平野さんの決定ではない）
- PRP-81 で N をどう数えたかを確かめ、`?staff=` の数え方（LVP-79 のログ）と同じ集合になるようにする（卓ごとの実況・解説を含むか、同じ動画を2つの役で数えるか）。違っていれば `?staff=` の数え方に合わせる
- 確かめ: 作業ブランチの生成物で、リンクのある全員について N と `live/` 側で `?staff=` が出す行の数（live/ の生成物か、LVP-79 と同じやり方で数える）を突き合わせ、人数・一致の数・ずれた人をログに書く。1人でもずれればマージせずに止まる
- 名前の URL の符号化は、今の `?q=`・`?player=` のリンクと同じ作り方にする
- 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-82）の節を足し（PRP-80 の2件を含む）、`docs/notes/pro-pages.md` を直す。前のログ `docs/logs/CHAT-1205-PRP-80.md` の `## 報告` の状態の末尾に ` / 続き: CHAT-1205-PRP-82` を足す。#641 にコメントする

## 手順
1. 行き先を `?staff=` に替え、N の数え方を確かめる。テストを直す・足す
2. テストを全部回す（AI 検索の player・redo などのテストが落ちた場合は、落ちたテストの名前をログに書いて止まる）。作業ブランチの ref で pro/ を作り直し、生成物の差が pro/ の中だけであることと、N と行き先の件数の突き合わせを確かめる
3. 条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の個別ページ（HIRO柴田 ほか1人）でリンクが `?staff=` に行き、N と行き先の行の数が同じことを確かめる

## 止まる条件
- 上の手順2 のテストの止まる条件
- N と行き先の件数が1人でもずれる
- pro/ の外の生成物に差が出た
- 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-82.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。PRP-81 はマージ済み（判断待ち。この指示がその判断への答え）
- 作業ブランチ: origin/work/1205-prp・ローカルとも origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた

## 報告
- 状態: 作業中
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp/docs/logs/CHAT-1205-PRP-82.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04433287）: https://github.com/retroeater/mj-logs/tree/main/guide/04433287

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04433287/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04433287/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04433287/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04433287/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/04433287/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/04433287/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md

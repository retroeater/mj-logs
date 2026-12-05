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
- #641 に着手のコメント（7433123076）
- N の数え方の確かめ: pro/ の N は `live_cards()` の3つ目の値で、`page_roles()` の実況・解説の集合（`Page.people("casters")`・`Page.people("commentators")` の現在名。`Page.people()` は複数の卓を続けて配信した動画では卓ごとの実況・解説）に名前があるページの数（1ページ1件。同じ動画で対局者と実況を兼ねても実況・解説の側では1件）。live/ の行の `data-staff` は LVP-79 のログのとおり同じ `Page.people()` の2つの役の現在名を重なりを除いて並べたもの（1ページ1行）。同じ集合なので数え方は変えていない
- 実装（c334538c2）: `live_panels()` の「すべての実況・解説（N件）」の行き先を `/live/?staff=<名前>` に替えた（名前は `?player=` と同じ `name_query()`）。行を足す条件は、リンクは実況・解説の面がある人だけに出るので「最後の面」を「実況・解説の面（i == 1）」にした（挙動は同じ）。古いコメント（「live/ に実況・解説だけで絞る指定は無い」）を置き換えた
- テスト（`test_pro_pages.py`）: 行き先を `?staff=X` に替え、実況・解説の面の下に1つ・`?q=` が無いことを確かめる。修正前のコードでは2件落ちることを確かめた
- テスト: `python3 -m unittest discover -s scripts/tests` 2690 件 OK。Node: workers/ask 257・pros-redirect 7・scheduler 47・scripts/tests/js 29 pass（AI 検索の player・redo を含めて失敗なし）
- 作業ブランチで `regenerate-page.yml`（pro_pages）を実行（47487406458、success、59b0e99ed）。差は pro/ の 109 ファイル（各1行）だけで、pro/ の外の差は無い。生成物で `live/?q=` のリンクは0件、`live/?staff=` は109件
- 突き合わせ（59b0e99ed の生成物）: pro/ の各個別ページから「すべての実況・解説（N件）」の N と `?staff=` の名前を読み、`live/index.html` の行（969件）を作業ブランチの `assets/live.js` の `readParams()`・`matchesEntry()` を node で回して数えた。リンクのある109人のうち一致109人・ずれ0人。例: HIRO柴田（hiro.shibata.17）82=82、阿久津翔太（shota.akutsu.34）78=78。あわせて、live/ の `data-staff` に出る145人のうち pro/ に個別ページがあってリンクが無い人は0人
- 59b0e99ed の `Workers Builds: mj` success
- docs（9717f35e0）: `docs/notes/pro-pages.md`（行き先と数え方）、`docs/notes/live-page-design.md`（「リンクを替えるのは pro/ の指示」を替えた後の記述に）、`docs/decisions/pros.md` に節（PRP-80 の2件を含む）。PRP-80 の2件は pro-pages.md にすでにその形で書いてある（誕生日のチップは日のまま・1行の並びはシートのカテゴリの並び）ので、そこは変えていない。前のログ CHAT-1205-PRP-80 の状態に「 / 続き: CHAT-1205-PRP-82」を足した
- レビュー（新しい文脈のサブエージェント、1往復）: 直すべき なし。N と live/ の行は同じ `Page.people()` から作るので組み立てでも一致し、実データでも109件一致（同じ行で対局者と実況を兼ねる10行も両側で数える）。条件の書き換えで挙動は変わらない。新しいテストは修正前のコードで2件落ちる。
  軽微: テスト名 `test_more_link_under_last_panel` が「最後の面」のまま（差分を増やさないため直さない）。live/ の `writeUrl()` が `?staff=X` を `?staff=X&from=` に書き換える（LVP-79 の範囲で見た目だけ。`?player=` と同じ作り。この指示の対象外）
- マージ: push 直前に HEAD = origin/work/1205-prp と `merge-base --is-ancestor origin/cloudflare HEAD` を確かめ `git push origin HEAD:cloudflare`（3dd8b799c..bfa87453e）
- マージの後: 「ページの再生成」success（47488168047、差が無くコミットなし）、「サイトマップの lastmod の同期」success、「公開対象の検査」success。bfa87453e の `Workers Builds: mj` は success（同じ `external_id` の in_progress の check-run がもう1つ残るが、前のコミット〈59b0e99ed・04433287c〉でもビルドごとに同じ形で残っており、完了した方が success）
- 本番（UA に mj-internal）: 個別ページの HTML で HIRO柴田は `href="/live/?staff=HIRO柴田"` の「すべての実況・解説（82件）」、魚谷侑未は「（34件）」。Playwright で本番の live/ を開き、`?staff=HIRO柴田` は82行、`?staff=魚谷侑未` は34行（N と一致）
- #641 に完了のコメント（7433311064）

## 報告
- 状態: 完了
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-82.md
- 比較URL: https://github.com/retroeater/mj/compare/3dd8b799c...bfa87453e
- 確認用URL: プレビューあり（URL は最終報告）。本番は HIRO柴田（82件）・魚谷侑未（34件）の個別ページと live/ の `?staff=`
- マージ: 済（bfa87453e）
- issue: #641（着手と完了のコメント）
- 判断が必要なこと: なし
- 未確認の項目: なし（本番の個別ページは HTML で、live/ の行の数はブラウザ〈Playwright〉で確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 437d652f）: https://github.com/retroeater/mj-logs/tree/main/guide/437d652f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md

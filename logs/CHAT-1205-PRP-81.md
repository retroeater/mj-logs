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
- #641 に着手のコメント（7432783728）
- 決定の1・3（書籍の「もっと見る」・比較ページの候補の一覧の所属）は今のままなので、コードは変えていない（docs/decisions に記録）
- 実装（決定の2）: `live_cards()` の3つ目の値を、名前の部分一致の件数から実況・解説として出た対局の件数（面に出す `staff` を `LIVE_RECENT` で切る前の全件。対局者の件数 `played` と同じ数え方）に替えた。`live_panels()` はその件数が1以上のとき（＝実況・解説の面がある人）だけ「すべての実況・解説（N件）」を出す。
  行き先は `/live/?q=<名前>` のまま。名前の部分一致の件数にしか使っていなかった `Card.key`・`live_key()`・`import unicodedata` を外した（ほかで使われていないことを grep で確かめた）
- live/ にはすでに実況・解説だけの絞り込み `?staff=<名前>` がある（docs/notes/pro-pages.md に LVP の側の記述。2026-12-05 に足したとある）。この指示の決定は「行き先は名前の検索のまま」なので替えていない →「判断が必要なこと」へ
- テスト（`test_pro_pages.py`）: 件数は役ごとで部分一致の別人を数えない（`count` 6→1）・実況・解説の面が無い人には出さない・面がある人だけの場合はその面の下に1つ・N は実況・解説の数。修正前のコードは部分一致の件数（6・5）で、面が無い人にも出すので落ちる
- テスト: `python3 -m unittest discover -s scripts/tests` 2690 件 OK。Node: workers/ask 257・pros-redirect 7・scheduler 47 pass（AI 検索の player・redo を含めて失敗なし）
- 作業ブランチで `regenerate-page.yml`（pro_pages）を実行（47485095455、success、dacb40330）。差は pro/ の 463 ファイルだけ
- 当てはまる人数: リンクが出る人 109名（すべて実況・解説の面がある人。面があるのにリンクが無い人は0）。出なくなった人 365名（PRP-79 の後は 474名に出ていた）。件数が変わった例:

| slug | 前の N（名前の部分一致） | 今の N（実況・解説） |
|---|---|---|
| shota.akutsu.34 | 90 | 78 |
| akira.wakutsu.23 | 113 | 44 |

  面が無くリンクが消えた例: hiroki.aoshima.33（「すべての放送対局（2件）」だけ）
- docs（be5aed48b）: `docs/notes/pro-pages.md`、`docs/decisions/pros.md` に節。前のログ CHAT-1205-PRP-79 の状態に「 / 続き: CHAT-1205-PRP-81」を足した
- ed5af20f3 の `Workers Builds: mj` success
- レビュー（新しい文脈のサブエージェント、1往復）: 直すべき なし（新しいテストは修正前のコードで落ちることも確かめた。生成物で面のあるページとリンクのあるページが109件で一致）。
  軽微のうち、実況・解説の件数を3件で切らないことのテスト・古い docstring とテストのコメント・使わない戻り値の名前（`_count`→`_staffed`）を直した（d6a5c4302）。「最後の面の下に1つだけ」の条件はもう冗長だが害は無いので残した
- d6a5c4302 の `Workers Builds: mj`・check success。テスト 2690 件 OK、Node は失敗なし
- cloudflare が別のセッションの変更（CHAT-1205-WKP-33〜35: Worker のテストを check-assets・run-daily で回す CI と CLAUDE.md の1行、LVP-79 のログ）で進んでいたので取り込み（04433287c、衝突なし。pro/ の生成物には触れない変更）。テスト 2690 件 OK、04433287c の `Workers Builds: mj` success
- マージ: push 直前に HEAD = origin/work/1205-prp と `merge-base --is-ancestor origin/cloudflare HEAD` を確かめ `git push origin HEAD:cloudflare`（b202462d0..04433287c）
- マージの後: 「ページの再生成」success（47485785357、差が無くコミットなし）、「サイトマップの lastmod の同期」success、「公開対象の検査」success。
  `Workers Builds: mj` は同じコミットにプレビューと本番の2回のビルドがあり（`filter=all` で `external_id` が2つ）、どちらも success
- 本番: shota.akutsu.34 は「すべての実況・解説（78件）」と実況・解説の面あり。hiroki.aoshima.33 は実況・解説の面が無く、リンクも無い（「すべての放送対局（2件）」だけ）
- #641 に完了のコメント（7432953831）

## 報告
- 状態: 判断待ち / 続き: CHAT-1205-PRP-82
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-81.md
- 比較URL: https://github.com/retroeater/mj/compare/f6748a9bc...04433287c
- 確認用URL: プレビューあり（URL は最終報告）。阿久津翔太（78件）・青嶋宏樹（リンクなし）の個別ページ
- マージ: 済（04433287c）
- issue: #641（着手と完了のコメント）
- 判断が必要なこと:
  1. live/ には実況・解説だけの絞り込み `?staff=<名前>` がすでにある（docs/notes/pro-pages.md の LVP の記述。「このリンクを `?staff=` に替えるのは pro/ の指示」とある）。この指示の決定どおり、行き先は名前の検索（`?q=`）のままにした。`?staff=` に替えると、行き先の件数と N がそろう。替えるかどうか
- 未確認の項目: ブラウザでの本番の見え方（本番の HTML までは確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 967ffa69）: https://github.com/retroeater/mj-logs/tree/main/guide/967ffa69

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f268ac46.md

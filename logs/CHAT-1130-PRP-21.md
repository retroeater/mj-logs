# CHAT-1130-PRP-21

- 着手日時: 2026-11-30
- 対象issue: #641
- ブランチ: work/1130-prp
- 着手時HEAD: b51cdae48

## 指示

【Claude作成】Claude Code 向け指示：pro/ の公開の前に、11/1 以降のほかのページ（放送対局・最強戦・ログほか）の変更・改善と pro/ との平仄と、pro/ に援用できるかを包括的にレビューする（読むだけ） Chat-Ref: CHAT-1130-PRP-21 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（変えるのは docs/logs と docs/decisions だけ） 貼る時機: いつでも（新しいセッションを推奨〈調べる範囲が広いため〉） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1130-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/（#641）は公開のブランチ work/1101-prp-pub の準備を 2026-11-04 に終え、告知動画を待っている。その後の約4週間に、ほかのページで変更・改善が多く入った。pro/ がそれらと食い違ったまま公開しないように、11/1 以降の変更を洗い出し、pro/ との平仄と、pro/ に援用できるかを1つの表にする。平野さんが1件ずつ進めるかを決められる形にする。この指示では表を作るだけで、コード・生成物・公開のブランチ・issue の本文と状態は変えない（#641 への着手中・完了のコメントは書く）。
決定（2026-11-30、平野さん）

* 「放送対局」「最強戦」「ログ」などで 11/1 以降に入ったすべての変更・改善について、pro/ との平仄と、機能を pro/ に援用できるかを包括的にレビューする。観点は UI・デザイン・アクセシビリティ・SEO/AIO・AI コンシェルジュなど
* （以前の決定、2026-11-04）告知動画はまだ保留する。非公開のまま進められる作業をすべて済ませて、公開直前の状態にする
* （以前の決定、2026-11-15）Search Console の基準は、公開のマージの指示の冒頭で `fetch-gsc.yml` を手動で実行して取る

前提（チャット側。平野さんの決定ではない）

* 平野さんは 2026-11-30 に「live/ が公開されました」と伝えた。live/ 自体は 2026-11-04 に公開済み。告知動画は CHAT-1130-LVP-64・65 で仕上げの段階にある（要確認。LVP-65 のログの `## 報告` を読んで、今の状態を書く）
* origin/work/1101-prp-pub は 2026-11-04（CHAT-1104-PRP-20）のままで、origin/cloudflare から約2,000コミット遅れている（チャット側が 2026-11-30 に `git rev-list --count` で 1,995 と数えた）
* 11/5 以降に cloudflare の pro/ に入った変更がある（チャット側が `git log` で見たもの: 990ffc85a「drop opening frames from live/ 放送予定 and pro/ plans」・884575e3a・d8b3a5bfb・b1276d8af）。ほかのチャットが pro/ を変えた例で、平仄の表に載せる
* 11/1 以降によく変わった文書（チャット側が `git log --name-only` で数えた。読む手がかりで、全部ではない）: `docs/notes/ask-worker.md`・`docs/notes/log-page.md`・`docs/notes/live-page-design.md`・`docs/notes/saikyo-page-design.md`・`docs/notes/design.md`・`docs/notes/top-page.md`・`docs/notes/title-pages.md`・`docs/notes/static-generation.md`・`docs/notes/cloudflare.md`・`docs/notes/redirects.md`、`docs/decisions/` の live・saikyo・houou・top・title・seo-bing・security・pros・site-review・operations・automation、`style.css`・`navbar.js`・`assets/log.js`・`assets/top.*`・`scripts/lib/live*.py`
* pro/ のトップの質問欄は 2026-11-04 に外した（PRP-11、TOP の依頼）。AI コンシェルジュの観点は「ほかのページでコンシェルジュに入ったものが pro/ の個別ページ・データ（`pro/search.json`・`plans.json`）を使う／使えるか」と「pro/ に入れるべきか」の2つ
* 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下。まとめて送るときは UA に `mj-internal` を含める（CLAUDE.md）

手順

1. #641 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1104-PRP-16 のログの「2. 洗い出しの表」と CHAT-1104-PRP-20 のログの `## 報告`、`docs/notes/pro-pages.md`「公開のマージ」を読み、4週間前の時点の残りを把握する。`git log --since=2026-11-01 origin/cloudflare`（生成のコミットを除く）と `docs/decisions/` の 11/1 以降の決定から、pro/ に関係しうる変更を全部拾う。未マージの `work/*`（`git branch -r --no-merged origin/cloudflare`）のうち pro/・navbar・`style.css`・共有の `scripts/lib/`・生成の部品に触れるものも表にする。公開のブランチと origin/cloudflare の取り込みの見込みを `git merge-tree` などで、作業ツリーを変えずに確かめる（衝突するファイルの一覧と、PRP-18 の解き方で解けるか）
2. レビューの表を1つ作る（件数で済ませず全件。「略」にしない）。列: 番号・出所（ページ／コミット・決定・文書の節）・変更・改善の中身・観点（UI／デザイン／アクセシビリティ／SEO・AIO／AI コンシェルジュ／性能・配信／運用・生成／セキュリティ・CSP／テスト）・pro/ の今（cloudflare と公開のブランチのどちらで確かめたか、ファイルと行）・平仄（合っている／ずれている／該当なし）・援用（できる／できない／判断が要る）・大きさ（S/M/L と触るファイル）・依存・区分（①未公開のまま本番に入れられる〈pro/ の中だけで効く〉 ②公開のブランチに足しておける ③公開のマージ・当日にしかできない ④公開の後でよい）・Code の見立て（見立てであって決定ではないと書き分ける）。少なくとも次を確かめて表に入れる: 共通の部品・CSS の変更が pro/ の見た目を変えていないか（プレビューか本番の pro/・pro/sho.shiratori.23/ を 360px と広い幅、ライトとダークで見る）、canonical・構造化データ・`llms.txt`・サイトマップ・OGP の新しい決まりと公開のブランチの差、アクセシビリティ（見出しの順・ラベル・コントラスト・キーボード操作）の新しい決まり、ほかのページの検索・絞り込み・お気に入り・予定の出し方の改善
3. 表の後に、区分ごとの件数と番号の一覧、公開のマージの前にしておくと良いものの見立て（3本程度の指示に分けたときの束ね方）を書く。上の「決定」を docs/decisions/pros.md に足す。#641 に完了のコメント（ログの表へのリンクと区分ごとの件数）を書く

止まる条件

* #641 にほかのセッションの着手中のコメントが残っている
* この指示で変えてよいのは docs/logs・docs/decisions と #641 へのコメントだけ。ほかを変える必要が出たら、変えずに「判断が必要なこと」に書く（公開のブランチへの取り込みもしない）
* 本番へのリクエストが上の上限を超えそうになった（超える前にやめ、見られなかったものを「未確認の項目」に書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-21.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1130-prp
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp/docs/logs/CHAT-1130-PRP-21.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b51cdae4）: https://github.com/retroeater/mj-logs/tree/main/guide/b51cdae4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b51cdae4.md

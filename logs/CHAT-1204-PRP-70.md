# CHAT-1204-PRP-70

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp（マージ済みのローカルを origin/cloudflare へ fast-forward）
- 着手時HEAD: 868c83bff（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の比較ページの見出し・表の見せ方・値の行き先を直し、Google カレンダーの追加を案Bにし、PRP-53 のレビューの残りを直してマージする Chat-Ref: CHAT-1204-PRP-70 マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、公開中のページの生成物が変わらず〈差は pro/ の中だけ〉、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること） 貼る時機: いつでも（CHAT-1204-PRP-69 は完了・マージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開の前に入れると決めていた残りのうち、比較ページの直し・Google カレンダーの追加の直し・CHAT-1203-PRP-53 のレビューの残りを入れる（2026-12-04 の平野さんの決定の順の3つ目）。pro/ は未公開のまま。
決定（平野さん）
比較ページ（2026-12-04）

* 見出しは「選手比較」（今の「選手を比べる」から替える）
* 選んだ後のカードの「変更」のボタンは残す（CHAT-1204-PRP-69 で残したまま）
* 表で値の大きい方（良い方）の太字の強調はやめる
* 値のリンクの青字はやめ、ふつうの文字の色のままにする（押して移れる動きは残す）
* 「役職」の行は比べる項目から外す
* 表の見出しの「項目」の文字は外す
* 値を押したときの行き先: 所属は「連盟プロ」をその所属で絞り込んだ一覧、入会はその入会期で絞り込んだ一覧、段位はその段位で絞り込んだ一覧（ほかの行の行き先は今のまま） Google カレンダー（2026-12-04）
* 個別ページの「出演予定をカレンダーに追加（自動更新）」の「Google カレンダー（PCのみ）」の行は、`https://calendar.google.com/calendar/render?cid=` の後ろにその選手の `webcal://ryoei.pro/pro/<slug>/plans.ics` を URL 符号化して付けたリンクにする（案B）。今の空の追加画面（`…/r/settings/addbyurl`）へのリンクは置き換える。新しいタブで開く今の動きと、行の文言・並びは今のまま。平野さんが PC で白鳥翔の URL を開き、Google カレンダーの「カレンダーを追加」の確かめに `webcal://ryoei.pro/pro/sho.shiratori.23/plans.ics` が出ることを確かめた PRP-53 のレビューの残り（2026-12-04）
* 公開の前にマージできるものとして、PRP-53 の所見のうち「第1弾の中で直してよい」ものを直す このマージは承認済み（上の条件つき。2026-12-04）

前提（チャット側。平野さんの決定ではない）

* 「選手比較」は、比較ページの h1・ページのタイトル・パンくず・`COMPARE_TITLE` を使う所すべてにそろえる。個別ページ・トップの入口（VS のアイコン）の読み上げの名前・title も「選手比較」にする。description（`COMPARE_DESCRIPTION`）の文は変えなくてよい
* 所属・入会・段位の行き先は、個別ページの名前の面のチップ（`generate_pro_pages.py` の `face_chips()`）と同じクエリ（`?place=`・`?joined=`・`?rank=`）の pro/ のトップにする。値の書き方の違い（入会の「23期」とクエリの期の数など）は face_chips() と同じ作り方で合わせ、書き写しを増やさない（JS で作るなら、compare.json に行き先のクエリを載せるなど、生成側の1か所から出す形を選んでよい）
* 「役職」を外したら、compare.json の `posts` と、使われなくなるコード・テスト・CSS も外す
* PRP-53 の所見（ログ `docs/logs/CHAT-1203-PRP-53.md` の「所見の表」F-1〜F-29）は、1件ずつ今の cloudflare で直っているかを確かめ、表にしてログに書く（直っている・今回直した・直さない〈理由〉）
   * 今回直すのは、区分が「第1弾」「第1弾（残りの作業）」「第1弾（同上）」のもので、まだ直っていないもの
   * 直さないもの: 区分が「第2弾（年表）」（F-7・F-12・F-28）と「公開の段」（F-4・F-14・F-15・F-16）のもの
   * F-24（英字が変わったときの予定の URL）は、仕様の文（`docs/notes/pro-pages.md`）に「slug が変わると旧 URL は 404 になる」と一言足すだけにし、転送の表に .ics を載せるかは「判断が必要なこと」に書く
   * F-26 は、`check_unused_names.py` の説明に利用先（役職・書籍・道場部）を足すだけにする（動きは変えない）
   * 直すと公開中のページの生成物が変わるもの・決定と食い違うものは直さずに書く
* 記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-70）の節を足し、`docs/notes/pro-pages.md` を直す。#641 にコメントする

手順

1. 比較ページと Google カレンダー: 上の決定を入れる。テストを直す・足す（行き先の URL・「役職」の行が無いこと・強調の class が付かないこと・Google カレンダーのリンクの URL）
2. PRP-53 の残り: 所見の表を作り、直すものを直す。所見ごとにテストを足す（表の「直しの案」にテストがあるもの）
3. 確かめとマージ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）。作業ブランチの ref で pro/ を作り直し、公開中のページの生成物が変わらないことを確かめる（サイトマップの `<lastmod>` の揺れが出たら、origin/cloudflare の版に戻すコミットで消す）。比較ページを 390px の明るい配色で1枚スクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-70/` に置く。条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の pro/ が noindex のままかを確かめる

止まる条件

* 上の手順3 のテストの止まる条件
* 公開中のページの生成物に差が出た
* 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。所見の表は `## 経過` に全件で書き、「判断が必要なこと」には平野さんの判断が要るものだけを書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-70.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。指示欄の末尾は指示文の最後の行と一致。PRP（3文字）は既存の識別子の続き
- 作業ブランチ: work/1204-prp はマージ済み（origin/cloudflare の祖先）。ローカルを `git merge --ff-only origin/cloudflare` で 868c83bff へ

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-70.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 868c83bf）: https://github.com/retroeater/mj-logs/tree/main/guide/868c83bf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/868c83bf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/868c83bf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/868c83bf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/868c83bf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/868c83bf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/868c83bf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/23d19364.md

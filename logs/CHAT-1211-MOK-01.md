# CHAT-1211-MOK-01

- 着手日時: 2026-12-11
- 対象issue: なし（起票する）
- ブランチ: work/1211-mok
- 着手時HEAD: 5188da3fe1

## 指示

【Claude作成】Claude Code 向け指示：第21期女流桜花と第8期WRC-Rリーグの最終成績の反映を issue に起票し、期限の決め方を記録する Chat-Ref: CHAT-1211-MOK-01 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1211-mok を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-mok を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-mok の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
期が終わった2つのリーグの最終成績を、サイトに反映する作業として issue に起票する。あわせて、平野さんが決めた期限の決め方を docs/decisions に記録する。
決定（2026-12-11、平野さん）

* 「第21期女流桜花の最終成績を反映する」をタスクにする。本来の期限は 2026-11-23、今の期限は 2026-12-11。期限は毎年、女流桜花のプレーオフの最終日にする。
* 「第8期WRC-Rリーグの最終成績を反映する」をタスクにする。本来の期限は 2026-11-23、今の期限は 2026-12-11。期ごと（半年ごと）の WRC-R のトーナメントの日に反映する。
* 2つとも issue を起票する。

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 2つの issue は分けて起票する（期限の決め方が違うため）。ラベルは付けない。
* チャット側は 2026-12-11 に、REST の search/issues で「桜花」「WRC-R」「最終成績」「成績を反映」を検索した。同じ主題の issue は見つからなかった。似た形の issue は #365（WRC リーグの第18期以降の成績を反映する、open。WRC-R とは別のリーグ）。関係する closed の issue は #591（ouka/ を公開する）と #611（wrcr/ を公開する）。
* 反映先のページは ouka/ と wrcr/、データの置き場は docs/notes/ouka-top.md と docs/notes/wrcr-top.md に書かれている見込み（要確認）。
* チャット側は、カレンダー「ryoei.pro」に 2026-12-11 の終日の予定を2件作った（件名は上の2つの題のまま）。issue の番号が決まったら、チャット側が件名を「【R#番号】…」に直す。
* 起票した issue の本文に書く「やること」は、#365 の本文の形と、上の2つの docs/notes に合わせて Code が書いてよい（シートの ID・URL は書かない）。

手順

1. 起票の前に、CLAUDE.md「issueの着手ルール」のとおり確かめる。同じ主題の issue（クローズ済みとコメントの決定を含む）と、未マージの `work/` ブランチ（`git branch -r --no-merged origin/cloudflare` の各ブランチのコミットの件名とログ）を見る。片方の主題で見つかったら、その主題は起票せず、もう片方だけ進める（見つけたものを報告に書く）。
2. #365 の本文と docs/notes/ouka-top.md・docs/notes/wrcr-top.md を読む。issue を2件起票する（ラベルなし）。
   * 題（案）:「女流桜花の第21期の最終成績を反映する」「WRC-R リーグの第8期の最終成績を反映する」
   * 本文: やること（反映先のページとデータの置き場）、上の「決定」の期限と期限の決め方、関係する issue（#365・#591・#611）。末尾に `Chat-Ref: CHAT-1211-MOK-01` の行を入れる。
3. 上の「決定」を、docs/decisions/README.md に従って分野のファイルに足す。起票した2件の番号と題は、ログの `## 報告` に書く。

止まる条件

* 手順1で2つの主題とも同じ issue か未マージのブランチが見つかった（起票せずに止まる）
* docs/decisions の既決が、上の「決定」と食い違っている（どちらが正か平野さんの判断が要る）
* docs/notes/ouka-top.md・docs/notes/wrcr-top.md が無く、反映先が分からない（題と期限だけで起票し、反映先は「要確認」と本文に書いて進めてよい。止まらない）
* 差分が docs/logs と docs/decisions/ の外に出る

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-MOK-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子確認: `CHAT-*-MOK-*` のコミット・ログは全ブランチに無し。origin/work/1211-mok も無し → `git checkout -b work/1211-mok origin/cloudflare`。
- 0. 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致。
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順はすべてある（欠けなし）。
- 指示文の issue の state: 対象（着手・コメント・クローズ）にする既存 issue は無い（#365・#591・#611 は経緯の参照）。
- 手順1（重複）: REST の search/issues（`is:issue` 付き）で「桜花」「WRC-R」「最終成績」「成績を反映」「ouka」「wrcr」「第21期」「第8期」を検索。同じ主題の issue は無し。近いものは #365（WRC リーグ、open）・#587（鳳凰戦の進行中の期の成績、open）で、どちらも別主題。
  未マージの `origin/work/*`（1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1209-aic-fail・1209-rsc・1210-fcs・1211-top-2）のコミットの件名に ouka/ の第21期・wrcr/ の第8期の反映は無し。
- 現状の確かめ: `workers/ask/data-ouka.json` の asof は「第20期終了時点」、`data-wrcr.json` は「第7期終了時点」。どちらもまだ反映されていない。
- 手順2: #365 の本文、docs/notes/ouka-top.md・docs/notes/wrcr-top.md を読み、2件を起票（ラベルなし）。
  - #744 女流桜花の第21期の最終成績を反映する（データの置き場は「桜花」シート〈第21期は「表示」N〉、決定戦は「タイトル」シート）
  - #745 WRC-R リーグの第8期の最終成績を反映する（「WRCR」シート、「タイトル」シートの「WRC-Rリーグ」、期が変わったら `WRCR.result_urls` に次の期の URL）
  - シートの ID・URL は書いていない。本文の末尾に `Chat-Ref: CHAT-1211-MOK-01`。
- 手順3: ouka/・wrcr/ の決定は docs/decisions/houou.md に置かれている（2026-10-19 CHAT-1019-WRR-03 など）ので、同じファイルに足した。既決の「第8期は完了後に「表示」Y で入れる」（WRR-03）とは食い違わない。指示文の「決定」の行はすべて平野さんの判断と読める。チャット側の前提（分けて起票・ラベルなし）は「チャット側の前提」と明記して分けた。
- 差分は docs/logs と docs/decisions/ だけ。docs のみなのでサブエージェントのレビューは対象外。
- マージ: check-assets は走らない差（docs/logs・docs/decisions だけ）なので `python3 -m unittest discover -s scripts/tests` を手元で流した（3008 件 OK）。再 fetch・祖先の確認の後 `git push origin work/1211-mok:cloudflare` → `5188da3fe1..ebb5e65819`。

## 報告

- 状態: 完了
- ブランチ: work/1211-mok
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1211-MOK-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-mok
- 確認用URL: なし
- マージ: 済（ebb5e65819。fast-forward。この最終ログは docs/logs のみの追いの push）
- issue: #744 女流桜花の第21期の最終成績を反映する、#745 WRC-R リーグの第8期の最終成績を反映する（起票、ラベルなし）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 19392a3c）: https://github.com/retroeater/mj-logs/tree/main/guide/19392a3c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5188da3f.md

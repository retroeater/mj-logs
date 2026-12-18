# CHAT-1218-WRT-01

- 着手日時: 2026-12-18
- 対象issue: #365
- ブランチ: work/1218-wrt
- 着手時HEAD: 5b66514

## 指示

【Claude作成】Claude Code 向け指示：WRC リーグ第20期の最終成績を JWRC タブに貼る TSV と照合の表を作る（#365） Chat-Ref: CHAT-1218-WRT-01 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1218-wrt を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
WRC リーグ第20期の最終成績が公式に出たので、平野さんが正本の「JWRC」タブに貼る TSV（全行）と照合の表をログに作る（#365。docs/decisions/operations.md の #365 の入力の分担: Code が TSV と照合の表を作り、平野さんがブックに貼る）。コードとシートは変えない。
決定（2026-12-18、平野さん）

* 第20期のトーナメントの組み合わせ表（予備予選・1次・2次・ベスト16）をチャットで示した。これを「通過」の範囲の根拠にする

前提（チャット側。平野さんの決定ではない）

* チャット側の判断（組み合わせ表の読み取り）: 予選1〜2位はベスト16、3〜13位は2次トーナメント、14〜28位は1次トーナメント、29〜30位は予備予選。31位以下で予選の順位から出ている人はいない。よって「結果」は 1〜30位を「通過」、31位以下を全員「敗退」にする（docs/decisions/operations.md の CHAT-1018-WRC-03・04 の決まり。地方予選・PQ・他タイトル枠から出た人は予選の行の「結果」に影響しない）
* 公式の成績表: https://www.ma-jan.or.jp/result-champions-league/118137.html （題「第20期JPML WRCリーグ 最終成績表」、2026-12-18。10/15 の途中経過と同じ URL で中身が置き換わった）。チャット側が WebFetch（要約を返す道具）で見た範囲では: 文字の表（画像ではない）、93行（1〜93位）、列は順位・名前・合計・第1〜5節、合計が「敗退」の行は 85〜93位の9行。29位 八木ヒカル・30位 南ていか・31位 こうちゃん（いずれも要確認）
* 第18期の表は画像で、ページの HTML コメントに古い表が隠れていた（CHAT-1015-MCK-11・13）。今回も隠れた表・別の表が無いかを確かめる
* 「JWRC」タブは12列（名前・期・順位・結果・合計・第1〜5節・表示・備考。docs/notes/jwrc-top.md）
* 途中敗退の行の「合計」の入れ方（「敗退」の文字か、出た節の合計か）は、既存の期（第19期など）の JWRC の行に合わせる（要確認。生成物 jwrc/ の第19期の途中敗退の選手の値から読み取る）
* 名前はシートでは公式の表の表記のまま（当時の表記。表示のときに「別名」を通す流れ。docs/notes/jwrc-top.md）
* 「表示」は N にする（2026-10-15 の CHAT-1015-MCK-13 の節: 新しい期は平野さんが確かめるまで N、Y にするのは平野さん）
* `JWRC.result_urls` に第20期の URL（上の 118137.html）が既にあるか（要確認。進行中の期のリンクとして使っている。docs/decisions/houou.md の 2026-10-18 の節）

手順

1. 公式の成績表を取得し、ページの HTML コメントや別の表を含めて表が1つだけかを確かめる。93行・列の見出し・合計が「敗退」の行（85〜93位）が上の前提と合うかをログに書く。取得できない（ネットワークの許可・403 等）なら止まる。
2. 貼り付け用の TSV（JWRC タブの12列の順、見出し行なし、1〜93位の全行）をログの `## 経過` にコードブロックで書く。「結果」は 1〜30位を「通過」、31〜93位を「敗退」。途中敗退の「合計」の入れ方は、前提のとおり既存の期の行に合わせ、どの期のどの選手の値から決めたかをログに書く。
3. 照合の表をログに書く: (a) 各行で第1〜5節の合計と公式の「合計」が一致するか（±0.1 を超える行は全件） (b) 名前が既存の期の JWRC の行・生成物 jwrc/ に無い選手の一覧（初出場か表記ゆれかの見分けのため。名前だけ） (c) 「通過」30行・「敗退」63行の名前の一覧 (d) `JWRC.result_urls` に第20期の URL があるか（無ければ足すコードの場所だけ書き、変えない）。あわせて #365 に「第20期の TSV と照合の表をログに作った」旨のコメントを書く（本文・状態・ラベルは変えない）。

止まる条件

* 公式の表が取得できない、表が画像だけ、または表が2つ以上ある（隠れた表を含む）
* 行数が 93 でない、または合計が「敗退」の行が 85〜93位の9行でない（数と名前をログに書いて止まる）
* 29位・30位・31位の名前が前提（八木ヒカル・南ていか・こうちゃん）と違う（通過の範囲の読み取りが崩れるため）
* 途中敗退の行の「合計」の入れ方が既存の期で一定でない（期ごとの例をログに書いて止まる）
* コード・シート・生成物を変える必要が出た（変えずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-WRT-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1218-wrt
- ログ: https://github.com/retroeater/mj/blob/work/1218-wrt/docs/logs/CHAT-1218-WRT-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-wrt
- 確認用URL: なし
- マージ:
- issue: #365
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5b66514d）: https://github.com/retroeater/mj-logs/tree/main/guide/5b66514d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b66514d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b66514d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b66514d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b66514d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b66514d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b66514d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5b66514d.md

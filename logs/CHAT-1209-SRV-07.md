# CHAT-1209-SRV-07

- 着手日時: 2026-12-09
- 対象issue: #527・#252・#250・#248・#247・#251・#274・#241・#253・#283・#270・#641・#236・#276・#646・#654・#588・#284・#430
- ブランチ: work/1209-srv
- 着手時HEAD: b2d9dafa97

## 指示

【Claude作成】Claude Code 向け指示：棚卸しの「閉じる候補」19 件を実物で確かめ、閉じる・残す・書き直すの案を出す（調査だけ。issue は閉じない） Chat-Ref: CHAT-1209-SRV-07 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1209-SRV-06 のマージの後（cloudflare に 1b32eb1f28 が入っていること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。`git merge-base --is-ancestor 1b32eb1f28 origin/cloudflare` が偽なら、何もせず止まる。

目的
包括レビューの issue の棚卸し（2026-12-09）で「不要になった可能性が高い」とした issue を、実物（コード・本番の HTML・issue のコメント全部）で確かめ、1件ずつ「閉じる・残す・書き直す」の案と根拠を出す。閉じるかどうかは、結果を見て平野さんが決める。あわせて、過去の指示文の写しの文書が今も要るかを確かめる。
決定（2026-12-09、平野さん）

* 「閉じる候補」は、Code に実物で確かめさせてから決める（この指示では閉じない）
* `docs/review-followup-instructions.md` の #4 の項の文（「『現行サイトに作り込みすぎない』方針との整合を再確認したい」）は、そのまま残す。この文書が文書ごと今も要るかは、この調査で確かめる

前提（チャット側。平野さんの決定ではない）

* 対象は 19 件。括弧の中は、棚卸しのときのチャット側の見立て（題・本文の冒頭・最新コメントとコードからの見立てで、途中のコメントは読んでいない。要確認）
   * #527（title/ に `<select>` がもう無い）
   * #252（検索欄はすべて `type="search"`）
   * #250（新しい形のナビは `aria-current` を持つ。古いナビが残っていた books/ は廃止された）
   * #248・#247・#251・#274・#241（型A〈`table.js`〉を使うのは `rh_results.html`・`rh_results_detail.html` の2枚だけ。対象だったページは退役済み）
   * #253（`index.html` は #101 の公開で置き換わった）
   * #283（新しい形は h1 を画面に出す。残る論点は title の組み立ての規則）
   * #270（色は `--mj-n-*` の1か所の定義になった。残りは #528 に寄せられるか）
   * #641（pro/ は 2026-12-05 に公開済み。公開後の直しの入れ物になっている）
   * #236（`assets/pro.js` に `mj:recent-players:pro` がある）
   * #276（`pro/compare/` がある〈noindex〉）
   * #646（書籍のページ books/ は廃止された。pro/ の書籍の面の扱いが決まっているか）
   * #654（ナビの AI 検索に統合済み。log/ は #726 に切り出し済み）
   * #588（title/ のナビは固定をやめた）
   * #284（対象の画像ファイルは消えた。アイコンの共通化は別の形で起票し直す案）
   * #430（#601 の四半期の棚卸しへ回すと既決のはず。docs/decisions/security.md で確かめる）
* 棚卸しでは 22 件だったが、次の3件は今日の決定で行き先が決まったので、対象から外す: #271・#417（全体の直し #734 の子）、#28（保留のまま独立の issue に戻した。CHAT-1209-SRV-06）
* state が closed になっている issue は、確かめずに「閉じ済み」と表に書く
* 1件ごとに確かめること
   * 本文とコメントの全部を読み、「残す理由」「残っている作業」「ほかの issue への依存・子」が無いか
   * 見立ての根拠を実物で確かめる（コードの該当箇所。本番の見え方が要るものは、確かめられる手段で確かめ、できないものは「未確認」と書く）
   * 案: 「閉じる（completed／not planned）」「残す」「書き直す（残る論点を書く）」「ほかの issue に寄せる（番号）」のどれか。閉じる案には、閉じるときのコメントの文面の案を付ける
* 各 issue へのコメント: 着手中のコメントを書き（CLAUDE.md「issueの着手ルール」）、確かめた結果と案を同じコメントを編集して足す（1 issue に1コメント。末尾に `Chat-Ref:` の行）。本文・状態・ラベル・親子は変えない
* `docs/review-followup-instructions.md` の確かめ: 文書の全体を読み、どこから参照されているか（CLAUDE.md・docs/・`.claude/`・スクリプト・ワークフロー・issue の本文やコメント）を洗い出す。項ごとに「済んだ指示の写しか、今も使う手順か」を分け、案（そのまま残す／退役の注記を置く／削除する）と根拠を出す。文書は変えない

手順

1. 19 件の state・ラベル・着手中コメントを REST で確かめる。他セッションの着手中コメントがある issue は外す（外したものを報告に書く）。残りに着手中のコメントを書く。
2. 1件ずつ「前提」のとおりに確かめ、コメントを編集して結果と案を足す。`## 経過` に全件の表（番号・題・state・根拠〈ファイルと箇所〉・残っている作業・案・コメントの URL）を書く。
3. `docs/review-followup-instructions.md` を確かめ、`## 経過` に項ごとの表と参照元の一覧、案を書く。`## 報告` の「判断が必要なこと」に、issue の案の一覧（番号と案を1行ずつ）と文書の案を書く。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に 1b32eb1f28 が入っていない
* 19 件のうち、他セッションの着手中コメントがある（その issue だけ外して進める。全部に当たるときだけ止まる）
* 変更が issue のコメントと docs/logs/・docs/decisions/ の外に及ぶ必要が出た（コード・生成物・ガイド文書・`docs/review-followup-instructions.md`・issue の本文や状態は、この指示では変えない。見つけた食い違いは報告に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。表は全件を書く（略さない）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`## 指示` 欄の末尾は一致。`git merge-base --is-ancestor 1b32eb1f28 origin/cloudflare` は真。冒頭の雛形の行の欠けなし。`work/1209-srv` は `origin/cloudflare`（b2d9dafa97）へ早送りした
- 手順1（REST、2026-12-09）: 19 件はどれも open。他セッションの着手中コメントは無い（#641 の最新は CHAT-1209-PRP-135 の「着手中→判断待ち」〈2026-12-09T04:43〉で、進行中ではないので対象に含めた。#654・#236 の着手中はどれも後に完了・判断待ち・マージのコメントがある）。#641（144件）・#654（118件）はコメントをページ送りで全部取った
- 着手中のコメント（結果と案はこのコメントを編集して足す）: #527 https://github.com/retroeater/mj/issues/527#issuecomment-7540702326、#252 https://github.com/retroeater/mj/issues/252#issuecomment-7540702649、#250 https://github.com/retroeater/mj/issues/250#issuecomment-7540702909、#248 https://github.com/retroeater/mj/issues/248#issuecomment-7540703179、#247 https://github.com/retroeater/mj/issues/247#issuecomment-7540703496、#251 https://github.com/retroeater/mj/issues/251#issuecomment-7540703720、#274 https://github.com/retroeater/mj/issues/274#issuecomment-7540704039、#241 https://github.com/retroeater/mj/issues/241#issuecomment-7540704402、#253 https://github.com/retroeater/mj/issues/253#issuecomment-7540704760、#283 https://github.com/retroeater/mj/issues/283#issuecomment-7540705005、#270 https://github.com/retroeater/mj/issues/270#issuecomment-7540705184、#641 https://github.com/retroeater/mj/issues/641#issuecomment-7540705380、#236 https://github.com/retroeater/mj/issues/236#issuecomment-7540705702、#276 https://github.com/retroeater/mj/issues/276#issuecomment-7540706016、#646 https://github.com/retroeater/mj/issues/646#issuecomment-7540706228、#654 https://github.com/retroeater/mj/issues/654#issuecomment-7540706420、#588 https://github.com/retroeater/mj/issues/588#issuecomment-7540706630、#284 https://github.com/retroeater/mj/issues/284#issuecomment-7540706826、#430 https://github.com/retroeater/mj/issues/430#issuecomment-7540707122
- 手順2の調べは4つに分けてサブエージェントで並行に読ませ（読むだけ。#527・#252・#250・#253・#588・#284／#248・#247・#251・#274・#241・#270・#283／#641・#236・#276・#646／#654・#430 と docs/review-followup-instructions.md）、結果をこのセッションで確かめてから表にする

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e646aa3e）: https://github.com/retroeater/mj-logs/tree/main/guide/e646aa3e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e646aa3e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e646aa3e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e646aa3e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e646aa3e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e646aa3e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e646aa3e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a01e48e5.md

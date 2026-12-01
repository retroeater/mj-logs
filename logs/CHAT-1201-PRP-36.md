# CHAT-1201-PRP-36

- 着手日時: 2026-12-01
- 対象issue: #641・#654
- ブランチ: work/1201-prp-ask
- 着手時HEAD: e65c3365d

## 指示

【Claude作成】Claude Code 向け指示：PRP-35 の続き。AI 検索の変更（work/1201-prp-ask）を cloudflare へマージし、本番の AI 検索を残りの枠に合わせて10問か8問で確かめる（外れたら戻して止まる） Chat-Ref: CHAT-1201-PRP-36 マージ: 承認済み（チャットで。2026-12-01 に平野さんが、CHAT-1201-PRP-35 の「止まる条件」でマージしてよいと単独の問いで答え、枠が足りずに止まった後、同じ日に「本番の残りの枠が10問以上なら10問、8〜9問なら優先の8問で確かめ、8問に足りなければマージしない」形で進めてよいと単独の問いで答えた。マージの後の確かめで外れたら、戻す指示を待たずに revert して止まる） 貼る時機: いつでも（新しいセッションを推奨〈接続元が変わり、枠が残っていることが多いため〉。毎朝の作り直し〈日本時間の朝6時〜8時ごろ〉と重なる時間は避ける。同じ日に AI 検索へ質問する別の指示と重ねない） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1201-prp-ask を続けて使う（PRP-35 が作った AI 検索の変更をマージする指示のため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込む（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページ・データだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-35 のログの `## 報告` を読み、状態が判断待ち（枠が足りずマージの前で止まった）で、変更が origin/work/1201-prp-ask にあることを確かめる（無ければ何もせず止まる）。PRP-35 のログの状態の末尾に `/ 続き: CHAT-1201-PRP-36` を足して push する。

目的
CHAT-1201-PRP-35 は、AI 検索の変更（PRP-29 の当て直し・ローマ字の同名の直し・例文「例：これまでの成績は？」）を作業ブランチに入れ、枠のほかの止まる条件をすべて通ったが、本番の AI 検索の残りの枠が8問で10問に足りず、マージの前で止まった。同じ中身を、残りの枠に合わせた問いの数でマージして確かめる。
決定（2026-12-01、平野さん）

* 今日のうちに続きを進める。送る前に本番の残りの枠を見て、10問以上なら PRP-35 の10問を全部、8〜9問なら優先の8問（下の表）だけを聞き、8問に足りなければマージせずに止まる
* 外す2問は、8番（「Shiratori Sho」。7番と同じ選手の順番違いで、両方の順は検査で確かめてある）と6番（`/houou/` の「現鳳凰位は？」。4番で同じ事実を聞き、`/houou/` からの質問は5番が残る）
* マージの条件は、問いの数のほかは PRP-35 と同じ。1問でも外れたら、戻す指示を待たずに Code がマージを戻して止まる

前提（チャット側。平野さんの決定ではない）

* 10問の表（質問・ページ・期待する答えの形・外れと判定する条件）と、マージの前の止まる条件・戻し方・AIC の注意は、CHAT-1201-PRP-35 の指示文（そのログの `## 指示` 欄）が正。この指示では、そこに書かれた条件をそのまま使う。変わるのは、問いの数の決め方と、PRP-35 の後に cloudflare へ入った変更を取り込むことだけ
* 優先の8問は、PRP-35 の表の 1・2・3・4・5・7・9・10 番
* PRP-35 の「未確認の項目」の2つ目（本物の Claude が9番で、ローマ字ではなく漢字の名前を `name` に入れたときは、漢字の名前で1人に決まる）: 9番の答えがこの形で1人に決まったときは、外れと判定して戻す（外れの条件「どこか1つの欄でも1人に決めて答える」のとおり）。そのときは、Claude が `name` に入れた値を、記録（質問のログ）で確かめて `## 報告` に書く
* 本番（ryoei.pro）へのリクエストは、AI 検索の質問と枠の確かめを含めて、この指示の全体で20件まで、1分に10件以下。UA に `mj-internal` を含める（CLAUDE.md）

手順

1. `origin/cloudflare` を取り込む（解いたファイルがあれば表にする）。PRP-35 のマージの前の止まる条件を、取り込んだ後の版でもう一度機械的に確かめる（変わったファイルの表・ページの生成物の差分・テスト）。`GET /api/ask/status` で本番の残りの枠を確かめ、聞く問いの数（10問・8問・止まる）を決めて `## 経過` に書く
2. 止まる条件に当たらなければ cloudflare へマージする（CLAUDE.md「ブランチ運用」。push の出力の範囲をログに書く）。`mj-ask` と Workers Builds のビルドが success になるのを待つ（15分で終わらなければ、状態を書いて「未確認の項目」へ。AI 検索の確かめはビルドが済むまで始めない）
3. 本番の AI 検索で、決めた数の問いを聞き、質問・答えの全文・カード・判定を表にして `## 経過` に書く。1問でも外れたら、戻して止まる（外れた問いと答えを `## 報告` に書く。戻した後のビルドの成否を確かめる）。全部通ったら、#641・#654 に結果をコメントし、上の「決定」を docs/decisions/houou.md の AI 検索の節（pros.md から参照）に足す（PRP-35 が書いた分と重ねない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件
マージの前（1つでも当たればマージしない）:

* 0章の確かめで、PRP-35 の変更が作業ブランチに無い
* 取り込んだ後の版で、PRP-35 のマージの前の止まる条件（変わるファイルの範囲・ページの生成物・noindex・テスト・ほかの未マージのブランチとの重なり）のどれかに当たった
* 本番の AI 検索の残りの枠が8問に足りない（マージせずに、残りの数と戻る時刻を書いて止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

マージの後（当たれば戻して止まる）:

* `mj-ask` または Workers Builds のビルドが失敗した
* 聞いた問いのうち1問でも、PRP-35 の表の「外れと判定する条件」に当たった（途中で枠の上限に当たって聞けなかった問いは、外れとせず「未確認の項目」に書き、聞けた分が全部通っていれば戻さない。ただし 1・2・9 番のどれかを聞けなかったときは、変えた動きの中心を確かめられていないので、戻して止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（問いの表は `## 経過`、報告には聞いた数・通った数・外れの有無）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-36.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1201-prp-ask
- ログ: https://github.com/retroeater/mj/blob/work/1201-prp-ask/docs/logs/CHAT-1201-PRP-36.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-prp-ask
- 確認用URL: なし
- マージ: 未
- issue: #641・#654
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 74107e1a）: https://github.com/retroeater/mj-logs/tree/main/guide/74107e1a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3f9ebd3e.md

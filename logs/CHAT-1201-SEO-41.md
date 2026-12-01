# CHAT-1201-SEO-41

- 着手日時: 2026-12-01
- 対象issue: #304, #486
- ブランチ: work/1201-seo-bing
- 着手時HEAD: 109cb79b2

## 指示

【Claude作成】Claude Code 向け指示：Bing の「Meta descriptions too short」（185ページ）は直さないという決定を docs/decisions/seo-bing.md に記録し、#304 にコメントする Chat-Ref: CHAT-1201-SEO-41 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい〈変えるのは docs/decisions/seo-bing.md と docs/logs だけ〉 貼る時機: いつでも（CHAT-1201-SEO-26 と同時に動いてよい。そのときは別のセッションに貼る） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/1201-seo-bing〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-seo-bing の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-seo-bing を使う（CHAT-1201-SEO-26 の work/1201-seo と分けるため）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-seo-bing origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで docs/decisions/*.md・docs/logs/ の末尾の追記どうし、または両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#304 の 2026-12 の月次確認（CHAT-1201-MCK-44）で、Bing Webmaster Tools の Recommendations の「短い description」が 54 → 185 ページに増えたと分かった。直さないと決めたので、決定を記録し、#304 の今後の月次確認で同じ問いを繰り返さないようにする。
決定（2026-12-01、平野さん）

* Bing の Recommendations「Meta descriptions on many of your pages are too short」（2026-12-01 に 185 ページ）は直さず、今のままにする（チャット側が出した案 (1)。案 (2) 入口のページだけ 100〜120字に延ばす、案 (3) 全ページを 150字前後に延ばす、は採らない）
* 件数の増加（ページの公開・Bing の巡回で増える）は、#304 の月次確認で追わない

前提（チャット側。平野さんの決定ではない）

* チャット側が 2026-12-01 に確かめたこと: Bing の画面の推奨は「150-160 characters」。画面に出る先頭50件は、最強戦の 2026 年度の対局・卓、title/ の入口・期ページ、houou/・ouka/・jwrc/・wrcr/ のトップ・`players/`・`race/` などで、11 月に公開した選手のページだけではない（MCK の見立ての「`players/` が入った見込み」は一部だけ当たり）。本番の6ページの description は 52〜91字（`/saikyo/` 62、`/saikyo/2026/20261018.html` 58、`/saikyo/2026/20261018-s1-a.html` 88、`/houou/players/` 91、`/title/judan/43.html` 52、`/ouka/` 71）で、どれもページ固有の文。全185件の一覧（「Download all」）は取っていない
* 決定の理由（記録に1行で添える）: Bing の基準は英語の長さで、日本語の 50〜90字はほぼすべて「短い」に入る。今の説明文はページ固有で、延ばすと水増しになりやすく、2026-10-31 の決定（CHAT-1031-SEO-13、title/ の説明文が50字未満のものは今のまま。事実の正しさを優先）と同じ考え
* 書き場所: docs/decisions/seo-bing.md の末尾に、docs/decisions/README.md の書き方で節を足す。既存の「短い description は優先度低く、#5 の title 整備と同時に見直す程度」（同じ文書の冒頭近く）と食い違わない（今回はそれを「直さない」に確定する）。置き換えではなく、新しい節から古い行を指す形でよい
* #304 は MCK 系列の常設の issue。本文は変えず、コメントだけにする（月次確認の手順を本文で持っているなら、MCK 系列が次の回に直す）

手順

1. docs/decisions/seo-bing.md の今の内容（description・Bing の行と、CHAT-1031-SEO-13 の節）を読み、上の決定を節として足す（理由1行と、チャット側が確かめた事実の要点を添える）
2. #304 に、決定（直さない・件数の増加は追わない）と記録の場所をコメントする（本文・状態・ラベルは変えない）。#486（Bing の Recommendations の受け皿）が open なら、同じ要点を1行コメントする（閉じない）
3. ログを仕上げ、`git push origin work/1201-seo-bing:cloudflare` で入れる（push 直前の確かめは CLAUDE.md「ブランチ運用」）

止まる条件

* seo-bing.md に、短い description を延ばすと決めた記録（今回の決定と逆のもの）がある
* 作業ブランチの差分（cloudflare との）に、docs/decisions/seo-bing.md と docs/logs/ 以外のファイルがある
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-SEO-41.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは全ブランチに無し。`SEO` は最初の指示ではないため識別子の重複確認は対象外。#304・#486 はともに open。0章ゲートは実装を含まないため対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し
- 作業ブランチ: `origin/work/1201-seo-bing` はリモートに無く、ローカルにも無いため `git checkout -b work/1201-seo-bing origin/cloudflare` で作成
- 0. 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 1. docs/decisions/seo-bing.md を確認。短い description に触れる決定は 2026-09-30（CHAT-0930-BNG-04）の「短い description は優先度低く、#5 の title 整備と同時に見直す程度」と 2026-10-31（CHAT-1031-SEO-13）の「title/ の期ページ・大会ページで説明文が50字未満のものは今のまま」で、延ばすと決めた記録は無い（止まる条件に当たらない）。末尾に「2026-12-01（CHAT-1201-SEO-41）」の節を足した（決定2行・理由1行・チャット側が確かめた事実の要点1行）。BNG-04 の行は消さず、新しい節から「確定する」として指した（指示文の書き場所の指定どおり。置き換えの印は付けていない）
- 2. #304 にコメント（https://github.com/retroeater/mj/issues/304#issuecomment-7297713298 ）。本文・状態・ラベルは変えていない。#486 は open だったので同じ要点を1行コメント（https://github.com/retroeater/mj/issues/486#issuecomment-7297713581 ）。閉じていない
- 差分の範囲: `git diff --stat origin/cloudflare` は docs/decisions/seo-bing.md と docs/logs/CHAT-1201-SEO-41.md の2件のみ

## 報告

- 状態: 完了
- ブランチ: work/1201-seo-bing
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-SEO-41.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-seo-bing
- 確認用URL: なし
- マージ: 済（work/1201-seo-bing を fast-forward で cloudflare へ push。SHA はこのログを含むコミット）
- issue: #304, #486
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 77c0504c）: https://github.com/retroeater/mj-logs/tree/main/guide/77c0504c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/77c0504c.md

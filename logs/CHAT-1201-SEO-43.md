# CHAT-1201-SEO-43

- 着手日時: 2026-12-01
- 対象issue: #458, #298
- ブランチ: work/1201-seo-dec
- 着手時HEAD: 964d708c6

## 指示

【Claude作成】Claude Code 向け指示：月次の URL 検査の今後（案B は 1/1 を待つ・run-monthly へ 1,900件で組み込む）の決定を記録し、#458・#298 にコメントする Chat-Ref: CHAT-1201-SEO-43 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい〈変えるのは docs/decisions/seo-bing.md と docs/logs だけ〉 貼る時機: いつでも（CHAT-1201-SEO-42 と同じセッションでよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/1201-seo-dec〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-seo-dec の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-seo-dec を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-seo-dec origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで docs/decisions/*.md・docs/logs/ の末尾の追記どうし、または両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1201-SEO-42 の「判断が必要なこと」(i)(ii) に平野さんが答えたので、決定を記録し、関係する issue に伝える。
決定（2026-12-01、平野さん）

* (i) 案B のうち #690 で足りない部分（title の期ページから前後の期・決勝メンバーへのリンク）は今は進めない。2027-01-01 の月次の URL 検査の結果（#690 の内部リンクの効き目を初めて見る回）を見てから決める
* (ii) 月次の URL 検査を run-monthly.yml に組み込む。1回の上限は今のまま 1,900件（1,000件に下げる案、組み込まずに毎月手動で起動する案は採らない）。組み込みの作業は WFL（WKP）系列に伝言で頼んだ（2026-12-01。run-monthly.yml は WFL 系列の持ち物）

前提（チャット側。平野さんの決定ではない）

* 材料は SEO-42 のログの `## 報告`（12/1 の比べ: 前回の行がある 1,661件で 未→登録済み 242件、案A の効き目は saikyo と同じ割合で切り分けられない、live の旧 766件はクロール前。所要 198.3分・月約200分・上限 1,000件なら約104分）
* 書き場所: docs/decisions/seo-bing.md の SEO-42 の節（「2026-12-01（CHAT-1201-SEO-42）」）の後ろに、docs/decisions/README.md の書き方で節を足す。理由を1行ずつ添える（(i) 変えるものを1つずつにして 1/1 の比べで効き目を分けるため。(ii) 分数は手動でも同じで、組み込めば毎月の手間がなくなるため。未登録の残り 739件を回しきるには 1,900件が要る）
* #298（Actions の使用量）は BIL 系列が 2026-12-02 に 11月の確定値を見て閉じる予定。月約200分の増加を、判断の材料としてコメントしておく（閉じる・閉じないには触れない）
* この指示では run-monthly.yml・fetch-gsc.yml を変えない（WFL 系列の作業）

手順

1. seo-bing.md に上の決定を節として足す
2. #458 に、決定（(i)(ii)）と記録の場所をコメントする。#298 に、月次の URL 検査を run-monthly に組み込むこと（2027-01 から、1,900件・1回 約198分、private のため Actions の分数に計上）をコメントする（どちらも本文・状態・ラベルは変えない）
3. CHAT-1201-SEO-42 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1201-SEO-43` を足す。ログを仕上げ、`git push origin work/1201-seo-dec:cloudflare` で入れる（push 直前の確かめは CLAUDE.md「ブランチ運用」）

止まる条件

* seo-bing.md に、上の決定と食い違う記録（12/1 以降に、案B を進める・URL 検査を組み込まない、と決めたもの）がある
* 作業ブランチの差分（cloudflare との）に、docs/decisions/seo-bing.md と docs/logs/ 以外のファイルがある
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-SEO-43.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは全ブランチに無し。`SEO` は最初の指示ではないため識別子の重複確認は対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し
- 作業ブランチ: `work/1201-seo-dec` はローカル・リモートとも無く、`git checkout -b work/1201-seo-dec origin/cloudflare` で作成
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- 1. seo-bing.md を確認。案B を進める・URL 検査を組み込まないと決めた 12/1 以降の記録は無い（関係するのは 11/13 の SEO-24・25 の「案B は比べの結果を見てから」「組み込みは WFL 系列へ伝言」で、今回の決定と食い違わない）。SEO-42 の節の後ろに「2026-12-01（CHAT-1201-SEO-43）」の節を足した（決定2行、それぞれ理由付き）
- 2. #458 にコメント（https://github.com/retroeater/mj/issues/458#issuecomment-7304814511 ）。#298 は open で、組み込みと月 約200分の見込みをコメント（https://github.com/retroeater/mj/issues/298#issuecomment-7304814812 ）。どちらも本文・状態・ラベルは変えていない
- 3. CHAT-1201-SEO-42 のログの状態の末尾に「/ 続き: CHAT-1201-SEO-43」を足した

## 報告

- 状態: 完了
- ブランチ: work/1201-seo-dec
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-SEO-43.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-seo-dec
- 確認用URL: なし
- マージ: 済（work/1201-seo-dec を fast-forward で cloudflare へ push。SHA はこのログを含むコミット）
- issue: #458（コメント）, #298（コメント）
- 判断が必要なこと: なし
- 未確認の項目: 2027-01-01 の月次の URL 検査の結果で案B の残りを決める（チャット側の予定に写す）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a96c35ea）: https://github.com/retroeater/mj-logs/tree/main/guide/a96c35ea

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a96c35ea/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md

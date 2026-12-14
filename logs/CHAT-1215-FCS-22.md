# CHAT-1215-FCS-22

- 着手日時: 2026-12-15（JST）
- 対象issue: #758・#376
- ブランチ: work/1212-fcs-pub（CHAT-1212-FCS-15 の続き）

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測（houou/forecast/）を正式公開する（work/1212-fcs-pub のマージと公開後の確かめ、#758） Chat-Ref: CHAT-1215-FCS-22 マージ: 承認済み（チャットで。この指示文を貼ることが承認。2026-12-15、平野さん「本日12/15正式公開します」） 貼る時機: いつでも（なるべく早く。告知の投稿は 2026-12-15 18:00 の予定で、告知動画は公開後の本番から撮る） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1212-fcs-pub を続けて使う（正式公開の変更が残っているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
昇降級予測 houou/forecast/ を正式公開する。work/1212-fcs-pub に残している公開の変更（CHAT-1212-FCS-15 の報告の「work/1212-fcs-pub に残した変更」）を、cloudflare を取り込んで作り直したうえでマージし、docs/new-page-checklist.md 段2「公開後の確かめ」のうち Code が確かめられる項目を行う。
決定（2026-12-15、平野さん）

* 昇降級予測を 2026-12-15 に正式公開する（12-31 の期限の前倒し）。X の告知は 2026-12-15 18:00 に投稿する予定
* 公開の中身は 2026-12-12 の決定のまま（noindex を外す・houou/ のトップの4枚目のカード「昇降級予測」・サイトマップ・`llms.txt`・canonical は自分自身・トップの説明文と description に「昇降級予測」・navbar は変えない。docs/decisions/houou.md の CHAT-1212-FCS-15 の節）。2026-12-12 に平野さんが iPhone の実機でプレビューを確かめた

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: FCS-15 の報告の判断待ち「`docs/notes/cloudflare.md`『付けているページ』の列挙に houou/forecast/ を足すか」は、公開のマージと一緒に足す（事実の記録のため）。「#113 で canonical は既定で出さない」の古い記述の整理（`static-generation.md`・`title-pages.md`・`video-wayhome.md` など）はこの指示では行わない（別の指示にする）
* work/1212-fcs-pub は 2026-12-12 から後、cloudflare に CHAT-1213-FCS-17〜21（第1〜3節の取り込み・後の節にいない選手を外す直し）などが入っている。取り込んだ後に昇降級予測と houou/ のページを作業ブランチで作り直し、第43期後期の第1〜4節が選べること・E3 2組の第1節が 50名のままであることを確かめる
* 公開前の Search Console の数字は残さない（CHAT-1212-FCS-14 の前提のとおり）
* X と LINE のカードの確かめ・Search Console の再送信と URL 検査・iPhone の実機は平野さんの作業（報告の「判断が必要なこと」に手順とリンクを書く）。1週間後の登録の確かめの予定はチャット側が作る

手順

1. #758 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`regenerate-page.yml` を作業ブランチの ref・入力 `check`・`target_page: houou_pages` で手動実行し、生成が止まらないことを確かめる
2. origin/cloudflare を merge で取り込み、生成物の衝突は再生成で解く。`docs/notes/cloudflare.md`「付けているページ」に houou/forecast/ を足す。テストと公開対象の検査（check）を回し、プレビューで、昇降級予測（第43期後期 C2 第1節・E3 2組 第1節）・houou/ のトップ（カード4枚・説明文）・canonical と noindex が無いことを確かめる。止まる条件に当たらなければ cloudflare にマージする
3. 段2「公開後の確かめ」のうち Code ができるもの（Workers Builds の check-run、本番の HTML で 200・noindex が無い〈`x-robots-tag` も〉・canonical、本番のサイトマップと `llms.txt` に URL、houou/ のトップのカード4枚）を行い、docs/decisions/houou.md にこの指示の決定の節を足して（ログと一緒に push）、#758・#376 に公開した日とマージの SHA をコメントする（#758・#376 は閉じない）

止まる条件

* #758 が Open でない、または他のセッションの着手中のコメントがある
* 手順1 の `regenerate-page.yml` の check が失敗した
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。生成物の衝突は再生成で解く。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 再生成の差分に、公開の変更（FCS-15 の報告の一覧）と cloudflare の取り込みで説明できない行が出た（想定外の行は全部ログに書く）。昇降級予測と houou/ のトップのほかのページの見た目が変わった
* テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
* マージの後に本番で、昇降級予測が 200 でない・noindex が残っている（直ちに報告し、cloudflare を戻す変更はしない）
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA、本番で確かめたこと、平野さんの作業〈X・LINE のカード、Search Console、iPhone〉の手順とリンクを書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-22.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 62b9d220）: https://github.com/retroeater/mj-logs/tree/main/guide/62b9d220

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/62b9d220.md

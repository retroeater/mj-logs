# CHAT-1216-RSC-74

- 着手日時: 2026-12-16
- 対象issue: #628（名前かなの候補）
- ブランチ: work/1216-rsc-74-log（ログと決定。origin/cloudflare から作った）、work/1216-rsc-74（調べのコード。マージしない）
- 着手時HEAD: 5d17391ec5

## 指示

【Claude作成】Claude Code 向け指示：名前かなの未照合の候補を Opus 5.5 で調べ直し、在籍の連盟プロ全員の「別名（改名・旧姓・旧芸名）の候補」と「他団体のタイトルの獲得歴」を Web 検索で集める（一度きり、候補は R_候補 の「候補」タブ、コードはマージしない） Chat-Ref: CHAT-1216-RSC-74 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。調べのコードはマージしない〉 貼る時機: いつでも（2026-12-17 9:00 JST までに終える。11月分のクレジットがそこで失効する）。CHAT-1216-RSC-72・73 と並べて貼ってよい（ブランチを分けている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1216-rsc-74 と work/1216-rsc-74-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。調べのコードは新しい work/1216-rsc-74 を、ログと決定は新しい work/1216-rsc-74-log を、どちらも origin/cloudflare から作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: work/1216-rsc-74-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1216-rsc-74 はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
(1) 名前かな（種別 A、#628）の候補タブで「未照合」のまま残る行を、強いモデルで調べ直す。(2) 「別名」タブに無い改名・旧姓・旧芸名を見つけ、名寄せの漏れを減らす。(3) 在籍の連盟プロが連盟の外の団体・大会で獲ったタイトルを、出典付きで集める（データの広がり）。11月分の API クレジット（2026-12-17 9:00 JST に失効）の使い道。
決定（2026-12-16、平野さん）

* 11月分の残りの使い道として、既存の延長 8（名前かなの未照合の調べ直し）・9（別名の候補）と、新しいもの 9（他団体のタイトルの獲得歴）を行う（全体の決定は CHAT-1216-RSC-72 に書いた。docs/decisions/pros.md の「## 2026-12-16（CHAT-1216-RSC-72〜74、11月分の残りの使い道）」の節に、先にマージした方が書く）

前提（チャット側。平野さんの決定ではない）

* (1) 名前かな: 候補タブの種別 A の行で確度が「未照合」の対象（採用・却下・保留の済んだ行は除く）を、モデル claude-opus-5-5・`max_uses` 4 で調べ直し、新しい行として候補タブに書く（古い行は消さない）。`--skip-found` が未照合の対象を飛ばす今の仕様（CHAT-1113-RSC-17）は変えず、この一度きりの種別の中で対象を選ぶ。上限 $6
* (2)(3) は、在籍の連盟プロ（「プロ」シートの「表示」が Y）全員に、1人1回の問い合わせでまとめて聞く（費用を半分にするため）。モデル claude-haiku-5-5・`max_uses` 2・ryoei.pro を `blocked_domains`（映画の種別 N・番組の種別 R と同じ）。上限 $28。1回の run は 70〜90人（待機の上限15分に収まる人数。RSC-67 と同じ）
   * (2) 別名: 今の登録名と違う名前で麻雀プロとして活動した記録（改名・旧姓・旧芸名・表記の違い）を返させる。「別名」タブに既にある名前は捨てる。候補は候補タブに書く（旧姓は私的な事柄を含みうるので、ログには件数だけを書き、名前を書かない）
   * (3) 他団体のタイトル: 連盟の外の団体・大会（他のプロ団体・Mリーグ・麻雀最強戦〈連盟のシートにある分は捨てる〉・オンラインの公式大会など）で優勝・タイトル獲得した記録を、大会名・期または年・出典で返させる。結果はこのログの表にする（公開の記録なので名前を書いてよい。当たらなかった人の名前は書かない〈RSC-53 の決まり〉）
* シートは読むだけ。書くのは候補タブだけ
* ワークスペース ryoei-pro-oneoff の上限は $200。組織の今月の残りは約 $73（2026-12-15 22:46 の画面。チャット側の見積もり（要確認））。RSC-72（上限 $20）・RSC-73（上限 $8）と合わせて組織の上限を超えないよう、この指示の上限は合計 $34 にした

手順

1. 種別（(1) と (2)(3) で2つ、記号は使われていない次の英大文字）を足し、テストを通し、新しい文脈のサブエージェントにレビューさせる（収束は docs/notes/self-review.md のとおり）。(1) の対象の数と、(2)(3) の対象の人数を dry-run で数えてログに書く。(1) を3件、(2)(3) を10人で試し、答えの形と1件あたりの実額をログに書く。(2)(3) が1人あたり $0.05 を超えたら止まる
2. (1) の残りを回す。続けて (2)(3) を `range` で分けて全員回す。回ごとの run の番号・件数・実額・所要時間、合計の実額をログに書く
3. このログの `## 経過` に次を書く:
   * (1): 確度ごとの件数（照合済み・未照合・見つからない）
   * (2): 別名の候補を書いた人数と行数（名前は書かない）
   * (3): 表 `#｜名前｜団体・大会｜タイトル｜期・年｜出典URL｜同名の可能性`（当たった人だけ、名前の50音順）と件数
4. work/1216-rsc-74-log でこのログを入れ、上の「決定」を docs/decisions/pros.md の「## 2026-12-16（CHAT-1216-RSC-72〜74、11月分の残りの使い道）」の節に書き（無ければ末尾に作る）、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。docs/notes/research-candidates.md の「種別」の表に、2つの種別の行（一度きり・コードは work/1216-rsc-74 に残してマージしていない）を足す

止まる条件

* 手順1の試しで止まるとき
* (1) の実額が $6、(2)(3) の実額が $28 に届いた（そこまでの結果を書いて止まる。手順4は進めてよい）
* Anthropic API の例外（利用の上限・クレジット不足など）が出た（それまでの結果を書いて止まる。手順4は進めてよい）
* 候補タブの外（「別名」タブ・「プロ」シート・ほかのブック）に書く処理が動いた
* ログに旧姓・別名を名前と結びつけて書きそうになった（書かずに止まる）
* 未マージの work/ ブランチが `scripts/research_candidates.py`・`scripts/lib/candidates_book.py` の同じ関数を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。RSC-72・73 の work/1216-rsc-72・work/1216-rsc-73 が同じ関数を変えているときは、別の関数・別のファイルに分けて進め、止まらずにログに書く）
* work/1216-rsc-74-log の差分が、このログ・docs/decisions/pros.md・docs/notes/research-candidates.md の外に出る
* docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1216-rsc-74-log だけ。work/1216-rsc-74 はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-RSC-74.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2a7fce65）: https://github.com/retroeater/mj-logs/tree/main/guide/2a7fce65

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a7fce65/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a7fce65/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a7fce65/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a7fce65/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a7fce65/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a7fce65/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0f44813d.md

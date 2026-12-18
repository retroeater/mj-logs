# CHAT-1219-RSC-79

- 着手日時: 2026-12-19
- 対象issue: #767（文字の点検の2回目）
- ブランチ: work/1219-rsc-79-log（ログと決定）、work/1219-rsc-79（調べのコード。マージしない）
- 着手時HEAD: e341c477d0

## 指示

【Claude作成】Claude Code 向け指示：#767 の残りの「判断が要る」26件への平野さんの答えを記録し、No.41・No.8〜10 の2点を API の web 検索で確かめて候補タブに書く（調べのコードはマージしない）
Chat-Ref: CHAT-1219-RSC-79
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。調べのコードはマージしない〉
貼る時機: CHAT-1218-RSC-78 の完了または判断待ちの後（候補タブへの書き込みを重ねないため）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-rsc-79 と work/1219-rsc-79-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。調べのコードは新しい work/1219-rsc-79 を、ログと決定は新しい work/1219-rsc-79-log を、どちらも origin/cloudflare から作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: work/1219-rsc-79-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1219-rsc-79 はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#767（文字の点検の2回目）の仕分け（CHAT-1216-RSC-73）で「判断が要る」とした80件のうち、「まとめ: 他の対局の日付」の54件（CHAT-1218-LVP-142 で直さないと決めた）を除く26件に、平野さんがすべて答えた。答えを記録し、調べものが要る2点を候補にする。
決定（2026-12-19、平野さん）

* 誤った指摘・直さない（今のまま）:
   * No.113: 第2期小島武夫杯帝王戦 ベスト16 C卓の「千葉」で正しい
   * No.139: 第48期王位戦 準決勝は、この年は前期王位（石井良樹）が全回戦に出る決まりだった
   * No.108・165: 西嶋千春と西嶋ゆかりは別の人
   * No.112: HIRO柴田と柴田吉和は別の人
   * No.110: 放送対局の大会名の形「2024女流プロ麻雀日本シリーズ」（年が先）は今のまま
   * No.115: 「極限の攻戦」で正しい
   * No.96・103: 吉野敦志・中村毅の鳳凰戦の所属は今のまま
   * No.163: 「プロ」行325 の段位「五段」で正しい
* 平野さんがシートを直す（Code は直さない）:
   * No.4: 動画 ibBFMs4nTS4 の5回戦の対局者を平野さんが動画で確かめ、「放送対局」【3】行4017 に入れる
   * No.11: 「成績」ブック「良栄」タブ 2018-09-29・30 の4行に「麻雀」を付け、「麻雀最強戦2018…」にそろえる
   * No.18・19: 「2027年度」を「2026年度」に直す（「その他」ブック「記事」行3 のタイトル、「動画」ブック「プロテスト」行2 のタイトル〈補正分〉）
* 調べもので確かめる（この指示の手順2）:
   * No.41: 動画 DyRW6XgedyA（決勝）の対局者に「阿久津翔太」が入っているのが正しいか
   * No.8〜10: 第3回リーチ麻雀世界選手権の選手の公式の表記（バレンタイン／バレンティン）
* ほかのチャットへ渡す（チャット側が伝言済み。この指示では扱わない）:
   * No.98〜100・102・159・160・162（pro/ の放送対局の日付）: PRP が原因を確かめ、live/ と同じ（メンバー限定ライブの配信日）なら直さない
   * No.88（第1期達人戦 決勝の2本目の日付）: LVP が確かめる

前提（チャット側。平野さんの決定ではない）

* 26件の番号と区分は、#767 の CHAT-1216-RSC-73 の仕分けのコメントの表の「判断が要る」から「まとめ: 他の対局の日付」を除いたもの（チャット側の数え: 26件、要確認）
* 調べは cloudflare にある research_candidates.py の一度きりの種別の作りにならう。種別の文字は候補タブの今の種別と重ならないものを Code が選ぶ。モデルは claude-sonnet-5-5、web 検索と取得 4回まで、上限 `--max-cost` $3（ryoei-pro-oneoff の今月の残りは約 $10、要確認）
* No.41 は「放送対局」【2】行1165・【3】行3494 の題名・大会名・日付を読んで問いに入れる。No.8〜10 は【2】行8453・8448 と【3】行3101・3102 の題名を読んで問いに入れる
* 答え（対局者の名前・選手の表記）は公開の記録なので、ログに書いてよい
* シートは読むだけ。書くのは候補タブだけ

手順

1. #767 の仕分けのコメントで、「判断が要る」から「まとめ: 他の対局の日付」を除いた番号が上の決定の26件と一致するかを確かめる。一致しなければ、違う番号をログに書いて止まる
2. work/1219-rsc-79 で No.41・No.8〜10 の2つの問いを調べ、候補タブに未照合の行として書く（備考に「#767 No.41」「#767 No.8〜10」）。run の番号・実額・答えの要旨と出典 URL をログに書く
3. work/1219-rsc-79-log でこのログを入れ、上の「決定」を docs/decisions/site-review.md の文字の点検の2回目（#767）の節に足して、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。#767 に、26件の答えと手順2の結果をコメントする（本文・状態・ラベルは変えない）

止まる条件

* 手順1の番号が決定の26件と合わない
* 合計の実額が $3 に届く見込みになった（そこまでの結果を書いて止まる。手順3は進めてよい）
* Anthropic API の例外（利用の上限・クレジット不足など）が出た（それまでの結果を書いて止まる。手順3は進めてよい）
* 候補タブの外に書く処理が動いた
* work/1219-rsc-79-log の差分が、このログ・docs/decisions/site-review.md の外に出る
* docs/decisions の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1219-rsc-79-log だけ。work/1219-rsc-79 はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-RSC-79.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 147635f4）: https://github.com/retroeater/mj-logs/tree/main/guide/147635f4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/147635f4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/147635f4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/147635f4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/147635f4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/147635f4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/147635f4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/147635f4.md

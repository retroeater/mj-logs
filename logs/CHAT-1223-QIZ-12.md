# CHAT-1223-QIZ-12

- 着手日時: 2026-12-24
- 対象issue: #279
- ブランチ: work/1223-qiz
- 着手時HEAD: 860be6aeb9

## 指示

【Claude作成】Claude Code 向け指示：今日の一問のヒントの選び方を「①で一気に絞れる」形に直す（未公開のまま）
Chat-Ref: CHAT-1223-QIZ-12
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-qiz を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-qiz の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-qiz を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
「今日の一問」/quiz/（#279、未公開）のヒントの選び方と並べ方を変える。詳しいファンが①で「いきなり分かった」と喜べるようにし、「段位: 二段」のような、ほとんど絞れないヒントを無くす。
決定（2026-12-23、平野さん）

* 低い段位はヒントにしない。最初の方のヒントは、詳しい人ならかなり絞り込めるものにする
* 決勝2〜4位・役職・著書のような、その人だけに近い「一撃」のヒントが無い選手は、①を2つの値の組み合わせにする（例「入会22期で、鳳凰戦A2リーグ」）（決定45、案a）

2026-12-20 に平野さんがチャットで述べ、まだ docs/decisions に無いもの（今回あわせて記録する）:

* 段位は六〜七段以上でないとヒントにならない。①には置かない
* 所属は、東京本部以外ならヒントになり、序盤でよい
* 鳳凰戦・女流桜花の今のリーグはヒントに入れてよい
* 期つきの獲得タイトルは大きなヒントなので⑤に向く。決勝2〜4位は詳しい人向けの一撃で、序盤に置きたい

docs/decisions/quiz.md の 2026-12-17（CHAT-1218-QIZ-05）の「強さは人数。⑤は常に誕生日、①〜④は強い順に4つを選び、弱い順に並べる」と「正解にできるのは、使えるヒントが5つ以上ある在籍者」を置き換える。30%の線・ヒント5つ・答え5回・誕生月を使わないこと（決定24）はそのまま。
前提（チャット側。平野さんの決定ではない）

* 選び方の細部（チャット側の判断）:
   * 段位は六段以上だけを使う。所属は東京本部を使わない。どの種類も、在籍者の30%を超える人が持つ値は使わない
   * ①（一撃）: 同じ値の在籍者が3人以下のもの。優先順は、タイトル戦の決勝の2〜4位（「第37期新人王戦 2位」の形。複数あれば上の順位、同じなら新しい期）→ 役職 → 著書（書名）→ 決勝に出た回数 → 最強戦の出場回数 → 鳳凰戦リーグの在籍期数
   * ①（一撃が無い人）: 入会・鳳凰戦のリーグ・女流桜花のリーグ・出身・所属・段位のうち2つの組み合わせで、両方が同じ在籍者が5人以下になるもの。最も少ない組を使い、残りで②〜④が足りなければ次に少ない組にする。表示は「入会: 22期 × 鳳凰戦: A2リーグ」の形
   * ②〜④: ①に使わなかった入会・鳳凰戦・女流桜花・出身・所属・段位から3つ（多ければ持つ人の少ない3つ）。足りなければ決勝の回数・最強戦の出場回数・鳳凰戦リーグの在籍期数、⑤がタイトルの人は誕生日で補う。持つ人の多い順（だんだん絞れる順）に並べる
   * ⑤: 獲得タイトル（期つき、複数あれば新しいもの）。無ければ誕生日
   * 5つを全部開いても1人に絞れない人と、5つそろわない人は正解にしない
* データの出所: 決勝の順位は title/search.json の `p`（名前ごとの [対局番号, 順位]）と `m` にある。回数・期数は pro/json/compare.json の `finals`・`saikyo_times`・`houou_seasons`。新しいデータの入力・シートの読み取りは要らない
* この決まりをチャット側が試したところ（2026-12-23 の cloudflare のデータ）、正解にできるのは在籍 1,097人のうち 417人で、①が一撃の人は 281人、組み合わせの人は 136人だった
* 再生成の日より前の日の出題・ヒントは変えない（平野さんの端末の結果とそろえるため）。再生成の当日の分は、この1回だけ新しい決まりで作り直す（未公開で、当日まで古いヒントが残るのを避けるため）。そのための例外の処理はコードに残さない
* `LAUNCH_DAY` は None のまま（公開は平野さんの明示の指示まで待つ。2026-12-20 の決定39）
* 日ごとのページ・トップのカードにはヒント①が出る。①が今までより長くなる（書名で30字を超えるものがある）

手順

1. `scripts/generate_quiz_pages.py` のヒントの選び方・並べ方と、正解にできる人の決まりを上のとおりに変え、テスト（`scripts/tests/test_quiz_pages.py`）を今の決まりに合わせる。少なくとも、五段以下の段位と東京本部がどのヒントにも出ないこと、①が3人以下の一撃か5人以下の組み合わせであること、5つで1人に絞れることを、実データの全員で確かめる検査を入れる。title/search.json を読むようになるので、title の再生成で quiz も作り直す対象に入るかを確かめ、入らなければ理由と影響をログに書く
2. quiz/ を再生成する。日ごとのページ・OGP 画像・トップのカードで、いちばん長い①（書名・組み合わせ）が、幅 360px で切れない・はみ出さないことを確かめる。崩れれば直す（公開後のトップの枠の高さが①の行数で変わらないことも、公開の状態を手元で作って確かめる。cloudflare には未公開のまま入れる）
3. docs/decisions/quiz.md に決定を足し、置き換えた行に「置き換え」の注記を付ける。スクリプトの冒頭の説明とヒントの決まりを書いた文書の記述を今の決まりに直す。マージ後、本番の /quiz/ と当日の日ごとのページで新しいヒントが出ることを確かめる（15分で本番が古いままなら「未確認の項目」に回して完了にする）

報告には、正解にできる人数、①の種類ごとの人数、⑤の種類ごとの人数を書く（選手の名前と結びつけた値の一覧は書かない）。
止まる条件

* 正解にできる人数が 380〜450人の外になる（数え方の違いを調べ、理由をログに書いて止まる）
* 必要なデータが前提の場所に無い
* quiz/・scripts/generate_quiz_pages.py・そのテスト・assets/quiz.*・トップの今日の一問のカードの部分・docs のほかを変える必要が出た（手順1で再生成の対象の一覧に行を足すのはよい）。トップの公開中の見た目が変わる場合も止まる
* `LAUNCH_DAY` が None でない、または noindex が外れる
* 再生成の日より前の日の出題・ヒントが変わる
* 同じ論点の open issue（#279・#772 を除く）や、他セッションの着手中コメントがある
* 未マージの work/ ブランチが scripts/generate_quiz_pages.py の同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-QIZ-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0: `## 指示` の末尾の行が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref: `git log --all --grep="CHAT-1223-QIZ-12"` は0件。QIZ はこのセッションの最初の指示でないので `XXX` の重複は見ない
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: `origin/work/1223-qiz` はあり、`origin/cloudflare` にマージ済み。ローカルの work/1223-qiz（e820dc3056）は `origin/cloudflare` の祖先 → `git merge --ff-only origin/cloudflare`（着手時 860be6aeb9）
- issue: #279・#772 とも open。最後の着手中のコメントは CHAT-1223-QIZ-11（このセッション、完了のコメントあり）。ほかのセッションの着手中は無い
- 同じ論点の open issue: `search/issues` で「ヒント クイズ」「今日の一問」を引いた。#279・#772 のほかに無い
- 「マージ: 条件つき承認」: docs/notes/branch-operations.md「条件つき承認の条件と止めるもの」で見る。変えるのは未公開の quiz/ の生成と docs の記録で、「止めるもの」（公開・公開済みのページの見た目・費用・データの削除・ガイド文の規則・権限）に当たる見込みは無い。マージの前に改めて見る
- 続きの指示ではない（新しい論点）。「決定」の欄の行はどれも平野さんの判断と読める
- 前提のデータの場所: `title/search.json` に `m`（367件の [題, URL, 年, タイトルの番号]）と `p`（583人の [名前, 写真, [[m の番号, 順位], …], …]）、`pro/json/compare.json` の `players` に `finals`（298人）・`saikyo_times`（158人）・`houou_seasons`（689人）がある。`LAUNCH_DAY = None`
- 未マージの work/ ブランチの重なり（`git branch -r --no-merged origin/cloudflare` と `git diff --name-only origin/cloudflare...<branch>`）:
  - `scripts/generate_quiz_pages.py`・`scripts/tests/test_quiz_pages.py`・`assets/quiz.*`・`quiz/`: 変えているブランチ無し
  - `work/1223-abt`: `docs/decisions/quiz.md` の 2026-12-19 の節の /about/ の行、`docs/notes/static-generation.md` の「ページの一覧」の2行（冒頭の列挙・about の行）、`scripts/regenerate.py` の about_page の行 → どれもこの指示で直す行と別（ログに書くだけ）
  - `work/1221-top`・`work/1223-uix-entry`: トップ（`assets/top.*`・`scripts/generate_top_page.py`）。この指示でトップを変えることになったら改めて見る

### 再生成の対象（手順1の確かめ）
- quiz は `scripts/regenerate.py` の `SHARED_GENERATORS`（生成スクリプトを借りるページ）に無く、`pages_for_changes()` は生成スクリプトの変化でだけ選ぶ。title を作り直す呼び出し（update-live-channel.yml の `target_page: live_pages title_pages pro_pages ryoei_pages top_page ask_data_schedule`）では quiz は作り直さない
- quiz は今も pro/ の生成物（シートの変化で変わる）を同じ形で読んでおり、`all`（update-sns-book.yml・fetch-youtube.yml。`quiz/json/days.json` の履歴では 12-21〜12-23 に毎日5回ほど）の最後（`RUN_LAST`）で title/・pro/ の後に作り直される
- 影響: title の決勝の順位が変わっても、次の `all` までの間は先の日の出題・ヒントが古いまま。今日までの日は前の値を残す決まりなので、どのみち変わらない。行は足さない（足すなら `SHARED_GENERATORS` でなく、読む生成物の依存の仕組みが要る）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2fbb84a1）: https://github.com/retroeater/mj-logs/tree/main/guide/2fbb84a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/860be6ae.md

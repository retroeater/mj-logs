# CHAT-1213-SUG-06

- 着手日時: 2026-12-13
- 対象issue: #752・#734
- ブランチ: work/1213-sug
- 着手時HEAD: 60a04723db

## 指示

【Claude作成】Claude Code 向け指示：段3。live/ の検索と title/ の最近見た選手を共通の部品 assets/suggest.js に移し、title/ の入口の検索に大会名の行を足す（プレビューで止まる。#752）
Chat-Ref: CHAT-1213-SUG-06
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-sug を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない。CHAT-1213-SUG-05 の成果物は cloudflare へマージ済み〈1ca5bad37d〉）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
候補の部品を1つにまとめる（#752）段3。live/ の検索の候補（live.js の `bindSuggest()`）と title/ の最近見た選手（title.js）を共通の部品 `assets/suggest.js` に移す。あわせて、title/ の入口の検索で大会名に当たったときの行を、live/ のタイトル戦の候補の行と同じ形・同じ関数で描く（TSF からの依頼）。

### 決定（平野さん）
- 部品の形・Esc・Tab・1件の Enter・閉じ方・名前・照合・写さない検査・「戻る」の分け方は、docs/decisions に CHAT-1212-SUG-02 で記録した節（SUG-01 の判断1〜12 への答え、2026-12-12）のとおり。この段に当たるもの:
  - 判断2・4: live/・title/ も、1回目の Esc は候補だけ閉じ、閉じているときの Esc は今のページの動き（title/ は欄を空にする）。Tab は候補を閉じて次へ
  - 判断3: 1件のときの Enter は、title/ の最近見た選手は選ぶ。live/ は選ばない（Enter は全文検索。live.md「2026-12-06（CHAT-1206-LVP-84、#705）」）
  - 判断9: title/ は TSF のマージの後（TSF は cloudflare へマージ済み）
  - 判断12: title/ の「戻る」で欄が空になる件は SRV が直した（CHAT-1213-SRV-45 でマージ済み）。部品に移しても、その直しと同じ結果になること
- title/ の大会の行（docs/decisions/title.md「2026-12-13（CHAT-1213-TSF-08、#734）」「2026-12-13（CHAT-1213-TSF-09、#734・#752）」）:
  - タイトル戦名に当たったときの表示は、live/ の行と同じ形（左に「タイトル戦」、中に大会名、右に「N期」）。押すとその大会のページ（歴代優勝者）へ移る
  - live/ の行の部品を title.js に写さず、同じ CSS のクラスと関数を使う
  - この行は #752 の段3の中で一緒に作る
- SUG-06 のマージは判断待ちで止まる。プレビューを平野さんが iPhone で見てからマージの指示を別に出す（2026-12-13 14:31）

### 前提（チャット側。平野さんの決定ではない）
- 段1・段2は cloudflare にマージ済み（CHAT-1213-SUG-03 の ff1326a4dd、CHAT-1213-SUG-05 の 1ca5bad37d）。部品の作り・使い方・テスト・写さない検査の許可リストは、今の cloudflare の `assets/suggest.js`・`scripts/tests/js/suggest.test.js`・docs/notes の記述を正とする
- 各ページの今の動きと行番号は CHAT-1212-SUG-01 の `## 経過` の表A・表B の1（live/）と6（title/）を元にする。その後に LVP（CHAT-1211-LVP-108〜CHAT-1213-LVP-131）・TSF（CHAT-1211-TSF-01〜CHAT-1213-TSF-10）・SRV（CHAT-1213-SRV-45）が live.js・title.js を変えているので、実物で確かめてから使う
- title/ の大会の行の中身は CHAT-1213-TSF-08 の `## 報告` の案①〜⑤ のとおり:
  - ① 今の `ul.mj-title-results-taikai > li > a`「<大会名>の歴代優勝者」を、live/ のタイトル戦の候補の行（`li.mj-houou-suggest-item` に `.mj-log-suggest-kind`「タイトル戦」・`.mj-houou-suggest-name`・`.mj-log-suggest-count`）と同じ形・同じ関数で描く
  - ② 右端は「N期」（title/search.json の `m` の4つ目〈大会の番号〉で数える。21大会すべてで大会ページの期の数と一致する、TSF-08 の確かめ）
  - ③ タイトル戦で絞っていればその大会の行だけ（今の動き）
  - ④ この行は候補（combobox の option）ではなく、ページを移るリンクの並び。選手の行・上限50人・「もっと見る」・絞り込み（TSF-01〜07 で入った動き）とは別で、変えない
  - ⑤ 種類の幅 5.5em は今 `.mj-live-suggest` にだけ効く（title/ の行にも効くようにする）
- チャット側の判断: 行を組む関数は live.js の `show()` から切り出し、live/ の候補（option）と title/ の大会の行（リンク）の両方から使う。置き場所は部品の近く（`assets/suggest.js` の中か、小さな別のファイル）から実物に合わせて選び、理由を報告に書く
- 移して変わる動きの見込み（実物で確かめて違えば報告に書く）:
  - live/: Esc が2段になる。閉じ方が `focusout` の形にそろう。変換中の除外が全キーに入る
  - title/ の最近見た選手: 判断2・4 の形にそろう。今の「Esc で欄を空にする」は、候補が閉じているときの Esc になる
  - 変わらないもの: live/ の照合（読み・ローマ字・旧名）・タイトル戦の候補を人名の候補より上に出す動き・候補の右端の件数（絞り込みを掛けた後の数、live.md「2026-12-11（CHAT-1211-LVP-108〜110、#751）」）・候補の上限と並び・Enter で全文検索・pageshow の読み直し（#759）。title/ の照合（読み・ローマ字）・選手の行・上限50人・「もっと見る」・絞り込み・0件の案内・最近見た選手の右の年（絞り込みの中の最後の年）
- 未マージの作業ブランチ: 着手時に確かめる（2026-12-13 14時の時点で、live.js・title.js に触れる未マージのブランチは mj-logs からは見当たらない。要確認）
- 確かめの観点は docs/instruction-template.md の入力の部品の行（ひらがな・変換中・指〈touch〉・絞り込みとの組み合わせ・遅い端末）

## 手順
1. 着手前の確かめ（食い違いはログに書いて進め、止まるのは「止まる条件」に当たったときだけ）:
   - #752 の状態とコメント（Open・他のセッションの着手中が無いこと）を確かめ、着手中のコメントを書く
   - `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、この指示で変えるファイル（assets/suggest.js・live.js・title.js・style.css・live/・title/ を書く生成スクリプト・scripts/tests/）が入っているかを表にする
   - live/ と title/ について、SUG-01 の表A・表B の行を実物で確かめ、その後の変更で変わったところを書く
   - 移す前の重さを、SUG-03 の「同じ水準」の測り方（同じ手元のサーバで origin/cloudflare の worktree とこのブランチを交互に8回）の移す前の側として、live/（「佐」「さとう」）と title/（「佐」「さとう」と、大会名に当たる語を1つ）について測る
2. 移して足す:
   - live.js の `bindSuggest()` の候補を部品に移し、行を組む関数を切り出す（前提のとおり）。写していた関数・処理のうち使われなくなったものを消す
   - title.js の最近見た選手を部品に移す。title/ の大会の行を、切り出した関数で描く（前提の①〜⑤）
   - 写さない検査の許可リストから、移し終えたファイルを外す（段4で saikyo.js が残る見込み）
   - 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は「収束」の上限まで。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは直さずに止まる）
3. 確かめる（作業ブランチのプレビューと手元）:
   - テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る。足したテストは、確かめる対象を外すと落ちることを確かめる
   - ヘッドレス Chromium（390×844・hasTouch）で、live/ と title/ について: ひらがな（「なつめ」「さとう」）・変換中（`compositionstart` と `isComposing` の Enter・Esc を模したイベント）・指（`page.tap` で候補の行・最近見た選手の ✕・欄の消すボタン・title/ の大会の行）・Esc の2段・Tab・1件の Enter（title/ は選ぶ、live/ は全文検索）・絞り込みを掛けてからの候補（live/ はタイトル戦・選手の絞り込み、title/ は ★・年・タイトル戦）・「戻る」（欄の値と候補・最近見た選手が合っているか）。title/ の大会の行は、21大会のうち3つで「N期」が大会ページの期の数と合うこと、タイトル戦で絞ったときにその大会の行だけになることを確かめる。結果をページ × 操作の表で書く
   - 重さ: 手順1 と同じ条件で移した後を測り、前後を表にする（スクリプトの時間の中央値が 5ms を超えて増えない、フレームの最大の中央値が 15% を超えて増えないこと）
   - 部品に移った記述を docs/notes の当たる文書（live/・title/ の仕様を書いている文書。例: docs/notes/title-pages.md と live/ の検索の文書）で直す。新しい文書は作らない
   - 作業ブランチで regenerate-page.yml を、変えたページに絞った dry_run で確かめる（all はマージの指示で1回）

## 止まる条件
- #752 が閉じている、または他のセッションの着手中のコメントがある
- 未マージの work/ ブランチが live.js の `bindSuggest()`・title.js の最近見た選手と大会の行の部分・assets/suggest.js を変えている（同じファイルの別の箇所なら止まらずログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
- 重さが上の判定を超えた（ページ・文字・値を書いて止まる）
- 部品に移すと、前提の「変わらないもの」のどれかが変わる、または決定に無い形を選ぶ必要が出た（変えずに止まる）
- title/ の大会の行の「N期」が、確かめた大会のどれかで大会ページの期の数と合わない
- 変える範囲が、assets/suggest.js（部品に要る設定・行を組む関数の追加だけ）・live.js（`bindSuggest()` と行を組む部分）・title.js（最近見た選手と大会の行の部分）・行を組む関数を置く小さな新しいファイル（置くときだけ）・live/・title/ を書く生成スクリプトと再生成されたページ（`<script>` の行と大会の行のクラス）・scripts/tests/・style.css（`.mj-live-suggest` の種類の幅を title/ の行にも効かせる直しと、部品に要るクラスの追加だけ。今のクラス名は変えない）・docs/notes の当たる文書・docs/decisions・docs/logs の外に出た
- レビューの要修正が生成物・画面・データを変える、または往復の上限を超えた
- マージはしない（判断待ちで止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」には、平野さんに iPhone で見てもらうページ（プレビューの URL はターミナルの最終報告にだけ書く）と操作を書く: live/ で ①かなを打ち、変換しないまま候補の行を指で押す ②タイトル戦で絞ってから打ち、候補の件数が合うか ③候補を出したまま欄の消すボタンを押す ④候補を選んで移った先から「戻る」。title/ で ⑤最近見た選手の行と ✕ を押す ⑥大会名（例「鳳凰」）を打ち、大会の行（左に「タイトル戦」、右に「N期」）が出て、押すと大会ページへ移るか ⑦タイトル戦で絞ってから大会名を打つ ⑧変換中にキーボードを閉じる
- #752 に状態のコメントを書く（本文・状態・ラベルは変えない）。#734 に、title/ の大会の行を段3で作ったことのコメントを書く（本文・状態・ラベルは変えない）
- docs/decisions に、この指示の「決定」のうち新しいもの（SUG-06 のマージの扱い）を足す
- マージは冒頭の「マージ:」の行のとおり（コードは cloudflare へ入れない。判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SUG-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確かめ: 同じ Chat-Ref のコミット・ログは無い。#752・#734 は open。#752 に他セッションの着手中のコメントは無く、着手中のコメントを書いた。未マージの work/ ブランチに同じ箇所を変えるものは無い（詳細は仕上げで書く）
- 成果物 aee4cef3e0（live/・title/ の候補を部品へ、大会の行）と docs/notes の直し e386cb10bf を push した
- regenerate-page.yml の dry_run（live_pages title_pages、compare_ref=origin/cloudflare）: 成功。再生成で変わったファイル 0 件・比べた差 0 件（手で入れた HTML と生成が一致）
- 進行中: 重さの計測（交互8回）・差分のレビュー。操作の確かめは計測の後

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6e5f319f）: https://github.com/retroeater/mj-logs/tree/main/guide/6e5f319f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e5f319f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e5f319f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e5f319f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e5f319f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e5f319f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6e5f319f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

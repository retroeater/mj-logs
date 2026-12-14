# CHAT-1214-SUG-08

- 着手日時: 2026-12-14
- 対象issue: #752
- ブランチ: work/1214-sug
- 着手時HEAD: 1ededeeea1

## 指示

【Claude作成】Claude Code 向け指示：段4。saikyo/vs を共通の部品 assets/suggest.js に移し、log/ と calendar/ の消すボタンに手当を足し、写さない検査の許可リストを空にする（プレビューで止まる。#752） Chat-Ref: CHAT-1214-SUG-08 マージ: 判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-sug を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
候補の部品を1つにまとめる（#752）の最後の段。saikyo/vs（saikyo.js の対戦成績の検索）を共通の部品 `assets/suggest.js` に移し、log/ と calendar/ の欄の消すボタンに「押す間に欄を離れない」手当を足し、部品を写さないための検査の許可リストを空にする。
決定（平野さん）

* 部品の形・Esc・Tab・1件の Enter・閉じ方・名前・照合・写さない検査は、docs/decisions に CHAT-1212-SUG-02 で記録した節（SUG-01 の判断1〜12 への答え、2026-12-12）のとおり。この段に当たるもの:
   * 判断5: saikyo/vs は行を `li[role=option]` にし、選んだら `?name=` へ移って今と同じく読み直す。log/ と calendar/ は部品に移さず、消すボタンの手当だけ足す
   * 判断2: saikyo/vs も、1回目の Esc は候補だけ閉じ、候補が閉じているときの Esc で「変更」を戻す（saikyo.md「2026-10-23（CHAT-1023-HTH-09）」の「変更は Esc で元に戻る」は SUG-02 の記録で置き換え済み）
   * 判断4: saikyo/vs の「Tab で候補の先頭へ移り、Shift+Tab で欄へ戻る」操作をやめ、Tab は候補を閉じて次へ（HTH-09 の「検索欄の Tab・Enter・Shift+Tab の操作は残す」は SUG-02 の記録で置き換え済み）。候補を選ぶのは ↑↓ と Enter
   * 判断3: saikyo/vs の1件のときの Enter は選ぶ（今の「Enter で先頭の候補を選ぶ」と同じ）
   * 判断6: 欄の外を押す・欄の外へ移るで「変更」を戻す動き（HTH-09）は、部品の `focusout` の形で残す
   * 判断10: 段4で写さない検査の許可リストを空にする
* SUG-08 のマージは判断待ちで止まる。プレビューを平野さんが iPhone で見てからマージの指示を別に出す（2026-12-14 09:46）

前提（チャット側。平野さんの決定ではない）

* 段1〜3は cloudflare にマージ済み（SUG-03 の ff1326a4dd、SUG-05 の 1ca5bad37d、SUG-07 の e88fee1b8e）。部品の作り・使い方・テスト・写さない検査の許可リスト（saikyo.js が残っている見込み）は、今の cloudflare の `assets/suggest.js`・`scripts/tests/js/suggest.test.js`・docs/notes の記述を正とする
* saikyo/vs と log/・calendar/ の今の動きと行番号は CHAT-1212-SUG-01 の `## 経過` の表A・表B の5（saikyo/vs）・7（log/）・8（calendar/）を元にする。その後に SRV（SRV-37〜45）・LVP（calendar.js）が変えているので、実物で確かめてから使う
* 移して変わる動きの見込み（実物で確かめて違えば報告に書く）:
   * saikyo/vs: 行がリンクの並びから `li[role=option]` になる。Tab で候補へ移る操作が無くなる。Esc が2段になる。変換中の除外が全キーに入る
   * log/・calendar/: 消すボタンを押す間に欄からフォーカスが離れない（pointerdown・mousedown で preventDefault）。候補の作りは変えない
   * 変わらないもの: saikyo/vs の照合（読み・`playerKey`）・候補の上限と並び・行の見た目（写真・名前・添え字）・選んだ後に `?name=` へ移って読み直す動き・「変更」を戻す動き（欄の外を押す・外へ移る・Esc〈2回目〉）。log/・calendar/ の候補・絞り込みの動き、calendar/ の「選手の予定」の入力前の行（最近見た選手を出さない形、LVP の 2026-12-13 の決定）
* 書籍の節（チャット側からの頼み。SUG とは別の件）: CHAT-1214-SUG-07 の報告で、本番の選手の個別ページ37件とトップから書籍の節が消えていた（「書籍」シートの見出しの重複で楽天の書影の取得が止まった）。平野さんが 2026-12-14 にシートを元に戻した。手順1 で、本番の書籍の節が戻ったかを確かめる（直しはしない）
* 未マージの作業ブランチ（2026-12-14 朝、チャット側が mj-logs から見たもの。要確認）: work/1213-top（TOP-86〜90、style.css。saikyo.js は読むだけの見込み）。calendar.js に触れる未マージのブランチは見当たらない
* 確かめの観点は docs/instruction-template.md の入力の部品の行（ひらがな・変換中・指〈touch〉・絞り込みとの組み合わせ・遅い端末）

手順

1. 着手前の確かめ（食い違いはログに書いて進め、止まるのは「止まる条件」に当たったときだけ）:
   * #752 の状態とコメント（Open・他のセッションの着手中が無いこと）を確かめ、着手中のコメントを書く
   * `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、この指示で変えるファイル（assets/suggest.js・saikyo.js・log.js・calendar.js・style.css・saikyo/vs・log/・calendar/ を書く生成スクリプト・scripts/tests/）が入っているかを表にする
   * 書籍の節: 本番のトップと pro/ の個別ページ3件（書籍のある選手）を開き、書籍の節が出ているかを書く（出ていなければ、最後の再生成の run と時刻を書いて進める。直さない）
   * saikyo/vs と log/・calendar/ について、SUG-01 の表A・表B の行を実物で確かめ、その後の変更で変わったところを書く
   * 移す前の重さを、SUG-03 の「同じ水準」の測り方（同じ手元のサーバで origin/cloudflare の worktree とこのブランチを交互に8回）の移す前の側として、saikyo/vs/（「佐」「さとう」）について測る
2. 移して足す:
   * saikyo.js の vs の候補を部品に移す（前提のとおり）。写していた関数・処理のうち使われなくなったものを消す
   * log.js と calendar.js の消すボタンに手当を足す
   * 写さない検査の許可リストを空にし、検査が通ることを確かめる（許可リストの仕組みそのものは、空のまま残すか消すかを実物に合わせて選び、理由を報告に書く）
   * 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は「収束」の上限まで。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは直さずに止まる）
3. 確かめる（作業ブランチのプレビューと手元）:
   * テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る。足したテストは、確かめる対象を外すと落ちることを確かめる
   * ヘッドレス Chromium（390×844・hasTouch）で、saikyo/vs/ について: ひらがな（「なつめ」「かつまた」）・変換中（`compositionstart` と `isComposing` の Enter・Esc を模したイベント）・指（`page.tap` で候補の行・欄の消すボタン）・Esc の2段（「変更」が戻ること）・Tab（候補を閉じて次へ）・↑↓ と Enter・1件の Enter・欄の外を押して「変更」が戻ること・選んで `?name=` へ移り読み直すこと・「戻る」。log/・calendar/ について: 消すボタンを指で押して欄にフォーカスが残ること。結果をページ × 操作の表で書く
   * 重さ: 手順1 と同じ条件で移した後を測り、前後を表にする（スクリプトの時間の中央値が 5ms を超えて増えない、フレームの最大の中央値が 15% を超えて増えないこと）
   * 部品に移った記述を docs/notes の当たる文書（saikyo/vs・log/・calendar/ の仕様を書いている文書。例: docs/notes/saikyo-page-design.md）で直す。新しい文書は作らない
   * 作業ブランチで regenerate-page.yml を、変えたページに絞った dry_run で確かめる（all はマージの指示で1回）

止まる条件

* #752 が閉じている、または他のセッションの着手中のコメントがある
* 未マージの work/ ブランチが saikyo.js の vs の部分・log.js と calendar.js の欄の部分・assets/suggest.js を変えている（同じファイルの別の箇所なら止まらずログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* 重さが上の判定を超えた（ページ・文字・値を書いて止まる）
* 部品に移すと、前提の「変わらないもの」のどれかが変わる、または決定に無い形を選ぶ必要が出た（変えずに止まる）
* 変える範囲が、assets/suggest.js（部品に要る設定の追加だけ）・saikyo.js（vs の候補の部分）・log.js と calendar.js（消すボタンの手当だけ）・saikyo/vs を書く生成スクリプトと再生成されたページ（`<script>` の行）・scripts/tests/・style.css（部品に要るクラスの追加だけ。今のクラス名は変えない）・docs/notes の当たる文書・docs/decisions・docs/logs の外に出た
* レビューの要修正が生成物・画面・データを変える、または往復の上限を超えた
* マージはしない（判断待ちで止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」には、平野さんに iPhone で見てもらうページ（プレビューの URL はターミナルの最終報告にだけ書く）と操作を書く: saikyo/vs/ で ①かなを打ち、変換しないまま候補の行を指で押す ②確定してから押す ③「変更」を押して候補を出し、欄の外を押す（元の選手に戻るか）④候補を出したまま欄の消すボタンを押す ⑤選んで移った先から「戻る」⑥変換中にキーボードを閉じる。log/ と calendar/ で ⑦欄に打ってから消すボタンを押す（キーボードが閉じずに欄が空になるか）。あわせて、手順1 の書籍の節の結果を1行で書く
* #752 に状態のコメントを書く（本文・状態・ラベルは変えない。マージの後に閉じるので、この指示では閉じない）
* docs/decisions に、この指示の「決定」のうち新しいもの（SUG-08 のマージの扱い）を足す
* マージは冒頭の「マージ:」の行のとおり（コードは cloudflare へ入れない。判断待ちで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SUG-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確かめ

- 指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠け無し。同じ Chat-Ref のコミット・ログは無し
- work/1214-sug はローカル・リモートとも無かったので origin/cloudflare（1ededeeea1）から作った
- #752: open。他のセッションの着手中のコメントは無い（最後は SUG-07 の結果のコメント）。着手中のコメントを書いた
- 未マージのブランチと cloudflare の差に、この指示で変えるファイルが入っているか:

| ブランチ | 対象のファイル | 扱い |
|---|---|---|
| 1103-ryo5 | scripts/（survey_ryoei_photos とその検査） | 別のファイル。止まらない |
| 1115-rsc-autowrite・1214-rsc-o | scripts/（research_candidates など） | 別のファイル。止まらない |
| 1204-prp-nenpyo | scripts/generate_pro_pages.py・test_pro_pages.py・style.css（年表） | 別の箇所。止まらない |
| 1212-fcs-pub | scripts/（houou の生成と検査） | 別のファイル。止まらない |
| 1214-srv | style.css | 別の箇所（saikyo/vs・log/・calendar/ の欄の規則ではない）。止まらない |
| 1130-prp-pre・1209-aic-fail | 無し | 止まらない |
| 前提の 1213-top | — | マージ済み（未マージの一覧に無い） |

- 書籍の節（本番、UA に mj-internal）: トップ・pro/ の個別ページ3件とも書籍の節は出ていない（節も本も0）。cloudflare の最後の再生成は run 49181973333（push、2026-12-13T23:58:47Z、success）。シートを戻した後の再生成はまだ無い。直していない
- SUG-01 の表A・表B との突き合わせ:
  - saikyo/vs（表A・B の 6。指示文の「5」は表の番号では 6）: 作りは表のとおり。行番号は 325〜754 にずれた。候補は `ol#saikyo_vs_suggest` の `li > a.mj-saikyo-n-row.mj-saikyo-n-row-link`（href=?name=）、左右の欄が1つの一覧を共有。上限 8、照合は vsKeys（名前・読み・ローマ字・逆順、playerKey）、右は左の同卓者だけ（vsRightChoices）。input の 120ms 後に描く。Enter は先頭の候補を押す（変換中の Enter は除く）、Tab で先頭の候補へ、Shift+Tab で欄へ戻る。Esc は「変更」を戻す（restoreCard）と document の Esc（bindFilterKeys、読み込み時に見えている側の欄だけ）で欄を空にする。変換中の Esc の除外は無い。「変更」の戻しは vsLeavesField（choosing・clearing、pointerdown・pointercancel・keydown の endPress）。suggest.js は読んでいない
  - log/（表の 8）: 消すボタン `#log_clear` の click で欄を空にして update・focus。押す間の手当は無い
  - calendar/（表の 9）: 消すボタン `#cal_players_clear` の click で欄を空にして render・focus。押す間の手当は無い（LVP の後も同じ）
- 写さない検査（scripts/tests/test_suggest_component.py）の許可リストは `{"saikyo.js"}`。今の saikyo.js は役割 option も aria-activedescendant も書かない（saikyo/players は段1で部品へ移り、saikyo/vs はリンクの並び）ので、許可リストが無くても検査は通る形
- 移す前の重さ（ヘッドレス Chromium、390×844・hasTouch、CPU 6倍遅く、8回の中央値。手元のサーバ）: saikyo/vs「佐」フレームの最大 0（50ms 超なし）・LoAF のスクリプト 0・スクリプトの合計 10.8ms・候補 8件。「さとう」0・0・7.8ms・4件

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2ec72fce）: https://github.com/retroeater/mj-logs/tree/main/guide/2ec72fce

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ec72fce/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ec72fce/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ec72fce/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ec72fce/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ec72fce/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ec72fce/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2a7e7ac3.md

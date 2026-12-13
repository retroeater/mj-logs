# CHAT-1213-SUG-04

- 着手日時: 2026-12-13
- 対象issue: #752
- ブランチ: work/1213-sug
- 着手時HEAD: 928bd9f0d4

## 指示

【Claude作成】Claude Code 向け指示：段2。houou 系の search.json に旧名の列を足し、pro/compare とナビの AI 検索を共通の部品 assets/suggest.js に移す（プレビューで止まる。#752） Chat-Ref: CHAT-1213-SUG-04 マージ: 判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1213-sug を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
候補の部品を1つにまとめる（#752）段2。鳳凰戦などの個人成績の検索で旧名が引けない差（CHAT-1211-SRV-32 の (b)13）を消し、pro/compare（pro.js の `initCompare`）とナビの AI 検索（top_ask.js・nav.js）を、段1で作った共通の部品 `assets/suggest.js` に移す。
決定（平野さん）

* 移す順と各段の中身・部品の形・Esc・Tab・1件の Enter・閉じ方・名前・照合・写さない検査・「戻る」の分け方は、docs/decisions に CHAT-1212-SUG-02 で記録した節（SUG-01 の判断1〜12 への答え、2026-12-12）のとおり。この段に当たるもの:
   * 判断8: houou 系の search.json に旧名の列を足すのは段2（`generate_houou_pages.py`。league.js は既に旧名を引く）。照合は部品に入れずページが差す
   * 判断2・4: pro/compare も、1回目の Esc は候補だけ閉じ、候補が閉じているときの Esc で「変更」を戻す。Tab は候補を閉じて次へ（pros.md「2026-12-04（CHAT-1204-PRP-69）」の「saikyo/vs にそろえる」は SUG-02 の記録で置き換え済み）
   * 判断3: 1件のときの Enter は、pro/compare は選ぶ、ナビの AI 検索は選ばない（Enter は AI に送る）
   * 判断12: ナビの「AI に質問」の「戻る」で欄が空になる件は、部品の pageshow でこの段で直す
* SUG-04 のマージは判断待ちで止まる。プレビューを平野さんが iPhone で見てからマージの指示を別に出す（2026-12-13 09:38）

前提（チャット側。平野さんの決定ではない）

* 段1は CHAT-1213-SUG-03 で cloudflare にマージ済み（ff1326a4dd）。部品の作り・使い方・テスト・写さない検査の許可リストは、そのときの `assets/suggest.js`・`scripts/tests/js/suggest.test.js`・docs/notes の記述を正とする
* 各ページの今の動きと行番号は CHAT-1212-SUG-01 の `## 経過` の表A・表B の3（pro/compare）と4（ナビの AI 検索）を元にする。段1の後で変わっていることがあるので、実物で確かめてから使う（※ の行は特に）
* 移して変わる動きの見込み（実物で確かめて違えば報告に書く）:
   * pro/compare: Esc が2段になる。閉じ方が `focusout` の形にそろう。変換中の除外が全キーに入る。「戻る」の手当は無い（欄の値が表示を決めない、SRV-42 の判断1）ので入れない
   * ナビの AI 検索: 閉じ方が blur の 150ms 後から `focusout` の形になる。消すボタンは無いので手当は要らない。「戻る」で欄の値を戻す
   * 変わらないもの: 照合（mjSearch）・候補の上限と並び・行の見た目（写真・名前・添え字）・pro/compare で候補の先頭に最近見た選手と ★ を出す動き（pros.md「2026-12-04（CHAT-1204-PRP-63・64・69）」）・反対側の選手を除く動き・ナビの log/ の欄で投稿者だけに絞る動き（top.md「2026-12-08（CHAT-1208-TOP-49・50）」）・Enter で AI に送る動き
* 写真の srcset の関数（`srcset2x` と、2x が読めないときに srcset を外して読み直す処理）が pro.js・league.js・calendar.js の3か所に同じ形で写されている（LVP のチャットからの伝言、2026-12-13。行番号は要確認。規則の元は scripts/lib/x_images.py の `srcset_2x()`。saikyo.js にも大きさ違いの同じ処理がある）。この段では直さず、まとめる案（置き場所・calendar.js〈pro.js・league.js を読まないページ〉からの使い方・saikyo.js を入れるか・直す段）を報告に書く。calendar.js は LVP と SRV（work/1212-srv）が近く変える
* 未マージの作業ブランチ（2026-12-13 朝、チャット側が mj-logs から見たもの。要確認）: work/1213-prp-perf（CHAT-1213-PRP-180、pro.js の表の重さ。`initCompare` とは別の箇所の見込み）、work/1212-srv（SRV-44〜45、SRV-43 の pro.js・top_ask.js・nav.js の変更は SRV-44 で戻す途中。重なりとして扱わない）、work/1213-top（TOP-77〜80、top.js）
* 確かめの観点は docs/instruction-template.md の入力の部品の行（ひらがな・変換中・指〈touch〉・絞り込みとの組み合わせ・遅い端末）

手順

1. 着手前の確かめ（食い違いはログに書いて進め、止まるのは「止まる条件」に当たったときだけ）:
   * #752 の状態とコメント（Open・他のセッションの着手中が無いこと）を確かめ、着手中のコメントを書く
   * `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、この指示で変えるファイル（assets/suggest.js・pro.js・top_ask.js・nav.js・scripts/generate_houou_pages.py・houou 系の search.json・ナビを読み込む生成スクリプト・scripts/tests/）が入っているかを表にする（前提の3本の扱いを含む）
   * pro/compare とナビの AI 検索について、SUG-01 の表A・表B の行を実物で確かめ、違えば書く
   * 移す前の重さを、SUG-03 の「同じ水準」の測り方（同じ手元のサーバで origin/cloudflare の worktree とこのブランチを交互に8回）の移す前の側として、pro/compare/（「佐」「な」）とナビの AI 検索（pro/ で開き「佐」「なつめ」）について測る
2. 直して移す:
   * houou 系（houou・ouka・jwrc・wrcr）の search.json に旧名の列を足し、全4大会を再生成する。旧名で引けることを、pro/search.json に旧名のある選手のうち各大会に出た選手で確かめる（選手の名前はログに書かず、件数だけ書く）
   * pro/compare（`initCompare` の候補の部分）を部品に移す。写していた関数・処理のうち使われなくなったものを消す
   * ナビの AI 検索（top_ask.js の候補・nav.js の欄のキー）を部品に移し、「戻る」で欄の値を戻す（部品の pageshow、判断12）。写さない検査の許可リストから、移し終えたファイルを外す
   * 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は「収束」の上限まで。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは直さずに止まる）
3. 確かめる（作業ブランチのプレビューと手元）:
   * テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る。足したテストは、確かめる対象を外すと落ちることを確かめる
   * ヘッドレス Chromium（390×844・hasTouch）で、pro/compare/ とナビの AI 検索（pro/・log/・houou/players/ で開く）について: ひらがな（「なつめ」「さとう」）・変換中（`compositionstart` と `isComposing` の Enter・Esc を模したイベント）・指（`page.tap` で候補の行・欄の消すボタン〈ある欄だけ〉）・Esc の2段（pro/compare は「変更」が戻ること）・Tab・1件の Enter（pro/compare は選ぶ、ナビは AI に送る）・「戻る」（ナビの欄の値）。houou/players/ で旧名で引けること。結果をページ × 操作の表で書く
   * 重さ: 手順1 と同じ条件で移した後を測り、前後を表にする（スクリプトの時間の中央値が 5ms を超えて増えない、フレームの最大の中央値が 15% を超えて増えないこと）
   * 写真の srcset の関数のまとめる案（前提のとおり）を報告に書く
   * 部品に移った記述を docs/notes の当たる文書（ナビ・AI 検索・pro/ の比較ページ・houou 系の search.json を書いている文書）で直す。新しい文書は作らない
   * 作業ブランチで regenerate-page.yml を、変えたページに絞った dry_run で確かめる（all はマージの指示で1回）

止まる条件

* #752 が閉じている、または他のセッションの着手中のコメントがある
* 未マージの work/ ブランチが pro.js の `initCompare`・top_ask.js の候補の部分・nav.js の欄のキー・generate_houou_pages.py の search.json を書く部分を変えている（前提の work/1212-srv の SRV-43 の変更は除く。同じファイルの別の箇所なら止まらずログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* 重さが上の判定を超えた（ページ・文字・値を書いて止まる）
* 部品に移すと、前提の「変わらないもの」のどれかが変わる、または決定に無い形を選ぶ必要が出た（変えずに止まる）
* 旧名の列を足すと、houou 系の search.json の行数・既存の列の値が変わる（列が増えるほかの差が出た）
* 変える範囲が、assets/suggest.js（部品に要る設定の追加だけ）・pro.js（`initCompare` の候補の部分）・top_ask.js・nav.js（欄のキー）・generate_houou_pages.py と再生成された houou 系のページと search.json・ナビを読み込む生成スクリプトと再生成されたページ（`<script>` の行）・scripts/tests/・style.css（部品に要るクラスの追加だけ。今のクラス名は変えない）・docs/notes の当たる文書・docs/decisions・docs/logs の外に出た
* レビューの要修正が生成物・画面・データを変える、または往復の上限を超えた
* マージはしない（判断待ちで止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」には、平野さんに iPhone で見てもらうページ（プレビューの URL はターミナルの最終報告にだけ書く）と操作を書く: pro/compare/ で ①かなを打ち変換しないまま候補の行を指で押す ②確定してから押す ③「変更」を押して候補を出し、Esc の代わりに欄の外を押す（元の選手に戻るか）④候補を出したまま欄の消すボタンを押す。ナビの AI 検索（pro/ で開く）で ⑤かなを打ち変換しないまま候補の行を押す ⑥質問して答えのリンクを開き「戻る」（欄の値が残るか）⑦変換中にキーボードを閉じる。houou/players/ で ⑧旧名で引ける選手を1人（報告に、引ける選手の名前を1人だけ挙げてよい。公開の記録に載っている旧名に限る）
* #752 に状態のコメントを書く（本文・状態・ラベルは変えない）
* docs/decisions に、この指示の「決定」のうち新しいもの（SUG-04 のマージの扱い）を足す
* マージは冒頭の「マージ:」の行のとおり（コードは cloudflare へ入れない。判断待ちで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SUG-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確かめ

- 0. ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致した
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない（指示文は改行の一部が詰まった形で貼られたので、受け取ったままを写した）
- 同じ Chat-Ref のコミットは無い。SUG は既存の識別子（最初の指示ではない）
- 作業ブランチ: origin/work/1213-sug はローカル・リモートとも無かったので `git checkout -b work/1213-sug origin/cloudflare`（928bd9f0d4）
- #752: Open。最後の着手中のコメントは CHAT-1213-PRP-180（調べだけ、結果のコメントあり・cloudflare にログがマージ済み）で、進行中のものは無い。着手中のコメントを書いた（issuecomment-7663073629）
- 続きの本数: SUG-01（判断待ち）→ SUG-02（判断待ち）→ SUG-03（完了）→ SUG-04。SUG-03 は完了なので続きの列は SUG-03 で切れると読んだが、同じ #752 の段の続きとして数えれば4本目（「判断が必要なこと」に書く）

#### 未マージの作業ブランチとこの指示で変えるファイル

| ブランチ | 差のうち対象のファイル | 扱い |
|---|---|---|
| origin/work/1103-ryo5 | scripts/tests/test_survey_ryoei_photos.py | 触る箇所と重ならない |
| origin/work/1115-rsc-autowrite | scripts/tests/test_research_candidates.py | 同上 |
| origin/work/1130-prp-pre | なし（ログと決定だけ） | — |
| origin/work/1204-prp-nenpyo | assets/pro.js・scripts/generate_pro_pages.py・scripts/tests/test_pro_pages.py | pro.js の差は年表の折りたたみ（基の 893 行）だけで、`initCompare`（基の 995 行から）の外。同じファイルの別の箇所なので止まらない |
| origin/work/1209-aic-fail | なし（ログと決定だけ） | — |
| origin/work/1212-fcs-pub | scripts/generate_houou_pages.py・test_houou_forecast.py・test_houou_pages.py | generate_houou_pages.py の差に search.json を書く部分（search_data・search_index）は無い（差の +/- 行を search で grep して0件）。別の箇所 |
| origin/work/1213-fcs-csv | scripts/tests/test_houou_csv_import.py | 重ならない |
| origin/work/1213-rsc | scripts/tests/test_research_candidates.py | 重ならない |
| origin/work/1213-srv | なし（ログだけ、SRV-47 の着手） | — |
| origin/work/1213-top | scripts/tests/js/top_days_info.test.js | 重ならない |

前提の3本: work/1213-prp-perf と work/1212-srv はともに cloudflare へマージ済み（`--no-merged` に出ない）。work/1213-top は top.js とその検査だけで、この指示のファイルと重ならない。

#### SUG-01 の表A・表B の行（3 pro/compare・4 ナビの AI 検索）と実物

- 3: `initCompare` は pro.js:1063〜（表は 1053〜。行番号がずれただけ）。中身は表のとおり（1つの一覧 `pro_pick_list` を両側で使い回す・上限 20・focus で出す・0件は status の文・Esc はいつも「変更」を戻す・Enter だけ変換中の除外・`scrollIntoView`〈表に書かれていない〉）
- 4: top_ask.js の候補は 498〜662 のまま（表のとおり。blur の 150ms 後・全キーで変換中の除外・`loadSearch` で search_match.js を動的に読む）。nav.js の欄は 320〜345、パネルの Esc（変換中の除外あり）は 365 のまま
- 違い: 表に無かった `scrollIntoView`（pro/compare の ↑↓ で選んだ行を画面に入れる）。部品に設定 `scrollActive` を足して残した

### 直して移した

- houou 系の search.json: generate_houou_pages.py の `search_data()` に、pro/search.json の旧名（列 9）を足す `with_old_names()`・`load_old_names()` を足した（列の位置は league.js が読む 9。8 の slug は pro/ の索引だけが持つので空。旧名の無い人の行は変えない＝pro/search.json と同じ省き方）。テストは test_houou_pages.py の OldNamesTest（関数が無い元のコードでは落ちる）
- 作業ブランチで regenerate-page.yml を houou_pages ouka_pages jwrc_pages wrcr_pages で実行（run 49047774074、success、c2cda75b6a）。差は houou/ouka/jwrc/wrcr の search.json と houou/forecast/players.json（同じ索引を絞ったもの）の5本だけ

| ファイル | 行数（前→後） | 既存の列が同じ | 旧名の列が付いた行 | pro/search.json に旧名がありその大会に出た選手 |
|---|---|---|---|---|
| houou/search.json | 715→715 | はい | 21 | 21 |
| ouka/search.json | 178→178 | はい | 4 | 4 |
| jwrc/search.json | 324→324 | はい | 16 | 16 |
| wrcr/search.json | 201→201 | はい | 14 | 14 |
| houou/forecast/players.json | 712→712 | はい（terms も同じ） | 21 | 21 |

- pro/compare: `initCompare` の候補（setActive・hideCandidates・showCandidates・欄のキー・focus/input/clear の listener）を消し、`mjSuggest.bind` を両側に1つずつ。部品は欄と一覧を1組でつなぐので、2人目の一覧（`pro_pick_list_b`）を JS で HTML の一覧の後ろに同じ形で作った（出るのはどちらか1つ）。照合（pickCandidates）・上限 20・最近見た選手と ★・反対側を除く・行の見た目・0件は status の文・見出し「最近見た選手・お気に入り」は今のまま（見出しと 0件の文は部品に足した `onShow` で合わせる）。「変更」を戻すのは、候補が閉じているときの Esc（`onEscape`）とカードの外へ移ったとき（カードの focusout は残した）。比較ページは suggest.js を pro.js より先に読む（generate_pro_pages.py の `head(..., suggest=True)`、pro/compare/index.html に1行）。古い HTML（キャッシュ）では候補を出さず例外も出さない（`簡略化:`）
- ナビの AI 検索: top_ask.js の候補（hideList・render・setActive・キー・blur・nextActive・enterChoice）を消し、`mjSuggest.bind`。suggest.js は search_match.js と同じく要るときに読む（`loadSearch` を `loadGlobal(url, name)` にした。nav.js・top_ask.js のどちらが古くても動く）。`pickOnly` は渡さない（1件でも Enter は AI に送る）。選ばずに送ったら `submit` で候補を閉じる（前は Enter の keydown で閉じていた）。「戻る」は `pagehide` の欄の値を `restore` で戻す。nav.js はコメントだけ（パネルの Esc は欄の外のボタンでも閉じるので残す）
- 部品（suggest.js）に足した設定: `onShow(行|null, idle)`・`scrollActive`。ほかのページの動きは変えない（渡さなければ何もしない）
- 写さない検査の許可リストから pro.js・top_ask.js を外した
- テスト: node 169 件・python 全件 OK（skip 1）。足した node の検査10件のうち、元のコード（origin/cloudflare の pro.js・top_ask.js・suggest.js）で落ちたのは3件（compare の Esc の2段・2人目の一覧・「戻る」）。ほかの3件は今の動きを保つ検査で、対象を外して落ちることを確かめた（submit で閉じるのを外す・`pickOnly` を足す・部品の Esc の stopPropagation を外す・`scrollActive` を外す）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 320c5550）: https://github.com/retroeater/mj-logs/tree/main/guide/320c5550

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/320c5550/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/320c5550/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/320c5550/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/320c5550/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/320c5550/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/320c5550/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

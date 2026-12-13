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
- docs/notes: houou-top.md（search.json の列）・ask-worker.md（ナビの候補）・pro-pages.md（比較ページの入力欄）・static-generation.md「候補の部品」を直した（4be89af56c）。残りの候補の一覧から「top の質問」を外した（top_ask.js はナビの欄だけで、今回移した）

### レビュー（docs/notes/self-review.md）

1回目（7cdccfdbda まで、新しい文脈のサブエージェント）:

| 指摘 | 扱い |
|---|---|
| 要修正: pro/compare で部品が閉じるたびに onShow(null) が状態の文を空にし、「選手のデータを読み込めませんでした」が消える（元は残った） | 直した（369e40b9cf。消すのは0件の文だけ。検査を1本足し、直す前の形で落ちることを確かめた） |
| 要修正: pro.js の `簡略化:`（比較ページの DOM のつなぎは検査が無い）が、検査を足した後の事実と合わない | 直した（369e40b9cf。検査の無い残り〈欄の外での戻し・?a=&b= の描画〉に絞った） |
| 提案: 読み込み前に触れた欄が読み込み後に隠れても候補が出うる（元は `!input.hidden` を見ていた） | 直した（369e40b9cf）。ただし2回目のレビューで要修正が出た（下） |
| 提案: 値の入った欄へ戻ったとき、元は focus で照合の結果を出し直したが、部品は空欄のときだけ描く（次のキーまで出ない） | 意図どおり（部品の決まった形。league.js と同じ。ここに書いておく） |
| 提案: `PRO_OLDS`・`load_old_names` は scripts/lib/pro_search.py に置くのが既存の形 | 見送り（変える範囲が generate_houou_pages.py までで、lib は範囲の外。#752 のコメントに移す） |
| 提案: ↑↓ の preventDefault は候補が開いているときだけになった・suggest.js を読み終える前に送ると答えの上に候補を描く余地（元の ensure().then(render) にも同じ競合） | 意図どおり（部品の形・前からある競合） |

2回目（369e40b9cf だけ）:

| 指摘 | 扱い |
|---|---|
| 要修正: 隠れた側に `[]` を返すと、部品が `onShow([], false)` を呼び「該当する選手はいません」が出る（?a= で開き、読み込みの前に a の欄へ打った場合。サブエージェントが node の探りの検査で再現） | 直さない（往復の上限を超えるため。直し方の案は「判断が必要なこと」） |
| 提案: 隠れた側の手当に検査が無い | 上と一緒に扱う |

### 重さ（手元のサーバ、移す前 = origin/cloudflare の worktree・後 = 作業ブランチを交互に8回、390×844・hasTouch・CPU 6倍遅く、写真は読む）

| ページ | 打った文字 | フレームの最大の中央値（前→後） | スクリプトの時間の中央値（前→後） | 候補の数（8回とも） |
|---|---|---|---|---|
| pro/compare/ | 佐 | 61 → 61ms | 31 → 30ms | 17 |
| pro/compare/ | な | 62 → 64ms（+3%） | 30 → 33ms（+3ms） | 20 |
| ナビの AI 検索（pro/ で開く） | 佐 | 144 → 144ms | 38 → 39ms | 10 |
| ナビの AI 検索（pro/ で開く） | なつめ | 138 → 140ms（+1%） | 35 → 36ms | 2 |

判定（スクリプト +5ms 以下・フレームの最大 +15% 以下）はすべて内。手順1の「移す前」はこの交互の計測の前の側（移した後と同じ回で測った）。

### ヘッドレス Chromium の操作（手元のサーバの作業ブランチ、390×844・hasTouch、外のホストは止めた）

| ページ | 操作 | 結果 |
|---|---|---|
| pro/compare/ | ひらがな「なつめ」・「さとう」 | OK（2件・10件） |
| pro/compare/ | 変換中の Enter・Esc（compositionstart と isComposing・keyCode 229） | OK（選ばない・閉じない） |
| pro/compare/ | 指で候補の行（page.tap） | OK（1人目に入りカードに替わる。フォーカスは2人目の欄へ） |
| pro/compare/ | 2人目の欄 | OK（2人目の一覧に出る。1人目の選手を除く。1人目の一覧は閉じたまま） |
| pro/compare/ | 指で欄の消すボタン（page.tap） | OK（欄は空、フォーカスは欄のまま） |
| pro/compare/ | Tab | OK（候補を閉じて次〈消すボタン〉へ） |
| pro/compare/ | 1件の Enter | OK（選ぶ） |
| pro/compare/ | Esc の2段（「変更」の途中） | OK（1回目は候補だけ閉じ、2回目で元の選手に戻る） |
| pro/compare/ | 「変更」で候補を出して欄の外を押す | OK（候補を閉じ、元の選手に戻る） |
| ナビ（pro/・log/・houou/players/） | ひらがな「なつめ」・「さとう」 | OK（pro/・houou/players/ は2件・10件。log/ は投稿のあるプロだけなので0件で、投稿者の名前の頭2字では1件） |
| ナビ（3ページ） | 行の id | OK（`mj_suggest_<n>_0`） |
| ナビ（3ページ） | 変換中の Enter・Esc | OK（送らない・候補も欄も閉じない） |
| ナビ（3ページ） | Esc の2段 | OK（1回目は候補だけ、2回目で欄を閉じる） |
| ナビ（3ページ） | Tab | OK（候補を閉じる） |
| ナビ（3ページ） | 1件の Enter | OK（選ばず AI に送り〈POST /api/ask が1回〉、候補を閉じる） |
| ナビ（3ページ） | 指で候補の行 | OK（pro/・houou/players/ は pro/ の個別ページへ、log/ は log/ の投稿者の絞り込みへ） |
| ナビ（3ページ） | 「戻る」の欄の値 | 確かめられない（ヘッドレス Chromium は bfcache に入らず読み直した〈navigation type が back_forward で、欄は作られていない〉。戻す処理は node の検査〈pagehide → pageshow persisted〉で確かめ、iPhone の ⑥ で見る） |
| houou/players/ | 旧名で引く | OK（houou/search.json の旧名 22語すべてで今の名前の候補が出る） |

スクリプト: scratchpad の verify4.js（後で使わないので置き場所は scratchpad のまま）。

### 生成の確かめ

- regenerate-page.yml を作業ブランチで dry_run（pro_pages houou_pages ouka_pages jwrc_pages wrcr_pages、compare_ref=origin/cloudflare。run 49048883150、success）: 作業ブランチのコードで生成した結果とコミット済みのファイルの差は0件（手で足した pro/compare/index.html の `<script>` の行も生成と同じ）。比べる側も「差分なし」
- 1回目の dry_run（run 49048637945）は compare_ref に `cloudflare` を渡して比べる側の worktree が作れず失敗した（生成の差は同じく0件）。`origin/cloudflare` でやり直した
- プレビュー: Workers Builds は 369e40b9cf で success。pro/compare/ が 200 で suggest.js を読む

### 写真の srcset の関数のまとめる案

今の写し（行は 369e40b9cf）: `srcset2x` と `X_80` が pro.js:442〜448・league.js:31・180〜182・calendar.js:119・195〜197・top.js:198・202〜204 の4か所（前提の3か所に top.js が加わる）。2x が読めないときに srcset を外す処理は league.js:169〜176（`retryWithoutSrcset`）・pro.js:848〜849・calendar.js:224〜225・top.js:207〜213。saikyo.js:9〜25 は大きさ違い（1x が _200x200・src が _400x400）で、外した後に代わりの画像へ替える2段。規則の元は scripts/lib/x_images.py の `srcset_2x()`。

- 置き場所: 新しい小さなファイル `assets/photo.js`（`globalThis.mjPhoto = { srcset2x, retryWithoutSrcset }`、node では module.exports）。search_match.js・suggest.js と同じ形で、使うページの JS より先に読む
- calendar.js・top.js（pro.js・league.js を読まないページ）からの使い方: 生成の `<script>` の行に photo.js を足す（calendar/・トップ）。古い HTML（キャッシュ）への手当は SUG-03 と同じ形（無ければ srcset を付けないだけ）
- saikyo.js は入れない（大きさと外した後の動きが違う。まとめるなら大きさを引数にするが、使い手が1つの抽象化になる）
- 直す段: calendar.js を LVP と SRV（work/1212-srv）が変え終えた後。#752 の段4（saikyo/vs・log/・calendar/ の消すボタン）と同じ指示にすると calendar.js を一度で触れる。検査は scripts/tests/js/photo_srcset.test.js を photo.js に向ける

## 報告

- 状態: 判断待ち / 続き: CHAT-1213-SUG-05
- ブランチ: work/1213-sug
- ログ: https://github.com/retroeater/mj/blob/work/1213-sug/docs/logs/CHAT-1213-SUG-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-sug
- 確認用URL: プレビューあり（URL は最終報告）。確かめたページは pro/compare/・pro/・log/・houou/players/（ナビの AI 検索）。この版の印: houou/players/ の「選手を探す」に旧名「今里之彦」と打つと、候補に今の名前「今里邦彦」が出る（前は0件）
- マージ: 未（指示のとおり判断待ちで止まる。コードは cloudflare へ入れていない）
- issue: #752（開いたまま。段3〜4が残る）
- 判断が必要なこと:
  1. iPhone でプレビューを見てもらうページと操作: pro/compare/ で ①かなを打ち、変換しないまま候補の行を指で押す ②確定してから押す ③「変更」を押して候補を出し、Esc の代わりに欄の外を押す（元の選手に戻るか）④候補を出したまま欄の消すボタンを押す。ナビの AI 検索（pro/ で開く）で ⑤かなを打ち、変換しないまま候補の行を押す ⑥質問して答えのリンクを開き、「戻る」（欄の値が残るか。ヘッドレス Chromium では確かめられなかった）⑦変換中にキーボードを閉じる。houou/players/ で ⑧旧名「今里之彦」（docs/notes/houou-top.md の名寄せの記録にある旧名）で今の名前の候補が出るか
  2. 2回目のレビューの要修正（往復の上限を超えたので直していない）: pro/compare を `?a=` で開き、読み込みの前に a の欄へ打つと、読み込み後に a の欄が隠れ、状態の文に「該当する選手はいません」が出る（1回目のレビューの提案を取り入れた assets/pro.js の `candidates()` が、隠れた側に [] を返すため）。直し方の案: 隠れた側も読み込めなかったときと同じく、終わらない Promise を返して何も出さない（1行）。検査を1本足す。続きの指示で直してレビューを受けるかを決めてほしい
  3. 移して変わった動き（決定のうち）: pro/compare は、値の入った欄へ戻ったとき、次のキーを打つまで候補が出ない（前は focus で出し直した。部品は空欄のときだけ描く、league.js と同じ）。↑↓ は候補が開いているときだけ欄のカーソルを止める。ナビは候補を閉じるのが blur の 150ms 後から、フォーカスが欄と一覧の外へ移ったときに変わった
  4. 続きの本数: SUG-01 → SUG-02 → SUG-03（完了）→ SUG-04。#752 の段の続きとして数えると4本目（SUG-03 は完了で、判断待ちの続きではない）
  5. 1回目のレビューの提案（`PRO_OLDS`・`load_old_names` を scripts/lib/pro_search.py へ）は、変える範囲の外なので見送った（#752 にコメントで移した）
- 未確認の項目: ナビの「戻る」で欄の値が戻ること（実機の Safari の bfcache。ヘッドレス Chromium は bfcache に入らなかった。node の検査では pagehide → pageshow persisted で戻る）
- エラー: なし（1回目の dry_run が compare_ref の書き方〈`cloudflare`〉で失敗し、`origin/cloudflare` でやり直して success。ログ・決定の一部をシェルの引用符付き heredoc で書いた〈`$`・バッククォートは展開されない形。中身は読み直した〉）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9628bde1）: https://github.com/retroeater/mj-logs/tree/main/guide/9628bde1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

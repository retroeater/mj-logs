# CHAT-1211-SRV-35

- 着手日時: 2026-12-11
- 対象issue: #734
- ブランチ: work/1211-srv
- 着手時HEAD: 174a98368e（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：候補（サジェスト）の見た目を直し、共通のクラスの上書きを見張るテストを足す（プレビューで止まる）
Chat-Ref: CHAT-1211-SRV-35
マージ: 判断待ちで止まる
作業ブランチ: クラウドセッションで実行する。work/1211-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

## 目的

候補（サジェスト）の枠が結果のカードと同じ見た目になり、候補だと分からない（CHAT-1211-SRV-32 の (b)1〜4）。`style.css` の共通の規則を直して、「候補の枠・絞り込みの行・結果のカード」の3つが見分けられるようにする。あわせて、同じことが起きないよう、共通のクラスの上書きを見張るテスト（防ぐ案 P1）を足す。作業ブランチのプレビューまで作って止まり、マージは平野さんがプレビューを見た後にする。

### 決定（2026-12-11、平野さん）

- 候補の見た目は SRV が直す。SRV-32 の (b)1〜4（`.mj-houou-suggest`〈style.css 6089 付近〉・`.mj-log-suggest`〈7463 付近〉・↑↓で選んだ行の地〈6108 付近〉・`.mj-saikyo-n-suggest`）を1本の指示で直し、(b)5（`.mj-houou-search`・`.mj-houou-card`・`.mj-houou-player-photo`）は撮って確かめるだけにする（SRV-32 の判断1・案A）
- 直しの目標は「候補の枠・絞り込みの行・結果のカード」の3つが見分けられること（平野さんが live/ で、絞り込みの行「タイトル戦: 桜蕾戦　× 解除」を候補だと思って押したため）
- 防ぐ案 P1 を入れる（SRV-32 の判断10・案A）: style.css の上書きの節のセレクタが、節の頭の対象のページ（`.mj-race` など）に限られているかをテストで見る。docs/notes/self-review.md の観点に「共通のクラスを変えたら、そのクラスを使う全ページを撮る」を足す
- 部品を写したために生まれた動きの差（Esc・Enter・Tab など）は直さない（#752 で扱う）

### 前提（チャット側。平野さんの決定ではない）

- 知見 → 選んだ層 → 理由（docs/decisions/operations.md に、この指示の節として書く）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| houou/ 向けの上書き（2be5acc864、CHAT-1013-DSN-06）のセレクタに限定が無く、同じクラスを使う6ページの候補の影と枠が消えた。そのとき houou/ しか撮っていなかった（SRV-32 の不具合1） | 計算的: scripts/tests に、上書きの節のセレクタが節の頭の対象に限られているかの検査 | セレクタの限定は機械で見られる。書いた規則は読まれないことがある |
| 同上（撮る先の抜け） | ガイド文: docs/notes/self-review.md の観点に1行 | 撮る先は `grep` で出せるが、撮るかどうかはレビューの観点で足りる |

- 見た目の案（実物に合わせて変えてよい）: 候補の枠に枠線か影を戻し、結果のカードと地の色か角丸を変える。枠の頭に小見出し（「候補」など）を置く案も使ってよい。色は新しい見た目の変数で書く。live/ とナビの AI 検索は `--mj-race-*` を持たないので、変数の外で色を決める（SRV-32 の (b)1 の注）。明暗の両方でコントラストの決まり（docs/notes/design.md の段の表）を満たす
- P1 のテストは、今の style.css で当たる箇所（意図どおりの上書き〈SRV-32 の (b)6〉を含む）を洗い出し、意図どおりのものは許す一覧に入れてから入れる。許す一覧に入れた理由を1行ずつ書く
- 確かめ方（docs/instruction-template.md の入力の部品の行）: 候補を出す全ページ（live/・houou 系 players/・pro/・pro/compare・saikyo/players・saikyo/vs・title/ の最近見た選手・ナビの AI 検索・log/・calendar）を、明暗×390/1280 で、候補を出した状態・↑↓で選んだ状態・絞り込みをかけた状態で撮る。ひらがなで打った状態・指（touch）で選ぶ操作も試す
- 未マージの work/ ブランチとの重なり（要確認）: LVP の work/1211-lvp（live.js と候補の行の aria-label）、PRP の work/1204-prp-nenpyo と FCS の work/1210-fcs（style.css）。`style.min.css` だけがぶつかったときは docs/notes/branch-operations.md の解き方に従う
- 全ページの再生成は要らない見込み（style.css と style.min.css だけが変わる）。要るときは CLAUDE.md「判断・作業の原則」のとおり

## 手順

1. work/1211-srv を用意する。未マージの work/ ブランチのうち、style.css の同じ規則・候補の部品の JS を変えているものを表にする。直す4つの規則と、候補を出す全ページの一覧を実物で確かめ、前提と食い違えば止まる。
2. 見た目を直し、`style.min.css` を書き直す。P1 のテストと self-review.md の1行を足し、`python3 -m unittest discover -s scripts/tests` を回す。
3. 確かめる: (a) 前提の確かめ方のとおりに撮り、直す前と並べた表をログに書く (b) 候補を出さないページで、画面・印刷・計算済みスタイルが直す前と同じ（CHAT-1211-SRV-27 と同じ代表13ページ×明暗×390/1280 と印刷8ページ。ノイズは SRV-27 のログの既知のもの）(c) 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 3つが見分けられるか・コントラスト・上書きの限定・テストの許す一覧の理由・受け持ちの外の変更）。要修正が出たら、直さずに止まる。作業ブランチを push し、`## 報告` の「判断が必要なこと」に、平野さんに見てほしいプレビューのページと操作（live/ で「さくら」と打つ・タイトル戦で絞り込んでから打つ・pro/ で打つ、など。明暗の両方で）を書いて止まる。マージはしない。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない
- 直す規則・候補を出すページが前提と食い違う
- 未マージの work/ ブランチが、この指示で変える同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら、重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- ほかの系列の受け持ちの JS・生成スクリプトを変える必要が出た（変えずに止まる）
- (b) で、候補を出さないページにノイズ以外の違いが出た。レビューで要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直す前と後の表、P1 のテストの許す一覧と理由、プレビューで見てほしいページと操作を含める）
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-35.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。冒頭の雛形の行（Chat-Ref・マージ・作業ブランチ・片付け・貼る時機・共通手順）に欠けは無い
- 知見 → 選んだ層 → 理由 の表は指示文の「前提」にある（#492）
- work/1211-srv を origin/cloudflare 174a98368e に合わせた（ff のみ）。ログ先行の push は e59c09e51c。#734 に着手中のコメント（issuecomment-7615820932）

### 1. 重なり・直す規則・候補を出すページ

- 未マージの work/ のうち style.css を変えるもの:

| ブランチ | 変えるファイル | 候補の規則・候補の JS との重なり |
|---|---|---|
| work/1204-prp-nenpyo | style.css（5506 付近）・pro.js | 無い（別の箇所） |
| work/1210-fcs | league.js・style.css（3488・4992・7784 付近）・style.min.css | 無い（別の箇所） |
| work/1211-lvp | — | origin/cloudflare に入っていた |

- 直す4つの規則は実物どおり（`.mj-houou-suggest` 6089 付近・`.mj-log-suggest` 7463 付近・選んだ行の地 6108 付近・`.mj-saikyo-n-suggest`）。`.mj-houou-suggest` を出すのは generate_houou_pages（houou・jwrc・ouka・wrcr の players）・generate_live_pages・generate_pro_pages（pro/・pro/compare）・generate_title_pages（最近見た選手）・assets/nav.js（ナビの AI 検索）。log/ は `.mj-log-suggest`、saikyo/vs は `.mj-saikyo-n-suggest`。calendar は候補の枠を持たない（行だけ）。前提と食い違いなし

### 2. 直したもの（ee249c05f0）

- `.mj-houou-suggest`・`.mj-log-suggest`・`.mj-saikyo-n-suggest`: 強調色（`--mj-n-accent`）の1px の枠線と影（0 6px 16px rgba(0,0,0,.16)）。saikyo/vs は上に 8px あける
- ↑↓で選んだ行・hover: 地は `--mj-n-pressed` のまま、左に強調色の3px の帯（inset の影）
- style.min.css を build_style_min.py で書き直した
- scripts/tests/test_css_override_scope.py（P1）: 上書きの節（「新サイトのデザインの基本の形…」〜「新しいナビ」）の規則のうち、節の頭の印（`.mj-houou`・`.mj-houou-race`・`.mj-404`・`.mj-nav-new`・`.mj-race`・`:root`・`body`）を持たないセレクタを取り出し、節の外の代表12ページ（live/・title/・saikyo/vs・最強戦の年度の卓・wayhome・r/・rh_results）の HTML と読む JS（節の内のページも読む JS は除く）に出るクラスを当てるものを、許す一覧に無ければ落とす。許す一覧の古い項目も落とす
- docs/notes/self-review.md の観点に「共通のクラスを変えたら、そのクラスを使う全ページを撮る」
- docs/decisions/operations.md に知見→層→理由の表

### 3. テスト

- `python3 -m unittest discover -s scripts/tests`: 3103 件 OK（skipped=1）
- P1 が漏れを拾うかの確かめ: 節の末尾に一時的に `.mj-live-n-list { border: 0; }` を足すと `test_no_unlisted_leak` が `['.mj-live-n-list'] != []` で落ちた（戻した）。直す前の style.css でも通る（候補の規則は許す一覧に入るため）。このテストの効き目は、新しい漏れを拾うこと

### 4. 確かめ (a): 候補を出す全ページ（112枚ずつ、直す前 174a98368e と後をローカルで撮った）

14 の場面 × 明暗 × 390（isMobile・hasTouch）/1280 × 出した状態・ArrowDown の状態。ひらがな（さくら・かつまた）で打った。

| ページ（操作） | 直す前 | 直した後 |
|---|---|---|
| live/（「さくら」） | 候補の枠は白（暗は #1c1c1e）の地だけで枠・影が無く、下の結果のカードと同じ形。↑↓で選んだ行は #ececf0 の地だけで見えにくい | 強調色の枠と影で、結果のカードと別のものに見える。選んだ行に左の強調色の帯 |
| live/?taikai=ourai（絞り込みの後に「さくら」） | 地の上の絞り込みの行・候補・カードが似た見た目 | 候補だけ枠と影を持つ |
| houou・ouka の players（「かつまた」） | 同上（枠・影なし） | 枠・影・選んだ行の帯 |
| pro/・pro/?place=東京（「かつまた」） | 候補の1行が絞り込みの行「所属: 東京 × 解除」と並んで区別しにくい | 候補だけ枠と影。帯で選んだ行が分かる |
| pro/compare | 枠・影なし | 枠・影・帯 |
| saikyo/players | 枠・影なし | 枠・影・帯 |
| saikyo/vs（「勝又」） | 候補の1行が下の「注目の対戦カード」と同じ白い面 | 枠と影、上に 8px。↑↓の選択はもとから無い（Tab で移る） |
| title/（最近見た選手） | 枠・影なし | 枠・影・帯 |
| ナビの AI 検索（/・wayhome/） | 枠・影なし | 枠・影・帯（wayhome/ の全幅の差は枠の 1px で下が 2px 下がった分） |
| log/（「新宿」） | 枠・影なし | 枠・影。↑↓の選択はもとから無い（ボタンを Tab で移る） |
| calendar | 候補の枠を持たない | 画素まで同じ |

- 指（touch、iPhone 13 の模擬）で候補の先頭を押した（明暗）: live/ は ?player=櫻井勇馬 へ、pro/ は /pro/kenji.katsumata.17/ へ、houou/players は ?name=勝又健志 へ、log/ は ?station=新宿 へ、saikyo/vs は（「勝又」で）?name=勝又健志 へ進んだ。ページのエラーは無し
- saikyo/vs はひらがな「かつまた」で候補が0件。直す前も0件（この指示の範囲外。#752 の確かめの観点に当たる）

### 5. 確かめ (b): 候補を出さないページ（SRV-27 の代表13ページ×明暗×390/1280、印刷8ページ）

- 画面: 画素の違いは live/ 暗 390 の画面と全体の2枚（x16〜374・y207〜834 の 0.697%／0.557%、SRV-27 の既知のノイズと同じ範囲）と pro/ayumu.shikata.39/ 暗 1280 全体の 0.001%（既知のノイズ）だけ
- 計算済みスタイル: 違うのは、隠れている候補の枠そのもの（live/ の #live_suggest・log/ の #log_suggest・pro/ の #houou_suggest・title/ の #title_recent）の border だけで、各ページ1要素。ほかの要素とカスタムプロパティは一致
- 印刷8ページ: 画素まで一致、帯・隠し文字・余白などの数値も一致

### 6. 確かめ (c): サブエージェントのレビュー（1回）

要修正3件・提案3件。止まる条件（レビューで要修正）に当たったので、直さずに止まった。1・2 は実物で確かめた（`SCOPED` に `\bbody\b`、style.css 6042 の `.mj-houou-card-body` を assets/top_ask.js が使う。#555555/#ececf0 = 6.33:1、#aeaeb2/#2c2c2e = 6.30:1）。

| 指摘 | 扱い |
|---|---|
| 要修正1: テストの `\bbody\b` が `-body` を含むクラス名にも当たり、`.mj-houou-card-body`（節の中・限定なし、ナビの AI 検索で全ページに出る）が検査から抜ける（test_css_override_scope.py の SCOPED） | 直さずに止まった（判断1） |
| 要修正2: ↑↓・hover で選んだ行の地（`--mj-n-pressed`）の上の灰色の字が、今でも 7:1 を割る（明 6.33・暗 6.30・動画 6.17・r/ 5.95）。足したコメント「地を濃くすると 7:1 を割るため地は変えない」は事実と合わない（hover の地はもとから pressed） | 直さずに止まった（判断2） |
| 要修正3: 許す一覧の `.mj-houou-suggest-item.is-recent:has(.mj-houou-recent-badge)` の理由「houou/ 系と title/ で同じ」が誤り（badge を出すのは league.js・saikyo.js だけ）。`leaks()` がセレクタのクラスのどれか1つが外に出れば数えるため | 直さずに止まった（判断1） |
| 提案4: 許す一覧はセレクタだけを見て宣言を見ないので、`.mj-houou-suggest` に `border: 0` を書き戻す事故は再び通る | 判断1 に含めた |
| 提案5: `.mj-nav-new` は全ページに付く・内外で共有する JS は見ない・`:root`/`body` を含めば印ありになる、の上限を `簡略化:` で残す | 判断1 に含めた |
| 提案6: decisions の「直したもの」に style.css の3つの規則が無い | 直さずに止まった（続きの指示で直す） |

問題なしとされた点: 3つ（候補の枠・絞り込みの行・結果のカード）は見分けられる。枠線は 3:1 以上（紺 面 8.92・暗 8.07・動画 7.39・r/ 9.06）、左の帯も 3:1 以上。上書きの効く先は決定の目的どおり。受け持ちの外の変更は無い。

### 7. プレビュー

- 作業ブランチ ee249c05f0 の check-runs: Workers Builds: mj success・check success。プレビューの style.min.css に新しい規則（inset 3px の帯）が入っていることを確かめた（URL はターミナルへの最終報告にだけ書く）

## 報告

- 状態: 判断待ち（サブエージェントのレビューで要修正が出て、直さずに止まった） / 続き: CHAT-1211-SRV-36
- ブランチ: work/1211-srv
- ログ: docs/logs/CHAT-1211-SRV-35.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-srv
- 確認用URL: ターミナルへの最終報告に書いた（作業ブランチのプレビュー）
- マージ: 未（指示の「マージ: 判断待ちで止まる」のとおり）
- issue: #734 に状態をコメント
- 判断が必要なこと:
  1. P1 のテストの直し方（レビューの要修正1・3、提案4・5）。案A: `body` を要素名だけに当て（`.mj-houou-card-body` を許す一覧に足すか節の印で絞る）、`leaks()` をセレクタの全クラスが外に出るときだけ数える形にし、許す一覧の誤った1件を外し、上限を `簡略化:` で1行残す。案B: 案A に加え、許す一覧の候補の項目に宣言（border・box-shadow など）を固定して、変わったら落とす（今回の事故の再発をテストで止められる。項目ごとの手入れが増える）
  2. 選んだ行（↑↓・hover）の地の上の灰色の字が 7:1 を割る（明 6.33・暗 6.30。直す前から）。案A: 選んだ行の灰色の字だけ本文の色（`--mj-n-text`）に上げる。案B: 選んだ行の地を薄くする（明 #f2f2f7 程度。行の区切りとの差が減る）。どちらでも、足したコメントの「地を濃くすると割るため」は直す
  3. プレビューで見てほしいページと操作（明暗の両方で。iPhone で指で押す）: live/ で「さくら」と打つ／live/ でタイトル戦（例: 桜蕾戦）で絞り込んでから「さくら」と打ち、絞り込みの行と候補とカードが見分けられるか／pro/ で「かつまた」と打つ（所属で絞った後も）／houou/players/ で「かつまた」と打ち ↓ キー／title/ を開いて検索欄を押す（最近見た選手）／ナビの AI 検索で「かつまた」と打つ／log/ で「新宿」と打つ／saikyo/vs/ の左の欄で「勝又」と打つ
  4. saikyo/vs はひらがな「かつまた」で候補が0件（直す前も0件）。#752 の確かめの観点に入れるか
  5. ほかの指摘の答えの後、続きの指示で直してレビュー（差分だけ）を受け、マージする
- 未確認の項目: iPhone の実機での見え方・押し方（Code からは確かめられない。判断3 で平野さんに見てほしい）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 32375965）: https://github.com/retroeater/mj-logs/tree/main/guide/32375965

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/32375965/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/32375965/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/32375965/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/32375965/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/32375965/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/32375965/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c6f543a3.md

# CHAT-1218-GDV-17

- 着手日時: 2026-12-18
- 対象issue: #492
- ブランチ: work/1218-gdv
- 着手時HEAD: 5fa1068631

## 指示

【Claude作成】Claude Code 向け指示：文書レビュー（雛形と chat-side-operations.md の場面限定の項を chat-routines.md へ移し、handover.md の古い事実を直す。判断待ちで止まり、整理後の全文をログに貼る）
Chat-Ref: CHAT-1218-GDV-17
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-gdv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-gdv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
docs/notes/chat-routines.md「レビュー」の文書レビュー。2026-12-08 の整理（CHAT-1208-GDV-01）の後、ほかの系列の申送りなどで docs/instruction-template.md は警告域まで残り4バイト、docs/notes/chat-side-operations.md は純増の検知まで残り161バイトになった。場面限定の項を上限の無い docs/notes/chat-routines.md へ移して2文書に空きを作り、docs/handover.md の古い事実を直す。規則の中身は変えない（置き場所だけ変える）。整理後の全文をログに貼って判断待ちで止まり、チャット側が読み比べてからマージの指示を出す。

### 決定（2026-12-18、平野さん）
- 文書レビューを行う（SRV・BPR などの系列で広範囲に変更が入ったので整理する）
- 今回の範囲は案 A: 雛形と chat-side-operations.md の場面限定の項を移す。handover.md は古い事実を直す。CLAUDE.md は古い事実の確かめだけ。handover.md の6章「関連文書」の表を別の文書へ移す案 B と、雛形だけ直す案 C は採らない（6章の表は、この指示の結果を見てから別に決める）
- docs/instruction-template.md の整理の担当は GDV の系列（BPR のチャットからの伝言で受けた）

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由（チャット側の案。規則は足さず、置き場所を変えるだけ）:

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | 雛形と chat-side-operations.md に、毎回の指示では使わない場面限定の項が積もり、上限の手前まで来た。次に1行足す系列が警告で止まる | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」へ移す。上限のある2文書には「場面ごとに読む文書」の表の行で入口を残す） | 計算的センサー: 上限と純増の検知はもうあり、今回の整理はその警告への対応。推論的センサー: 受け手（Code）の手順ではなく、チャット側が指示を書く前に読む規則なので、チャット側の文書に置く。`.claude/rules/guide-docs.md` の「警告域に近づいたら、足す前に docs/notes/ へ移す」「場面限定の手順は docs/notes/ へ」のとおり |

- 今のサイズ（origin/cloudflare、チャット側が `wc -c` と項ごとの集計で測った。作業ブランチの上で測り直す。値の正は `.github/workflows/check-assets.yml`）:

  | 文書 | 今 | 警告域 | 上限 | 目安（整理後） |
  | --- | --- | --- | --- | --- |
  | docs/instruction-template.md | 12,284 | 12,288 | 14,336 | 10,500 以下 |
  | docs/notes/chat-side-operations.md | 23,391 | 25,600（純増の検知は 23,552） | 27,648 | 22,200 以下 |
  | docs/handover.md | 22,211 | 25,600 | 27,648 | 増やさない |
  | CLAUDE.md | 21,667 | 25,600 | 27,648 | 変えない見込み |

- 候補1: 雛形の前書き（コードブロックの前）から chat-routines.md へ移す項（冒頭の語で特定する。バイトは項ごとの実測）:

  | 項（冒頭） | バイト | 扱いの案 |
  | --- | --- | --- |
  | 「入力の部品（検索欄・候補・絞り込み）を作る・変える指示の確かめ方には…」 | 577 | 丸ごと移す |
  | 「「変更は docs のみ」「docs/logs のみ」と範囲を書くときは…」の後半（「ガイド文書の規則を変える・足す指示と、古い記述を…洗い出させる指示では…」以降の太字の2文） | 約730 | 後半だけ移す。前半（`docs/decisions/` も含めて書く）は雛形に残す。移す先に同じ趣旨の項（ガイド文に触れる指示・後始末の指示）があれば統合する |
  | 「作業ブランチで regenerate-page.yml を手動実行させる指示は…」 | 270 | 丸ごと移す |
  | 「挙動（生成物・判定・解析）を変える指示は、最初に受け入れ条件を検査にし…」 | 252 | 丸ごと移す（CHAT-1218-BPR-04 で足した項。規則は変えない） |
  | 「新しいページ・メニューを作る指示に公開を含めない…」 | 116 | 丸ごと移す |

  雛形に残すもの: 行の文面（作業ブランチ・片付け・貼る時機）、共通手順、追記の止まる条件の書き分け、数の報告、続きの指示、依存の書き方、報告の項目、最終報告、issue を変えない指示、運用ルールの変更の手順1、コードブロックの全部。前書きの「貼る時機」の項とコードブロックの中の括弧書き（「（「貼る時機」は結果〈…〉で書き…）」）が同じ趣旨なら、片方にまとめてよい（処理を対応表に書く）
- 候補2: chat-side-operations.md から chat-routines.md へ移す項:

  | 節 | 項（冒頭） | バイト |
  | --- | --- | --- |
  | 指示文の書き方・渡し方 | 「配った後の指示を直すときは、先に平野さんがもう貼ったかを確かめる。…」 | 394 |
  | 同上 | 「並行する指示の中で、ほかの実行中の指示の進み具合に触れない。…」 | 225 |
  | 同上 | 「後の実行の結果（毎朝の実行・別の指示）を見込みに使う指示は…」 | 199 |
  | 止まる条件と検証の指定 | 「止まる条件で数値の増減を見るときは…」 | 361 |
  | 同上 | 「ログの計測値や事実を issue に書かせるときは…」 | 268 |

  移さずに残すもの: 「平野さんの判断とマージの許可」の全部（マージの可否の例外を含む。ほぼ毎回の指示で使うため）、「書く前に実物で確かめる」の全部、「読み方」「作業ログの読み方」、既定モデルの項。残す項の文は、意味を変えずに語を縮めてよい（括弧の中の事例・経緯は docs/notes/handover-archive-2026.md「docs/notes/chat-side-operations.md から」へ）
- 入口の残し方: chat-side-operations.md「場面ごとに読む文書」の表の、chat-routines.md「指示の種類ごとの確かめ」を指す行の「場面」の欄に、移した項の場面（入力の部品を作る・変える、挙動を変える、新しいページを作る、regenerate-page.yml の手動実行、ガイド文の規則を変える・洗い出す・仕組みを外す、配った後の指示を直す、並行する指示、数値の増減の止まる条件、ログの値を issue に書かせる）を足す。行を増やさず既存の行に足す形を優先する。移した先の chat-routines.md には「docs/instruction-template.md から移した」「chat-side-operations.md から移した」と分かる添え書きを付ける（既にある「2026-11-13 に docs/instruction-template.md から移した」の項と同じ書き方）
- 候補3: docs/handover.md の古い事実（チャット側が REST と実物で見たもの。着手時に確かめ直す）:
  - 5章の表に #490 の行があるが、#490 は closed。同じ表の #475 の行の「読み違いは層2の規則で直す（#490）」と、6章の `docs/notes/live-page-design.md` の行の「残りは #490」も #490 を指す。#490 を閉じたときのコメントを読み、残りの行き先（別の issue・文書）があればそれに直し、無ければ行・括弧を外す
  - 「最終更新」が 2026-12-13 のままで、その後 2026-12-14 に変更が入っている。`.claude/rules/guide-docs.md` の「日付＋直近の変更3行以内」のとおり直す
  - 2章の表の「プラン」の行は「Cloudflare Pro（2026年9月9日〜）。$25/月」だけ。docs/decisions/cloudflare.md には Workers Paid（月 $5）への切り替えと継続の決定がある（要確認）。docs/decisions/cloudflare.md と docs/notes/cloudflare.md で確かめ、食い違っていれば事実に合わせて1行で直す。どちらが正か決められなければ直さずに「判断が必要なこと」に書く
  - 5章の表のほかの issue（#486・#550・#186・#408・#475・#388・#389・#365）は open だった。#550 は別の系列（ANL）が進めているので、行の説明が今の issue の本文と食い違っていないかだけ確かめ、食い違えば直す
  - 6章の表は移さない（行の中の古い事実だけ直す）
- CLAUDE.md は、閉じた issue を「これから」としている記述・無くなった仕組みを指す記述が無いかを確かめるだけ。見つけたら直さずに対応表と「判断が必要なこと」に書く（太字・規則の文は CHAT-1218-BPR-04 で直したばかりなので触らない）
- 未マージの work/ ブランチに、4文書・docs/notes/chat-routines.md・`.claude/rules/`・check-assets.yml・`scripts/tests/test_handover_notes_table.py` を変えているものは無かった（チャット側が `git diff --name-only origin/cloudflare...<ブランチ>` で見た。着手時に確かめ直す）
- 消してはならないもの（chat-routines.md「レビュー」の (d)）: 規則そのもの・issue 番号・止まる条件・決定の内容。移すときは文を写し、趣旨を変えない
- 変える範囲: CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/decisions/・docs/logs/（実際に変える見込みは docs/instruction-template.md・docs/notes/chat-side-operations.md・docs/notes/chat-routines.md・docs/handover.md・docs/notes/handover-archive-2026.md・docs/decisions/・docs/logs/）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#492 にほかのセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。4文書と docs/notes/chat-routines.md「指示の種類ごとの確かめ」の今の内容を読み、作業ブランチの上で4文書の `wc -c` を測って経過に書く。
2. 候補1〜3を前提のとおり処理する。対応表（候補 → 確かめた事実 → 処理〈移した先の節と、統合したならその相手〉）を経過に書く。候補に無いもので、同じ趣旨の重複・古い事実を見つけたら、同じ考え方で直してよい（対応表に書く）。規則の中身を変える必要が出たものは直さずに「判断が必要なこと」に書く。
3. 作業ブランチへ push し、check-assets の結果（サイズと純増の検知の出力の行）と Python のテスト（`test_handover_notes_table.py` を含む）の結果を経過に書く。整理後の docs/instruction-template.md・docs/notes/chat-side-operations.md・docs/handover.md の全文と、docs/notes/chat-routines.md・docs/notes/handover-archive-2026.md の変えた節の全文をログの経過に貼る（引用の中の \`\`\` はログが崩れない書き方にする）。整理の前後のサイズの表を報告に書き、マージせずに判断待ちで止まる。

## 止まる条件
- 0章の確認が一致しない
- 同じ論点の open issue がある、#492 にほかのセッションの着手中のコメントがある
- 移す先（chat-routines.md）の今の記述が、移す項と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・統合してよい。処理を対応表に書く）
- 整理後に、docs/instruction-template.md か docs/notes/chat-side-operations.md が警告域を超える、または chat-side-operations.md が純増の検知に当たる（どの項を残したために超えたかを報告に書く）
- 範囲の外（スクリプト・hook・ワークフロー・`.claude/rules/`）の食い違いは直さずに報告か issue に書く（マージはこの指示では行わない）
- 未マージの work/ ブランチが、変えるファイルの同じ項・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる項だけ外して進め、外したものと理由を報告に書く）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（この指示ではマージしない。ログと決定の扱いは CLAUDE.md「作業ログ」のとおり）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-GDV-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾の行は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 同じ Chat-Ref のコミット: `git log --all --grep="CHAT-1218-GDV-17"` で0件。GDV は 1208 の続きの系列（最初の指示ではないため `XXX` の重複確認は対象外）
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行あり（欠けなし）
- 起動時の CLAUDE.md: `git log HEAD..origin/cloudflare -- CLAUDE.md` は0件（古くない）
- 作業ブランチ: origin/work/1218-gdv はローカル・リモートとも無し。`git checkout -b work/1218-gdv origin/cloudflare`（5fa1068631）
- #492: open。最後のコメントは CHAT-1208-GDV-15 の完了（2026-12-08）。ほかのセッションの着手中のコメントは無し

## 報告

- 状態: 対応中
- ブランチ: work/1218-gdv
- ログ: https://github.com/retroeater/mj/blob/work/1218-gdv/docs/logs/CHAT-1218-GDV-17.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-gdv
- 確認用URL: なし
- マージ: 未
- issue: #492
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5fa10686）: https://github.com/retroeater/mj-logs/tree/main/guide/5fa10686

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5fa10686.md

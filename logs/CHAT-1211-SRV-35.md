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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 174a9836）: https://github.com/retroeater/mj-logs/tree/main/guide/174a9836

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

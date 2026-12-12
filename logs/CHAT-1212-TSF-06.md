# CHAT-1212-TSF-06

- 着手日時: 2026-12-12
- 対象issue: #734
- ブランチ: work/1212-tsf
- 着手時HEAD: b17c14ddf9

## 指示

【Claude作成】Claude Code 向け指示：title/ の検索の直し（TSF-04）の続き。読み・ローマ字を前方一致にし、名前もひらがなに寄せて当てる（プレビューで止まる） Chat-Ref: CHAT-1212-TSF-06 マージ: 判断待ちで止まる 作業ブランチ: クラウドセッションで実行する。未マージの work/1212-tsf を続けて使う（CHAT-1212-TSF-04 の判断待ちの続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 貼る時機: いつでも（CHAT-1212-TSF-04 のセッションに続けて貼る。TSF-05 とは別のセッション） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-tsf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-tsf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1212-TSF-04（判断待ち）の「判断が必要なこと」に答えをもらったので、それを入れる。マージの可否は、この版のプレビューを平野さんが iPhone で見てから決める。
決定（2026-12-12、平野さん）

* 読み・ローマ字は、姓または名の頭から当たるときだけ結果に出す（前方一致、案A、22:40）。pro/ の当て方を確かめ、違うときはその差を報告に書く（pro/ は直さない）
* 上限は仮置きのまま 50人、ボタンは最強戦の対戦ページと同じ部品・文面「もっと見る」（残りの人数は出さない）（案A、22:41）。TSF-04 の決定の例「さらに N 人を表示」はこれで置き換える
* pro/ と同じく、名前もひらがなに寄せて当てる（カタカナ名の選手をひらがなで探せるようにする）。前方一致はこれにも掛ける（案A、22:41）
* 読みの無い選手（名簿の外の選手。TSF-04 の報告では583人中285人）は今回はこのまま入れ、読みは名前かなの調べもの（#628、系列 RSC）に足してもらう（案A、22:42）
* マージはプレビューを見てから決める（2026-12-12 19:24 の決定のまま）

前提（チャット側。平野さんの決定ではない）

* チャット側が PC の Chrome でプレビュー（TSF-04 の版）を見た: 「ishikawa」で 西川淳（nishikawa の途中に一致）が 石川正明・石川遼 より先に出る／「W」でローマ字に w を含む選手（沢崎誠 など）、「リ」で読みに「り」を含む選手が大勢出る。前方一致でこれが消えることを確かめる
* チャット側の判断: `scripts/generate_ask_data.py` の title/search.json の行の形のコメント（4つのまま）を今の形に直す（動きは変えない）
* 「姓または名の頭」は、読み・ローマ字の姓と名の区切りが search.json にあるときはそれで、無ければ読み全体の頭として扱う（（要確認）。実物に合わせてよく、合わせた形は報告に書く）。漢字の名前・期・大会名・年の当て方（今の部分一致）は変えない
* CHAT-1212-TSF-05（別のセッション）が docs/decisions/title.md の末尾に TSF-03 の決定を足して cloudflare へ入れる。取り込みでこの指示の追記と隣り合ったら、両方を残して解く

手順

1. CHAT-1212-TSF-04 のログの `## 報告` を読み、状態が「判断待ち」で、判断が必要なことが上の決定の件とマージの可否であることを確かめる（食い違えば止まる）。TSF-04 のログの状態の末尾に `/ 続き: CHAT-1212-TSF-06` を足す。
2. 直す。読み・ローマ字を前方一致に、名前をひらがなに寄せて当てる形にし、コメントを直す。テストを足し（「ishikawa」で 西川淳 が出ない、「ぽろり」で当たる、1文字の「W」「リ」で読み・ローマ字だけで当たる人が出ない、など）、確かめる対象を外すと落ちることを確かめる。docs/decisions/title.md と docs/notes/title-pages.md を直す。#628 に、title/ の検索で読みの無い選手（名簿の外）がいることと人数（名前の一覧は書かない）を、このログの節を指してコメントする（本文・状態・ラベルは変えない）。
3. 確かめる。プレビューで次を確かめ、撮った幅とページを報告に書く：「ishikawa」「いしかわ」「しらとり」「ぽろり」「W」「リ」「し」「2」で当たる人数を TSF-04 の版と並べた表（増減の理由を添える）／pro/ の検索で同じ語を打ったときの人数を並べた表／上限と「もっと見る」が TSF-04 の版と同じに動くこと。iPhone で平野さんに見てもらう操作（TSF-04 の①〜④に、この版の直しの確かめを足したもの）を「判断が必要なこと」に書く。#734 に判断待ちのコメントを書く（本文・状態・ラベルは変えない）。

止まる条件

* 手順1の前提が食い違う
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 未マージの work/ ブランチ（work/1212-tsf を除く）が title.js・title/ の生成・title/ のテストの同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 差分が title/ の入口の動き（title.js・その CSS）・title/ の生成と search.json・`scripts/generate_ask_data.py` のコメント・テスト・docs（docs/decisions/ を含む）の外に出る必要がある
* 漢字の名前・期・大会名・年で探したときの結果が、TSF-04 の版と1件でも違う
* テストが通らない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-TSF-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1212-tsf
- ログ: https://github.com/retroeater/mj/blob/work/1212-tsf/docs/logs/CHAT-1212-TSF-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1212-tsf
- 確認用URL: なし
- マージ: 未
- issue: #734
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dd31f346）: https://github.com/retroeater/mj-logs/tree/main/guide/dd31f346

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e79fc99b.md

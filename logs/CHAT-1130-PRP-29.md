# CHAT-1130-PRP-29

- 着手日時: 2026-11-30
- 対象issue: #641・#654
- ブランチ: work/1130-prp-pre
- 着手時HEAD: 08282f89b

## 指示

【Claude作成】Claude Code 向け指示：AI 検索に、pro/ の個別ページから選手名を渡す仕組み・個別ページの例文・ローマ字の名前での検索を足し、プレビューで止まる Chat-Ref: CHAT-1130-PRP-29 マージ: 判断待ちで止まる（平野さんがプレビューを見てから、別の指示でマージする。公開の前に入れる変更を同じブランチに重ねてから、まとめて確認する） 貼る時機: CHAT-1130-PRP-26 の完了または判断待ちの後（0章で確かめる。同じブランチを続けて使うため。新しいセッションを推奨） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1130-prp-pre を続けて使う（公開の前に入れる変更を1つのプレビューでまとめて確かめるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページ・データだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1130-PRP-26 のログの `## 報告` を読み、状態が完了か判断待ちで、PRP-26 の変更が origin/work/1130-prp-pre にあることを確かめる（無ければ何もせず止まる）。PRP-26 のログの状態の末尾に `/ 続き: CHAT-1130-PRP-29` を足して push する。

目的
CHAT-1130-PRP-28 は、貼る前に差し替えたため欠番（AIC のチャットの返事を受けて、確かめ方と注意を直した。中身の決定は同じ）。
共通ナビの AI 検索（`workers/ask/`・`assets/nav.js`・`assets/top_ask.js`）を、pro/ の個別ページで使いやすくする（CHAT-1130-PRP-21 のレビューの表の T3・K4・K5・K8）。pro/ は未公開のまま。選手のカードの行き先を pro/ にする変更（K1・K2・K3）は、公開のブランチの側で別に行うので、この指示ではしない。
決定（2026-11-30、平野さん）

* T3・K4: 個別ページから AI 検索へ、そのページの選手名を文脈として渡す仕組みを、公開の前に作る
* 使い方（質問43）: 質問に選手名が無いときだけ、ページの選手について答える。例: 白鳥翔のページで「決勝に出たのは何回？」→ 白鳥翔について5大会をまたいで答える。同じページで「佐々木寿人の成績は？」→ 質問にある佐々木寿人について答える（ページの選手は使わない）。同じページで「現鳳凰位は？」→ ふつうに答える（選手の質問でなければ使わない）
* K5: 個別ページの入力欄の例文は「例：決勝に出たのは何回？」にする（実名は入れない。「次の対局は？」は画面を見れば分かるので使わない）。pro/ のトップの例文は今のまま
* K8: AI 検索が、ローマ字の名前でも選手を引けるようにする
* AI 検索の部品（`workers/ask/`）は AIC の持ち場だが、この変更は PRP が作る（AIC には伝言済み。AIC に未マージの作業・近く入れる予定は無いとの返事）

前提（チャット側。平野さんの決定ではない）

* 今の形（チャット側が 2026-11-30 に origin/cloudflare の `docs/notes/ask-worker.md` で読んだ範囲。要確認）: 画面は横断（`contest: "all"`）と、開いているページの大会の id の `context` を送る。pro/ は `context` 無し。Worker は大会の id 以外の `context` を 400 にする。名前の決め方は 完全一致 → 別名 → 正規化して一致（読みも見る）→ 部分一致
* 選手名の渡し方（引数の名前・形）は Code が決める。条件: 大会の `context` の意味は変えない／渡す値は在籍者の名前か slug で、Worker が持つ名簿に無い値は黙って無視する（400 にしない。ページが古いときに欄が使えなくならないように）／画面から渡された文字列を Claude への指示にそのまま連結しない（名簿で引けたときだけ、名簿の側の名前を使う）
* 「選手の質問かどうか」「質問に別の選手名があるか」の判定は、今の1回目の判定（型と引数）に寄せる。期待どおりに分かれないときは止めて報告する
* 記録（質問のログ・週次の書き出しのブック）の形は変えない。ページの選手を使ったことを残す必要があれば、今ある欄で足りる形を探し、足りなければ足さずに報告する
* ローマ字は、pro/ の個別ページの slug（`pro/search.json`、`<名>.<姓>.<入会期>` の形。要確認）から取れる見込み。「Sho Shiratori」「Shiratori Sho」の両方の順、大文字小文字・空白の有無を問わず引けるようにする。同じローマ字の人が複数いるときは、今の「候補を並べて聞き直す」動きに乗せる。slug から取れない・足りないときは、足りない人数と例を書いて止まる
* 例文は pro/ の個別ページ（`/pro/<slug>/`）のパスだけで変える
* AIC の返事（2026-11-30）で知らされた注意。正は `docs/notes/ask-worker.md`「運用の学び」で、食い違えば文書に従う:
   * Claude への指示の文に、実データの数・期・名前の例を入れない（指示の文を調べる検査が `workers/ask/test/` にある。ローマ字の名前の例を指示に足すときも当たる）
   * Worker はプレビューを持たず、本物の Claude の答えはマージ後に初めて見える。この指示では本物の答えは確かめない（マージの指示で、本番で確かめ、外れたら revert する。本番の確かめは同じ接続元から1日10問まで）
   * player の答えの最初の文はプログラムが書く（`playerLead()`）。ページの選手を文脈として使うときも、この道を通す。事実を Claude に新しく書かせる箇所を増やさない
   * Claude の判断を作り物で決め打ちする検査は、判断した場合としなかった場合の両方を入れる
   * 持ち越しの一覧に「context の大会と違う大会の期を聞かれたとき」がある。選手の文脈でも同じ形（文脈と違う選手・大会を聞かれたとき）をテストに入れる
   * 画面（`assets/top_ask.js`・`assets/nav.js`）は TOP 系列の受け持ち。この指示で変えるのは、選手名を送る部分と個別ページの例文だけ（TOP へはチャット側が伝言する）。それより広く画面を変える必要が出たら、変えずに報告する
* 本番（ryoei.pro）へのリクエストは20件まで、1分に10件以下（CLAUDE.md）。この指示では本番の AI 検索に質問を送らない

手順

1. `docs/notes/ask-worker.md` と `workers/ask/` を読み、今の `context` の流れ・名前の決め方・記録の形を表にする。未マージの work/ ブランチに `workers/ask/`・`assets/nav.js`・`assets/top_ask.js`・`scripts/generate_ask_data*.py` を変えているものが無いか確かめる
2. 選手名の文脈・例文・ローマ字を入れ、検査を足す（`workers/ask/test/`・`scripts/tests/`。上の決定の3つの例、名簿に無い値を渡したとき、ローマ字の両方の順・同じローマ字が複数の人。足した検査は修正前のコードで失敗することを確かめる）。データを作り直す必要があれば `regenerate-page.yml` で作業ブランチに作り直す
3. 確かめ: `python3 -m unittest discover -s scripts/tests` と `node --test 'workers/ask/test/*.test.mjs'`。本物の Claude の答えは確かめない。代わりに、マージの後に本番で聞く質問の表（10問以内。個別ページで「決勝に出たのは何回？」〈決勝の経験がある選手と無い選手を1人ずつ〉、個別ページで別の選手名の質問、個別ページで「現鳳凰位は？」、大会のページ〈houou/〉で今までどおりの質問を2つ、ローマ字の名前の質問を両方の順で）と、それぞれの期待する答えの形・外れと判定する条件を `## 報告` に書く。プレビューでは画面の側だけを見る: 個別ページの例文、送る要求の中身（選手名が入ること。pro/ のトップ・ほかのページでは入らないこと）、今の本番の Worker が新しい要求をどう返すか（エラーになるなら、その旨と、マージの順番の注意を書く）。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。上の「決定」を docs/decisions/houou.md の AI 検索の節（pros.md から参照）に足し、`docs/notes/ask-worker.md` を今の形に直す。#654 にコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 0章の確かめで、PRP-26 の変更が作業ブランチに無い
* 上の決定の3つの例が、作り物の Claude の判断を使った検査で期待どおりに分かれる形に作れない（直せる範囲は直してよい。直せなければ止まる）
* 大会のページ・トップからの今までの質問の答えが変わる（既存のテストが落ちる、または上の確かめで今までと違う答えになる）
* 記録の形（ログ・ブックの列）を変えないと作れない
* 画面から渡された文字列を、名簿で引かずに Claude へ渡す形になる
* 未マージの work/ ブランチ（work/1101-prp-pub を除く）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* この指示では `cloudflare` へマージしない。Worker を手で本番にデプロイしない（CLAUDE.md「禁止事項」）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューの URL はターミナルにだけ書く。報告に、マージの後に本番で聞く質問の表を書く
* マージは冒頭の「マージ:」の行のとおり（しない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-29.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1130-prp-pre
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-pre/docs/logs/CHAT-1130-PRP-29.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-pre
- 確認用URL: 作業中
- マージ: 未（判断待ち）
- issue: #641・#654
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj eab4a32d）: https://github.com/retroeater/mj-logs/tree/main/guide/eab4a32d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d5676a12.md

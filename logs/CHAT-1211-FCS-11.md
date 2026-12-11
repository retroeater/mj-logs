# CHAT-1211-FCS-11

- 着手日時: 2026-12-11
- 対象issue: #376
- ブランチ: work/1210-fcs
- 着手時HEAD: 8d8d90c6f2

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測（houou/forecast/）の字を決め、確率の端と列の幅を直し、マージ前に消すものを消す Chat-Ref: CHAT-1211-FCS-11 マージ: 判断待ちで止まる 貼る時機: いつでも（CHAT-1211-FCS-10 は判断待ち。この指示はその回答） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1210-fcs を続けて使う（CHAT-1210-FCS-01〜CHAT-1211-FCS-10 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1211-FCS-10 の判断待ちへの平野さんの回答を入れる。字の組み合わせを決め、確率の端の表示と列の幅を直す。字の比較の切り替えと一時的な取り込みの job を消し、マージできる形にしてプレビューで止まる。
決定（2026-12-11、平野さん）

* 累計・昇級・降級の字は、プレビューの字の比較で選んだ組み合わせにする: 累計は 16px・今の字体（ヒラギノ系・等幅の数字）・普通・標準色。昇級・降級は 16px（累計と同じ）・今の字体・普通・帯の色（FCS-10 のおすすめ「2 累計と同じ大きさ」と同じ）
* 確率が本当に 0% のときも「<1%」、本当に 100% のときも「>99%」と出す（0% と 100% は出さない。FCS-10 の決定の境〈1.0% 未満・99.0% 超〉はそのまま）
* 累計・昇級・降級の列の間はもう少しだけ詰めてよい。または、名前の長さで大半の選手が収まるところまで名前の列を縮めてよい。この表に出てこない選手の名前の長さは気にしなくてよい
* FCS-10 の仮置き64〜68 は今のまま（変える指定なし）

前提（チャット側。平野さんの決定ではない）

* 列の幅（案）: 幅 360px で、昇降級予測のデータ（過去の期と進行中の期）に出てくる選手の名前の大半が1行に収まるようにする。名前の文字数の分布（何文字の選手が何人か）をデータから数えてログに表で書き、何文字までを1行に収めるか（目安: 95% 以上）を決めて仮置きにする。列の間を詰めるか名前の列を縮めるかは Code が選び、理由をログに書く。Code の環境にはヒラギノが無く、字の幅が平野さんの端末（iPhone）と違うことを報告に書く
* 字の比較の切り替え（`assets/houou_forecast_compare.js` など、FCS-10 の報告の「マージの前に消すもの」に挙げたもの）を消す
* 一時的な取り込みの job（`.github/workflows/regenerate-page.yml` の入力 `houou_import`・`houou_import_mode` と job `houou_import`、`regenerate` の `needs` と `if` の一部。FCS-08 の報告の「マージの前に消すもの」）を消す。以後の取り込みは `import-houou-ampai.yml`（cloudflare に入ってから起動できる）。`.claude/rules/workflows.md` を読み、変えた `regenerate-page.yml` は作業ブランチで手動実行して確かめる
* 消した後、マージの前に残っているものが無いかを、「一時的」「マージの前に消す」の語で `git grep` して確かめ、結果をログに書く
* `style.css` を変えたら `python3 scripts/build_style_min.py` で `style.min.css` を書き直し、別のコミットにする

手順

1. CHAT-1211-FCS-10 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-FCS-11` を足す。#376 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 上の決定と前提の案で、生成・JS・CSS・テスト・docs を直し、字の比較の切り替えと一時的な取り込みの job を消す。仮置きにしたことは `## 経過` に1行ずつ書く
3. 作業ブランチの ref で `regenerate-page.yml` を手動実行し（スプレッドシートを読み書きする実行〈ほかのセッションの分を含む〉が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる）、プレビューで第43期後期 C2 第4節・第43期前期 B1 第3節と第5節・第42期 A1 第10節を、360px と PC の幅、ライトとダークで確かめてログに書く（名前が2行になった選手の数を表ごとに書く。名前は書かない）。マージの指示を作るために、マージで本番に出る変更（公開済みのページ〈順位変動・検索欄・個人成績など〉に効くもの）を一覧にして報告に書く。#376 に、確認用 URL を書かずに、直したことの一覧を引用したコメントを書く（本文・状態・ラベルは変えない）

止まる条件

* #376 が closed、または他のセッションの着手中のコメントがある
* 昇級・降級の確率（1万分率の値）と予想ボーダーの値が、FCS-10 の版から変わった（表示だけを変える指示のため。第43期後期 C2 第4節と第43期前期 B1 第3節で確かめる）
* 一時的な取り込みの job を消した `regenerate-page.yml` の手動実行が失敗した
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う。`style.min.css` だけの衝突は cloudflare 側を採って書き直す）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（新しい仮置きの一覧、マージで本番に出る変更の一覧、プレビューで平野さんに見てほしいことを「判断が必要なこと」に書く）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる。ドキュメントのみの変更はこの限りでない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-FCS-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b668db4d）: https://github.com/retroeater/mj-logs/tree/main/guide/b668db4d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b668db4d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b668db4d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b668db4d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b668db4d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b668db4d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b668db4d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

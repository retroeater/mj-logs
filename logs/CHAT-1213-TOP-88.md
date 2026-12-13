# CHAT-1213-TOP-88

- 着手日時: 2026-12-13
- 対象issue: #417
- ブランチ: work/1213-top
- 着手時HEAD: b6989f55ea

## 指示

【Claude作成】Claude Code 向け指示：sticky の帯のページで ≡ を押すとページが動く不具合を直し、#417 の直しと合わせてプレビューで止まる Chat-Ref: CHAT-1213-TOP-88 マージ: 判断待ちで止まる（全ページに効く CSS・JS を変えるため。チャット側がプレビューを見てから、マージの可否を平野さんに単独で伺う） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1213-top を続けて使う（CHAT-1213-TOP-87 の成績の2ページの直し da341466e3 の上に重ねるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-TOP-87 のレビューで見つかった不具合（帯が sticky のページで、送った状態で帯の ≡ を押す・閉じるとページが半画面ぶん上へ動く）を、sticky の全ページで直す。そのうえで #417 の直し（成績の2ページを sticky に）とレビューの提案4件を仕上げ、プレビューで止まる。
決定（2026-12-13、平野さん）

* 案 (a): 帯のボタンへフォーカスが移ってもページが動かない直しを先に入れ、そのうえで成績の2ページを sticky に替える差分をマージする（そのまま入れる案 (b)・2ページを fixed のままにする案 (c) は採らない）
* 以前の決定: #417 は案C（成績の2ページだけ sticky に替え、「追随させないのが基本。暗い地の動画のページだけ sticky」を docs/notes/design.md に書く。CHAT-1213-TOP-87 の「決定」節）

前提（チャット側。平野さんの決定ではない）

* CHAT-1213-TOP-87 の `## 報告`（チャット側が mj-logs で読んだ）: 作業ブランチに da341466e3。不具合の再現は成績詳細（スマホ 390×844: scrollY 1500 → ≡ を押して 1078 → 閉じて 656。本番の fixed は 1500 のまま）と、本番の既存の sticky のページ（/live/houou/39/f.html で同じ値）。見立ては `html` の `scroll-padding-top: 48px` と sticky の帯の組み合わせ（帯のボタンが上端 48px の範囲にあり、フォーカスが移ると送り直される）。直し方は調べが要る
* 未マージの work/ との重なり（2026-12-13 20:22、チャット側が未マージの各ブランチの親が1つのコミットの変更ファイルを REST で確かめた）: `style.css` を work/1204-prp-nenpyo・work/1212-fcs-pub・work/1213-srv・work/1213-sug が、`style.min.css` を work/1212-fcs-pub・work/1213-srv・work/1213-sug が変えている。`assets/nav.js`・`navbar.js`・`docs/notes/design.md` を変えているものは無い。着手時に確かめ直し、`style.css` は変える規則の行が重ならないかを見る
* 直しの候補（Code が調べて選ぶ。選んだ理由をログに書く）: `scroll-padding-top` を帯の外に効かせる持ち方に替える、帯のボタンのフォーカスで送りが起きないよう `assets/nav.js` で `focus({preventScroll: true})` にする、など。ページ内リンクで飛んだ先が帯の下に隠れないこと（`scroll-padding-top` を入れた理由）は保つ
* レビューの提案4件（CHAT-1213-TOP-87 のログ。「固定」の古い記述・足した検査の見落とし・幅 320px で表がはみ出すときの帯・`簡略化:` の文言）はこの指示で直す。中身はログで確かめる
* チャット側の判断（CHAT-1213-TOP-87 の「判断が必要なこと」への答え）: 案 (a)（上の決定）。レビューの提案4件はこの指示で直す

手順

1. CHAT-1213-TOP-87 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1213-TOP-88` を足し、「判断が必要なこと」を「なし（回答: 案 (a)。レビューの提案4件は CHAT-1213-TOP-88 で直す）」に直す。不具合を、成績詳細（作業ブランチ）と本番の sticky のページ（番組の各話・live/ のまとめ単位・saikyo/ の卓から1つずつ）で再現し、原因を確かめる
2. 直しを入れる。成績の2ページと sticky の各系統のページで、送った状態（scrollY 1500 ほど）から ≡ を押す・閉じる・Tab で帯のボタンを移るときに scrollY が変わらないことを、PC（1280px）とスマホ（390px）で計る。あわせて、ページ内リンクで飛んだ先・表の見出し行・Tab で移したフォーカスが帯の下に隠れないこと、relative のページの動きが変わらないことを計る。足した動きには検査を1本残す（`scripts/tests/js/` か Playwright の計測の手順。どちらにしたかをログに書く）
3. レビューの提案4件を直す。テストを回し、全ページの再生成で中身が変わるページを確かめる。差分のレビュー（docs/notes/self-review.md）の後、判断待ちで止まる。プレビュー（Workers Builds の別名 URL）で、チャット側が見るページの URL（成績・成績詳細・番組の各話・live/ のまとめ単位・saikyo/ の卓・relative の代表ページ）と、この版で見えるはずの印をターミナルへの最終報告に書く

止まる条件

* 前提が食い違う（不具合が再現しない・原因が見立てと違って直しの範囲が大きく広がる、#417 が Open でない、他セッションの着手中コメントがある 等）: 原因と範囲を報告して止まる
* 直しが、sticky の帯の動きのほかに及ぶ（relative のページの見た目・動きが変わる）
* `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突〈生成物など〉はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-88.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態:
- ブランチ:
- ログ:
- 比較URL:
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5e1e15c7）: https://github.com/retroeater/mj-logs/tree/main/guide/5e1e15c7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5e1e15c7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5e1e15c7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5e1e15c7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5e1e15c7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5e1e15c7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5e1e15c7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md

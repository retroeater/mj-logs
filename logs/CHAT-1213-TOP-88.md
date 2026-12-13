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

- 着手前の確認: 同じ Chat-Ref のコミット 0 件。#417 は open（「状況: 保留」）、他セッションの着手中コメントなし。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。`origin/cloudflare` を取り込んだ（衝突なし）。#417 に着手コメント 7671336363
- 手順1: CHAT-1213-TOP-87 のログの `## 報告` を直した（状態に「/ 続き: CHAT-1213-TOP-88」、判断が必要なことを「なし（回答: 案 (a)…）」）
- 再現（直す前。Playwright、PC 1280×800・スマホ 390×844、`scrollTo(0, 1500)` から。UA に `mj-internal`）:

  | ページ | 帯 | ≡ を押す → Esc | Tab で質問 → ≡ → Shift+Tab でロゴ |
  | --- | --- | --- | --- |
  | 本番 /live/houou/39/f.html PC | sticky | 1500 → 1100 → 700 | 1100 → 700 → 300 |
  | 同 スマホ | sticky | 1500 → 1078 → 656 | 1078 → 656 → 234 |
  | 本番 /saikyo/2026/20260816-s1-a.html PC / スマホ | sticky | live と同じ値 | live と同じ値 |
  | 本番 /wayhome/（番組の一覧）PC | sticky | 1500 → 1069 → 638 | 1069 → 638 → 207 |
  | 同 スマホ | sticky | 1500 → 1047 → 594 | 1047 → 594 → 141 |
  | 本番 /rh_results_detail.html PC / スマホ | fixed | 1500 → 1500 → 1500 | 動かない |
  | ローカル（da341466e3）/rh_results_detail.html スマホ | sticky | 1500 → 1078 → 656 | 1078 → 656 |

  番組の各話（/wayhome/0OPca1Bl5xk.html）は本文が短く、スマホで 61px しか送れない（61 → 0。同じ原因）。各話で 1500 まで送れるページは無いので、番組は一覧で計った
- 原因（見立てどおり。切り分け）: 帯のボタンへ `focus()` するだけで動く（`#mj_nav_menu.focus()` で 1500 → 1078）。`assets/nav.js` を読ませずに ≡ を押しても動く（クリックのフォーカス）。Tab でも動く。`html` の `scroll-padding-top` を 0 にすると動かない。帯は `scroll-padding-top` の範囲（上端 48px。番組の一覧は帯 + 固定バーで 100px 前後）に重なって居るので、フォーカスの送りが帯の中の要素を「隠れている」と判定し、画面の中ほどへ出そうと送る。帯は sticky で付いてくるので、フォーカスのたびに半画面ずつ上がる
- 直しの候補と選んだもの:

  | 候補 | 計った結果（スマホ、1500 から） | 判断 |
  | --- | --- | --- |
  | A: `scroll-padding-top` をやめ、`:target`・`:focus` に `scroll-margin-top` | ≡ を押す 1500、Esc 1454、Tab 1454 → 1408（まだ動く） | 採らない。動きが残り、飛び先・Tab のフォーカスが隠れない仕組み（`scroll-padding-top`）を全系統で作り直すことになる |
  | `assets/nav.js` の `focus({ preventScroll: true })` | nav.js を読ませなくても、クリックと Tab で動く | 採らない。nav.js が呼ぶ `focus()` より前に、ブラウザのフォーカスで動く |
  | B2: 帯の中の要素に `scroll-margin-bottom: 100vh` | 動かない | 採らない。「領域が画面をまたぐと送らない」という実装の動きに頼る |
  | **B: 帯の中の要素（a・button）の送りの判定の領域を、`scroll-margin-top`（負）と `scroll-margin-bottom`（正）で `scroll-padding-top` のいちばん大きい値ぶん下へずらす** | 動かない（48px だと番組の一覧〈100px〉で足りず、帯 + 固定バーの値にした） | **採る**。領域が `scroll-padding-top` の内側に収まり「見えている」になる。`scroll-padding-top` は変えないので、飛び先・表の見出し行・Tab のフォーカスが隠れない仕組みはそのまま。CSS の1規則で、sticky の帯にだけ付く（relative の帯の計算値は 0px のまま） |

- 直し（11a6bb3afa）: `style.css` に `:is(body.mj-table-page, body:has(.mj-video-page)) nav.mj-nav-band :is(a, button)` の規則を足した（`style.min.css` を作り直した）。`assets/nav.js`・`navbar.js` は変えていない
- 検査（どちらにしたか）: 動きは `scripts/tests/js/` の `fake_dom.js` では再現できない（送りの判定はブラウザのレイアウト）ので、**Playwright の計測の手順を docs/notes/design.md「共通ナビの帯の position」に書き**、規則の形（sticky にした系統と同じ範囲に付く・帯の中の要素の種類〈navbar.js が作る a・button〉を含む・上を縮めたぶん下を広げる・ずらす量が `scroll-padding-top` の最大と同じ）は `scripts/tests/test_navbar.py` の `test_sticky_band_buttons_do_not_scroll_the_page` に残した。直す前の `style.css`（da341466e3）で落ち、今のコードで通る
- 直した後の計測（ローカルの wrangler dev と、作業ブランチのプレビュー。PC・スマホ）:
  - /rh_results_detail.html・/wayhome/・/live/houou/39/f.html・/saikyo/2026/20260816-s1-a.html: ≡ を押す → Esc、Tab で質問 → ≡ → Shift+Tab でロゴ、のどれも 1500 のまま（両幅）。/wayhome/0OPca1Bl5xk.html のスマホも 61 のまま。/rh_results.html は本文が短く送れない（0 のまま）
  - ページ内リンク: /rh_results_detail.html の `#rh_results_detail_table` は上端 48（帯の下端 48）、/wayhome/ の `#episodeTrack` は上端 109（帯の下端 48）。成績の2ページの `#main`・表の見出し行（上端 48）・行への送り・Tab のフォーカスは CHAT-1213-TOP-87 の計測と同じ値（帯の下に隠れた数 0。スマホの Shift+Tab で見出し行の下に 25px 入るのは直す前から）
  - relative のページ（/・/pro/・/pro/1.html・/saikyo/・/live/・/resource_dictionary.html）: 帯の中の要素の `scroll-margin` の計算値は 0px/0px（sticky のページは -100px/100px、番組の一覧は実測値で -109px/109px）。≡・Tab・質問・飛び先の終わりの値は本番と同じ（Tab の1回目の値だけ、先頭へ滑らかに戻る途中を読んでいて回ごとに揺れる）
  - 質問のボタンは、質問欄が帯の直後（ページの先頭）に開くので、押すとページの先頭へ戻る（本番の fixed の成績詳細・relative のページでも同じ。今回の不具合とは別で、直していない）
- レビューの提案4件（CHAT-1213-TOP-87）:
  1. 「固定」の古い記述: `scripts/generate_rh_results_detail.py`・`scripts/lib/page.py` のコメント、docs/notes の static-generation.md・video-wayhome.md・design.md・a11y-manual-check.md を今の形に直した。saikyo-page-design.md の「`position: fixed` にする」は設計時の経緯なので残し、「帯を fixed にするページは無くなった」の注記を足した
  2. `test_band_is_never_fixed`: 帯のクラス（`.mj-nav-band`。`-logo` など子のクラスは除く）をセレクタに含む規則すべてを、手書きの CSS すべて（`git ls-files '*.css'` から `.min.css` と `assets/vendor/` を除く）から集める形にした。`.mj-nav-band.is-x`・`nav.mj-nav-band:not(.x)`・`.mj-nav-band, .foo`・`@media` の中・`assets/top.css` に `position: fixed` を足すと、どれも落ちる
  3. 幅 346px 未満で帯が右端まで届かない件: 幅 320px で計ると、横へ送ったとき帯は left -26 / right 294（本番の fixed は 0 / 320）。`left: 0` を足しても変わらない（sticky は親の body〈幅 320px〉の箱を出られない）。直すには表の最小幅か body の幅を変えることになるので直さず、`style.css` に `簡略化:` を1行残した（判断が必要なこと）
  4. `簡略化:` の条件を「帯が 48px を超えうる変更をしたら」に直した
- テスト: `python3 -m unittest discover -s scripts/tests` Ran 3283、OK (skipped=1)。`node --test scripts/tests/js/*.test.js` 174 pass。check-assets（11a6bb3afa、run 49106028842）success。全ページの再生成の dry_run（run 49106030694、compare_ref: origin/cloudflare）success、「再生成で変わったファイル 117 件」「compare: 差分なし」（117 件は cloudflare でも同じに変わるデータの更新分。この差分で中身が変わるページは無い。HTML は帯を持たず、帯は navbar.js が差し込む）
- 未マージの work/ ブランチとの重なり: 変えたファイルを触るのは work/1204-prp-nenpyo（style.css）・work/1212-fcs-pub（static-generation.md）・work/1213-sug（style.css・style.min.css・static-generation.md）。試しのマージ（`git merge-tree`）で、変えたファイルの衝突は prp-nenpyo の style.css の1か所（5267 行付近。cloudflare との間でも起きる既存の衝突で、今回の行・規則ではない）だけ。同じ行・規則を変えているブランチは無い（work/1213-srv はマージ済みになった）
- プレビュー: 11a6bb3afa の check-run「Workers Builds: mj」success。別名の URL の `style.min.css` に今回の規則が出ている（URL はターミナルの最終報告にだけ書く）
- 差分のレビュー（新しい文脈のサブエージェント。docs/notes/self-review.md）:
  - 1回目（対象: `git diff origin/cloudflare...HEAD` のログ・決定を除く分。重点は 11a6bb3afa）: 要修正なし、提案4件。5ページ × 5通りの画面寸法（1280×800・390×844 タッチ・844×390・568×320・1280×200）で、≡ をマウス・タップ・Enter で開く、Esc・✕・シートの外で閉じる、Tab・Shift+Tab、本文から Shift+Tab で帯へ戻る、のどれでも動かないことと、直しを打ち消すと再現することを計っている。≡ のシート・質問欄・スキップリンク・飛び先・見出し行・本文へのフォーカス・relative の帯は問題なし
  - 提案4件は今回の直しの範囲なので直した（1902c62181）: (1) 画面の高さが約 146px（番組の一覧は約 155px）未満だと、ずらした領域が画面の下にはみ出て下へ少し送られる（高さ 140 で 1500 → 1530。高さ 200 以上・400% ズーム相当では動かない）→ `style.css` に `簡略化:` を1行、(2) 帯の position の検査が帯のもう1つのクラス `.mj-nav-new` の規則を見ない → `BAND_CLASS` に足し、クラスを使わないセレクタは見ない旨を `簡略化:` に、(3) `scroll-margin` の宣言が無いと検査が AttributeError で落ちる → `assertIsNotNone`、(4) design.md のスキップリンクの行に「固定ナビ」が残っていた → 直した
  - 2回目（対象: 1902c62181）: 要修正なし、提案なし。その後コードは変えていない
- 1902c62181 の後: `python3 -m unittest discover -s scripts/tests` OK (skipped=1)、check-assets（run 49108133835）success、プレビューのビルド success（`style.css` に今回の `簡略化:` が出ている）。再生成の dry_run は 11a6bb3afa のもの（1902c62181 はコメント・検査・docs だけで、生成に関わらない）
- #417 に結果をコメントした（7671984714。閉じていない）。docs/decisions/top.md に節を足した

## 報告

- 状態: 判断待ち
- ブランチ: work/1213-top
- ログ: https://github.com/retroeater/mj/blob/work/1213-top/docs/logs/CHAT-1213-TOP-88.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-top
- 確認用URL: 作業ブランチのプレビュー（URL はターミナルの最終報告に書いた）。見るページ: /rh_results.html・/rh_results_detail.html・/wayhome/（番組の一覧）と各話・/live/houou/39/f.html・/saikyo/2026/20260816-s1-a.html・relative の代表 /pro/。この版で見えるはずの印: `/style.css` に「約 146px」を含むコメントがある／`/style.min.css` に `scroll-margin-top` がある／成績の2ページの帯が sticky（`<html>` に `--content-offset` のインラインが無い）／sticky のページで、送ってから ≡ を押して閉じてもページが動かない
- マージ: 未（指示どおり判断待ち。作業ブランチに da341466e3・11a6bb3afa・1902c62181）
- issue: #417（着手 7671336363、結果 7671984714。閉じていない。「状況: 保留」のまま）
- 判断が必要なこと:
  - マージの可否（チャット側がプレビューを見てから）。止まる条件には当たっていない。レビューは2回で、2回目の後にコードは変えていない
  - 幅 346px 未満（例: 320px）では成績の表が横にはみ出し、横へ送ると帯が右端まで届かない（26px。本番の fixed では届く）。`left: 0` では直らず、直すには表の最小幅か body の幅を変えることになるので、`簡略化:` を残して直していない。このままでよいか
  - 番組の一覧（/wayhome/）の絞り込みの固定バーも sticky で、送った状態で入力欄を押すとページが上へ動く（本番・スマホで 1500 → 1102。同じ原因と見られる）。「sticky の帯の動きのほか」に当たるので直していない。直すなら別の指示で
  - 質問のボタンを押すとページの先頭へ戻る（質問欄が帯の直後＝ページの先頭に開くため。本番の fixed・relative でも同じ）。今回の不具合とは別なので直していない。sticky のページでは帯が付いてくるぶん目立つ。扱うなら別の issue で
- 未確認の項目:
  - Firefox・Safari（iOS を含む）と実機のタッチ: Chromium（Playwright）でしか計っていない。直す前の不具合がそれらで起きるか、直しが効くかは、ここからは検証できない
  - 画面の高さ約 146px 未満で下へ少し送られる動きは、レビューの計測値（高さ 140 で +30px）。その高さは相手にしていない（`簡略化:`）
- エラー: ローカルの wrangler dev が実行時間の上限で1回止まり、起動し直した（計測への影響なし。作業の最後に止めた）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f980e949）: https://github.com/retroeater/mj-logs/tree/main/guide/f980e949

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md

# CHAT-1224-JWI-01

- 着手日時: 2026-12-25
- 対象issue: #365
- ブランチ: work/1224-jwi
- 着手時HEAD: 348f2a8c07

## 指示

【Claude作成】Claude Code 向け指示：WRC・WRC-R・JPMLリーグの成績シートの自動検算を足し、期の反映の手順を1枚にまとめる

Chat-Ref: CHAT-1224-JWI-01

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-jwi を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-jwi の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-jwi を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
期ごとの成績の反映（#365）で、シートの貼り間違いを再生成のときに見つけられるようにし、複数の文書に分かれている反映の手順を1つの文書から辿れるようにする。

### 決定（2026-12-24、平野さん）
- 「JPML」「WRC」「WRC-R」の改善案20個のうち、7（期替わりの反映手順を1枚にまとめる）と 11（シートの値の自動検算。節の和と合計、順位の重複、通過の範囲の途切れを、再生成のときに調べる）を採用する
- 同じ20個のうち、5（JPMLリーグの公開準備を1月中に仮データで済ませる）と 6（3リーグの違いの説明）も採用、2（最高到達から決勝の結果ページへのリンク）・12（通過まであと○点）・20（予選の途中経過）は却下、14（トップの題）は保留（5・6 は別の指示で行う。この指示では記録だけ）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 検算の対象は、リーグの無い3大会（「JWRC」「WRCR」「JPML」シート）だけ。鳳凰戦・女流桜花には足さない
- チャット側の判断: 「合計」と節の和の食い違いは生成を止める。順位の重複・欠番と、通過の範囲の途切れ（通過の人より上の順位に敗退の人がいる）は、公式の表の同順位や例外がありうるので警告にする
- チャット側が 2026-12-24 に cloudflare の生成物で確かめた範囲: 在籍者の成績（jwrc/results・wrcr/results）に合計と節の和の食い違いは0件、順位変動のデータ（jwrc/race の20期分・wrcr/race の8期分）に通過の範囲の途切れは0件。在籍者でない人の合計と、順位の重複・欠番は見ていない
- 途中敗退の行の「合計」は、出た節の得点の和（docs/decisions/operations.md「2026-10-18（CHAT-1018-WRR-01）」）
- 成績収集のスクリプト化は行わない（docs/decisions/automation.md の決定）。検算は、シートに貼られた後の値を見るだけにする
- 手順の文書は、今ある決定と手順の置き場を順番に並べるもので、新しい規則は足さない。置き場の理由:

  | 知見 | 選んだ層 | 理由 |
  |---|---|---|
  | 期の反映の手順が、決定の記録・大会ごとの notes・過去のログに分かれている | docs/notes/ の新しい文書1つ | 期が終わったときだけ読む手順で、毎回の指示に効く規則ではない |

## 手順
1. 検算を足す。生成と `check` の両方で働かせ、食い違いは大会・期・名前（または順位）が分かる文で出す。シートを読む実行の前に、足した検算が作り物の誤り（合計違い・順位の重複・範囲の途切れ）で働き、正しい行では何も出ないことをテストで示す。その後、`regenerate-page.yml` を作業ブランチの ref・入力 `check` で、WRC と WRC-R のページについて手動実行し、今のシートで何件出るかを報告に書く。スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。
2. 期の反映の手順の文書を docs/notes/ に1つ作る。範囲は、公式の成績表から貼り付け用の表を作る所から、本番の確かめ・告知の要否を平野さんに伺う所まで。通過の範囲の決め方と出典の残し方、「合計」を数式にそろえること、`result_urls` に次の期を足すこと、差分の見方（種類と行数）、決勝の結果は「タイトル」シートの流れであることを含める。中身は写さず、正の文書の節を指す。直近の実例（CHAT-1211-WRE-01〜04、CHAT-1218-WRT-01〜03 のログ）で手順の抜けを確かめる。docs/handover.md の関連文書の表に1行足し、各大会の notes から参照する。
3. 決定を docs/decisions の分野のファイルに記録し、#365 に結果をコメントする（閉じない。本文・ラベルは変えない）。

## 止まる条件
- `check` で、今のシートに「合計」と節の和の食い違いが1件でも出た（一覧を書いて判断待ち。検算を緩めて通さない）
- 生成物（jwrc/・wrcr/・jpml/ などの HTML・JSON）に、この変更による差分が出る（検算は出力を変えない）
- 手順の文書を書くうちに、文書どうしの食い違いで、どちらが正か平野さんの判断が要るものが見つかった
- 未マージの work/ ブランチが、この指示で変える関数・節の同じ行を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後。重なる対象だけ外して進められるなら外し、外したものと理由を報告に書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-JWI-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0.: 「指示」欄の末尾は指示文の最後の行と一致
- 重複: `git fetch --unshallow` の後、`JWI` のコミット・`docs/logs/CHAT-*-JWI-*.md` とも 0件。work/1224-jwi はローカル・リモートとも無く、origin/cloudflare（348f2a8c07）から作った
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 4行ともある。「決定」の欄に平野さんの判断と読めない行は無い
- #365: Open。未完の着手中コメントは無い。着手中のコメント: https://github.com/retroeater/mj/issues/365#issuecomment-8037576524
- サイズ: CLAUDE.md 23,110・handover.md 23,551 バイト
- 止めるもの: 公開済みのページの見た目・公開・費用・データの削除・hook は変えない。docs/notes/ の新しい文書は今ある決定と手順を並べるだけで規則を足さないので、「ガイド文の規則を足す変更」に当たらないと見た（手順の表で指示に含まれている）

### 手順1: 検算

- 入れた所: `scripts/lib/league_pages.py`。`load_rows()` から `check_totals()`（合計と節の和。止める）、`prepare()` から `warn_places()`（順位の重複・欠番、通過の範囲の途切れ。警告）。どちらも `Contest.no_leagues`（JWRC・WRCR・JPML）だけ。生成と `--check` は同じ関数を通る
- 合計は `load_rows()` に置いたので、AI 検索のデータ（ask_data_jwrc・ask_data_wrcr）の生成も止まる（ページだけ止まり、誤った合計が AI 検索に出るのを防ぐ）
- 調べるのは「表示」が Y の行（ページに出る行）。「合計」が空欄・文字で節の点がある行も食い違いに数える。同順位の次の番号が飛ぶのは欠番に数えない
- テスト: `scripts/tests/test_league_check.py` の `QualifierSheetCheckTest`（8本）。作り物の合計違い（値違い・空欄）で止まり、順位の重複・欠番・範囲の途切れで警告、正しい行（途中敗退・小数の誤差・1節も無い行を含む）では3大会とも何も出ない。鳳凰戦では呼ばれない
- テストの全件: `scripts/tests/` 218ファイル・4,551件 OK、`scripts/tests/js/` 634件 OK（どちらも手元）

### 手順1: check（今のシート）

- 起動の前に実行中の run を見た: queued の 47899610594（候補の調べもの、2026-12-07 から始まっていない run）だけで、シートを読み書きする実行は無い
- run 51613373777（https://github.com/retroeater/mj/actions/runs/51613373777 、work/1224-jwi の 2d502cfbc4、`check`）: success、「check: 止まるページなし」

| ページ | 「表示」Y の行 | 合計の食い違い | 順位・通過の範囲の警告 |
|---|---|---|---|
| jwrc_pages（WRC 第1〜20期） | 1,770 | 0件 | 0件 |
| wrcr_pages（WRC-R 第1〜8期） | 661 | 0件 | 0件 |
| jpml_pages | 0（行はまだ無い） | 0件 | 0件 |
| ask_data_jwrc・ask_data_wrcr | 1,770・661 | 0件 | （調べない） |

- 出た警告は前からのもの（「別名」3件、/live の手動補正の2件）だけ

### 未マージの work/ ブランチとの重なり

- 実装の直後に、未マージの13本を見た。変えるファイルに重なるのは2本: work/1223-tds（付け替え前の `generate_houou_pages.py`〈今の `league_pages.py`〉の `render_players()`・`render_race()` など。この指示の関数とは別）と work/1224-yta-pub（`docs/handover.md`）
- `git merge-tree` で合わせると2本とも衝突するが、衝突するファイルは origin/cloudflare と合わせたときと同じで、この指示の変更で増えたものは0件（houou の付け替え〈#614〉より前に分かれたブランチのため）。止まる条件に当たらない

### 手順2・3: 手順の文書と記録

- `docs/notes/league-term-update.md` を作り、`docs/handover.md` の6章の表に1行、`jwrc-top.md`・`wrcr-top.md`・`jpml-top.md` から参照した
- 直近の実例のログ（WRE-01〜04・WRT-01〜03）と突き合わせて見つけた手順の抜け: (a) 反映の後に AI 検索のテストが実データの変化で落ちた（WRT-05 で直した）→ 段8 (b) 通過の範囲が後から変わった（WRT-03）→「通過の範囲」 (c) 作業ブランチでの本実行と revert（WRE-01）→「差分の見方」 (d) 「表示」を Y にすると、翌朝の全ページの再生成で本番に出る →「シートに貼る」
- 文書どうしの食い違いで平野さんの判断が要るものは無かった。古い記述を1つ直した: `jwrc-top.md` の「進行中の期（第20期）」（第20期は 2026-12-18 に反映済み）
- 決定は docs/decisions/houou.md の「2026-12-24（CHAT-1224-JWI-01…）」

### 自己レビュー

新しい文脈のサブエージェント1つ、2往復。1回目は要修正1・参考6・提案2、2回目は要修正・参考とも0件。

| 指摘 | 扱い |
|---|---|
| 要修正: 警告は注釈に出ず、ジョブのログで読むことが手順に無い | 直した（手順の文書に足した） |
| 参考6件・提案1件: 欠番の一覧が長くなる、検算で分からないもの、段の順番、貼り方の実例、lib の push で本番に出る契機、比較の表の行、WRT-05 の参照 | 直した |
| 提案1件 | 対応は要らない指摘（そのまま） |

### 検査と、全ページの新旧の比べ

- テストの全件（直した後のコード）: Python 4,551件 OK、JS 634件 OK
- check-assets: run 51614703564（0e1964b115）success
- 全ページの新旧の比べ（`all`・dry_run・compare_ref origin/cloudflare、2d502cfbc4）: run 51613618393 success。jwrc/・wrcr/・jpml/・ほかの大会・pro/・workers/ask の差は0件。この後のコードの変更は警告の文の切り方だけ
- 差ありと出た2件は `quiz/2027-01-08/index.html`（4行）と `quiz/ogp/2027-01-08-e4205b21.png`（片方だけ）。この変更の差ではない: ワークフローが字体（`OGP_FONT`）を渡すのは本体の生成の段だけで、比べる側の生成（段「生成物の差を実行サマリに出す」）には渡らないため、日付が変わって増えた1日分の画像を比べる側だけ描けない。この変更の入っていない cloudflare の再生成（0380412538）も同じ `2027-01-08-e4205b21.png` を作っている。止まる条件に当たらない

### マージと本番

- origin/cloudflare が進んでいたので取り込んだ（fce674f220。衝突なし）。取り込んだ後に検査し直した: Python 4,554件・JS 635件 OK、check-assets run 51615683633（fce674f220）success。cloudflare との差は予定した11ファイルだけ
- `git merge -F -` は標準入力を読めずに失敗し、取り込む前のコミットで check-assets（run 51615554112）を1回余分に起動した。結果は使っていない
- `check_before_merge.py merge` を通して `git push origin work/1224-jwi:cloudflare`: `4ce3ac229e..fce674f220`
- check-runs（fce674f220）: Workers Builds の mj・mj-ask・mj-hit とも success
- push で動いた全ページの再生成（run 51615964252）: 生成とコミット（8f2d06f3cd）は成功。変わったのは `wayhome/` の2ページと `sitemap-wayhome.xml` だけで、成績のページと AI 検索のデータの差は無い。検算はこの run でもすべて0件
- この run の結論は failure。落ちたのは最後の段「写真が読めない人を報告」（X の写真1件の404。生成と push の後に知らせるための段）で、この変更の前の2回（run 51614666391・51539935774）も同じ段で failure
- #365 に結果をコメントした（閉じていない。本文・ラベルはそのまま）: https://github.com/retroeater/mj/issues/365#issuecomment-8038187500

## 報告

- 状態: 完了
- ブランチ: work/1224-jwi（クラウドセッションに割り当てられた名前は使わず、指示文のとおり）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1224-JWI-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1224-jwi
- 確認用URL: なし（ページの見た目・中身は変わらない）
- マージ: 済（fce674f220）
- issue: #365（結果をコメント。閉じていない）
- 判断が必要なこと: なし
- 未確認の項目:
  - 今のシートの検算（`check`、run 51613373777）: WRC 1,770行・WRC-R 661行とも、合計の食い違い0件、順位の重複・欠番と通過の範囲の途切れ0件。JPMLリーグは行がまだ無く、実データでは確かめていない（作り物の行のテストだけ）。第1期の行を貼ったときの `check` で分かる
  - 「WRCR」シートの「合計」が数式の列かは、記録に無くここからは見ていない（数式にする決定は「JWRC」だけ）。次に WRC-R の期を貼るときに、平野さんが「合計」のセルを1つ見れば分かる
  - 手順の文書は `docs/notes/league-term-update.md`。実際の期の反映ではまだ使っていない（次の期で使う）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fce674f2）: https://github.com/retroeater/mj-logs/tree/main/guide/fce674f2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fce674f2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fce674f2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fce674f2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fce674f2/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fce674f2.md

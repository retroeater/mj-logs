# CHAT-1221-SNU-25

- 着手日時: 2026-12-21
- 対象issue: なし（#754 の案2 の振り返りの調べ。issue にはコメントしない）
- ブランチ: work/1221-snu-chk
- 着手時HEAD: 6102685b62

## 指示

【Claude作成】Claude Code 向け指示：SNS ブック【3】の X画像URL を消す前に確かめる手段と、2026-12-21 の写真の抜けの原因2つを調べる（調査だけ）
Chat-Ref: CHAT-1221-SNU-25
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snu-chk の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snu-chk を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#754 の案2（SNS ブック【3】の X画像URL のセルを消して取り直す）の振り返りで、分からないまま残った3点を調べる。結果で、docs/notes/sns-book.md の注意の文（CHAT-1221-SNU-24 で足した）を直すか、作りを直すかを決める材料にする。コード・生成物・シート・文書（ログのほか）は変えない。ワークフローは動かさない（過去の run のログを読むだけ）。issue にはコメントしない。
決定（2026-12-21、平野さん）

* この調査の指示を作ってよい（チャットで「よい」）

前提（チャット側。平野さんの決定ではない）

* 事実の出どころは CHAT-1221-SNU-22 のログ（「手順1」「前提との食い違い2」）。チャット側は mj を読めないので、下の「分からない点」はどれも未確認
* 調べる3点:
   * (1) セルを消す前に、今の X のアイコンが【3】の URL と同じかを、シートに書かずに確かめる手段があるか。update-sns-book.yml の mode（check・dry_run つきの update など）と `scripts/update_sns_book.py` を読み、今の作りでできること・できないことを書く。できないなら、足すとしたらどこに何を足すかの案（大きさの見積もりつき。実装はしない）。X API の呼び出しの数と費用の見込みも書く
   * (2) 小山剛志・馬場裕一は、【3】のセルが 2026-12-20 12:47 ごろ〜12-21 04:00（run-daily #90）の間ずっと空だったのに、生成物の写真が変わらなかった（SNU-22 の表）。一方、残り 24 人は 12-21 08:56〜08:57 の再生成（regenerate-page #1543、e1e72e0f5a）で写真が消えた。この差の理由。その間に cloudflare で SNS ブックを読む再生成が走ったか（run の一覧とコミットで）、走ったならなぜ2人の写真が残ったか（前の値を残す作り・キャッシュ・読むタブの違いなど）を、コードの関数名と行で書く
   * (3) regenerate-page #1543 のきっかけは「CHAT-1221-PRP-196 の docs のコミット（b682d2e5cc）の push」とログにある。docs だけの push で、なぜ 470 ファイルの再生成（全ページに見える）が走ったか。push の範囲（`github.event.before`〜`github.sha`）にほかのコミットが入っていたか、検知の条件のどれに当たったかを、run のログと regenerate-page.yml で確かめる
* 結果から、次の問いへの答えの案も書く（決めるのは平野さん）:
   * docs/notes/sns-book.md の注意の文（「セルを消してから取り直すまでの間にほかの再生成が走ると、その間は写真の無い形が本番に出る。消したらすぐに update-sns-book を手動で起動する」）は、事実に合っているか。直すならどう直すか
   * 空から元と同じ URL に戻ったときも「値が変わった」と数えて全ページの再生成を呼ぶ作りを、直す値打ちがあるか（直す所と大きさの見積もり）

手順

1. `scripts/update_sns_book.py`（`x_cell()` と、ページが使う値が変わった人を数える所）・update-sns-book.yml・regenerate-page.yml・最強戦の生成が SNS ブックの画像を読む所を読む
2. 2026-12-20 12:40〜12-21 09:10（JST）の cloudflare の run（regenerate-page・update-sns-book・run-daily・regenerate-saikyo）を REST で一覧にし（run 番号・時刻・きっかけ・結論・コミット）、(2)(3) を確かめる。ジョブのログは必要な run だけ読む
3. (1)(2)(3) の答えと、上の2つの問いへの答えの案をログに書く。分からないまま残る点は「未確認の項目」に書く

止まる条件

* 貼る時機・着手前の確認で食い違いがある
* 調べるだけで済まず、ワークフローを動かす・コードを直す・シートに書かないと答えられない（しないで、何が要るかを報告する）
* run のログが保存の期間を過ぎて読めない（読めた範囲で報告する）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNU-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 「指示」欄の末尾は、指示文の最後の行と一致している
- Chat-Ref の重複なし。作業ブランチ work/1221-snu-chk を origin/cloudflare（6102685b62）から切った
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無い
- ワークフローは動かしていない。読んだのは過去の run のジョブのログだけ（どれも保存の期間の内で読めた）

### 2026-12-20 12:40〜12-21 09:10（JST）の cloudflare の run

| run | 番号 | 起動（JST） | きっかけ | 結論 | コミット | 最強戦の写真への効き |
|---|---|---|---|---|---|---|
| regenerate-page 50644696178 | #1534 | 12-21 00:35 | push（範囲 023bc1904d..4dc65ef9b5。CHAT-1220-SRV-75 の SRV-70 のマージ。`scripts/lib/wayhome.py` を含む） | failure（一部のページを飛ばした） | 62ae7ba76f（00:37） | 小山剛志・馬場裕一の写真が消えた |
| run-weekly | #25 | 12-21 03:00 | 予約 | failure | — | 最強戦のページのコミットは無い |
| run-daily 50666648885 | #90 | 12-21 04:00 | 予約 | success | c89eaa0f30（04:11、sns / regenerate） | 2人を取り直し、写真が戻った |
| regenerate-page 50697149288 | #1543 | 12-21 08:51 | push（範囲 0fc3f95ff1..b682d2e5cc。CHAT-1221-PRP-195・196 のマージ。`scripts/lib/results.py` を含む） | failure（同上） | e1e72e0f5a（08:57） | 24 人の写真が消えた |
| update-sns-book 50697715903 | #90 | 12-21 08:57 | 手動（mode: update・dry_run なし） | success | 7d0ebe919d（09:02、ジョブ regenerate） | 24 人を取り直し、写真が戻った |
| update-sns-book | #91〜#93 | 12-21 09:00〜09:05 | 手動（mode: metrics） | success | — | 【3】に触れない |

- regenerate-saikyo の run は、この間に無い
- 一覧の外: fe270bc4b8（12-21 01:02）は work/1221-srv の regenerate-page #1537 のコミット。作業ブランチへの push で、後のマージで cloudflare に入った。cloudflare の first-parent には無い

### (2) 小山剛志・馬場裕一と 24 人の差
- **差は無かった。2人の写真も消えていた**（CHAT-1221-SNU-22 の「2人は生成物の写真が変わっていない」は誤り）
- 最強戦のページで数えた値:

| コミット | 時刻（JST） | 小山剛志（UkkGpB_5） | 馬場裕一（bJUDBvz5） | 頭の1字のカード |
|---|---|---|---|---|
| 62ae7ba76f の前 | 12-21 00:37 | 2364 | 384 | 458 |
| 62ae7ba76f（#1534） | 12-21 00:37 | 0 | 0 | 1136 |
| c89eaa0f30 の前 | 12-21 04:07 | 0 | 0 | 1136 |
| c89eaa0f30（run-daily #90） | 12-21 04:11 | 2364 | 384 | 458 |

- cloudflare の上で約3時間半（00:37:51〜04:11:02）、2人の写真が頭の1字だった。本番の反映の時刻は見ていない
- 2人の写真が残る作り（前の値を残す・キャッシュ・読むタブの違い）は無い
  - 生成は SNS ブックの【3】＋【4】をそのまま読む（`generate_saikyo_pages.load_rows()` → `lib/sns.py`。#1534 のログでも「SNS ブック: 1895名(【4】手動補正 0行)」）
  - 前の値を残すのは毎日の更新（`update_sns_book.x_cell()`）だけで、生成には無い
- SNU-22 の誤りの元: `git log origin/cloudflare --since=… -- saikyo/` の一覧に出た2つのコミット（e1e72e0f5a・7d0ebe919d）だけで数を比べた
  - 今の同じ形の一覧（`-- saikyo/2016/`）には 62ae7ba76f・c89eaa0f30 も出る。当時出なかった理由は確かめていない
  - コミットごとに数える比べ方なら防げた
- 24 人のセルが空になった時刻: #1543 が【3】を読んだのは、houou_pages 08:53:14・live_pages 08:53:24・saikyo_pages 08:54:00（ジョブのログの「SNS ブック:」の行）
  - e1e72e0f5a では、houou/・live/・title/ でも白鳥翔の画像が消えている（houou/ 60→0、live/ 167→0、title/ 35→0）。7d0ebe919d で戻った
  - よって、セルは 08:53:14 までに空だった（指示文の「08:56 ごろ」より前）
  - #1543 は 08:51:52 に起動していて、セルを消す前から動いていた

### (3) docs だけの push で全ページの再生成が走った理由
- #1543 の push の範囲は `BEFORE: 0fc3f95ff1` → b682d2e5cc（ジョブのログの env）。11 コミットで、docs のほかに次を含む:
  - 68303715b9・9640aadf6b（PRP-195 の fix）: `scripts/lib/results.py`・`scripts/generate_houou_pages.py`・テスト
  - 565937c981（houou/ ouka/ の生成物）
- `scripts/regenerate.py` の `SHARED = "scripts/lib/"`（37 行）。`pages_for_changes()`（177 行）は「scripts/lib/ 配下が変わったら全ページ」なので、`scripts/lib/results.py` で全ページが選ばれた（ログの「対象: about_page, …, saikyo_pages, …」）
- #1534 も同じで、範囲（023bc1904d..4dc65ef9b5）に `scripts/lib/wayhome.py`（SRV-70）が入っていた
- 作業ブランチを cloudflare へ入れる push は、範囲に作業ブランチの全コミットが入る。docs のコミットが先端でも、範囲に共通ライブラリの変更があれば全ページになる

### (1) セルを消す前に、今の X のアイコンが【3】と同じかを確かめる手段
- **今の作りでできること:** check-image-links.yml の手動実行（workflow_dispatch）で、入力 `saikyo_resolve_test` に X ID を1つ渡す
  - `collect_saikyo_images.resolve_test()`（307 行）→ `resolve()`（204 行）が X API の user lookup を1回呼ぶ
  - 出力（ジョブのログ）は「`<X ID> — <今の画像の URL（_400x400）>`」と、診断・`_400x400`・`_200x200` の到達
  - このとき検知も issue の書き換えもしない（入力の説明と、ジョブ check の `if: inputs.saikyo_resolve_test == ''`）
  - シートには書かない
- できないこと
  - 1回に1人だけ（26 人なら 26 回の起動）
  - 【3】の URL との突き合わせは、出力を見て人が行う
- 使えない mode
  - update-sns-book の `dry_run` つきの update: X API を呼ばない（`XFetcher.get()` の 325 行で dry-run なら呼ばずに DRY_RUN を返す）
  - check: タブを読むだけ（`run_check()`）
  - metrics: `GET /2/users/by` を呼ぶが、`user.fields` は `created_at,protected,public_metrics`（`fetch_x_metrics.USER_FIELDS`）で、画像の URL を取らない
- 費用: user lookup は1人 $0.010（`collect_saikyo_images.py` の冒頭の説明と `API_CALL_LIMIT` のコメント）。26 人で $0.26
- 足すとしたらの案（実装はしない）
  - 案A: `--resolve-test` と入力 `saikyo_resolve_test` に、カンマ区切りの複数の X ID を受けさせる。1人ずつ【3】の URL と比べて「同じ／違う」を出す
    - 大きさ: collect_saikyo_images.py に 15〜25 行、ワークフローの入力の説明 1 行、テスト1本、docs/notes/sns-book.md に 1〜2 行
    - 費用は同じ（1人 $0.010）
    - 上限（`API_CALL_LIMIT` の 30）を同じに当てるかは要決定
  - 案B: セルを消さずに取り直させる印を作る（例: 【4】の備考や別の列に「取り直す」と書く。読む側は毎日の更新）
    - `x_cell()` の `keep` の条件（371 行）に印を足し、取れなかったときは前の URL を残す
    - 大きさ: update_sns_book.py に 5〜10 行、テスト1本、docs 2〜3 行
    - 印の置き場所（【3】は機械が毎回書き直すタブ）と、印を消す手順は要設計
    - この形なら、セルの空く間が無くなり、写真の抜けが起きない

### 問いへの答えの案（決めるのは平野さん）
- **sns-book.md の注意の文は、事実に合っているが足りない**
  - 「ほかの再生成が走ると、その間は写真の無い形が本番に出る」は合っている（2回とも起きた）
  - 「消したらすぐに update-sns-book を手動で起動する」では防げない
    - 消す前から動いている再生成がある（#1543 は消す前の 08:51 に起動し、08:53〜08:54 に【3】を読んだ）
    - 全ページの再生成は、ほかの系列が `scripts/lib/` を含む作業ブランチを入れるたびに起きる（この 9 時間で2回）
    - 2人のときは翌朝まで待ったので、約3時間半出ていた
  - 直し方の案（どれか）:
    - (a) 文を足す: 「消す前に Actions で regenerate-page・run-daily などが動いていないかを見る。消したらすぐに update-sns-book を手動で起動する。それでも数分は出うる」
    - (b) 案B を入れ、「セルを消す」手順をやめて印の手順に置き換える（抜けが起きない）
    - (c) 案A を入れ、消す前に変わったかを確かめ、変わっていない人は消さない（26 人のように変わっていない人では抜けが起きない）
  - おすすめは (b)。抜けの元（セルが空く間）を無くせる
- **空から前と同じ URL に戻ったときも全ページを再生成する作り（`page_values_changed()`、621 行）は、直す値打ちが無い**
  - その間にほかの再生成が走っていれば、ページは写真の無い形になっている。この再生成がそれを戻す（7d0ebe919d・c89eaa0f30 は、どちらもこれで戻った）
  - 直して呼ばなくすると、写真の無い形が次の全ページの再生成まで残る
  - 走っていなければ空振り（全ページで数分のランナーの時間）で、害は無い
  - 案B を入れれば、セルが空かないので、この場合はそもそも起きない

### 記録への影響（この指示では直さない）
- CHAT-1221-SNU-22 のログの「2人は生成物の写真が変わっていない」は誤り（上の (2)）
- docs/decisions/saikyo.md の 2026-12-21 の節と #754 のコメント（CHAT-1221-SNU-24）は、24 人の約4分半だけを書いていて、2人の約3時間半が抜けている
- 直すかは判断が要る（下の報告）

### 決定
- 指示文の決定（この調査の指示を作ってよい）は、指示を作ることへの許可で、分野の記録に足す中身が無い。docs/decisions には足していない

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SNU-27
- ブランチ: work/1221-snu-chk
- ログ: https://github.com/retroeater/mj/blob/work/1221-snu-chk/docs/logs/CHAT-1221-SNU-25.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-snu-chk
- 確認用URL: なし（調査だけ）
- マージ: ログのみ（4bf67ba4e1。fast-forward）
- issue: なし（コメントしていない）
- 判断が必要なこと:
  - (2) は前提と逆で、2人の写真も消えていた（cloudflare の上で 12-21 00:37〜04:11、約3時間半。#1534 の全ページの再生成 62ae7ba76f → run-daily #90 の c89eaa0f30）
    - CHAT-1221-SNU-22 のログの「2人は変わっていない」は私の確かめ方の誤り
    - saikyo.md の 2026-12-21 の節と #754 のコメントに、この2人の分を足すか
  - sns-book.md の注意の文をどう直すか: (a) 消す前に動いている run を見る文を足す、(b) セルを消さずに取り直させる印を作る（おすすめ。コードの変更、5〜10 行とテスト）、(c) 複数の X ID を確かめる診断を作り、変わっていない人は消さない（コードの変更、15〜25 行とテスト）
  - `page_values_changed()` は直さない案（直すと、写真の無い形が次の全ページの再生成まで残る）でよいか
  - (3) の原因は、ほかの系列が `scripts/lib/` を含む作業ブランチを入れた push（`regenerate.py` の `SHARED`）。仕組みの側は変えない前提で書いた
- 未確認の項目:
  - 写真が頭の1字だった間の、本番の反映の時刻と見え方（2回とも）
  - SNU-22 のときの path を付けた git log に 62ae7ba76f・c89eaa0f30 が出なかった理由
  - 2人のセルを消した正確な時刻（指示文の「12-20 12:47 ごろ」。この間に【3】を読む再生成は #1534 が最初なので、結果は変わらない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 92eabb2f）: https://github.com/retroeater/mj-logs/tree/main/guide/92eabb2f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/92eabb2f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/92eabb2f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/92eabb2f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/92eabb2f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/92eabb2f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/92eabb2f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md

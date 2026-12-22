# CHAT-1223-MCK-54

- 着手日時: 2026-12-22（UTC）
- 対象issue: #304
- ブランチ: work/1223-mck
- 着手時HEAD: bf38b6cee

## 指示

【Claude作成】Claude Code 向け指示：#304 の本文の (14) に Bing の新しい確認を足し、(15) の予算の書き方を今の決定に合わせる

Chat-Ref: CHAT-1223-MCK-54

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-mck の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-mck を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
常設 issue #304（月次運用チェック）の本文を、2027-01-01 の回より前に2か所直す。(14) に Bing の Citation Share と前期間との比較を足し、(15) の「Actions の予算（$30）」を今の決定（予算 $50・目標 月 $30）に合わせる。

### 決定（2026-12-23、平野さん）
- Bing の月次確認に、Citation Share と前期間との比較を足す（「Bing Webmaster Tools の改善案」のチャットでの決定。docs/decisions には未記録）
- GitHub の Actions の予算（「Stop usage」で止まる額）は、2027-01-01 に $50 にする。使用量の目標は月 $30 のまま（記録済み: docs/decisions/automation.md「2026-12-23（CHAT-1223-WKP-81、#564）」。この指示で同じ決定をもう一度書かない）

### 前提（チャット側。平野さんの決定ではない）
- (14)・(15) の今の本文は、2026-12-23 にチャット側が REST で読んだ。(14) には Search Performance・AI Performance・Recommendations・記録・由来の5行、(15) には5行がある
- (14) の AI Performance の行に足す中身（「Bing の改善案」のチャットの伝言から。画面の見え方はチャット側が 2026-12-23 に見た申告で、セッションからは検証できない）:
  - grounding query の上位10件の Citation Share（一覧の右端の列。追加の操作は不要）
  - 「Compare」で、直近30日と前の30日の引用数を比べる
  - 「Topics Portfolio」のタブが出ていないか（十分なデータがあるサイトだけに出る。2026-12-23 は出ていない）
- (14) に別の行で足す中身: 種類別のサイトマップの状態は、Sitemaps の画面で `sitemap.xml` の行を開くと8本分が出る（個別の送信は不要）
- (14) の Recommendations の行の「件数が大きく増えたときだけ見る」は、docs/decisions/seo-bing.md「2026-12-01（CHAT-1201-SEO-41）」の「件数の増加は #304 の月次確認で追わない」と食い違う。短い description は件数の増加も追わない、と読める形に直し、参照先にこの節を足す（新しい決定ではなく、記録済みの決定に合わせる直し）
- (15) の直し方: 割合を見る相手を「使用量の目標（月 $30）」にし、予算（止まる額）は「2027-01-01 から $50」と書き分ける。「8割（$24）を超えたら #298 にコメントする」は目標の8割として残す（8割の線を残すのはチャット側の判断）。「Stop usage」で止まることの説明と画面のリンクは残す
- 1月の回で比べる元の値（Bing Webmaster Tools、2026-12-20 までの3か月。申告値）:

| grounding query | 引用 | Citation Share |
|---|---|---|
| 麻雀最強戦2026 | 522 | 10.93% |
| 麻雀最強戦2026 結果 | 418 | 25.47% |
| 最強戦2026 | 384 | 47.64% |
| 麻雀最強戦 2025 プロ対局 | 339 | 32.79% |
| 麻雀最強戦 結果 | 80 | 62.99% |
| 麻雀 プロ 一覧 | 72 | 17.96% |

  - 検索: クリック 449・表示 11.2K・CTR 4.02%。AI の引用は約 2.8K
  - Site Explorer: 登録 3,656・エラー 0・警告 111・除外 291

## 手順
1. #304 の本文と最新のコメントを読み、(14)・(15) が前提のとおりかを確かめる（食い違えば止まる）。Citation Share・前期間との比較を月次で見る記述が、#304 の本文・#486・docs/decisions/seo-bing.md・aio.md に既にあるかも確かめる（同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい。処理をログに書く）
2. #304 の本文の (14)・(15) を前提のとおりに直す（ほかの項目・状態・ラベルは変えない）。直す前と後の (14)・(15) の全文をログの `## 経過` に引用する。#304 に1つのコメントを付け、直したこと・決定の日付・この指示の Chat-Ref と、上の「1月の回で比べる元の値」の表と2行を書く
3. docs/decisions を直す
   - seo-bing.md に、この指示の節を足し、決定の1つ目（Bing の月次確認）を記録する
   - 「予算 $30 に対する割合」と書いた過去の決定の2行の行末に、docs/decisions/README.md「書き方」の形で「→ 一部置き換え: 2026-12-23（CHAT-1223-WKP-81。割合を見る相手は目標の月 $30。予算は 2027-01-01 から $50）」を付ける: automation.md「2026-12-02（CHAT-1202-BIL-14）」の「#304 に GitHub Actions の使用量の項目を足す」の行と、operations.md「2026-12-02（CHAT-1202-MCK-50）」の「2026-12-02（BIL のチャット）」の行。既に印があれば足さない

## 止まる条件
- 手順1 で (14)・(15) の本文が前提と食い違う、または上の決定と矛盾する新しい決定が docs/decisions にある
- #304 に、本文を変える他セッションの着手中コメントがある
- 変えたファイルが docs/decisions/・docs/logs/ 以外に及ぶ
- 未マージの work/ ブランチが、手順3 で直す2行か、seo-bing.md の同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- #304 の本文の (14)・(15) が直り、比べる元の値を書いたコメントがある（コメントの URL を報告に書く）
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-MCK-54.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致することを確かめた
- 同じ Chat-Ref のコミット: `git log --all -E --grep 'CHAT-1223-MCK-54'` は0件。`XXX`（MCK）は既存のため重複確認の対象外。0章ゲートは実装を含まないため対象外。#304 は Open
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 「マージ: 条件つき承認」の範囲: 変えるのは #304 の本文と docs/decisions・docs/logs だけで、docs/notes/branch-operations.md「条件つき承認の条件と止めるもの」の「止めるもの」に当たらない（決定の記録・置き換えの印は当たらないと書かれている）。マージの前に判断待ちで止まる必要は無い
- 日付: 指示文の日付は 2026-12-23 で、このセッションの時計（UTC）は 2026-12-22。JST では 12-23 なので食い違いとはみなさず、ログのヘッダの着手日時に UTC と書いた
- 作業ブランチ: work/1223-mck はリモートに無かったので origin/cloudflare（bf38b6cee）から作った
- 未マージの work/ ブランチの重なり: docs/decisions/automation.md を work/1115-rsc-autowrite・work/1209-rsc・work/1223-aut-wait が、operations.md を work/1223-gdi-start・work/1223-ykw が変えているが、どれも別の節の追記・削除で、手順3 で直す2行と seo-bing.md には触れていない。止まる条件に当たらない
- コード・生成物・ワークフローを変えない指示なので、サブエージェントのレビューは対象外

### 1. 直す前の #304 と既存の記述

- #304 の本文の (14) は5行（Search Performance・AI Performance・Recommendations・記録・由来）、(15) は5行で、前提のとおり
- 2026-12-19 以降のコメント: 着手中は CHAT-1221-WAC-01 系（どちらも結果のコメントが後にある）と CHAT-1223-YKW の「この issue の題を直す（月次の項目・状態・ラベルは変えない）」。YKW は本文を変えない着手中なので止まる条件に当たらない。PATCH は body だけを送り、題は変えていない（PATCH の後の題は「月次運用チェックリスト（平野さんの手作業）」で、YKW の直しが先に済んでいた）
- Citation Share・前期間との比較・Topics Portfolio を月次で見る記述: #304 の本文・#486 の本文とコメント・docs/decisions/seo-bing.md・aio.md のどれにも無い。足すだけにした
- 決定と矛盾する新しい決定は無い: automation.md「2026-12-23（CHAT-1223-WKP-81、#564）」に「予算は 2027-01-01 に $50。目標は月 $30 のまま」があり、それより後に予算・目標を変えた節は無い。seo-bing.md「2026-12-01（CHAT-1201-SEO-41）」に「件数の増加は #304 の月次確認で追わない」がある

直す前の (14)・(15):

> - [ ] (14) Bing Webmaster Tools を見る（画面。チャット側が平野さんの Chrome で読む）
>   - Search Performance（期間 3M）: 合計のクリック・表示・CTR、表示の多いページ上位10、表示が多いのにクリック0のクエリ・ページ
>   - AI Performance（期間 3M）: 合計の引用数、grounding query の上位、引用されたページの上位。301 済みの旧 URL（`saikyo/<年度>.html`・`jpml_pros.html?name=` など）が引用・表示に残っているか（新しい URL へ移ったかを月ごとに見る。#568 の転送の削除の判断材料）
>   - Recommendations: 重大度ごとの件数と種類。前月から増えた種類だけ #486 へ（短い description は 2026-10-31 の決定〈docs/decisions/seo-bing.md「CHAT-1031-SEO-13」〉で受け入れ済み。件数が大きく増えたときだけ見る）
>   - 記録は (7) と同じく、その月の「YYYY-MM 実施」のコメントに値で書く（スクリーンショットは任意）
>   - 2026-11-12 に月次の項目にした（2026-11 の回だけの追加は docs/decisions/operations.md「2026-10-12（CHAT-1012-ACF-04）」）
> - [ ] (15) GitHub Actions の使用量を見る（画面。チャット側が平野さんの Chrome で読む）
>   - 前月の Billed amount の合計（https://github.com/settings/billing/usage?query=product:actions 、Timeframe を Last month）と、Actions の予算（$30、https://github.com/settings/billing/budgets ）に対する割合を控える
>   - 8割（$24）を超えたら #298 にコメントする。#298 が閉じていても閉じた #298 に書く（開け直すかはそのときのチャットで平野さんに聞く）
>   - 予算は「Stop usage when budget limit is reached」がオンで、届くと月末まで mj の Actions が止まる。分数は毎朝の報告（mj-logs の actions/morning.md の6節）が見ているが、金額と予算の余裕はここで見る
>   - 記録は (7) と同じく、その月の「YYYY-MM 実施」のコメントに書く
>   - 2026-12-02 に月次の項目にした（初回は 2027-01 の回で、12月分の請求を見る）

### 2. 直した後の #304

PATCH の前に本文を読み直し、読んだときから変わっていないことを確かめた。PATCH の後に読み直し、手元で作った本文と一致することを確かめた。

- (14) AI Performance の下に前提の3点を字下げで足し、Sitemaps の行を別に足した。Recommendations の括弧を「短い description は直さず、件数の増加も追わない」にし、参照に SEO-41 の節を足した。由来の行に 2026-12-23 に足したことと seo-bing.md の節を足した
- (15) 割合を見る相手を目標（月 $30）にし、「8割（$24）」を「目標の8割（$24）」にした。予算の行に「2027-01-01 から $50（目標の月 $30 とは別）」と予算の画面のリンクを移し、Stop usage の説明は残した

直した後の (14)・(15):

> - [ ] (14) Bing Webmaster Tools を見る（画面。チャット側が平野さんの Chrome で読む）
>   - Search Performance（期間 3M）: 合計のクリック・表示・CTR、表示の多いページ上位10、表示が多いのにクリック0のクエリ・ページ
>   - AI Performance（期間 3M）: 合計の引用数、grounding query の上位、引用されたページの上位。301 済みの旧 URL（`saikyo/<年度>.html`・`jpml_pros.html?name=` など）が引用・表示に残っているか（新しい URL へ移ったかを月ごとに見る。#568 の転送の削除の判断材料）
>     - grounding query の上位10件の Citation Share（一覧の右端の列。追加の操作は不要）
>     - 「Compare」で、直近30日と前の30日の引用数を比べる
>     - 「Topics Portfolio」のタブが出ていないか（十分なデータがあるサイトだけに出る。2026-12-23 は出ていない）
>   - Sitemaps: 種類別のサイトマップの状態は、`sitemap.xml` の行を開くと8本分が出る（個別の送信は不要）
>   - Recommendations: 重大度ごとの件数と種類。前月から増えた種類だけ #486 へ（短い description は直さず、件数の増加も追わない。docs/decisions/seo-bing.md「CHAT-1031-SEO-13」「2026-12-01（CHAT-1201-SEO-41）」）
>   - 記録は (7) と同じく、その月の「YYYY-MM 実施」のコメントに値で書く（スクリーンショットは任意）
>   - 2026-11-12 に月次の項目にした（2026-11 の回だけの追加は docs/decisions/operations.md「2026-10-12（CHAT-1012-ACF-04）」）。Citation Share と前期間との比較は 2026-12-23 に足した（docs/decisions/seo-bing.md「2026-12-23（CHAT-1223-MCK-54）」）
> - [ ] (15) GitHub Actions の使用量を見る（画面。チャット側が平野さんの Chrome で読む）
>   - 前月の Billed amount の合計（https://github.com/settings/billing/usage?query=product:actions 、Timeframe を Last month）と、使用量の目標（月 $30）に対する割合を控える
>   - 目標の8割（$24）を超えたら #298 にコメントする。#298 が閉じていても閉じた #298 に書く（開け直すかはそのときのチャットで平野さんに聞く）
>   - Actions の予算（「Stop usage」で止まる額、https://github.com/settings/billing/budgets ）は 2027-01-01 から $50（目標の月 $30 とは別。docs/decisions/automation.md「2026-12-23（CHAT-1223-WKP-81、#564）」）。予算は「Stop usage when budget limit is reached」がオンで、届くと月末まで mj の Actions が止まる。分数は毎朝の報告（mj-logs の actions/morning.md の6節）が見ているが、金額と予算の余裕はここで見る
>   - 記録は (7) と同じく、その月の「YYYY-MM 実施」のコメントに書く
>   - 2026-12-02 に月次の項目にした（初回は 2027-01 の回で、12月分の請求を見る）

- #304 へのコメント（直したこと・決定の日付・Chat-Ref・比べる元の値の表と2行）: https://github.com/retroeater/mj/issues/304#issuecomment-7962300667

### 3. docs/decisions

- seo-bing.md に「2026-12-23（CHAT-1223-MCK-54）」の節を足した（決定の1つ目だけ。予算の決定は WKP-81 の節に記録済みなので書いていない）
- 一部置き換えの印を2行の行末に付けた（2a08e58867）: automation.md「2026-12-02（CHAT-1202-BIL-14）」の「#304 に GitHub Actions の使用量の項目を足す…」の行と、operations.md「2026-12-02（CHAT-1202-MCK-50）」の「2026-12-02（BIL のチャット）…」の行。どちらも印は無かった（operations.md の行の「Billing → Usage」の矢印は画面の道筋で、置き換えの印ではない。一度これを印と誤って読み飛ばしかけ、判定を「→ 置き換え」「→ 一部置き換え」「→ 取り下げ」に絞って付け直した）
- マージ: 差分のファイルは docs/logs/CHAT-1223-MCK-54.md・docs/decisions/seo-bing.md・automation.md・operations.md だけ。条件つき承認の条件のうち、テストと check-assets は docs/decisions・docs/logs だけの差分なので対象外、自己レビューは対象外、差分は手順の範囲の内。再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめ、`git push origin work/1223-mck:cloudflare` で入れた（5485b70ea7..182047f350）。最初の確かめで cloudflare が先に進んでいたので origin/cloudflare を取り込んだ（衝突なし。取り込みの後も差分は上の4ファイルだけ）

## 報告

- 状態: 完了
- ブランチ: work/1223-mck
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-MCK-54.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-mck
- 確認用URL: なし
- マージ: 済（182047f350。origin/cloudflare を取り込んだうえで fast-forward）
- issue: #304（本文の (14)・(15) を直し、コメント https://github.com/retroeater/mj/issues/304#issuecomment-7962300667 ）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 347278a9）: https://github.com/retroeater/mj-logs/tree/main/guide/347278a9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/347278a9.md

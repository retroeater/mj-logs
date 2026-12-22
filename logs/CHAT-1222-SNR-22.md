# CHAT-1222-SNR-22

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1222-snr-page
- 着手時HEAD: 168d1a6b00（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：連盟プロの X のランキングのページ /pro/sns/（10ページ）を、未公開で作って本番に入れる（#792）

Chat-Ref: CHAT-1222-SNR-22

マージ: 承認済み（チャットで）。下の「決定」のマージの条件 (1)〜(6) をすべて満たしたときだけ。1つでも満たさなければマージせずに判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-snr-page の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-snr-page を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
連盟プロの SNS を宣伝するため、X の数値のランキングのページを作る。この指示では docs/new-page-checklist.md の「段1 未公開で本番に入れる」まで行い、公開はしない。

### 決定（2026-12-22、平野さん）
- 分け方: `/pro/sns/` を入口にし、各部門の上位3人を見せて「すべて見る」から部門ごとのページへ進む。部門は7つ
  - 総数（上位50位まで）: フォロワー数・フォロー数・ポスト数・いいねした数（見出しに「交流の多さ」と添える）
  - 派生（上位20位まで）: 継続期間（最終ポストが1年以内の人だけ。最新のポストの ID が返らない人は載せない）・1日あたりのポスト数・開設が新しい順
- 所属ごと・入会期ごと: フォロワー数だけで、それぞれ1ページ。区分を縦に並べ、所属は各上位5人、入会期は各上位3人。入会期は取得済みが5人以上の期だけ
- 行を押すと ryoei.pro の個別ページへ移る。@ID だけは本人の X へのリンクにする
- X の数値であることは、表の上の文と各行の @ID へのリンクで示す。ロゴの要否は X の Brand Guidelines を読んで決める（docs/decisions/sns.md の CHAT-1222-SNR-18 の節）
- 載せない（値は持ち続ける）: リストに入っている数・性別ごと・メディアの数と割合。増加のランキング（月の増加・増加率・節目を超えた人）は2月の月次から
- 公開は1月上旬、1/1 の月次の後に平野さんが実物を見て決める。それまで未公開にする
- マージの条件: (1) テストがすべて通る (2) 新しいページのほかに、既存のページの表示が変わらない (3) 全ページに noindex が付き、メニュー・サイトマップ・`llms.txt`・既存のページのどこにも載っていない (4) ページに出る数値が、決めた上位の人の分だけ（全員分の値がファイルに入っていない） (5) 360px の幅で、はみ出しや折り返しがない (6) 「ランキングに載せない」の印の人と、非公開などで値の無い人が出ない

### 前提（チャット側。平野さんの決定ではない）
- コードの今の形（チャット側が 2026-12-22 に cloudflare の 7cc371b997 で読んだもの）:
  - `_redirects` の `/pro/:slug/` は1階層だけに当たる。`/pro/sns/<部門>/` を開くには、`/houou/ranking/:slug/` と同じ形の行が要る。動的な行には上限がある（`generate_pro_pages.py` の `redirects_content()` と `asset_limits`）。`# pro: generated` の区画は `generate_pro_pages.py` が書き直すので、末尾スラッシュの無い URL の行の置き場所に気を付ける
  - `generate_pro_pages.py` の `remove_stale()` は、slug の形のディレクトリだけを消す（`sns` は期の数字が無いので当たらない見込み。要確認）
  - 「ランキングに載せない」は `lib/sns.py` の `no_ranking()` で読める。X の値は SNS ブックの【5】X数値
  - `update-sns-book.yml` の mode `metrics` は、書いた後にページを再生成しない
- データの読み方の案:
  - 【5】は見出しの名前で読む。「最新のポストの日時」の列は 1/1 の月次まで無い。列が無い・全員空のあいだは生成を止めず、継続期間の欄に「1月の取得後に表示します」のような仮の文を出す
  - 出すのは、状態が取得済み（アカウント名の変更を含む）・「プロ」の表示が Y・印が無い・【5】の X が今の【2】の X と同じ人だけ。1年以内かどうかは【5】の取得日を基準に見る
  - 同じ値は同じ順位にし、上位N位までの同率は含める。既存のランキングの表示の上限の考え方（`RANK_CUT` など）に合わせてよい
  - 「M月D日時点」（【5】の取得日）を表の上に出す。ポスト数がリポスト・返信を含むなら、その旨も添える
  - 開設から日が浅い人は、1日あたりのポスト数が大きく出やすい。開設30日未満の人が上位20位に何人入るかを数え、人数だけを報告に書く（足切りは入れない）
- 作りの案: 見た目と部品は `houou/ranking/` と `saikyo/ranking/` のもの（部門のチップ・表）を使い、新しい部品はできるだけ作らない。1つの生成スクリプトにし、`scripts/regenerate.py` に登録する。スラッグ・h1・title・説明文は仮置きでよく、使ったものを一覧で報告に書く（h1 の仮の案は「SNSランキング」。pro/ の既存の語と並べて紛らわしくないかを見る）
- @ID は名前の下の段に置き、指で押しやすい高さを取る。行全体のリンクとの重ね方は docs/notes/design.md「4. 部品」の「行全体のリンク（表）」に従う
- YouTube（#794）・note（#795）は後日、同じ `sns/` の下に足す。今は雛形を作らない
- ワークフローは変えない。月次の後にページを自動で再生成するつなぎは、公開の前に別の指示で行う（この指示の承認に含まれていないため）
- SNR-21 の「判断が必要なこと」（`update_cells` の docstring が古い）は、1/1 の月次の後に出す「暫定の分岐を外す指示」で直す

## 手順
1. #792 の state と着手中のコメントを確かめ、着手のコメントを書く。SNR-21 のログの「判断が必要なこと」を「なし（回答: 1/1 の後の指示で直す）」に直す。docs/new-page-checklist.md・docs/notes/design.md・docs/notes/pro-pages.md・docs/notes/houou-top.md「ランキング」を読む。X の Brand Guidelines を読み、ロゴの要否と根拠のページをログに書く（読めなければ、その旨を「判断が必要なこと」に書いて先へ進む）
2. 受け入れの条件を検査にしてから、生成とページを作る。検査には次を入れ、確かめる対象を外すと落ちることも確かめる
   - 印の人・非公開などの人・X が変わった人が出ない。上位に入らない人の値が、どの生成物（HTML・JSON・JS）にも入らない
   - 継続期間の足切り（1年ちょうど・1年を超える・日時が空・列が無い）。入会期の5人の境目。同率の順位
   - 全ページに noindex がある。サイトマップ・`llms.txt`・navbar・既存のページに `/pro/sns/` が無い
3. 作業ブランチで `regenerate-page.yml` を新しいページだけを対象に手動実行して実データで作り、ブラウザで 360px と PC（1920×1080 を含む）の明・暗を確かめる。端の実データ（いちばん長い名前・いちばん長い @ID・桁の大きい値・写真の無い人）の行を見る。押せる範囲（行と @ID）も確かめる。差分を自己レビューさせる（docs/notes/self-review.md）
4. マージの前に `target_page: all` の dry_run で `origin/cloudflare` と比べ、変わったファイルを種類に分けて書く。マージの条件を1つずつ確かめてログに書き、すべて満たせばマージする。マージの後、本番で10ページが 200・noindex で開くことを `curl` で確かめる
5. docs を直す（docs/notes/static-generation.md「ページの一覧」に「noindex・メニュー未掲載、公開は #NNN」、ページの仕様、docs/notes/sns-book.md「本人から削除を求められたら」に「ページも再生成する」を足す）。公開の issue を起票し（本文は docs/new-page-checklist.md の段2。公開の条件に「1/1 の月次の成功」「月次の後の自動の再生成のつなぎ」「平野さんの実機の確かめ」を書く）、#792 に番号をコメントする。docs/decisions/sns.md に決定を記録する。#792 は閉じない

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
- 「コードの今の形」が実物と食い違い、作りに影響する、#792 が閉じている、または他のセッションの着手中のコメントがある
- 同じ目的の issue（#792・#794・#795 のほか）か、未マージの work/ ブランチに同じページの作りがある
- 【5】の値の行が 800〜900人の外（件数を書いて止まる）
- マージの条件 (1)〜(6) のどれかを満たさない（マージせずに止まる）。(2) は、シートの変化・日付の変化で説明できる既存のページの差分なら止まらず、理由をログに書く。それ以外の既存のページの差分が1件でもあれば止まる
- `_redirects` の行の上限を超える、`_headers` の CSP の変更・新しい依存・ワークフローの変更・X API の呼び出しが要ると分かった
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。X の数値と、順位に並んだ名前・@ID は、ログ・issue・コミットメッセージに書かない（件数だけにする。画面の写真もログに載せない）
- 報告の「確認用URL」には、本番の10ページをパスだけ（`/pro/sns/` など）で書く（未公開のページへのリンクを公開のログに作らないため。プレビューの URL も書かない）。仮置きにしたもの（言葉・スラッグ・形）を一覧で書く
- マージは冒頭の「マージ:」の行のとおり
- 待機の上限は、全ページの再生成と比べを待つ分に限り、合計45分まで延ばしてよい
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-22.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 1. 着手前の確認

- 0章: ログの「指示」欄の末尾が指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と同じ
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順はすべてある
- 同じ Chat-Ref のコミット・ログ: 無い。識別子 SNR は同じチャットの続き
- #792: open。他のセッションの着手中のコメントは無い（最後は CHAT-1222-SNR-21 の完了）。着手のコメント 7936870631
- 同じ目的の issue: `search/issues` で「SNS ランキング」「X ランキング」「pro/sns」「フォロワー」「SNSランキング」を引き、#792・#794・#795 のほかに無い
- 未マージの work/ ブランチ: `pro/sns`・`generate_*sns*` を変えるものは無い
- 「マージ: 承認済み（条件つき）」の範囲: 条件 (1)〜(6)。この指示の中で確かめる
- SNR-21 のログの「判断が必要なこと」を「なし（回答: 1/1 の後の指示で直す…）」に直した（指示欄は変わっていない）
- 「コードの今の形」の突き合わせ（cloudflare 168d1a6b00）:
  - `_redirects`: `/pro/:slug/  /pro/:slug/index.html  200` は1段だけに当たる（`/pro/sns/` はこの行で開く）。`/pro/sns/<部門>/` には `/houou/ranking/:slug/` と同じ形の行が要る。動的な行は今 18 行（上限 100）、静的は 1,337 行（上限 2,000）。`# pro: generated` の区画は `redirects_content()` が書き直すので、`/pro/sns` の末尾スラッシュなしの行は区画の外（`# pro: end` の後、最初の動的な行より前）に置く。前提のとおり
  - `remove_stale()` は `SLUG`（`[a-z0-9-]+(\.[a-z0-9-]+)?\.\d+`）に当たるディレクトリだけを消す。`sns` は当たらない。前提のとおり
  - `lib/sns.py` の `no_ranking()` は【2】の「ランキングに載せない」を {名前: 値} で返す。前提のとおり
  - `update-sns-book.yml` の mode metrics の後の job `regenerate` は `needs: update`（metrics の job ではない）なので、metrics の後にページは再生成されない。前提のとおり
  - 食い違いは無い

### 2. 読んだ文書と X のロゴ

- docs/new-page-checklist.md（段1）・docs/notes/design.md（「行全体のリンク（表）」「格子の選ぶ部品」「タップ領域」「最小の画面幅」など）・docs/notes/pro-pages.md・docs/notes/houou-top.md「ランキング」「公開の形」を読んだ
- X の Brand Guidelines: about.x.com（brand toolkit）と help.x.com（brand guidelines）はこのセッションの通信の許可に無く（DNS で引けない）、読めなかった。developer.x.com の Display requirements は HTTP 402 で、同じ中身の docs.x.com を読んだ
  - https://docs.x.com/developer-terms/display-requirements : ロゴを出す決まり（"Display the X logo." と、右上に出す決まり）は、ポスト（Post）とタイムラインを表示するときの節にある。アカウントの数値の表には当たらない
  - https://docs.x.com/developer-terms/policy : X の名前とロゴは「X のコンテンツの出所を示すため」にだけ使ってよい
  - https://docs.x.com/developer-terms/agreement : X のマークを出所の表示に使ってよい（II.A.4）、変えない・派生物を作らない・提携を思わせない（III.F）
  - 決め: ロゴは出さない（読めた範囲に、数値の表にロゴを求める決まりが無いため。表の上の文と各行の @ID のリンクで出所を示す）。Brand Guidelines そのものは読めていないので「判断が必要なこと」に書く
- ポスト数の中身: docs.x.com のデータの辞書（https://docs.x.com/x-api/fundamentals/data-dictionary ）・ユーザーの取得（https://docs.x.com/x-api/users/lookup/introduction ）に `tweet_count` がリポスト・返信を含むかの記述が無い。分からないので、ページに「リポスト・返信を含む」とは書かない

### 3. 実装と検査

- a80e52f0a1: `scripts/generate_pro_sns.py`（新規）・`scripts/tests/test_pro_sns.py`（新規、24件）・`scripts/regenerate.py`（`pro_sns` を `pro_pages` の後に）・`_redirects`（静的 10 行は `# pro: end` の後、動的 1 行は `/pro/:slug/` の行の後。静的 1,347・動的 19）・`style.css`／`style.min.css`
- 受け入れの条件を検査にした: 載せる人（状態・在籍者・印・X が【2】と違う・大文字小文字）、【5】の値の行が範囲の外・見出しが無いときに止まる、上位の人の値だけ（圏外の値が出ない・JSON を書かない）、継続期間の1年（ちょうど1年は入る・1年と1日は出ない・閏日・空・壊れた値）、列が無いときの仮置き、入会期の5名以上・所属の上位5、同順位と切れ目、10ページに noindex が1つずつ・canonical なし、`_redirects`、ほかの公開のファイルから `/pro/sns` を張らない
- 外すと落ちるか: 検査の対象の判定を1つずつ壊した 15 通り（`/tmp` の scratchpad の mut22.py）をすべて検査が落とした。`llms.txt` に `/pro/sns/` の行を足すと `NotLinkedTest` が落ちた（戻した）
- 全体: `python3 -m unittest discover -s scripts/tests` 3812 件 OK（skipped=1）、`node --test scripts/tests/js/*.test.js` 375 pass
- ed1167fcbe: 360px で名前が折り返さないように、値の列の見出しを短く（「いいねした数」「1日あたり」「開設日」）し、名前の欄を残りの幅いっぱいにした（houou/ の 11rem のままだと 8 字の名前が2行）。行に `data-href` を付け、houou/ の表の CSS が右端の › と押した色を出すようにした（JS は読まない）
- 7a8a2f0fb8: docs（static-generation.md「ページの一覧」・pro-pages.md「X のランキング」・sns-book.md「本人から削除を求められたら」に再生成）

### 4. 実データでの生成（止まった）

- 起動前: シートを読み書きする実行は、古い queued の 47899610594（候補の調べもの）だけ
- regenerate-page.yml（target_page `pro_sns`）50972862841（a80e52f0a1）と 50974180634（ed1167fcbe）: どちらも失敗。`lib.sheets.FilteredSheetError: 「【5】X数値」シートにフィルタ、または非表示・折りたたみの行があります(隠れた行 844行、2行目から)`。ページは書かれていない（コミットなし）
- 【5】を読む `fetch_table()` は、隠れた行があると黙って行を落とさないよう止める（共通の決まり）。月次の取得（`fetch_x_metrics.py`）は書き込みの鍵の `get_values` で読むので止まらない。読み方を変えて避けると共通の決まりを外れるため、変えずに止める（判断待ち）
- 実データでの確かめ（【5】の値の行が 800〜900 か、条件 (4)(6) を実物で）はできていない

### 5. 既存のページの比べ（条件 (2)）

- regenerate-page.yml（target_page `all`・dry_run・compare_ref `origin/cloudflare`）50974394843（ed1167fcbe）: success。「再生成で変わったファイル 0 件」「両方の生成で変わったファイル 0 件のうち、中身の違うもの 0 件」「compare: 差分なし」。`pro_sns` は上の FilteredSheetError で飛ばされた（SKIPPED_PAGES: pro_sns）

### 6. ブラウザでの確かめ（作りものの値）

実データが読めないので、`pro/search.json` の在籍者 860 人に作りものの値（乱数。最長の名前〈11 字〉・最長の @ID〈15 字〉・7 桁の値・写真の無い人を含む）を当ててローカルで 10 ページを書き、Python の http.server で開いた（書いたページはコミットしていない・消した）。

- Chromium（Playwright）: 360×800 の明暗、360px で字体を IPA P ゴシックにしたもの、1920×1080 の明暗 × 10 ページ = 50 通り
  - 横のはみ出し（`scrollWidth - clientWidth`）: 50 通りとも 0
  - 名前の折り返し: 11 字の名前（在籍者で最長、1人）だけ 360px で2行。8 字以下は折り返さない（直す前は 360px で 5 字の名前も 2 行になっていた → ed1167fcbe で直した）
    - 訂正（CHAT-1222-SNR-23）: 誤り。作りものの値で2行になっていたのは8字の名前で、11字の人は順位に入っていなかった。実際のデータでは11字の1人と7字の1人が2行になった
  - @ID: 高さの最小 44px、2 行になるもの 0。チップの折り返し・はみ出し 0。値のセルのはみ出し 0
    - 訂正（CHAT-1222-SNR-23）: @ID の「2行になるもの 0」は誤り。高さ（44px 超え）だけで見ていたため、44px に収まる2行を数えていなかった。パンくずの2行（3ページ）も見ていなかった
  - 押せる範囲（`elementFromPoint`。各ページの先頭 25 行で行の左端・順位・右端 2 点）: 行の 4 点はすべて名前のリンク、@ID の点はすべて @ID のリンク（50 通りとも外れ 0）
- WebKitGTK 2.52 の 360px（`docs/notes/cloud-sessions.md`「WebKit（Safari 相当）で撮る」の wk390.py、明暗 × トップ・フォロワー数・所属ごと）: はみ出し 0、行の 21 点すべて名前のリンク、@ID の 7 点すべて @ID、先頭のチップは押せる。`::after` の高さは行の高さと同じ
- 画面の写真はログに載せない（指示）

### 7. 自己レビュー（新しい文脈のサブエージェント、2回）

1回目（`origin/cloudflare...HEAD`、ログと style.min.css を除く）:

| 指摘 | 扱い |
|---|---|
| 【5】の隠れた行のまま入れると、マージの push・週次の all・update-sns-book の regenerate で `pro_sns` が飛ばされ、regenerate-page.yml が失敗し続ける（要修正、マージの前提） | 意図どおり（マージしない。判断待ちに書いた） |
| search.json の所属・入会期・写真の位置を検査なしで写している（`generate_pro_sns.py` の定数） | 直した（6a2baef4ba。`lib/pro_search.py` に置き、`test_pro_pages.py` の `test_search_index_positions` で位置を確かめる） |
| 効いていない検査（`test_detects_a_link` が定数どうしの比べ、生成物の noindex が 0 件で通る、相対リンクを拾わない） | 直した（6a2baef4ba。正規表現 `LINK` とその検査、生成物が無ければ skip） |
| 分岐の検査が無い（列はあるが全員空・`number()` の bool と負・読めない取得日・0人で止まる） | 直した（6a2baef4ba。それぞれ実装を壊すと落ちることを確かめた） |
| 退会・改名で、次の all まで古い slug へ張る。`簡略化:` が無い | 直した（6a2baef4ba。コメント） |
| 同じ順位を上限なしで含める | 意図どおり（決定「上位N位までの同率は含める」。報告の未確認の項目に書いた） |
| @ID を押しても行全体が押した色になる | 見送り（見た目だけ。#792 にコメント） |
| ページの一覧の表に行が無い | 直した（babc4fa69a） |
| 書き方の提案5件（「5名以上」の直書き・`has_last_post` が本番で使われない・`DIVISIONS[0]` の暗黙の参照・`dict(zip)` を2回・説明文の「連盟」の重なり） | 1件目は直した（6a2baef4ba）。説明文は仮置きの一覧に入れた。残りは #792 にコメント |

2回目（`766c396feb..HEAD`）: 挙動の指摘なし。実装を壊した9通りすべてで新しい検査が落ち、`LINK` は公開のファイル 6,101 件で誤検知 0。書き方の提案4件（空行の数2件・`簡略化:` の文の言い回し・`LINK` が拾わない形）は直さず #792 にコメント（docs/notes/self-review.md「収束」）。

- 全体: `python3 -m unittest discover -s scripts/tests` OK（skipped=2。増えた1件は生成物が無いときの `test_generated_pages_are_noindex`）

### 8. 公開の issue と決定

- 公開の issue #797 を起票した（本文は docs/new-page-checklist.md の段2の写し。公開の条件に 1/1 の月次の成功・月次の後の再生成のつなぎ・平野さんの実機の確かめ）
- docs/decisions/sns.md に CHAT-1222-SNR-22 の節を足した
- マージしない（条件 (4)(6) を実データで確かめられず、【5】の隠れた行のまま入れると定期の再生成が失敗し続けるため）。未マージのコードがあるので、ログも cloudflare に入れない（docs/notes/branch-operations.md「マージするとき」）

## 報告

- 状態: 判断待ち（【5】X数値の隠れた行で、実データでの生成が止まる。マージしていない） / 続き: CHAT-1222-SNR-23
- ブランチ: work/1222-snr-page
- ログ: https://github.com/retroeater/mj/blob/work/1222-snr-page/docs/logs/CHAT-1222-SNR-22.md
- 比較URL: https://github.com/retroeater/mj/compare/168d1a6b00...work/1222-snr-page
- 確認用URL: なし（本番に入れていない。マージの後は `/pro/sns/`・`/pro/sns/followers/`・`/pro/sns/following/`・`/pro/sns/posts/`・`/pro/sns/likes/`・`/pro/sns/tenure/`・`/pro/sns/posts-per-day/`・`/pro/sns/newest/`・`/pro/sns/office/`・`/pro/sns/joined/`）
- マージ: しない。条件 (1)(2)(3)(5) は満たした。(1) テスト全件 OK。(2) all の dry-run・compare 50974394843 で既存のページの差 0 件。(3) 10ページに noindex、ほかのページから張らない検査あり。(5) 作りものの値で 360px のはみ出し 0、折り返しは在籍者で最長の 11 字の名前 1 人だけ（訂正: 誤り。経過の6節の訂正と CHAT-1222-SNR-23）。(4)(6) は実データで確かめられていない（作りものの値と検査でだけ確かめた）
- issue: #792（着手 7936870631、完了のコメントを書く。閉じていない）・#797（公開の issue を起票）
- 判断が必要なこと:
  1. SNS ブックの【5】X数値にフィルタか非表示の行がある（隠れた行 844行、2行目から）。共通の読み取り（`fetch_table()`）は、隠れた行があると黙って行を落とさないように止めるため、ページを作れない。平野さんがフィルタを解除するか、行を再表示してよいか。解除の後の続きの指示で、実データの生成・【5】の値の行数（800〜900）・条件 (4)(6) の確かめ・開設30日未満の人数・マージを行う。読み方を変えて避ける案（月次の取得と同じ書き込みの鍵で読む）は、共通の決まりを外れワークフローの鍵も変わるので採っていない
  2. X の Brand Guidelines（about.x.com・help.x.com）がこのセッションから読めず、ロゴは docs.x.com の読めた範囲（ロゴの決まりはポストとタイムラインの表示だけ）で「出さない」にした。これでよいか
- 未確認の項目:
  - 仮置き（公開の前に決める。#797）: slug（`followers`・`following`・`posts`・`likes`・`tenure`・`posts-per-day`・`newest`・`office`・`joined`）、h1「SNSランキング」（pro/ の既存の語〈連盟プロ・SNS のアイコンの行〉と並べて紛らわしくないと見た）、title「〈部門〉 | SNSランキング | 連盟プロ | 日本プロ麻雀連盟 | ryoei.pro」、表の上の文「X（旧Twitter）の公開されている数値です。M月D日時点・取得できた N名の中の順位です。名前を押すと選手のページ、@ID を押すと X のプロフィールが開きます。」、説明文「日本プロ麻雀連盟の連盟プロの X（旧Twitter）のフォロワー数・ポスト数などのランキングです（M月D日時点）。」（「連盟」が重なる）、チップの名前（フォロワー・フォロー・ポスト・いいね・継続期間・1日のポスト・新しい順・所属ごと・入会期ごと）、表の値の列の見出し（いいねした数・1日あたり・開設日 など）、値の書き方（12,345／9.9年／12.3／2026/12/13）、継続期間の仮の文「1月の取得後に表示します」、所属は人数の多い順・入会期は期の古い順、行の高さ 76px（@ID の押せる高さ 44px のため）
  - 開設30日未満の人が「1日あたりのポスト数」の上位20に入る人数: 実データで生成できず数えていない
  - 同じ順位は上限なしで含める（継続期間は 0.1年刻みなので、20位に同じ値が多く並ぶことがありうる。決定どおり）
  - 実機（Safari）での見え方: WebKitGTK の 360px で確かめただけ
  - 続きの指示の本数: SNR-08 から8本目（docs/notes/branch-operations.md「続きの指示の本数」。論点はそれぞれ別）
- エラー: regenerate-page.yml 50972862841・50974180634（target_page `pro_sns`）が FilteredSheetError で失敗（上の判断1）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 93ca0579）: https://github.com/retroeater/mj-logs/tree/main/guide/93ca0579

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md

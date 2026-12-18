# CHAT-1218-QIZ-06

- 着手日時: 2026-12-18
- 対象issue: #279
- ブランチ: work/1218-qiz-fix
- 着手時HEAD: f34c4edf08

## 指示

【Claude作成】Claude Code 向け指示：今日の一問の名前の欄がキーボードに隠れる不具合と、X のカード画像が出ない件を直す（#279、未公開のまま）
Chat-Ref: CHAT-1218-QIZ-06
マージ: 承認済み（チャットで。2026-12-18、下の「止まる条件」に当たらなければマージしてよい。変わるのは未公開のページ〈noindex・メニュー未掲載〉の /quiz/ の中だけ）。範囲は quiz/ の生成物・生成スクリプト・assets/quiz.js・assets/quiz.css・テスト（scripts/tests/）・docs（docs/decisions・docs/notes）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-qiz-fix の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-qiz-fix を使う（QIZ-05 の work/1218-qiz はマージ済みのため、新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1218-QIZ-05 でマージした /quiz/ を、平野さんが iPhone の Chrome で確かめた（2026-12-18 02:23〜02:24 JST の画面写真）。次の2つを直す。
1. 選手の名前を入れ始めるとキーボードがせり上がり、名前の欄（と候補）が見えなくなる（平野さんの指摘）
2. 共有の「X に投稿」で開いた X の投稿画面で、https://ryoei.pro/quiz/2026-12-18/ のカードの枠は出るが画像が空のまま（チャット側が画面写真から見つけた）

### 決定（2026-12-18、平野さん）
21. 上の2つを直す。2 は原因を調べ、/quiz/ の中で直せるものは直す

### 前提（チャット側。平野さんの決定ではない）
- 1 の直し方の案: 欄にフォーカスが入ったら欄が画面の上のほうに来るまでスクロールし、候補の一覧はキーボードを除いた見える高さ（`visualViewport`）に収める。キーボードで隠れても候補を選べる・変換中の Enter で答えにならないことを壊さない。形は実物に合わせて決めてよい
- 2 の原因の候補（要確認）: X が画像を取りに来る途中だった、未公開のため X のクローラ（Twitterbot）が `robots.txt`・WAF・noindex の扱いで入れない、`og:image`・`twitter:card`・`twitter:image` の書き方（絶対 URL・大きさ・`summary_large_image` の有無）、画像の配信のヘッダ。公開済みのほかのページ（例: pro/ の個別ページ）のカードと、どこが違うかを比べる
- QIZ-05 の報告の仮置き（文言・見た目・60日・OGP の形など）は変えない

## 手順
1. CHAT-1218-QIZ-05 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1218-QIZ-06` を足す。`git branch -r --no-merged origin/cloudflare` で重なりを見直す（work/1215-anl が quiz/ の head に hit.js の行を足す差分を持つ、QIZ-05 の報告）
2. 1 を直す: iPhone の幅（390×844 など）で、キーボードが出たときの見える高さを再現した画面（`visualViewport` の高さを縮めた状態）を作り、欄にフォーカスした・1文字打った・候補が出た の3つで、欄と候補の先頭が見えることを画面写真で確かめる。PC の幅（1920×1080 を含む）で見え方が変わらないことも確かめる。直しを外すと落ちる検査（JS の単体の検査か Playwright）を足す
3. 2 を調べる: /quiz/ の日ごとのページと公開済みのページの head（og・twitter の要素）、画像の URL の応答（状態・Content-Type・大きさ）、`robots.txt` と `_headers` の該当行を比べ、原因の見立てを表でログに書く。原因が /quiz/ の中（head の書き方・画像の形）にあれば直す。/quiz/ の外（`robots.txt`・WAF・`_headers`・noindex の扱いそのもの）にあれば直さずに止まる条件のとおりにする
4. 記録とマージ: docs/notes の /quiz/ の仕様に直した点を書き、決定21 を docs/decisions/quiz.md に足す。#279 に直した点をコメントする。self-review（docs/notes/self-review.md）の後、止まる条件に当たらなければマージし、本番の未公開の URL を確かめる

## 止まる条件
- テストのどれかが落ちる
- quiz/ 以外の生成物に差分が出る（変更前の origin/cloudflare と比べて、シートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
- 2 の原因が /quiz/ の外にあり、直すには `robots.txt`・WAF・`_headers`・既存のページ・共通の部品・ワークフローを変える必要がある（原因の見立てと直し方の案を報告して止まる。1 の直しはマージしてよい）
- self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、2 の原因の見立てと（直したなら）直した点、平野さんにもう一度見てもらう本番の未公開の URL と、スマホでの「正しいときに見える形」（欄にフォーカスしたとき・打ったとき・候補を選ぶとき）を書く。X のカードを平野さんが確かめる手順（投稿せずに投稿画面で見る、または X のカードの確かめ方）も書く
- マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-QIZ-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- 同じ Chat-Ref のコミットなし。#279 は open、ほかのセッションの着手中コメントなし。#279 に着手中のコメントを残した
- 0章ゲート: 前の指示（QIZ-05）の続きの修正で、決定21（2026-12-18、平野さん）が指示文にある
- CHAT-1218-QIZ-05 のログの報告の状態に「 / 続き: CHAT-1218-QIZ-06」を足した（docs/logs のみの別コミット）
- 未マージの work/ ブランチで quiz/・assets/quiz.*・scripts/generate_quiz_pages.py に触れるのは work/1215-anl だけ（QIZ-05 のときと同じ。日ごとのページの head に hit.js の行を足す）。この指示の差分（assets/quiz.js・assets/quiz.css・テスト）とは別のファイル・別の行なので記録だけ
- 作業ブランチ work/1218-qiz-fix を origin/cloudflare（f34c4edf08）から作った

### 1: 名前の欄がキーボードに隠れる

再現（Playwright、ローカルの `python3 -m http.server`。iPhone 13〈390×664〉で、visualViewport の高さを 336px 縮めてキーボードを模した。見える範囲は上から 0〜328px）:

| 場面 | 修正前 | 修正後 |
|---|---|---|
| 欄にフォーカス | 欄は 589〜633px、scrollY 0（ページが短くて送れない）。欄が見えない | 欄 8〜52px、scrollY 581。見える |
| 1文字打った | 同上。候補も見えない | 欄 8〜52px、一覧 60〜320px、先頭の候補 61〜105px。見える |
| 候補が出た | 同上 | 同上（一覧は見える高さに収まり、中を送れる） |
| 候補を選んだ（外れ） | — | 欄 8〜52px のまま、フォーカスも残る。🟥の札と次のヒントが開く |
| 当てた | — | 足した下の余白を外す（body の padding-bottom ''）。答えは 358px（scrollY 279） |
| PC 1920×1080（キーボードなし） | 欄 565〜609px | 変わらない（欄 565〜609px、一覧 617〜1059px、scrollY 0。当てた後も余白なし） |

直し方（assets/quiz.js の keepInView、assets/quiz.css に1行）:

- キーボードは「見える高さ（visualViewport.height）が innerHeight より 120px 以上縮んだ」で見分ける（ブラウザの帯の出入りより大きい値）。縮んでいなければ何もしない（PC は変わらない）
- 欄にフォーカスがありキーボードが出ている間は、body の下に画面1つ分の余白を足して、欄を見える範囲の上（8px）へ送る。smooth で送ると途中で測り直してずれるので `behavior: 'instant'`（style.css の `scroll-behavior: smooth` の上書き）
- 候補の一覧の高さを、見える範囲の下端までに収める（最低 3 行、132px）。収めたときは一覧の中を送る（`overflow-y: auto`）
- 欄から外れる・キーボードが閉じる・答えが出て欄が隠れると、余白と高さを外す
- 候補の選び方（suggest.js。変換中の Enter・押している間・「戻る」）は変えていない。キーボードの出ている間に候補を押して選べることを上の表の「候補を選んだ」で確かめた
- 簡略化: iPhone の実機の値（visualViewport の offsetTop の動き）は模した画面でしか確かめていない。コードに `簡略化:` を残した
- 打っている間はヒントが見える範囲の上へ外れる（欄と候補を優先する。指示文の案のとおり）

テストを足した（scripts/tests/js/quiz.test.js、3件）: キーボードの見分けと一覧の高さの計算、キーボードが出たときの送り先・余白・一覧の高さ・打っても送り直さないこと・外れたら戻ること、PC で何もしないこと。

テストが修正を外したコードで落ちることの確かめ（壊した後に元へ戻した）:

| 壊し方 | 落ちたテスト |
|---|---|
| キーボードの高さを常に 0 にする（修正前と同じ動き） | 1件（キーボードが出ると…） |
| body の余白を足さない | 1件 |
| 一覧の高さを収めない | 1件 |

### 2: X のカードの画像が出ない

本番に `Twitterbot/1.0 mj-internal`（と mj-internal なし）の UA で要求して比べた:

| 項目 | /quiz/2026-12-18/ | 公開済みのページ（/houou/・/wayhome/・/pro/ の選手） | 違い |
|---|---|---|---|
| og:image | https://ryoei.pro/quiz/ogp/2026-12-18-ccd3a5c0.png | /img/ogp/ の下の PNG | 置き場所だけ |
| og:image:width / height / alt | 1200 / 630 / あり | 同じ | なし |
| twitter:card | summary_large_image | 同じ | なし |
| twitter:image | なし（og:image を使う） | なし | なし |
| robots meta | noindex | なし | あり（未公開の印。X のクローラは robots.txt に従う。noindex のメタでカードが止まるかは出典・実測なし。結論には効かない） |
| ページの応答 | 200 text/html | 200 | なし |
| 画像の応答 | 200 image/png、16,858 bytes | 200 image/png、約 27〜32KB | なし |
| 画像の形 | PNG 8-bit colormap（32色のパレット） | PNG 8-bit/color RGB | あり |
| 画像の Cache-Control | `public, max-age=0, must-revalidate`（既定） | `/img/*` は `_headers` で `max-age=31536000, immutable` | あり（_headers、/quiz/ の外） |
| robots.txt | `User-agent: *` / `Allow: /` | 同じ | なし |
| Twitterbot の UA での要求 | ページ・画像とも 200 | 200 | なし |
| WAF | X の IP からの見え方はここから確かめられない | 同じ | 不明 |

時刻:

- 2026-12-18 のページが今の画像（ccd3a5c0）を指したのは QIZ-05 のマージ（702e871a85）から。Workers Builds の完了は check-runs の上では 2026-12-17 17:10 UTC。平野さんが X で見たのは 02:23 JST（17:23 UTC）で、check-runs の上ではその13分前に反映済み（本番の反映の時刻そのものは確かめていない。X が取りに来た時刻も平野さんが見た時刻と同じとは限らない）
- 前の型（4択）の画像 2026-12-18-9301ffe4.png も残っていて、本番で 200。これもパレット（8-bit colormap）の PNG。img/ の下の PNG にパレットのものは無い。quiz の画像が X のカードに出たことがあるかは確かめていない（出た実績があればパレットの仮説は消える）

見立て:

| 候補 | 見立て | 根拠 |
|---|---|---|
| X の1回目の取得・キャッシュ | 最もありそう（確からしさは中くらい） | 同じ症状（枠だけで画像なし）が /houou/ で1回目に出て、「X 側の問題で、時間が解決すると考える」と判断した前例がある（docs/decisions/houou.md。解決を見届けた記録ではない）。docs/notes/ogp.md「X のカード」も、すぐには出ないことがあると書く。head・応答に壊れた所が無い |
| 画像の形（パレットの PNG） | 低い・未検証 | 出ている公開済みの画像は RGB で、ここだけ違う。X の画像の条件（PNG・5MB 未満・300×157 以上）は満たす |
| Cache-Control の違い | 低い | 既定の値でも 200 で取れる。直すには _headers（/quiz/ の外）が要る |
| robots.txt・noindex | なし | robots.txt は全許可。noindex のメタはカードを止めない |
| head の書き方 | なし | 公開済みのページと同じ組み |
| WAF | 不明 | ここから X の IP での見え方は確かめられない。同じゾーンの /houou/ ではカードが出ている |

- /quiz/ の中に、壊れていると言える原因は見つからなかった。画像の形の違いは確かめられない推測で、直すと画像の作り（QIZ-05 の仮置きの OGP の形）を変えることになるので変えなかった
- 原因の最有力は X の側（/quiz/ の外だが、直すのに robots.txt・WAF・_headers・既存ページ・共通部品・ワークフローの変更は要らない）。止まる条件の「直すのに〜の変更が要る」には当たらない（1 の修正のマージを止める理由にはならない。マージしなかった理由は下の self-review（2回目））
- 平野さんがもう一度 `?x=<使っていない数字>` を付けて X で確かめ、それでも画像が出なければ、次の手は RGB の PNG に描き直す（生成スクリプトの量子化を外し OGP_VERSION を上げる。1枚 約45KB）。判断が必要なことに書く

### self-review（1回目）

新しい文脈のサブエージェントに、指示の目的・決定21・差分（assets/quiz.js・assets/quiz.css・quiz.test.js・docs）・コード規約・経過を渡した。要修正なし、提案7件。

| 指摘 | 扱い |
|---|---|
| テストの模型が隠れた一覧の位置を返すので、候補が出たときに測り直す経路（onShow）と、答え終えたときの後始末を外しても落ちない（quiz.test.js） | 直した（f4ab8b19c0）。隠れている間は位置 0 を返す模型にし、一覧の高さは候補が出た後に確かめる。キーボードが出たまま当てる1本を足した |
| 答え終えて欄を隠してもフォーカスが残り、iPhone でキーボードが結果を隠すおそれ（修正前からある挙動、quiz.js の render） | 直した（f4ab8b19c0）。欄を隠すときに blur する |
| visualViewport の scroll を聞いていない（iOS が見える範囲を動かすと一覧の高さが古いまま。次に打てば直る） | 見送り。コードの `簡略化:` の上限の内。実機でずれが出たら、scroll では一覧の高さだけを測り直す（送らない） |
| ピンチで拡大していると、縮みをキーボードと見なす（PC のトラックパッドでも） | 直した（f4ab8b19c0）。見える高さに拡大率を掛けて比べる。検査を足した |
| `scrollActive: true` で、PC でも ↑↓ で選んだ行が画面の外ならページが送られる | 意図どおり（pro/・houou/ の名前の欄と同じ動き）。PC の確かめ（1920×1080）に矢印キーの場面は無い |
| onChoose の後の keep() のコメント「札が増えて欄が下がった」が配置と合わない（札は欄の下） | 直した（f4ab8b19c0）。「ヒントが開いて欄が動いた」 |
| テストが window を書き換えたまま戻さない | 直した（f4ab8b19c0）。`t.after` で戻す |
| ログの見立ての言い過ぎ（/houou/ は解決を見届けた記録ではない・反映の時刻は check-runs の上だけ・パレットは 4択の画像も同じ・noindex の根拠なし） | 直した（このログ） |

直した後の確かめ:

| コマンド | 結果 |
|---|---|
| `node --test scripts/tests/js/*.test.js` | 276 pass / 0 fail |
| Playwright（kb.js、iPhone 13 でキーボードを模す・1920×1080） | 上の表と同じ数値（sp: 欄 8〜52px・一覧 60〜320px・先頭の候補 61〜105px、選んだ後もフォーカスが残る。当てた後は余白なし。PC は変わらない） |

壊して落ちるかの確かめ（壊した後に元へ戻した）:

| 壊し方 | 落ちたテスト |
|---|---|
| 候補が出たときの測り直し（onShow の keep）を外す | 1件 |
| 答え終えたときの blur を外す | 1件 |
| 拡大率を掛けない | 1件 |
| `!box.hidden` の条件を外す／候補を選んだ後の keep() を外す | 0件（答え終えたときは blur でも後始末が走るので重ねた守り。ヒントが開いて欄が動く場面は模型で位置が動かないので検査なし） |

### self-review（2回目）

新しい文脈のサブエージェントに、1回目の後の差分（f4ab8b19c0）だけを渡した。要修正1件・提案3件。

| 指摘 | 扱い |
|---|---|
| 要修正: 拡大率の補正（`vv.height * vv.scale`）は、innerHeight が拡大で変わらない Android の前提。iOS は innerHeight も拡大で縮むので、補正すると拡大中のキーボードを見落とす（H=664・kb=336 で拡大 1.5 なら 115、2 なら 4。どちらも 120 未満） | 直した（f885a71012）。補正を戻し、Android の拡大中の誤認を `簡略化:` に書いた（次の一手は基準を `documentElement.clientHeight` にして両方の実機で確かめる）。検査は iOS の拡大中の値（innerHeight 443・見える高さ 219 → 224）に替えた |
| テストの `t.after` で window を戻す処理は効いていない（fake_dom.js がテストごとに window を作り直す） | 直した（f885a71012）。外して、作り直されることをコメント1行で書いた |
| 模型の `addEventListener: (t, f)` の `t` が TestContext の `t` を隠す | 直した（f885a71012）。`type` に |
| 欄を同じセレクタで2回引いている（play） | 見送り（変更を最小にする） |

- 2回目のレビューの後にコードを直したので、docs/notes/self-review.md「収束」のとおりマージせずに判断待ちで止める（止まる条件「self-review の要修正で出力・画面が変わる」にも当たる）。f885a71012 は続きの指示でレビューを受ける
- 直した後の確かめ: `node --test scripts/tests/js/*.test.js` 276 pass / 0 fail。check-assets.yml の手動実行（f885a71012、run 50118291384）completed / success。作業ブランチのプレビュー（Workers Builds: mj、f885a71012 で success）で `assets/quiz.js` が新しい版（`documentElement.clientHeight` の行あり）、`/quiz/2026-12-18/` が 200
- 壊して落ちるか: 拡大率の行は無くなったので、iOS の拡大中の値の検査は「補正を足すと落ちる」（足すと 443 - 219×1.5 = 114.5 で 120 未満になり 0。壊して1件落ちることを確かめ、元へ戻した）
- #279 に判断待ちのコメントを書いた（issuecomment-7815260707）

## 報告

- 状態: 判断待ち / 続き: CHAT-1218-QIZ-07
- ブランチ: work/1218-qiz-fix
- ログ: https://github.com/retroeater/mj/blob/work/1218-qiz-fix/docs/logs/CHAT-1218-QIZ-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-qiz-fix
- 確認用URL: プレビューあり（URL は最終報告）。/quiz/2026-12-18/ を確認した。この版の印: assets/quiz.js に `documentElement.clientHeight` の語がある（コメント）
- マージ: 未（2回目の self-review の要修正を直した f885a71012 がレビューを受けていないため。check-assets.yml の手動実行は f885a71012 で success）
- issue: #279（着手中・判断待ちのコメント）
- 判断が必要なこと:
  - マージ: f885a71012（2回目のレビューの要修正の直し。拡大率の補正を戻した）のレビューを受けてマージしてよいか。続きの指示で差分だけをレビューし、要修正が無ければマージする形を想定
  - 1 の直し: キーボードが出ている間（見える高さが 120px 以上縮んだとき）だけ、名前の欄を見える範囲の上へ送り、候補の一覧を見える高さに収める。答え終えたら欄からフォーカスを外す。PC は変わらない
  - 2 の原因の見立て: /quiz/ の中に壊れていると言える原因は見つからず、コードは変えていない。最有力は X の側の1回目の取得・キャッシュ（/houou/ に同じ症状を「時間が解決する」と判断した前例。確からしさは中くらい）。/quiz/ の中で公開済みのページと違うのは、画像がパレット（32色）の PNG であることだけ（4択の頃の画像も同じ。quiz の画像が X のカードに出た実績は確かめていない）。下の手順で出なければ、次の手は RGB の PNG に描き直すこと（OGP_VERSION を上げる。1枚 約45KB。QIZ-05 の仮置きの「OGP の形」に当たるので、平野さんの判断で）
  - 平野さんにもう一度見てもらう URL: マージ前はプレビュー（最終報告の3行目）の /quiz/ と /quiz/2026-12-18/。マージ後は本番の https://ryoei.pro/quiz/ と https://ryoei.pro/quiz/2026-12-18/ （日付は今日〈JST〉に替える）
  - スマホでの「正しいときに見える形」:
    - 欄にフォーカスしたとき: キーボードが出ると、名前の欄が画面の上端の近く（キーボードの上の見える範囲の一番上）へ移る。ヒントは上へ隠れてよい
    - 打ったとき: 欄のすぐ下に候補が出て、キーボードの上の見える範囲に収まる。候補が多いと一覧の中を指で送れる。欄は動かない
    - 候補を選ぶとき: 指で押した候補が1回の答えになる（外れなら 🟥 の札が増え、次のヒントが開く）。欄は上端の近くのままで、キーボードは出たまま次を打てる。変換中の Enter で答えにならない。当てた・5回外したら、キーボードが閉じて結果が見える
  - X のカードの確かめ方（投稿しない）: X の投稿の画面に `https://ryoei.pro/quiz/2026-12-18/?x=<今まで使っていない数字>` を貼り、数秒待つとカードが出る。画像まで出るかを見て、投稿せずに閉じる（下書きも捨てる）。クエリを付けるのは、X が同じ URL の前の結果を覚えているため（docs/notes/ogp.md「X のカード」）
- 未確認の項目: 平野さんの iPhone の実機での見え方（上の3場面。visualViewport の offsetTop の実際の値は模した画面でしか確かめていない）。X のカードの画像（平野さんが上の手順で見る）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b57abb1a）: https://github.com/retroeater/mj-logs/tree/main/guide/b57abb1a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b57abb1a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b57abb1a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b57abb1a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b57abb1a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b57abb1a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b57abb1a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b74fb7af.md

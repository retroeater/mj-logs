# CHAT-1129-LVP-59

- 着手日時: 2026-11-29
- 対象issue: #362
- ブランチ: work/1129-lvp-tbl
- 着手時HEAD: 11554cda8

## 指示

【Claude作成】Claude Code 向け指示：A・B 卓を続けて配信した動画で、卓ごとのページ・行・カード・検索にその卓の対局者だけを出す（案(a) 概要欄で自動に分ける）。プレビューで止まる
Chat-Ref: CHAT-1129-LVP-59
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1129-lvp-tbl の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1129-lvp-tbl を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1129-lvp-tbl origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1129-LVP-58 の調査（docs/logs/CHAT-1129-LVP-58.md、cloudflare にマージ済み）で、A・B 卓などを続けて配信した動画のうち42本・82ページで、卓のページに動画の8人が出ていると分かった。平野さんが案(a)を選んだので、/live の告知（#362）の前に、各卓のページ・行・カード・検索にその卓の対局者だけが出るようにする。案の中身・数え方・該当の動画は LVP-58 のログの「手順2」「手順3」を正とし、ここに写していない。

### 決定（2026-11-29、平野さん）
- 卓ごとの対局者は、LVP-58 の案(a)「概要欄で自動に分ける（生成のとき）」で出す。まとめ単位が同じ段階の複数の卓の動画は、層1の概要欄の卓の行（「Ａ卓：」の型）の名前と【3】の対局者を突き合わせ、そのページの卓の対局者だけを出す。分けられない動画（卓のラベルが無い・ラベルの卓とページの卓が合わない）は今の表示のまま。必要ならそのときだけ【3】で行を分けて上書きする（LV-30 の形）
- トップの検索（`?q=`）の当たり方も卓ごとにする（B 卓のページは A 卓の選手の名前で当たらない）
- docs/notes/live-channel-write.md「新しい候補に掲載（Y/N）を付ける手順」3.の書き方を、同じ文書の「【3】の扱い」に合わせて直す（止まるのはまとめ単位が重なるとき）
- できれば告知の前に入れる（作業量が多すぎるなら告知の後に回す）

### 前提（チャット側。平野さんの決定ではない）
- LVP-58 の見込み: 手間は中（`Page.people()` と読み込みに20〜40行とテスト）。8人が出ている42本はすべて正しく分けられる。概要欄と【3】の名前の食い違い（別名の表記・【3】での訂正）は11本あり、別名の解決と「行に無い【3】の名前を4人に満たない卓へ入れる」で扱う
- H（「〇〇の他の対局（N件）」と `data-players`、`?player=`）も、表示と同じ卓ごとの4人で数える（LVP-58 の表のとおり、選手とページの組が約328減る）
- 放送対局カレンダー（`live_calendar`）・title/ は【3】の行を読むだけで、この直しでは変えない（(b) を選んでいないので、カレンダーの件名の件は起きない）
- 卓だけの動画があってすでに4人が出ているページ（46本）は、表示が変わらないことを確かめる
- 本番の読み取りは数ページまで、UA に `mj-internal`。新しい依存は足さない

## 手順
1. 案(a)を作る（分け方・別名の解決・分けられないときの扱い・検索の語〈`search_text()` の `own_table`〉・H の数え方）。テスト（2卓・4卓、名前の食い違い、ラベル無し、ラベルの卓が合わない）を足してテストを通す。docs/notes/live-page-design.md の該当の節、docs/notes/live-channel-write.md の手順3.、docs/decisions/live.md（LVP-59 の決定）を直す
2. 全ページの dry run で差分を数え（変わるページが LVP-58 の82ページとそのトップ・期のページ・検索の行に収まるか、ほかに変わるページが無いか）、作業ブランチで live/ を生成する。プレビューで、若獅子戦11期 b16-a・b16-b、WRC 14期 b16-a・b16-b（【3】が B 卓から先の動画）、ほか1本の個別・期のページとトップの検索（A 卓の選手の名前で B 卓のページが出ないこと）、H の件数と「すべて見る」の件数が合うことを headless Chrome（375px と 1280px）で確かめ、表にする。平野さんに見てもらう URL をログの「確認用URL」に書く
3. #362 に進み具合をコメントする

## 止まる条件
- 他セッションの着手中コメントが #362 にあり、まだ終わっていない
- 手間が LVP-58 の見込み（中）を大きく超える（`Page.people()`・読み込み・検索の作りを変える量が100行を超えるなど）。案と見込みを書いて止まる（告知の後に回すかを平野さんが決める）
- 8人が出ている42本のうち、案(a)で正しく分けられないものが出た（LVP-58 では全部分けられた）
- dry run で、上の82ページとそのトップ・期のページ・検索の行のほかに変わるページがあり、理由が説明できない
- 未マージの work/ ブランチが今回の変更と同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。work/1101-prp-pub の build_individual の近くは LVP-56 の前提のとおり止まる理由にしない）
- テスト・check-assets.yml が今回の変更で落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい。自分の変更で落ちると分かっているテストは直してよい）
- 生成物が `git diff --stat` で +10% を超えて大きくなる

## 完了条件
- プレビューの確かめが済んだら、判断待ちで止まる（マージしない）。マージは平野さんがプレビューを見た後に、別の指示で出す
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1129-LVP-59.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 11554cda）: https://github.com/retroeater/mj-logs/tree/main/guide/11554cda

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6591c16c.md

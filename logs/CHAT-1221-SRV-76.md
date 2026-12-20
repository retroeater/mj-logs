# CHAT-1221-SRV-76

- 着手日時: 2026-12-21
- 対象issue: #775・#734
- ブランチ: work/1221-srv（origin/cloudflare から作った）
- 着手時HEAD: 62ae7ba76f（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：ケーキと輪を残りの箇所に付け、持ち越しの小さな直しを片付ける（#775 の2本目・#734）
Chat-Ref: CHAT-1221-SRV-76
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1219-SRV-74 と別のセッションに貼ってよい。作業ブランチは別）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
誕生日のケーキと放送対局の輪（#775）を、slug の手がかりが無くて CHAT-1218-SRV-65 で付けなかった残りの箇所に付ける。あわせて、トップの誕生日の面の名残の片付けと、各系列の返事・レビューで持ち越した小さな直しを済ませる。
決定（2026-12-17〜20、平野さん）

* CHAT-1215-SRV-63 の決定7: slug の手がかりが無い箇所は、生成（`scripts/lib/pro_search.load_slugs()`）と JS で `data-slug` を足す。title/search.json に slug を足す
* 決定8: saikyo/vs/ のペアは輪だけ（ケーキは付けない）。28px のチップはどちらも付けない。32px の候補はケーキを写真の内側へ寄せる（はみ出し 3px）
* 決定9: サイトのトップの「お気に入りの予定」の誕生日の行にもケーキを付ける
* トップの「誕生日」の面は TOP が 2026-12-19 になくした（CHAT-1219-TOP-110〜112）。`assets/marks.js` の `NO_CAKE`（`[data-top-birthdays]`）とそのテスト、docs/notes/pro-pages.md 107 行目あたりの「トップの誕生日の面」の記述は SRV が外す（TOP との約束）

前提（チャット側。平野さんの決定ではない）

* 付ける箇所の番号は CHAT-1215-SRV-63 のログ `## 経過`「調べ1」の表のもの。この指示の対象は、CHAT-1218-SRV-65 の前提で「次の指示に回す箇所」とした #2〜8・10・11・13・14・17・19・20・29・30。今の実物と食い違えば（SRV-70 で写真の無い人が頭の1字になったことを含む）、その箇所だけ形を合わせ、ログに書く
* #29（お気に入りの予定の誕生日の行）は、SRV-65 の報告では `/pro/<slug>/` へのリンクなので既にケーキが付く。行の形（ケーキの位置・重なり）を確かめ、直しが要らなければ「確かめのみ」と書く
* 写真の無い人の頭の1字（SRV-70 の `.is-initial` と、四角いカードの枠いっぱいの字）にも、写真と同じくケーキ・輪を付ける（チャット側の案。付けられない形があれば報告する）
* テストの穴（CHAT-1218-SRV-65 の判断3）: 頭の1字の丸だけのリンクの行き先の判定を、node のテストで押さえる。共通の部品 `scripts/tests/js/fake_dom.js` の `textContent` を子孫の字まで合わせる形に変える。ほかのテストへの影響を確かめ、落ちるものがあればログに書く
* SRV-65 のレビューで見送った提案3件（`catch {`、注記2か所の言い回し）も、この指示で直す
* 各系列の返事で出た小さな直し（docs とテストだけ）:
   * docs/notes/video-study.md 15行目と docs/notes/title-pages.md 19行目の「代わりの絵（アバター）」の記述を、名前の頭の1字に合わせる（CHAT-1220-VTR-01。video-mtsuku.md 17行目の書き方にそろえる）
   * `scripts/tests/js/suggest_pages.test.js` の 434 行あたりの `dataset: { avatarFallback: '' }`（読む側が無くなった取り付け具）を消す（CHAT-1219-SNU-20）
* 受け持ちの外のファイル（league.js・saikyo.js・title.js・live.js・top.js・calendar.js・各生成スクリプトなど）を変えたら、受け持ちごとに差分の要点をログに書く（チャット側が伝言で見てもらってから、マージの指示を出す。CHAT-1209-SRV-13 と同じ形）。TOP は `assets/top.js` の差分を待っている（TOP の伝言、2026-12-19）
* 撮り比べ: 付けた箇所は、今日の `pro/marks.json` に載る選手で 390px の明暗を撮る。載る選手がいない箇所は、撮影のためにデータを差し替えてよい（差し替えたことを書く）。印の無いページで、既知のノイズ（CHAT-1213-SRV-55 などのログのとおり）のほかの違いが出ないことを確かめる

手順

1. #775・#734 に着手のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、変えるファイルの同じ関数・行を変えている未マージの work/ が無いかを確かめる（重なる対象だけ外して進め、外したものと理由を報告に書く）。CHAT-1220-SRV-75 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SRV-76` を足す
2. 残りの箇所に slug の手がかりを足して印を付け、`NO_CAKE` まわりを外し、持ち越しの小さな直しを済ませる。テスト（Python と node）を足して流す。足したテストは、確かめる対象を外すと落ちることを確かめる。作り直しが要るページを再生成する。上の「決定」を docs/decisions/pros.md の SRV-65 の節の後に記録する
3. 撮り比べ・差分だけのサブエージェントのレビュー（docs/notes/self-review.md）を行い、プレビューで確かめる。受け持ちの外のファイルの差分の要点を受け持ちごとにログに書き、判断待ちで止まる

止まる条件

* #775・#734 が閉じている、同じ論点の open issue・他セッションの着手中コメントがある
* 未マージの work/ ブランチが、変えるファイルの同じ関数・行を全部の対象で変えている
* 印の無いページの撮り比べで、既知のノイズのほかの違いが出た
* テストが通らない（fake_dom.js の変更で落ちたほかのテストを、その意図を変えずに直せないときを含む）
* レビューで、決定の外の変更が要る指摘が出た（直さずに報告する）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SRV-76.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾と指示文の最後の行: 一致。同じ Chat-Ref のコミット: 無し。SRV の重複: 続きの指示なので該当しない。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #775・#734: open。他セッションの着手中: 無し。同じ主題の open の issue: #775 だけ
- 未マージの `work/` ブランチとの重なり: work/1204-prp-nenpyo が docs/notes/pro-pages.md の別の行を触るだけ（対象すべてに重なるものは無い）
- 着手コメント: #775 7889692978、#734 7889693124

### 変えたこと

- 5863b1f309（docs）: docs/notes/video-study.md・title-pages.md の、写真の代わりの記述を今の形（名前の頭の1字）に直した
- 6acca7e981（コード）:
  - `scripts/lib/pro_search.py`: `cached_slugs()`（`load_slugs()` を1回だけ読む）と `slug_attr(name)`（` data-slug="…"` か空）
  - 最強戦 `generate_saikyo_pages.py`: 行の写真・頭の1字に data-slug、対戦成績のデータの7列目に slug、ランキングの tr に data-slug
  - タイトル戦 `generate_title_pages.py`: 行の写真・頭の1字に data-slug（名前の分からない人には付けない）、search.json に `s`（名前 → slug）
  - リーグ `generate_houou_pages.py`: ランキングの tr に data-slug、`with_old_names` で索引の添字8に slug（旧名は添字9）
  - JS: saikyo.js・title.js は頭の1字への差し替えで slug を引き継ぐ。saikyo.js（vs のカード・個人成績）、title.js（結果のボタン・最近見た選手）、league.js（候補の li）、calendar.js（行のボタン）、top.js（お気に入りのカード）に dataset.slug
  - marks.js: `NO_CAKE` を `.mj-saikyo-n-pair`（決定8）に。`[data-top-birthdays]` は消した。写真だけのリンクの判定は、リンクの字が包みの中の字（頭の1字）だけのときに限る
  - marks.css・pro-pages.md: コメントと記述を直した
  - fake_dom.js: textContent を本物と同じく子孫の字を含む形に（`簡略化:` のコメントつき）。それで落ちた3件のテストは本物の DOM の値に合わせた
  - テスト: marks・title_photo・suggest_pages・calendar の js テスト、`scripts/tests/test_marks_slugs.py` を足した。test_title_years の1件は実物の pro/search.json に依存していたので mock にした
- fe270bc4b8: regenerate all（run 50647074094）。630 ファイル（title 351・saikyo 236・houou 11・wrcr 10・jwrc 10・ouka 9・サイトマップの lastmod）
  - run は失敗で終わった。Mつくの2ページ（mtsuku・mtsuku_episodes）だけが、SNS ブックに写真の URL の無い人がいるデータの誤りで飛ばされた。この変更とは関係ない（cloudflare 側の run 50644696178 も同じく失敗）
  - HTML の差分は ` data-slug` の追加（3,197 行）と vs のデータの7列目だけ（462人中158人に slug）。houou・jwrc・ouka・wrcr の search.json と houou/forecast/players.json は添字8の追加だけ。title/search.json は `s` の追加だけ（583人中298人）
- 4e2940f14f（レビューの指摘）: saikyo.js の頭の1字への差し替えで slug を引き継ぐ検査（`scripts/tests/js/saikyo_photo.test.js`）。league.js の slug のコメントを今の索引に合わせた
- 5051fc5521（docs、レビューの指摘）: docs/notes/houou-top.md の索引の1件の説明に slug の列を書いた

### 検査

- node: 359 件すべて通過。Python: 3632 件 OK（skipped 1）
- 修正前で落ちるか（scratchpad の mut76.py）: 足した検査の対象14か所（fake_dom の textContent・NO_CAKE・title の引き継ぎ・title の最近見た選手・league の li・saikyo vs・calendar・saikyo の行の写真・title の行・houou のランキング・saikyo のランキング・索引の slug・title の `s`・vs のデータの slug）を1つずつ外すと、それぞれの検査が落ちた。saikyo.js の引き継ぎも外すと saikyo_photo.test.js が落ちた

### プレビューでの確かめ（fe270bc4b8 の版）

- marks.json を見つけた slug に差し替えて（Playwright の route）、対象 #2〜8・10・11・13・14・17・19・20・29・30 の各ページで、ケーキと輪が写真と頭の1字（画像を止めた場合）に付くことを見た。saikyo/vs のペアは輪だけでケーキ 0（決定8）
- トップのお気に入りは今日の実データ（marks.json そのまま）で、誕生日の行にケーキ、放送の予定の行に輪
- 撮った画像（390px）: `docs/logs/CHAT-1221-SRV-76/` の vs-pairs-light-390・players-suggest-dark-390・year-rows-dark-noimg-390・top-favorites-light-390
- #20（title/ の最近見た選手）は localStorage に3人を入れて撮った。個別ページのある2人にだけ付き（多井隆晴は連盟の個別ページが無いので付かない）、画像を止めた頭の1字にも付いた

### 印の無いページの撮り比べ

- 本番とプレビューを、marks.json を両方とも空にして比べた: /、/pro/、/saikyo/2025/、/saikyo/years/、/saikyo/vs/、/houou/ranking/total/、/title/houou/、/calendar/ × 390・1280 × 明暗 の32枚。すべて画素が同じ

### レビュー（新しい文脈のサブエージェント、1往復目。対象 `git diff 5863b1f309 6acca7e981`、生成物 fe270bc4b8 の抜き取り）

| 指摘 | 扱い |
|---|---|
| should-fix: saikyo/vs のペアの行で、読み上げが1本のリンクに2回足され、誰のことか分からない | 決定8は見た目だけを決めているので直さず「判断が必要なこと」に |
| should-fix: league.js のコメント・houou-top.md の「slug は pro/ の索引だけ」が古い | 直した（4e2940f14f・5051fc5521） |
| nit: saikyo.js の頭の1字への差し替えの slug の引き継ぎに検査が無い | 足した（4e2940f14f。外すと落ちることも確かめた） |
| nit: ランキングの行と saikyo/vs の結果の行では、読み上げが名前の前に読まれる | 壊れてはいないので直さず「判断が必要なこと」に |
| nit: 名前だけで slug を引くので、同じ名前の別人（他団体・退会者）に付く余地がある | 既にある使い方（#644 の add_pro_slugs、title の行き先）と同じ前提なので受け入れる。「判断が必要なこと」に |
| nit: `catch {` は assets/*.js でこのファイルだけ | ES2019 で今のブラウザに問題がないので、そのまま |
| nit: mock していない Python のテストは実物の pro/search.json で結果が変わりえる | 完全一致で比べる1件は mock にした。ほかは含むかで当てているのでそのまま |
| none: 引き継ぎの残り方・写真だけのリンクの判定・索引の添字8を読む側・fake_dom・規約 | 問題なし |

2往復目は行っていない（直しは検査1本とコメント・docs だけで、コードの動きを変えていないため）。

### 受け持ちの外のファイルの差分の要点

- 最強戦（SNU）: generate_saikyo_pages.py（行の写真・頭の1字の data-slug、対戦成績のデータの7列目、ランキングの tr）、assets/saikyo.js（差し替えで slug を引き継ぐ、vs のカード・個人成績の写真の slug）、生成の saikyo/ 236 ファイル
- リーグ（PRP）: generate_houou_pages.py（ランキングの tr、索引の添字8の slug）、assets/league.js（候補の li の slug、コメント）、生成の houou・jwrc・ouka・wrcr のランキング・search.json・forecast/players.json、docs/notes/houou-top.md
- タイトル戦: generate_title_pages.py（行の slug、search.json の `s`）、assets/title.js（差し替えの引き継ぎ、結果のボタン・最近見た選手の slug）、生成の title/ 351 ファイル
- トップ（TOP）: assets/top.js（お気に入りのカードの `card.dataset.slug` 1行）
- カレンダー: assets/calendar.js（行のボタンの slug）
- 共通: scripts/lib/pro_search.py（`cached_slugs`・`slug_attr`）、scripts/tests/js/fake_dom.js（textContent）

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SRV-77
- ブランチ: work/1221-srv
- ログ: https://github.com/retroeater/mj/blob/work/1221-srv/docs/logs/CHAT-1221-SRV-76.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-srv
- 確認用URL: プレビューあり（URL は最終報告）。確かめたページは `## 経過` の「プレビューでの確かめ」。この版で見えるはずの印: saikyo/vs/ のペアの写真に輪が付き、ケーキは付かない
- マージ: 未（平野さんの判断待ち）
- issue: #775・#734
- 判断が必要なこと:
  - マージの承認。受け持ちの外の差分（`## 経過` の「受け持ちの外のファイルの差分の要点」）を各受け持ちが見てから
  - トップのお気に入り: 決定7の読み方で全部の行に data-slug を付けたので、今日放送に出る選手の別の日の予定の行（例: 12/23）にも輪が、誕生日の選手の全部の行にケーキが付く。誕生日の行と今日の行だけに絞るか
  - saikyo/vs のペア: 隠した読み上げの字が写真ごとに行のリンクの末尾に足されるので、2人とも当たると2回読まれ、どちらの選手のことか分からない。リンクに読み上げの名前を付けるか、ペアは読み上げを足さないか
  - ランキングの行と saikyo/vs の結果の行では、読み上げの字が名前の前に読まれる（写真が名前のリンクの外にあるため）。このままでよいか
  - slug は今の名前だけで引くので、同じ名前の別人（最強戦の他団体の選手、title の古い期の人、ランキングの退会者）にも付きうる（既にある #644 の add_pro_slugs と同じ前提）。このままでよいか
  - 四角いカード（`.mj-saikyo-photo` など）は調べ1の範囲の外だったので、頭の1字に替わったときに印は付かない
  - 決定は docs/decisions/pros.md の SRV-66 の節の後ろ（SRV-65 の続きの後）に、日付の順で置いた
- 未確認の項目:
  - 本番での見え方（マージ前のため）。マージ後に、印の付く日のページで平野さんか次のセッションが確かめる
  - 実機（iPhone・Android）での見え方。プレビューの Playwright だけで確かめた
  - Mつくの2ページの作り直し（SNS ブックのデータの誤りで飛ばされた。この変更は Mつくのページに触れない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0fc3f95f）: https://github.com/retroeater/mj-logs/tree/main/guide/0fc3f95f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0fc3f95f.md

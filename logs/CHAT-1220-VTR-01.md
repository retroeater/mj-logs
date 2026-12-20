# CHAT-1220-VTR-01

- 着手日時: 2026-12-20
- 対象issue: なし
- ブランチ: work/1220-vtr
- 着手時HEAD: e198a0004c

## 指示

【Claude作成】Claude Code 向け指示：SRV-70・73 の差分（フリー素材の画像3点をやめる）のうち、動画とタイトル戦の分を見る（調査だけ。何も直さない）

Chat-Ref: CHAT-1220-VTR-01

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-vtr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1220-vtr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SRV のチャットから、CHAT-1219-SRV-70・73（作業ブランチ work/1219-srv-img、未マージ）の差分のうち、動画（帰り道・Mつく・女流勉強会・プロテスト）とタイトル戦（title/）の分を見て、「入れてよい」か直してほしい点を返すよう頼まれた。この2つは今動いている受け持ちのチャットが無いので、新しい系列 VTR で見る。この指示では何も直さない（work/1219-srv-img にも cloudflare のコード・生成物にも手を入れない。ワークフローは動かさない。変わるのはこの指示のログだけ）。形は CHAT-1219-SNU-20（最強戦の分の同じ確かめ）に合わせる。

### 決定（平野さん）
- なし（この指示は、伝言への返事の材料を作るだけ。SRV-70・73 の中身の決定は SRV の系列のもの。docs/decisions/site-review.md の CHAT-1219-SRV-69・70・73 の節）

### 前提（チャット側。平野さんの決定ではない）
- SRV の伝言（2026-12-20）による動画の分: `scripts/lib/wayhome.py`（`THUMB_FALLBACK`・`player_photo_html()`・`card_photo_html()` を足し、`AVATAR_URL` を消した）、`generate_video_wayhome/mtsuku/study/exam(_episodes).py`（代わりの画像を `wayhome.THUMB_FALLBACK` に、各話のカードを `card_photo_html()` に）、`wayhome_episodes.js`・`video_wayhome.js`（実行前に失敗した data-fallback の画像も拾う。`useFallback()` に分けた）。生成物は wayhome/ 48、mtsuku/ 62、study/ 41、exam/ 14
- 同じくタイトル戦の分: `generate_title_pages.py`（`AVATAR_PATH` を消し `photo_card_html(person, band, href, alt)` に、年の一覧の data-avatar-fallback を外した）、`assets/title.js`（`initialMark()` を足し、`photo()` は写真が無ければ頭の1字に、`handleImageError`・`initialMark` を書き出した）。生成物は title/index.html 1
- 中身: `img/125_arr_hoso.png` は透明の 1×1 の GIF に、`img/avatar.svg` は名前の頭の1字に代えた。四角いカードは、枠いっぱいの灰色の地に大きな字（SRV-73 で、丸にしないと決まった）
- チャット側が mj で見たこと: work/1219-srv-img は未マージで、先端は 9cef3bddbc（SRV-73 のログ）。その手前に origin/cloudflare の取り込み 992a9bec67 がある。上のファイルは cloudflare...work/1219-srv-img の差分に出る。今の origin/cloudflare の先端を含むかは見ていない（要確認）
- 先に読むもの: docs/logs/CHAT-1219-SRV-70.md の「受け持ちの外のファイルと差分の要点（伝言用）」とレビューの節、CHAT-1219-SRV-73 のログ、docs/logs/CHAT-1219-SNU-20.md（確かめの形の参考）
- 照らす決定・仕様: docs/decisions の wayhome.md・mtsuku.md・study.md・exam.md・title.md、docs/notes の video-wayhome.md・video-mtsuku.md・video-study.md・video-exam.md・title-pages.md

## 手順
1. 動画とタイトル戦の分の差分（上のスクリプト・JS・その検査・生成物の代表の数ページ・効く style.css の行・docs/notes の文言）を読み、上の決定・仕様と食い違わないかを見る（女流勉強会 /study/ は未公開で公開の予定があること、各話の前後のエピソードの作りなども含む）。`git branch -r --no-merged origin/cloudflare` で、動画・タイトル戦の同じ関数・行を変えている未マージの work/ ブランチが無いかを確かめる（SRV の系列のブランチ以外）。作業ブランチに origin/cloudflare を取り込んだとき（手元の一時の場所で試すだけ。push しない）に衝突が出るか、検査（Python と node）が通るかを確かめる
2. 呼び出し漏れを確かめる: 引数や形を変えた `card_photo_html()`・`player_photo_html()`・`photo_card_html()`・`initialMark()`・`photo()`・`handleImageError`、消した `AVATAR_URL`・`AVATAR_PATH`、外した data-avatar-fallback・data-avatar を、ほかに呼ぶ・読むところ（scripts・assets・workers・ルートの JS・生成物・検査の取り付け具。動画・タイトル戦の部品を使うほかのページ〈pro/・top/・houou/ など〉を含む）。2つの JS（wayhome_episodes.js・video_wayhome.js）が同じ関数を持つ決まりが保たれているか
3. 写真・サムネイルが読めないときの見え方を、手元で画像の要求を落として確かめる（Playwright など。本番には要求を出さない。SNU-20 のように、決めた URL だけ abort し、ほかは小さな画像に差し替えてよい。倍率で naturalWidth が 0 になる罠に注意）: 動画の一覧と各話のサムネイル（実行前に失敗した場合と、後から失敗した場合）、各話のカードと見出しの丸、タイトル戦の入口のカード・年の一覧の丸。写真の無い人と読めない人の出方が同じ頭の1字になるか、明暗の配色でも読めるか（撮った画像はログに添付）。その後、返事の材料を報告に書く: 「入れてよい」か「直してほしい点がある」か、直してほしい点（ファイル・関数・何が起きるか）、SRV がマージの前にすること、確かめられなかった所

## 止まる条件
- work/1219-srv-img が無い、またはすでに cloudflare にマージ済み（その旨を書いて止まる）
- 調べるために work/1219-srv-img・cloudflare のコード・生成物・シート・ワークフローを変える・動かす必要が出た（変えずに、分かった所までを書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（返事の材料〈入れてよいか・直してほしい点・SRV がマージの前にすること〉を、動画とタイトル戦に分けて報告の先頭に置く）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-VTR-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1220-VTR-01` のコミットなし、`VTR` の識別子のコミット・ログなし（`git fetch --unshallow` の後に全ブランチで確認）。issue の指定なし（state の確認は対象外）。実装を含まないので0章ゲートは対象外。「マージ:」は条件つきでない。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 手順0: 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 作業ブランチ: origin/work/1220-vtr・ローカルとも無いため `git checkout -b work/1220-vtr origin/cloudflare` で作成
- work/1219-srv-img はあり、未マージ（`git merge-base --is-ancestor origin/work/1219-srv-img origin/cloudflare` が偽）。先端は 9cef3bddbc

## 報告

- 状態: 作業中
- ブランチ: work/1220-vtr
- ログ: https://github.com/retroeater/mj/blob/work/1220-vtr/docs/logs/CHAT-1220-VTR-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1220-vtr
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e198a000）: https://github.com/retroeater/mj-logs/tree/main/guide/e198a000

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e198a000.md

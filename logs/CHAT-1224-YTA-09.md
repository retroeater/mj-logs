# CHAT-1224-YTA-09

- 着手日時: 2026-12-24
- 対象issue: #823・#799
- ブランチ: work/1224-yta-pub
- 着手時HEAD: 8d1833caf2

## 指示

【Claude作成】Claude Code 向け指示：番組「役満」/yakuman/ の題と検索欄の文言を直してマージし、公開（#823）の変更を作業ブランチに用意して、公開のマージの手前で止まる

Chat-Ref: CHAT-1224-YTA-09

マージ: 条件つき承認（対象は手順1だけ。手順2の公開の変更は判断待ちで止まる）

貼る時機: いつでも（CHAT-1224-YTA-08 はマージ済み）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-yta-pub を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-yta-pub の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-yta-pub を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
未公開の `/yakuman/` を、公開の直前まで進める。公開しなくても入れられる直しは先に本番へ入れ、公開そのもの（検索・メニュー・サイトマップへの掲載）は、2026-12-25 の朝の運行の確認の後に、平野さんの1行で入れられる形にしておく。

### 決定（2026-12-24、平野さん）
- 題（`<title>`）は「役満の動画一覧 国士無双・四暗刻・大三元等 | 番組 | ryoei.pro」
- 検索欄の文言は「選手名・役満で検索」
- メニューの位置は放送対局のすぐ下（放送対局・役満・帰り道・プロテスト・Mつく・女流勉強会）
- 公開の時期は 2026-12-25 の、朝の確認の後
- 今日のうちに、マージして公開の直前まで進める

### 前提（チャット側。平野さんの決定ではない）
- 事実（2026-12-24 に Bing の Keyword Research で見た。9/24〜12/21 の表示回数）: 国士無双 約2,200、役満 約1,100、四暗刻 814、役満とは 560、役満一覧 558、麻雀 役満 114、「役満 動画」は数字なし。#823 の「題を決める前に検索数を見る」は済み
- 事実: 在籍者以外の動画が掲載 Y に20本あり（CHAT-1224-YTA-08）、平野さんが 12/25 04:00 までにシートで N にする予定。まだなら、手順1・2の生成物に残っていてよい（公開のマージの前に0本を確かめる）
- チャット側の判断:
  - 大見出し（h1）は「役満」のまま。og:title は docs/notes/ogp.md の考え方で Code が決める
  - meta description は、題と重ならない今の形をもとに「最新の動画から」を外し、「YouTubeチャンネル「日本プロ麻雀連盟」の役満の和了の動画N本を、選手名や役名で検索できます。」にする
  - 検索欄の読み上げ（aria-label）も、文言に合わせて「役名」を「役満」にする。ヒーローの説明文は変えない
  - 効果は、自ドメインの計測（`yakuman` の名前は登録済み）と Search Console で、公開の1か月後に見る。公開前は noindex なので、残す基準値は無い。#823 に書く
  - トップページの「番組」の面と、選手の個別ページの「番組」の面に役満を出すかは、別に伺うので変えない

## 手順
1. 題・meta description・検索欄の文言を直して作り直し、テスト・検査・自己レビューの後にマージする。noindex と、どこからもリンクしない状態は変えない
2. 同じ作業ブランチで、#823 の「段2のチェックリスト」の「着手前」と「変更」を行う（noindex を外す、メニュー、サイトマップ、`llms.txt`、canonical、「未公開」と書いた文書・コメント・テストの直し）。テスト・検査・自己レビューと、プレビューでの確かめ（役満のページと ≡ のメニュー。360・390・1280px）まで済ませ、**cloudflare へはマージせずに判断待ちで止まる**。≡ のメニューと役満のページの画像を `docs/logs/CHAT-1224-YTA-09/` に置く
3. ログの「判断が必要なこと」に公開のマージの可否を書き、`マージ可 CHAT-1224-YTA-09` を受けたときにすることを `## 経過` に書いておく: (a) cloudflare を取り込む (b) 作業ブランチで役満を作り直し、在籍者以外の動画が0本であることを `scripts/check_yakuman_members.py` と同じ判定で確かめる（1本でもあればマージせずに動画ID を報告する） (c) テストと検査をやり直してマージする (d) #823 の「公開後の確かめ」のうち Code でできるものを確かめ、#799・#823 に公開の日とマージの SHA を書く。#799 はシートの空欄の行が残っていれば閉じない

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。03:45〜05:00 JST は避ける。

## 止まる条件
- 手順1の差分が、役満のページ・その生成とテスト・関係する文書のほかに及ぶ（マージしない）
- 手順2で変わる公開中のページの見た目が、≡ のメニューに「役満」が1行増えることのほかにある
- #823 が閉じている、他セッションの着手中コメントがある
- 未マージの work/ ブランチが `navbar.js` のメニューの項目・`generate_yakuman.py` の同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（手順1だけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-YTA-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示の末尾・雛形の行・同じ Chat-Ref のコミット・issue の state・他セッションの着手中コメント: 問題なし
- 未マージの `work/` ブランチとの重なり: 止まる条件（メニューの項目・`generate_yakuman.py` の同じ箇所）に当たるものは無い
  - `work/1221-top`: `navbar.js` のメニューの末尾・`llms.txt`・`sitemap-pages.xml` に「はじめての方へ」を足している。役満の行とは別の箇所。後から入る側は `test_navbar.py` の件数を直す
  - `work/1224-srv`: `generate_yakuman.py` の `render_content()` の呼び出しの、こちらが変える行の隣の行（`theme="video"` を外す）。両立する隣り合う行
  - `work/1224-srv`: `navbar.js` の番組のページの分岐のコメント。「役満の一覧〈#799、未公開〉」と同じ行を変えているので、**このコメント1行だけ公開の変更から外した**（下の「公開のとき」で直す）

### 手順1: 題・説明文・検索欄の文言（マージ済み）

- 題・meta description・検索欄の文言・読み上げを決定のとおりに直した。h1・ヒーローの説明文・noindex は変えていない
- og:title は「役満 | 番組 | ryoei.pro」のまま（Code の判断）。X のカードは題が絵に重なるので短くし、ほかの番組の一覧と同じ形にそろえた（`docs/notes/ogp.md`「タイトルの決め方」）
- 生成が止まらないことの確かめ（`check`、#823 の「着手前」）: https://github.com/retroeater/mj/actions/runs/51496709249 は「通りました（224本）」
- 自己レビュー（新しい文脈のサブエージェント）: 要修正なし。任意2件は、手順2で消える表記と、共有の部品に及ぶ文言なので直さない
- テスト: Python 4,496件・JS 607件とも OK。check-assets は success（https://github.com/retroeater/mj/actions/runs/51496997800 ）
- マージの範囲: `8d1833caf2..526f4e9128`。Workers Builds は success、マージで起動した再生成（https://github.com/retroeater/mj/actions/runs/51497234894 ）も success。本番の `/yakuman/` は新しい題と検索欄の文言で、noindex が付いている（curl）

### 手順2: 公開の変更（作業ブランチだけ。マージしていない）

- noindex を外して自分自身の canonical を付け、メニューの放送対局のすぐ下・`sitemap-pages.xml`・`llms.txt` に載せた。「未公開」と書いた文書・コメント・テストを直した
- 生成物 `yakuman/index.html` の cloudflare との差は、noindex が消えて canonical が付いた2行だけ（再生成 https://github.com/retroeater/mj/actions/runs/51497407081 ）
- 自己レビュー（別の新しい文脈のサブエージェント）: 要修正なし。任意4件（生成物に noindex が無いことの検査、文書の件数・列挙の3か所）はすべて直した
- テスト: Python・JS とも全件 OK。check-assets の結果は下の「検査」
- プレビューでの確かめ（headless Chrome、360・390・1280px）: メニューは20行で、「動画」の面に放送対局・役満・帰り道・プロテスト・Mつく・女流勉強会の順。役満のページでは「役満」に今いる印が付く。連盟プロのページのメニューから役満を押すと開く。横のはみ出し・JS のエラーなし。noindex なし、canonical は `https://ryoei.pro/yakuman/`
- 公開中のページで変わるのは、メニューの1行だけ（ページが読むファイルの変更は `navbar.js`・`navbar.min.js` の1行だけ）
- 画像: `docs/logs/CHAT-1224-YTA-09/` の `menu-360.jpg`・`menu-390.jpg`・`menu-1280.jpg`・`page-360.jpg`・`page-390.jpg`・`page-1280.jpg`

### `マージ可 CHAT-1224-YTA-09` を受けたときにすること

1. `git fetch` して `origin/cloudflare` を取り込む。`work/1224-srv` が先に入っていれば、`generate_yakuman.py` は両方の行を残す。その後、`navbar.js` のコメントの「〈#799、未公開〉」を「〈#799〉」に直し、`python3 scripts/build_js_min.py` を流す（`work/1224-srv` が未マージなら直さずに、報告に残しとして書く）
2. シートを使う実行が無いことを見て、作業ブランチで役満を作り直す（`regenerate-page.yml`、`target_page=yakuman`）
3. 在籍者以外の動画が0本であることを確かめる: 作業ブランチで `update-live-channel.yml` を `apply=false` で手動実行し（書かない）、段「番組「役満」 在籍者以外の動画を調べる」の本数を見る。1本でもあれば、マージせずに動画ID を報告する。手順2と3の間にシートが変わりうるので、2の後に3を行い、ページの本数がその段の「掲載 Y」の本数と合うことも見る（見られなくなった動画の分だけ少ないのはよい）
4. テスト全件・check-assets をやり直し、`check_before_merge.py merge` を通してマージする
5. 公開後の確かめ（#823）: Workers Builds の結果、本番のページが 200 で noindex が無い（応答ヘッダの `x-robots-tag` も）、本番の `navbar.min.js`・`sitemap-pages.xml`・`llms.txt` に URL がある、headless Chrome でメニューから開ける
6. #799・#823 に公開した日とマージの SHA を書く。#799 はシートの「掲載」の空欄の行が残っていれば閉じない。#823 は平野さんの確かめ（実機・Search Console・X と LINE のカード）が残る間は開けておく

### 検査

- 手順2の最後の版 1a81cec345 で check-assets は success（https://github.com/retroeater/mj/actions/runs/51497613692 ）。その後に足したのはこのログと画像だけ

### `マージ可 CHAT-1224-YTA-09` を受けた後（2026-12-25 18:09 JST ごろ）

- 受け取った文: `マージ可 CHAT-1224-YTA-09`
- cloudflare を取り込んだ（484コミット、`fea1015414`）。衝突は5ファイルで、どれも両立したので、cloudflare 側の文面に公開の変更を当て直した
  - `scripts/generate_yakuman.py`: `return render_content(meta, body_html, extra_head=wayhome.list_scripts(ASSET_PREFIX), count=len(sorted_episodes), asset_prefix=ASSET_PREFIX)`（cloudflare 側が `theme="video"` を外し、こちらが noindex を外した）
  - `llms.txt`: 放送対局の行は cloudflare 側の新しい文面。その下に役満の行
  - `docs/notes/ask-worker.md`・`cloudflare.md`・`design.md`: cloudflare 側の文面に、役満のパス・件数・「未公開」を外す直しだけを足した
- 残していた `navbar.js` のコメントの「未公開」を直した（`work/1224-srv` はマージ済み）
- 確認用の画像のフォルダを消した
- 取り込みの後のテスト: Python 4,641件・JS 719件とも OK
- 作り直し（https://github.com/retroeater/mj/actions/runs/51760903468 ）: 224本 → 229本
- 在籍者以外の動画: 0本。`update-live-channel.yml` を書かずに実行して確かめた（https://github.com/retroeater/mj/actions/runs/51761014349 ）。掲載 Y の229本はページの本数と一致
- 最後の版 `ed118d6a6f` のテスト: Python 4,641件・JS 719件・Worker 490件とも OK。check-assets は success（https://github.com/retroeater/mj/actions/runs/51761712588 ）
- マージの範囲: `d0449a6e16..ed118d6a6f`。Workers Builds と再生成は success
- 本番の確かめ: ページは 200、noindex と `x-robots-tag` なし、canonical は自分自身、229本。`navbar.min.js`・`sitemap-pages.xml`・`llms.txt` に URL がある。headless Chrome の360・390・1280px で、メニューから役満を開け、はみ出し・JS のエラーなし
- メニューは cloudflare 側の変更（`dfeccc5e59`）で、まとまりごとに畳む形になっていた。ほかの面のページでは「動画」を開くと役満が出る（連盟プロのページで確かめた）。並びは決定どおり
- 常設 issue #829 は、朝の時点の20本のまま開いている。次の朝の運行で書き換わる見込み

## 報告

- 状態: 完了
- ブランチ: work/1224-yta-pub
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1224-YTA-09.md
- 比較URL: https://github.com/retroeater/mj/compare/d0449a6e16...ed118d6a6f
- 確認用URL: https://ryoei.pro/yakuman/
- マージ: 済（手順1は 526f4e9128、公開は ed118d6a6f）
- issue: #823（公開した。平野さんの確かめが残るので開けたまま）・#799（公開の日と SHA を書いた。開けたまま）
- 判断が必要なこと: なし（回答: マージ可）
- 未確認の項目:
  - 平野さんの実機での見え方（メニューの「動画」→「役満」）、X と LINE のカード、Search Console の再送信と登録のリクエスト（#823 に列挙）
  - シート「役満」の「掲載」に空欄の行が残っているか（実行の出力に出ない。無ければ #799 を閉じられる）
  - 常設 issue #829 が次の朝の運行で0本に書き換わること
  - 仮置き: og:title は「役満 | 番組 | ryoei.pro」（X などのカードに出る題。`<title>` より短い）／ほかの案: `<title>` と同じ長い題にする／戻し方: `scripts/generate_yakuman.py` の `META` の `og_title` を消す
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed118d6a）: https://github.com/retroeater/mj-logs/tree/main/guide/ed118d6a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d0449a6e.md

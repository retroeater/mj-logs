# CHAT-1219-SNU-20

- 着手日時: 2026-12-19
- 対象issue: なし
- ブランチ: work/1219-snu
- 着手時HEAD: 57c0de6c03

## 指示

【Claude作成】Claude Code 向け指示：SRV-70 の差分（フリー素材の画像3点をやめる）のうち、最強戦の受け持ちの分を見る（調査だけ。何も直さない）

Chat-Ref: CHAT-1219-SNU-20

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SRV のチャットから、CHAT-1219-SRV-70（作業ブランチ work/1219-srv-img、未マージ）の差分のうち最強戦の受け持ちの分を見て、「入れてよい」か直してほしい点を返すよう頼まれた。チャット側は mj の差分を読めないので、Code が読んで材料を出す。この指示では何も直さない（work/1219-srv-img にも cloudflare のコード・生成物にも手を入れない。ワークフローは動かさない。変わるのはこの指示のログだけ）。

### 決定（平野さん）
- なし（この指示は、伝言への返事の材料を作るだけ。SRV-70 の中身の決定は SRV の系列のもの）

### 前提（チャット側。平野さんの決定ではない）
- SRV の伝言（2026-12-19）による SRV-70 の最強戦の分: `generate_saikyo_pages.py`（`AVATAR_FALLBACK`・`SUB_AVATAR_FALLBACK` を消した、`image_url()` は既定のアイコンを空にした、`build_player_html(player, unplayed, role="", slug="")`、未対局の行の印は span、`saikyo_vs_view` の data-avatar-fallback を外した）、`assets/saikyo.js`（`initialMark()` に名前の引数を足し、avatarFallback を外した）、生成物 saikyo/ 667
- 伝言の「見てほしい点」: 1. 自分の系列の今の作り・未マージのブランチと食い違いや重なりがないか　2. 関数の引数を変えた箇所で、ほかに呼んでいるところが漏れていないか。あわせて「#754 のコードの直し（原寸の写真を 3x で足す）と、同じ `generate_saikyo_pages.py` を触ります。重なりがあれば教えてください」
- CHAT-1219-SNU-19 は cloudflare にマージ済み（a134aa4a6f、再生成のコミット 2bb20d8161）。`build_player_html()` の srcset に原寸を 3x で足し、3x が取れないときの `assets/saikyo.js` の処理も確かめた。SRV-70 のログによると、work/1219-srv-img は 1ed6a6b699（origin/cloudflare）から作られ、今は origin/cloudflare より後ろ。1ed6a6b699 が SNU-19 のマージより前か後かは、チャット側は確かめていない（要確認）
- SNU の系列に未マージの作業ブランチは無い見込み（要確認）。残っている作業は、平野さんの SNS ブック【4】への入力（案2）と、その後の再生成と確かめだけ
- SRV-70 のログ（docs/logs/CHAT-1219-SRV-70.md）の「受け持ちの外のファイルと差分の要点（伝言用）」と、レビューの節を先に読む

## 手順
1. work/1219-srv-img の最強戦の分の差分（`scripts/generate_saikyo_pages.py`・`assets/saikyo.js`・その検査・saikyo/ の生成物の代表の数ページ・最強戦に効く style.css の行・docs/notes/saikyo-page-design.md）を読む。SNU-19 の直し（3x の srcset、docs の節）と同じ関数・行に当たるかを見る。作業ブランチに origin/cloudflare を取り込んだとき（手元の一時の場所で試すだけ。push しない）に衝突が出るか、取り込んだ後も 3x が出るか、最強戦の検査が通るかを確かめる
2. 見てほしい点を確かめる: 引数を変えた `build_player_html()`・`image_url()`・`initialMark()` と、消した定数・data 属性の、ほかの呼び出し元・読み手の漏れ（最強戦の年度ページ・トップ・個人成績・ランキング・対戦成績〈saikyo_vs_view〉・毎朝の写真の検知 `collect_saikyo_images.py`・pro/ など最強戦の部品を使う所）。写真の読み込み失敗の2段の処理（#406。srcset を外して src を読み直す → 代わりの絵）が、代わりの絵が頭の1字になった後も、1x・2x・3x のどれが失敗しても効くか。既定のアイコンを空にしたことで、写真の無い 125 人と SNS ブック【4】で差し替える写真の出方に食い違いが出ないか
3. 返事の材料を報告に書く: 「入れてよい」か「直してほしい点がある」か、直してほしい点（あれば、ファイル・関数・何が起きるか）、SRV がマージの前にすること（origin/cloudflare の取り込み・作り直しの要否など）、確かめられなかった所

## 止まる条件
- work/1219-srv-img が無い、またはすでに cloudflare にマージ済み（その旨を書いて止まる）
- 調べるために work/1219-srv-img・cloudflare のコード・生成物・シート・ワークフローを変える・動かす必要が出た（変えずに、分かった所までを書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（返事の材料〈入れてよいか・直してほしい点・SRV がマージの前にすること〉を報告の先頭に置く）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SNU-20.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 「指示」欄の末尾は、指示文の最後の行と一致している
- Chat-Ref の重複なし（`SNU-20` のコミットは無い）
- work/1219-srv-img はあり、未マージ（`git branch -r --no-merged origin/cloudflare` に出る）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無い
- SNU の系列の未マージの作業ブランチ: work/1219-snu（このログ）だけ

### 読んだ版
- 読み始めの先端は 87a7e3e507。報告を書く前に 9cef3bddbc（CHAT-1219-SRV-73 のログと決定だけ）へ進んでいた。増えたのは docs/logs・docs/decisions だけなので、下の結果はどちらの版にも当てはまる
- merge-base は 57c0de6c03（今の origin/cloudflare の先端）。SNU-19 の a134aa4a6f・2bb20d8161 を含む（チャット側の前提の「1ed6a6b699 が SNU-19 の前か後か」は、後から origin/cloudflare を取り込み済み〈992a9bec67〉なので問題にならない）
- SRV-70 のログの「受け持ちの外のファイルと差分の要点（伝言用）」と、レビューの節を読んだ。SRV-73 で、四角いカードの頭の1字は今の形（枠いっぱいの灰色の地と大きな字。丸にしない）に決まっている

### 手順1: SNU-19 との重なり・取り込み・検査
- `build_player_html()` の中で SNU-19 の srcset の行（1x・2x と原寸の 3x）は、そのまま残っている。SRV-70 が変えたのは、その下の img の `data-fallback` → `data-initial` と、写真が無いときの span だけ
- docs/notes/saikyo-page-design.md: SRV-70 が直したのは「代わりの絵」の2か所の文言で、SNU-19 の 3x の段落とは別の行
- 取り込み: ブランチは origin/cloudflare の先端を含むので、取り込んでも変わらない（衝突なし）。一時の worktree（detach。push しない）で確かめ、終わった後に消した
- 生成物: saikyo/ の 3x の数は SRV-70 の前後で同じ（4650 → 4650）。avatar.svg は 5567 → 0。写真の img に data-initial の無いものは 0、`data-avatar-fallback` は 0
- 検査: そのブランチの中身で `python3 -m unittest discover -s scripts/tests` は 3571 件 OK（skip 1）、`node --test scripts/tests/js/*.test.js` は pass 328・fail 0

### 手順2: 呼び出し漏れ
- `build_player_html()`: 呼び出し元は generate_saikyo_pages.py の2か所（出場者、司会・実況・解説）だけで、どちらも新しい引数に直っている。mtsuku の `generate_mtsuku_episodes.py` は docstring で名前を挙げているだけで、呼んではいない
- `image_url()`: 呼び出し元は `build_match()`（414・415 行）と `cast_player()`（623 行）。既定のアイコンで "" を返しても、`small_x_images()` の辞書の鍵は X の大きさつきの URL だけなので、`image_small` は空のまま（1x・2x の srcset は付かない）。`collect_saikyo_images.py` が使うのは `is_default_avatar()` と `load_rows()` だけで、`image_url()` も消した定数も使っていない。`research_candidates.py` が使うのは定数（TABLE_SIZE・RESULT_*・COL_*）と `text()` だけ
- `initialMark()`: assets/saikyo.js の中だけ（`handleImageError()` から）。assets/title.js・assets/top_ask.js・assets/league.js にある同じ名前の関数は、それぞれのファイルの中だけのもの
- 消した定数・data 属性: `AVATAR_FALLBACK`・`SUB_AVATAR_FALLBACK`・`avatarFallback`・`data-avatar-fallback` を読むものは、コード（scripts・assets・workers）と生成物に残っていない。テストの取り付け具（scripts/tests/js/suggest_pages.test.js 434 行）に `dataset: { avatarFallback: '' }` が残っているが、読む側が無くなっただけで、検査の結果には効かない
- 最強戦のページの `data-fallback` は、ヒーローと動画カードの ABEMA のサムネイル（代わりは img/ogp/saikyo/index-white.png）だけ。assets/saikyo.js の拾い上げは `img[data-fallback], img[data-initial]` なので、写真もサムネイルも拾う

### 手順2: 読み込み失敗の2段の処理（Playwright、本番には要求を出さない）
- 一時の worktree の saikyo/2011/20110430-s1.html を file:// で開き、pbs.twimg.com への要求を `page.route` で 6×6 の PNG に差し替えた。決めた URL だけ abort した（写真4枚）
- 1×1 の PNG では、倍率3 の画面で `naturalWidth` が 1/3 → 0 になり、成功も失敗に見えた。そのため 6×6 に替えた（SNU-17 の「2x で選ばれた画像は naturalWidth が半分」と同じ仕組み）

| 場合 | 画面の倍率 | 結果 |
|---|---|---|
| 1x（_200x200）が失敗 | 1 | srcset を外し、src（_400x400）が出る（4/4） |
| 1x と src が失敗 | 1 | 頭の1字の span（4/4。role="img"、aria-label は alt と同じ） |
| 2x（=src）が失敗 | 2 | すぐ頭の1字の span（4/4。currentSrc === src なので読み直さない。#406 からの形で、SRV-70 で変わっていない） |
| 3x（原寸）が失敗 | 3 | srcset を外し、src（_400x400）が出る（4/4） |
| 3x と src が失敗 | 3 | 頭の1字の span（4/4） |
| どれも成功 | 3 | 原寸が出る（4/4、srcset は残る） |

### 手順2: 写真の無い人と【4】
- 卓のページで写真の無いカードの人（名前の異なり）: cloudflare（img/avatar.svg の img）123 人、SRV-70（頭の1字の span）123 人。顔ぶれは diff で一致した。指示文の「125 人」は、この数え方（卓のページのカード・役の前置きを外した名前）では出なかった。数え方の違いとみて、食い違いとは扱っていない
- 【4】で差し替える写真:
  - X の URL のとき: これまでと同じく srcset（1x・2x・3x）が付き、失敗は上の表のとおりになる
  - X 以外の URL のとき: srcset は付かず、data-initial だけが付く。読めなければ、すぐ頭の1字になる（前は人型だった）
  - X の既定のアイコンのとき: 空の扱いになり、写真の無い人と同じ span になる（前は人型の img だった。見た目の扱いは、写真の無い人と同じになる）
- どの場合も、写真の無い人と、写真が読めない人の出方は同じ（頭の1字）になる。食い違いは無い

### 決定
- なし（指示文の「決定（平野さん）」はなし。作業中の回答もなし）。docs/decisions には足していない

## 報告

### 返事の材料（SRV へ）
- **入れてよい**（最強戦の分に、直してほしい点は無い）
- 重なり: SNU-19 の 3x の srcset（`build_player_html()`）と docs の 3x の段落は、そのまま残っている。SRV-70 の変更とは別の行で、取り込みの衝突も無い（ブランチは今の origin/cloudflare の先端 57c0de6c03 を含む）。生成物の 3x の数は前後で同じ（4650）
- 呼び出し漏れ: 無い。`build_player_html()` の呼び出しは2か所とも直っている。`image_url()` の "" は `small_x_images()`・`cast_player()`・`collect_saikyo_images.py` に効かない。`initialMark()` は saikyo.js の中だけ。消した定数・data 属性を読むものは残っていない
- 2段の処理: 1x・2x・3x のどれが失敗しても効く（倍率 1・2・3 の6つの場合で確かめた）。2x の失敗は、1x を試さずにすぐ頭の1字になる。これは #406 からの形で、SRV-70 で変わっていない
- 写真の無い人と【4】: 写真の無い人は前後とも 123 人で、顔ぶれも同じ。【4】の X 以外の URL は data-initial だけが付き、読めなければ頭の1字になる。既定のアイコンは写真の無い人と同じ形。食い違いは無い
- 直さなくてよいが気づいた点: scripts/tests/js/suggest_pages.test.js 434 行の `dataset: { avatarFallback: '' }` は、読む側が無くなった取り付け具（消してもよいし、残しても検査には効かない）
- SRV がマージの前にすること: マージの直前に origin/cloudflare を取り込み直す（今は先端を含むが、cloudflare が進めば要る）。最強戦の分は作り直しは要らない（cloudflare に最強戦の生成物の変更が入ったときだけ、saikyo_pages を作り直す）。check-assets の手動実行は SRV-70 のログの未確認の項目のとおり
- 確かめられなかった所:
  - 本番やプレビューで、実際の X の画像が読めないときの見え方（本物の 404 ではなく、手元の差し替えで試した）
  - 年度ページの行の丸（`build_avatar_html()`。3x の srcset は無い）の失敗時の見え方は、この指示では試していない（SRV-70 では変わっていない所）
  - 指示文の「125 人」の数え方

- 状態: 完了
- ブランチ: work/1219-snu
- ログ: https://github.com/retroeater/mj/blob/work/1219-snu/docs/logs/CHAT-1219-SNU-20.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-snu
- 確認用URL: なし（調査だけ）
- マージ: 済（518092beb5。ログのみ。fast-forward）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: 上の「確かめられなかった所」のとおり（本物の 404 での見え方、年度ページの行の丸、「125 人」の数え方）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 57c0de6c）: https://github.com/retroeater/mj-logs/tree/main/guide/57c0de6c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md

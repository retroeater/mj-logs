# CHAT-1223-AIV-01

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-aiv
- 着手時HEAD: 43ce22eb

## 指示

【Claude作成】Claude Code 向け指示：AI に読み違えられる HTML の直し3点（写真代わりの頭文字・優勝の無い選手の「獲得タイトル」・歴代優勝者の年）（プレビューで止まる）

Chat-Ref: CHAT-1223-AIV-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aiv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aiv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aiv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
AIO の改善案20個（2026-12-22 のチャット、識別子 AIV）の3・4・5。HTML の文字だけを読む AI やクローラーが、選手名・優勝の有無・優勝の年を正しく読み取れるようにする。

### 決定（2026-12-23、平野さん）
- 案3: 写真代わりの頭文字を HTML の本文から外し、CSS で描く（採用）
- 案4: 決勝には出たが優勝の無い選手について、説明文と面の見出しの「獲得タイトル」を直す。見出しは「決勝進出」に変える（採用。docs/decisions/pros.md の PRO-05 の仮置き G2〈優勝0回でも「獲得タイトル」の下に「すべての決勝進出」の1行だけ〉の見出しを置き換える）
- 案5: 大会ごとの歴代優勝者の一覧に年を足す（採用）
- 同じ20案の残りへの回答（この指示では作らない。docs/decisions/aio.md に記録する）: 2（Search Console の生成 AI レポートを月次で見る）・12（AI での言及の計測の再開、#230）・19（選手の構造化データに職業や受賞歴）は採用。7（大会トップに現状の一文）・8（選手ページの説明文を事実の要約に）・9（歴代一覧に決勝の2〜4位）・10（選手ページに通算成績と順位）・11（大会の説明文）・13（順位変動の最終順位の静的な表）・15（記録集のページ）は検討。17（一次情報のコラム）は却下

### 前提（チャット側。平野さんの決定ではない）
- 確かめた版は cloudflare の 43ce22eb。関数・行は動くので、実物で確かめ直す
- 記録の補足: 案2 は、#304 の (1) に「生成 AI」レポートのページ別の表示回数が既にある。残るのはクリックを足すかだけなので、この指示では #304 を変えない。案1・6・14・16・18・20 は確認中なので記録しない
- 案3:
  - 今は `<span class="… is-initial" …>荒</span>` の直後に名前の要素が続き、タグを落とした文字が「荒荒正義」になる
  - 生成で頭の1字を中身に書いている所（is-initial の検索で見つけた分）: `scripts/generate_pro_pages.py` の `photo_html()`、`scripts/generate_houou_pages.py` の `avatar_html()`、`scripts/generate_title_pages.py` の `photo_card_html()`・`row_avatar_html()`、`scripts/generate_saikyo_pages.py`（483・696行付近）、`scripts/generate_live_pages.py`（939行付近）、`scripts/lib/wayhome.py` の `card_photo_html()`。ほかに無いかも確かめる
  - 直し方の案: `player_photo_html()`（`scripts/lib/wayhome.py`）と同じく、中身を空にして `data-initial` に持たせ、CSS の `::before { content: attr(data-initial) }` で描く。`role="img"`・`aria-label`・`aria-hidden`・`data-slug` は今のまま残す
  - CSS は、`.mj-saikyo-photo`・`.mj-title-holder-photo` には `[data-initial]::before` の規則が既にある。`.mj-saikyo-n-avatar`・`.mj-houou-avatar`・`.mj-houou-suggest-photo`・`.mj-houou-player-photo`・`.mj-pro-photo` で、同じ字が同じ位置に出るようにする。`style.min.css` も決まりのとおり作り直す
  - 画面の JS が後から作る丸（`assets/*.js` の textContent）は、HTML の本文に入らないので変えない。JS が作った丸と生成した丸が、同じ見た目のまま並ぶことを確かめる
- 案4:
  - 該当は、「獲得タイトル」の面のある298人のうち179人（2026-12-23 に pro/ の生成物を数えた値。シートの変化で動く）。例は pro/ryoei.hirano.30/ と pro/taku.ayukawa.19/
  - 直す所は `scripts/generate_pro_pages.py` の `description_of()`（`held` の「獲得タイトル」の条件）と `titles_panel()`（見出し）。優勝の無い人は、どちらも「決勝進出」にする。description・og:description・ページ末尾の段落が同じ関数から出ることを確かめる
  - 「すべての決勝進出（N件）」の行・行き先・面の位置・面の id は変えない。優勝のある人と、決勝に出ていない人の表示は変えない
  - AI 検索のプロフィール（`ask_profiles()`・`workers/ask/`）は変えない
- 案5:
  - 対象は `scripts/generate_title_pages.py` の大会ページ（`taikai_holders()` → `row_html()`）だけ。期ページの行は変えない
  - 年は `period_year()`（決勝日の年、無ければ西暦の期の数字、どちらも無ければ空）を使う。期が西暦の大会（麻雀日本シリーズなど）は同じ数字が2回並ぶので足さない。年が空の期には何も出さない
  - 出し方の案: 行の右端（› の手前）に灰色で「2026年」。期ページの順位と同じ部品（`.mj-saikyo-n-place`）の見た目にそろえる。期の列を広げて「第42期（2026年）」とする形は、360px で名前の幅が狭くなるので第2案とする
- この指示の識別子 AIV は、chat-ids と logs/ に無いことを確かめて選んだ

## 手順
1. 受け入れの検査を先に書き、直す前のコードで落ちることを示す: (a) 生成した HTML の `.is-initial` の中身が空で `data-initial` がある (b) 優勝の無い人の説明文と見出しに「獲得タイトル」が出ず「決勝進出」が出る。優勝のある人は今と同じ (c) 大会ページの行に年が1回だけ出て、西暦の期には足されない。続けて案3・4・5を入れ、頭の1字を期待している既存のテストも直す
2. 影響するページの生成物を作業ブランチに入れ、プレビューで見えるようにする（シートの鍵が無いときの作り方は docs の決まりに従う）。直す前と後の差分を種類に分けて数え、想定外の行は全部ログに書く。sitemap の lastmod が動くページの数も書く
3. 撮り比べる。案3 は、頭文字の丸・四角のある型ごと（pro/ のトップと個別、鳳凰戦のランキング、タイトル戦の大会ページと入口、最強戦の行とカード、放送対局、番組の各話）に直す前と後を比べ、字・位置・大きさが同じことを確かめる。案5 は 360・390・1280px と文字の拡大 200% で、いちばん長い名前の行の折り返しと切れを見る。WebKit の 390px を入れ、無ければ docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり入れて試す。案4・5 の画像は作業ブランチの `docs/logs/CHAT-1223-AIV-01/` に置く。docs/notes/pro-pages.md・title-pages.md・design.md の当たる行を直し、自己レビュー（docs/notes/self-review.md）を受けてから止まる

## 止まる条件
- 前提の関数・要素が実物に無い
- 同じ論点の open issue か、着手中のコメントがある
- 案4 の対象が 179人から ±5人を超えてずれる
- 案3 で、頭文字の字・位置・大きさ・色が直す前と変わる型が残る（その型だけ外して進め、外した型と理由を報告に書く）
- 差分が次のほかに出る: 頭文字の span の中身と `data-initial`、優勝の無い人の説明文と見出し、大会ページの年、それに伴う CSS・テスト・docs・sitemap の lastmod、シートの変化で説明できる行
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、上に挙げた関数・CSS の規則の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる案だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）。タイトル戦の入口の写真カードは CHAT-1223-UIX-02 が変えていると知っている

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（氏名と優勝の有無を結びつけた一覧は書かず、人数だけにする。例に挙げた2人は書いてよい）
- 上の決定を docs/decisions/aio.md に記録し、案4 は pros.md、案5 は title.md にも書く。pros.md の G2 に置き換えの印を付ける
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AIV-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 808cb0c4）: https://github.com/retroeater/mj-logs/tree/main/guide/808cb0c4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/808cb0c4.md

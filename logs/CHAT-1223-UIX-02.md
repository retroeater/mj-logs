# CHAT-1223-UIX-02

- 着手日時: 2026-12-23
- 対象issue: なし（#528 の G1-10 に結果をコメントする）
- ブランチ: work/1223-uix
- 着手時HEAD: 43ce22eb

## 指示

【Claude作成】Claude Code 向け指示：タイトル戦の写真カードに期を足し、名前の下を暗くする（プレビューで止まる）

Chat-Ref: CHAT-1223-UIX-02

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-uix を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-uix の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-uix を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
UI の改善案（2026-12-22 のチャット、識別子 UIX）の15と16。タイトル戦の入口で、いつの期のタイトルホルダーかが分かり、写真によらず名前が読めるようにする。

### 決定（2026-12-23、平野さん）
- 案15: 現タイトルホルダーのカードは案A（上の帯に期を足す。見本は「第51期 王位戦」）で作り、プレビューを見てから決める（名前の下に年を出す案B は選ばなかった）
- 案16: 写真カードの名前の下を今より暗くして、名前を読みやすくする（採用）
- 同じ20案の残りへの回答（この指示では作らない。docs/decisions/site-review.md に記録する）: 1（獲得タイトルに年）・6（放送対局の横スクロールバーを細く）・8（決勝の段を一番上にし、ライブの段から決勝を除く）・9（メニューの説明。文面は別に確かめる）・10（鳳凰戦トップに値を出す）・13（ランキングなどの★）は採用。4（順位変動の節）は案A（済んだ節は薄く、表示中だけ濃く）、12（選手ページの属性）は案A（字をリンクの色に）で採用。14（連盟プロの「先頭へ戻る」、2026-12-22 に採用）の形は右下の丸いボタン。17（PC の左右の矢印）・19（AI 検索のアイコンに文字）は見送り。18（トップの入口）は保留

### 前提（チャット側。平野さんの決定ではない）
- 確かめた版は cloudflare の 43ce22eb。関数・行は動くので、実物で確かめ直す
- 案15:
  - 帯は `scripts/generate_title_pages.py` の `holder_card_html()`（`taikai.name` を渡している）と `photo_cards_html()`（帯の字数から `--mj-title-taikai-em` を出す）。期は `entry_period(entry)` の表記を使う
  - 期が西暦の大会（麻雀日本シリーズ・女流プロ麻雀日本シリーズなど）と、期の数え方が無い・1回だけの大会（リーチ麻雀世界選手権など）の書き方は、期ページの正式名称と食い違わない形を選び、20枚の帯の文字を全件の表で報告する（要確認）
  - いちばん長い「女流プロ麻雀日本シリーズ」は今も2行。帯の字の大きさは全カードで1つの値（字数の最大から決まる）なので、期を足すと全カードの字が小さくなりうる。字の下限 14px は変えず、期を1行目・大会名を2行目に分ける形も試し、写真の顔が隠れない方を選んで理由をログに書く
  - 年で絞ったときのカード（`assets/title.js` の `card()`）は変えない。同じ年に2期以上ある大会の帯は「大会名 期」の順（docs/decisions/title.md、2026-10 の NEN の決定）で、見本の「期 大会名」と順が逆になる。そろえるかは「判断が必要なこと」に書く
  - 代替文字（alt）と読み上げにも期が入る形にする。カードの行き先（大会ページ）は変えない
- 案16:
  - `style.css` の `.mj-title-holder-name` は、下端 55% の黒から上端の透明へのグラデーションと文字の影。写真の中の字（看板など）と名前が重なると読みにくい（例: 麻雀日本シリーズのカード）
  - `style.css` のコメントに、`live/` の名前のラベルも同じ値と書いてある（2170行付近）。同じ見せ方の部品（`live/`・最強戦の写真カードの名前）を洗い出し、値を1か所で変えて全部にそろえるか、title/ だけにするかを、影響の範囲と一緒に報告する。この指示で変えるのは title/ と、同じ値を共有している部品まで
  - 濃さは2案（下端 .75 と .85 くらいを目安に、文字の高さの範囲で十分に暗い形）を撮り比べ、名前の字の帯の範囲で、明るい写真でも 4.5:1 以上になる薄い方を選ぶ。比は計算式（WCAG 2.x の相対輝度）で出し、値をログに書く
- 平野さんの確かめ用に、直した所の画像を作業ブランチの `docs/logs/CHAT-1223-UIX-02/` に置く（置き場所と読み方は docs/notes/cloudflare.md「work/ ブランチのプレビュー」）

## 手順
1. 案15 を入れる。`title/index.html` の生成物も作業ブランチに入れ、プレビューで見えるようにする（シートの鍵が無いときの作り方は docs の決まりに従う）。360・390・1280px と文字の拡大 200% で、帯の行数・字の大きさ・切れの有無を20枚すべて測る
2. 案16 を入れる。明るい写真・暗い写真・写真の中に字がある写真・写真の無いカード（頭の1字）の4種類で、直す前と後を撮り比べる。`.is-text-large`（文字を写真の外に出す形）が今のまま働くことも確かめる
3. 関係するテストと docs/notes/title-pages.md・docs/notes/design.md（写真カードの行）を直し、自己レビュー（docs/notes/self-review.md）を受けてから止まる。撮り比べには WebKit の 390px を入れ、無ければ docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり入れて試す

## 止まる条件
- 前提の関数・要素が実物に無い
- 同じ論点の open issue か、着手中のコメントがある（#528 の G1-10「写真の上の名前のコントラスト」は同じ論点として知っている。止まらず、結果をコメントに書く。本文・状態・ラベルは変えない）
- 未マージの work/ ブランチが、上に挙げた関数・CSS の規則の同じ箇所を変えている（同じファイルの別の箇所なら止まらず、ログに書く。重なる件だけ外して進め、全部が重なるときだけ止まる）
- title/ の入口と、同じ値を共有している写真カードの名前のほかの見た目が変わる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-UIX-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 43ce22eb）: https://github.com/retroeater/mj-logs/tree/main/guide/43ce22eb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/43ce22eb.md

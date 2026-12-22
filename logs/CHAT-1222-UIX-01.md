# CHAT-1222-UIX-01

- 着手日時: 2026-12-22
- 対象issue: なし
- ブランチ: work/1222-uix
- 着手時HEAD: 183fb84

## 指示

【Claude作成】Claude Code 向け指示：UI の小さな直し3件（外部リンクの印・タイトル戦の検索0件・放送対局のヒーローの左端）

Chat-Ref: CHAT-1222-UIX-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-uix を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-uix の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-uix を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
UI の改善案20個（2026-12-22 のチャット）のうち、採用になった3件を直す。押す前に行き先が分かる・0件のときに次の手が分かる・PC で題名の位置が本文とそろう、の3つ。

### 決定（2026-12-22、平野さん）
- 新しいタブで外部へ出る行は、右端の印を「›」から外部リンクの印（↗）に替える（案2の採用）
- タイトル戦の検索が0件のときの文言を、選手だけでなく大会名でも探せる欄に合った文に直し、入力を消すボタンを添える（案3の採用）
- 放送対局の各ページのヒーローの題名と再生ボタンを、PC 幅で本文の列の左端にそろえる（案5の採用）
- 同じ20案への回答（この指示では作らない。docs/decisions/site-review.md に一緒に記録する）: 7（押した手応えの統一）・14（連盟プロの「先頭へ戻る」、#251）は採用。11（長い対局名を2行まで折り返す）は却下で、いまのままでよい。20（PC でトップを2列にする）は保留。1（獲得タイトルに年）・4（順位変動の表示中の節）・6（横スクロールバー）・8（ライブと決勝の重複）・9（メニューの説明）・10（鳳凰戦トップの値）・12（選手ページの属性の見た目）・13（ランキングなどの★）・15（現タイトルホルダーのカードの期・年）・16（写真カードの名前の地）・17（PC の左右の矢印）・18（トップの入口）・19（AI 検索のアイコン）は検討中で、イメージを見てから決める

### 前提（チャット側。平野さんの決定ではない）
- 確かめた版は cloudflare の 183fb84。関数・行は動くので、実物で確かめ直す
- 外部の行の印:
  - 「›」は `scripts/generate_houou_pages.py` の `MENU_CHEVRON`（`scripts/generate_pro_pages.py` の `CHEVRON` が参照）と、`assets/top.js`・`assets/nav.js` の `CHEVRON`。外部の行に出しているのは、`generate_pro_pages.py` の書籍（1404行付近）・予定（1485行付近）、`generate_top_page.py` の書籍（591行付近）・予定（665行付近）、`assets/top.js` の 570・741 行付近（行き先が https のとき）。`assets/nav.js` の 286 行付近（AI 検索の答えの行）と記事の行も同じ形かを確かめる（要確認）
  - 外部リンクの印は `assets/league.js` の `EXTERNAL_ICON`（鳳凰戦の個人成績の進行中の期の行）に既にある。同じ形を使い、右端の位置と占める幅は「›」の行とそろえる（内と外の行が混ざる面で右端がずれないように）。大きさ・線の太さは「›」と並べて重く見えない値を選び、理由をログに書く
  - 対象は「target="_blank" の行で、右端に › があるもの」。写真・SNS のアイコン・本文中のリンクは変えない。読み上げの「（新しいタブで開く）」はそのまま残す
- タイトル戦の0件:
  - `assets/title.js` の `applyFilter()`（734行付近）と `showFilteredOut()`（776行付近）。文面の案: 大会の行も選手も0件のとき「該当する選手・タイトル戦はありません」とボタン「入力を消す」。大会の行が出ていて選手だけ0件のときは、文もボタンも出さない案（要確認。今は大会の行が出ていても「該当する選手はいません」が出るはず）
  - 絞り込みのせいで0件のとき（「絞り込みを外すとN人います」と「絞り込みを解除」、2026-12-11 の決定）は今のまま。このときは「入力を消す」を重ねない
  - ボタンの形は「絞り込みを解除」（`.mj-pro-filter-clear`）に合わせる。働きは欄の右端の「×」と同じ（空にして検索前の表示に戻し、欄へフォーカス）。読み上げの欄（role="status"）の外に置く
  - 「選手はいません／選手がいません」のゆれを全ページでそろえる件は #734 の段8 の範囲なので、ここでは触らない
- ヒーローの左端:
  - `style.css` の `.mj-video-hero-content`（max-width 720px、左右 clamp(16px, 5vw, 48px)、左寄せ）。下の本文 `.mj-video-episodes` とパンくずは max-width 1100px の中央寄せなので、広い画面で題名だけが左へ離れる
  - 対象は `.mj-live-detail` のページ（975ページ、チャット側が数えた）だけ。番組の各話・最強戦の卓（同じヒーロー）には広げない。最強戦の卓も同じずれがあるので、報告に「同じ直しで済むか」だけ書く
  - 背景の絵は画面いっぱいのまま。文字の幅の上限（720px）も変えない。CSS だけで済み、HTML の再生成は要らない見込み（要確認）
- 平野さんの確かめ用に、直した所の画像を作業ブランチの `docs/logs/CHAT-1222-UIX-01/` に置く（置き場所と読み方は docs/notes/cloudflare.md「work/ ブランチのプレビュー」）。誕生日の印など、名前と属性が並ぶ画像は置かない

## 手順
1. 外部の行の印を替える。作業ブランチで生成物を作り直せないときは（シートの鍵が無い）、生成済みの HTML を同じ規則で置き換えるか、作業ブランチで再生成のワークフローを動かすかを docs の決まりに従って選び、プレビューに反映させる。替えた行の数を、ページの型と面ごとの表で報告する。替えた後に「target="_blank" で › の行」が残っていないことを数え、テストを1本足す
2. タイトル戦の0件の文言とボタンを直す。確かめは、(a) 選手も大会も0件 (b) 大会だけ当たる (c) 選手だけ当たる (d) 絞り込みのせいで0件 の4通りと、ひらがなの変換中・指（touch）・360px。関係するテストと docs/notes/title-pages.md の記述も直す
3. ヒーローの左端をそろえる。360・390・1100・1280・1920px で、題名の左端と本文の見出しの左端の差（px）を直す前と後で表にする（スクロールバーのある幅でも測る）。360・390px は直す前と同じであること。文字の拡大 200% で切れが無いことも見る。明暗・WebKit の 390px の撮り比べを入れ、WebKit が無ければ docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり入れて試す

自己レビュー（docs/notes/self-review.md）を受けてから止まる。

## 止まる条件
- 前提の関数・要素が実物に無い、または3件のどれかが既に直っている（その件だけ外して残りを進め、外した理由を報告に書く）
- 同じ論点の open issue か、着手中のコメントがある
- 未マージの work/ ブランチが、上に挙げた関数・CSS の規則の同じ箇所を変えている（同じファイルの別の箇所なら止まらず、ログに書く。重なる件だけ外して進め、全部が重なるときだけ止まる）
- 外部の行の印の置き換えで、サイトの中へ行く行の印まで変わる
- 3件の範囲の外の見た目を変える必要が出た

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用のページは、トップ・書籍のある選手ページ・タイトル戦の入口・放送対局の個別ページの4つ。プレビューの URL の書き方は docs の決まりに従う）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-UIX-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 183fb842）: https://github.com/retroeater/mj-logs/tree/main/guide/183fb842

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/183fb842/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/183fb842/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/183fb842/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/183fb842/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/183fb842/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/183fb842/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/183fb842.md

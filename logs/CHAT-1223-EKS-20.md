# CHAT-1223-EKS-20

- 着手日時: 2026-12-23
- 対象issue: 作成予定
- ブランチ: work/1223-eks
- 着手時HEAD: 681af9f2e7

## 指示

【Claude作成】Claude Code 向け指示：個人成績の「通算」のグラフの目盛りの頭の字の切れと「ワースト」の札の重なりを直してプレビューで止まり、サムネイルの枠（EKS-19 の A）が SRV の未マージのブランチで直るかを調べる
Chat-Ref: CHAT-1223-EKS-20
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1223-EKS-19 は完了）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-eks を使う（リモートにあり、CHAT-1223-EKS-19 でマージ済み）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
個人成績（鳳凰戦・女流桜花・WRC など）の選手の面「通算」のグラフで、(1) 左端の目盛りの頭の字（「+1729.9」の「+」、「▲116.5」の「▲」）が切れる、(2)「ワースト」の札が目盛りと左端の点に重なる、の2点を直し、プレビューで止まる。あわせて、タイトル戦の期のページのサムネイルの枠（EKS-19 の表1の A）が、未マージの work/1223-srv-bundle で直るかを調べる（調べだけ）。
決定（2026-12-23、平野さん）

* CHAT-1223-EKS-19 の一覧のうち、表1の A（サムネイルが読めないとき、WebKit で枠が正方形に伸びる）と、通算のグラフ（表4の1〈目盛りの頭の字が切れる〉・2〈「ワースト」の札の重なり〉）を直す（チャットの案1）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: A は、この指示では直さない。未マージの work/1223-srv-bundle（CHAT-1223-SRV-96、判断待ち）が、同じ部品に、読めない絵を透明の画像に替えて枠の地を見せる規則（style.css の `.mj-title-video-thumb img[src^="data:"]`）と scripts/generate_title_pages.py の変更を入れている。これで A が直る見込みがあり（要確認）、同じ箇所を EKS でも変えると衝突する。この指示では、そのブランチの中身で A が直るかを WebKitGTK で測るだけにする
* チャット側の判断: 表1の B（成績詳細の着順5桁の折れ）と C〜F は、この指示では扱わない
* チャット側の判断: 見た目が変わるので、マージは事前に承認しない。Code が実装してプレビューで止まり、チャット側が画像を見て、平野さんが見てから決める
* チャット側の判断: 目安は次のとおり。届かないものがあっても止まらず、届かない理由と残るものを書く
   * (1): 通算のグラフを持つ全部の選手（鳳凰戦・女流桜花・WRC・WRC-R・JPMLリーグの個人成績。データは各 `players/` の JSON）で、目盛りの文字の左端がグラフの枠（SVG の viewBox の左端）の内側にある。WebKitGTK と Chromium、360・390・430px
   * (2): 「ワースト」「ベスト」の札が、目盛りの文字・ほかの札と重ならない。線の点との重なりは、今より増やさない
* チャット側の案（直し方。今の作りに合う形を Code が選んでよい。選んだ形と理由を報告に書く）:
   * (1): assets/league.js の `trendChart()` は、左の余白が `TREND.left`（46px の固定）で、目盛りを `x: TREND.left - 4`・`text-anchor: end` で置いている。目盛りの文字の長さ（`fmt(max)`・`fmt(min)` の字数）から左の余白を決める形を第一の案にする（字数の少ない選手の見た目はできるだけ変えない）。目盛りの字を小さくする・桁を丸める・頭の字を省く形は採らない
   * (2): 札の位置を決める `label()` は、先に置いた札（`placed`）とだけ重なりを見ている。目盛りの文字の箱も避ける相手に入れる形を第一の案にする
* チャット側が実物で見たこと（`origin/cloudflare` 681af9f2e7、2026-12-23 18時台）:
   * assets/league.js の 48行目あたりに `TREND = { width: 380, height: 540, left: 46, right: 8, top: 44, bottom: 30 }`・`TREND_CHAR_W = 6.6`、`trendChart()` が目盛り3本（最高・0・最低）と札を描く
   * 未マージの work/1223-tds（CHAT-1223-TDS-01、判断待ち）が assets/league.js を変えているが、`trendChart()`・`TREND` の所ではない（別の箇所）。work/1223-srv-bundle は JS の圧縮も入れている（assets/league.js の読み方が変わるかは見ていない〈要確認〉）
   * scripts/tests/js/ に league_tip.test.js がある（`trendChart()` の検査があるかは見ていない〈要確認〉）
   * この2点の issue は無い（EKS-19 は起票していない）
* 計測は EKS-19 と同じ道具（WebKitGTK と Chromium。docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」）。GitHub Actions は使わない（生成物は変えない見込み。変えないと直せないなら止まる）

手順

1. issue を作り、直す前を測る。 同じ主題の issue をクローズ済みも含めて検索し、無ければ「個人成績の通算のグラフ: 目盛りの頭の字が切れる・ワーストの札が重なる」の issue を1つ作る（本文に EKS-19 の表4の1・2 の内容と画像のパス。ラベルは今の決まりのとおり）。着手中のコメントを書く。通算のグラフを持つ全部の選手について、目盛りの文字の左端のはみ出しと、札と目盛りの重なりを、直す前のコードで数える（選手の数と、はみ出しの大きい順の上位）。
2. 直す。 上の「前提」の案を出発点に (1)(2) を直す。検査を足す（CLAUDE.md「コード規約」の検査の決まり。直す前のコードで落ちることを確かめる）。assets/league.js を読むページを全部挙げ、通算のほかの面（期別・リーグなど）の見た目が変わらないことを確かめる。
3. A を調べる（調べだけ）。 work/1223-srv-bundle の中身を別の場所に取り出して手元のサーバで配り、title/houou/42.html のサムネイルを読めなくした状態を WebKitGTK と Chromium の 390px で測る（枠の大きさ。EKS-19 は cloudflare で WebKit 358×358px・Chromium 358×201px）。そのブランチには何も push しない。
4. 測って、プレビューで止まる。 手順1と同じ範囲を直した後で測る。新しい文脈のサブエージェントに差分をレビューさせる。WebKitGTK の 390px で、直す前と後を並べた画像を docs/logs/CHAT-1223-EKS-20/ に置く（目盛りが切れていた選手2人〈鳳凰戦・女流桜花〉、札が重なっていた選手1人、変わらないはずの選手〈目盛りが短い人〉1人）。作業ブランチを push し、Workers Builds のプレビューができたことを確かめ（docs/notes/cloudflare.md「work/ ブランチのプレビュー」）、マージせずに止まる。結果を issue にコメントで書く。

止まる条件

* 同じ Chat-Ref のコミットがある、同じ主題の open の issue に他のセッションの着手中のコメントがある
* 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。行番号・コミットの SHA の違いは止まらない）
* 未マージの work/ ブランチが、assets/league.js の `trendChart()`・`label()`・`TREND`・`TREND_CHAR_W`、style.css の `.mj-houou-candles`・`.mj-houou-tick`・`.mj-houou-trend-*` の規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 生成物（HTML・JSON）・生成スクリプト・通算のほかの面を変えないと直せない、新しい依存が要る
* 目盛りの短い選手のグラフの見た目（線・点・札の位置）が、直す前から 2px より大きく変わる（変わる選手の数と大きさを書いて止まる。左の余白を広げた選手は除く）
* テスト（`python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js`）が通らないまま、またはレビューの要修正が残ったままになる（プレビューで止まるときの報告に、通らないもの・残ったものを全部書く）
* WebKitGTK が入らない・測れない（Chromium だけで進めず、測れた所までを書いて止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。ブラウザ×幅ごとの直す前と後の数（目盛りがはみ出す選手、札が目盛りに重なる選手）、選んだ直し方と理由、見た目が変わった選手の数と変わり方、手順3の結果（work/1223-srv-bundle で A が直るか。枠の大きさ）、平野さんにプレビューで見てもらうページ（ページのパスと見る点。URL は書かない）、画像のパスを書く
* マージは冒頭の「マージ:」の行のとおり（マージしない。作業ブランチの push まで）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-20.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md

# CHAT-1219-SRV-67

- 着手日時: 2026-12-19
- 対象issue: #734
- ブランチ: work/1219-srv（origin/cloudflare から作った）
- 着手時HEAD: 1539745f0d（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：2026-12-18〜19 の決定（画像の粗さ・P4・HTML のコメント・Web Analytics・画像8点の出どころ・Worker のログ）を記録し、画像の差し替えの下調べをする
Chat-Ref: CHAT-1219-SRV-67
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1218-SRV-66 と別のセッションに貼ってよい。作業ブランチは別）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
チャットで平野さんが決めた7件を docs/decisions に記録し、画像の差し替え（使うのをやめる・代える・見直す）の次の指示のために、使っている箇所と今の形を調べて報告する。ページ・コード・設定は変えない。
決定（2026-12-18〜19、平野さん）

1. #754（直しようのない画像の粗さ）: 案A。最強戦の卓の選手の写真（元が 110px）だけ、大きい写真に差し替えられるかを最強戦の系列（SKD）に調べてもらう（チャット側が伝言を渡す）。title/ の入口の写真と動画のヒーローはこのままにする
2. P4 の基準: 案A。入力欄に1字打つたびの描き直しは、CPU を6倍遅くした 390px の画面で 200ms 以下（CHAT-1211-SRV-32 の P4。INP の「良い」の境と同じ数）
3. HTML のコメント: 案A。段4の測定で種類と量を数え、内部の事情が読めるものだけを洗い出してから直す（HTML の minify はしない、は 2026-12-11 の決定のまま）
4. 出どころがリポジトリから分からない画像8点（CHAT-1209-SRV-12・13 の報告の一覧）の出どころと扱い:
   * `img/125_arr_hoso.png`（exam/）: フリー素材。使わないようにしたい
   * `img/Mind_Games_KEY_VIS_4.3_RYOEI_PRIME_CLEAN_JAPANESE.webp`（r/）: ASICS より許諾済み
   * `img/profile-img.webp`（r/）: ASICS より許諾済み
   * `img/avatar.svg`（exam/ ほか）: フリー素材。サイトのほかのアバター画像で代えられるなら代えたい
   * `img/twitter.svg`（rh_results_detail.html）: フリー素材。X のアイコンに変えたい
   * `img/ogp.png`: Claude で作ったオリジナル画像
   * `favicon.ico`・`apple-touch-icon.png`: 自作のオリジナル画像。色・透過・大きさ・字などを、よりよくできるなら見直したい
5. Web Analytics が Cookie を使わない根拠: 案A。Cloudflare の公式ページ（https://www.cloudflare.com/web-analytics/ の「Cloudflare Web Analytics does not use any client-side state, such as cookies or localStorage, to collect usage metrics.」）を出典として記録する（本番で Cookie が付かないことは CHAT-1209-SRV-12 で確かめ済み）
6. #734 に移した小さな提案（コメントとテストだけ）: 案A。1本の指示でまとめて直す（CHAT-1219-SRV-68 で行う）
7. AI 検索の Worker（mj-ask）のログ: 案A。Workers Logs の呼び出しごとの記録（invocation logs）だけを止め、自前の console のログは残す（`observability.logs.invocation_logs: false`）。`workers/ask/` は AIC の受け持ちなので、チャット側が AIC へ伝言で頼む（この指示では Worker を変えない）

前提（チャット側。平野さんの決定ではない）

* 記録の置き場所は docs/decisions/site-review.md の新しい節（日付は 2026-12-19、Chat-Ref はこの指示）。7 は Worker の決定なので、docs/decisions の AI 検索の分野のファイルにも同じ1行を足すか、site-review.md に書いて参照を残すかは Code が決めてよい（理由をログに書く）
* 5 の出典の行は、`/about/` の根拠を書いている docs（CHAT-1209-SRV-12 の根拠の表を移した先。（要確認）見つからなければ docs/notes/cloudflare.md の Web Analytics の行）にも1行足してよい（ドキュメントのみ）
* 4 の画像のうち r/ の2点（ASICS の許諾）を `/about/` のクレジットに載せるかは、r/ が未公開（#656 は無期保留）なので今は載せない（チャット側の案。記録には「チャット側の案」と書く）
* 2 の基準を docs/notes/self-review.md の観点に足すかは、ガイド文の規則を足す変更なのでこの指示では行わない。足すなら入れる1行の案をログに書く（次に平野さんに単独で伺う）

手順

1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。上の「決定」を記録する
2. 画像の下調べ（ページは変えない）: (a) `img/125_arr_hoso.png`・`img/avatar.svg`・`img/twitter.svg` を使っている箇所を全件（生成スクリプト・テンプレート・HTML・CSS・JS）洗い出し、箇所ごとに画面の写真（390px・明暗）をログに添付する (b) avatar.svg の代わりに使えるサイトの既存の部品（頭の1字の丸 `.is-initial` など）と、twitter.svg の代わりの X のアイコン（サイトに既にあるものがあれば）を挙げる (c) `favicon.ico`・`apple-touch-icon.png`（と、あれば ogp.png 以外のアイコン類・`<link rel="icon">` の宣言）の今の形（大きさ・含む大きさの一覧・透過の有無・色・字）を調べ、ブラウザのタブ・iPhone のホーム画面での見え方の写真と、よくできる点の案（例: SVG のアイコンの追加、明暗の対応、余白）を、案ごとの良い点・悪い点つきで書く
3. 報告の「判断が必要なこと」に、2 の (a)〜(c) の直し方の案（推奨つき）と、self-review.md に足す1行の案を書く。ログ・決定の記録を cloudflare へ入れる

止まる条件

* 決定の記録の追記先に、矛盾する決定があり、どちらが正か判断が要る（同じ趣旨の記述があるだけなら置き換え・拡張してよい。処理を報告に書く）
* 手順2 で、ページ・コード・画像を変える必要が出た（変えずに報告する）
* 未マージの work/ ブランチが docs/decisions/site-review.md の同じ節を変えている（末尾の追記どうしは branch-operations.md のとおり解く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（変わるのは docs/decisions・docs/notes・docs/logs だけ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SRV-67.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1539745f）: https://github.com/retroeater/mj-logs/tree/main/guide/1539745f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1539745f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1539745f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1539745f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1539745f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1539745f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1539745f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/1539745f.md

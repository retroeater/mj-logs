# CHAT-1223-ABT-03

- 着手日時: 2026-12-23
- 対象issue: #740・#746（コメントだけ: #772・#656・#800）
- ブランチ: work/1223-abt
- 着手時HEAD: 41dfc7ada0

## 指示

【Claude作成】Claude Code 向け指示：/about/ の文面を最小限に縮め、共通ナビの ⓘ を戻してプレビューで止まる（#740・#746、CHAT-1223-ABT-02 の続き）
Chat-Ref: CHAT-1223-ABT-03
マージ: 判断待ちで止まる（未公開のページの公開・メニューへの掲載に当たるため）
貼る時機: いつでも（CHAT-1223-ABT-02 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-abt を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-abt への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1223-abt を続けて使う（ABT-01 の公開の準備に足すため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
`/about/` の文面を必要最小限まで縮め、ⓘ の入口と一緒に、平野さんがプレビューで確かめられるようにする。
決定（2026-12-23、平野さん）

* `/about/` の文面は必要最小限まで削る。クレジットなどは、載せなければならない内容だけを限界まで短くする。ABT-01 が挙げた文面の違い（three.js の行・「今日の一問」の説明・AI 検索の説明）も直す
* YouTube の説明は、CHAT-1223-YTA-03 の文（docs/decisions/site-review.md「2026-12-23（CHAT-1223-YTA-03、/about/ の YouTube の表記、#740）」）を、下の2文に置き換える。平野さんは下の YouTube の2文を見て選んだ（ほかの案は YTA-03 の文を残す形）
* `/about/` の前の文面の決定（site-review.md・cloudflare.md・quiz.md にある、項目5つの構成、「記録の扱い」の各文、「今日の一問」の2か所、クレジットの行）は、この決定で置き換える

前提（チャット側。平野さんの決定ではない）

* YouTube のほかの文は、チャットで全文を平野さんに見せ、直しの指示が無かったもの。最後の確かめはプレビューで行う
* ABT-02 のログの確認（外す表記が使うページにあること、YouTube のほかの文が今の動きと合うこと、ライセンスの表示）は、そのまま使ってよい。取り込みで変わった所だけを見直す
* Bootstrap Icons の行は、SRV がアイコンを差し替えるまで残す。取り込んだ後のコードで1つも使っていなければ、行を外してよい
* チャット側の判断: work/1223-mbf がマージされたので、ⓘ（#746）をこの指示で戻す。公開のときに一緒に出すか後にするかは、プレビューの後に平野さんに伺う
* 未マージの work/1221-top（≡ の末尾に「はじめての方へ」）・work/1223-jbk（`navbar.js`）・work/1223-gmf（`/about/` に「番組の「見た」の印」の段落）との重なりでは止まらない。後からマージする側が合わせる
* YouTube API Services の Developer Policies（https://developers.google.com/youtube/terms/developer-policies ）は、チャット側では検索結果の抜粋でしか読んでいない

文面（これをそのまま入れる。[ ] はリンクの文字）
運営者
プロ雀士・平野良栄の個人サイトです。日本プロ麻雀連盟の公式サイトではありません。 誤りの連絡は X の [@retroeater] へ。公式の記録と違うときは、公式の記録が正しいです。
記録の扱い
AI 検索: 質問の文（選手のページではその選手名も）を Anthropic（Claude API）へ送ります。質問と答えは改善のために記録し（Google スプレッドシートを含む）、90日を過ぎたら順に消します。 アクセス: Cloudflare Web Analytics と自前の集計で、閲覧・操作の数、画面の幅や再訪の区分などを数えます。Cookie は使わず、個人を見分ける値は持ちません。 お気に入り・最近見た選手など: この端末のブラウザにだけ保存します。 現在地: 送らず、保存しません。
クレジット
YouTube API Services で公開情報だけを取得し、動画の画像は YouTube から直接表示します。YouTube の情報を使うページには [YouTube 利用規約] が適用され、Google による情報の扱いは [Google プライバシーポリシー] のとおりです。 アイコンの一部: Bootstrap Icons（MIT License） ほかの出典は各ページに載せています。

* リンク先は今の定数（`YOUTUBE_TERMS_URL`・`GOOGLE_PRIVACY_URL`・`X_URL`）を使う
* 見出しは「運営者」「記録の扱い」「クレジット」の3つ。クレジットは表をやめて段落にする。meta description も中身に合わせて短くする

手順

1. `scripts/generate_about_page.py` を上の文面にし、使わなくなった定数・import・CSS（表の分）を消して作り直す。`scripts/tests/test_about_page.py` と、文面を前提にした文書（docs/notes/hit-worker.md の `/about/` の手順など）を合わせる。YouTube の2文は Developer Policies の原文（API クライアントの利用規約とプライバシーポリシーの節）と照らし、求められていて足りないことがあれば、文面は変えずに報告に書く。原文を読めなければ「未確認の項目」に書く
2. ⓘ を戻し（ABT-01 で外した分の revert と `design.md`・`style.min.css` の手直し）、ロゴの押せる範囲の変更と合わせて、明暗・幅 360・390・1280px、Chromium と WebKit で、重なり・はみ出しが無く、ⓘ が 44px 四方で押せることを確かめる
3. issue にコメントする: #772 に「公開のときに、今日の一問の記録を端末に保存することと計測の区分を `/about/` に短く足す」、#656 に「公開のときに three.js（MIT）と音の設定の扱いを確かめる」、#800 に「`/about/` は短い文面になる。「見た」の印は『お気に入り・最近見た選手など』の行に含められるので、段落は足さずに済む見込み」。CHAT-1223-ABT-01・ABT-02 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1223-ABT-03` を足す。テストと check-assets を通し、自己レビューの後、プレビューで止まる

止まる条件

* 上の文面に、今の動きと違う文がある（取り込みで YouTube・`/about/` の文がさらに変わっていたときを含む。ただし CHAT-1223-YTA-03 の文が入っていることは分かっているので止まらない）
* 360px の帯に ⓘ が入らず、今ある部品を小さくする・外す必要がある（ⓘ だけ外して、文面のほうは進めてよい）
* 変更が、`/about/`・ⓘ とその生成・テスト・文書のほかに及ぶ（ABT-01 の公開の準備の分を除く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、`/about/` の文面とそのテストの衝突は上の文面を採る。解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ABT-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/994aeef7.md

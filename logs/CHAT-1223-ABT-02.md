# CHAT-1223-ABT-02

- 着手日時: 2026-12-23
- 対象issue: #740（コメントだけ: #772・#656）
- ブランチ: work/1223-abt
- 着手時HEAD: 16ae0a386b

## 指示

【Claude作成】Claude Code 向け指示：「このサイトについて」/about/ の文面を、載せる必要のある内容だけに縮める（#740、CHAT-1223-ABT-01 の続き）

Chat-Ref: CHAT-1223-ABT-02

マージ: 判断待ちで止まる（未公開のページの公開に当たるため）

貼る時機: いつでも（CHAT-1223-ABT-01 は判断待ちで止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-abt を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-abt への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1223-abt を続けて使う（ABT-01 の公開の準備に足すため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
`/about/` の文面を必要最小限まで縮め、平野さんがプレビューで確かめられるようにする。

### 決定（2026-12-23、平野さん）
- ABT-01 が挙げた文面の違いは直す（three.js の行を外す、「今日の一問」の説明を外す、AI 検索の説明に選手名とスプレッドシートのことを足す）
- そのうえで `/about/` の文面を必要最小限まで削る。クレジットなどは、載せなければならない内容だけを、限界まで短くする
- これより前の `/about/` の文面の決定（docs/decisions の site-review.md・cloudflare.md・quiz.md にある、項目5つの構成、「記録の扱い」の各文、「今日の一問」の2か所、クレジットの行）は、この決定で置き換える

### 前提（チャット側。平野さんの決定ではない）
- 下の文面はチャット側の案。平野さんにはチャットで同じ文を見せ、プレビューで確かめてもらう
- 楽天・Google マップ・国土数値情報・ABEMA は、それを使うページ（トップと pro/・log/・saikyo/）に表記があることを origin/cloudflare の生成物で見た。`/about/` での重ね書きはやめる
- X の写真・note の画像の行は出どころの説明だけなので外す。`/about/` に載せる義務が別にあるかは確かめていない（要確認）
- Bootstrap の行を外せる見立ての根拠: 配っている `style.min.css` の先頭に著作権と MIT の表示が残っている。Bootstrap Icons は、SRV がアイコンを差し替えるまで1行残す
- YouTube は、YouTube API Services の Developer Policies（https://developers.google.com/youtube/terms/developer-policies ）が、YouTube の利用規約へのリンク、API Services を使っていることの知らせ、Google のプライバシーポリシーへのリンクを求めている。検索結果の抜粋で見たもので、原文の全体は読んでいない
- YouTube の説明を `/about/` に足すことは、別のチャット（YTA）で平野さんが決めていて、まだ入っていない。この指示で入れる

#### 文面（これをそのまま入れる。[ ] はリンクの文字）

運営者
> プロ雀士・平野良栄の個人サイトです。日本プロ麻雀連盟の公式サイトではありません。
> 誤りの連絡は X の [@retroeater] へ。公式の記録と違うときは、公式の記録が正しいです。

記録の扱い
> AI 検索: 質問の文（選手のページではその選手名も）を Anthropic（Claude API）へ送ります。質問と答えは改善のために記録し（Google スプレッドシートを含む）、90日を過ぎたら順に消します。
> アクセス: Cloudflare Web Analytics と自前の集計で、閲覧・操作の数、画面の幅や再訪の区分などを数えます。Cookie は使わず、個人を見分ける値は持ちません。
> お気に入り・最近見た選手など: この端末のブラウザにだけ保存します。
> 現在地: 送らず、保存しません。

クレジット
> YouTube API Services を使っています（[YouTube 利用規約]・[Google プライバシーポリシー]）。
> アイコンの一部: Bootstrap Icons（MIT License）
> ほかの出典は各ページに載せています。

- リンク先: YouTube 利用規約は https://www.youtube.com/t/terms 、Google プライバシーポリシーは https://policies.google.com/privacy
- 見出しは「運営者」「記録の扱い」「クレジット」の3つ。クレジットは表をやめて段落にする。meta description も中身に合わせて短くする

## 手順
1. `scripts/generate_about_page.py` を上の文面にし、使わなくなった定数・import・CSS（表の分）を消して作り直す。`scripts/tests/test_about_page.py` を新しい形に合わせる。文の一つ一つを今の動き（`workers/ask`・`workers/hit`・`assets/`）と照らし、うそになる文があれば止まる
2. 外したものを確かめる: 楽天・Google マップ・国土数値情報・ABEMA の表記が、それを使うページの全部にあること（抜けているページがあれば一覧にして報告する）、`style.min.css` と `assets/vendor/` のライセンスの表示が配られていること。`/about/` の文面を前提にした文書（docs/notes/hit-worker.md の `/about/` の手順など）を直す
3. 後で足すものを issue にコメントする: #772 に「公開のときに、今日の一問の記録を端末に保存することと計測の区分を `/about/` に短く足す」、#656 に「公開のときに three.js（MIT）と音の設定の扱いを確かめる」、#740 に YouTube の説明をこの指示で入れたこと。CHAT-1223-ABT-01 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1223-ABT-02` を足す。テストと check-assets を通し、自己レビューの後、プレビューで止まる

## 止まる条件
- 上の文面に、今の動きと違う文がある
- 楽天・Google マップ・国土数値情報・ABEMA のどれかの規約が、使うページのほかに `/about/` のような場所での表記も求めていると、リポジトリの文書（docs/notes・docs/decisions）に書いてある
- 変更が `/about/` とその生成・テスト・文書のほかに及ぶ（ABT-01 の公開の準備の分を除く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。work/1223-mbf がマージ済みか（ⓘ を戻せるか）も書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ABT-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

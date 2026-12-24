# CHAT-1224-WHI-01

- 着手日時: 2026-12-24
- 対象issue: #800・#654（コメントのみ）、起票する帰り道の改善の issue
- ブランチ: work/1224-whi
- 着手時HEAD: 2408da9ee6e21ec3030de67e155f5b250ef9b9dc

## 指示

【Claude作成】Claude Code 向け指示：帰り道の「再生」「決勝戦を見る」のクリックを自ドメインの計測で数え、帰り道の改善案20個への回答を記録する

Chat-Ref: CHAT-1224-WHI-01

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-whi を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-whi の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-whi を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
帰り道の改善の効果を前後で比べられるように、見た目を直す前から「再生」と「決勝戦を見る」のクリックを数え始める。あわせて、改善案20個への平野さんの回答を残す。

### 決定（2026-12-24、平野さん）
帰り道の改善案20個への回答:
- 採用:
  - 案1（紹介文を5回分直す。シートの「紹介文（補正用）」に平野さんが入れる）
  - 案2（「見た」の印を仕上げる、#800）
  - 案3（「再生」「決勝戦を見る」のクリックを数える）
  - 案5（一覧の冒頭の最新話と、最初のカードの重複をなくす）
  - 案8（スマホの冒頭の写真を、全体が見える形にする）
  - 案17（AI 検索で帰り道の動画を案内する）
- 却下: 案13（帰り道がまだ無い決勝の一覧）・案16（「20分未満」の絞り込み）
- 保留: 案14（各話の題に「インタビュー」を入れる）・案20（字幕の全文検索、#289）
- 詳しい説明を求めた（採否は未定）: 案4（各話に「同じ大会の帰り道」）・案9（新しい回の知らせに X の投稿文案）・案19（エルドスの回に英語版の動画へのリンク）
- 画面イメージを求めた（採否は未定）: 案6（1回目のページに「続き（2回目）を見る」）・案7（スマホの一覧を詰める）・案10（放送対局の決勝から帰り道へリンク）・案11（各話に決勝の結果を1行）・案12（「特別編」の札）・案15（紹介文を選手と大会から始める）・案18（一覧を年で区切る）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 数えるのは帰り道（系統 `wayhome`）の一覧と各話だけにする。ほかの番組・放送対局・最強戦の同じ見た目のボタンは数えない（採用されたのは帰り道の案のため）
- チャット側の判断: 名前は `wayhome-play`（▶ 再生）と `wayhome-final`（決勝戦を見る）の2つ。どの回かは送らない。開いた回数（分母）は足さない
- この指示で作るのは案3だけ。案1・5・8 と未定の案は、平野さんの回答の後に別の指示で行う
- 案2 は GMF の系列、案17 は AI 検索（#654）の系列が受け持つ見込み。この指示では知らせだけを書く

## 手順
1. 帰り道の改善の issue（クローズ済みも含む）と未マージの work/ ブランチに同じ目的のものが無いことを確かめ、「帰り道 /wayhome/ の改善（2026-12-24 の採用分）」を起票する。本文に上の決定を書き、案3はこの指示、案2は #800 で扱うと書く。#800 と #654 に、それぞれ案2・案17が採用されたことをコメントする（本文・状態・ラベルは変えない）
2. docs/notes/hit-worker.md「名前の足し方」のとおりに2つの名前を足す。受け口・送信の部品・検査・文書の表をそろえ、ほかの系統の同じボタンでは送らないことを検査に入れる。/about/ の文は今のままで合うかを見る
3. マージの後、受け口が新しい名前を受けることと、本番の帰り道の一覧と各話で2つのボタンを押したときに送る本文が正しいことを確かめる。本番の件数を増やさない方法（送信を途中で止めて中身だけ見る、など）で行う

## 止まる条件
- 同じ目的の issue か、未マージの work/ ブランチがある（#800 と work/1223-gmf は別の目的なので数えない）
- 生成したページの見た目・HTML の中身が変わる（読み込む部品の版の印だけの差は除く）
- 新しい値の種類（回・選手・端末を見分けられるもの）を送る必要が出た
- 未マージの work/ ブランチが assets/hit.js・workers/hit/src/hit.mjs の同じ関数・定数を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- 決定は docs/decisions/wayhome.md に足す
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-WHI-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- 同じ Chat-Ref のコミット・識別子 WHI の重複: 全ブランチのコミットと `docs/logs/` の履歴で0件
- issue: #800・#654・#289 は open。「帰り道」「wayhome」で検索（クローズ済みも含む）し、題に同じ目的のものは無し
- 未マージの work/ ブランチは13本。ログと決定のほかを変えているのは11本で、同じ目的のものは無し。`assets/hit.js`・`workers/hit/src/hit.mjs` を変えているのは work/1221-top（#771、/start/ の公開）だけ

### 手順1: 起票とコメント

- #827「帰り道 /wayhome/ の改善（2026-12-24 の採用分）」を起票し、着手中のコメントを書いた
- #800 に案2、#654 に案17の採用をコメントした（本文・状態・ラベルは変えていない）

### 手順2: 名前を足す

- 受け口 `workers/hit/src/hit.mjs` の `NAMES` に `wayhome-play`・`wayhome-final` を足した。系統 `wayhome` は前からある
- 送信の部品 `assets/hit.js`: 系統が `wayhome` のときだけ、`.mj-video-hero-actions` の中のリンクを見る。`.mj-video-btn-primary` が再生、もう1つのリンクが決勝戦。`assets/hit.min.js` も作り直した
- 検査: ほかの系統（mtsuku・exam・study・yakuman・live・saikyo・title・top・空）の同じボタンで送らないこと、送る値が名前・系統・幅の3つだけであること、受け口と送る側の名前が同じことを足した
- 文書: `docs/notes/hit-worker.md` の表に1行足した
- /about/ の文「（個人を特定できる形では記録していません）」は今のままで合う（新しい種類の値を送らず、端末に保存もしない）
- 月次のコメントには足していない（CSV には全部の名前が入る）
- 生成したページの HTML は変わらない（差分に HTML なし。`hit.min.js` の URL に版の印は無い）

### 確かめ

- `node --test workers/hit/test/*.test.mjs`: 20件成功。`node --test scripts/tests/js/*.test.js`: 636件成功。Python のテスト（ファイルごとに並行で実行）: 218ファイル・4543件成功
- ローカルの配信を Playwright（390px）で開き、`sendBeacon` を差し替えて本文だけを見た。/wayhome/ と wayhome/0OPca1Bl5xk.html は、どちらも2つのボタンで `{"name":"wayhome-play","section":"wayhome","width":"390-429"}` と `{"name":"wayhome-final",…}`。/mtsuku/・/study/・/exam/ の「▶ 再生」は何も送らない。`/hit` への通信は0件
- 手順3（本番の受け口と本番のページの確かめ）はマージの後の手順なので、していない

### 止まる条件に当たった: work/1221-top との衝突

- `git merge-tree` で work/1221-top と合わせると、`assets/hit.js`・`assets/hit.min.js`・`workers/hit/src/hit.mjs`・`workers/hit/test/names.test.mjs` が衝突した（cloudflare と work/1221-top だけなら、この4つは衝突しない）
- 中身はどちらも名前の足し合わせ: 定数の並び（`START_*` と `WAYHOME_*`）と `NAMES` の同じ行。処理の食い違いは無い
- 写しで両方を残す形に解くと、Worker の検査21件と `hit.test.js` 21件が通った（`assets/nav.js` など、この指示と関係のない衝突は work/1221-top の版を使った）
- `NAMES` は名前を足すと必ず変わる行なので、普通の書き方では衝突を避けられない。避けるためだけにコードの形を変えることはしなかった
- work/1221-top は CHAT-1224-TOP-118 で判断待ち（プレビューの確かめと、帯の形などの判断が残る）
- work/1223-gmf とは、計測のファイルでは衝突しない（`docs/decisions/wayhome.md` は追記どうし。ほかの4つはこの指示で触れていないファイル）

### 自己レビュー（サブエージェント、1回）

要修正0件。

| 指摘 | 扱い |
|---|---|
| 軽微: ボタンの列に別のリンクを足すと `wayhome-final` に混ざる（案6・19 で起こりうる） | 直した（`docs/notes/hit-worker.md` の表に注意を足した） |
| 軽微: `nav.js` を読み終える前に押すと系統が空で数えない | 直した（同じ行に書いた。取りこぼしの量は測っていない） |
| 提案: 一覧と各話の件数を分けて読めない | 直した（同じ行に書いた。名前を2つにするのは前提のとおり） |
| 提案: 生成済みの HTML でボタンの位置を確かめる検査 | 見送り（ブラウザで実物を確かめた。issue には移していない） |

## 報告

- 状態: 判断待ち
- ブランチ: work/1224-whi
- ログ: https://github.com/retroeater/mj/blob/work/1224-whi/docs/logs/CHAT-1224-WHI-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1224-whi
- 確認用URL: なし（見た目の変化なし。プレビューは見ておらず、ローカルの配信で送る本文を確かめた）
- マージ: 未（平野さんの判断待ち）
- issue: #827（起票）、#800・#654（コメント）
- 判断が必要なこと:
  - 未マージの work/1221-top（/start/ の公開、判断待ち）と計測のファイルが衝突し、止まる条件に当たった。どちらも名前を足しただけで、両方を残せば検査は通る。案A: この指示を先にマージし、work/1221-top が後で取り込むときに両方を残す（すぐ数え始められる）／案B: work/1221-top のマージを待ってから、この指示を合わせてマージする（数え始めがその分遅れる）。推奨は案A。案A なら、このセッションへ `マージ可 CHAT-1224-WHI-01` と書けば進める
- 未確認の項目:
  - 本番の受け口が新しい名前を受けることと、本番のページで送る本文（マージの後に Code が確かめる）
  - 検査 `check-assets.yml` の手動実行（マージの直前に Code が行う）
  - 仮置き: 月次のコメントには2つの名前を出さず、CSV だけで読む／ほかの案: コメントに行を足す／戻し方: `scripts/fetch_hit_counts.py` の `summarize`・`comment_text` に足す
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2408da9e）: https://github.com/retroeater/mj-logs/tree/main/guide/2408da9e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2408da9e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2408da9e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2408da9e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2408da9e/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/348f2a8c.md

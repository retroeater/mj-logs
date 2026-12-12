# CHAT-1212-SRV-43

- 着手日時: 2026-12-12
- 対象issue: #734
- ブランチ: work/1212-srv
- 着手時HEAD: 50d4c325da（origin/cloudflare に fast-forward）

## 指示

【Claude作成】Claude Code 向け指示：iPhone で「戻る」と検索欄だけが空になる件を、起きるページすべてで直す（プレビューで止まる） Chat-Ref: CHAT-1212-SRV-43 マージ: 判断待ちで止まる 作業ブランチ: クラウドセッションで実行する。work/1212-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1212-SRV-42 の洗い出しのとおり、iPhone（WebKit）でブラウザの「戻る」をすると、一覧は絞ったまま検索欄だけが空になるページを、live/ と同じ形で直す。作業ブランチのプレビューまで作って止まり、マージは平野さんが iPhone で見た後にする。
決定（2026-12-12、平野さん）

* SRV-42 の判断1（直す範囲）: 案A。起きるページをすべて直す。pro/・title/・log/・動画の一覧4つ（video_wayhome.js の1か所）・calendar/・houou 系の個人成績4つ（league.js の1か所）・saikyo/players/・共通ナビの「AI に質問」。pro/compare/・saikyo/vs/・houou/forecast/ は直さない（欄の値が表示を決めない）。欄の `autocomplete="off"` を外す案C は採らない
* SRV-42 の判断2（直す系列）: 案A。SRV が1本の指示でまとめて直す。受け持ちの JS は8つ（pro.js・title.js・log.js・video_wayhome.js・calendar.js・league.js・saikyo.js・top_ask.js か nav.js）。各 JS に、まねる方法の node の検査を1本ずつ残す。各系列の受け持ちのファイルを変えることを、この指示で許す（CHAT-1211-SRV-37 と同じ扱い）
* live/ は変えない（LVP の版が正）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: SRV-42 の判断3（saikyo/players/ の SRV-37 の pageshow が、WebKit が欄を空にする前に pinned() を見ているため、欄に途中の語を打ったまま離れて戻ると最近見た選手を出し直さない）は、SRV-37 のチャット側の直し漏れ。この直しと一緒に setTimeout(0) へ回して直す
* 直し方（live/ の CHAT-1212-LVP-117 と同じ形。実物に合わせて変えてよい）: pageshow（`e.persisted`）で、setTimeout(0) で次のタスクに回してから、表示の元の値（URL の q・状態・選んだ選手など）を欄へ戻して描き直す。見え方は変えない。まねる方法は SRV-42 の `## 経過` の 3
* 確かめ方（docs/instruction-template.md の入力の部品の行）: ページごとに、打つ → 行を開く → 戻る、をまねる検査を通す。ひらがな・変換中で離れたとき、候補を選んで離れたとき、絞り込みと文字を重ねて離れたときも試す。iPhone の実機は平野さんに頼む
* 未マージの work/ ブランチとの重なり（要確認）: 8つの JS と、それを生成物に入れる生成スクリプトを変えているもの。LVP の calendar/、SUG の #752（候補の部品）、PRP・TRP・TOP・AIC の作業ブランチを特に見る
* JS の変更に生成物の作り直しが要るとき（JS を生成物に埋め込んでいるページ）は、当たる系統を再生成する

手順

1. work/1212-srv を用意する。未マージの work/ ブランチのうち、8つの JS の同じ関数（pageshow・読み込みの初期化）を変えているものを表にする。SRV-42 の表と実物が食い違えば止まる。
2. 直す。各 JS に検査を1本ずつ足し、`python3 -m unittest discover -s scripts/tests` と JS の検査を回す。要れば当たる系統を再生成する。docs/decisions の分野のファイルに、この指示の決定を `## 2026-12-12（CHAT-1212-SRV-43）` の節で書く。
3. 確かめる: (a) 前提の確かめ方のとおりに試した表（ページごとに、操作・直す前・直した後）(b) 候補を出さないページの画面・計算済みスタイルが直す前と同じ（CHAT-1211-SRV-27 と同じ代表13ページ×明暗×390/1280。ノイズは SRV-27 のログの既知のもの）(c) 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか・setTimeout の回し方・検査の漏れ・受け持ちの外の変更）。要修正が出たら、直さずに止まる。作業ブランチを push し、`## 報告` の「判断が必要なこと」に、平野さんに iPhone で見てほしいページと操作（SRV-42 の判断4 の一覧と、saikyo/players/ で途中の語を打ったまま離れて戻る操作）を書いて止まる。マージはしない。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない
* SRV-42 の表と実物が食い違う
* 未マージの work/ ブランチが、この指示で変える同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* live/ を変える必要が出た（変えずに止まる）
* (b) で、ノイズ以外の違いが出た。レビューで要修正が出た
* 再生成で、Sheets API の 429 などによりページが欠けた

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（手順3 の (a) の表、プレビューで見てほしいページと操作を含める）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-SRV-43.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref のコミットは無い。#734 は open。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている
- work/1212-srv を origin/cloudflare（50d4c325da）から用意し、ログを先に push（8bdd945295）。#734 に着手中のコメント

### 1. 未マージの work/ ブランチとの重なり

`git branch -r --no-merged origin/cloudflare` の各ブランチで、8つの JS（assets/pro.js・title.js・log.js・calendar.js・league.js・saikyo.js・nav.js・top_ask.js、video_wayhome.js）を変えているものを見た。
JS は各ページが `<script src>` で読む別ファイル（生成物に埋め込んでいない）。

| ブランチ | 変えている JS | 変えている箇所 | pageshow・読み込みの初期化 |
|---|---|---|---|
| work/1204-prp-nenpyo | assets/pro.js | 年表の「もっと見る」で隠す行の数（893行あたり） | 触らない（同じファイルの別の箇所） |
| work/1212-tsf | assets/title.js | 頭から当てる引く語（readingKeys・searchRules）、検索結果を50人ずつ出す（pending・showMore） | 触らない（同じファイルの別の箇所） |

ほかの JS を変えている未マージのブランチは無い。止まる条件（同じ関数）に当たらないので全部を対象に進める。
SRV-42 の表（読み込みの初期化・pageshow の有無）を各 JS で読み直し、実物と一致した。


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 50d4c325）: https://github.com/retroeater/mj-logs/tree/main/guide/50d4c325

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/50d4c325/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/50d4c325/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/50d4c325/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/50d4c325/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/50d4c325/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/50d4c325/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dd31f346.md

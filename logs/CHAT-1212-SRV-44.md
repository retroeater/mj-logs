# CHAT-1212-SRV-44

- 着手日時: 2026-12-12
- 対象issue: #734
- ブランチ: work/1212-srv
- 着手時HEAD: 6d59b1c074（work/1212-srv の 2688df89b5 に origin/cloudflare を merge）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1212-SRV-43 の置き換え（iPhone で「戻る」と検索欄だけが空になる件を、絞り込みだけの欄4つで直す。プレビューで止まる） Chat-Ref: CHAT-1212-SRV-44 マージ: 判断待ちで止まる 作業ブランチ: クラウドセッションで実行する。未マージの work/1212-srv を続けて使う（中断した CHAT-1212-SRV-43 の作業を、範囲を狭めて続けるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1212-SRV-43 は、直す範囲の決定が置き換わったため、平野さんが途中で止めた。SRV-43 の作業ブランチを引き継ぎ、SRV が受け持つ絞り込みだけの欄4つ（title/・log/・動画の一覧・calendar/）を、live/ と同じ形で直す。候補の部品を使う欄は #752（SUG）が直すので変えない。作業ブランチのプレビューまで作って止まり、マージは平野さんが iPhone で見た後にする。
決定（2026-12-12、平野さん）

* SRV-42 の判断1（直す範囲）: 案A。起きるページをすべて直す。pro/compare/・saikyo/vs/・houou/forecast/ は直さない。欄の `autocomplete="off"` を外す案C は採らない
* SRV-42 の判断2（直す系列）: 案C（2026-12-12 23:45、SUG のチャットで。同じ日 23:37 に SRV のチャットで答えた案A は、これで置き換わる）
   * SRV が直す（絞り込みだけの欄）: title/（title.js）・log/（log.js）・動画の一覧4つ（video_wayhome.js）・calendar/（calendar.js）
   * SUG（#752）が直す（候補の部品を使う欄）: houou 系の個人成績4つ（league.js）・pro/（pro.js）・saikyo/players/（saikyo.js）・共通ナビの「AI に質問」（top_ask.js・nav.js）。部品にまとめる段（SUG-02・SUG-03）の中で直す。SRV-42 の判断3（saikyo/players/ の pageshow が `pinned()` を先に見る件）も SUG-02 で扱う
   * 理由: league.js・saikyo.js・top_ask.js の pageshow を SRV と SUG が同じ時期に別々に書くと、部品に移す段で書き直しになるため
* 各 JS に、まねる方法の node の検査を1本ずつ残す（SRV が直す4つ）
* live/ は変えない（LVP の版が正）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: SRV-43 の作業ブランチに、SUG の受け持ちの JS（pro.js・league.js・saikyo.js・top_ask.js・nav.js）の変更が入っていれば、元に戻す（cloudflare と同じにする）。SRV の4つの JS の変更は残して続けてよい
* 直し方（live/ の CHAT-1212-LVP-117 と同じ形。実物に合わせて変えてよい）: pageshow（`e.persisted`）で、setTimeout(0) で次のタスクに回してから、表示の元の値（URL の q・状態・絞り込み）を欄へ戻して描き直す。見え方は変えない。まねる方法は SRV-42 の `## 経過` の 3
* 確かめ方（docs/instruction-template.md の入力の部品の行）: ページごとに、打つ → 行を開く → 戻る、をまねる検査を通す。ひらがな・変換中で離れたとき、絞り込みと文字を重ねて離れたときも試す。iPhone の実機は平野さんに頼む
* 未マージの work/ ブランチとの重なり: SRV-43 の確かめでは、work/1212-tsf（TSF）が title.js の readingKeys・searchRules・pending・showMore を、work/1204-prp-nenpyo が pro.js の別の箇所を変えている。title.js は同じファイルの別の箇所なので進めてよいが、pageshow・読み込みの初期化に重なりが出たら止まる。calendar.js は LVP の受け持ち（今、calendar/ を変えている LVP の指示は無い、LVP の伝言）
* JS は各ページが `<script src>` で読む別ファイルで、生成物に埋め込んでいない（SRV-43 の確かめ）。再生成は要らない見込み

手順

1. 未マージの work/1212-srv を用意する（「作業ブランチ」の行のとおり）。docs/logs/CHAT-1212-SRV-43.md の `## 報告` に、状態を「中断（範囲の決定が置き換わり、平野さんが止めた） / 続き: CHAT-1212-SRV-44」として書く（`## 指示` の欄は変えない）。SRV-43 で入った変更を一覧にし、SUG の受け持ちの JS の変更は元に戻す。未マージの work/ ブランチのうち、SRV の4つの JS の pageshow・読み込みの初期化を変えているものを確かめ直す。
2. SRV の4つを直す。各 JS に検査を1本ずつ足し、`python3 -m unittest discover -s scripts/tests` と JS の検査を回す。要れば当たる系統を再生成する。docs/decisions の分野のファイルに、この指示の決定を `## 2026-12-12（CHAT-1212-SRV-44）` の節で書く。
3. 確かめる: (a) 前提の確かめ方のとおりに試した表（ページごとに、操作・直す前・直した後）(b) 候補を出さないページの画面・計算済みスタイルが直す前と同じ（CHAT-1211-SRV-27 と同じ代表13ページ×明暗×390/1280。ノイズは SRV-27 のログの既知のもの）(c) cloudflare からの差分に、SUG の受け持ちの JS（pro.js・league.js・saikyo.js・top_ask.js・nav.js）と live/ が入っていない (d) 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか・setTimeout の回し方・検査の漏れ・受け持ちの外の変更）。要修正が出たら、直さずに止まる。作業ブランチを push し、`## 報告` の「判断が必要なこと」に、平野さんに iPhone で見てほしいページと操作（SRV-42 の判断4 の一覧のうち、title/・log/・wayhome/ ほか動画の一覧・calendar/ と、対照の live/）を書いて止まる。マージはしない。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない
* SRV-42 の表と実物が食い違う
* SUG の受け持ちの JS・live/ を変える必要が出た（変えずに止まる）
* 未マージの work/ ブランチが、この指示で変える同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* (b) で、ノイズ以外の違いが出た。(c) を満たさない。レビューで要修正が出た
* 再生成で、Sheets API の 429 などによりページが欠けた
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（手順3 の (a) の表、プレビューで見てほしいページと操作を含める）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-SRV-44.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 129da9d0）: https://github.com/retroeater/mj-logs/tree/main/guide/129da9d0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/129da9d0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d7adea02.md

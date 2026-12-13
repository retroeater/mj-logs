# CHAT-1213-SRV-55

- 着手日時: 2026-12-13
- 対象issue: #734・#528
- ブランチ: work/1213-srv（マージ済みのものを origin/cloudflare まで進めて使う）
- 着手時HEAD: ffcf299bd1（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：style.css の鳳凰戦 houou/ の系統で、判定の「怪しい」宣言・規則を1件ずつ確かめ、効いていないものを消して cloudflare へマージする（系統ごとの1本目） Chat-Ref: CHAT-1213-SRV-55 マージ: 承認済み（チャットで） 作業ブランチ: クラウドセッションで実行する。work/1213-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-SRV-51 で「怪しい」とした宣言・規則（表A 276・表B 264）を、系統ごとに1件ずつ確かめて、効いていないものを消す。1本目は数の最も多い「鳳凰戦 houou/（新サイトに寄せる前の形）」の系統（表A 怪しい 186・表B 怪しい 36）。見た目は変えない。
決定（2026-12-13、平野さん）

* SRV-54 の後の判断: 案A。「怪しい」540 件を系統ごとに1本ずつ確かめて消す。順は怪しいものの数の多い系統から（houou/ → race/ の土台 → saikyo/ → 共通ナビ → 残りはまとめる）。場所のはっきりしている残り（SRV-53 の別件、:root の `--bs-*` の変数3つ、`place-items: normal`、最強戦の残ったセレクタ）は、それぞれの系統の回に入れる
* 前提の訂正: 「古い系統のページは新サイトに移すときに書き直す」は誤り（#296 は 2026-12-09 に閉じ、今のサイトを新サイトにする方針。docs/decisions/site-review.md）。後で書き直すきっかけは無いので、今確かめて消す
* 系統ごとの指示のマージ: 案A。承認済みで出す。JS の状態ごとに撮り比べ、違いが出たらマージせずに止まる

前提（チャット側。平野さんの決定ではない）

* 対象の正は SRV-51 のログの表A・表B の、系統が「鳳凰戦 houou/（新サイトに寄せる前の形）」で確かさが「怪しい」の行。SRV-52〜54 の削除で行番号が動き、空になった規則もあるので、セレクタと宣言で探す。SRV-53 の別件（`background: #d6e9f8` の2か所、`min-height`、`align-items`・`gap` など）のうちこの系統に入るものも含める。順位変動 race/ の土台に入るものは次の回に回す
* 「怪しい」の理由（SRV-51 のログの「限界」）を1件ずつ潰す。少なくとも次を見る
   * JS の状態: houou/ 系のページで、メニューを開く・検索に打つ（候補が出る状態）・期の節を開く・タブを切り替える・並べ替える など、assets/ の JS を読んで状態を洗い出す
   * 幅: 390・800・1280 に加えて、SRV-51 で踏んでいない 481〜575 の区間（例: 520）
   * `@media (hover: none)` で効く宣言（指で触る端末）と、Chromium 以外のブラウザだけが読む宣言（`-webkit-backdrop-filter` など）。確かめられないものは消さずに残す
   * 見本の外のページ: 同じ系統の別のページ（ouka/・jwrc/・wrcr/ などの同じ形のページ）にだけある要素
* 確かめた結果は3つに分ける: 消す（どの状態でも効いていない）・残す（ある状態で効く。その状態を書く）・確かめられない（理由を書いて残す）
* 撮り比べ: 消す前と後で、当たるページを明暗 × 4つの幅 × 洗い出した JS の状態で、並列なしで撮る。画素と計算済みスタイルを比べる。既知のノイズは SRV-52 の指示の前提のもの（SRV-27 のログ、houou/players/ の検索欄のカーソル、SVG の乱数の id）
* 消した宣言・規則を指すコメントは、実物に合わせて直すか消す。レビューで出た要修正がコメントの食い違いだけなら、直して docs/notes/self-review.md「収束」の上限の内で再レビューしてよい。上限に達した時点で残る指摘がコメントの食い違いだけなら、直さずに #734 に移してマージしてよい（未レビューの直しは入れない）。宣言・規則の変更が要る指摘が出たら、直さずに止まる（SRV-54 と同じ）
* style.css を変えたら style.min.css も作り直す。生成物（HTML）は変わらない見込み

手順

1. 作業ブランチを用意する。対象の行が実物にあるかを確かめ、件数をログに書く。未マージの work/ ブランチのうち、対象の規則を変えているものを確かめる。#734・#528 に着手中のコメントを書く。
2. 1件ずつ確かめ、表（行番号・セレクタ・宣言・結果〈消す・残す・確かめられない〉・理由〈残すときは効く状態〉）をログに全件で書く。「消す」を消し、コメントを直し、style.min.css を作り直す。撮り比べる。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。docs/decisions の分野のファイル（SRV-52〜54 の決定を書いたファイル）に、この指示の決定を `## 2026-12-13（CHAT-1213-SRV-55）` の節で書く。
3. 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 「消す」が本当にどの状態でも効いていないか・「残す」の理由が実物に合うか・コメントが実物に合うか・受け持ちの外の変更）。前提のとおりに扱う。マージできるときは、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージし、本番の style.min.css が作業ブランチのものと一致することを確かめる。#734・#528 にコメントする（どちらも閉じない）。`## 報告` に、次の回（順位変動 race/ の土台）に回したものを書く。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。#734・#528 のどちらかが閉じている
* 対象の件数が SRV-51 のログと大きく食い違う（見込み: 表A 怪しい 186・表B 怪しい 36。SRV-52〜54 で消えた・動いたもの以外のずれが ±5 を超える）
* 撮り比べで、既知のノイズのほかに画素か計算済みスタイルの違いが出た（マージせずに止まる）
* 未マージの work/ ブランチが、この指示で消す同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* テストが落ちた。レビューで、宣言・規則の変更が要る要修正が出た
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確かめた表の全件、消した数・残した数・確かめられない数、撮り比べの結果、マージした日時〈JST〉を含める）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-55.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- `## 指示` の末尾の行は指示文の最後の行と一致。同じ Chat-Ref のコミットなし。#734・#528 は open。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- ブランチ: work/1213-srv は SRV-54 でマージ済み。`git merge --ff-only origin/cloudflare` で ffcf299bd1 まで進めた
- 着手中のコメント: #734（issuecomment-7671771424）・#528（issuecomment-7671771548）
- 件数: SRV-51 の表の houou/ の節の「怪しい」を今の style.css に当てると、A（宣言）186 件・B（規則）36 件。SRV-51 の件数と同じ（ずれ 0）。行番号は 878ef43e2c からの対応表で今の行に読み替えた
- SRV-53 の追加分: 4330 `height: auto`・4331 `min-height`（`.mj-houou-rank td.mj-houou-rank-player`）、4339 `align-items`・4340 `gap`（`.mj-houou-rank-player`）をこの系統の対象に足した。
  race/ の土台（`.mj-race-title` の 3187〜3191）は次の回、`place-items: normal`（5734）・`display: table-cell`（6512）は「新サイトの基本の形」の節なので対象外
- 未マージの作業ブランチで style.css を変えるもの: work/1204-prp-nenpyo（`.mj-pro-timeline` などを足す）、work/1213-sug（`.mj-houou-suggest-item.is-link`・`.mj-houou-suggest .mj-houou-suggest-link` を足し、`.mj-live-suggest .mj-log-suggest-kind` を変える）、
  work/1213-top（ナビと表のページの規則）。どれも今回の対象の規則を変えない（止まる条件に当たらない）

### 確かめ方

- 解析（動的）: 対象のページ 118 件（`mj-houou`・`mj-houou-race` を持つ pro/ 以外の 87 件、pro/ の見本 13 件、players の `?name=` の表示 18 件）を、
  明暗 × 幅 390/520/800/1280、触る端末（390、`hover: none`）、動きを減らす（1280）、印刷（1280）の 11 の条件で開き、状態ごとに各要素へ当たる規則をカスケードの順に並べて、各宣言（個別の性質の単位）が勝つかを数えた
- 状態: 読み込みの直後と後、欄を全部開く、グラフの上をなぞる・押す、リーグの推移の再生の途中（0.15/0.65/2.15 秒）と後、切り替えのボタン（aria-pressed）を1つずつ押す、
  順位変動の再生の途中（0.3/0.9/2/4 秒）、期・リーグを選ぶシートを開く、検索（入れる・矢印・該当なし・選ぶ・履歴）、順位変動のデータの読み込みの失敗。1342 の（条件・ページ）で 0 件のエラー
- 静的な裏付け: どの状態でも勝たなかった宣言は、勝った側の規則がいつも当たるか（セレクタが同じか、生成のコードから要素の親が決まっているか、@media が対象より広いか、詳細度か順で上か）と、
  対象の宣言の個別の性質の全部を勝った側が書いているかを確かめた

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2fd1556a）: https://github.com/retroeater/mj-logs/tree/main/guide/2fd1556a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md

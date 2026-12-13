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

### 結果

- 表 A（186 件）: 消す 183・残す 3・確かめられない 0。SRV-53 の追加分 4 件は残す（カスケードで勝つ。下の「判断が必要なこと」）
- 表 B（36 件）: 残す 36（どの規則も、当たる状態がある）
- 解析で一度も当たらなかった表 B の 16 件は、JS がデータの条件で付けるクラスだったので、条件に当たる選手（入替戦に出た選手・期の抜けがある選手・下の段の選手・最上位まで上がった選手）と、
  リーグの推移の再生を 0.2 秒ごとに見る追加の解析（28 ページ × 11 の条件）で 14 件が当たった。残る 2 件（4772・4776、帯を外した表の入替戦の帯）は、再生ボタンを押した処理の中で
  表の `.bands` を外してから戻すまでの間だけ当たる。その瞬間の計算値を読んで、帯が入る動きの始まりの位置（translateX(∓102%)）を決めていることを確かめた
- 消す候補から外したもの:
  - 3746 `.mj-houou-player-photo` の `background`: 試験は外部の画像（pbs.twimg.com）を止めたので写真がいつも頭の1字の丸（`.is-initial`）になり、勝つ側の 5766 がいつも当たって見えた。写真が読み込めれば効く
  - 4420 `.mj-houou-lg-svg` の `user-select: none`: Chromium では同じ規則の後ろの `-webkit-user-select` が別名として勝つが、Firefox は標準の名前を読む（指示文の「Chromium 以外だけに効く宣言」）
- 静的な裏付けで、セレクタが同じ規則のほかに勝つ側があるもの（15 件）は、生成のコード（league.js・saikyo.js・league_race.js・houou_forecast.js・generate_houou_pages.py）で要素の親を確かめた。理由の列に書いた
- 4273（動きを減らす設定の `.mj-houou-term` の `transition: none`）は、押した間は `:has()` の側の詳細度が上で勝つが、値は後ろの 6012 と同じ `none` なので計算値は変わらない
- 消したことで、`@keyframes mj-houou-rise`（トップのカードの出る動き）と `@keyframes mj-houou-reveal`（推移の描き出し）をどの規則も使わなくなった。どちらも前から「基本の形」の節の
  `animation: none` で効いていなかった。今回の表の対象ではないので消さずに残し、コメントに名残と書いた（次の回の候補）
- コメント: 消した値を語っていた 7 か所を直した（トップのカード・X のアイコン・名前のカード・期の欄・リーグの欄とチップ・得点と順位の間・推移の描き出し）

### レビュー（1回目、新しい文脈のサブエージェント）

渡したもの: 指示文、`git diff origin/cloudflare...HEAD -- style.css`、消す前の style.css、全件の表、CLAUDE.md「コード規約」。観点は指示文の4つ（消すは本当に全状態で効かないか・残すの理由・コメント・範囲外の変更）と、規則を丸ごと消したときの括弧・空行。
レビューの確かめ: 消した 183 件を CSS の解析で全件突き合わせ（171 件は同じセレクタの後ろの規則、12 件は生成のコードと詳細度）、括弧の数の釣り合い、style.min.css が作り直しの出力と一致。

| 指摘 | 扱い |
|---|---|
| 要修正: 表 A 3746 の残す理由の誤り（同じセレクタの後ろの 5934 の規則〈5938〉がいつも勝つ） | 表の理由を直した（宣言は変えず、次の回で消す。指摘も「理由を直すだけで足りる」）。5934〜5940 を読んで確かめた |
| 要修正: 3489 のコメント「選ぶ部品の高さを rem に」（消した 3505 の min-height を指す） | 直した（コミット 3 本目） |
| 要修正: 3701 のコメント「タブは幅いっぱいに3等分」（今は基本の形の節の grid で等分、タブは4つか3つ） | 直した |
| 要修正: 3811 のコメント「1行を3つの区画にする（P3）…得点の欄をカードの中心に」（区画の flex を消した。基本の形の節で display: contents） | 直した |
| 要修正: 3847 のコメント「R2 の「3位」を大きく」（大きさを消した） | 直した |
| 要修正: 3872 のコメント「濃い字（9.46:1）」（消した #212529 の値。今の #1d1d1f では 10.32:1） | 直した（比を計算し直して 10.32 を確かめた） |
| 要修正: 4013・4272・4301 のコメント「白い縁取り」（今は地の色の var(--mj-n-surface)） | 直した |
| 提案: 4120 のコメント「C2「ビビッド」の白地」 | 直した（同じ種類の食い違い） |
| 提案: 3644 のコメント「地の色は使う場所ごと」（地の色は1つの規則） | 直した |
| 提案（次の回）: 使われなくなった変数 `--mj-houou-l`・`--mj-houou-shadow-pressed`、見出しの「（--mj-houou-l/m/s）」 | 見送り（表の対象外。#734 へ） |
| 提案（次の回）: 残した側の効かない宣言（`.mj-houou-menu` の gap、タブのボタンの flex、期の行の区画の flex・align-items・min-width、`.mj-houou-term-bar` の左右の padding とそのコメント） | 見送り（表の対象外。#734 へ） |
| 提案: 3797・3799・4623 の「勝つ側」に同じセレクタの 5976・6268 も足す | 表の理由に足した |

### レビュー（2回目、コメントの直しの差分だけ）

渡したもの: コメントの直しの差分（コミット 27e69a2484 の style.css）、今と消す前の style.css、CLAUDE.md「コード規約」。差分の変わった行がコメントだけであることはレビューが確かめた。

| 指摘 | 扱い |
|---|---|
| 要修正: 3811 のコメント「期の行の区画…は箱を作らない」（中央の得点 `.mj-houou-term-total` は幅 4.2em の箱。この規則が箱を消すのは `.mj-houou-term-right` だけ） | 見送り（#734）。往復の上限に当たり、コメントだけの指摘なので前提のとおり直さずに移した |
| 要修正: 4271・4300 のコメント「濃い点」「濃い線」（暗い配色では線・点が #8ab4f8 で縁取りより明るい。「紺の点・線」なら両方で正しい） | 見送り（#734）。同上 |
| 提案: 「地の色」は「面の色」に（既存のコメントの語）。3644 は「大きさ（使う場所ごと）と地の色は後ろの節」 | 見送り（#734） |
| 提案: 3489 のコメントに `--mj-race-ctl`（増減ボタンの欄の幅）を足す | 見送り（#734） |

### 撮り比べ

- 方法: 同じページ・同じ JS の状態のまま、style.min.css の link を止めて `<style>` に消す前（A）・後（B）の min を入れ、A → B → A の順に撮る。比べるのは、変えた規則のセレクタに当たる要素とその子孫の、消した宣言の個別の性質 85 個＋opacity・visibility の計算値と箱の位置・大きさ、それから画面の画素。
  A と A の差はノイズとして、要素単位で外した。撮る間は requestAnimationFrame と CSS の動きを止めた
- ページ: 型ごとの代表 56 件（トップ・title/・live/・log/・exam/・calendar/・study/・about/・wayhome/・mtsuku/・resource_dictionary、houou/ の各型〈トップ・選手・リーグ・順位変動・昇降級予測・ランキング 3〉、ouka/ jwrc/ wrcr/ の各型、saikyo/ の各型〈トップ・選手・対戦・ランキング 2・年度 2〉、
  選手の表示 17〈既定・通算・リーグ・部門、入替戦に出た選手・下の段の選手を含む〉、pro/ の 4 件。ouka/race/ は第12期 B・第20期 A・第11期 B に切り替えた状態も）。同じ生成の型のページは同じ規則が当たるので、型ごとの代表にした
- 条件: 明暗 × 幅 390/520/800/1280、触る端末 390、動きを減らす 1280 の 10。並列なしで、条件ごとに順に撮った
- 1回目の途中（light-390）で、画素だけの違いが 2 件出た（saikyo/2012/ と saikyo の選手のページの読み込み直後。丸いチップの角の 2〜11 画素、色の差は最大 3 段）。調べた結果はノイズだった:
  - その状態のページの全要素（195 件、擬似要素・カスタムプロパティを含む全性質）の計算値と箱は、A と B で同じだった
  - A と B を 10 回入れ替えても同じ組の画素になった。一方で、中身が同じ CSS 同士（消す前の min の末尾に使わない規則を 1 つ足したものと、別の使わない規則を足したもの）でも同じ違いが出て、
    どちらがどちらの描き方になるかは `<style>` に入れた順で入れ替わった。`<style>` の差し替えの履歴で角の描き方が揺れるもので、消した宣言によらない
  - 2回目からは、画素だけ違う状態ではその場でページの全要素の計算値を A と B で比べ、同じなら「差し替えの描き方の揺れ」として記録するようにした

- 2回目（全条件、並列なし）: 10 の条件で 2994 状態。計算済みスタイルの違い 0 件、エラー 0 件。画素だけの違いが 46 件（saikyo/2012/ の読み込み 10、saikyo/vs/ の検索欄 16、saikyo の選手のページの読み込み 7、
  houou の選手の通算の表示〈入替戦に出た選手〉の読み込み・落ち着いた後・押した後 12、houou/ranking/round-high/ の読み込み 1）。46 件とも、その場でページの全要素の計算値を A と B で比べて同じだった。
  A と A2 が違ったノイズの状態は 291 件（検索 126・順位変動の再生 60・リーグの推移の再生 32 など。動いていた要素だけを判定から外した）
- 画素だけの 46 件の確かめ:
  - 中身が同じ CSS 同士（消す前の min に別々の使わない規則を足した 2 つ）の差し替えでも、通算の表示の推移の面の左右の端（色の差 46 段まで）・ランキングの 1 列（3 段）・saikyo/vs/ の検索欄の縁（3 段）に、同じ場所の違いが出た
  - SRV-52 の形（ページを読み直し、style.min.css を route で前・後に差し替えて A → B → A）で 46 件を撮り直した: 39 件は A と B が同じ。違った 7 件を 3 回ずつ撮り直すと、どの状態も同じ 2 通りの描画が A にも B にも出た。
    B だけに出た描画が 2 件の状態に 1 回ずつあり、そのうち saikyo の選手のページ（dark-390）は 8 回ずつ撮り直して A にも同じ描画が出た（A 8 回中 1、B 8 回中 0）。もう 1 件（light-1280）は 8 回ずつで A・B とも同じ 1 通りだった
  - 結論: 46 件は描画の揺れで、消した宣言による違いではない。既知のノイズの一覧に無い種類なので、一覧に足すかの判断を #734 に移した（issuecomment-7676640967）

### マージ

- check-assets（作業ブランチの手動実行、run 49138625326）: success。取り込みの前に origin/cloudflare（e24df93bd8、データの更新のみ。style.css の変更なし）を取り込み、unittest 3281 件 OK（skipped=1）・node --test 174 件 pass・style.min.css が作り直しの出力と一致を確かめた
- `git push origin work/1213-srv:cloudflare`: e24df93bd8..b6d85423fd（2026-12-14 02:11 JST）
- 本番の `https://ryoei.pro/style.min.css?<乱数>`（UA に mj-internal）の sha256 の先頭 3baee63b2be1e75c が作業ブランチのものと一致（02:12 JST）
- issue のコメント: #734（次の回へ回す指摘 issuecomment-7676595795、マージ issuecomment-7676632721、ノイズの扱い issuecomment-7676640967）、#528（issuecomment-7676633152）。どちらも閉じていない

## 報告

- 状態: 完了
- ブランチ: work/1213-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1213-SRV-55.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-srv
- 確認用URL: プレビューは見ていない（見た目は変わらない変更）。本番の style.min.css が作業ブランチのものと一致することを確かめた（sha256 の先頭 3baee63b2be1e75c）
- マージ: 済（b6d85423fd。範囲 e24df93bd8..b6d85423fd、2026-12-14 02:11 JST）
- issue: #734・#528（どちらも閉じていない。#734 に次の回へ回すもの〈2回目のレビューのコメントの要修正2件と提案、表の対象外の効かない宣言・変数・@keyframes、判定の誤りで残した 3746〉と、撮り比べのノイズの扱いを移した。次の回は race/ の土台〈`.mj-race-title` の 3187〜3191 ほか〉）
- 判断が必要なこと: なし（#734 に移した）
- 未確認の項目: なし
- エラー: なし

件数: 表 A（宣言 186 件）は消す 183・残す 3・確かめられない 0。表 B（規則 36 件）は残す 36。SRV-53 の追加分 4 件は残す（カスケードで勝つ）。
撮り比べ: 型ごとの代表 56 ページ × 10 の条件（明暗 × 4 つの幅、触る端末、動きを減らす）× JS の状態で 2994 状態、並列なし。計算済みスタイルの違い 0 件。画素だけの違い 46 件は、全要素の計算値が同じで、中身が同じ CSS 同士でも出ることと、読み直しの撮り比べで前にも後にも同じ描画が出ることから、描画の揺れと判断した（`## 経過`「撮り比べ」）。

### 表 A（宣言、186 件＋SRV-53 の追加分 4 件）

行番号は着手時（ffcf299bd1）の style.css。勝つ側の行番号も同じ。

| 行 | セレクタ | 宣言 | 結果 | 理由 |
|---|---|---|---|---|
| 3505 | `:is(.mj-houou, .mj-houou-race) .mj-race-seg button` | `min-height: var(--mj-race-ctl)` | 消す | どの状態でも負ける。勝つ側 6770（.mj-race-seg は .mj-houou-race の中だけに作られる（league_race.js・houou_forecast.js）） |
| 3525 | `.mj-houou-menu` | `display: grid` | 消す | どの状態でも負ける。勝つ側 5782（同じセレクタで後ろ） |
| 3527 | `.mj-houou-menu` | `margin-top: 8px` | 消す | どの状態でも負ける。勝つ側 5782（同じセレクタで後ろ） |
| 3533 | `.mj-houou .mj-houou-card` | `gap: 14px` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3534 | `.mj-houou .mj-houou-card` | `padding: 14px 16px` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3535 | `.mj-houou .mj-houou-card` | `border: 1px solid rgba(33, 37, 41, 0.12)` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3536 | `.mj-houou .mj-houou-card` | `border-radius: 16px` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3537 | `.mj-houou .mj-houou-card` | `background: #ffffff` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3538 | `.mj-houou .mj-houou-card` | `color: var(--mj-race-ink)` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3540 | `.mj-houou .mj-houou-card` | `box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08), 0 6px 16px rgba(15, 23, 42, 0.10)` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3541 | `.mj-houou .mj-houou-card` | `transition: transform 0.12s, box-shadow 0.12s` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3542 | `.mj-houou .mj-houou-card` | `animation: mj-houou-rise 0.45s ease-out backwards` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3557 | `.mj-houou .mj-houou-card:hover` | `background: #f4f9fd` | 消す | どの状態でも負ける。勝つ側 5807（同じセレクタで後ろ） |
| 3558 | `.mj-houou .mj-houou-card:hover` | `color: var(--mj-race-ink)` | 消す | どの状態でも負ける。勝つ側 5807（同じセレクタで後ろ） |
| 3562 | `.mj-houou .mj-houou-card:active` | `transform: scale(0.98)` | 消す | どの状態でも負ける。勝つ側 5812（同じセレクタで後ろ） |
| 3563 | `.mj-houou .mj-houou-card:active` | `box-shadow: 0 1px 2px rgba(15, 23, 42, 0.10)` | 消す | どの状態でも負ける。勝つ側 5812（同じセレクタで後ろ） |
| 3568 | `.mj-houou-card-body` | `gap: 2px` | 消す | どの状態でも負ける。勝つ側 5818（同じセレクタで後ろ） |
| 3572 | `.mj-houou-card-title` | `font-size: var(--mj-race-m)` | 消す | どの状態でも負ける。勝つ側 5824（同じセレクタで後ろ） |
| 3573 | `.mj-houou-card-title` | `font-weight: 700` | 消す | どの状態でも負ける。勝つ側 5824（同じセレクタで後ろ） |
| 3577 | `.mj-houou-card-text` | `color: var(--mj-race-muted)` | 消す | どの状態でも負ける。勝つ側 5829（同じセレクタで後ろ） |
| 3578 | `.mj-houou-card-text` | `font-size: var(--mj-race-s)` | 消す | どの状態でも負ける。勝つ側 5829（同じセレクタで後ろ） |
| 3583 | `.mj-houou .mj-houou-card` @media (prefers-reduced-motion: reduce) | `animation: none` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3584 | `.mj-houou .mj-houou-card` @media (prefers-reduced-motion: reduce) | `transition: none` | 消す | どの状態でも負ける。勝つ側 5790（同じセレクタで後ろ） |
| 3636 | `.mj-houou-suggest` | `margin: 4px 0 0` | 消す | どの状態でも負ける。勝つ側 5869（同じセレクタで後ろ） |
| 3637 | `.mj-houou-suggest` | `padding: 4px 0` | 消す | どの状態でも負ける。勝つ側 5869（同じセレクタで後ろ） |
| 3638 | `.mj-houou-suggest` | `border: 1px solid var(--mj-race-line)` | 消す | どの状態でも負ける。勝つ側 5869（同じセレクタで後ろ） |
| 3639 | `.mj-houou-suggest` | `border-radius: 8px` | 消す | どの状態でも負ける。勝つ側 5869（同じセレクタで後ろ） |
| 3640 | `.mj-houou-suggest` | `background: var(--mj-race-panel)` | 消す | どの状態でも負ける。勝つ側 5869（同じセレクタで後ろ） |
| 3642 | `.mj-houou-suggest` | `box-shadow: 0 4px 12px rgba(14, 17, 22, 0.08)` | 消す | どの状態でも負ける。勝つ側 5869（同じセレクタで後ろ） |
| 3647 | `.mj-houou-suggest-item` | `align-items: baseline` | 消す | どの状態でも負ける。勝つ側 5879（同じセレクタで後ろ） |
| 3651 | `.mj-houou-suggest-item` | `padding: 10px 12px` | 消す | どの状態でも負ける。勝つ側 5879（同じセレクタで後ろ） |
| 3657 | `.mj-houou-suggest-item:hover, .mj-houou-suggest-item[aria-selected="true"]` | `background: #d6e9f8` | 消す | どの状態でも負ける。勝つ側 5890（同じセレクタで後ろ） |
| 3661 | `.mj-houou-suggest-name` | `font-size: var(--mj-race-m)` | 消す | どの状態でも負ける。勝つ側 5900（同じセレクタで後ろ） |
| 3693 | `.mj-houou-suggest-photo` | `background: var(--mj-race-soft)` | 消す | どの状態でも負ける。勝つ側 5904（同じセレクタで後ろ） |
| 3704 | `.mj-houou-avatar` | `width: 28px` | 消す | どの状態でも負ける。勝つ側 6537, 6859（アイコンはランキングの表（.mj-houou-rank）と最強戦の対戦成績の行（.is-saikyo .mj-houou-div-row）だけに出る） |
| 3705 | `.mj-houou-avatar` | `height: 28px` | 消す | どの状態でも負ける。勝つ側 6537, 6859（同上） |
| 3708 | `.mj-houou-avatar` | `background: var(--mj-race-soft)` | 消す | どの状態でも負ける。勝つ側 6533（同じセレクタで後ろ） |
| 3717 | `.mj-houou-player` | `display: grid` | 消す | どの状態でも負ける。勝つ側 5923（同じセレクタで後ろ） |
| 3718 | `.mj-houou-player` | `justify-items: center` | 消す | どの状態でも負ける。勝つ側 5923（同じセレクタで後ろ） |
| 3719 | `.mj-houou-player` | `gap: 8px` | 消す | どの状態でも負ける。勝つ側 5923（同じセレクタで後ろ） |
| 3720 | `.mj-houou-player` | `margin-bottom: 10px` | 消す | どの状態でも負ける。勝つ側 5923（同じセレクタで後ろ） |
| 3721 | `.mj-houou-player` | `padding: 18px 12px 16px` | 消す | どの状態でも負ける。勝つ側 5923（同じセレクタで後ろ） |
| 3722 | `.mj-houou-player` | `border: 1px solid var(--mj-houou-border)` | 消す | どの状態でも負ける。勝つ側 5923（同じセレクタで後ろ） |
| 3726 | `.mj-houou-player` | `text-align: center` | 消す | どの状態でも負ける。勝つ側 5923（同じセレクタで後ろ） |
| 3741 | `.mj-houou-player-photo` | `width: clamp(72px, 22vw, 88px)` | 消す | どの状態でも負ける。勝つ側 5934（同じセレクタで後ろ） |
| 3742 | `.mj-houou-player-photo` | `height: clamp(72px, 22vw, 88px)` | 消す | どの状態でも負ける。勝つ側 5934（同じセレクタで後ろ） |
| 3743 | `.mj-houou-player-photo` | `border: 3px solid #ffffff` | 消す | どの状態でも負ける。勝つ側 5934（同じセレクタで後ろ） |
| 3746 | `.mj-houou-player-photo` | `background: var(--mj-race-soft)` | 残す | 判定の誤り（レビューで判明）: 同じセレクタの後ろの 5934 の規則（5938 `background: var(--mj-n-avatar)`）がいつも勝つので、どの状態でも効かない。分類のときに解析が記録した勝つ側が 5766 だけだったため残した。宣言は今回は変えず、次の回で消す |
| 3747 | `.mj-houou-player-photo` | `box-shadow: 0 2px 8px rgba(15, 23, 42, 0.2)` | 消す | どの状態でも負ける。勝つ側 5934（同じセレクタで後ろ） |
| 3752 | `.mj-houou-name` | `font-size: clamp(1.5rem, 8vw, var(--mj-houou-l))` | 消す | どの状態でも負ける。勝つ側 5946（同じセレクタで後ろ） |
| 3753 | `.mj-houou-name` | `font-weight: 800` | 消す | どの状態でも負ける。勝つ側 5946（同じセレクタで後ろ） |
| 3754 | `.mj-houou-name` | `letter-spacing: 0.04em` | 消す | どの状態でも負ける。勝つ側 5946（同じセレクタで後ろ） |
| 3765 | `.mj-houou-name-chip` | `font-size: 0.8125rem` | 消す | どの状態でも負ける。勝つ側 6114（同じセレクタで後ろ） |
| 3767 | `.mj-houou-name-chip` | `vertical-align: 0.35em` | 消す | どの状態でも負ける。勝つ側 5952（同じセレクタで後ろ） |
| 3775 | `.mj-houou-section-bar` | `margin: 0 0 8px` | 消す | どの状態でも負ける。勝つ側 5957（同じセレクタで後ろ） |
| 3780 | `.mj-houou-section-bar.is-tabs .mj-houou-seg` | `display: flex` | 消す | どの状態でも負ける。勝つ側 5961（同じセレクタで後ろ） |
| 3781 | `.mj-houou-section-bar.is-tabs .mj-houou-seg` | `flex: 1 1 auto` | 消す | どの状態でも負ける。勝つ側 5972（同じセレクタで後ろ） |
| 3786 | `.mj-houou-section-bar.is-tabs .mj-houou-seg-btn` | `min-width: 0` | 消す | どの状態でも負ける。勝つ側 5992（同じセレクタで後ろ） |
| 3790 | `.mj-houou-seg` | `display: inline-flex` | 消す | どの状態でも負ける。勝つ側 5961（同じセレクタで後ろ） |
| 3791 | `.mj-houou-seg` | `padding: 3px` | 消す | どの状態でも負ける。勝つ側 5961（同じセレクタで後ろ） |
| 3792 | `.mj-houou-seg` | `border-radius: 999px` | 消す | どの状態でも負ける。勝つ側 5961（同じセレクタで後ろ） |
| 3793 | `.mj-houou-seg` | `background: rgba(33, 37, 41, 0.08)` | 消す | どの状態でも負ける。勝つ側 5961（同じセレクタで後ろ） |
| 3797 | `.mj-houou-seg-btn` | `min-width: 56px` | 消す | どの状態でも負ける。勝つ側 5976・5992（.mj-houou-seg-btn はいつも .mj-houou-section-bar.is-tabs の中（league.js・saikyo.js）） |
| 3798 | `.mj-houou-seg-btn` | `min-height: 2.25rem` | 消す | どの状態でも負ける。勝つ側 5976（同じセレクタで後ろ） |
| 3799 | `.mj-houou-seg-btn` | `padding: 0 14px` | 消す | どの状態でも負ける。勝つ側 5976・5992（同上） |
| 3801 | `.mj-houou-seg-btn` | `border-radius: 999px` | 消す | どの状態でも負ける。勝つ側 5976（同じセレクタで後ろ） |
| 3803 | `.mj-houou-seg-btn` | `color: var(--mj-houou-label)` | 消す | どの状態でも負ける。勝つ側 5976（同じセレクタで後ろ） |
| 3804 | `.mj-houou-seg-btn` | `font-weight: 700` | 消す | どの状態でも負ける。勝つ側 5976（同じセレクタで後ろ） |
| 3808 | `.mj-houou-seg-btn[aria-pressed="true"]` | `background: #ffffff` | 消す | どの状態でも負ける。勝つ側 5997（.mj-houou-seg-btn はいつも .mj-houou-seg の中） |
| 3809 | `.mj-houou-seg-btn[aria-pressed="true"]` | `color: var(--mj-houou-text)` | 消す | どの状態でも負ける。勝つ側 5997（同上） |
| 3810 | `.mj-houou-seg-btn[aria-pressed="true"]` | `box-shadow: 0 1px 3px rgba(15, 23, 42, 0.18)` | 消す | どの状態でも負ける。勝つ側 5997（同上） |
| 3816 | `.mj-houou-terms` | `gap: 10px` | 消す | どの状態でも負ける。勝つ側 6005（同じセレクタで後ろ） |
| 3823 | `.mj-houou-term` | `border: 1px solid var(--mj-houou-border)` | 消す | どの状態でも負ける。勝つ側 6012（同じセレクタで後ろ） |
| 3824 | `.mj-houou-term` | `border-radius: var(--mj-houou-radius)` | 消す | どの状態でも負ける。勝つ側 6012（同じセレクタで後ろ） |
| 3826 | `.mj-houou-term` | `box-shadow: var(--mj-houou-shadow)` | 消す | どの状態でも負ける。勝つ側 6012（同じセレクタで後ろ） |
| 3828 | `.mj-houou-term` | `transition: transform 0.12s ease, box-shadow 0.12s ease` | 消す | どの状態でも負ける。勝つ側 6012（同じセレクタで後ろ） |
| 3832 | `.mj-houou-term:has(.mj-houou-term-hit:active)` | `transform: scale(0.98)` | 消す | どの状態でも負ける。勝つ側 6023（同じセレクタで後ろ） |
| 3833 | `.mj-houou-term:has(.mj-houou-term-hit:active)` | `box-shadow: var(--mj-houou-shadow-pressed)` | 消す | どの状態でも負ける。勝つ側 6023（同じセレクタで後ろ） |
| 3837 | `.mj-houou-term.is-open` | `border-color: var(--mj-houou-text)` | 消す | どの状態でも負ける。勝つ側 6029（同じセレクタで後ろ） |
| 3853 | `.mj-houou-term-hit:hover` | `background: rgba(214, 233, 248, 0.6)` | 消す | どの状態でも負ける。勝つ側 6033（同じセレクタで後ろ） |
| 3857 | `.mj-houou-term-hit:focus-visible` | `outline: 2px solid var(--mj-houou-text)` | 消す | どの状態でも負ける。勝つ側 5724（.mj-houou-term-hit は .mj-houou の中の a か button（league.js）） |
| 3858 | `.mj-houou-term-hit:focus-visible` | `outline-offset: -3px` | 消す | どの状態でも負ける。勝つ側 5724（同上） |
| 3859 | `.mj-houou-term-hit:focus-visible` | `border-radius: var(--mj-houou-radius)` | 消す | どの状態でも負ける。勝つ側 6037（同じセレクタで後ろ） |
| 3868 | `.mj-houou-term-bar` | `min-height: 3.75rem` | 消す | どの状態でも負ける。勝つ側 6042（同じセレクタで後ろ） |
| 3877 | `.mj-houou-term-name` | `display: inline-flex` | 消す | どの状態でも負ける。勝つ側 6062（同じセレクタで後ろ） |
| 3882 | `.mj-houou-term-name` | `font-size: 1.125rem` | 消す | どの状態でも負ける。勝つ側 6094（同じセレクタで後ろ） |
| 3883 | `.mj-houou-term-name` | `font-weight: 800` | 消す | どの状態でも負ける。勝つ側 6094（同じセレクタで後ろ） |
| 3889 | `.mj-houou-term-ki` | `min-width: calc(2ch + 3em)` | 消す | どの状態でも負ける。勝つ側 6068（同じセレクタで後ろ） |
| 3897 | `.mj-houou-term-league` | `font-size: 0.8125rem` | 消す | どの状態でも負ける。勝つ側 6114（同じセレクタで後ろ） |
| 3898 | `.mj-houou-term-league` | `text-align: center` | 消す | どの状態でも負ける。勝つ側 6114（同じセレクタで後ろ） |
| 3905 | `.mj-houou-lgchip` | `border-radius: 4px` | 消す | どの状態でも負ける。勝つ側 6109（同じセレクタで後ろ） |
| 3934 | `.mj-houou-term-toggle` | `margin-left: auto` | 消す | どの状態でも負ける。勝つ側 6083（同じセレクタで後ろ） |
| 3935 | `.mj-houou-term-toggle` | `padding-left: 2px` | 消す | どの状態でも負ける。勝つ側 6083（同じセレクタで後ろ） |
| 3936 | `.mj-houou-term-toggle` | `color: var(--mj-houou-label)` | 消す | どの状態でも負ける。勝つ側 6105（同じセレクタで後ろ） |
| 3940 | `.mj-houou-term-chev` | `transition: transform 0.15s ease` | 消す | どの状態でも負ける。勝つ側 6101（同じセレクタで後ろ） |
| 3961 | `.mj-houou-term-left, .mj-houou-term-after` | `display: flex` | 消す | どの状態でも負ける。勝つ側 6062（同じセレクタで後ろ） |
| 3970 | `.mj-houou-term-right.is-empty :is(.mj-houou-rk, .mj-houou-term-chip)` | `display: none` | 消す | どの状態でも負ける。勝つ側 6089（同じセレクタで後ろ） |
| 3980 | `.mj-houou-term-after .mj-houou-rk` | `margin-left: calc(0.45rem - 2px)` | 消す | どの状態でも負ける。勝つ側 6078（同じセレクタで後ろ） |
| 3984 | `.mj-houou-term-after .mj-houou-term-chip` | `margin-left: 1rem` | 消す | どの状態でも負ける。勝つ側 6078（同じセレクタで後ろ） |
| 3988 | `.mj-houou-term-total` | `width: 4.4em` | 消す | どの状態でも負ける。勝つ側 6074（同じセレクタで後ろ） |
| 3989 | `.mj-houou-term-total` | `font-size: 1.125rem` | 消す | どの状態でも負ける。勝つ側 6094（同じセレクタで後ろ） |
| 3990 | `.mj-houou-term-total` | `font-weight: 800` | 消す | どの状態でも負ける。勝つ側 6094（同じセレクタで後ろ） |
| 3997 | `.mj-houou-term-chip` | `font-size: 0.8125rem` | 消す | どの状態でも負ける。勝つ側 6130（同じセレクタで後ろ） |
| 4011 | `.mj-houou-rk` | `font-size: 1.0625rem` | 消す | どの状態でも負ける。勝つ側 6094（同じセレクタで後ろ） |
| 4012 | `.mj-houou-rk` | `font-weight: 800` | 消す | どの状態でも負ける。勝つ側 6094（同じセレクタで後ろ） |
| 4022 | `.mj-houou-chip` | `font-size: 0.8125rem` | 消す | どの状態でも負ける。勝つ側 6130（同じセレクタで後ろ） |
| 4028 | `.mj-houou-chip.is-up` | `background: #c2410c` | 消す | どの状態でも負ける。勝つ側 6135（同じセレクタで後ろ） |
| 4033 | `.mj-houou-chip.is-down` | `background: #1c6fc4` | 消す | どの状態でも負ける。勝つ側 6139（同じセレクタで後ろ） |
| 4038 | `.mj-houou-chip.is-stay` | `background: #e9ecef` | 消す | どの状態でも負ける。勝つ側 6143（同じセレクタで後ろ） |
| 4039 | `.mj-houou-chip.is-stay` | `color: #212529` | 消す | どの状態でも負ける。勝つ側 6143（同じセレクタで後ろ） |
| 4045 | `.mj-houou-chip.is-final` | `color: #212529` | 消す | どの状態でも負ける。勝つ側 6159（同じセレクタで後ろ） |
| 4103 | `.mj-houou-round-value` | `font-size: 1.125rem` | 消す | どの状態でも負ける。勝つ側 6124（同じセレクタで後ろ） |
| 4104 | `.mj-houou-round-value` | `font-weight: 700` | 消す | どの状態でも負ける。勝つ側 6124（同じセレクタで後ろ） |
| 4110 | `.mj-houou-chart` | `padding: 10px 8px 6px` | 消す | どの状態でも負ける。勝つ側 6174（.mj-houou-chart はいつも .mj-houou-trend と一緒に付く（league.js）） |
| 4111 | `.mj-houou-chart` | `border: 1px solid var(--mj-houou-border)` | 消す | どの状態でも負ける。勝つ側 6164（同じセレクタで後ろ） |
| 4112 | `.mj-houou-chart` | `border-radius: var(--mj-houou-radius)` | 消す | どの状態でも負ける。勝つ側 6164（同じセレクタで後ろ） |
| 4113 | `.mj-houou-chart` | `background: var(--mj-houou-card-bg)` | 消す | どの状態でも負ける。勝つ側 6164（同じセレクタで後ろ） |
| 4114 | `.mj-houou-chart` | `box-shadow: var(--mj-houou-shadow)` | 消す | どの状態でも負ける。勝つ側 6164（同じセレクタで後ろ） |
| 4133 | `.mj-houou-candles .mj-houou-tick` | `font-size: 11px` | 消す | どの状態でも負ける。勝つ側 6212（同じセレクタで後ろ） |
| 4147 | `.mj-houou-trend-plot` | `animation: mj-houou-reveal 0.8s ease-out` | 消す | どの状態でも負ける。勝つ側 6182（同じセレクタで後ろ） |
| 4162 | `.mj-houou-trend-line` | `stroke: #212529` | 消す | どの状態でも負ける。勝つ側 6186（同じセレクタで後ろ） |
| 4169 | `.mj-houou-trend-dot` | `fill: #212529` | 消す | どの状態でも負ける。勝つ側 6190（同じセレクタで後ろ） |
| 4170 | `.mj-houou-trend-dot` | `stroke: #ffffff` | 消す | どの状態でも負ける。勝つ側 6190（同じセレクタで後ろ） |
| 4195 | `.mj-houou-trend-label` | `fill: #212529` | 消す | どの状態でも負ける。勝つ側 6195（同じセレクタで後ろ） |
| 4199 | `.mj-houou-trend-label` | `stroke: #ffffff` | 消す | どの状態でも負ける。勝つ側 6195（同じセレクタで後ろ） |
| 4217 | `.mj-houou-trend-label.is-best` | `fill: #9a3412` | 消す | どの状態でも負ける。勝つ側 6200（同じセレクタで後ろ） |
| 4221 | `.mj-houou-trend-label.is-worst` | `fill: #1d4ed8` | 消す | どの状態でも負ける。勝つ側 6204（同じセレクタで後ろ） |
| 4225 | `.mj-houou-trend-guide` | `stroke: rgba(33, 37, 41, 0.45)` | 消す | どの状態でも負ける。勝つ側 6208（同じセレクタで後ろ） |
| 4231 | `.mj-houou-trend-tip` | `position: absolute` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4233 | `.mj-houou-trend-tip` | `display: grid` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4234 | `.mj-houou-trend-tip` | `gap: 2px` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4235 | `.mj-houou-trend-tip` | `padding: 6px 12px` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4236 | `.mj-houou-trend-tip` | `line-height: 1.3` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4237 | `.mj-houou-trend-tip` | `border-radius: 10px` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4238 | `.mj-houou-trend-tip` | `background: #212529` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4239 | `.mj-houou-trend-tip` | `color: #ffffff` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4240 | `.mj-houou-trend-tip` | `font-size: var(--mj-race-s)` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4241 | `.mj-houou-trend-tip` | `font-weight: 700` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4242 | `.mj-houou-trend-tip` | `white-space: nowrap` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4265 | `.mj-houou-trend-plot` @media (prefers-reduced-motion: reduce) | `animation: none` | 消す | どの状態でも負ける。勝つ側 6182（同じセレクタで後ろ） |
| 4273 | `.mj-houou-term, .mj-houou-term:has(.mj-houou-term-hit:active)` @media (prefers-reduced-motion: reduce) | `transition: none` | 消す | どの状態でも負ける。勝つ側 6012（押した間は :has() の側の詳細度が上で勝つが、値は 6012 と同じ none（計算値は変わらない）） |
| 4286 | `.mj-houou-chiplink` | `border: 1px solid var(--mj-race-line)` | 消す | どの状態でも負ける。勝つ側 6298（同じセレクタで後ろ） |
| 4287 | `.mj-houou-chiplink` | `background: var(--mj-race-panel)` | 消す | どの状態でも負ける。勝つ側 6298（同じセレクタで後ろ） |
| 4288 | `.mj-houou-chiplink` | `color: var(--mj-race-ink)` | 消す | どの状態でも負ける。勝つ側 6298（同じセレクタで後ろ） |
| 4289 | `.mj-houou-chiplink` | `font-weight: 700` | 消す | どの状態でも負ける。勝つ側 6298（同じセレクタで後ろ） |
| 4294 | `.mj-houou-chiplink:hover` | `background: #d6e9f8` | 消す | どの状態でも負ける。勝つ側 6311（同じセレクタで後ろ） |
| 4295 | `.mj-houou-chiplink:hover` | `color: var(--mj-race-ink)` | 消す | どの状態でも負ける。勝つ側 6311（同じセレクタで後ろ） |
| 4299 | `.mj-houou-chiplink[aria-current="page"]` | `border-color: var(--mj-race-ink)` | 消す | どの状態でも負ける。勝つ側 6316（同じセレクタで後ろ） |
| 4300 | `.mj-houou-chiplink[aria-current="page"]` | `background: var(--mj-race-ink)` | 消す | どの状態でも負ける。勝つ側 6316（同じセレクタで後ろ） |
| 4301 | `.mj-houou-chiplink[aria-current="page"]` | `color: var(--mj-race-bg)` | 消す | どの状態でも負ける。勝つ側 6316（同じセレクタで後ろ） |
| 4345 | `.mj-houou-rank-name` | `color: var(--mj-race-ink)` | 消す | どの状態でも負ける。勝つ側 6522（同じセレクタで後ろ） |
| 4402 | `.mj-houou-lg-card` | `margin-top: 10px` | 消す | どの状態でも負ける。勝つ側 4640（.mj-houou-lg-card はリーグのタブ（.mj-houou-lg-tab）の中だけに作られる（league.js）） |
| 4404 | `.mj-houou-lg-card` | `border-radius: 16px` | 消す | どの状態でも負ける。勝つ側 6164（同じセレクタで後ろ） |
| 4405 | `.mj-houou-lg-card` | `background: var(--lg-bg)` | 消す | どの状態でも負ける。勝つ側 6164（同じセレクタで後ろ） |
| 4407 | `.mj-houou-lg-card` | `box-shadow: 0 6px 20px rgba(15, 23, 42, 0.18)` | 消す | どの状態でも負ける。勝つ側 6164（同じセレクタで後ろ） |
| 4420 | `.mj-houou-lg-svg` | `user-select: none` | 残す | Chromium 以外（Firefox は標準の名前 user-select を読む。Chromium では別名の -webkit-user-select が同じ規則の後ろで勝つ） |
| 4494 | `.mj-houou-lg-label` | `fill: var(--lg-text)` | 消す | どの状態でも負ける。勝つ側 6262（同じセレクタで後ろ） |
| 4495 | `.mj-houou-lg-label` | `font-size: 10px` | 消す | どの状態でも負ける。勝つ側 6262（同じセレクタで後ろ） |
| 4520 | `.mj-houou-lg-gap-casing` | `stroke: #ffffff` | 消す | どの状態でも負ける。勝つ側 6252（同じセレクタで後ろ） |
| 4544 | `.mj-houou-lg-casing` | `stroke: #ffffff` | 消す | どの状態でも負ける。勝つ側 6252（同じセレクタで後ろ） |
| 4584 | `.mj-houou-lg-dot` | `fill: var(--lg-text)` | 消す | どの状態でも負ける。勝つ側 6257（同じセレクタで後ろ） |
| 4585 | `.mj-houou-lg-dot` | `stroke: var(--lg-bg)` | 消す | どの状態でも負ける。勝つ側 6257（同じセレクタで後ろ） |
| 4590 | `.mj-houou-lg-tip` | `position: absolute` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4592 | `.mj-houou-lg-tip` | `display: grid` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4593 | `.mj-houou-lg-tip` | `gap: 2px` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4594 | `.mj-houou-lg-tip` | `max-width: 260px` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4595 | `.mj-houou-lg-tip` | `padding: 6px 10px` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4596 | `.mj-houou-lg-tip` | `border-radius: 10px` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4597 | `.mj-houou-lg-tip` | `background: #ffffff` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4598 | `.mj-houou-lg-tip` | `color: #111827` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4599 | `.mj-houou-lg-tip` | `font-size: 0.8125rem` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4600 | `.mj-houou-lg-tip` | `font-weight: 700` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4601 | `.mj-houou-lg-tip` | `box-shadow: 0 4px 14px rgba(0, 0, 0, 0.3)` | 消す | どの状態でも負ける。勝つ側 6218（同じセレクタで後ろ） |
| 4622 | `.mj-houou-lg-replay` | `background: var(--lg-text)` | 消す | どの状態でも負ける。勝つ側 6268（同じセレクタで後ろ） |
| 4623 | `.mj-houou-lg-replay` | `color: var(--lg-bg)` | 消す | どの状態でも負ける。勝つ側 6268・3172（再生のボタンは選手のページ（.mj-race の入れ物）の中だけ） |
| 4627 | `.mj-houou-lg-replay:active` | `transform: scale(0.92)` | 消す | どの状態でも負ける。勝つ側 6273（同じセレクタで後ろ） |
| 4631 | `.mj-houou-lg-replay[hidden]` | `display: none` | 消す | どの状態でも負ける。勝つ側 379（[hidden] の規則が !important） |
| 4635 | `.mj-houou-lg-replay svg` | `width: 26px` | 消す | どの状態でも負ける。勝つ側 6277（同じセレクタで後ろ） |
| 4636 | `.mj-houou-lg-replay svg` | `height: 26px` | 消す | どの状態でも負ける。勝つ側 6277（同じセレクタで後ろ） |
| 4648 | `.mj-houou-suggest-item.is-recent` | `padding-right: 0` | 残す | 効く状態: light-520 ouka/players/ search-recent |
| 4658 | `.mj-houou-recent-badge` | `flex: 0 0 auto` | 消す | どの状態でも負ける。勝つ側 5916（同じセレクタで後ろ） |
| 4660 | `.mj-houou-recent-badge` | `font-size: 0.6875rem` | 消す | どの状態でも負ける。勝つ側 5916（同じセレクタで後ろ） |
| 4661 | `.mj-houou-recent-badge` | `font-weight: 700` | 消す | どの状態でも負ける。勝つ側 5916（同じセレクタで後ろ） |
| 4722 | `.mj-houou-race .mj-race-chip` | `font-size: 0.6875rem` | 消す | どの状態でも負ける。勝つ側 6817（同じセレクタで後ろ） |
| 4746 | `.mj-houou-race .mj-race-seg button:not(:disabled):not([aria-pressed="true"]):hover` @media (hover: hover) | `background: rgba(14, 17, 22, 0.08)` | 消す | どの状態でも負ける。勝つ側 6845（同じセレクタで後ろ） |
| 4747 | `.mj-houou-race .mj-race-seg button:not(:disabled):not([aria-pressed="true"]):hover` @media (hover: hover) | `color: var(--mj-race-ink)` | 消す | どの状態でも負ける。勝つ側 6845（同じセレクタで後ろ） |
| 4330 | `.mj-houou-rank td.mj-houou-rank-player` | `height: auto` | 残す | SRV-53 の追加分。カスケードでは勝つ（light-520 ouka/ranking/total-per-term/ の読み込み直後から）。見た目には効かない見込みだが、消すと計算済みスタイルが変わり撮り比べの止まる条件に当たるため残した（判断が必要なこと） |
| 4331 | `.mj-houou-rank td.mj-houou-rank-player` | `min-height: var(--mj-race-row)` | 残す | SRV-53 の追加分。カスケードでは勝つ（light-520 ouka/ranking/total-per-term/ の読み込み直後から）。見た目には効かない見込みだが、消すと計算済みスタイルが変わり撮り比べの止まる条件に当たるため残した（判断が必要なこと） |
| 4339 | `.mj-houou-rank-player` | `align-items: center` | 残す | SRV-53 の追加分。カスケードでは勝つ（light-520 ouka/ranking/total-per-term/ の読み込み直後から）。見た目には効かない見込みだが、消すと計算済みスタイルが変わり撮り比べの止まる条件に当たるため残した（判断が必要なこと） |
| 4340 | `.mj-houou-rank-player` | `gap: 6px` | 残す | SRV-53 の追加分。カスケードでは勝つ（light-520 ouka/ranking/total-per-term/ の読み込み直後から）。見た目には効かない見込みだが、消すと計算済みスタイルが変わり撮り比べの止まる条件に当たるため残した（判断が必要なこと） |

### 表 B（規則、36 件）

| 行 | セレクタ | 宣言 | 結果 | 理由 |
|---|---|---|---|---|
| 3675 | `.mj-houou-suggest-empty` | （規則） | 残す | 当たる状態: light-520 ouka/players/ search-empty |
| 4048 | `.mj-houou-chip.is-playoff, .mj-houou-chip.is-other` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手> load-early（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4055 | `.mj-houou-chip.is-mark` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手> load-early（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4063 | `.mj-houou-term-chip.has-mark` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手> load-early（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4070 | `.mj-houou-term-chip .mj-houou-chip.is-mark` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手> load-early（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4183 | `.mj-houou-trend-dot.is-pass` | （規則） | 残す | 当たる状態: dark-390 jwrc/players/ search-picked |
| 4247 | `.mj-houou-trend-tip-line` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=total hover-0-0.15 |
| 4253 | `.mj-houou-trend-tip .mj-houou-chip` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=total hover-0-0.15 |
| 4258 | `.mj-houou-trend-tip .mj-houou-chip.is-mark` | （規則） | 残す | 当たる状態: dark-520 houou/players/?name=<選手>&view=total hover-0-0.15（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4452 | `.mj-houou-lg-peak.ink0` | （規則） | 残す | 当たる状態: dark-520 ouka/players/?name=<選手>&view=league dense-1200（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4453 | `.mj-houou-lg-peak.ink1` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league replay-2150 |
| 4454 | `.mj-houou-lg-peak.ink2` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league replay-2150 |
| 4455 | `.mj-houou-lg-peak.ink3` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league replay-2150 |
| 4456 | `.mj-houou-lg-peak.ink4` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league replay-2150 |
| 4457 | `.mj-houou-lg-peak.ink5` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league replay-2150 |
| 4458 | `.mj-houou-lg-peak.ink6` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league replay-2150 |
| 4459 | `.mj-houou-lg-peak.ink7` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league replay-2150 |
| 4460 | `.mj-houou-lg-peak.ink8` | （規則） | 残す | 当たる状態: dark-520 houou/players/?name=<選手>&view=league dense-1000（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4461 | `.mj-houou-lg-peak.ink9` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手>&view=league dense-1000（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4462 | `.mj-houou-lg-peak.ink10` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手>&view=league dense-1000（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4463 | `.mj-houou-lg-peak.ink11` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手>&view=league dense-1000（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4464 | `.mj-houou-lg-peak.ink12` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手>&view=league dense-1000（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4465 | `.mj-houou-lg-peak.ink13` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手>&view=league dense-1000（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4499 | `.mj-houou-lg-peak` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league replay-2150 |
| 4503 | `.mj-houou-lg-tick` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league replay-650 |
| 4530 | `.mj-houou-lg-crown` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手>&view=league dense-800（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4537 | `.mj-houou-lg-face.is-absent` | （規則） | 残す | 当たる状態: light-390 houou/players/?name=<選手>&view=league dense-2200（追加の解析: 条件に当たる選手・再生を 0.2 秒ごと） |
| 4606 | `.mj-houou-lg-tipline` | （規則） | 残す | 当たる状態: dark-390 houou/players/?name=<選手>&view=league hover-0-0.15 |
| 4651 | `.mj-houou-recent-clock` | （規則） | 残す | 当たる状態: light-520 ouka/players/ search-recent |
| 4664 | `.mj-houou-recent-remove` | （規則） | 残す | 当たる状態: light-520 ouka/players/ search-recent |
| 4762 | `.mj-houou-race .mj-race-band.play-up` | （規則） | 残す | 当たる状態: light-390 ouka/race/ pressed-0 |
| 4772 | `.mj-houou-race .mj-race-table:not(.bands) .mj-race-band.play-up` | （規則） | 残す | 効く状態: 再生ボタンを押した瞬間（reset() で表の .bands を外した直後、同じ処理の中で帯を戻すまで）。帯が横から入る動きの始まりの位置。ouka/race/ の第12期 B（play-up）・第20期 A（play-down）で、その瞬間の計算値が translateX(∓102%) であることを確かめた |
| 4776 | `.mj-houou-race .mj-race-table:not(.bands) .mj-race-band.play-down` | （規則） | 残す | 効く状態: 再生ボタンを押した瞬間（reset() で表の .bands を外した直後、同じ処理の中で帯を戻すまで）。帯が横から入る動きの始まりの位置。ouka/race/ の第12期 B（play-up）・第20期 A（play-down）で、その瞬間の計算値が translateX(∓102%) であることを確かめた |
| 4782 | `.mj-houou-race-error` | （規則） | 残す | 当たる状態: dark-390 ouka/race/#fail fetch-fail |
| 4787 | `.mj-houou-race-error p` | （規則） | 残す | 当たる状態: dark-390 ouka/race/#fail fetch-fail |
| 4793 | `.mj-houou-race .mj-houou-race-retry` | （規則） | 残す | 当たる状態: dark-390 ouka/race/#fail fetch-fail |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b6d85423）: https://github.com/retroeater/mj-logs/tree/main/guide/b6d85423

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b6d85423/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e24df93b.md

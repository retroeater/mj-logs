# CHAT-1208-MWG-01

- 着手日時: 2026-12-08
- 対象issue: なし（参照: #705）
- ブランチ: work/1208-mwg
- 着手時HEAD: 5f222e2d

## 指示

【Claude作成】Claude Code 向け指示：Modern Web Guidance（Chrome の skill 群）を調査だけで試す（legacy-scan の1回の実行と、検索欄の Enter と IME のガイドの照合） Chat-Ref: CHAT-1208-MWG-01 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-mwg を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-mwg の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-mwg を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Chrome の Modern Web Guidance（https://developer.chrome.com/docs/modern-web-guidance ）が ryoei.pro の実装の参照として役に立つかを、コードを変えずに確かめる。変わるのは docs/logs（と、受け手が完了時に足す docs/decisions）だけ。採るかどうかは、この結果を見て平野さんが決める。
決定（2026-12-08、平野さん）

* Modern Web Guidance を、調査だけの指示1本で試す。中身は (1) クラウドセッションから npm に届くかの確認 (2) `legacy-scan` の1回の実行 (3) IME（変換中の Enter）のガイドと検索欄の実装の照合

前提（チャット側。平野さんの決定ではない）

* 公式ページ（2026-12-08 にチャット側が読んだ）によると、コマンドは `npx modern-web-guidance@latest search "<クエリ>"`（候補を JSON で返す。id・description・category・featuresUsed・tokenCount・similarity）、`npx modern-web-guidance@latest retrieve "<id>"`（ガイドの Markdown を出す）、`npx modern-web-guidance@latest legacy-scan`（古い書き方の洗い出し）。対象ブラウザを指定しなければ Baseline「Widely available」が既定
* `legacy-scan` の引数・走査の範囲・出力の形・リポジトリにファイルを書くかどうかは未確認（要確認）。`--help` で確かめる
* クラウドセッションから npm のレジストリに届くかは未確認（要確認）
* ガイドの一覧に「IME-safe enter-to-submit」という題のガイドがある（id は未確認〈要確認〉。`search` で探す）
* 検索欄の照合の規則は `assets/search_match.js`、候補の部品は `assets/league.js` にある（docs/notes/houou-top.md・pro-pages.md による。Enter を扱う箇所の関数名・行番号は未確認〈要確認〉）
* iPhone の Safari の変換中の Enter の件が #705 にコメントされている（docs/decisions/operations.md による）。チャット側は #705 の状態（Open/Closed）・本文・コメントを読めていない（要確認）
* この指示に対応する issue は無い。起票するかは結果を見て平野さんが決める
* このリポジトリの制約（照らす基準）: 静的 HTML・ビルド工程なし・Bootstrap 5.3.8 のローカル配信・`_headers` の CSP・最小の画面幅 360px・実機の確認は iPhone の Safari（CLAUDE.md「構成」、docs/notes/design.md、docs/notes/cloudflare.md）
* 過去に検討して見送った技術の表が docs/notes/cloudflare.md「検討して見送った技術(2026-09-11)」にある

手順

1. 下調べ（ここで食い違えば止まる）
   * issue を `modern-web-guidance`・`Baseline`・`legacy-scan`・`IME`・`変換中` で検索し（クローズ済みも含む）、当たった番号・題・状態を表でログに書く。#705 の状態と、変換中の Enter に触れた本文・コメントの該当箇所を `## 経過` に引用する。issue の本文・状態・ラベルは変えず、コメントも書かない（調査の結果を issue に書くかは平野さんが決めるため）
   * `npx modern-web-guidance@latest --help`（サブコマンドの `--help` も）を実行し、使えるコマンド・`legacy-scan` の引数と出力先・版の番号をログに書く。npm に届かなければ、エラーの全文をログに書いて止まる（別の入手手段〈git clone・別のレジストリ・ミラー〉は試さない。ネットワークの許可を足すかは平野さんの判断のため）
2. `legacy-scan` を1回実行する
   * 走査の範囲は手書きのソース（`assets/` の自前の JS・CSS、HTML を出すテンプレート・生成スクリプト、手書きの HTML）。`assets/vendor/`（Bootstrap）と、生成済みの大量の HTML は、引数で外せるなら外す。外せなければ既定のまま1回だけ実行し、範囲をログに書く
   * 実行の後に `git status` を見て、docs/logs 以外に出来た・変わったファイルは、コミットせず元に戻す（名前はログに書く）
   * 結果を表で全件ログに書く: 指摘の種類・件数・ファイル名の一覧・勧められる書き換え・その機能の Baseline の状態・所見（上の「このリポジトリの制約」と両立するか、docs/notes/cloudflare.md の見送りの表と重なるか）。指摘が50件を超える種類は、件数と代表のファイル10件までにしてよい（その旨を書く）
   * 所要時間もログに書く
3. IME のガイドと検索欄の照合
   * `search` で IME・Enter のガイドを探し（返った JSON の id・tokenCount・similarity を上位5件まで表に）、当たったガイドを `retrieve` で読む
   * 検索欄で Enter（`keydown`・`keyup`・`submit`）を扱う箇所をリポジトリ全体で洗い出し、ファイル名・関数名・行番号・使うページ・変換中の判定（`isComposing`・`keyCode === 229`・`compositionstart`／`compositionend` など）の有無を表でログに書く
   * ガイドの勧めと今の実装の差を、箇所ごとに「差なし／差あり（内容）」で書く。直しはしない
   * ガイドの本文は公開のログに全文を写さず、要点を自分の言葉で数行にまとめる（ログは public の mj-logs に写り、ガイドは Google の著作物のため）

止まる条件

* 0章の確認が一致しない
* npm に届かない（手順1のとおり）
* `npx modern-web-guidance@latest` が、実行にアカウントの認証・API キー・対話の入力を求める（入れずに止まる）
* 次はしない（理由つき）。必要になったら、せずに「判断が必要なこと」に書く
   * `npx modern-web-guidance@latest install`・`claude plugin marketplace add`・`claude plugin install`・`npx skills add`（skill やプラグインをセッション・リポジトリに入れると、この調査の外の指示の振る舞いが変わるため。入れるかは平野さんが結果を見て決める）
   * コード・生成物・`.claude/`・ガイド文書（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md）の変更（調査だけの指示のため。差分は docs/logs と docs/decisions に限る）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が docs/logs/CHAT-1208-MWG-01.md を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」には、(a) `legacy-scan` の指摘のうち制約と両立して直す価値があると見るもの (b) IME の差があれば直す箇所 (c) 必要なときだけ `search`／`retrieve` を使う運用が、所要時間と tokenCount から見て現実的か、の3点の所見を書く
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-MWG-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章: このログの「指示」欄の末尾は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致した
- 同じ Chat-Ref のコミット・`MWG` の重複（全ブランチのコミットと `docs/logs/` の履歴）: なし
- 未マージの `work/` ブランチで `docs/logs/CHAT-1208-MWG-01.md` を変えているもの: なし
- 指示文の issue: 着手・コメント・クローズの対象の issue は無い（#705 は参照だけ）。着手中のコメントは書いていない（対象の issue が無く、指示が issue へのコメントを禁じているため）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: `origin/work/1208-mwg` もローカルも無かったので `git checkout -b work/1208-mwg origin/cloudflare`（着手時の origin/cloudflare は 5f222e2d）

### 手順1: issue の検索

GitHub の検索 API（`search/issues`、`is:issue`、クローズ済みを含む）で引いた。語を引用符で囲まないと日本語は語に分けて当たるため、`変換中`・`IME`・`Baseline` は引用符つき（完全一致）でも引き直した。

| 語 | 件数 | 当たった issue |
|---|---|---|
| `modern-web-guidance` | 0 | なし |
| `legacy-scan` | 0 | なし |
| `"変換中"`（完全一致） | 4 | 下の表 |
| `変換中`（引用符なし） | 160（語に分けて当たる。表には載せない） | — |
| `IME` | 7 | 下の表 |
| `Baseline` | 16 | 下の表 |

| 語 | 番号 | 題 | 状態 |
|---|---|---|---|
| `"変換中"` | #705 | live/ の検索欄に人名（対局者・実況・解説）の候補を出すか検討する | closed |
| `"変換中"` | #475 | /live の未登録の名前 | open |
| `"変換中"` | #367 | 「ログ」に平野良栄・谷岡育夫の未反映期間のデータを追加する | closed |
| `"変換中"` | #438 | /live のデータの流れを3層に分ける（YouTube 生データ → 連盟ch → 放送対局） | closed |
| `IME` | #535 | 辞書: iPhone 向けの辞書の形式を検討する（採用保留） | open |
| `IME` | #672 | 辞書ページを新しい形（白地の新しいナビ・log/ と同じ見た目）にそろえる | closed |
| `IME` | #522 | 辞書ページの見た目を刷新する（比較ページで案を選ぶ） | closed |
| `IME` | #31 | 不要なファイルを削除する | closed |
| `IME` | #322 | 削除済みの支部・本部への言及がサイト内に残っていないか棚卸しする | closed |
| `IME` | #377 | 辞書データにカテゴリを持たせ、ダウンロード時に選べるようにする | closed |
| `IME` | #515 | 辞書: 新カテゴリ「Mリーグ」（選手名・チーム名）を追加し、既存のカテゴリを見直す | closed |
| `Baseline` | #105 | ページの先読み（Speculation Rules API）の要否を判断する | open |
| `Baseline` | #237 | jpml_pros の初期表示を絞り、検索起点にする | closed |
| `Baseline` | #645 | 旧 jpml_pros.html を退役させる（301 の後に要らなくなる生成・CSS・JS・テスト・ワークフローの片付け） | closed |
| `Baseline` | #255 | resource_logs を分割する | closed |
| `Baseline` | #125 | Cloudflare ObservatoryでLighthouseを定期実行する | closed |
| `Baseline` | #260 | content-visibility を型Aの他ページにも適用する | closed |
| `Baseline` | #109 | docs間で#7の型分類が食い違っている | closed |
| `Baseline` | #531 | rh_links.html（平野良栄のリンク集）を廃止する | closed |
| `Baseline` | #108 | .mj-table内のテキストリンクが縞模様背景に対してコントラスト不足 | closed |
| `Baseline` | #7 | 他21ページのGoogle Charts依存を解消する | closed |
| `Baseline` | #26 | リンクの見た目をモダンにする | closed |
| `Baseline` | #166 | index.html のSNSアイコンリンク5件にアクセシブルネームが無い（link-name） | closed |
| `Baseline` | #129 | Early Hints用のLinkヘッダを_headersに設計する | closed |
| `Baseline` | #163 | navbar.js の検索アイコンリンクにアクセシブルネームが無い（link-name 指摘が全27ページ） | closed |
| `Baseline` | #102 | 「帰り道」ページを動画中心のデザインに作り変える | closed |
| `Baseline` | #127 | #7の型C 2ページ（積み上げ棒＋選手の折れ線）の移行方針を決める | closed |

`IME` の当たりは辞書（IME 用の単語辞書）の話で、変換中の Enter とは別。

#705 は **closed（completed）**。変換中の Enter に触れた箇所:

- 本文: 「候補の一覧の部品は、houou/ の個人成績の検索欄にある（`role="combobox"`・候補は `role="listbox"`、上下キーと Enter で選ぶ。…）」「…候補を選ばずに Enter したときの動き」（変換中には触れていない）
- コメント（2026-12-06T04:34:54Z）: 「残り: レビューの提案2点を #715 に起票した。iPhone の Safari の変換中の Enter は実機で確かめていない。」
- コメント（2026-12-06T13:41:15Z、CHAT-1206-LVP-93）: 「iPhone の Safari で、live/ の検索欄の日本語入力の変換中に Enter を押したとき、候補が選ばれないかはまだ確かめていない」「期待する動き: 変換が確定するだけで、候補は選ばれない」
- コメント（2026-12-06T14:04:57Z、CHAT-1206-LVP-94）: 「平野さんの申告（2026-12-06）: iPhone の Safari で https://ryoei.pro/live/ の検索欄を確かめ、変換中の Enter について「OK」と答えた」。申告値ではそうなっている。ここからは検証できない

issue の本文・状態・ラベルは変えず、コメントも書いていない。

### 手順1: npm への到達と `--help`

- npm のレジストリに届いた（`npx --yes modern-web-guidance@latest --help` が 1.9 秒で返った。初回はパッケージの取得を含む）。認証・API キー・対話の入力は求められなかった
- 版: **1.0.4**（`--version`。`npm view` の tarball は registry.npmjs.org）。発行は GoogleChrome、Apache-2.0、Node 22 以上
- コマンド（`--help`）: `search <query>`・`list [-c <category>] [--categories]`・`retrieve <ids>`（カンマ区切りで複数）・`legacy-scan [paths...] [options]`・`set-allow-origin-trials`・`set-allow-volatile-features`・`install`・`uninstall`・`update`。共通の `--telemetry=false`・`-v`
- サブコマンドの `--help`: `search`・`list`・`retrieve` は全体の `--help` と同じものを出す。`legacy-scan --help` だけ固有:
  - 引数 `[paths...]`（既定はカレントディレクトリ）
  - `--json`（エージェント向けの構造化 JSON）・`--guide <guideId>`（1つのガイドに絞る）・`--include-docs-and-tests`（docs・例・テストの類も走査）・`--max-files <count>`（既定 5000、ディレクトリごと）
  - 除外の引数は無い。出力は標準出力だけで、`--help` に出力先の指定は無い（実行後の `git status` でも、リポジトリに書いたファイルは無かった）
- **テレメトリ**: 既定で有効（パッケージ内に送信先 `play.googleapis.com/log` と、`--telemetry=false`・`.mwgrc` の `"telemetry": false`・`DISABLE_TELEMETRY=1` で止める説明がある）。最初の `--help` と `--version` の2回は止めずに実行したので、コマンド名などの利用記録が送られた可能性がある（中身は確かめていない）。以降はすべて `DISABLE_TELEMETRY=1` と `--telemetry=false` を付けた
- 取得したパッケージは npx のキャッシュ（`~/.npm/_npx/`、リポジトリの外）に入った。`install` 等は実行していない（`.claude/` も変わっていない）

### 手順2: `legacy-scan` の1回の実行

- 走査の範囲: 除外の引数が無いので、手書きのソースをパスで列挙して渡した（`assets/vendor/` と生成済みの HTML は渡していない）
  - ルートの `404.html`（手書きの HTML はこれ1枚。docs/notes/static-generation.md）・`index.js`・`index.css`・`navbar.js`・`table.js`・`style.css`・`resource_dictionary.js`・`resource_dictionary.css`・`video_wayhome.js`・`wayhome_episodes.js`
  - `assets/` 直下の自前の JS・CSS 13本と `assets/ryoei/`（`world.js`・`world.css`）
  - `scripts/lib/` と `scripts/generate_*.py`（30本）
- コマンド: `DISABLE_TELEMETRY=1 npx --yes modern-web-guidance@latest legacy-scan <上のパス> --json --telemetry=false`
- 結果: `scannedFileCount` 25（**Python の生成スクリプトは走査されない**。テンプレートが Python の文字列の中にあるため、生成ページの HTML の書き方はこの道具では見られない）。照合したのは 38 ガイド・52 規則（出力の注記によるとガイド全体の約2割。決まった形だけを見る）
- 所要時間: 2.1 秒（`npx` のキャッシュ済み）
- 実行の前後の `git status --porcelain` は同じ（docs/logs 以外に出来た・変わったファイルは無く、戻したものも無い）
- 指摘は 4 種類・5 件（全件）:

| 指摘の種類（ガイド id / 規則） | 件数 | ファイル:行 | 勧められる書き換え | Baseline の状態（`retrieve` の記載） | 所見 |
|---|---|---|---|---|---|
| `ime-safe-enter-submit` | 1 | `assets/saikyo.js:737`（saikyo/vs/ の左右の選手の入力欄。Enter で先頭の候補を `click()`） | Enter の keydown で `event.isComposing \|\| event.keyCode === 229` を見て、変換中は何もしない | `isComposing` は「Limited availability（Safari 非対応）」とガイドに記載。`keyCode === 229` との併用を勧める | 制約と両立する（1行の条件の追加。依存・CSP・ビルドに触れない）。同じ判定は live.js・top_ask.js に既にある。直す価値あり（下の手順3） |
| `js/copying-array-methods` | 2 | `assets/league.js:939`（`rows.slice().reverse()`）・`assets/pro.js:685`（`rows.slice().sort(...)`） | `toReversed()`・`toSorted()` | ガイドに記載なし。Baseline 2023（2023-07）で、30 か月後の 2026-01 頃から Widely available（自分の知識。この調査では確かめていない） | 両立する。ただし動きは変わらず、読みやすさだけの差。わざわざ直す価値は小さい（触るついでなら可） |
| `dynamic-sibling-animations` | 1 | `style.css:3595`（`.mj-houou-card:nth-child(2〜4)` の `animation-delay`） | `calc(sibling-index() * <step>)` の1規則 | Newly available（2026-08-18 から。Chrome 138・Safari 26.2・Firefox 154） | 既定の対象（Widely available）に入らない。iPhone の Safari 26.2 未満では遅延が無くなる（`@supports` の代替が要る）。3行の置き換えに対して対価が小さい。docs/notes/cloudflare.md の見送りの表の「CSS @function / if()」（Baseline に遠い）と同じ型 |
| `scroll-entry-exit-effects/js-scroll-reveal` | 1 | `index.js:231`（`AOS.init`） | CSS の Scroll-driven animations（`animation-timeline: view()`） | Newly available（2026-10-27 から。Chrome 115・Safari 26・Firefox 159） | Newly で、対応の無い環境の代替が要る。AOS は `assets/vendor/aos` のローカル配信なので外部依存の問題は無い。トップの作り直し（#101）の範囲で考えることで、単独で直す価値は小さい。見送りの表との重なりは無い |

### 手順3: IME のガイドと検索欄の照合

`search` の結果（上位5件）。**1.0.4 の `search` の JSON は `id` と `description` の2項目だけで、前提にあった tokenCount・similarity・category・featuresUsed は返らない**（`list` も同じ2項目。順位は配列の並び）。そのため tokenCount の欄には `retrieve` の出力の大きさを書いた（トークン数は英文の目安の 4 バイト/トークンで割った推定）。

| クエリ | 順位 | id | tokenCount | similarity | 所要 |
|---|---|---|---|---|---|
| `IME-safe enter to submit` | 1 | `ime-safe-enter-submit` | 返らない（retrieve 6,482 バイト ≒ 1.6k） | 返らない | 0.78 秒 |
| 同 | 2 | `forms` | 返らない | 返らない | |
| 同 | 3 | `autofill-sign-up-form` | 返らない | 返らない | |
| 同 | 4 | `autofill-address-form` | 返らない | 返らない | |
| 同 | 5 | `autofill-sign-in-form` | 返らない | 返らない | |
| `Enter key IME composition search input` | 1 | `ime-safe-enter-submit` | 同上 | 返らない | 0.73 秒 |
| 同 | 2〜5 | `accessibility`・`forms`・`autofill-sign-in-form`・`menu` | 返らない | 返らない | |

`retrieve ime-safe-enter-submit` は 0.74 秒、6,482 バイト（847 語）。ほかに読んだガイドの大きさ: `dynamic-sibling-animations` 4,776 バイト（0.53 秒）・`scroll-entry-exit-effects` 10,103 バイト（0.56 秒）・`js` 30,418 バイト（≒ 7.6k、0.51 秒）。`search` は手元の埋め込み（パッケージ内の `gen/`）で引くので、ネットワークを待たない。

ガイドの要点（自分の言葉で）:

- 日本語などの変換では、Enter は候補の確定に使われる。自前の keydown で Enter を受けて送信・選択する処理は、変換中に動くと入力の途中で実行されてしまう
- textarea だけでなく、検索欄・名前の変更・コマンドパレットなど1行の input の自前の Enter 処理も同じ。自前の処理の無い form の暗黙の送信は、ブラウザが変換中の Enter を送信にしないので手当て不要
- 判定は `event.isComposing`。ただし Safari は `compositionend` が先に届いて `isComposing` が偽になる不具合があるので、`event.keyCode === 229` を併せて見るのを第一に勧める（`key === 'Enter'` の条件の内側なら、229 を使う仮想キーボードの通常の入力とぶつからない）。`keyCode` を使いたくなければ、`compositionend` の `timeStamp` から 50ms 以内の Enter を捨てる方法もある
- 送信ボタンを必ず置く・入力欄に label を付ける、もあわせて勧めている

検索欄・入力欄で Enter（`keydown`・`keyup`・`submit`）を扱う箇所（`assets/vendor/`・生成済み HTML・`docs/`・`workers/`・`scripts/promo_video/` を除くリポジトリ全体を grep）:

| ファイル:行 | 関数（囲む関数） | 使うページ | 何をするか | 変換中の判定 | ガイドとの差 |
|---|---|---|---|---|---|
| `assets/live.js:596` | `main` → `bindSuggest` の input の keydown | live/ | Enter で選んでいる候補を選ぶ。選んでいなければ候補を閉じる | あり（`isComposing \|\| keyCode === 229` で早期 return、597–598行） | 差なし（#705 で入れた形がガイドの推奨の形と同じ） |
| `assets/live.js:627` | `main` の form の submit | live/ | 送信を止めてその場で絞り込む | 不要（ネイティブの submit） | 差なし |
| `assets/top_ask.js:577` | `initAsk` → `bindSuggest` の input の keydown | nav.js の AI 検索の欄を持つページ（top/・saikyo/ ほか。top_ask.js は nav.js が読み込む、371行） | Enter で候補を選ぶ | あり（578行、live.js と同じ） | 差なし |
| `assets/top_ask.js:423` | `initAsk` の form の submit | 同上 | 質問を送る | 不要（ネイティブの submit） | 差なし |
| `assets/nav.js:291` | `buildAsk` の form の submit | nav.js を読むページ | top_ask.js が届く前の送信を止める | 不要 | 差なし（同じ関数の 336 行の Escape も `isComposing`・229 を見ている） |
| `assets/saikyo.js:726`（指摘は737行） | `DOMContentLoaded`（`.mj-saikyo-n-vs`）の `for (const side …)` の input の keydown | saikyo/vs/ | 候補が出ていれば Enter で先頭の候補を `click()`（移動する） | なし | **差あり**: 変換の確定の Enter で先頭の候補へ移る。legacy-scan の指摘と同じ |
| `assets/saikyo.js:1151` | `DOMContentLoaded`（`[data-saikyo="players"]`）の input の keydown | saikyo/ の選手の検索欄 | Enter で選んでいる候補、または候補が1件ならそれを選ぶ | なし | **差あり**: 候補が1件か、上下キーで選んだ後なら、変換の確定の Enter で選ばれる |
| `assets/league.js:405` | `createSearch` の input の keydown（呼び出しは 588・2276 行） | houou/ の個人成績ほか、league.js を読むページ（generate_houou_pages・pro_pages・saikyo_pages） | 同上 | なし | **差あり**: 同上 |
| `assets/pro.js:1300` | `initCompare` の `PAIR_SIDES.forEach` の input の keydown | pro/ の比較ページ | Enter で選んでいる候補、または1件ならそれを選ぶ | なし | **差あり**: 同上 |
| `assets/title.js:681` | `DOMContentLoaded`（`.mj-title`）の input の keydown | title/ | 最近見た選手を出している間だけ、Enter で選ぶ | なし | 形の上では差あり。ただし最近見た選手は欄が空のときだけ出し（554行）、変換中は欄に文字があるので先頭で return する。実害は無いと見る（推定。ブラウザで確かめていない） |
| `assets/books.js:39` | `apply` の後の input の keydown | books/ | Escape だけ（Enter は扱わない） | — | 対象外 |
| `assets/ryoei/world.js:1137` | window の keydown（1525行） | r/ | Enter・E で目の前の物を使う（入力欄ではない） | — | 対象外（ガイドが除くページ全体のキー操作） |

legacy-scan が拾ったのは差ありの4箇所のうち `saikyo.js:737` の1件だけ。ほかの3箇所（`league.js`・`saikyo.js:1151`・`pro.js`）は、Enter で `choose()` を呼ぶ形で、決まった形（`click()`・`submit()` など）に当たらないため拾われなかったと見る。

ブラウザでの再現はしていない（調査だけの指示のため。headless の合成のキー入力では iPhone の Safari の変換を再現できない）。

### マージ

- 差は docs/logs と docs/decisions だけ（`git diff --no-renames --name-only origin/cloudflare...HEAD`）。手元で `python3 -m unittest discover -s scripts/tests` を流し 2786 件 OK
- 1回目の `git push origin work/1208-mwg:cloudflare` は、確かめの直後にほかのセッション（CHAT-1208-PCR-11）の push が入って non-fast-forward で拒否された。再 fetch → `git merge origin/cloudflare`（衝突なし）→ 作業ブランチへ push → 祖先の確かめ（真）から1回やり直して通った
- push の範囲: `c912348395..1c7b7ebd00`（cloudflare）
- この最終ログは docs/logs のみの追いの push で cloudflare へ入れる

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-MWG-02
- ブランチ: work/1208-mwg
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-MWG-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-mwg
- 確認用URL: なし
- マージ: 済（1c7b7ebd00。ドキュメントのみ〈ログと決定〉）
- issue: なし（#705 は参照だけ。本文・状態・ラベル・コメントは変えていない）
- 判断が必要なこと:
  - (a) legacy-scan の指摘（4種類5件）のうち、制約と両立して直す価値があると見るのは `ime-safe-enter-submit`（`assets/saikyo.js:737`）の1件だけ。`toSorted`・`toReversed` の2件は両立するが動きが変わらず価値は小さい。`sibling-index()`（`style.css:3595`）と Scroll-driven animations（`index.js:231` の AOS）はどちらも Newly available で既定の Widely available に入らず、iPhone の Safari の古い版の代替が要るので見送りでよいと見る（AOS はトップの作り直し #101 の範囲）。Python の生成スクリプトは走査されないので、生成ページの HTML はこの道具では見られない
  - (b) 変換中の Enter の判定が無い自前の Enter 処理が4箇所ある: `assets/saikyo.js:726`（saikyo/vs/、先頭の候補へ移る）・`assets/saikyo.js:1151`（saikyo/ の選手の検索）・`assets/league.js:405`（`createSearch`、houou/ ほか）・`assets/pro.js:1300`（pro/ の比較）。直すなら live.js・top_ask.js と同じ `event.isComposing || event.keyCode === 229` で早期 return する1行（ガイドの第一の推奨と同じ）。`assets/title.js:681` は形の上では判定が無いが、最近見た選手は欄が空のときだけ出すので実害は無いと見る。直すか（issue を起こすか）は平野さんの判断。ブラウザ・実機では確かめていない
  - (c) 必要なときだけ `search`／`retrieve` を使う運用は現実的と見る: 取得済みなら `search` 0.7 秒・`retrieve` 0.5〜0.8 秒・legacy-scan 2 秒（初回の取得込みでも 2 秒）。ガイド1本は 5〜10KB（≒ 1.2k〜2.5k トークン）で、大きい `js` でも 30KB（≒ 7.6k）。ただし既定でテレメトリ（play.googleapis.com）が有効なので、使うなら `DISABLE_TELEMETRY=1` を必ず付ける決め（と、その置き場所）が要る。`install`（skill の導入）はしていない
  - 前提との食い違い（止まらずに記録）: 1.0.4 の `search` の JSON は `id`・`description` だけで、前提にあった tokenCount・similarity・category・featuresUsed は返らなかった。表の tokenCount は `retrieve` の大きさからの推定に替えた
  - テレメトリ: 最初の `--help` と `--version` の2回は止めずに実行したので、利用記録が送られた可能性がある（中身は未確認）
- 未確認の項目: `toSorted`・`toReversed` の Baseline の状態（ガイドに記載が無く、自分の知識で書いた）。(b) の4箇所が実際に変換中の Enter で候補を選んでしまうか（PC の Chrome と iPhone の Safari で、候補が1件になる読みを変換して Enter を押せば確かめられる。直す指示を出すときに確かめる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 56e27754）: https://github.com/retroeater/mj-logs/tree/main/guide/56e27754

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/56e27754/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/56e27754/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/56e27754/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/56e27754/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/56e27754/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/56e27754/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fc74a414.md

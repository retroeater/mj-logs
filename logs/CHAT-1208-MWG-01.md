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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7505e340）: https://github.com/retroeater/mj-logs/tree/main/guide/7505e340

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5f222e2d.md

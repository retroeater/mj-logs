# CHAT-1213-RSC-50

- 着手日時: 2026-12-13
- 対象issue: #388
- ブランチ: work/1213-rsc（調べのコードと実行。マージしない）・work/1213-rsc-log（ログと決定）
- 着手時HEAD: 129da9d04a（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：在籍の連盟プロ全員について、日本語版 Wikipedia の公式 API で記事の「出演」の映画を一覧にする（一度きり、シートは読むだけ） Chat-Ref: CHAT-1213-RSC-50 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示〉（このログ・決定の記録・CHAT-1212-RSC-49 のログの直しだけを work/1213-rsc-log から入れる。work/1213-rsc のコードはマージしない） 作業ブランチ: クラウドセッションで実行する。調べのコードは work/1213-rsc、ログと決定は work/1213-rsc-log を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: work/1213-rsc-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1213-rsc はマージせず、削除もしない（リモートのブランチの削除は平野さんが画面で行う。報告の「判断が必要なこと」に、消してよい状態になったと書く） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-rsc と work/1213-rsc-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
「映画」シートに、萩原聖人のほかの連盟プロの出演映画も入れたい。CHAT-1211-RSC-43 の Wikidata の検索（在籍の全員）では、本人の出演作が見つかったのは萩原聖人だけだった（Wikidata に人の項目がある人しか当たらないため）。そこで、日本語版 Wikipedia に記事がある在籍のプロについて、記事の「出演」の節から映画を拾い、このログに表で書く。平野さんとチャット側がそれを見て絞る。
決定（2026-12-13、平野さん）

* 連盟プロ全員の出演映画を探す。Wikidata（CHAT-1211-RSC-43）の次は、まず Wikipedia の公式 API（無料）で記事のあるプロを調べ、記事の無いプロは後で Claude API の Web 検索で費用の上限の範囲だけ調べる（後のほうは別の指示）（0:00 ごろ）
* Wikipedia を引くコードは一度きりで使い終える。作業ブランチで作って動かし、結果をログに書いたらブランチごと捨てる（本番のコード・ワークフローには残さない）
* 範囲は CHAT-1211-RSC-45 の決定のまま（劇場公開の映画と配信オリジナル。テレビ番組と声だけの出演は入れない）。ただしこの調べでは絞らずに全部書く（絞るのはチャット側と平野さん）
* CHAT-1212-RSC-49 の「判断が必要なこと」への回答: 1 は末尾の置き方でよい（README の並べ方に合わせた）。2 の1件は「カメレオン〈2008年〉」（#53）で、当たった Wikidata の項目が OVA の別作品だったため、チャット側が TMDb の値を入れず備考に書いた。シートは渡した行のとおり

前提（チャット側。平野さんの決定ではない）

* 2026-12-12 の平野さんの決定「外のサイトのページをスクリプトでまとめて読まない」（docs/decisions/operations.md の CHAT-1212-RSC-48 の節）に対し、Wikipedia は公式の API（MediaWiki Action API、`https://ja.wikipedia.org/w/api.php`）で引くので当たらない、とチャット側は見ている。ページの HTML は読まない
* Wikipedia は Code のコンテナから届かない見込み（Wikidata は届かなかった。CHAT-1211-RSC-43）。届かなければ、CHAT-1211-RSC-43・45 と同じく research_candidates.py に一度きりの種別を足し、`gh workflow run research-candidates.yml --ref work/1213-rsc` で Actions から引く（種別 H〜L と同じ置き方。要確認: 前の種別の置き方は CHAT-1211-RSC-43・45 のログの `## 経過`）。どのシートにも書かない。Claude API は呼ばない
* 対象は CHAT-1211-RSC-43 の種別 J と同じ在籍の1,098人（要確認。名簿・「プロ」シートの読み方は種別 J のログのとおり。人数が違えばログに書いて進めてよい）
* 引き方の案（実物に合わせて変えてよい。変えたらログに書く）:
   * 記事の特定: 登録名をそのまま題として `action=query&titles=…&redirects=1&prop=categories|pageprops`（50人ずつ）で引く。あわせて「登録名 (雀士)」「登録名 (麻雀)」「登録名 (プロ雀士)」の題も引く。曖昧さ回避のページ（pageprops の disambiguation）は採らず、件数だけ数える
   * 本人の記事かの見分け: 記事のカテゴリに「麻雀」「雀士」「日本プロ麻雀連盟」のどれかを含むものだけ採る（含まない同名の記事は別人として件数だけ数える）
   * 出演の拾い方: `action=parse&prop=sections|wikitext` で、見出しに「映画」を含む節（「出演」の下の「映画」など）と、見出しが「出演」「出演作品」で中に「映画」を含む行のある節の箇条書きを、1行ずつ拾う。行の wikitext から題（[[…]] のリンク先と表示名）・年・役名・「声の出演」などの注記を取る
   * 間は1秒に1回、User-Agent は `mj-internal research-candidates (https://github.com/retroeater/mj)`（種別 J と同じ形）。maxlag を付け、429・503 は Retry-After を待って3回まで
* 萩原聖人の Wikipedia の映画の行は、「映画」シートの78件との差を見る材料になる（照らすのはチャット側）
* 未マージの work/ ブランチのうち、research_candidates.py・research-candidates.yml を変えているのは work/1115-rsc-autowrite（マージしないと決まっている）だけの見込み（要確認）

手順

1. 前提の「要確認」を確かめる。次に、萩原聖人と、記事の無さそうな1人（平野良栄）の2人だけで引き方を試し（dry-run でなく実際に API を引く）、結果をログに書く。食い違ったときの分岐:
   * 萩原聖人の記事が見つからない・映画の節が拾えない → 節の見出しと wikitext の形をログに書き、拾い方を直してもう一度試す。2回直しても拾えなければ止まる
   * 平野良栄に記事がある → そのまま進めてよい（記事の映画の行も書く）
   * API が Actions からも届かない・利用を断る応答（403 など）→ 止まる（ほかの手段を試さない）
2. 在籍の全員で引き、このログの `## 経過` に書く:
   * API を引いた回数・エラーの数・本人の記事と見た人の数・同名の別人の記事として外した数・曖昧さ回避の数・映画の行が1行以上あった人の数（この3つの数の名前の一覧は書かない。映画の行のある人だけ下の表に出る）
   * 表（映画の節から拾った行を全件。人は登録名の五十音順、人の中は年の新しい順）: `登録名｜記事の題｜節の見出し｜作品の題（リンク先）｜作品の題（表示）｜年｜役名｜注記（声の出演など）`
3. work/1213-rsc-log を origin/cloudflare から作り、このログを work/1213-rsc から写す。上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-13（CHAT-1213-RSC-50、…、#388）」の節で書く（今の内容を読み、矛盾して判断が要るときだけ止まる）。CHAT-1212-RSC-49 のログの `## 報告` の「判断が必要なこと」を「なし（回答: 決定の4点目のとおり。CHAT-1213-RSC-50 で記録した）」に、「未確認の項目」を「なし（#53 カメレオン〈2008年〉。CHAT-1213-RSC-50 の決定）」に直す。cloudflare へマージする。#388 にコメントし、表の件数と調べ方だけを書く（表の中身は写さず、このログの節を指す）。本文・状態・ラベルは変えない

止まる条件

* 手順1の分岐で止まるとき
* どのシートにも書く処理が動いた・Claude API を呼んだ
* work/1213-rsc-log の差分が、このログ・CHAT-1212-RSC-49 のログ・docs/decisions/pros.md の外に出る
* docs/decisions の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 未マージの work/ ブランチ（work/1115-rsc-autowrite を除く）が research_candidates.py・research-candidates.yml の同じ関数・行を変えている（同じファイルの別の箇所ならログに書いて進める）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1213-rsc-log だけ。work/1213-rsc はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-RSC-50.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0章: 「指示」欄の末尾が指示文の最後の行（「不明な点があれば…この行が指示文の最後の行です。」）と一致した。
- 同じ Chat-Ref のコミットは無かった。`RSC` は同じチャットの連番。
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無かった。指示文は見出しの `##` が無い形で貼られていたが、そのまま写した。
- work/1213-rsc・work/1213-rsc-log はリモートにもローカルにも無かった。work/1213-rsc を origin/cloudflare（129da9d04a）から作った。

### 手順1 前提の確かめ
- Wikipedia: このコンテナからは、プロキシが ja.wikipedia.org を 403 で断った（Wikidata と同じ）。前提のとおり、Actions から引いた。
- 未マージの work/ で research_candidates.py・research-candidates.yml を変えているのは origin/work/1115-rsc-autowrite だけだった。
  - `git branch -r` に origin/work/1209-rsc も出たが、`git ls-remote` ではリモートに無かった（削除済みの古い追跡の参照）。
- 種別 H〜L のコードの置き場所: work/1209-rsc は削除済みで、cloudflare には無い。
  - このコンテナのローカルに work/1209-rsc（645899207e）が残っていたので、そこから差分を戻した。
  - 分かれた点（5eef0c3de6）から今の cloudflare までに research_candidates.py が変わったのは1行（`SNS_PAGE_DIRS` から "books" を外した）だけで、戻した差分とは重ならなかった。
  - `git diff 5eef0c3de6 work/1209-rsc -- <3ファイル> | git apply -3` で戻した（4107b563fc）。テストは OK だった。
- 在籍の人数: 「プロ」シートの「表示」が Y の人は 1,098人だった（前提のとおり）。読み方は種別 J と同じ `pro_sheet.select`。並べ替えのために「ソートキー」も読んだ。
- どのシートにも書いていない。Claude API も呼んでいない（種別 M の経路にどちらも無い）。

### 手順2 コード（work/1213-rsc。マージしない）
- 種別 M を足した: df8e138f0e、7398752907、4259350806。
- 記事の特定: 登録名と「登録名 (雀士)」「登録名 (麻雀)」「登録名 (プロ雀士)」の4題を、50題ずつ `action=query&redirects=1&prop=categories|pageprops&cllimit=max` で引く。カテゴリの続き（continue）は引き切る。
- 本人の記事: カテゴリに「麻雀」「雀士」「日本プロ麻雀連盟」のどれかがある記事。
  - 曖昧さ回避（pageprops の disambiguation）と、語の無い記事（同名の別人）は数だけ数える。
  - 指示の案から変えた点: リダイレクトを辿った先の記事は、カテゴリに「年生」か「存命人物」もあるときだけ本人とした。団体や番組の記事へのリダイレクトを本人とみないため（レビューの要修正2）。
- 拾い方の案から変えた点: `action=parse&prop=wikitext` で wikitext を読み、節の見出しは wikitext の `== … ==` から自分で辿った（`sections` は使っていない）。
  - 拾う行: 見出しか見出し代わりの行（「; 映画」「'''映画'''」）に「映画」がある節の箇条書き（`*`・`#`）。または、見出しに「出演」がある節で、行に「映画」がある箇条書き。
  - 行から取るもの:
    - 作品: 年ではない最初の `[[…]]` をリンク先と表示にする。仮リンクは題にする。リンクが無ければ『』の中、それも無ければ行の頭から「（」の前まで。
    - 年: 行の最初の「NNNN年」。無ければ、上の「* 2008年」「; 2008年」の行の年。
    - 役名: 最後のダッシュの後ろの「… 役」。
    - 注記: 「声の出演」「（声）」「吹き替え」「ナレーション」「本人役」「特別出演」「友情出演」「カメオ」「配信」「Netflix」「Amazon」の有無。
- 間と礼儀: 1要求ずつ直列で、間は 2秒（種別 J の `wd_request` の間をそのまま使った。指示の1秒より長い）。UA は `mj-internal research-candidates (https://github.com/retroeater/mj)`。maxlag=5 を付けた。
  - 429・503 は Retry-After を待って3回まで。maxlag の応答（HTTP 200 の error）は5秒×回数を待って3回まで。query の接続の切れは同じ束を3回まで引き直す。
- テスト: WikipediaTest を6本足した。`python3 -m unittest discover -s scripts/tests` は OK（3285件、skipped=1）。

### 手順1 2人での試し（run 48989794632、df8e138f0e、成功）
- 萩原聖人と平野良栄で、実際に API を引いた。
- 結果: API 2回、エラー 0件。本人の記事と見た人は1人、同名の別人の記事は0件、曖昧さ回避は0件。映画の行は92行で、全部萩原聖人。
- 萩原聖人: 記事「萩原聖人」の「出演 > 映画」の節から行が拾えた。「出演 > 吹き替え」「出演 > 配信ドラマ」の行のうち、「映画」を含むものも入った（絞らずに全部書く、の決定のとおり）。
- 平野良栄: 記事が無かった（4題とも無い）。
- 題にダッシュを含む行（「長崎-閃光の影で-」）とリンクの無い行で、役名と題の切り出しがずれていた。7398752907 で直した。

### レビュー（新しい文脈のサブエージェント、1回）
- 要修正の4点は、すべて 4259350806 で直した。
  1. maxlag と一時的な失敗で全体が止まる。→ 引き直すようにした。
  2. 団体などへのリダイレクトを本人とする。→ 人物のカテゴリを条件にした。
  3. 「* [[2008年]]」を作品の行にしてしまう。→ 年だけの行として扱うようにした。
  4. 仮リンクの題が空になる。→ 仮リンクを題にするようにした。
- 任意の点:
  - 直したもの: 年の文脈が次の見出し代わりの行まで残る点、`#` の箇条書きを拾わない点、「声」の部分一致。
  - 残したもの:
    - 作品の下の補足の行（「** 監督: 某」）も行に出る。
    - 役名は「役」で終わる形しか取らない。
    - 配給会社のリンクが先にあると作品を取り違える。
    - 題に年を含む作品で年を取り違える。
    - 「出演」の外の「映画化」の節も拾う。
    - 表（wikitable）の出演作は拾わない。
  - 残した理由: 表は人が見て絞るので、拾い過ぎは表で分かる。表の形の出演作は、指示の範囲（箇条書き）の外。
- 全員の run は、レビューの前のコード（7398752907）で一度起動していた（48989974080）。直した後のコードで引き直すため、自分で取り消した（取り消しは HTTP 202）。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7b94e517）: https://github.com/retroeater/mj-logs/tree/main/guide/7b94e517

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b94e517/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b94e517/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b94e517/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b94e517/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b94e517/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b94e517/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d7adea02.md

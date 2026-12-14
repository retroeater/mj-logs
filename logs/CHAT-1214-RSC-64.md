# CHAT-1214-RSC-64

- 着手日時: 2026-12-14
- 対象issue: #388（候補の調べもの）
- ブランチ: work/1214-rsc（ログと決定。マージ済みだったので origin/cloudflare まで進めた）、work/1214-rsc-prof（調べのコード。マージしない）
- 着手時HEAD: db5848b700

## 指示

【Claude作成】Claude Code 向け指示：連盟プロの誕生日・出身地の空欄を Web 検索で調べ、出典付きの候補を R_候補 の「候補」タブに書く（一度きりの種別、コードはマージしない） Chat-Ref: CHAT-1214-RSC-64 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。調べのコードはマージしない〉 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-rsc-prof と work/1214-rsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。調べのコードは新しい作業ブランチ work/1214-rsc-prof を origin/cloudflare から作る。ログと決定は work/1214-rsc を使う（マージ済みなら origin/cloudflare から作り直す）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: work/1214-rsc は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1214-rsc-prof はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
「プロ」シート（在籍の連盟プロ）の誕生日・出身地の空欄を、Claude API の Web 検索で出典付きの候補にし、R_候補 の「候補」タブに書く。平野さんが候補タブで出典を見て、採用したものを「プロ」シートに入れる。11月分の API クレジット（2026-12-17 9:00 JST に失効）の使い道の 7 番目。
決定（2026-12-14、平野さん）

* 11月分の残高の使い道は 1・2・3 → 5 → 7 → 9 の順（docs/decisions/pros.md の CHAT-1214-RSC-60 の節に記録済み）。この指示は 7
* 対象の項目は「誕生日」と「出身地」の2つ（「よみ」は対象にしない）
* 調べた値は R_候補 の「候補」タブに出典付きで書く。公開のログには件数だけを書く。本体の「プロ」シートに入れるのは平野さん
* ワークスペース ryoei-pro-oneoff の月の支出上限を $120 から $160 に上げた（13:21 のスクリーンショット: 使用済み $99.73・上限 $160。7 と 9 のため）

前提（チャット側。平野さんの決定ではない）

* 作り方は、種別 P（CHAT-1214-RSC-60、work/1214-rsc-o）・種別 A（名前かな、#628）にならい、`scripts/research_candidates.py` に一度きりの種別を足す（記号は使われていない次の英大文字。Q のつもり（要確認））。モデル claude-haiku-5-5・キー ANTHROPIC_API_KEY_ONEOFF・1回の上限 `--max-cost`（$5 まで）は種別 P と同じ
* 対象: 「プロ」シートで「表示」が Y の人のうち、誕生日か出身地が空の人。1人1回で、空の項目だけを聞く。対象の読み方は `generate_pro_pages.py` の読み方（`lib/sns.fetch_pros()`）に合わせる（要確認）
* 候補の値の形は、シートの今ある値の形に合わせる（誕生日に年を持つか・月日だけか、出身地は「都」「府」「県」を付けない形〈表示のときにコードで付ける、docs/decisions/pros.md の 2026-12-07 の節〉など。実物の形を確かめ、ログに形だけを書く）。年が分からず月日だけ分かる誕生日も候補にし、備考に「年は不明」と書く
* 調べ方: web_search・web_fetch は種別 A と同じ（`max_uses` 2、ryoei.pro を `blocked_domains` で外す）。連盟の公式のプロフィール・本人の SNS・Wikipedia などを出典にする。同姓同名の別人を拾わないよう、出典に「麻雀」の語か連盟の名があることを求める
* 確度（チャット側の案。実装で直してよい）: 照合済み＝出典の URL を同じ会話の web_fetch で取っていて、引用文がその本文にあり、引用文に名前と候補の値（誕生日は月と日、出身地は都道府県名）がある。未照合＝候補はあるがどれかに合わない（理由を備考に）。見つからない＝ `found` が偽
* 候補タブの見出し（種別／対象キー／対象／候補／確度／出典URL／引用文／調べた日時／モデル／費用／状態／備考）は今のまま使う。対象キーは「名前 誕生日」「名前 出身地」の形（1人2項目なら2行）
* ログ（public の mj-logs に写る）には、名前と値を書かない。誕生日・出身地の空欄の有無も名前と結びつけない。書くのは件数（項目ごとの対象・照合済み・未照合・見つからない）と実額・run の番号だけ。試しの結果もログには件数と確度だけを書き、値は候補タブで見る
* 費用: 1人あたり約 $0.02〜0.03（種別 P の試しの実額から。チャット側の見積もり）。対象が1,000人を超えるなら $30 を超えうる

手順

1. 種別を足して試す: work/1214-rsc-prof に種別を足し、テストを通し、新しい文脈のサブエージェントにレビューさせる（収束は docs/notes/self-review.md のとおり）。対象の数（誕生日が空・出身地が空・両方が空の人数）を dry-run で数えてログに書く。対象のうち10人を選んで1回試し（`--max-cost` 1、候補タブに書く）、件数・確度・実額をログに書く
2. 全件を回す: 残りの対象を、1回の上限 $5 の run に分けて回す（候補タブに書く）。run の番号・件数・確度ごとの件数・実額・所要時間と、合計の実額をログに書く
3. work/1214-rsc でこのログを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-14（CHAT-1214-RSC-64、誕生日・出身地の空欄の候補）」の節で書き、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。docs/notes/research-candidates.md の「種別」の表に、この種別の行（一度きり・コードは work/1214-rsc-prof に残してマージしていない）を足す

止まる条件

* 手順1で、対象が1,500人を超える（試しの後、全件を回さずに数を書いて判断待ち）
* 試しの10人で「見つからない」のほかが3人未満（調べ方が合っていない見込み。全件を回さずに判断待ち）
* 合計の実額が $30 に届いた（そこまでの結果をログに書いて止まる。手順3は進めてよい）
* Anthropic API の例外（利用の上限・クレジット不足など）が出た（それまでの結果を書いて止まる。手順3は進めてよい）
* 「候補」タブのほかのタブ・ブックに書く処理が動いた
* ログに名前と誕生日・出身地を結びつけて書きそうになった（書かずに止まる）
* 未マージの work/ ブランチが `scripts/research_candidates.py`・`scripts/lib/candidates_book.py` の同じ関数を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。別の箇所なら止まらずログに書く）
* work/1214-rsc の差分が、このログ・docs/decisions/pros.md・docs/notes/research-candidates.md の外に出る
* docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-RSC-64.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認:
  - 同じ Chat-Ref のコミットは無かった。0章ゲートは指示文の最後の行で確かめた。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無かった。
  - #388 は open で、他のセッションの着手中のコメントは無かった。着手中のコメントを書いた（issuecomment-7693869315）。
  - work/1214-rsc はマージ済みだったので、origin/cloudflare まで fast-forward して使った。
  - 未マージの work/ で `scripts/research_candidates.py`・`scripts/lib/candidates_book.py` を変えているのは origin/work/1115-rsc-autowrite だけだった（種別 D の速報の関数・`parse_args`・見出し）。このブランチはマージしないと決まっている（docs/decisions/automation.md「RSC-31 の作業ブランチ work/1115-rsc-autowrite はマージしない」）。そのため止まる理由にしない。
  - 種別 P のコード（work/1214-rsc-o、リモートには無い。ローカルの 09eefff930〜e5e826d599）と、cloudflare の種別 A・G の作りを読んだ。
- **前提の食い違い（止まる）**: 指示文は「「プロ」シートの誕生日・出身地の空欄」とし、採用した値は平野さんが「プロ」シートに入れるとしている。しかし今のコードでは、誕生日は「プロ」シートに無い。
  - `scripts/lib/meibo.py` の docstring:「連盟員名簿データ(公式の名簿シートの「公開」タブ)を読み…属性(性別・入会期・段位・誕生日)は「プロ」シートに写さず、ビルド時にここから読んで登録名(漢字)で「プロ」シートと結合する。…誕生日は月日のみ(年なし)」。
  - `scripts/generate_pro_pages.py` の `COLUMNS`（「プロ」シートから読む列）は、登録名・SNS・出身地だけだった。誕生日は名簿から読む（#536）。
  - `scripts/lib/pro_sheet.py` に誕生日の見出しの定数は無く、`HOMETOWN = "出身地"` はある。
  - このため、誕生日の候補を「プロ」シートに入れる先が無い。名簿は公式の名簿シートで、「プロ」シートとは別のブック。止まる条件「docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る」と、CLAUDE.md「指示文に書かれた事実は…前提と実物が食い違ったら…中断して報告する」に当たる。コードを書く前に止まった（work/1214-rsc-prof はローカルに作っただけで、コミット・push はしていない）。
- 判断の材料（名前は書かない。生成物 `workers/ask/data-profile.json`〈cloudflare の d2e298da48、2026-12-14 の再生成〉の在籍者 1,098名から数えた。シートは読んでいない）:
  - 誕生日が空: 27名。出身地が空: 405名。両方が空: 18名。どれかが空: 414名（1,500名を超えない）。
  - 値の形:
    - 誕生日は名簿の「MM/DD」（年なし。`meibo.py` の docstring）。
    - 出身地は「プロ」シートの短い書き方（「東京」「北海道」。都・府・県は表示のときにコードで付ける。`generate_pro_pages.py` の `HOMETOWN_SUFFIX`）。
  - 見積もり（指示文の1人 $0.02〜0.03 から）: 出身地だけの405名で約 $8〜12、両方の414名で約 $8〜13。
- 調べ・試し・全件の run は行っていない（Claude API は呼んでいない。実額 $0）。

## 報告

- 状態: 判断待ち / 続き: CHAT-1214-RSC-65
- ブランチ: work/1214-rsc（ログと決定）。work/1214-rsc-prof はローカルに作っただけで、push していない（コードを書く前に止まった）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1214-RSC-64.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1214-rsc
- 確認用URL: なし
- マージ: ログと決定のみ
- issue: #388（着手中と判断待ちのコメント）
- 判断が必要なこと:
  - 誕生日は「プロ」シートに無く、公式の名簿シート（「公開」タブ、月日だけ）から読んでいる（`scripts/lib/meibo.py`）。誕生日が空の在籍者は27名。どうするか:
    1. 出身地（405名が空）だけを調べる。誕生日は対象から外す。
    2. 誕生日も調べて候補タブに書く。採用した値の入れ先（名簿は公式のシートで、平野さんが直せるか。または「プロ」シートに誕生日の列を足して名簿の空欄を補うか）を決める。
    3. 取り下げる。
  - 出身地は「プロ」シートの「出身地」列（短い書き方）で、指示文の前提どおりだった。
- 未確認の項目:
  - 空欄の人数は生成物（`workers/ask/data-profile.json`）から数えた。シートは直接読んでいない。dry-run（シートを読む）は、続きの指示で種別を足した後に行う。
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2ab1e73b）: https://github.com/retroeater/mj-logs/tree/main/guide/2ab1e73b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ab1e73b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/db5848b7.md

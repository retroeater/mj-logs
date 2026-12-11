# CHAT-1211-RSC-43

- 着手日時: 2026-12-11
- 対象issue: なし（指示文に issue の指定なし）
- ブランチ: work/1209-rsc（Wikidata の種別と実行）・work/1211-rsc-log（ログと決定）
- 着手時HEAD: 667036e95e（work/1209-rsc）

## 指示

【Claude作成】Claude Code 向け指示：Wikidata で在籍の連盟プロの出演作（映画・配信作品など）を一覧にし、映画の決定を記録する（一度きり。コードは work/1209-rsc に残す） Chat-Ref: CHAT-1211-RSC-43 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい（ログと決定の記録だけを work/1211-rsc-log から入れる。work/1209-rsc のコードはマージしない） 貼る時機: CHAT-1211-RSC-42 の完了の後（同じ work/1211-rsc-log を使うため） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-rsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。あわせて、ログと決定だけを入れるため、work/1211-rsc-log の作成と push も許可している。 作業ブランチ: クラウドセッションで実行する。未マージの work/1209-rsc を続けて使う（調べものを research-candidates.yml から作業ブランチで起動できる形が残っているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。ログと決定を入れる work/1211-rsc-log は、RSC-42 でマージ済みなら origin/cloudflare から新しく作り直す（手順は同じ節。`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1209-rsc はマージしないので残る 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、CHAT-1211-RSC-42 のログの状態が「完了」であることを確かめる（違えば何もせず止まる）。あわせて、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
連盟プロが出演している映画（劇場公開作・Netflix や Amazon などの配信オリジナル・ドキュメンタリー）を「映画」シートに入れるため、Wikidata で候補の一覧を作ってこのログに書く。あわせて、2026-12-11 の平野さんの決定を docs/decisions に記録する。
決定（2026-12-11、平野さん）

* 連盟プロが出演している映画を「映画」シートに入れたい。萩原聖人と平野良栄（Amazon Prime Video の「Mind Games - The Experiment」）が必ず入るようにする。Netflix・Amazon などの配信オリジナルも入れたい。調べで拾えないものは手で補ってよい
* 「映画」シートの固有キーは TMDb の ID にする。ただし TMDb の API は使わない（規約に、AI に基づくアプリと関連づけた利用の禁止〈ryoei.pro の AI 検索に触れるおそれ〉と、TMDB のロゴ・注記の掲示の義務があるため）。ID は作品を指す番号としてだけ持つ
* 出演作の検索は Wikidata（CC0）で行い、サムネイルと日付は楽天ブックスの DVD・Blu-ray のジャケット・発売日を使う（楽天以外の画像は使わない。配信だけの作品は画像なし）
* サイト全体の前提: ryoei.pro にアフィリエイトは導入しない

前提（チャット側。平野さんの決定ではない）

* 書き場所の案: 映画の決定は docs/decisions/pros.md（個別ページの面の決定と同じ所）に「## 2026-12-11（CHAT-1211-RSC-43）」で。アフィリエイトの前提はサイト全体の方針の書き場所（docs/decisions/README.md で分野を見て選ぶ。要確認）。今の内容を読んでから書き、同じ趣旨の記述があれば置き換え・拡張してよい
* 調べ方: Wikidata の SPARQL（`https://query.wikidata.org/sparql`。鍵は要らない。User-Agent に連絡先〈リポジトリの URL〉を入れ、間をあけて引く）で、出演者（P161）の日本語のラベルか英語のラベルが在籍者の登録名か英字名（pro/ の slug の元の、名簿の英字）に一致する人の出演作を引く。作品の種類は映画・テレビ映画・ドキュメンタリー映画・配信のシリーズなどを広めに取り（P31 で絞り過ぎない）、種類も表に出す。名前は 100人ずつ程度に分けて引く（要確認。実物に合わせて変えてよく、変えたら理由をログに書く）
* Wikidata は Code のコンテナから届かない見込みなので、research_candidates.py に種別を足し、`gh workflow run research-candidates.yml --ref work/1209-rsc` で起動する（種別 H・書籍と同じ置き方。Claude API は使わない。どのシートにも書かない）
* 「Mind Games - The Experiment」と平野良栄は Wikidata に無い見込み（要確認）。無ければ表の外に「Wikidata に無い」と書くだけでよい（平野さんが手で補う）
* 同姓同名の別人は混ざってよい。絞るのはチャット側と平野さん

手順

1. 上の前提（Wikidata に Actions から届くこと・SPARQL の引き方・名簿の英字名の読み方）を実物で確かめ、食い違えばログに書く（進められない食い違いなら止まる）。issue は変えない
2. 種別を足し（試験が通ること）、work/1209-rsc で起動する。run のログから次をこのログの `## 経過` に書く:
   * 在籍の人数（数だけ）・SPARQL の回数・エラーの数・当たった人の数（日本語名で・英字名で）
   * 表（全件）: `登録名｜一致した名前（日本語/英字）｜作品の題（日本語、無ければ英語）｜種類｜公開日（P577）｜TMDb の ID（映画 P4947／テレビ P4983）｜IMDb の ID（P345）｜Wikidata の ID`。登録名ごとに公開日の新しい順
   * 萩原聖人の件数と、平野良栄・「Mind Games - The Experiment」が Wikidata にあるか
3. work/1211-rsc-log を origin/cloudflare から作り、このログを work/1209-rsc から写し、上の決定を docs/decisions に書いて、cloudflare へマージする

止まる条件

* Wikidata が Actions から届かない・429 が続く（その時点までの結果をログに書いて止まる）
* 当たった作品が 3,000件を超えた（絞り方の案を書いて止まる。表は書いてよい）
* どのシートにも書く処理が動いた
* work/1211-rsc-log の差分がこのログ・docs/decisions の外に出る
* docs に、映画の扱い・アフィリエイトについてこの指示と矛盾する、より新しい記述がある
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1211-rsc-log だけ。work/1209-rsc はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-RSC-43.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- CHAT-1211-RSC-42 のログ（origin/cloudflare）の状態は「完了」。同じ Chat-Ref のコミットは無い。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない。0 の「指示」欄の末尾は指示文の最後の行と一致
- 指示文に issue の指定は無い（着手中のコメントを書く issue は無し）。映画の一覧の issue は #388（open。「平野さんが「映画」のタブを作ったら着手する」）。指示のとおり issue は変えない
- 0章ゲート: `research_candidates.py`・`research-candidates.yml`・その試験を変える未マージの work/ ブランチは、work/1209-rsc のほかに `work/1115-rsc-autowrite` だけ（RSC-39 と同じ扱いで止まらない）。docs/decisions/pros.md を変える未マージのブランチに work/1130-prp-pre・work/1204-prp-nenpyo がある（決定を末尾に足すだけなので止まらない）
- docs（logs を除く）で映画・アフィリエイト・TMDb・Wikidata を `git grep`: 映画は docs/decisions/features.md（#388 を現行サイトで作る・順番は最後、2026-10-05）と handover.md（#388 は「映画」のタブ待ち）だけで、この指示と矛盾しない。アフィリエイト・TMDb・Wikidata の記述は無い
- work/1209-rsc は RSC-42 の続き（667036e95e）。origin/cloudflare は祖先でないが、RSC-42 と同じ理由（RSC-39〜41 のログの衝突）で取り込まない。work/1211-rsc-log は RSC-42 で cloudflare へマージ済み

### 手順1（前提の確かめ）

- Wikidata はこのコンテナから届かない（query.wikidata.org・www.wikidata.org ともにプロキシが拒否）。前提どおり Actions から引く
- 名簿の英字名: 英字の姓・名は「プロ」シートには無く（廃止した列）、名簿のスプレッドシートの「【2】値貼付」シートの「登録名英字姓」「登録名英字名」にある（`lib/meibo.fetch_english_names()`。pro/ の slug もここから作る）。Wikidata の英語のラベルの形に合わせ、各語の先頭だけ大文字にして「名 姓」と「姓 名」の2つで引く
- 引き方: 日本語のラベル＝登録名、英語のラベル＝上の2つを `VALUES` に入れ、そのラベルの項目が P161 の作品を作品ごとに1行（題は日本語、無ければ英語。種類は P31 の日本語のラベル〈無ければ英語〉を「・」でつなぐ。公開日は P577 の最も古い日）。P31 では絞らない。100人ずつ（1回の SPARQL で 200〜300個のラベル）は前提のまま
- 実物の確かめ: dry-run の run 48719693894 で在籍 1,098人・名簿に英字名のある人 1,098人・SPARQL 11回の見込み。run 48719768162（targets 萩原聖人）で Actions から SPARQL が通り、25件（日本語名・英字名の両方で当たった）。シートは読むだけ（Sheets API 6回、書き込みなし）。平野良栄（日本語・英字）と「Mind Games The Experiment」は Wikidata の検索で0件

### 手順2（種別 J の追加）

- 種別 J を足した（f53bae54b8）: `research_candidates.py` に `wd_*`・`run_movies`、`research-candidates.yml` に選択肢 J、docs/notes/research-candidates.md・github-actions.md に J の行。UA は `mj-internal research-candidates (https://github.com/retroeater/mj)`。間は 2秒、429・503 は Retry-After（無ければ 10秒×回数）待って 3回まで引き直し、尽きたら止める。作品の行が 3,000件を超えたら表を出して終了コード 1
- 試験 MovieTest 7本（英字名の形・ラベルのエスケープ・日本語名と英字名のまとめ・並び・100人ずつと止まり方・引き直し・dry-run は引かない・3,000件超え）。`python3 -m unittest discover -s scripts/tests` はすべて通った

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3d5ee8bf）: https://github.com/retroeater/mj-logs/tree/main/guide/3d5ee8bf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3d5ee8bf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

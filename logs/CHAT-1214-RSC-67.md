# CHAT-1214-RSC-67

- 着手日時: 2026-12-14
- 対象issue: #388（候補の調べもの）
- ブランチ: work/1214-rsc（ログと決定。マージ済みだったので origin/cloudflare まで進めた）、work/1214-rsc-prof（調べのコード。マージしない）
- 着手時HEAD: 57218f1937

## 指示

【Claude作成】Claude Code 向け指示：在籍の連盟プロ全員の、麻雀以外のテレビ・配信番組への出演を Claude API の Web 検索で調べ、出典付きの表をログに書く（一度きりの種別、コードはマージしない）
Chat-Ref: CHAT-1214-RSC-67
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。調べのコードはマージしない〉
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-rsc-prof の push と work/1214-rsc の作成・push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。調べのコードは未マージの work/1214-rsc-prof を続けて使う（RSC-66 で種別 Q を 7936808508 まで push 済み。リモートに無ければ止まる）。ログと決定は work/1214-rsc を使う（マージ済みなら origin/cloudflare から作り直す）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: work/1214-rsc は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1214-rsc-prof はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
在籍の連盟プロが出演した、麻雀以外のテレビ番組・配信のオリジナル番組を、出典付きで集める。「映画」シートの調べ（種別 N・O、CHAT-1213-RSC-51〜53）と同じ形で、結果はログの表にし、チャット側が TSV にして平野さんに渡す。シートを作るかは、結果を見てから平野さんが決める。11月分の API クレジット（2026-12-17 9:00 JST に失効）の使い道の 9 番目。
### 決定（2026-12-14、平野さん）

* 7（誕生日・出身地の空欄の候補）は RSC-66 で終える（誕生日 27名・出身地の試し20人で、照合済みは0件だった）。候補タブの Q の行（未照合4件）の採否と入れ先は、平野さんが候補タブを見て決める
* 9 の範囲は「麻雀以外の番組だけ」: ドラマ・バラエティ・ドキュメンタリー・情報番組・クイズなどで、テレビ（地上波・BS・CS）と配信のオリジナル番組（ABEMA・Netflix・Prime Video・U-NEXT など）。YouTube などの動画サイトの動画は入れない。麻雀の対局・解説・実況・講座の番組は入れない（live/ などで扱っていて、数も膨大なため）
* 結果は出典付きの TSV で平野さんに渡す（チャット側が作る）。シートはまだ作らない

### 前提（チャット側。平野さんの決定ではない）

* 作り方: 映画の種別 N（`gh api repos/retroeater/mj/commits/f3c9b63e26` で取れるコミット。ブランチ work/1213-rsc は削除済み）の調べ方と `range:<開始>-<終わり>` の回し方にならい、work/1214-rsc-prof の `scripts/research_candidates.py` に一度きりの種別を足す（記号は使われていない次の英大文字。R のつもり（要確認））。N のコミットが取れなければ、種別 Q（同じブランチ）の作りを基にする
* 対象: 在籍の連盟プロの全員（「プロ」シートの「表示」が Y。RSC-53 では940人だった。Wikipedia に記事がある人も含める）。シートは読むだけで、どのシートにも書かない
* 設定: モデル claude-haiku-5-5・`max_uses` 2・ryoei.pro を `blocked_domains`・キー ANTHROPIC_API_KEY_ONEOFF（N と同じ）
* 問い方（チャット側の案。実装で直してよい）: 本人（日本プロ麻雀連盟の所属の麻雀プロ）が出演した、上の範囲の番組を返す。1件ごとに: 番組名・局または配信先・放送年（分かれば年月日）・出演の形（レギュラー／ゲスト／ドキュメンタリーの被写体／ナレーション など）・出典の URL と短い引用文。同姓同名の別人の可能性があれば印を付ける。見つからなければ空で返す
* 範囲の外として捨てる（理由をログの件数に数える）: 麻雀の対局・解説・実況・講座の番組／YouTube などの動画サイト／ラジオ／CM／映画（「映画」シートで扱う）
* 回し方: 1回の run は 70〜90人（RSC-53 で、起動から終わりまでが Code の待機の上限15分に収まった人数）。1回の上限 `--max-cost` は $5 まで。合計の上限は $30。費用は1人あたり約 $0.02（RSC-53 の $0.0197）で、全員で約 $20 の見込み（チャット側の見積もり）
* ログに書く表（当たった人だけ）: 番号｜名前｜番組名｜局・配信｜放送年（日）｜出演の形｜出典URL｜引用文（短く）｜同名の可能性。番組が無かった人の名前は書かない（RSC-53 の決まり）
* ワークスペース ryoei-pro-oneoff の今月の残りは約 $58（チャット側の見積もり。Console は見ていない（要確認））

## 手順

1. 種別を足して試す: work/1214-rsc-prof に種別を足し、テストを通し、新しい文脈のサブエージェントにレビューさせる（収束は docs/notes/self-review.md のとおり）。対象の人数を dry-run で数えてログに書く。先頭の30人で1回試し（`--max-cost` 1）、当たりの人数・番組の数・範囲の外として捨てた数（理由ごと）・実額をログに書く
2. 全員を回す: 残りを `range` で 70〜90人ずつの run に分けて回す。回ごとの run の番号・人数・実額・所要時間と、合計の人数・当たりの人数・番組の数・実額・1人あたりをログに書く。終わったら、表を名前の50音順（同じ人の中は放送年の順）でログに書く
3. work/1214-rsc でこのログを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-14（CHAT-1214-RSC-67、出演番組の調べ）」の節で書き、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。docs/notes/research-candidates.md の「種別」の表に、この種別の行（一度きり・コードは work/1214-rsc-prof に残してマージしていない）を足す。#388 に、回した人数・当たりの人数・番組の数・実額をコメントする（本文・状態・ラベルは変えない）

## 止まる条件

* 試しの30人の run が失敗した、または1人あたりの実額が $0.05 を超えた（全員を回さずに判断待ち）
* 合計の実額が $30 に届いた（そこまでの結果をログに書いて止まる。手順3は進めてよい）
* Anthropic API の例外（利用の上限・クレジット不足など）が出た（それまでの結果を書いて止まる。手順3は進めてよい）
* どのシートにも書く処理が動いた
* 未マージの work/ ブランチが `scripts/research_candidates.py` の同じ関数を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。work/1214-rsc-prof は除く。別の箇所なら止まらずログに書く）
* work/1214-rsc の差分が、このログ・docs/decisions/pros.md・docs/notes/research-candidates.md の外に出る
* docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-RSC-67.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認:
  - 同じ Chat-Ref のコミットは無かった。0章ゲートは指示文の最後の行で確かめた。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無かった。
  - #388 は open で、他のセッションの着手中のコメントは無かった。着手中のコメントを書いた（issuecomment-7703100327）。
  - work/1214-rsc-prof はリモートの 7936808508 にあった。work/1214-rsc はマージ済みだったので origin/cloudflare まで fast-forward した。
  - 未マージの work/ で `scripts/research_candidates.py` を変えているのは、origin/work/1115-rsc-autowrite（マージしないと決まっている。docs/decisions/automation.md）と work/1214-rsc-prof（このコード）だけだった。
- 種別 N のコミット（f3c9b63e26）は取れた。
  - 同じブランチの上には H〜N の種別があり、どれも未マージ。記号は使われていない R にした（A・B・C・D・G・H〜N・O・P・Q が使われている）。
- 種別 R を work/1214-rsc-prof に足した（9f6c906f18・7a1e7f27b1）。作りは N の `run_films` にならった。
  - 対象: 在籍の全員（「プロ」の表示が Y）。ソートキーの順に番号を振る。
    - N と違い、Wikipedia の記事の有無で分けない（指示のとおり全員）。
    - 入力 `targets` は `range:開始-終わり[:digest]`。digest は在籍の並びから作り、回の間で並びが変わると止まる。
  - 問い方: 指示の案のとおり。答えは1件ごとに番組名・局または配信先・放送の年（日）・種類・出演の形・同名の可能性・出典の URL・引用文。
    - 種類は、範囲の中（ドラマ・バラエティ・ドキュメンタリー・情報番組・クイズ・その他の番組）と範囲の外（麻雀の番組・動画サイト・ラジオ・CM・映画）から選ばせる。
    - 範囲の外はコードで捨て、理由ごとに数える。局・配信先が YouTube などの番組も「動画サイト」として捨てる。
  - 設定: claude-haiku-5-5・`max_uses` 2・ryoei.pro を `blocked_domains`・キー ANTHROPIC_API_KEY_ONEOFF（ワークフローの既定）。
  - どのシートにも書かない。結果は実行サマリにだけ出す。番組が無かった人、捨てた番組だけの人、答えの無かった人は、番号だけで出す。
  - ワークフロー（作業ブランチだけ）: `kind` の選択肢に R を足した。R のときだけ timeout を60分にした（N と同じ）。
  - テスト: ShowTest を6本足した。`python3 -m unittest discover -s scripts/tests` は OK（skipped=1）。
  - レビュー（新しい文脈のサブエージェント）の結論は問題なし。低の指摘への対応は次のとおり。
    - 出典が局の公式の動画ページでも、番組を捨てないようにした。動画サイトの判定は局・配信先の欄だけで行う。
    - 止めたときの検査を足した。
    - 時間切れで結果が消える点は、run を90人に刻んで避ける。
    - 番号から人が分かりうる点は、N と同じ上限として扱う。
- dry-run（run 49315098720）: 在籍 1,098人（並びの digest 845ed8b545ff）。RSC-53 の940人より多い。
- 試し（run 49315825859、`range:1-30:845ed8b545ff`・`max_cost` 1。14:59:44〜15:03:43 UTC、約4分）:
  - 結果: 30人を調べ、番組のあった人は0人・番組 0件。
  - 範囲の外として捨てた番組: 9件（麻雀の番組 7・動画サイト 2）。
  - 実額: $0.5735（1人あたり $0.0191）。要求は30回、検索は48回、取得は0回。
  - run は成功し、1人あたりは $0.05 以下だったので、全員を回すことにした。
- 全員: 31〜1,098番を90人ずつ12回に分けて、順に回す（`max_cost` 3。同じ concurrency の group で1つずつしか動かない）。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 16e48e01）: https://github.com/retroeater/mj-logs/tree/main/guide/16e48e01

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/16e48e01/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/16e48e01/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/16e48e01/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/16e48e01/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/16e48e01/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/16e48e01/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b6ef153c.md

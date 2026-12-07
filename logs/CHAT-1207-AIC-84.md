# CHAT-1207-AIC-84

- 着手日時: 2026-12-07
- 対象issue: なし
- ブランチ: work/1207-aic
- 着手時HEAD: ab11553c6c

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1207-AIC-79 の続き（シートに触れる指示の規則を1つの文書にまとめる・P1・P2 を入れる・振り返りの節を書く）
Chat-Ref: CHAT-1207-AIC-84
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（変わるのは docs/notes/ に新しく作る1つの文書・docs/notes/chat-side-operations.md・docs/notes/chat-routines.md・docs/instruction-template.md・docs/decisions/operations.md・docs/logs だけ）
貼る時機: いつでも（CHAT-1207-AIC-79 は判断待ちで、変更は docs だけ。CHAT-1207-AIC-83 は別の作業ブランチ work/1207-aic-up で、docs/notes・docs/decisions を変えることがあるので、衝突は下の止まる条件のとおり）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-aic の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1207-aic を続けて使う（CHAT-1207-AIC-79 と同じ）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ origin/cloudflare から作り直してよい（AIC-79 の変更は docs だけで cloudflare に入っている）。手順は docs/notes/cloud-sessions.md「作業ブランチの用意」
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1207-AIC-79 が判断待ちで止まった4点（P1 の置き場所・instruction-template.md の容量・P2 と今の規則の関係・振り返りの節）に平野さんが答えたので、そのとおりに入れて AIC-79 の残り（手順2・3）を終える。コードは変えない。

### 決定（2026-12-07、平野さん。チャットで一問ずつ）
- P1 は instruction-template.md の「数を報告させるときは、名前の一覧も書かせる」の行（20〜21行目あたり）に、例外として足す（AIC-79 の案A。規則と例外を1か所に）
- instruction-template.md の容量は、「スプレッドシートを読み書きする実行を起動させる指示は…」の行（22行目、574 bytes）を移して空ける（案A）
- そのうえで、スプレッドシートに触れる指示の書き方の規則を、docs/notes/ の1つの新しい文書にまとめる（範囲はスプレッドシートだけ。Google カレンダーの規則〈chat-routines.md「期日とカレンダー」〉は今の場所に残す）。まとめるのは次の7行:
  - instruction-template.md の上の22行目
  - chat-side-operations.md の「スプレッドシートを読む指示には行数の止まる条件を入れる」（138行目あたり）
  - chat-routines.md の 105〜108行目あたり（マスタのタブの手作業を頼むとき・シートを用意した／直したと言われたとき・シートへ貼ってもらう手順・シートの行とカレンダーの予定を一意に指す）と、133行目あたり（データが変わった後にページを生成する指示の手順1）
- P2 は、instruction-template.md の「貼る時機」の今の規則（12行目）を書き換える。31行目の雛形の例と35行目の注記もそろえる（案A。新しい規則の趣旨:「前の指示を待つときは『完了または判断待ちの後』と書く。ただし、同じ作業ブランチを使い、前の指示がマージを含むときは『前の指示のマージの後』と書く〈未マージのコードが載ったブランチで止まるため〉」）
- operations.md の振り返り・申送りの節は、この指示の中で、規則を入れた後の実際の文面を引いて書く（案A）

### 前提（チャット側。平野さんの決定ではない）
- 新しい文書の名前の案は `docs/notes/sheet-instructions.md`、題の案は「スプレッドシートに触れる指示を書くとき」。冒頭に「チャット側がスプレッドシートを読み書きする指示・平野さんにシートの手作業を頼む場面で読む」の1行を置く。シートの仕組みそのもの（`docs/notes/sheets-reader.md`・`docs/notes/static-generation.md` など）は今の場所のまま、新しい文書からリンクする。名前と題は、docs/notes/ の今の命名に合わせて変えてよい
- 移した7行の元の場所には、新しい文書を指す1行も残さない。代わりに chat-side-operations.md の「場面ごとに読む文書」の表に「スプレッドシートを読み書きする指示・シートの手作業を頼む | `docs/notes/<新しい文書>`」の行を足す（chat-routines.md の「指示の種類ごとの確かめ」の節に、ほかの文書を指す形の行があれば、そこにも1行足してよい）
- 7行は文面を変えずに移す（並びは場面ごとに整えてよい）
- P1 の文面の案（AIC-79 の前提のまま）: 「ただし、在籍・記録の有無・誕生日・出身地など氏名と結びつく属性の一覧は書かせず数だけにする。答えの全文を書かせるときも、その値は伏せさせる（ログは公開の mj-logs に写る。CLAUDE.md「作業ログ」）」の趣旨。規則と理由の一句だけにし、事例（AIC-70・75・77）は書かない
- 約束と前回の約束の結果は、AIC-79 の「前提」の箇条をそのまま使う（約束の記号は、そのときに operations.md で未使用のものを振る）
- chat-side-operations.md と instruction-template.md は上限のある文書（CLAUDE.md「CLAUDE.md / handover.md の更新ルール」、値の正は check-assets.yml）。この指示では両方とも減る見込み

## 手順
1. CHAT-1207-AIC-79 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1207-AIC-84` を足す。決定の7行と、instruction-template.md の12・20〜21・31・35行目あたりの今の文面を読み、行番号のずれ・同じ趣旨の記述の有無を確かめる（決定のどれかが実物と食い違えば止まる）。chat-side-operations.md・instruction-template.md の容量（上限・警告域との差）を測る
2. 新しい文書を作って7行を移し、「場面ごとに読む文書」の表に行を足す。P1・P2 を決定のとおりに入れる。追記の後の容量を測り、前後の値を `## 経過` に書く（警告域に入るなら止まる）
3. operations.md の末尾に、AIC の振り返り・申送りの節（知見の表・入れた規則〈手順2 で入った実際の文面を引く〉・新しい文書へまとめたこと・約束・前回の約束の結果）を足す。AIC-79 のログの状態は、CLAUDE.md「作業ログ」の決まりどおり「完了」に直す

## 止まる条件
- 決定のどれかが実物と食い違う（行が無い・同じ趣旨の記述が別の場所にもあり、どちらが正か判断が要る）
- chat-side-operations.md・instruction-template.md の追記の後に警告域に入る
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる。CHAT-1207-AIC-83 の work/1207-aic-up を含む）が、移す7行・P1・P2 の行・operations.md の末尾を変えている。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
- cloudflare への push が権限判定で3回とも実行されない（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（新しい文書の名前、移した7行の元の場所、直した後の P1・P2 の文面、約束に振った記号を `## 経過` に書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-AIC-84.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は、指示文の最後の行と一致した。
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無い。貼る時機は「いつでも」。
- 同じ Chat-Ref のコミットとログは無かった。セッションの最初の指示ではないので、`XXX` の重複は見ていない。
- 対象の issue は無い（指示文が着手・コメント・クローズの対象にする issue は無い）。
- ガイド文に規則を足す指示だが、「知見 → 選んだ層 → 理由」の表は、続きの元の CHAT-1207-AIC-79 の「前提」にある。この指示は「AIC-79 の前提のまま」と指しているので、止まらずに進めた。
- 作業ブランチ: work/1207-aic はリモートにあり、マージ済み（origin/cloudflare の祖先）。ローカルの work/1207-aic を origin/cloudflare（ab11553c6c）へ早送りして使った。
- 未マージの work/ ブランチ（1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1205-top・1207-flt-css）は、どれも instruction-template.md・chat-side-operations.md・chat-routines.md・operations.md を変えていない。work/1207-aic-up（AIC-83）はマージ済みで、未マージの一覧に無い。

### 1. 読んだもの・前提の突き合わせ

- CHAT-1207-AIC-79 のログの状態を「判断待ち / 続き: CHAT-1207-AIC-84」にした。
- 決定の7行と、instruction-template.md の該当の行は、すべて実物にあった。行番号のずれは次のとおり:
  - instruction-template.md: 12行目（貼る時機の規則）、21行目（数を報告させるときは名前の一覧も。決定の「20〜21行目あたり」の21行目）、22行目（スプレッドシートを読み書きする実行、574 bytes）、31行目（雛形の貼る時機の例）、35行目（注記）
  - chat-side-operations.md: 138行目（スプレッドシートを読む指示には行数の止まる条件を入れる）
  - chat-routines.md: 105〜108行目と133行目（決定のとおり。133行目は「計測・試運転・本番へ書き込むワークフローの試し・データ更新後の生成を含む指示」の下の項目）
- 同じ趣旨の記述: チャット側の文書（CLAUDE.md・handover.md・docs/notes/・instruction-template.md）には、ほかに無い。429 の対策・行数で止まる仕組みそのものは sheets-reader.md・static-generation.md・github-actions.md にあり、どれも Code 側の仕組みの説明。新しい文書からリンクする。
- chat-side-operations.md の「場面ごとに読む文書」の表の行（66行目、chat-routines.md「指示の種類ごとの確かめ」を指す行）は、場面に「シートを用意した・移した・消したと言われた・シートの行や予定を指す」を含む。この2つの場面の規則（chat-routines.md 106・108行目）は新しい文書へ移るので、この語は新しい行へ移す（前提の「表に行を足す」の範囲の整え。決定と食い違わない）。
- 容量（`wc -c`。check-assets.yml「ガイド文書のサイズを確認」の値）:
  - docs/instruction-template.md: 12,172 bytes（警告域 12,288・上限 14,336）
  - docs/notes/chat-side-operations.md: 22,321 bytes（警告域 25,600・上限 27,648。純増の警告の FLOOR 23,552）
  - docs/notes/chat-routines.md: 36,492 bytes（上限なし）

### 2. 新しい文書・P1・P2（06035560a8）

- 新しい文書: `docs/notes/sheet-instructions.md`、題は「スプレッドシートに触れる指示を書くとき（チャット側）」。冒頭に「チャット側がスプレッドシートを読み書きする指示・平野さんにシートの手作業を頼む場面で読む」の1行と、仕組みの文書（sheets-reader.md・static-generation.md「シートの読み方（Sheets API、#557）」「生成を止める条件の設計（#222 の実例）」・github-actions.md「regenerate-page.yml」）・カレンダーの規則（chat-routines.md「期日とカレンダー」）へのリンクを置いた。名前と題は前提の案のまま（docs/notes/ の命名〈`<主題>-<種類>.md`〉に合う）。
- 移した7行（文面は変えていない。chat-routines.md 133行目の字下げだけ外した）と、移した先の節:
  - 「シートを読む・読み書きする実行を指示するとき」:
    - chat-side-operations.md 138行目（スプレッドシートを読む指示には行数の止まる条件を入れる）
    - instruction-template.md 22行目（スプレッドシートを読み書きする実行を起動させる指示、#662）
    - chat-routines.md 133行目（データが変わった後にページを生成する指示の手順1）
  - 「平野さんにシートの手作業を頼むとき」: chat-routines.md 105行目（マスタのタブ）・107行目（シートへ貼ってもらう手順）・108行目（シートの行・カレンダーの予定を一意に指す）
  - 「平野さんがシートを用意した・直した・移した・消したと言ったとき」: chat-routines.md 106行目
- 元の場所には参照を残していない。
- chat-side-operations.md「場面ごとに読む文書」の表:
  - 行を足した: 「スプレッドシートを読み書きする指示・シートの手作業を頼む・シートを用意した・移した・消したと言われた・シートの行や予定を指す | `docs/notes/sheet-instructions.md`」
  - 「シートを用意した・移した・消したと言われた・シートの行や予定を指す」の場面は、chat-routines.md を指す行から外した（規則が移ったため）。
- chat-routines.md「指示の種類ごとの確かめ」: ほかの文書を指す形の行（ガイド文に触れる指示 → chat-side-operations.md の表を読む）があったので、その次に1行足した。「スプレッドシートを読み書きする指示・平野さんにシートの手作業を頼むとき・シートを用意した・直した・移した・消したと言われたとき: 書く前に `docs/notes/sheet-instructions.md` を読む」
- P1（instruction-template.md 21行目の末尾）: 「。ただし、在籍・記録の有無・誕生日・出身地など氏名と結びつく属性の一覧は書かせず数だけにする。答えの全文を書かせるときも、その値は伏せさせる（ログは公開の mj-logs に写る。CLAUDE.md「作業ログ」）」
- P2:
  - 12行目: 「判断待ちで終わる指示の後は「完了または判断待ち」と書く。」を、次に置き換えた。「「完了または判断待ちの後」と書く。ただし、前の指示と同じ作業ブランチを使い、前の指示がマージを含むときは「前の指示のマージの後」と書く（未マージのコードが載ったブランチで止まる）。」
  - 雛形の例（30行目、もとは31行目）: 「（例: CHAT-MMDD-XXX-nn の完了または判断待ちの後、同じ作業ブランチでマージを含む指示なら CHAT-MMDD-XXX-nn のマージの後、毎朝の取り込み〈update-live-channel〉の run の成功の後）」。「マージの後」の例を先頭から2番目へ動かし、条件を添えた。
  - 注記（34行目、もとは35行目）: 「前の指示を待つ「完了または判断待ち」〈同じ作業ブランチでマージを含む前の指示なら「マージの後」〉のほかはログの状態で書かない。」
- 容量（前 → 後、bytes）:
  - instruction-template.md: 12,172 → 12,214（+42。警告域 12,288 まで 74）。22行目を移して 574 減ったが、P1 が 290 前後、P2 の3か所が 330 前後増えた。前提の「減る見込み」とは違うが、警告域には入っていない（止まる条件に当たらない）。
  - chat-side-operations.md: 22,321 → 22,113（-208）。
  - chat-routines.md: 36,492 → 34,635（上限なし）。
  - sheet-instructions.md: 新規 4,023。
- 範囲の外の古い記述（直していない。「マージ:」の行の範囲の外）: docs/notes/glossary.md 55行目が、「シート・SNS ブックなどデータが変わった後」の行を「docs/instruction-template.md の」と書いている。この行は前から chat-routines.md にあり（2026-11-13 に移した）、今回 sheet-instructions.md へ移った。handover-archive-2026.md の見出し「docs/instruction-template.md の「スプレッドシートを読み書きする実行」の行の事例」は、過去の記録として残す。

### 3. 振り返り・申送りの節と AIC-79 の状態

- docs/decisions/operations.md の末尾に「## 2026-12-07（CHAT-1207-AIC-84）」を足した。中身は、決定・知見の表（AIC-79 の前提）・入れた規則（上の実際の文面）・新しい文書へまとめたこと・約束・前回の約束の結果。
- 約束に振った記号: (az)・(ba)・(bb)・(bc)。operations.md で使われている記号は (a)〜(z) と (aa)〜(ay)。
- 約束 (bb) の例は、AIC-79 の前提の文面（選手の名前と、タイトルの回数の誤った断定）から名前を外して書いた。氏名と結びつく記録で、入れたばかりの P1 と CLAUDE.md「作業ログ」に当たるため。指示文の「AIC-79 の前提の箇条をそのまま使う」より、規則の側を優先した（CLAUDE.md「Chat-Ref」）。
- CHAT-1207-AIC-79 のログ:
  - 状態を「完了 / 続き: CHAT-1207-AIC-84」にした。
  - 「判断が必要なこと」を「なし（回答: …。2026-12-07、平野さん。CHAT-1207-AIC-84）」にした。
  - 直す前と後に `scripts/cleanup_logs.py --dry-run --json` を取った。自動の削除の対象は増えていない。
- 差分のレビュー（サブエージェント）はしていない。ドキュメントだけの変更で、CLAUDE.md「判断・作業の原則」の対象（コード・生成物・ワークフロー・配信設定）に当たらないため。

### マージの後: テストの失敗と直し

- 作業ブランチへの push（06035560a8）の check-assets「公開対象の検査」が失敗した。マージ（074bfdbfb3）の後に気づいた。
  - 落ちたのは `test_handover_notes_table.NotesTableTest.test_every_note_is_listed`（`AssertionError: Lists differ: ['sheet-instructions.md'] != []`）。
  - handover.md 6章「関連文書」の表の規則（「`ls docs/notes/` にあって載っていないものは、開く場面を1行で足す」）をテストが確かめている。新しい文書をその表に足していなかった。
  - マージの前にテスト全体（`python3 -m unittest discover -s scripts/tests`）を流していなかった。ドキュメントだけの変更と見て省いたのが原因。
  - 同じログの `##[error]鍵の形（AKIA）を含むため mj-logs へ写さない: docs/notes/leak.md` は、テストの中の作り物の出力で、失敗には関係しない。
- 直し: handover.md の表に「`docs/notes/sheet-instructions.md` | チャット側がスプレッドシートを読み書きする指示・平野さんにシートの手作業を頼む場面」の1行を足した（763c91e440）。
  - handover.md は「マージ:」の行の範囲の外。ただし表の規則が、新しい文書に1行を足すことを求めている。CLAUDE.md「Chat-Ref」に従い、個別の指定（範囲）より規則の側を優先した。
  - handover.md: 23,913 → 24,078 bytes（警告域 25,600）。テスト全体: OK。
- cloudflare への入れ直し:
  - 別のセッション（FLT）のマージで cloudflare が2回進んだ。2回とも merge で取り込み、テスト全体 OK を確かめてから push した。
  - cloudflare 79ce2e17e0（`cd26e34ee1..79ce2e17e0`。この時点の差は handover.md の1行だけ）。

## 報告

- 状態: 判断待ち（指示の作業はすべて終えた。残るのは、範囲の外の古い記述1件をどうするかだけ） / 続き: CHAT-1207-AIC-85
- ブランチ: work/1207-aic
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1207-AIC-84.md
- 比較URL: https://github.com/retroeater/mj/compare/ab11553c6c...work/1207-aic
- 確認用URL: なし（ドキュメントとログだけ）
- マージ: 済み（ドキュメントのみ）。cloudflare 074bfdbfb3（`ab11553c6c..074bfdbfb3`、push は1回で通った）。残る判断は glossary.md の範囲の外の1行だけで、入れた規則とは関係しないので、「マージ:」の行のとおり入れた。最終ログは docs/logs だけの追いの push で入れた。テストの失敗（handover.md の表に新しい文書が無い）を直す1行を、cloudflare 79ce2e17e0 で追って入れた（「## 経過」の「マージの後: テストの失敗と直し」）
- issue: なし（対象の issue は無い）
- 判断が必要なこと:
  - docs/notes/glossary.md 55行目の「docs/instruction-template.md の「シート・SNS ブックなどデータが変わった後」」は古い（2026-11-13 から chat-routines.md にあり、今は docs/notes/sheet-instructions.md）。「マージ:」の行の範囲の外なので直していない。直す指示を出すかどうか
  - （参考）instruction-template.md は 12,214 bytes で、警告域（12,288）まで 74 bytes。前提の「減る見込み」と違い、42 bytes 増えた
- 未確認の項目: なし
- エラー: check-assets のテスト1件の失敗（handover.md の表に新しい文書が無い）。直して cloudflare に入れた。手順の外れは2件ある。1件目: マージの前にテスト全体を流さなかった（ドキュメントだけと見て省いた）。2件目: AIC-79 のログ・この指示のログ・operations.md の追記と、ガイド文の行の移動・置き換えは、Write・Edit ではなく、シェルから python の引用符つき heredoc で書いた（CLAUDE.md「コミットのルール」の「文章をシェル経由で書かない」）。展開は起きない形で、移した7行は文字列のまま移した。差分を読み、`## 指示` 欄が変わっていないことを確かめた

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c1128f4b）: https://github.com/retroeater/mj-logs/tree/main/guide/c1128f4b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1128f4b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

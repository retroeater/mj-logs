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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 47555f3a）: https://github.com/retroeater/mj-logs/tree/main/guide/47555f3a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

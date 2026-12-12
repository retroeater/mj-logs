# CHAT-1213-TSF-10

- 着手日時: 2026-12-13
- 対象issue: #734
- ブランチ: work/1213-tsf-okuri
- 着手時HEAD: ae39fb399a

## 指示

【Claude作成】Claude Code 向け指示：TSF（title/ の検索の直し）の振り返りの申送り ― 雛形の入力の部品の行に一句を足し、振り返りを記録する
Chat-Ref: CHAT-1213-TSF-10
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1213-tsf-okuri を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-tsf-okuri を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-tsf-okuri の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
TSF のチャット（2026-12-11〜13、CHAT-1211-TSF-01〜CHAT-1213-TSF-09。title/ の入口の検索に絞り込み・読み・上限を入れた）の振り返りと Fable 5.2 のレビューの申送り。規則を1つ足し、記録を残す。

### 決定（2026-12-13、平野さん）
- docs/instruction-template.md の入力の部品の行に、「検索の照合の当て方（前方一致か途中一致か、ひらがな・ローマ字に寄せるか）は、指示を作る前に平野さんに伺って決める」の一句を足す（案A、01:19）
- この申送りを、下の止まる条件を満たせば cloudflare へマージしてよい（案A、01:19）
- 指示文の skill（shijibun-kata）の「読む」手順に「mj を読み取りでつなぎ、関数・未マージの work/・issue を実物で見てから書く・勧める」を足した（案A、01:18。平野さんが skill を更新済み。リポジトリの変更は無い。記録だけ）

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
| --- | --- | --- |
| TSF-04 で照合の当て方を決めずに作らせ、途中一致の混ざり（「ishikawa」で 西川淳 が出る）が出て TSF-06 が1本増えた | ガイド文（雛形の入力の部品の行に一句） | 平野さんの好みで決まる仕様で、テスト・hook では決められない。検索を直す系列がほかにも続く |
| 作り方・案を勧める前に実物（live.js の関数、#751 の行、未マージの work/）を見ず、TSF-08 が止まり、カードの3案も出し直しになった。「推奨の根拠にした事実は、問いの前に確かめる」の約束は PRP-51・TRP-10 に続き守れなかった | skill の読む手順（リポジトリの外。済み） | 約束のままでは守られなかったので、毎回通る手順にした |
| TSF-03 で決定を docs/decisions に入れる前にマージした | 足さない | CLAUDE.md「作業ログ」節に「マージする指示ではマージより前のコミットに入れる」が既にある（受け手側の落とし） |
| ガイドの版が変わったとき、雛形の読み直しを確かめないことがあった（差分のコマンドの失敗を見過ごした） | 足さない（次の振り返りで確かめる約束） | chat-side-operations.md に規則が既にある |

- 記録に書く「うまくいかなかったこと」（チャット側の振り返りと Fable 5.2 のレビュー。平野さんが1件ずつ承認したものではない）: 上の表の4件と、(v) 指示を書く前の REST での未マージの work/ との重なりの確かめを9本とも行わず Code 任せにした (vi) 振り返りの1回目の報告は前回の約束を照らさず、提案1（決定を書く順番を雛形に足す）は既存の規則と重なっていた（レビューで取り下げ）
- 前回の約束（docs/decisions/operations.md「2026-12-04（CHAT-1204-TRP-10）」の節）: (a) 生成物の JSON の形を変えた指示で、読む側を洗ったか → 守れなかった（TSF-04 は title/search.json の形を変えたが指示に入れず、Code が自分から洗った。CHAT-1212-TSF-04 のログの `## 経過` にある）。(b) 実機の結果が食い違ったときの開き直し → 食い違いが起きず該当なし
- 次に title/・検索の部品を扱うチャットの振り返りで確かめる約束（案）: TRP-10 の (a)(b) を引き継ぐ／(c) ガイドの版が前に読んだ版と違うとき、指示を書く前に雛形を読み直したか／(d) 指示を書く前・案を勧める前に、mj を読み取りでつないで実物を見たか
- チャット側が REST で確かめた（2026-12-13 01:20 ごろ）: 未マージの work/ ブランチに docs/instruction-template.md・docs/decisions/operations.md を変えているものは無かった。#734・#752・#628 は open、#751 は closed

## 手順
1. 同じ論点（入力の部品の指示で照合の当て方を先に決める）の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。docs/instruction-template.md の入力の部品の行と、CLAUDE.md・docs/handover.md・docs/notes/・docs/logs/_template.md に同じ趣旨の記述がないかを読む。同じ趣旨があるだけなら既存の記述を置き換え・拡張してよく、矛盾していれば止まる。追記先の残り容量を測り、ログに書く。
2. docs/instruction-template.md の入力の部品の行に一句を足す（規則と理由の一句だけ。事例は docs/notes/handover-archive-2026.md へ）。docs/decisions/operations.md に今日の節を作り、上の決定・表・うまくいかなかったこと・前回の約束・次の約束を書く（書き方は docs/decisions/README.md と直近の振り返りの節にそろえる）。
3. check-assets の純増の検知が警告しないことを確かめ、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。#734 に、TSF の振り返りの申送りを入れたことをコメントする（本文・状態・ラベルは変えない）。

## 止まる条件
- 同じ論点の open issue がある、または追記先と矛盾していて、どちらが正か判断が要る
- 差分が CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/decisions/・docs/logs/ の外に出る（範囲の外〈スクリプト・hook・ワークフロー〉の食い違いは直さずに報告か issue に書き、範囲の内の直しはマージしてよい）
- check-assets の純増の検知が警告した（足した分と同じ量を移せないとき）
- 未マージの work/ ブランチが、docs/instruction-template.md の同じ行・docs/decisions/operations.md の同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TSF-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref のコミット・ログ・ブランチなし。TSF は既存の系列。実装を含まない（ガイド文と記録だけ）ので0章ゲートは当たらない
- 雛形の行（Chat-Ref・マージ・作業ブランチ・作業ブランチの片付け・貼る時機・共通手順）はそろっている
- 指示文の issue: #734 は open
- 作業ブランチ: `git fetch --prune origin` の後、ローカル・リモートとも work/1213-tsf-okuri が無いので `git checkout -b work/1213-tsf-okuri origin/cloudflare`（ae39fb399a）
- ガイド文に規則を足す指示で、「知見 → 選んだ層 → 理由」の表は指示文にある

### 手順1
- issue の検索（REST の search/issues、`is:issue`、open・closed とも）: 「照合 前方一致」「照合の当て方」「前方一致 途中一致」「入力の部品」「前方一致」。同じ論点（入力の部品の指示で照合の当て方を先に決める）の issue は無かった。当たったのは #752（候補の部品をまとめる）・#734・#628・#755（closed、live/ の全文検索のひらがな・ローマ字）など、論点の違うもの
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の各 work/）で docs/instruction-template.md・docs/decisions/operations.md を変えているものは無かった（三点の diff で0件）
- 追記先の今の記述: docs/instruction-template.md の16行目「入力の部品（検索欄・候補・絞り込み）を作る・変える指示の確かめ方には、ひらがな・変換中・指（touch）・絞り込みとの組み合わせ・遅い端末（CPU を落とした計測）を入れる。iPhone の実機の確かめは Code ではできないので、平野さんに見てもらうページと操作を報告に書かせる」。確かめ方の行で、照合の当て方を決める記述は無い
- CLAUDE.md・docs/handover.md・docs/notes/・docs/logs/_template.md を「照合」「前方一致」「途中一致」「入力の部品」「好み」で grep: 同じ趣旨・矛盾する記述は無し。近いものは docs/notes/pro-pages.md の pro/ の照合の規則の説明（実装の記述で、指示の書き方ではない）
- 残り容量（check-assets.yml の値、作業ブランチの上）: docs/instruction-template.md は 11,837 bytes（警告域 12,288・上限 14,336。警告域まで 451 bytes）。純増の検知は docs/notes/chat-side-operations.md だけが対象で、この指示では変えない（23,458 bytes）

### 手順2
- docs/instruction-template.md の16行目の末尾に一句を足した: 「検索の照合の当て方（前方一致か途中一致か、ひらがな・ローマ字に寄せるか）は平野さんの好みで決まるので、指示を作る前に伺って決める」（11,837 → 12,032 bytes、+195。警告域の内）
- 事例は docs/notes/handover-archive-2026.md の末尾に「照合の当て方を決めずに検索を作らせた例（TSF、2026-12-11〜13）」の節を足した
- 成果物のコミット 0aa6e02146
- docs/decisions/operations.md に「2026-12-13（CHAT-1213-TSF-10）」の節（決定・表・うまくいかなかったこと・前回の約束・次の約束）。書き方は直近の振り返りの節（CHAT-1212-LVP-120・CHAT-1213-PRP-177・CHAT-1204-TRP-10）にそろえた

### 手順3
- `python3 -m unittest discover -s scripts/tests`: 3245件 OK（skipped 1）
- check-assets.yml を作業ブランチで手動実行（run 48997269372、0aa6e02146）: success。docs/instruction-template.md は 12,032 bytes（警告域 12,288）で警告なし。chat-side-operations.md の純増は「比較元 ae39fb399 から変わっていない」で警告なし。注釈の failure「鍵の形（AKIA）を含むため mj-logs へ写さない: docs/notes/leak.md」は scripts/tests/test_sync_all_logs.py の検査用のデータが出すもので、実在のファイルではない（docs/notes/leak.md は無い）
- 差分は docs/instruction-template.md・docs/notes/handover-archive-2026.md・docs/decisions/operations.md・docs/logs/ だけ（止まる条件の範囲の内）
- コードを変えていないので、サブエージェントのレビューは当たらない（CLAUDE.md「判断・作業の原則」）
- push 直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真（cloudflare は ae39fb399a のまま）、差分が上の4ファイルだけなのを確かめて `git push origin work/1213-tsf-okuri:cloudflare`（ae39fb399a..84e5f0ded3）。このログの最後の更新は docs/logs のみの追いの push
- #734 にコメント（https://github.com/retroeater/mj/issues/734#issuecomment-7655525875）。本文・状態・ラベルは変えていない

## 報告

- 状態: 完了
- ブランチ: work/1213-tsf-okuri
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1213-TSF-10.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-tsf-okuri
- 確認用URL: なし
- マージ: 済（ae39fb399a..84e5f0ded3、ログは追いの push）
- issue: #734（申送りを入れたことのコメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1b20b0a3）: https://github.com/retroeater/mj-logs/tree/main/guide/1b20b0a3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b20b0a3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b20b0a3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b20b0a3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b20b0a3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b20b0a3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1b20b0a3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md

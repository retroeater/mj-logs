# CHAT-1204-TRP-06

- 着手日時: 2026-12-04
- 対象issue: #706
- ブランチ: work/1203-trp
- 着手時HEAD: 45fff36b6

## 指示

【Claude作成】Claude Code 向け指示：saikyo/vs/ の欄の動きの提案4件（TRP-05 のレビュー）を直し、プレビューで止まる（#706 の続き）
Chat-Ref: CHAT-1204-TRP-06
マージ: 判断待ちで止まる
貼る時機: CHAT-1203-TRP-05 の判断待ちの後（済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1203-trp を続けて使う（TRP-04・05 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成物と docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1203-TRP-05 のログ（`## 経過` のレビューの表）にある 0b63ac33c のレビューの提案1〜4を、マージの前にこのブランチで直す。プレビューで止まる。

### 決定（2026-12-04、平野さん）
- TRP-05 のレビューの提案1〜4をすべて、マージの前にこのブランチで直す（2・3 は TRP-04 より前からある不具合だが、別 issue にせず今回まとめて直す）
- iPhone の Safari で title/ のプレビュー（TRP-05 の版）を開き直したところ、✕ は欄の中に出た（前回出なかったのは古い版を表示していたため）。WebKit 向けの守りの規則は足さない
- マージはプレビューを見てから決める（TRP-04 の決定のまま）

### 前提（チャット側。平野さんの決定ではない）
- 提案の中身は TRP-05 のログの表のとおり（チャット側の要約: 1 = iPhone で ✕ を押してずらして離した後、欄の外へ出てから欄をタップすると、タップの途中でカードが元の選手に戻ることがある。2 = 候補の pointerdown で立てる `choosing` を下ろす処理が無く、候補の一覧の上からスクロールする・「該当する選手はいません」をタップすると、以後は欄を出てもカードが戻らない。3 = `clearing` が左右を区別せず、左の「変更」の後に右の ✕ を押すと左のカードが空の欄のまま残る。4 = `簡略化:` のコメントの壊れたときの確かめ方に「✕ の上で押し始めてずらして離す → 外を押す」が無い）。直し方はログの提案を元に Code が決める
- 仕様「候補を選ばずに欄を出たら、元の選手のカードに戻す」は変えない
- 実機（iPhone）で起きるか分からない動き（提案1）は、Chromium のタッチのエミュレーションで再現できる形で確かめ、できない所はログに書く

## 手順
1. TRP-05 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1204-TRP-06` を足す。提案1〜4の該当の関数と行番号を確かめて `## 経過` に書く。`git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変えるファイルの同じ行・関数・節を変えていないか確かめる
2. 提案1〜4を直す。提案2・3の場面と、TRP-04・05 で確かめた場面（✕ で空になる・「変更」の後の ✕・選ばずに欄を出たら戻る）を、左右の欄それぞれで確かめ、表にして `## 経過` に書く。node の検査を回せる形なら足す。テストを回し、docs/notes/self-review.md のとおりレビューする。push してプレビューを用意する
3. docs: saikyo/vs/ の欄の動きを説明する docs/notes/ の該当の節（実物で探す）を、直した動きに合わせる（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる）。docs/decisions/ の該当の分野に上の決定を足す。#706 に着手中のコメント（本文・状態・ラベルは変えない）

## 止まる条件
- 直すのに仕様「候補を選ばずに欄を出たら、元の選手のカードに戻す」を変える必要がある
- 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分（TRP-05 からの増分）が、saikyo/vs/ の JS・CSS・HTML（生成スクリプトとテンプレート）、テスト、生成物の saikyo/vs/（読み込みの版の値だけが変わるほかのページは許す）、上の docs、ログの範囲を超える。`scripts/generate_ask_data.py` は変えない
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない）
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-TRP-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1204-TRP-06` のコミットはどのブランチにも無い。`TRP` は TRP-01〜05 と同じ系列。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- 作業ブランチ: ローカル・リモートとも `work/1203-trp` が 45fff36b6 で一致（未マージ）。origin/cloudflare は祖先でなく、1コミット進んでいる（取り込む）
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- 手順1: TRP-05 のログの状態に ` / 続き: CHAT-1204-TRP-06` を足した（このログ先行の push に同梱）

## 報告

- 状態: 対応中
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1204-TRP-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: なし
- マージ: 未
- issue: #706
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fcf4bcb4）: https://github.com/retroeater/mj-logs/tree/main/guide/fcf4bcb4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9a6ee9ac.md

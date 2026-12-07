# CHAT-1207-AIC-74

- 着手日時: 2026-12-07
- 対象issue: #654
- ブランチ: work/1207-aic
- 着手時HEAD: ca9e1c24d7

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の週次の確認（12/07）で決めた直し3つ（最強戦の順位の無い行の文・内部の言葉「検索結果」・横断で名前を1回だけ決める）を入れる
Chat-Ref: CHAT-1207-AIC-74
マージ: 承認済み（チャットで。条件つき。下の「マージの条件」をすべて満たしたときだけ。2026-12-07 に平野さんがこの条件でのマージを単独の問いで認めた）。本番で外れたら、マージのコミットを revert して cloudflare へ入れ、止まる（下の手順5）
貼る時機: いつでも（CHAT-1207-AIC-73 は判断待ちで終わり、マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1207-aic を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1207-AIC-73 の「判断が必要なこと」に平野さんが答えた。そのうち N1-1・N2・(b) を `workers/ask/` に入れる。N3（タイトルの回数）は別の指示で行う（この指示では変えない）。答えの形の正は AIC-73 のログの `## 経過`「直し方の案（手順7）」の各案。

### 決定（2026-12-07、平野さん）
- N1-1（最強戦の順位の無い行）: 案A。順位の無い行は「で」に結果を続ける（「直近の2011年度は敗者復活戦のベスト8 A卓で敗退です。」）。データに順位を入れる #630 とは両立する
- N1-2（「飯田」で鳳凰戦の欄が無い）: 案A。直さない（飯田正人さんは鳳凰位を取っていない。今のデータは正しい）
- N2（内部の言葉「検索結果」）: 案A。`INTERNAL_PHRASES` に「検索結果」を足す
- (b)（名字だけの問いで大会ごとに別の人・候補が混ざる）: 案A。横断では、大会より前に5大会の名前を合わせて1回だけ決める（`resolveName()` と同じ規則〈完全一致 → 別名 → 部分一致が1人〉）。どの大会にも記録の無い名前（名前の索引にだけある人。例: 「飯田」の飯田爽太郎）は候補に入れない
- N3（タイトル0回）: 案B を改め、タイトル戦のデータ（`title/search.json`）で答える。優勝の無い人は「〈名前〉さんの獲得タイトルはありません。」と言い切り、範囲の括弧書きは付けない。**別の指示で行う**
- 週次の確認の (6)（作り直しのビルド）を 2026-12-14 の節から外したのはそのままでよい（チャット側の判断。#711 は WKP 系列が扱う）
- この指示のマージは「マージの条件」をすべて満たしたときに Code が行ってよい（単独の問いで承認）

### 前提（チャット側。平野さんの決定ではない）
- 直す箇所（AIC-73 のログで Code が読んだ。要確認）: N1-1 は ask.mjs の `placeText()`、N2 は ask.mjs の `INTERNAL_PHRASES`、(b) は横断の流れ（`crossContests()` で大会を選び、大会ごとに `settle()` → `runQuery()` → `resolveName()`）。(b) は、横断の入口で5大会のデータの名前を合わせて1回だけ `resolveName()` と同じ規則で決め、1人に決まればその名前で各大会を引き、2人以上なら1つの候補の答えにまとめる形を想定（実物に合わせて変えてよい）
- 再現のスクリプトは AIC-73 で `docs/logs/CHAT-1207-AIC-73/repro.mjs`（使い捨て）として入っている
- 本番の AI 検索の枠は IP ごとに1日10問・全体で1日200問。PRP も同じ枠を使う。本番で確かめる前に `GET /api/ask/status` で残りを見る
- 告知動画（PRP）の初版の指示にはまだ着手していない（PRP の伝言、2026-12-07）。着手後は AI 検索を変えるマージに平野さんの明示の承認が要る（docs/notes/page-announcement.md「進め方」）

## 手順
1. AIC-73 のログの `## 経過` の該当箇所とコードを読み、前提と食い違えば止まる。CHAT-1207-AIC-73 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1207-AIC-74` を足し、「判断が必要なこと」を「なし（回答: N1-1 案A・N1-2 案A〈直さない〉・N2 案A・N3 はタイトル戦のデータで答える〈別の指示〉・(b) 案A〈記録の無い名前は候補に入れない〉・(6) は 12-14 の節から外したまま。2026-12-07、平野さん。CHAT-1207-AIC-74）」に直す（#631）。page-announcement.md の告知動画の着手の状態を確かめ、PRP の告知動画の初版の指示が着手済み（ログがある）なら、マージせずに「判断待ち」で止まる
2. 3つを直し、テストを足す: N1-1 は順位の無い最強戦の行の最初の文、N2 は「検索結果」を含む2回目の文が作り直し・落とす流れに入ること、(b) は「内藤」「野村」「岩崎」「朝比奈」「飯田」の5件（AIC-73 の再現と同じ1回目の返事）と、フルネームの問い（例: 「白鳥翔」「佐々木寿人」「澤田唯」）・名字だけで1人に決まる問い（例: 「黒沢」「瀬戸熊」「和久津」）の答えが今と変わらないこと。テストはデータから読む形（期待値をデータから計算して作る形は採らない。docs/notes/ask-worker.md の決まり）
3. docs/notes/ask-worker.md を直す（`placeText()`・内部の言葉の一覧・横断の名前の決め方の記述。「次の週次の確認（2026-12-14）で見ること」の「直す候補」から N1-1・N1-2・N2・(b) を外し、N3 は「別の指示で直す」と残す。持ち越しの一覧の (b) も外す）。docs/decisions/operations.md の AIC-73 の節の後に、この決定を足す
4. マージの条件をすべて満たしたら cloudflare へ入れる（push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめる）。そのコミットの `Workers Builds: mj-ask` の check-run が success になるまで待つ
5. 本番で確かめる: `GET /api/ask/status` で残りが10問以上あるのを確かめてから、「内藤」と「白鳥翔」の2問だけを本番に送る。「内藤」が候補の答え（内藤岳を含む）、「白鳥翔」が今と同じ4大会の答えになれば完了。どちらかが外れたら、マージのコミットを revert して cloudflare へ入れ、revert のコミットの `Workers Builds: mj-ask` の success を待って止まる（判断待ち）。残りが10問未満なら本番では送らず、未確認の項目に書く

## マージの条件
- `workers/ask/` のテストがすべて通る（足したテストを含む）
- 手順2の例の問いの答えが、決定の形どおりになる（ローカルの再現。2回目の Claude の文は作り物でよい）
- フルネームの問いと、名字だけで1人に決まる問いの答えが今と変わらない（変わったら、どの問いでどう変わったかを書いてマージしない）
- 決定に無い答えの形を選ぶ必要が出たら、マージせずに「判断待ち」で止まる

## 止まる条件
- 前提（直す箇所）が食い違い、どちらが正か判断が要る
- PRP の告知動画の初版の指示が着手済み（手順1）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が `workers/ask/src/` の同じ関数（`placeText()`・`INTERNAL_PHRASES`・横断の流れ・`resolveName()`）を変えている、または取り込みで衝突する。ask-worker.md・operations.md の衝突は、両方の変更が両立するとき（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA、`Workers Builds: mj-ask` の check-run の URL、本番の2問の答えを `## 経過` に書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-AIC-74.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 967ffa69）: https://github.com/retroeater/mj-logs/tree/main/guide/967ffa69

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/967ffa69/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f268ac46.md

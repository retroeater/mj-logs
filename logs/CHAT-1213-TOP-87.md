# CHAT-1213-TOP-87

- 着手日時: 2026-12-13
- 対象issue: #254・#417
- ブランチ: work/1213-top
- 着手時HEAD: fa4576149f

## 指示

【Claude作成】Claude Code 向け指示：#254 を済みとして閉じ、#417 は成績の2ページの帯を sticky に替えて方針を design.md に書く
Chat-Ref: CHAT-1213-TOP-87
マージ: 承認済み（チャットで）。下の「止まる条件」をすべて満たさなければ、プレビューを見ずに cloudflare へマージしてよい（平野さんがマージの可否を単独で聞いた問いで認めた。#372 の例外）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。CHAT-1213-TOP-86 のログと決定が cloudflare に入っている見込み（要確認）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1213-TOP-86 の判断待ちへの答えを実行する。(1) #254 は「済み」として閉じる。(2) #417 は、共通ナビの帯が fixed の2ページ（成績・成績詳細）を sticky に替え、「追随させないのが基本。暗い地の動画のページだけ sticky」の方針を docs/notes/design.md に書いて閉じる。

### 決定（2026-12-13、平野さん）
- #254 は済みとして閉じる（案B）。navbar.js は同期の script のままにする（ナビの無い画面を出さないため。小さくキャッシュも効く）。ナビを HTML に焼き込む案（変えるたびに全ページの再生成が要る）と、非同期にして場所を空ける案は採らない。読み込みの速さは #734 の速度の段で測り、効いていればそこで扱う
- #417 は案C: fixed の2ページ（`rh_results.html`・`rh_results_detail.html`）だけ sticky に替えて2通りにし、「追随させないのが基本。暗い地の動画のページだけ sticky」を docs/notes/design.md に書く。全部 relative の案A・全部 sticky の案B は採らない
- 下の「止まる条件」をすべて満たさなければ、プレビューを見ずに cloudflare へマージしてよい（マージの可否を単独で聞いた答え）

### 前提（チャット側。平野さんの決定ではない）
- 未マージの work/ との重なり（2026-12-13 16:45、チャット側が未マージの各ブランチの親が1つのコミットの変更ファイルを REST で確かめた）: `style.css` を work/1204-prp-nenpyo・work/1212-fcs-pub・work/1213-srv・work/1213-sug が、`style.min.css` を work/1212-fcs-pub・work/1213-srv・work/1213-sug が変えている。`rh_results*.html`・`navbar.js`・`assets/nav.js`・`docs/notes/design.md` を変えているものは無い。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直し、`style.css` は変える規則の行が重ならないかを見る（`style.min.css` は生成物なので、取り込みの後に作り直す。docs/notes/branch-operations.md に解き方があればそれに従う）
- 今の状態（CHAT-1213-TOP-86 の計測。要確認）: 帯の高さはどこも 48px。fixed は成績・成績詳細の2ページだけで、JS で本文を帯の高さぶん下げている。sticky は番組の一覧と各話・live/ のまとめ単位・saikyo/ の卓のページ。そのほかは relative
- 2ページは「良栄の成績」で、r/ の保留の間は今の URL・形のまま置く決定（docs/decisions/ryoei.md の 2026-12-09 の節）。この指示は帯の動きだけを変え、URL・中身は変えない
- design.md に方針を書くときの表（CLAUDE.md「Chat-Ref」の #492）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 共通ナビの帯は「追随させないのが基本。暗い地の動画のページ〈番組・live/ のまとめ単位・saikyo/ の卓〉だけ sticky。fixed は使わない」（2026-12-13 の平野さんの決定、#417） | docs/notes/design.md（共通ナビ・帯の節。無ければ近い節に1項目） | 新しいページを作るときにデザインの規定として引くもの。CLAUDE.md・handover.md に書くほど広くない |

## 手順
1. #254 に、2026-12-13 の決定（済みとして閉じる。読み込みの速さは #734 で扱う）をコメントして閉じる（REST の PATCH。「状況:」ラベルがあれば外す）
2. 成績の2ページの帯を sticky に替える（fixed を決めている CSS の規則と、本文を下げる JS・余白を片付ける。ほかのページの帯の動きは変えない）。docs/notes/design.md に上の表の方針を書く。テストを回し、全ページの再生成で中身が変わるページを確かめる
3. 止まる条件の計測（Playwright。UA に `mj-internal`。作業ブランチのプレビューか、ローカルの wrangler dev〈CLAUDE.md の起動のしかた〉で）をログに書く。差分のレビュー（docs/notes/self-review.md）の後、止まる条件をすべて満たさなければ cloudflare へマージする。docs/decisions/top.md にこの指示の「決定」節を足す。#417 に結果をコメントして閉じる（「状況: 保留」を外す）

## 止まる条件
- 前提が食い違う（fixed のページが2つでない、2ページの帯を決める規則がほかのページと共有で切り離せない、#254・#417 が Open でない、他セッションの着手中コメントがある 等）
- 2ページの帯の position が、PC（1280px）とスマホ（390px）の幅の両方で sticky にならない。または本文を下げる JS・余白が残る
- 2ページで、スクロールした後に表の見出し行・ページ内リンクで飛んだ先・Tab で移したフォーカスのどれかが帯の下に隠れる（#179 の再発）
- ほかの系統の代表ページ（relative と sticky からそれぞれ数ページ）の帯の position が変わる
- 全ページの再生成で、中身が変わるのが2ページと CSS（`style.css`・`style.min.css`）・JS のほかに及ぶ
- `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突〈生成物など〉はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-87.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態:
- ブランチ:
- ログ:
- 比較URL:
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fa457614）: https://github.com/retroeater/mj-logs/tree/main/guide/fa457614

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

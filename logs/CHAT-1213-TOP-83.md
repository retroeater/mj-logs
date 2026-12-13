# CHAT-1213-TOP-83

- 着手日時: 2026-12-13
- 対象issue: #756
- ブランチ: work/1213-top
- 着手時HEAD: 1ca5bad37d

## 指示

【Claude作成】Claude Code 向け指示：#756 の項目 3・4・7 の整理（動きを変えない）と、項目 5 を「直さない」で閉じる記録
Chat-Ref: CHAT-1213-TOP-83
マージ: 承認済み（チャットで）。下の「止まる条件」をすべて満たさなければ、プレビューを見ずに cloudflare へマージしてよい（平野さんがマージの可否を単独で聞いた問いで認めた。#372 の例外）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。work/1213-top は CHAT-1213-TOP-82 で使いマージ済み（要確認）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#756 の本体のコードの項目を片付ける。項目 3・4・7 は動きを変えない整理（サイトの見た目・動き・生成物は変わらない）。項目 5 は直さないと決めたので、#756 で閉じた旨を記録する。

### 決定（2026-12-13、平野さん）
- #756 の残り（本体のコードを直す項目）に着手する
- 項目 5（道場部ゲストの「もっと見る」の読み上げ）は今のまま「4〜6件目を表示しました」の形にし、直さない（2026-11-30〈docs/decisions/top.md の CHAT-1130-TOP-24 の節〉の「もっと見る」の読み上げの決定どおり。誕生日の面の「〈日付〉の N名を表示しました」は1日ずつ足すための形で、3日ずつ足す道場部ゲストには当てない）
- 下の「止まる条件」をすべて満たさなければ、プレビューを見ずに cloudflare へマージしてよい（マージの可否を単独で聞いた答え）

### 前提（チャット側。平野さんの決定ではない）
- 未マージの work/ との重なり（2026-12-13 11:09、チャット側が REST の compare で確かめた）: `assets/top.js`・`scripts/generate_top_page.py`・`scripts/generate_pro_pages.py`・`scripts/tests/test_top_page.py`・`scripts/tests/js/top_days_info.test.js`・`scripts/tests/test_pro_*.py` を変えている未マージのブランチは無い。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直す
- 対象（チャット側が cloudflare の db6d8fbb で読んだ。行番号は目安）:
  - 項目 3: `assets/top.js` の `nextDayKeys()`（61行目ごろ）の `count` の既定値（`count === undefined ? 1 : count`）は検査の呼び方のためだけの見込み。`setupDays()`（370〜402行目ごろ）の `before` と `shownCount` は1つにできる見込み。`more.hidden = !next || …`（384行目ごろ）の `!next` は実質使われない見込み（要確認。日数の面〈誕生日〉でもこの行を通るかを読んで確かめる）
  - 項目 4: `scripts/generate_pro_pages.py` の同じ URL の警告（875行目ごろ）の「(最初の行を使う)」を「(サイトのトップは最初の行を使う)」に直す（pro/ では人ごとにその人の行を使うため）
  - 項目 7: `scripts/generate_top_page.py` の `DAY_LABEL_KINDS`（507行目ごろ）は `day_label()` だけが使う対応表で、関数の中の条件式で足りる（CLAUDE.md「コード規約」の実装が1つだけの抽象化）。あわせて、日付だけの小見出しの種類の名前が Python は空の文字列、`assets/top.js` の `dayLabelShown()` は `'later'` と違う点も、そろえられるならそろえる（生成する HTML の属性は変えない）
- 残すと決めた検査（docs/decisions/top.md の 2026-12-13〈CHAT-1213-TOP-82〉の節）: `scripts/tests/test_top_page.py` の `test_dojo_more_adds_later_days` の `assertIn` 2行は残す。項目 3 で対象の top.js の行が変われば、2行の文字列を新しい行に合わせて書き直す（外さない。書き直した後も、その行を変えると落ちることを確かめる）
- 項目 3 の `!next` が使われていないと確かめられないときは、`!next` を外す直しだけ入れずに進める（ログに理由を書く）
- 項目 6（CSS の検査）・#756 のコメントの 2・3・項目 11 はこの指示に含めない（#756 に残す）

## 手順
1. 上の前提の対象を実物で確かめ、関数のコメントと docs/notes/top-page.md・docs/decisions/top.md の関わる節と照らす。食い違えば止まる（`!next` だけは前提のとおり外して進める）
2. 項目 3・4・7 を直す。項目 3 の検査の呼び方（`nextDayKeys(…)` の引数）と、残した `assertIn` 2行の文字列を必要に応じて直す。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す
3. 全ページの再生成で、中身の違う生成物が出ないことを確かめる（docs/notes/github-actions.md「ワークフローを手動実行するとき」の dry_run。トップの `index.html` も含む）。差分のレビュー（docs/notes/self-review.md）の後、止まる条件をすべて満たさなければ cloudflare へマージする。docs/decisions/top.md にこの指示の「決定」節を足す。#756 に、項目 3・4・7 を直したこと、項目 5 は 2026-12-13 の決定で直さないこと、残る項目（6・11・コメントの 2・3 など）をコメントする（本文・状態・ラベルは変えない。issue は閉じない）

## 止まる条件
- 前提が食い違う（対象の行・関数が見込みと違う、#756 が Open でない、他セッションの着手中コメントがある 等。`!next` は前提のとおり外して進める）
- `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
- 全ページの再生成で、中身の違う生成物が1つでも出る（トップの `index.html` を含む）
- 差分が `assets/top.js`・`scripts/generate_top_page.py`・`scripts/generate_pro_pages.py`・`scripts/tests/` の下・docs・docs/logs・docs/decisions の外に及ぶ
- 書き直した `assertIn` 2行が、対象の行を変えても落ちない
- レビューの要修正が動き・生成物を変える直しに及ぶ、または上限（self-review.md「収束」）の中で収束しない
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-83.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1ca5bad3）: https://github.com/retroeater/mj-logs/tree/main/guide/1ca5bad3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md

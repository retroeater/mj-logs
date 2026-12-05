# CHAT-1204-TOP-26

- 着手日時: 2026-12-05
- 対象issue: #101、#654（マージのコメントだけ）
- ブランチ: work/1204-top
- 着手時HEAD: 5001d2a10

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の選手のカードを、写真の索引を待たずに頭文字で先に出し、届いたら写真に替える（F-33、#101）
Chat-Ref: CHAT-1204-TOP-26
マージ: 承認済み（チャットで）。条件: (1) origin/cloudflare を取り込んだ後にテスト（`python3 -m unittest discover -s scripts/tests`）が通り、その中に「写真の索引を待たずに頭文字のカードが出る」「索引が届いたら写真に替わる」を確かめる検査がある (2) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が `assets/top_ask.js`・`scripts/tests/` の検査・docs（`docs/decisions/` を含む）・ログだけ (3) 取り込んだ後の `regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝その時点の origin/cloudflare）で、中身の違う生成物が無い (4) 画面（360px・PC 幅）で、`/pro/search.json` が止まる（応答を返さない）とき頭文字のカードが出たまま、遅れるとき頭文字から写真に替わる、普通に読めるとき写真が出る、の3つを確かめる（問いは送らず、応答の形の見本を流し込んでよい）。1つでも満たさなければマージせずに止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-top の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-top を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-top origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

共通ナビの AI 検索（`assets/top_ask.js`）は、選手のカードを写真の索引（`/pro/search.json`）を読み終えてから出す。待つ時間に上限が無く、読み込みが止まる（失敗も完了もしない）と、答えの文は出ても選手のカードが出ない（CHAT-1203-PRP-53 のレビューの所見 F-33）。頭文字のカードを先に出し、索引が届いたら写真に替える形にして、止まる・遅れる・失敗するのどれでもカードが出るようにする。

### 決定（2026-12-04、平野さん）

- F-33 は PRP・AIC では直さず TOP 系列で扱う（PRP・AIC のチャットで。AIC 系列からの伝言）
- 直し方は「先に頭文字でカードを出し、写真が届いたら替える」（今の `簡略化:` に書かれた次の一手。数秒で打ち切る案は採らない）。すぐ直す（TOP 系列のチャットで）
- 冒頭の「マージ:」の行の条件でのマージを、ほかの問いと分けて承認した

### 前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

- チャット側が cloudflare（9117fc094、2026-12-04）で読んだ: `assets/top_ask.js` の `loadPhotos()`（126行目付近、索引を1回だけ読み、失敗は `{}`）、その上の `簡略化:` の行（124行目付近）、`showCards()`（227行目付近）が `loadPhotos().then(...)` の中で `renderCards(picked, map)` を呼ぶ、`cardTurn` で古いカードを出さない（要確認）
- 直し方の案: `showCards()` で、すぐに `renderCards(picked, {})`（頭文字）を出し、`loadPhotos()` が届いたら同じ回（`cardTurn` が同じ）のときだけ写真に替える。替える方法（カードを描き直すか、`<img>` だけ差し込むか）は、写真の読み込み失敗の頭文字への差し替え（今の仕組み）と食い違わない形を選んでよい。選んだ形と理由をログに書く。`簡略化:` の行は、直した後の上限が残るなら書き直し、残らなければ消す
- 読み上げ（`aria-live` など）がカードの描き直しで重ねて読まれないことを確かめる（描き直すなら、読み上げの対象を変えない）
- `assets/top_ask.js` は TOP 系列の受け持ち。AIC 系列が #707（入力中の選手名の候補、pro/ の公開の後）で同じファイルを変える予定。未マージの work/ ブランチで `assets/top_ask.js` を変えているものがあれば一覧にする
- AIC 系列が CHAT-1204-AIC-69 で #654 に F-33 をコメントしている（コードは変えない）。この指示では #654 に、直してマージしたことを1行コメントする
- 見た目は、索引が速く届く普通の場合は今とほぼ同じ（一瞬頭文字が見えることがある）。生成物は変わらない見込み

## 手順

1. 上の前提を実物で確かめ、`## 経過` に書く。未マージの work/ ブランチで `assets/top_ask.js` の `showCards()`・`loadPhotos()`・`renderCards()` を変えているものを一覧にする。#101 に着手中コメント
2. 直し、検査（頭文字が先に出る・届いたら写真・古い回では替えない・索引が失敗したら頭文字のまま）を `scripts/tests/test_top_page.py` の既存の `top_ask.js` の検査（node で動かす形）に合わせて足す。修正前のコードでは「先に出る」の検査が落ちることを先に確かめる。`docs/notes/top-page.md`（AI 検索の欄の記述）・`docs/notes/ask-worker.md` に写真の出し方の記述があれば直し、`docs/decisions/top.md` に上の決定を足す
3. 自己レビュー（docs/notes/self-review.md）をし、origin/cloudflare を取り込み、マージの条件 (1)〜(4) を確かめ（確かめた一覧と画面をログに書く）、満たせば `git push origin work/1204-top:cloudflare` でマージする（push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD`。偽なら取り込み直す。2回目も追いつけなければ止まる）。本番の `https://ryoei.pro/assets/top_ask.js?v=<未使用の値>` に直した形が入ったことを確かめる（15分で反映されなければ「未確認の項目」に回す）。#101 と #654 にマージをコメントし、#101 の着手中を解除する

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件

- `showCards()`・`loadPhotos()` の形が上の前提と違う（違いを書いて止まる）
- 未マージの work/ ブランチが `assets/top_ask.js` の `showCards()`・`loadPhotos()`・`renderCards()` を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- Worker（`workers/ask/`）・PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）を変える必要が出た
- #101 に他セッションの着手中コメントがある
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-TOP-26.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1204-top
- ログ: https://github.com/retroeater/mj/blob/work/1204-top/docs/logs/CHAT-1204-TOP-26.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-top
- 確認用URL:
- マージ: 未
- issue: #101
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5001d2a1）: https://github.com/retroeater/mj-logs/tree/main/guide/5001d2a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5001d2a1.md

# CHAT-1214-TOP-91

- 着手日時: 2026-12-14
- 対象issue: #748
- ブランチ: work/1213-top2
- 着手時HEAD: 2319190447

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1213-TOP-89 の作業ブランチ（#748 のデータ側）を cloudflare へマージする Chat-Ref: CHAT-1214-TOP-91 マージ: 承認済み（チャットで。この指示文を貼ることが承認）。CHAT-1213-TOP-89 の止めた報告のマージだけで、新しい変更を含まない（ログ・決定の直しを除く） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top2 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1213-top2 を続けて使う（CHAT-1213-TOP-89 の差分をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-TOP-89 が判断待ちで止めた作業ブランチ（「R_更新情報」に記事・番組・書籍の新しい行を自動で書き足す job と、`top/updates.json` の生成）を cloudflare へマージする。TOP-89 のログの「判断が必要なこと」に答えを書く。
決定（2026-12-14、平野さん）

* CHAT-1213-TOP-89 の作業ブランチを cloudflare へマージしてよい（マージの可否を単独で聞いた答え）。置き場所は update-sns-book.yml の job のまま、`/top/updates.json` は公開のまま（`.assetsignore` に足さない）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断（CHAT-1213-TOP-89 の「判断が必要なこと」への答え）:
   * (1) マージしてよい（2026-12-14）
   * (2) 種の 333 行はそのまま残す
   * (3) 置き場所は update-sns-book.yml の job でよい（書いて確かめる入口が作れるため。毎朝 run-daily の `sns` から動くのは同じ）
   * (4) `/top/updates.json` は公開のままでよい（中身は公開している題と URL だけ。次の段でトップが読む）
   * (5) 行が足された日に本番のビルドが1回増えるのは受け入れる
   * (6) 元を取り下げたときに更新情報の行が自動で消えない件は、次の段（トップの見せ方）で扱う。それまでは「R_更新情報」の行の「表示」を N にすれば出ない（docs/notes/updates-feed.md のとおり）
   * (7) 一度に10件以下は見つけた時刻、11件以上は元の日付で入る `簡略化:` はそのままでよい
   * (8) スプレッドシートの ID をコードの定数に置いたのは、既存のスプレッドシートと同じ置き方でよい
   * (9) 同じ指示文が2回貼られた件は、やり直さなかったのでよい
* 最初の朝（cloudflare に入った翌朝）の予約の起動からの経路と、`updates_json` の push が再生成の push と重なったときの押し直しは、マージの後にチャット側が確かめる（この指示では待たない）

手順

1. CHAT-1213-TOP-89 の `## 報告` と作業ブランチの差分を確かめ、前提と食い違えば止まる。ログを直す: CHAT-1213-TOP-89 の `## 報告` の状態の末尾に `/ 続き: CHAT-1214-TOP-91` を足し、「判断が必要なこと」を「なし（回答: …）」に直す（回答は前提の (1)〜(9) を短く）
2. origin/cloudflare を取り込んだ後に `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回し、すべて通ることを確かめる。`.github/workflows/` の変更は TOP-89 で作業ブランチの手動実行を済ませている（取り込みでワークフローのファイルが変わったときは、`.claude/rules/workflows.md` に従ってもう一度手動実行する）
3. cloudflare へマージする（CLAUDE.md「ブランチ運用」、docs/notes/branch-operations.md「マージするとき」）。本番の `/top/updates.json` が配信されることを確かめる（UA に `mj-internal`）。docs/decisions/top.md にこの指示の「決定」節を足す。#748 に、データ側がマージされたこと・次は翌朝の自動の書き足しの確かめとトップの見せ方であることをコメントする（本文・状態は変えない）

止まる条件

* 前提が食い違う（CHAT-1213-TOP-89 の報告・作業ブランチの差分が見込みと違う、#748 が Open でない、他セッションの着手中コメントがある 等）
* origin/cloudflare を取り込んだ後に、`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない。または取り込みで変わったワークフローの手動実行が通らない
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突〈生成物など〉はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-TOP-91.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d7f7eb4c）: https://github.com/retroeater/mj-logs/tree/main/guide/d7f7eb4c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7f7eb4c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7f7eb4c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7f7eb4c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7f7eb4c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7f7eb4c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7f7eb4c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2a7e7ac3.md

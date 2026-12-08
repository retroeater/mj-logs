# CHAT-1208-AIC-92

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-aic-404
- 着手時HEAD: d6f56fd299

## 指示

【Claude作成】Claude Code 向け指示：404 のページの共通ナビを新しい形にした作業ブランチ（CHAT-1208-AIC-89）をマージする Chat-Ref: CHAT-1208-AIC-92 マージ: 承認済み（チャットで。この指示文を貼ることが承認。2026-12-08、平野さん）。新しい変更は含めない。止まる条件に当たればマージせずに止まる 貼る時機: いつでも（pro/ の告知の期間は、2026-12-08 18:00 の平野さんの X への投稿で終わった） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 作業ブランチを用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-404 への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1208-aic-404 を続けて使う（CHAT-1208-AIC-89 のプレビューを確かめた版をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-AIC-89 で作った、404 のページの共通ナビを新しい形にする変更（`navbar.js` の `mj-404` の分岐・検査・docs/notes/design.md の直し）を cloudflare にマージする。
決定（2026-12-08、平野さん）

* CHAT-1208-AIC-89 の作業ブランチ work/1208-aic-404 をマージする（チャット側がプレビューの暗い配色・PC 幅の無いパスの 404 を見て崩れが無いと伝え、マージで変わる点〈`/pro/` の下の 404 の「連盟プロ」の印と、PC 幅で帯の中身が 400px の列にそろう形が無くなる〉を示したうえで承認）
* マージは pro/ の告知の X への投稿の後に行う

前提（チャット側。平野さんの決定ではない）

* CHAT-1208-AIC-90 は送る前に差し替えたため欠番（「貼る時機」を、docs の投稿の記録を待つ形から、平野さんの投稿の知らせを前提にする形に替えた）
* pro/ の告知の X への投稿は 2026-12-08 18:00 に済んだ（https://x.com/retroeater/status/2130225893192749445 。平野さんと PRP のチャットからの知らせ）。docs への記録は PRP の後片付けで入る。告知の期間の承認はこの指示には要らない
* 差分の見込みは CHAT-1208-AIC-89 のログ `## 経過`「止まる」の行のとおり（`navbar.js`・`scripts/tests/test_navbar.py`・`scripts/tests/test_new_site_column.py`・docs/notes/design.md・docs/logs・docs/decisions）
* `work/1205-top`（CHAT-1206-TOP-38）も docs/notes/design.md の「共通ナビ（新しい形）」の同じ行を変えている（CHAT-1208-AIC-89 のログ）。先にこちらがマージされていれば、取り込みでその行が衝突する
* CHAT-1208-AIC-89 の「判断が必要なこと」のうち、マージの可否以外（`style.css` の当たらなくなった規則・古いコメント・404 での AI 検索の例文・design.md の「（残すかは CHAT-1208-AIC-89 の判断待ち）」の括弧）は、この指示では扱わない（チャット側が後で平野さんに一問ずつ聞く）

手順

1. CHAT-1208-AIC-89 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1208-AIC-92` を足す。origin/cloudflare を取り込み（必要なときだけ）、`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を流し直して通ることを確かめる
2. `git diff --name-only origin/cloudflare...HEAD` が前提の見込みのファイルだけであることを確かめ、docs/notes/branch-operations.md「マージするとき」のとおり、検査（check-assets の `check`）の結果を見てからマージする。push の出力の範囲を `## 経過` に書く
3. マージの後、本番の `https://ryoei.pro/no-such-page-aic90?v=<マージの SHA>` と `https://ryoei.pro/404.html?v=<マージの SHA>` を開き、新しい形の帯（`#mj_nav_ask` があり、`navbar-dark bg-dark` でない）になったことを確かめる。15分たっても本番が古いままなら、判断待ちにせず「未確認の項目」に書いて完了にする（チャット側が後で確かめる）

止まる条件

* 差分が前提の見込みのファイルの外に出る（取り込みで入ったほかのセッションの変更は除く）
* 取り込みで衝突した。ただし、docs/notes/design.md の「共通ナビ（新しい形）」の行の衝突は、両方の変更が両立する（`/top/` の書き換えと 404 の追加）なら両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* テストか check-assets の `check` が失敗した（今回の変更による失敗でマージしない。無関係な失敗は原因をログに書いたうえで止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの後の追いの push を含む）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-92.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed71d802）: https://github.com/retroeater/mj-logs/tree/main/guide/ed71d802

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed71d802/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed71d802/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed71d802/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed71d802/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed71d802/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed71d802/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

# CHAT-1223-SRV-95

- 着手日時: 2026-12-23
- 対象issue: #411
- ブランチ: work/1223-srv-live
- 着手時HEAD: b3581e1362

## 指示

【Claude作成】Claude Code 向け指示：放送対局の動画の絵の取りこぼしを直す（#411 の残り、`assets/live.js` だけ）
Chat-Ref: CHAT-1223-SRV-95
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-srv-live を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
放送対局のページで、JS より先に読み込みに失敗した動画の絵が、壊れた画像の印のまま残るのを直す（CHAT-1223-SRV-94 の表の①）。直ったら #411 を閉じる。
決定（2026-12-23、平野さん）

* 64問目は A: CHAT-1223-SRV-94 の「3. 未決の行の分け方」のうち、①（`live.js` の拾い残し）を今すぐ1本で直す。②〜⑪は、アイコンの差し替えなどをまとめた指示に入れる。⑫〜⑮は見本を作って平野さんに伺う。「そのままでよい」に分けた行は直さない。3つとも済んだら #411・#528・#529 を閉じる
* 59問目は A: JS の圧縮は、コメントと行頭の空白だけを落とす形（CHAT-1222-SRV-93 の B0）で入れる。名前の短縮はしない
* 60問目は A: CSS・JS の版の印と長いキャッシュ、JS の圧縮、押した反応の統一は SRV が受け持つ（docs/decisions/site-review.md に PFM の側から記録済み。重ねて書かず、あることだけ確かめる）
* 61問目は A: 内部の事情が読める HTML のコメント8つ（`404.html` の5つ、`start/index.html` の3つ）は消し、残す値打ちのある説明は公開しない文書へ移す
* 63問目は A: アイコンの差し替え・クレジットと MIT の表示の削除・コメントの削除・JS の圧縮を1本の指示にまとめ、プレビューを見てからマージする。59問目のときの「圧縮は版の印と同時に入れる」は、「アイコンの差し替えと同時に入れる」に変える。版の印は別にして、作り方を後で決める
* 成績ページの内部の名前と二重定義をまとめる（#614・#637）を採用し、同時に共通部分の共通化もする。範囲は、調べの後に決める

前提（チャット側。平野さんの決定ではない）

* CHAT-1223-SRV-94 の測定では、live.js の拾う対象に `img[data-fallback]` を足した形で、入口 33 → 0、大会 17 → 0、まとめ 23 → 0、卓 20 → 1 になった。卓に残る1つは、大小とも失敗した上部の絵で、②の範囲（この指示では直さない）
* 画像が普通に読めているときの見え方は、直す前と変わらない。変わるのは、失敗して壊れた印が出ていた所だけ
* ページの再生成は要らない見込み。`live.js` の push で regenerate-page.yml が動くときは、差分が無いことを確かめる

手順

1. #411 に着手のコメントを書く。CHAT-1223-SRV-94 の測り方で、直す前に壊れた印が残ることを確かめてから、`assets/live.js` を直す。直す前のコードで落ちる検査を `scripts/tests/js/` に1本足す
2. 直した後に同じ測り方で、live/ の入口・大会・まとめ・卓を、Chromium の 390px・1280px と WebKitGTK の 390px で数える。画像が普通に読めるときの絵が、直す前と同じことも確かめる。続けて docs/notes/self-review.md のとおり差分をレビューさせ、全テストと check-assets を通し、マージする
3. マージの後、#411 に結果をコメントして閉じる（状況のラベルが付いていれば外す）。CHAT-1222-SRV-93 のログの `## 報告` の状態を「完了」に、「判断が必要なこと」を「なし（回答: 59問目 A・61問目 A・63問目 A。実装は後の指示）」に直す。CHAT-1223-SRV-94 のログの状態の末尾に `/ 続き: CHAT-1223-SRV-95` を足す

止まる条件

* #411 が閉じている、他セッションの着手中コメントがある（SRV の系列の、終わった指示のものは除く）
* 直した後に、上の「卓の上部の絵（大小とも失敗）」のほかに壊れた印が残る
* 画像が普通に読めるときの絵が、直す前と違う（同じコードどうしでも出る揺れを除く）
* 差分に `assets/live.js`・`scripts/tests/js/`・docs のほかのファイルが入る、または入れる必要が出た
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `assets/live.js` の画像の失敗を扱う所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* 決定を docs/decisions/site-review.md に記録する。すでにある決定は重ねて書かない。#614・#637 の採用は houou.md が合えばそちらに書く
* 撮った画像はコミットしない（選手の名前が写るため）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SRV-95.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/994aeef7.md

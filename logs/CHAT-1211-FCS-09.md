# CHAT-1211-FCS-09

- 着手日時: 2026-12-11
- 対象issue: #376
- ブランチ: work/1210-fcs
- 着手時HEAD: 058458ad89

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測（houou/forecast/）の取り込み（第43期後期 B 以下 第4節）を、ブックの URL を最初に受け取ってから行う Chat-Ref: CHAT-1211-FCS-09 マージ: 判断待ちで止まる 貼る時機: いつでも（CHAT-1211-FCS-08 は判断待ち。この指示はその手順3の残り） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1210-fcs を続けて使う（CHAT-1210-FCS-01〜CHAT-1211-FCS-08 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1211-FCS-08 で残った取り込み（第43期後期 B 以下 第4節終了時点）を行い、進行中の期をプレビューに出す。2回続けてブックの URL が作業中に届かなかったので、今回は URL を最初に受け取り、届くまで何も始めない。
決定（2026-12-11、平野さん）

* 前回までの「URL を貼ってください」は、平野さんの画面に出ていなかったか、気づかなかった。今回は、Code が最初に止まって URL を求め、貼られるまで何も始めない。時間切れは設けない
* チャット側は、この指示を渡してから数分後に mj-logs のこのログを見て、URL 待ちのままなら平野さんに「貼ってください」と伝える（スケジュールタスク）
* FCS-08 の仮置き54〜63・プレビューの確認・全期の計算し直しの運用は、この指示の後に平野さんが答える（この指示では変えない）

前提（チャット側。平野さんの決定ではない）

* ブックの ID は指示文に書かない。平野さんが Code の画面に別に貼る URL から取り、`lib/houou_live.py` の `SPREADSHEET_ID` に入れ、`scripts/check_sheets_reader.py` の `BOOKS` に「R_昇降級予測」を足す（FCS-08 の報告）。ID はログ・issue・コミットメッセージに書かない
* チャット側が URL 待ちに気づけるよう、ログの先行 push の直後に、`## 経過` に「URL 待ち（YYYY-MM-DD HH:MM JST）」の1行を足して push する。URL を受け取ったら「URL を受け取った（HH:MM JST）」の1行を足して push する
* 取り込みは FCS-08 で作業ブランチに戻した `regenerate-page.yml` の job `houou_import` で行う（その job はマージの前に消す。この指示では消さない）
* 取り込みの対象: 第43期後期・B 以下・第4節終了時点（2026-12-10 の平野さんの指定）。Ampai の試合数が第4節（16試合）と合わなければ、FCS-01 の仮置き6 のとおり止まる
* チャット側の Q2 の試算（1万回）: 第43期後期 C2 第4節の平野良栄は昇級 23%・降級 0.4%・ボーダー +81.2 前後

手順

1. CHAT-1211-FCS-08 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-FCS-09` を足す。#376 に着手中のコメントを書く（本文・状態・ラベルは変えない）。ログの先行 push の直後に「URL 待ち」の行を足して push し、ターミナルで平野さんに「R_昇降級予測」の URL を貼るよう頼んで、貼られるまでほかの作業を始めない
2. URL を受け取ったら「URL を受け取った」の行を足して push し、ID を定数に入れてコミットする。作業ブランチの ref で `regenerate-page.yml` の取り込みを `check_write` → `dry` → `apply` の順に手動実行する（スプレッドシートを読み書きする実行〈ほかのセッションの分を含む〉が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。dry と apply の取り込みの表（リーグ・組ごとの人数・帯の人数・止める理由の有無・登録名と合わない名前の数）をログに書く（選手の名前と点の一覧は書かない）
3. houou_pages を再生成し（再生成のログの「N表・M時点を …回で計算」の行をログに写す）、プレビューで第43期後期 C2 第4節を 360px と PC の幅、ライトとダークで確かめてログに書く。平野良栄の昇級・降級の確率と予想ボーダーをログに書く。#376 に、確認用 URL を書かずに、取り込みの結果の一覧を引用したコメントを書く（本文・状態・ラベルは変えない）

止まる条件

* #376 が closed、または他のセッションの着手中のコメントがある
* 取り込みの確かめ（順位の重なり・帯の印・試合数・人数の増加）で止まった（書き込まずに、止まった理由を書いて止まる）
* `check_write` で新しいブックに書けない・読めない、またはシート「鳳凰」に取り込み前から値が入っている
* 既存のブック・シート（順位変動の元のブックの「鳳凰」シートなど）に書く必要が出た
* 平野良栄の昇級の確率が、チャット側の試算（23%）から ±5 ポイントより大きく離れた（止まって、その時点の C2 の人数・枠・平野良栄の累計と順位を書く）
* 第43期前期 B1 第3節の確率・予想ボーダーが、FCS-08 の版から変わった（取り込みだけの指示のため）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う。`style.min.css` だけの衝突は cloudflare 側を採って書き直す）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの前に消すものを「判断が必要なこと」に引き続き書く）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる。ドキュメントのみの変更はこの限りでない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-FCS-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- URL 待ち（2026-12-11 15:18 JST）
- URL を受け取った（15:26 JST）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a9c25bb7）: https://github.com/retroeater/mj-logs/tree/main/guide/a9c25bb7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a9c25bb7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md

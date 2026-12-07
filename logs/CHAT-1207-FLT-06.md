# CHAT-1207-FLT-06

- 着手日時: 2026-12-07
- 対象issue: #721
- ブランチ: work/1207-flt-live
- 着手時HEAD: d0f10828d

## 指示

【Claude作成】Claude Code 向け指示：放送対局の検索欄の例文を直し、撮影スクリプトに注記を足して、条件を満たせば cloudflare へマージする（CHAT-1207-FLT-03 の続き） Chat-Ref: CHAT-1207-FLT-06 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。2026-12-07 14:28 に平野さんが、この条件でのマージをほかの問いと分けて認めた） 貼る時機: いつでも（CHAT-1207-FLT-03 は判断待ちで止まっている。FLT-03 と同じセッションでよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-live の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1207-flt-live を続けて使う（CHAT-1207-FLT-03 の変更の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1207-FLT-03 で作った放送対局（live/）の絞り込みに、プレビューを見た上での直しを入れ、cloudflare へマージする。
決定（2026-12-07、平野さん）

* 検索欄の例文を、タイトル戦（CHAT-1207-FLT-05）と同じ「選手名・タイトル戦等で検索」にする（14:22。360px で末尾が切れるため。実況・解説での検索は「等」に含め、動きは変えない）
* 告知動画の撮影スクリプト `scripts/promo_video/live/capture.mjs` の場面6（タイトル戦の題名のシート）は直さない。告知動画を撮り直すことは基本的に想定していないため（14:23）。場面6にその旨のコメントを足し、#721 にも書く
* FLT-03 で Code が選んだ形（URL のキー `taikai`・`year`・`access`〈free・members〉・`stream`〈live・video〉・`stage`〈final〉、年をまたぐ行は両方の年で当たる、公開・配信の両方に当たる行はどちらの値でも出る、タイトル戦の値は21大会）はそのまま採る（14:12〜14:28。チャット側が Chrome〈PC・暗い配色〉でプレビューの `?taikai=judan&stage=final` と `/live/judan/` を見て問題なしとし、平野さんがこの形でのマージを認めた）
* live/ が pro/ の部品の規則を `.mj-pro` の包みで借りている形は、タイトル戦（work/1207-flt-title）と放送対局の両方が本番に入った後に、1つの形にまとめる（14:24。今回は変えない。まとめる指示は別に出す）
* 上の直しを入れ、下の止まる条件をすべて満たせばマージしてよい（14:28）

前提（チャット側。平野さんの決定ではない）

* 場面6のコメントの文面の案: 「本番の形と合わない（題名のシートは CHAT-1207-FLT-03 でやめた）。撮り直すことがあれば、そのときに直す」
* FLT-03 の報告の「既存の漏れ」（`generate_live_pages.py` が `generate_saikyo_pages` も読むのに `SHARED_GENERATORS` に無い）は今回直さず、#721 にコメントで残す（タイトル戦の同じ漏れは CHAT-1207-FLT-05 で #720 に残す。直すかは後で決める）
* 上の「1つの形にまとめる」ことを #721 にコメントで残す（まとめる時機: work/1207-flt-title と work/1207-flt-live の両方が cloudflare に入った後）
* マージ後の自動の作り直し（regenerate-page.yml、毎朝の取り込み）で、live/ のほかの行やほかのページ（シートの更新の反映など）が変わることがある。その変化は止まる条件に当てない（今回の変更による差分かどうかで見る）

手順

1. CHAT-1207-FLT-03 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1207-FLT-06` を足す。#721 に着手中のコメントを書く。例文を直し、場面6にコメントを足す。docs（docs/notes/live-page-design.md の例文の記述があれば）を直す。上の「既存の漏れ」と「1つの形にまとめる」ことを #721 にコメントする
2. 確かめ: テスト。live/ を作り直して、差分が live/ のトップ・タイトル戦・期のページと `assets/live.js`・`style.css`・`scripts/promo_video/live/capture.mjs`（と docs・テスト）だけであることを見る（個別ページ・最強戦・pro/・title/ の生成物が変わらない）。headless Chromium（UA に mj-internal）で 360px のトップの検索欄（例文が切れない）の画面写真をログのフォルダに残す。`?q=`・`?player=`・`?staff=` のリンクが今までどおり働くことを確かめる
3. スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする（マージで動く作り直しがシートを読むため。読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。マージ後、本番の `Workers Builds: mj` が success で、本番の /live/ に検索欄の右の絞り込みのアイコンと例文「選手名・タイトル戦等で検索」が出ること、/live/judan/ の題名に ▾ が無いこと（UA に mj-internal）を確かめる（15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にしてよい）。#721 に本番に入れた SHA をコメントする（閉じるかは平野さんの確認の後）

止まる条件（1つでも当たればマージせずに止まる）

* 決定に無い形を選ぶ必要が出た
* 360px で例文が切れる、または検索欄の段が折り返す・はみ出す
* 作り直した差分に、live/ のトップ・タイトル戦・期のページ・`assets/live.js`・`style.css`・`capture.mjs`・docs・テスト以外が入る（個別ページ、最強戦・pro/・title/ の生成物が変わる）
* `?q=`・`?player=`・`?staff=` のリンクの動きが変わる
* テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/generate_live_pages.py`・`assets/live.js`・`style.css` の同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。work/1207-flt-title が先にマージされていて `style.css` の pro/ の部品の規則の行で衝突したときは、両方の変更が両立する形〈それぞれの包みの規則を両方残す〉で解いてよい。解いた後の該当箇所をログに引用する）
* origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。取り込んだ後はテストと手順2の差分の確かめをやり直す
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1207-flt-live
- ログ: https://github.com/retroeater/mj/blob/work/1207-flt-live/docs/logs/CHAT-1207-FLT-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-flt-live
- 確認用URL: なし
- マージ: 未
- issue: #721
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7233b9c7）: https://github.com/retroeater/mj-logs/tree/main/guide/7233b9c7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

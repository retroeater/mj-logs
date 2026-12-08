# CHAT-1208-TOP-46

- 着手日時: 2026-12-08
- 対象issue: #101
- ブランチ: work/1208-top
- 着手時HEAD: 0695c0865c

## 指示

【Claude作成】Claude Code 向け指示：トップの道場部ゲストの行・楽天のクレジットの位置・今日は何の日？の元を直す（#101） Chat-Ref: CHAT-1208-TOP-46 マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く） 貼る時機: CHAT-1208-TOP-45 の中断の後（TOP-45 と同じセッションの続きで可） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。TOP-45 の work/1208-top を続けて使う（TOP-45 の最後のログと決定が cloudflare に入ってマージ済みなら、origin/cloudflare から作り直す）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。 CHAT-1208-TOP-45 のログの `## 報告` の状態が「中断」であることを確かめ（違えば何もせず止まる）、その状態の末尾に `/ 続き: CHAT-1208-TOP-46` を足し、「判断が必要なこと」を下の決定への回答済みに直す。

目的
未公開のサイトのトップ top/（TOP-41〜44 で作り直し、cloudflare 8783e90090）を、平野さんが本番で見たうえでの要望に合わせて直す。
決定（2026-12-08、平野さん。TOP 系列のチャットで）

* 「本日の道場ゲスト」の見出しを「道場部ゲスト」に変える
* 今日の人の上に「今日・12月8日（火）」の形の小見出しを足す（明日の人の上の「明日 · 12月9日（水）」と同じ形）
* 名前の下の「本部道場」は出さない。代わりに「東京本部 · 28期 · 8/29生 · 東京都出身」の形（所属の正式な書き方・期・誕生日の月日・出身地）にする。区切りはほかの行と同じ「 · 」
* 書籍の面の下の「Supported by Rakuten Developers」を、ページの一番下に移す（楽天の案内は下の前提）
* 今日は何の日？から番組の公開日を外す（タイトル戦の決勝の日と書籍の発売日だけにする）
* 番組を外すと出来事のある日が年に180日（1年の半分に満たない）になるが、そのまま進め、出来事の無い日は面を隠す（TOP-45 の止まる条件への回答。対局日が埋まれば〈#408〉増える）

前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

* 小見出しの「今日」と「明日」の書き方（「今日・」か「今日 · 」か）は、今ある明日の小見出しの形にそろえてよい
* 所属の正式な書き方（「東京」→「東京本部」）は pro/ の表（`scripts/generate_pro_pages.py` の所属の表、「書籍」と同じブック）、誕生日・出身地（都道府県まで）は pro/ の個別ページと同じ元を使う見込み。PRP 系列の担当のファイルは読む・関数や定数を使うだけにする。値の無い項目は飛ばす（区切りを重ねない）
* 楽天のクレジット: チャット側が楽天ウェブサービスのクレジットの案内（https://webservice.rakuten.co.jp/guide/credit。規約 https://webservice.rakuten.co.jp/guide/rule 第13条からのリンク）を読んだ。楽天 API を使うときはバッジでクレジットを示す義務があり（"if you are using the Rakuten API in your app, you must give credit by displaying one of our badges."）、位置は "you may place them anywhere on your site or app."（サイトのどこでもよい）。データの近くに置く決まりは無い。提供の HTML の断片は改変しない・楽天の一部と誤解させない、とある。コンテナからはこのページに届かない（TOP-45）ので、この引用を根拠に、今の表示の文と HTML を変えずにトップのページの一番下へ移す。pro/ のクレジットの位置は変えない（PRP 系列の担当）
* 今日は何の日？から番組を外した後の使える日は、TOP-45 の数えで 180日（タイトル戦の決勝 140日・書籍 77日、重なりを除く）。出来事の無い日に面を隠す扱いは TOP-41 の形（0件で面を出さない）のまま
* 道場部ゲストの2段目の元は、TOP-45 の見込みのとおり `workers/ask/data-profile.json`（所属の正式な書き方・期・誕生日・出身地）でよい。Worker の担当（AIC 系列）のファイルなので読むだけにする
* 選手名の一覧はログに書かず、件数だけにする（CLAUDE.md「作業ログ」）
* 新しいトップの公開のブランチ work/1205-top との衝突は、この指示では扱わない

手順

1. 上の前提を実物で確かめ、`## 経過` に書く（各項目の元、未マージの work/ ブランチで `scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・`scripts/tests/test_top_page.py` を変えているものの一覧）。#101 に着手中コメント
2. 直し、検査を足す・直す（見出し・今日の小見出し・道場部ゲストの行の文・値が欠けたときの区切り・今日は何の日？に番組が出ないこと）。修正前のコードでは新しい検査が落ちることを先に確かめる。上の決定を `docs/decisions/top.md` に足し、docs/notes/top-page.md を直す
3. 自己レビュー（docs/notes/self-review.md）・`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝origin/cloudflare。差の出た生成物の一覧。見込みは top/ 配下だけ。楽天の書影の取り直しによる差は分けて書く）・画面の確かめ（`/top/` を 390px と 1280px、明暗で）。ブランチ名の別名 URL でプレビューできる状態にし、cloudflare との差分の一覧をログに書いて止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 所属の正式な書き方・誕生日・出身地を得るのに、PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）を読む・関数や定数を使う以外に変える必要が出た
* Worker（`workers/ask/`）のファイルを、読む以外に変える必要が出た
* 未マージの work/ ブランチ（work/1205-top を除く）が `generate_top_page.py`・`assets/top.js`・`assets/top.css` の同じ面の箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 新しい外部ドメイン・新しい依存が要る
* #101 に他セッションの着手中コメントがある

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-TOP-46.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1208-top
- ログ: https://github.com/retroeater/mj/blob/work/1208-top/docs/logs/CHAT-1208-TOP-46.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-top
- 確認用URL: なし
- マージ: 未
- issue: #101
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0ce2acd7）: https://github.com/retroeater/mj-logs/tree/main/guide/0ce2acd7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce2acd7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce2acd7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce2acd7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce2acd7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce2acd7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0ce2acd7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md

# CHAT-1207-FLT-11

- 着手日時: 2026-12-07
- 対象issue: #720
- ブランチ: work/1207-flt-css
- 着手時HEAD: 11c950af5

## 指示

【Claude作成】Claude Code 向け指示：タイトル戦と放送対局の絞り込みの CSS の規則を1つの形にまとめて cloudflare へマージし、#720 を閉じる Chat-Ref: CHAT-1207-FLT-11 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。2026-12-07 16:40 に平野さんが、この条件でのマージをほかの問いと分けて認めた） 貼る時機: いつでも（CHAT-1207-FLT-08 は完了。FLT-02・FLT-08 と同じセッションでよい。CHAT-1207-FLT-09・FLT-10 とは別のセッション） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-css の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-flt-css を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
title/（CHAT-1207-FLT-02・08）と live/（CHAT-1207-FLT-03・06）が、pro/ の絞り込みの部品の規則をそれぞれ別の形で借りている（`style.css` に中身のほぼ同じ規則が2組ある）のを、見た目を変えずに1つの形にまとめる。あわせて、平野さんの本番の確認を受けて #720 を閉じる。
決定（2026-12-07、平野さん）

* live/ と title/ の pro/ の部品の借り方は、両方が本番に入った後に1つの形にまとめる（14:24）
* 本番の /title/ と `/title/?year=2025&taikai=houou,judan` を iPhone で見て問題なし（16:40）。#720 を閉じる
* まとめる変更は、下の止まる条件をすべて満たせばマージしてよい。見た目を変えない書き換えなので、プレビューで止めず、画面写真の機械的な比較で確かめる（16:40）

前提（チャット側。平野さんの決定ではない）

* 今の形（cloudflare の `style.css`、チャット側が `grep` で見た行番号は目安）: title/ は `.mj-title .mj-pro-search-row`・`.mj-title .mj-pro-search-row .mj-pro-filter-btn`・`.mj-title .mj-title-values-taikai`（2349 行目付近〜）、live/ は `.mj-live-n-filter .mj-pro-search-row`・`… .mj-pro-filter-btn`・`.mj-live-n-filter .mj-pro-cat`・`.mj-live-n-filter .mj-live-values-taikai`（2751 行目付近〜）。live/ の HTML は `.mj-pro` の包みで pro/ の規則を当てている（FLT-03 の報告）。実物で確かめ、記述と違えば実物に合わせる
* まとめ方の案: 同じ中身の規則は `:is(.mj-title, .mj-live-n-filter)` などの1組にし、live/ の HTML の `.mj-pro` の包みが要らなくなるなら外す（外すと pro/ の規則が当たらなくなる箇所が出るなら、その規則も共通の組に入れる）。class の名前を新しく作るなら、`.mj-saikyo-n-*`・`.mj-houou-*` のような既存の共通部品の名前の付け方に合わせる。どの形にしたかと理由を報告に書く
* 生成物（`title/index.html`・`live/` のトップ）の class が変わるなら、生成スクリプト（`scripts/generate_title_pages.py`・`scripts/generate_live_pages.py`）を直して作り直す。JS（`assets/title.js`・`assets/live.js`）が class を見ているなら合わせる
* `SHARED_GENERATORS` の漏れ（#720・#721 にコメント済み）は今回直さない

手順

1. #720 に着手中のコメントを書く。未マージの work/ ブランチとの重なりを `git branch -r --no-merged origin/cloudflare` で確かめる。まとめる前（origin/cloudflare）の画面写真を headless Chromium（UA に mj-internal）で撮る: title/ の入口（絞り込みなし・`?year=2025&taikai=houou,judan`・シートを開いたところ）、live/ のトップ（絞り込みなし・`?taikai=judan&stage=final`・シートを開いたところ）、pro/ のトップ（絞り込みなし・シートを開いたところ）を、それぞれ 360px・1280px、明るい・暗い配色で
2. 規則をまとめる。テスト。作り直した後に手順1と同じ条件で撮り、画素で比べる（差が出たら、その画面と差の場所をログのフォルダに残す）。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. 止まる条件に当たらなければ、スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする（読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。マージ後、本番の `Workers Builds: mj` が success であることを確かめる（15分で本番が古いままなら「未確認の項目」に回して完了にしてよい）。#720 に本番の SHA・平野さんの確認の結果（iPhone の本番で問題なし、2026-12-07）・`Chat-Ref: CHAT-1207-FLT-11` をコメントし、「状況:」ラベルを外して `gh issue close` で閉じる（マージしなかったときは閉じない）

止まる条件（1つでも当たればマージせず、#720 も閉じずに止まる）

* 手順2の画素の比較で、まとめる前と後に差が出る（フォントの描画のゆらぎなど変更と無関係と言える差は、根拠を報告に書いて止まらない）
* 差分に、`style.css`・title/ と live/ の生成物・その生成スクリプト・`assets/title.js`・`assets/live.js`・docs・テスト以外が入る（pro/・最強戦などほかのページの生成物が変わる）
* 決定に無い形を選ぶ必要が出た
* テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `style.css` の同じ節・`scripts/generate_title_pages.py`・`scripts/generate_live_pages.py` の同じ関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。取り込んだ後はテストと手順2の比較をやり直す
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1207-flt-css
- ログ: https://github.com/retroeater/mj/blob/work/1207-flt-css/docs/logs/CHAT-1207-FLT-11.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-flt-css
- 確認用URL: なし
- マージ: 未
- issue: #720
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 11c950af）: https://github.com/retroeater/mj-logs/tree/main/guide/11c950af

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/11c950af/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

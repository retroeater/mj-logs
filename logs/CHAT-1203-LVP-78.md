# CHAT-1203-LVP-78

- 着手日時: 2026-12-03
- 対象issue: なし（起票する）
- ブランチ: work/1203-lvp
- 着手時HEAD: 891ded866

## 指示

【Claude作成】Claude Code 向け指示：live/ の検索欄に人名の候補を出す件を起票する
Chat-Ref: CHAT-1203-LVP-78
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1203-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
live/ のトップの検索欄に、人名の候補を出す件を issue にする（実装はしない。起票だけ）。
決定（2026-12-03、平野さん）

* live/ の検索欄に人名の候補を出すことを検討する issue を立てる
* 候補は「人名」なので、対局者だけでなく実況・解説の人にも当たってよい

前提（チャット側。平野さんの決定ではない）

* 今の live/ の検索欄は、打った語で行を絞り込む全文検索だけで、候補は出ない（docs/notes/live-page-design.md の 2-8。要確認）
* 候補の一覧の部品は、houou/ などの個人成績の検索欄にある（`role="listbox"` の候補の枠。docs/notes/houou-top.md。要確認）。形をそろえるかは実装のときに決める
* 起票の本文に入れる論点（チャット側の案。決めずに論点として書く）: 候補を選んだときの動き（`?q=<名前>` で全文検索にするか、`?player=` のように人名で絞るか）、候補に出す人の範囲（live/ に出る全員か、在籍者だけか）、読み・ローマ字でも引けるか、同じ欄で題名などの全文検索とどう両立させるか
* 関連: #697（pro/ の検索語の記録）、#236（「最近見た選手」。live/ には入れないと 2026-12-03 に決めた、docs/decisions/live.md の LVP-76 の節）

手順

1. 同じ論点（live/ の検索欄の候補・サジェスト・オートコンプリート）の issue を、open とクローズ済みの両方で検索する。あれば起票せずに止まり、番号と題をログに書く
2. 無ければ起票する。本文に、決定・前提の「今の形」と「論点」・関連 issue・この Chat-Ref を書く。期日は付けない。起票した番号をログに書く
3. docs/decisions/live.md に、この決定（起票した番号を添えて）を足す。追記先の今の内容を読み、同じ趣旨の記述があれば置き換え・拡張する

止まる条件

* 手順1で同じ論点の issue が見つかった
* 前提の「今の形」（候補が出ない）が実物と食い違う
* 未マージの work/ ブランチが docs/decisions/live.md の同じ節を変えている、または取り込みで衝突する（末尾の追記どうしは両方を残して解いてよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-LVP-78.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- Chat-Ref の重複: `git log --all --grep="CHAT-1203-LVP-78"` は0件
- 作業ブランチ: work/1203-lvp はローカル・リモートとも cloudflare にマージ済み（LVP-77）→ ローカルを `git merge --ff-only origin/cloudflare` で進めた（手順は cloud-sessions.md「作業ブランチの用意」のローカルにあり祖先の場合）
- 0. 指示欄の末尾は指示文の最後の行と一致
- 雛形の行: 欠けなし
- 前提の確認: `assets/live.js` に候補の部品（listbox・datalist）は無く、`live/index.html` にも0件。設計メモ 2-8 も絞り込みだけ。houou/ の検索欄は `role="combobox"`・`role="listbox"`（houou-top.md）。前提と一致
- 手順1（同じ論点の issue）: open・closed の両方を「live 候補」「live サジェスト」「live オートコンプリート」「放送対局 検索 候補」「live 検索欄」「listbox live」「放送対局 人名」で検索。live/ の検索欄の候補を主題にした issue は無い。
  近いものは #235（closed・not planned「全ページ共通の選手名検索ボックスを設置する」）で、サイト共通の欄の案（live/ の欄の中の候補ではない）ため同じ論点とせず、関連として本文に挙げた
- 未マージの work/ ブランチで `docs/decisions/live.md` を変えているものは無い
- 手順2: #705「live/ の検索欄に人名（対局者・実況・解説）の候補を出すか検討する」を起票（ラベル「対象: live」「分野: UI/UX」。期日なし）。本文は決定・今の形・論点4つ・関連（#236・#697・#235）・Chat-Ref
- 手順3: `docs/decisions/live.md` に LVP-78 の節を足した（同じ趣旨の既存の記述は無し）

## 報告

- 状態: 完了
- ブランチ: work/1203-lvp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1203-LVP-78.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-lvp
- 確認用URL: なし
- マージ: 済（docs のみ。73e31da33。`891ded866..73e31da33`）
- issue: #705（起票）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c1c789a3）: https://github.com/retroeater/mj-logs/tree/main/guide/c1c789a3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md

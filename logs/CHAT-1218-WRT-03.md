# CHAT-1218-WRT-03

- 着手日時: 2026-12-18
- 対象issue: #365
- ブランチ: work/1218-wrt-3
- 着手時HEAD: 5fa1068631

## 指示

【Claude作成】Claude Code 向け指示：WRC 第20期の通過ボーダーを29位に直した JWRC タブを確かめ、再生成して本番に出す（#365） Chat-Ref: CHAT-1218-WRT-03 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たさないときだけ本番の再生成を行う） 貼る時機: 平野さんのシートの手作業（JWRC タブの南ていかの「結果」・「連盟プロ以外」への2人の登録）の後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1218-wrt-3 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
WRC 第20期の通過ボーダーが29位に変わったので、平野さんが直した JWRC タブと「連盟プロ以外」を確かめ、CHAT-1218-WRT-02 と同じ対象を再生成して本番に出す。決定を docs/decisions/operations.md に記録する。
決定（2026-12-18、平野さん）

* WRC 第20期の通過ボーダーは29位に変更になった。通過の範囲そのものが29位までに変わったもので、辞退・欠場ではない。よって第20期の「結果」は 1〜29位が「通過」、30位 南ていかを含む30〜93位が「敗退」（CHAT-1218-WRT-01 の「1〜30位を通過」を置き換える。辞退・欠場は範囲内なら「通過」の決まり〈CHAT-1018-WRC-04〉は変えない）
* 楊旭暉・エドウィンは選手のブックの「連盟プロ以外」に登録する（平野さんが登録した）
* 値が下の見込みと合えば、平野さんがログを見る前に本番の再生成まで進めてよい

前提（チャット側。平野さんの決定ではない）

* 見込み: 第20期は93行、「通過」29行（1〜29位）・「敗退」64行（30〜93位）。南ていか（30位）の「結果」だけが CHAT-1218-WRT-02 の後から変わり、ほかの列・ほかの行は変わらない。「表示」が Y の行は 1,770行のまま（CHAT-1218-WRT-02 のログ）
* 再生成の対象は CHAT-1218-WRT-02 と同じ `jwrc_pages ask_data_jwrc pro_pages`（理由は同じログの「手順1」）
* 差分の見込み: (i) jwrc/ と WRC の質問データ（南ていかの第20期の結果、通過回数・通過率・通過の連続などのランキング、順位変動の第20期の通過ライン、楊旭暉・エドウィンの扱い） (ii) pro/ の南ていかのページ（と、それに伴う索引・サイトマップ）。(iii) それ以外は出ない見込み（出たら止まる）
* 楊旭暉・エドウィンが「連盟プロ以外」に入ることで、jwrc/ の出力がどう変わるか（変わらないこともある）は実物で確かめる（要確認）

手順

1. CHAT-1218-WRT-02 と同じく、スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。`regenerate-page.yml` を作業ブランチ work/1218-wrt-3 の ref・入力 `check`・`target_page` を上の3ページで手動実行し、止まるページ・警告を全部ログに書く。続けて cloudflare の ref・`dry_run: true` で手動実行し、変わるファイル（`git diff --numstat`）を全件ログに書いて (i)〜(iii) に分ける。
2. 止まる条件に当たらなければ、同じ入力の `dry_run: false` を cloudflare の ref で手動実行する。生成物（`jwrc/race/20-0.json` など）で第20期の「通過」29・「敗退」64、30位 南ていかが「敗退」、ほかの92行が CHAT-1218-WRT-02 の後と同じであることを照らす。食い違えば再生成のコミットを revert して止まる。合えば本番（`?v=<未使用の値>` 付き）で順位変動の第20期の通過ラインと、南ていかの個人成績の第20期の行を確かめてログに書く。
3. docs/decisions/operations.md に上の「決定」を「2026-12-18（CHAT-1218-WRT-03）」として足し、CHAT-1218-WRT-01 の節の「1〜30位を通過」に置き換えの印（→ 置き換え: 2026-12-18〈CHAT-1218-WRT-03〉）を付ける。#365 に結果をコメントする（本文・状態・ラベルは変えない）。

止まる条件

* check で止まるページがある
* JWRC タブの第20期が見込み（93行・通過29・敗退64・30位が南ていかで敗退）と合わない、または「表示」が Y の行が 1,770行でない（数と違う行をログに書いて止まる）
* dry_run で (iii) の差分が1件でもある（全件をログに書く）
* 手順2の照合で食い違う（revert してから止まる）
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は合計45分まで
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（作業ブランチの変更はログと決定だけ）
* 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-WRT-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1218-wrt-3
- ログ: https://github.com/retroeater/mj/blob/work/1218-wrt-3/docs/logs/CHAT-1218-WRT-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-wrt-3
- 確認用URL: なし
- マージ:
- issue: #365
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5fa10686）: https://github.com/retroeater/mj-logs/tree/main/guide/5fa10686

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5fa10686/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5fa10686.md

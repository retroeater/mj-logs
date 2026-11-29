# CHAT-1130-OIR-01

- 着手日時: 2026-11-29
- 対象issue: なし
- ブランチ: work/1130-oir
- 着手時HEAD: 3f9d4b73a

## 指示

【Claude作成】Claude Code 向け指示：「タイトル」タブに足された第51期王位戦の結果を、title/ と同じタブを読むページに再生成して本番で確かめる Chat-Ref: CHAT-1130-OIR-01 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（ページは regenerate-page.yml の cloudflare での実行が cloudflare へ直接コミットする） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1130-oir を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-oir origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが「タイトル」タブに第51期王位戦の結果を足した。翌朝の取り込み（update-live-channel の title/ の再生成）を待たずに、title/ と、同じ「タイトル」タブを読むページを再生成して本番に出す。コード・シートは変えない。
決定（2026-11-30、平野さん）

* 「タイトル」シートを更新した（第51期王位戦の結果を追加）。ページを再生成してほしい

前提（チャット側。平野さんの決定ではない）

* 足された行の数・表示（Y／N）・日付・順位は、チャット側は実物で見ていない（要確認。手順1で読ませる）
* 見込み: title/ の王位戦の大会ページの先頭に第51期の優勝者の行が入り、第51期の期ページができ、`sitemap-title.xml` と `title/search.json` に第51期が入る。入口（年の断面）は決勝日の年に第51期の1位が出る（日付が `YYYY-XX-XX` なら月日のある期の後ろ）。期ページのファイル名・slug は実物に合わせる（要確認）
* 「タイトル」タブを読むページは title_pages のほかにもある見込み（pro/ の個別ページ・jpml_pros.html の「決勝進出」は `generate_title_pages.final_counts()` を使う。docs/notes/title-pages.md）。対象のページは Code が `git grep`（「タイトル」タブの定数名・`generate_title_pages` の import）で決める（要確認）
* 再生成は cloudflare の ref で手動実行する（作業ブランチでの実行は再生成のコミットがそのブランチに入るため使わない。docs/notes/github-actions.md「regenerate-page.yml」の `dry_run` の項）
* 2026-11-30 00:08 JST の mj-logs の actions/morning.md の「1. 失敗など」は「なし」

手順

1. 対象のページを `git grep` で決めてログに書く（ページ名と読む根拠の行）。`regenerate-page.yml` を作業ブランチの ref・入力 `check`・`target_page: <対象のページ>`（入力の形は実物に合わせる）で手動実行し、止まる理由と警告を全部ログに書く（cloudflare の前回の check・朝の再生成の警告と比べ、増えた警告は全件）。生成と同じ経路で読んだ第51期王位戦の行（名前・順位・表示・日付・タイトル）を表で全件書く
2. 止まる理由が0件なら、`regenerate-page.yml` を cloudflare の ref・同じ `target_page`（`dry_run`・`check` なし）で手動実行し、終わるのを待つ。コミットと、変わったファイルを種類別に（王位戦の大会ページ・期ページ・入口・search.json・サイトマップ・pro/ などほかのページ・ほか）ログに書く
3. Workers Builds の後、本番で王位戦の大会ページ・第51期の期ページ・`/title/?year=<決勝の年>` が HTTP 200 で、第51期（優勝者・決勝の全員と順位）が出ていることを確かめる（URL に `?v=<未使用の値>` を付ける）。pro/ などほかの対象のページは、第51期の決勝に出た選手1人のページで決勝の回数が増えたことを確かめる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* 手順1の check で止まる理由が1件以上出た（一覧を書いて止まる。2. は起動しない）、または第51期王位戦の表示 Y の行が1行も読めない
* 手順1で増えた警告が第51期王位戦の行に当たる（中身を書いて止まる。2. は起動しない）
* 再生成で対象のページのどれかが飛ばされた（ページ名と理由を書いて止まる。本番の確かめは飛ばされなかったページだけ行う）
* 差分に、第51期王位戦の追加と、その間のシートの変化（ほかの期の行）で説明できない変化が出た（全部書いて止まる。本番の確かめまでは行う）
* 一時的な接続の失敗・Sheets API の 429 は、失敗したジョブだけを1回再実行して success なら止まらない
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-OIR-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態:
- ブランチ:
- ログ:
- 比較URL:
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3f9d4b73）: https://github.com/retroeater/mj-logs/tree/main/guide/3f9d4b73

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3f9d4b73/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3f9d4b73/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3f9d4b73/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3f9d4b73/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3f9d4b73/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3f9d4b73/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3f9d4b73.md

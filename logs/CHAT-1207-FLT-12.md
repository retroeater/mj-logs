# CHAT-1207-FLT-12

- 着手日時: 2026-12-07
- 対象issue: （手順1で決める）
- ブランチ: work/1207-flt-regen
- 着手時HEAD: 8514ca78c

## 指示

【Claude作成】Claude Code 向け指示：作り直しの表（SHARED_GENERATORS）の title_pages・live_pages に saikyo_pages を足し、条件を満たせば cloudflare へマージする Chat-Ref: CHAT-1207-FLT-12 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。2026-12-07 17:04 に平野さんが、この条件でのマージをほかの問いと分けて認めた） 貼る時機: いつでも（CHAT-1207-FLT-11 と触るファイルが違うので並行してよい。FLT-11 とは別のセッションに貼る） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-regen の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-flt-regen を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1207-FLT-02・FLT-03 の報告の「既存の漏れ」を直す。`generate_title_pages.py` と `generate_live_pages.py` は `generate_saikyo_pages` を読むが、`scripts/regenerate.py` の `SHARED_GENERATORS` の `title_pages`・`live_pages` に `saikyo_pages` が無いため、最強戦の生成スクリプトを変えて push しても title/・live/ がその場で作り直されない。
決定（2026-12-07、平野さん）

* 既存の漏れを今直す（16:58、案 A）
* テストが通り、差分が `scripts/regenerate.py`（と docs・テスト）だけで、`--changed` で最強戦の生成スクリプトを変えたときに title/・live/ が作り直しの対象に入ることを確かめられれば、マージしてよい。見た目・生成物が変わらない変更なのでプレビューは見ない（17:04）

前提（チャット側。平野さんの決定ではない）

* cloudflare の `scripts/regenerate.py` では `SHARED_GENERATORS["title_pages"] = ("pro_pages",)`（58 行目付近）と `SHARED_GENERATORS["live_pages"] = ("pro_pages",)`（64 行目付近）になっている（チャット側が見た。行番号は目安）。それぞれに `"saikyo_pages"` を足し、近くのコメントに読む理由を1行足す案
* `generate_title_pages.py`・`generate_live_pages.py` が実際に `generate_saikyo_pages` を読んでいることを `grep` で確かめる。読んでいなければ止まる（前提の食い違い）
* `scripts/generate_pro_pages.py` の `books_pages` の `簡略化:` コメント（同じ種類の漏れ）は今回の対象外
* `SHARED_GENERATORS` の検査が `scripts/tests/` にあれば、それに2件を足す。無ければ、`--changed` の判定に `generate_saikyo_pages.py` を渡すと `title_pages`・`live_pages` が選ばれることを確かめる検査を1本足す
* マージ後の自動の作り直し（regenerate-page.yml）は、`scripts/regenerate.py` の変更で選ばれるページがあれば動く（シートを読む）。その差分は止まる条件に当てない（今回の変更による差分かどうかで見る）

手順

1. 関係する issue（#720・#721 は閉じている。「SHARED_GENERATORS」で、クローズ済みを含む）を検索し、同じ論点の open issue があれば着手中のコメントを書いてそこで扱う。無ければ起票してから着手する（起票するなら #720・#721 のコメントへの参照を書く）。未マージの work/ ブランチとの重なりを `git branch -r --no-merged origin/cloudflare` で確かめる
2. 上の前提の形に直す。検査を足す。テスト。`python3 scripts/regenerate.py --changed` を、`scripts/generate_saikyo_pages.py` が変わったと見なす形（作業ブランチの上で空の差分を作る、または `--changed` が受け付ける入力で）で動かし、選ばれるページに title_pages・live_pages が入ることをログに引用する
3. スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする（読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。マージ後、issue に SHA と `Chat-Ref: CHAT-1207-FLT-12` をコメントして閉じる（「状況:」ラベルがあれば外す）

止まる条件（1つでも当たればマージせずに止まる）

* `generate_title_pages.py`・`generate_live_pages.py` が `generate_saikyo_pages` を読んでいない（前提の食い違い）
* 差分に、`scripts/regenerate.py`・docs・テスト以外が入る
* `--changed` で title_pages・live_pages が選ばれることを確かめられない
* テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/regenerate.py` の同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。取り込んだ後はテストと手順2の確かめをやり直す
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1207-flt-regen
- ログ: https://github.com/retroeater/mj/blob/work/1207-flt-regen/docs/logs/CHAT-1207-FLT-12.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-flt-regen
- 確認用URL: なし
- マージ: 未
- issue: 未定
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8514ca78）: https://github.com/retroeater/mj-logs/tree/main/guide/8514ca78

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8514ca78/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8514ca78/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8514ca78/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8514ca78/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8514ca78/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8514ca78/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md

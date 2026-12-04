# CHAT-1204-PRP-71

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp（マージ済みのローカルが origin/cloudflare と同じ。差なし）
- 着手時HEAD: 9117fc094（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：PRP-70 の判断待ちの5件と、PRP-53 のレビューの範囲外の4件を入れてマージする Chat-Ref: CHAT-1204-PRP-71 マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、公開中のページの生成物が変わらず〈差は pro/ の中だけ、または差が無い〉、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること） 貼る時機: いつでも（CHAT-1204-PRP-70 は完了・マージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1204-PRP-70 の「判断が必要なこと」5件に平野さんが答えたので、それを入れる。あわせて、CHAT-1203-PRP-53 の所見のうち PRP-70 の範囲外で直っていなかった4件を直す。pro/ は未公開のまま。
決定（平野さん、2026-12-04）
PRP-70 の判断待ち

* F-24: 退会・英字の変更で slug が変わったときの旧 `pro/<旧slug>/plans.ics` は、転送の表に載せない（404 のまま）
* F-26: `scripts/check_unused_names.py` の説明に利用先（役職・書籍・道場部）を足す件は、未マージの work/1115-rsc-autowrite（判断待ちの CHAT-1115-RSC-31）を待たずに今入れる（そのブランチをマージするときに行がぶつかってよい）
* F-23: 書籍の表紙の `<img>` に width・height は付けない（PRP-70 の判断どおり）
* 放送の予定で、日付・時刻・題・行き先が同じで役割だけ違う2件は、放送対局のほかの所と同じ優先順位（対局者 > 実況 > 解説）で残す（今は先の1つ） PRP-53 の範囲外の所見
* F-30・F-34（9行の「ほか N名」→「ほか N件」）・F-35・F-36 を直す
* F-33（`assets/top_ask.js`）は PRP では直さず、AI 検索の担当（AIC）に伝言で回した（平野さんが伝言済み） このマージは承認済み（上の条件つき）

前提（チャット側。平野さんの決定ではない）

* 役割の優先順位は、放送対局の役割の順を決めている既存のコード（`generate_pro_pages.py`・`generate_live_pages.py` など）を `git grep` で探して使い、書き写さない。UID は今の `plan_key()`（役割を入れない）のままで変えない
* F-26 は説明の文だけで、`NAME_RESOLVERS` の動きは変えない。work/1115-rsc-autowrite とぶつかる行（そのブランチを cloudflare に合わせたときの衝突の有無を `git merge-tree` で見る）をログに書く。そのブランチには触らない
* F-34 は `docs/notes/ask-worker.md` の9行（「ほか N件」）だけを直す。249行（members）は公開の段なので触らない
* F-35: 前回の JSON を読むのを API を呼ぶループの前に移す（壊れていれば警告して前回の値なしで続ける）。F-36: コメントを今の動きに直し、読む列は ISBN13 と、決定で読んでいる「表示」「登録名」などに絞る（読まない列の見出しの変更で止まらないように）。12/7 の週次の取得の前に入るので、作業ブランチで `fetch_rakuten_books.py` を API を呼ばずに回せるテスト（前回の JSON が壊れているとき・見出しの列が足りないとき）で確かめる。API を呼ぶ実行はしない
* F-24・F-23 は、`docs/decisions/pros.md` に決定として書く（コードは変えない）
* 記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-71）の節を足し、`docs/notes/pro-pages.md` を直す。#641 に着手と完了をコメントする

手順

1. 予定の重なりの役割の優先順位と F-26: 入れる。テストを足す（役割だけ違う2件で、対局者が残ること・前から同じ UID であること）
2. F-30・F-34・F-35・F-36: 直す。F-35・F-36 にテストを足す
3. 確かめとマージ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）。作業ブランチの ref で pro/ を作り直し、公開中のページの生成物が変わらないことを確かめる（サイトマップの `<lastmod>` の揺れが出たら、origin/cloudflare の版に戻すコミットで消す）。条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の pro/ が noindex のままかを確かめる

止まる条件

* 上の手順3 のテストの止まる条件
* 役割の優先順位を決めている既存のコードが見つからない
* 公開中のページの生成物に差が出た
* 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-71.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。指示欄の末尾は指示文の最後の行と一致
- 作業ブランチ: work/1204-prp はマージ済みで、ローカルは origin/cloudflare と同じ（9117fc094）

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-71.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 783c5ec9）: https://github.com/retroeater/mj-logs/tree/main/guide/783c5ec9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/783c5ec9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/23d19364.md

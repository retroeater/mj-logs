# CHAT-1223-SLM-03

- 着手日時: 2026-12-23
- 対象issue: （確認中）
- ブランチ: work/1223-slm
- 着手時HEAD: 25ab4cbbf6

## 指示

【Claude作成】Claude Code 向け指示：Claude API の調べもの（research_candidates.py）を、当たり率が低いときに自動で止める
Chat-Ref: CHAT-1223-SLM-03
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-slm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-slm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-slm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
当たりの出ない母集団に Claude API の費用を使い続けないようにする。最初の20件ほどで当たりがほとんど無ければ、調べものを自動で止める。
決定（2026-12-23、平野さん）

* 費用の改善案の案7「調べものを当たり率で自動停止する」（採用の決定は docs/decisions/automation.md の CHAT-1222-SLM-01 の節）の指示文を作り、実装に進む。平野さんに示した中身は「最初の20件で当たりが基準未満なら止める」

前提（チャット側。平野さんの決定ではない）

* きっかけの事例: 種別 G の区分1（連盟プロ 1,051人）に $42.24 を使い、照合済みは5行だった。試しの20人で区分1の当たりは0件だった（docs/decisions/operations.md の SNB の振り返りの申送り）
* 1回の実行の費用は `MAX_COST_LIMIT`（$5）で止まるので、$42.24 は何回にも分けた実行の合計とみられる（要確認）。1回の実行の中だけで数えると、実行を分けるたびに数え直しになる
* チャット側の判断（仮置き。変えるときは定数を直すだけの形にする）:
   * 当たり: 1つの対象（G は1人）に「照合済み」の行が1行でもあれば、当たり1件と数える。「未照合」は当たりに数えない。平野さんが「却下」にした行も当たりに数えない
   * 基準: 調べ終えた対象が20件以上で、当たりの割合が 5% 未満なら止める（20件なら当たり0件で止まり、1件あれば続く）
   * 数える範囲: 種別・モデルが同じ行を、候補タブに残っている過去の行と今の実行の行を合わせて数える。G は区分1・区分2を分けて数える（区分2は当たりが多く、混ぜると区分1を止められないため）
   * 始める前に基準を下回っていれば、API を呼ばずに止める。実行中に下回ったら、そこで新しい対象を呼ばない（並行の `WORKERS` 本のうち、呼び終えた対象の行は今の仕組みのとおり扱う）
   * 続けたいときは、手動実行の入力で明示して外せるようにする（既定は止める）
   * 止めたときの終了コードは、費用の上限で止めたときと同じにする
   * dry-run でも、範囲ごとの「調べた件数・当たり・割合・止まるかどうか」を出す（回す前に平野さんへ見せる材料にする）
* 基準の目安（docs/decisions の記録から）: 止めたいのは G の区分1（5行 ÷ 1,051人で約0.5%）。止めたくないのは C の 2000年代（Opus 5.5 で当たり 12%。この「当たり」が照合済みと同じ数え方かは要確認）。当たり 12% の母集団でも、最初の20件が0件になることは約8%あるので、上の「外せる入力」を置く
* 種別 D（テキスト速報）と `--source official`（旧公式）は API の費用が無いので対象に入れない
* 2026-12-23 08:40 JST に cloudflare で確かめた事実: `scripts/research_candidates.py` に当たりの割合で止める処理は無い。止まるのは費用の上限・API の失敗・照合の API の失敗のとき。名前に rsc・snb の入った work/ ブランチは無い。「当たり率」「自動停止」で同じ論点の open issue は見つからなかった

手順

1. 同じ論点の issue（クローズ済みも含む）と未マージの work/ ブランチが無いことを確かめる。候補タブの列と `main()`・`research_all()`・`choose()` を読み、上の数え方で「過去の行」を範囲ごとに数えられるか（G の区分を行から決められるか、`recheck` で同じ対象に行が2つあるときの数え方を含む）を確かめる
2. 自動で止める処理と、外すための入力（スクリプトの引数と research-candidates.yml の入力）を足す。検査で次を確かめる: 20件で当たり0件なら止まる／20件で当たり1件なら続く／19件では止まらない／過去の行と合わせて基準を下回ったら API を呼ばずに止まる／区分1と区分2を混ぜて数えない／却下の行を当たりに数えない／外す入力で続く／D と旧公式は変わらない。API は呼ばず、作り物の応答で確かめる
3. 作業ブランチで research-candidates.yml を dry-run（既定。API を呼ばず、シートに書かない）で、種別 A・C・G の1回ずつ手動実行し、範囲ごとの件数・当たり・割合を表にする。G の区分1が「止まる」、区分2が「続く」になることを確かめる。docs/notes/research-candidates.md に、止まる条件と外し方（仕組みの説明）を足す

報告には、手順3の表と、基準を 3%・10% に変えたときに結果が変わる範囲があるかを書く。選手名・シートの ID は書かない。
止まる条件

* 同じ論点の issue・未マージの work/ ブランチがある
* 未マージの work/ ブランチが `scripts/research_candidates.py` の `main()`・`research_all()` か research-candidates.yml の入力の同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* 手順3で、G の区分1が「止まる」にならない、または区分2が「止まる」になる（基準を勝手に変えず、件数と割合を示して報告する）
* 候補タブの行から範囲を正しく数えられず、列を足す・シートに書く必要が出た
* Claude API を呼ぶ実行・シートへの書き込みが要ると分かった（この指示ではどちらも行わない）
* 毎朝の運行から呼ばれる種別 D の動き・入力の既定値が変わる
* 差分が次の範囲を超える: `scripts/research_candidates.py`・`scripts/tests/`・`.github/workflows/research-candidates.yml`・docs/notes/research-candidates.md・docs/notes/github-actions.md の該当の項・docs/decisions/・docs/logs/
* 外のサイト・API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* origin/cloudflare の取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SLM-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md

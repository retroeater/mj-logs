# CHAT-1223-GHF-01

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-ghf-check
- 着手時HEAD: 41236e3e5999a390514ef44b8a7510c17bfff5e2

## 指示

【Claude作成】Claude Code 向け指示：check-assets の所要が延び直した原因を調べ、60秒以内に戻す

Chat-Ref: CHAT-1223-GHF-01

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-ghf-check を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-ghf-check の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-ghf-check を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
check-assets（マージ前の手動実行）は、CHAT-1220-WKP-74 で60秒以内に縮めたが、また60秒を超えている。60秒を超えると課金が2分になる。原因を調べて戻す（#564）。

### 決定（2026-12-23、平野さん）
- check-assets を60秒以内にする案を採る（docs/decisions/automation.md の CHAT-1223-WKP-81 の節の「検討: 7 check-assets を60秒以内に」を置き換える）

### 前提（チャット側。平野さんの決定ではない）
- Worker のテストが回る回は「2分の課金に収める」でよい（CHAT-1220-WKP-76 の決定）。この指示の「60秒以内」は、Worker のテストが回らない回を指す
- 済んでいる直し: `scripts/run_tests_parallel.py` の4プロセス化と `test_trailing_slash_redirects.py` の高速化（CHAT-1220-WKP-74。測った3回は 48・52・75秒、Python のテストの段は 28・28・50秒）。node のテストを同時に回す案は遅くなって取り消し済み。チェックアウトを浅くする案は、純増の確かめを飛ばすことになるので入れなかった
- 2026-12-23 02時台（JST）までの直近12回の成功（REST で読んだ）: ジョブは 62〜142秒で、12回とも60秒を超えた。Python のテストの段は 32〜57秒
- 延びた原因（テストの増加・特定の重いテスト・ランナーの速さのばらつき）は（要確認）
- チャット側の案: `ubuntu-slim`（1 CPU、単価は3分の1、15分の上限）で回す形も測って比べる。遅くなっても課金の分が3倍未満なら安いが、マージの待ち時間は延びる。ランナーを替えるかは平野さんが決めるので、この指示では替えない

## 手順
1. CHAT-1220-WKP-74〜76 のログ（消えていれば git の履歴か mj-logs）と直近の実行を読み、12/20 の直しの後から今までの所要の動きと、テストの件数・ファイルごとの所要の増えた分を表にする。原因を、テストの側とランナーの側に分けて書く
2. テストの件数と見る対象を減らさず、新しい依存も足さずに、重いテストを直す。直す前と後の件数（Python・JS・Worker）が同じことを確かめる
3. 作業ブランチで check-assets を3回手動実行し、所要と課金の分を書く。別に `runs-on` を `ubuntu-slim` にした形を1回だけ試して所要を書き、その変更は取り消してからマージする

## 止まる条件
- #564 に、check-assets の所要を扱う他セッションの着手中コメントがある
- 未マージの work/ ブランチが `scripts/run_tests_parallel.py` か check-assets.yml のテストの段、または直すテストの同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 60秒以内に戻すのに、テストの削除・見る対象の縮小・新しい依存・ジョブの分割が要る（できた分はマージし、残りの案を「判断が必要なこと」に、減る分数の見込みを添えて書く）
- 差分が `scripts/tests/`・`scripts/run_tests_parallel.py`・`.github/workflows/check-assets.yml`・docs/notes・docs/decisions・docs/logs の外に出る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GHF-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ca35d9ff）: https://github.com/retroeater/mj-logs/tree/main/guide/ca35d9ff

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ca35d9ff.md

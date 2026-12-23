# CHAT-1223-GHF-04

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-ghf-labels
- 着手時HEAD: 25ab4cbbf63af1452e4d2515b9a1318baa9f9a78

## 指示

【Claude作成】Claude Code 向け指示：朝の報告に、ラベルの付け忘れの行を足す（GHF-01 の回答の記録を含む）
Chat-Ref: CHAT-1223-GHF-04
マージ: 条件つき承認
貼る時機: いつでも（CHAT-1223-GHF-03 の前でも後でもよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-ghf-labels を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-ghf-labels の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-ghf-labels を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
issue の起票のときのラベルの付け忘れに、朝の報告で気づけるようにする。あわせて、CHAT-1223-GHF-01 の判断待ちへの回答を記録する（#564）。CHAT-1223-GHF-02 は、同じ内容の CHAT-1223-WKP-84 があるため貼る前に取り下げた（欠番）。
決定（2026-12-23、平野さん）

* ラベルの付け忘れを知らせる仕組みを作る
* CHAT-1223-GHF-01 の「判断が必要なこと」への回答は案A: check-assets はこのまま終える。60秒をわずかに超える約1割の回は直さない（案B のテストの作り替え・案C の `ubuntu-slim` は採らない）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 出す場所は mj-logs の `actions/morning.md` の9節（開いている常設 issue）の末尾の1行にする。朝の報告の skill は9節の行をそのまま写すので、新しい節を足すのと違い、skill を直さずに報告に出る
* チャット側の判断: 数えるのは、開いている issue のうち「分野:」のラベルも「種類: 常設」のラベルも無いもの（PR は除く）。0件なら行を出さない
* 行の見本: 「- ラベル（分野）の無い issue: 12件 #797・#773・#768 ほか9件」。番号は新しい順に3つまで。題は出さない
* 平野さんは issue を見ないので、この行は Claude のチャットが付け忘れに気づくためのもの。ラベルを自動で付ける仕組みは作らない
* 新しいワークフロー・ジョブ・Secret は要らない見込み（要確認）

手順

1. 9節の末尾に上の行を足す。issue の一覧を読めなかったときは、9節のほかの行を消さずに「取得できず（理由）」の行にする
2. 検査を足す: 付け忘れがある／0件で行が出ない／4件以上で「ほか」が付く／PR と常設 issue を数えない／読めなかったとき。足した検査が、直す前のコードで落ちることを確かめる。9節の中身を書いた文書があれば直す
3. CHAT-1223-GHF-01 のログの `## 報告` を、状態は「完了」、「判断が必要なこと」は「なし（回答: 案A、2026-12-23）」に直し、上の決定2つを docs/decisions に書く

止まる条件

* #564 に、朝の報告（`scripts/morning_report.py`）を扱う他セッションの着手中コメントがある
* 未マージの work/ ブランチが、9節を組み立てる同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* 権限・Secret の追加か、新しいワークフロー・ジョブが要る
* 差分が `scripts/morning_report.py`（とそこから呼ぶ部品）・`scripts/tests/`・docs/notes・docs/decisions・docs/logs の外に出る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。実際の issue の一覧で出した行を `## 報告` に引用する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GHF-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし。`GHF` はこのセッションの GHF-01・GHF-03 だけ。「指示」欄の末尾は指示文の最後の行と一致
- #564 は open。朝の報告を扱う着手中のコメントのうち、完了の無いものは無い（WKP-82 は 12/23 に完了）。着手コメント: https://github.com/retroeater/mj/issues/564#issuecomment-7973746087
- 未マージの work/ ブランチで `scripts/morning_report.py`・そのテストを変えているものは無い（work/1103-ryo5 が docs/notes/github-actions.md の別の行を変えているだけ）
- 冒頭の雛形の行の欠け: なし
- 権限・Secret・ワークフロー・ジョブの追加は要らない（9節が使っている issue の API と同じ権限で読める）

### 手順1・2（行と検査）

- `unlabeled_lines()` を足し、`write()` で9節の行の後に足す。読めないときはこの行だけを「取得できず」にする。9節の本体が読めないときも、この行は別に出る
- issue の一覧の要求は1回の実行で2ページ分（open は約170件）増える
- 検査: UnlabeledTest 6件を足した（付け忘れがある・0件・3件・4件・PR と常設・読めない）。直す前のコードでは5件が失敗し、0件の検査だけは通る（行が無いのは直す前も同じのため）
- 変えた既存の検査は2か所。どちらも仕様の変更による
  - StandingTest の issue にラベル（種類: 常設）を付けた（実際の応答には必ずある）
  - API がすべて403の検査の期待値に、新しい行を足した
- 全件: `python3 scripts/run_tests_parallel.py` で 4,091件 OK
- 実際の一覧で出した行（2026-12-23）: 「- ラベル（分野）の無い issue: 7件 #778・#776・#693 ほか4件」。GHF-03 でラベルを付ける前の一覧では19件
- 7件は #778・#776・#693・#677・#633・#615・#543。どれも「対象:」か「状況:」のラベルはあるが「分野:」が無い（GHF-03 はラベルが1つも無い issue を対象にしたので残っていた）。この指示ではラベルを付けていない
- 9節の中身を書いた文書: docs/notes/github-actions.md の「9. 開いている常設 issue」の項目に足した

### 手順3（GHF-01 の回答の記録）

- docs/logs/CHAT-1223-GHF-01.md の `## 報告` を完了に直した。答える前の選択肢は、案A・B・C の中身が分からなくならないよう経過へ移した
- 決定2つを docs/decisions/automation.md に書いた

### レビュー・検査・マージ

新しい文脈のサブエージェントに差分を見せた（1回）。要修正は無し。

| 指摘 | 扱い |
|---|---|
| 軽微: 常設 issue が0件で付け忘れがあると、9節に「なし」が出ず、付け忘れの行だけになる（`write()`） | 意図どおり（常設は約10件あり、行の意味は変わらない） |
| 提案: `FIELD_PREFIX` のコメントの「必ず」は要らない | 見送り（実装に影響しない。#564 のコメントに書いた） |

- check-assets: https://github.com/retroeater/mj/actions/runs/51210835892 が success（071b439e01）。その後に足したのは docs/logs・docs/decisions だけ
- マージの直前に再 fetch し、origin/cloudflare が HEAD の祖先であることを確かめた。衝突なし
- cloudflare へ `25ab4cbbf6..d05af98a63`。Workers Builds の check-run は success（ページは変えていない）
- マージの後の同期（09:52 JST の書き出し）で、mj-logs の `actions/morning.md` の9節の末尾に「- ラベル（分野）の無い issue: 7件 #778・#776・#693 ほか4件」が出た。9節のほかの行も残っている

## 報告

- 状態: 完了
- ブランチ: work/1223-ghf-labels
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-GHF-04.md
- 比較URL: https://github.com/retroeater/mj/compare/25ab4cbbf6...d05af98a63
- 確認用URL: なし（ページの見た目・生成物を変えない作業）
- マージ: 済（d05af98a63）
- issue: #564（結果 https://github.com/retroeater/mj/issues/564#issuecomment-7973882722 ）
- 判断が必要なこと: なし
- 未確認の項目:
  - 実際の issue の一覧で出した行（本番の morning.md でも同じ）: 「- ラベル（分野）の無い issue: 7件 #778・#776・#693 ほか4件」（残りは #677・#633・#615・#543）。「対象:」か「状況:」のラベルだけが付いた issue で、この指示ではラベルを付けていない。付けるまで毎朝この行が出る
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d05af98a.md

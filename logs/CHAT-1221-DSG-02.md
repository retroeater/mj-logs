# CHAT-1221-DSG-02

- 着手日時: 2026-12-21
- 対象issue: なし
- ブランチ: work/1221-dsg-guard
- 着手時HEAD: c60c300d13

## 指示

【Claude作成】Claude Code 向け指示：DS-930 から2件を取り入れる（確認を省くモードを無効にする設定、同名の定義の重複を見つける検査）
Chat-Ref: CHAT-1221-DSG-02
マージ: 承認済み（チャットで）。下の「止まる条件」に1つも当たらないときだけ cloudflare へマージする
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-dsg-guard を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
デジタル庁「AI 駆動開発実践ガイドブック」（DS-930、2026-12-17 初版）から、機械的に強制・判定できる2件を取り入れる。(A) 確認をすべて省くモードを `.claude/settings.json` で無効にする。(B) 同名の関数・クラス・テストの重複定義を見つける検査を1本足す。
決定（2026-12-21、平野さん）

* (A) `.claude/settings.json` に、確認をすべて省くモード（bypassPermissions）を無効にする設定を足す。公式ドキュメントでキーの名前と値を確かめ、クラウドセッションで効くことを実測できたときだけ入れる。確かめられなければ (A) は入れずに報告し、(B) だけ進める
* (B) 同名の定義の重複を見つける検査を1本足す。重複が見つかったら、直さずに一覧を報告して止まる
* マージ: 下の「止まる条件」に1つも当たらなければ、この指示の変更を cloudflare へマージしてよい

前提（チャット側。平野さんの決定ではない）

* (A) のキーの案: `permissions.disableBypassPermissionsMode` に `"disable"`（DS-930 の 2.3.2 の設定例から。公式ドキュメントでは未確認〈要確認〉。名前・値・置く場所が違えば公式ドキュメントに従う）
* 2026-12-21 にチャット側が cloudflare の実物で確かめたこと: `.claude/settings.json` の `permissions` は `allow` 2本と `deny` 4本で、上のキーは無い。`scripts/tests/test_stop_tests.py` の `test_settingsのStopとdeny` が settings.json の Stop の hook と deny の4本を検査している。docs/decisions と docs/notes にこのキーの記述は無い
* (A) の実測の案（要確認。できる形を選んでよい）: 設定を足す前と後で、クローンの中で `claude -p` を確認を省くモードの指定つきで起動し、後では拒否される・省くモードにならないことを見る。今のセッションの動き（auto モード・mj-git-guard・Stop hook・deny）が変わらないことも確かめる。実行した形と出力の要点を経過に書く
* (A) の試験の置き場所の案: `scripts/tests/test_stop_tests.py` の settings.json を読む検査に、キーがあることを足す。記録は `docs/notes/skills.md`「permissions.deny」の節に足す（入れた日・役割・実測の結果・限界。入れなかったときは「入れなかったもの」に理由）
* (B) の対象の案: `scripts/`（`scripts/tests/` を含む）・`workers/`・`.claude/` の `.py` で、モジュールの直下とクラスの直下の同名の `def`・`class`（標準ライブラリの `ast`。同じクラスに同名の `test_` があると後の定義が前を上書きし、前のテストが走らない）。JS は依存なしでできる範囲（行頭の `function 名(` の重複など）にとどめ、届かない形は `簡略化:` の印で残す。`assets/vendor` は外す
* (B) の件数の当たり（2026-12-21、チャット側の簡易な走査。要確認）: `.py` は `scripts/` の341ファイルほかで重複0件、JS は126ファイルで行頭の `function` 宣言の重複0件。今は0件の見込みで、検査は今後の混入を止めるためのもの
* (B) の置き場所の案: `scripts/tests/` に1ファイル（Python の unittest。JS のファイルも Python から読んでよい）。新しい依存（ruff・ESLint など）は足さない。CLAUDE.md は変えない
* 分岐の形（`if`/`else` や `try`/`except` の両側で同じ名前を定義する書き方）は重複に数えない案。実物に意図した再定義があれば、対象から外す形を選び、外したものと理由を報告に書く
* マージの後の自動再生成（regenerate-page.yml）で変わるページは無い見込み（変えるのは `.claude/`・`scripts/tests/`・`docs/` だけ。要確認）
* 出典（DS-930）: 2.3.1・2.3.2（確認・制限をすべて省くモードは使わない、権限設定の例）、2.4 の B（関数の重複定義が残っていないことの確認）、1.6.3（機械的に判定できる事項は自動で強制する）

手順

1. 同じ論点（bypassPermissions の無効化、重複定義の検査・lint）の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。`.claude/settings.json`・`scripts/tests/test_stop_tests.py`・`docs/notes/skills.md`「permissions.deny」「git の hook（mj-git-guard）」の今の内容を読み、上の「前提」と食い違えば止まる
2. (B) 検査を足す。重複を1つ入れると落ち、外すと通ることを確かめる（入れた重複はコミットしない）。全テストを回す
3. (A) 公式ドキュメントでキーを確かめ、実測できたら settings.json に足し、試験と `docs/notes/skills.md` の記録を足す。確かめられなければ (A) の変更を入れず、理由を `docs/notes/skills.md` の「入れなかったもの」と報告に書く。最後に、CLAUDE.md「判断・作業の原則」のとおり差分を新しい文脈のサブエージェントにレビューさせる（要修正のうち生成物・画面・データを変えないものは直して上限内で再レビューし、変えるものと上限を超えるものは止まる）

止まる条件

* 「前提」が実物と食い違う（件数の当たり・キーの名前の違いは除く）、同じ論点の issue がある、他セッションの着手中コメントがある
* (B) の検査で重複が1件でも見つかった（直さず、ファイル・名前・行の一覧を報告に書いて止まる。マージしない）
* テストが1本でも落ちる、または足した検査が「重複を入れると落ちる」を満たさない
* (A) を足した後に、今のセッションの動き（auto モード・mj-git-guard・Stop hook・deny）が変わった（(A) を外し、(B) だけで進めてよい。外した理由を報告に書く）
* `.claude/settings.json`・`scripts/tests/`・`docs/notes/skills.md`・`docs/decisions/`・`docs/logs/` のほかを変える必要が出た（マージせずに止まる）
* 未マージの work/ ブランチが `.claude/settings.json` の `permissions`・`scripts/tests/test_stop_tests.py` の settings.json を読む検査・`docs/notes/skills.md`「permissions.deny」の節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。(A)・(B) の片方だけが重なるときは重なる方だけ外して進め、外したものと理由を報告に書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（(A) を入れたか・確かめた公式ドキュメントの場所・実測の要点、(B) の対象のファイル数と重複の件数を書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-DSG-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dfd494fd）: https://github.com/retroeater/mj-logs/tree/main/guide/dfd494fd

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c60c300d.md

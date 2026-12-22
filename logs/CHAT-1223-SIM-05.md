# CHAT-1223-SIM-05

- 着手日時: 2026-12-23（JST）
- 対象issue: なし
- ブランチ: work/1223-sim-guide
- 着手時HEAD: d682ad219b

## 指示

【Claude作成】Claude Code 向け指示：公開の mj-logs に写すガイド文書を、要る11個だけに絞る

Chat-Ref: CHAT-1223-SIM-05

マージ: 承認済み（チャットで）。下の「マージの条件」をすべて満たすこと。1つでも満たさなければ、マージせずに止まる

貼る時機: いつでも（CHAT-1223-SIM-04 と同時に動かすなら別のセッションに貼る）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-sim-guide を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-sim-guide の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-sim-guide を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
防御の設定（WAF の式・回数制限の値など）や鍵の名前・権限の書かれた文書が、public の mj-logs に写らないようにする。写すのは、mj をつなげないチャットが指示文を作るのに要る文書だけにする。

### 決定（2026-12-23、平野さん）
- 公開の mj-logs へ写すガイド文書は、要る文書だけに絞る（危ない文書だけを外す案は採らない）
- 写すのは次の11個: CLAUDE.md、docs/handover.md、docs/instruction-template.md、docs/new-page-checklist.md、docs/logs/_template.md、docs/notes/ の chat-side-operations.md・chat-routines.md・branch-operations.md・glossary.md、.claude/rules/ の guide-docs.md・workflows.md
- docs/decisions/ の全部と、docs/notes/・.claude/rules/ の残りは写さない。mj をつなげないチャットでは、これらを読めなくなってよい
- 下のマージの条件をすべて満たせば、そのままマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 写す対象は `scripts/sync_guides.py` の `ALLOWED_PATTERNS`、ログの末尾のリンクは同じファイルの `LINKED_DOCS`。今の `LINKED_DOCS` には、写さなくなる docs/notes/cloudflare.md と docs/decisions/README.md がある（チャット側が 2026-12-23 に cloudflare のコードで確かめた）
- チャット側の案: `ALLOWED_PATTERNS` の docs/notes・docs/decisions・.claude/rules の3つの正規表現をやめ、11個のパスの一覧にする。新しい文書は、一覧に足さない限り写らない
- 直す見込みのテスト: `scripts/tests/test_sync_guides.py`（`test_allowed_paths`・`test_other_paths_are_not_copied`・`test_footer_links_cloudflare_notes`）、`scripts/tests/test_sync_all_logs.py` の `test_log_and_guide_with_key_are_not_copied`（写さなくなる docs/notes/leak.md に鍵の形を置いているので、写す11個のどれかに置き換える。置き換えないと鍵の検知を確かめられない）
- 朝の報告の skill は、docs/decisions を mj から直接読む形に直して保存済み
- これまでに写した分は mj-logs の git の履歴に残る。履歴の書き換えはしない。古い `guide/<SHA>/` は、版が進めば既存の仕組み（`KEEP`）で消えるので、手で消さない
- ログの写し・`chat-ids/`・`actions/` は変えない
- ガイド文書の直しは、写す範囲の事実の置き換えだけで、規則は足さない。docs/decisions・docs/notes に「書かないもの」の基準も変えない

### マージの条件
- `python3 scripts/sync_guides.py --dest <任意> copy --after HEAD --list` の出力が、上の11個と過不足なく一致する
- テストがすべて通り、作業ブランチで check-assets の手動実行が success
- レビューで要修正が残っていない
- 差分が、`scripts/sync_guides.py` とそのテスト・写しに触れる文書（docs/decisions を含む）・ログだけ

## 手順
1. 同じ論点の open issue と、mj-logs の `guide/` を読む箇所（スクリプト・ワークフロー・Worker・文書）を検索する。写さなくなる文書を `guide/` から読む仕組みがあれば、直さずに止まって報告する。無ければ、写す対象・末尾のリンク・テストを直す。一覧に無い docs/notes・docs/decisions・rules の文書が写らないことを確かめるテストを入れる。
2. 写しに触れる文書を、新しい範囲に直す。`mj-logs`・`guide/`・`ALLOWED_PATTERNS` で docs 全体（docs/logs を除く）と CLAUDE.md・.claude/rules を検索し、出た所のうち事実が変わる所を全部直す。過去の決定・申送りの記録は変えない（docs/decisions/README.md の写しの説明は直す）。チャット側が見つけた所は次のとおり。
   - docs/notes/cloud-sessions.md「作業ログ」（写す対象と末尾のリンク）、docs/decisions/README.md の冒頭、docs/notes/skills.md「rules（.claude/rules/）」、docs/notes/security.md の「この文書は public の mj-logs に写る」、CLAUDE.md「作業ログ」（「ガイド文書」が写るという文）
   - docs/notes/chat-routines.md「mj・mj-logs を取得できないとき」の2（写しから決定・rule を読むという文）
   - docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の「ログの末尾のリンク「docs/decisions/README.md」から」は、mj の docs/decisions/README.md から、に直す
   - docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「mj-logs の写しで見積もってから」は mj で測ってから、に直す（読み先はもう mj のため）
   - docs/notes/branch-operations.md の「写るのは #440 以降に push されたログだけ」は、今の事実と合っているかを確かめ、違えば直す
3. マージの条件を確かめてマージする。mj-logs の次の写しで、`guide/HISTORY` の最後の行のフォルダの中身が11個と一致し、新しく写ったログの末尾のリンクがすべて開けることを確かめてログに書く。15分待っても写らなければ「未確認の項目」に書いて完了にする。

## 止まる条件
- 前提が食い違う、同じ論点の open issue がある、他セッションの着手中コメントがある
- 未マージの work/ ブランチが `scripts/sync_guides.py` か、直す文書の同じ行・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なるのが文書の一部だけなら、そこを外して進め、外したものと理由を報告に書く）
- cloudflare の取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。写す文書の一覧（変更後の全件）を `## 経過` に書く。防御の設定の値や、鍵の名前の一覧は書かない
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SIM-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d682ad21）: https://github.com/retroeater/mj-logs/tree/main/guide/d682ad21

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md

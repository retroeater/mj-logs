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

## 経過

### 着手前の確認
- 「指示」欄の末尾は、指示文の最後の行と一致。`CHAT-1223-SIM-05` のコミットは0件。雛形の行の欠けなし。CHAT-1223-SIM-04 は完了しているので、同じセッションで行った
- 同じ論点の open issue は無し（「sync_guides」「mj-logs ガイド文書 写す」「mj-logs public 公開 絞る」。当たった #492・#734 に写す範囲の話は無い）
- `guide/` を読む仕組み: スクリプト・ワークフロー（mj-logs の `sync-from-mj.yml` を含む）・Worker には無い。読むのは文書の手順だけ（chat-routines.md「mj・mj-logs を取得できないとき」）で、読めなくなってよいという決定に当たる
- 未マージの work/ との重なり:
  - `docs/notes/cloud-sessions.md`「作業ログ」の節を `work/1223-aut-wait`（判断待ち）が変えている → 止まる条件のとおり、この節は直していない（外した）
  - `docs/notes/security.md` も `work/1223-aut-wait` が変えているが、別の節（「点検の観点」の表）なので進めた

### 写す文書（変更後の全件。`--list` の出力）
- .claude/rules/guide-docs.md
- .claude/rules/workflows.md
- CLAUDE.md
- docs/handover.md
- docs/instruction-template.md
- docs/logs/_template.md
- docs/new-page-checklist.md
- docs/notes/branch-operations.md
- docs/notes/chat-routines.md
- docs/notes/chat-side-operations.md
- docs/notes/glossary.md

### 変えたもの
- `scripts/sync_guides.py`: 正規表現の `ALLOWED_PATTERNS` を、パスの一覧 `ALLOWED_PATHS` に替えた。末尾のリンク `LINKED_DOCS` から、写さなくなる2つ（docs/notes/cloudflare.md・docs/decisions/README.md）を外した
- テスト:
  - test_sync_guides.py: 今あるファイルの全件（docs・.claude・CLAUDE.md）のうち写るのが決定の11個だけであること、一覧に無い docs/notes・docs/decisions・rules が写らないこと、末尾のリンクが写す文書だけであること
  - test_sync_all_logs.py（鍵の検知）・test_sync_logs.py（写しの差の判定）: 例に使う文書を、写す対象の glossary.md に置き換えた
- 文書（事実の置き換え）: CLAUDE.md「作業ログ」、docs/decisions/README.md の冒頭、skills.md（rules の写し・公開のログの理由）、security.md「ダッシュボード側の確認」、google-cloud.md の冒頭、cloudflare.md の2か所（書かない理由の説明）、chat-routines.md の2か所、chat-side-operations.md「平野さんの判断とマージの許可」、branch-operations.md「セッション識別子の重複」
  - branch-operations.md の「写るのは #440 以降に push されたログだけ」は今の事実と違った。チャット側が見る `chat-ids/` は全ブランチの履歴から集める。「一覧は写した時点のもので、以後に始まったセッションは載らない」に直した
- 変えなかったもの: 「mj-logs は public」と書いた所のうちログ・指示文についての記述、github-actions.md の workflows.md の写しの記述と `sync_all_logs.py` の項（今後も正しい）、過去の決定・申送りの記録

### レビュー（新しいサブエージェント）
1回目は要修正0件・任意4件。

| 指摘 | 扱い |
|---|---|
| 任意: 古い `guide/` のフォルダが、これまでより長く残る（版は11個のどれかが変わったときだけ進み、10回進むと消える。12/16〜21 の実績では1週間ほど） | 意図どおり（手で消さない決まり）。`## 報告` に書いた |
| 任意: chat-routines.md で、mj をつなげないチャットに、開けない `scripts/` の一覧を案内している | 直した（2a7b8a01a7。「そのフォルダにあるものが全部」に） |
| 任意: cloud-sessions.md「作業ログ」に古い記述が残る。同じ節を変えている未マージのブランチは、今は `work/1223-aut-wait` だけ | 外したまま（上の重なり）。`## 報告` に書いた |
| 任意: テストのコメント「増やすのは平野さんの判断」は決定に無い | 直した（2a7b8a01a7） |

2回目（2a7b8a01a7 の差分だけ）は要修正0件・任意0件。

### 検証とマージ
- 6e32d43b77（origin/cloudflare を取り込み済み。衝突なし）で: `scripts/tests` 3941件 OK（4つに分けて並行に実行。560・1290・1066〈skipped 1〉・1025）、`scripts/tests/js` 415件 pass、`--list` は決定の11個と一致
- check-assets の手動実行 https://github.com/retroeater/mj/actions/runs/51127354404 は 6e32d43b77 で success
- `git push origin work/1223-sim-guide:cloudflare`: `6613c25b17..6e32d43b77`（2026-12-23 02:48 JST）

### mj-logs の写しの確かめ
- 次の写しは 02:59:38 JST（push から約11分後）。いつもより遅かったので、同期の手順（`sync_all_logs.py`・`actions_status.py`）を複製で動かし、どちらも正常に終わることを確かめた。遅れの理由は調べていない（mj-logs の Actions は見ていない）
- `guide/HISTORY` の最後の行は ca35d9ff（この後に入った別のマージを含む版）。フォルダの中身は `--list` と一致し、11個
- 新しく写ったこのログの末尾のリンク: ファイルの5本（CLAUDE.md・handover.md・instruction-template.md・chat-side-operations.md・識別子の一覧）は raw で 200。github.com の画面はこの環境から開けない（403）ので、フォルダのリンクは mj-logs の clone にフォルダがあることで確かめた

## 報告

- 状態: 完了
- ブランチ: work/1223-sim-guide
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-SIM-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-sim-guide
- 確認用URL: なし
- マージ: 済（6e32d43b77。範囲 `6613c25b17..6e32d43b77`）。mj-logs の新しい版は11個だけになった
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目:
  - これまでの版のフォルダ（`guide/` の残り9個）には、写さなくなった文書がまだ入っている。版があと9回進むと消える。版は11個のどれかが変わったときだけ進むので、1週間ほどかかる見込み（12/16〜21 の実績からの推定）。チャット側が `guide/HISTORY` を見れば分かる。急ぐなら手で消す指示が要る。mj-logs の git の履歴には、その後も残る
  - 重なりで外した記述: docs/notes/cloud-sessions.md「作業ログ」の、写すガイド文書の範囲・定数の名前（今は `ALLOWED_PATHS`）・末尾のリンクの一覧が古いまま。未マージの `work/1223-aut-wait`（判断待ち）が同じ節を変えている。そのマージの後の指示で、チャット側が直させる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ca35d9ff）: https://github.com/retroeater/mj-logs/tree/main/guide/ca35d9ff

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ca35d9ff.md
